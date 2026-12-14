---
title: brpc 客户端
date: 2026-12-05 13:49:15 +0800
categories: [brpc]
tags: [brpc, RPC, "C++", 客户端]
---

## 整体流程

客户端发起一次 RPC，主要经过以下步骤：

1. 创建并初始化 `brpc::Channel`。
2. 将 `Channel` 放入 `EchoService_Stub`。
3. 为本次调用创建 `request`、`response` 和 `Controller`，并填充请求数据。
4. 通过 `EchoService_Stub` 调用目标方法，发起 RPC。

其中，`Channel` 和 `Stub` 通常是长期复用的；`Controller` 表示一次具体调用，应当为每个未完成的 RPC 单独创建。

### brpc::Controller

`Controller` 用于保存一次 RPC 调用的上下文和状态，主要包含：

1. 调用参数与调用结果，例如超时、重试次数、错误码、错误信息和延迟。
2. 网络上下文，例如 Socket、远端地址、本地地址和 `correlation_id`。
3. 消息上下文，例如 HTTP Header、attachment 和 user fields。
4. 生命周期状态，例如当前调用、重试、backup request 和超时定时器。

`Controller` 对应一次单独的 RPC 调用，内部只保存一份 `response`、`done`、`correlation_id`、当前 Socket 和调用状态。如果多个请求并发复用同一个 `Controller`，这些状态会相互覆盖，导致响应写入错误对象、回调被执行到错误请求，或者超时和错误状态相互干扰。

因此，`Controller` 不能并发复用。`CallMethodInternal` 会锁定 `Controller` 对应的 `call_id`，确保同一个 `Controller` 不会被多个 RPC 同时使用。

`Controller` 可以在一次 RPC 完全结束后，通过 `Reset()` 清空状态并顺序复用，但不能在 RPC 进行中调用 `Reset()`。异步调用则应为每个未完成的请求分别分配 `Controller`，并在 `done` 执行完成后释放。

### EchoService_Stub

`EchoService_Stub` 是 `protoc` 根据 `echo.proto` 自动生成的客户端代理类，主要负责：

1. 提供类型安全的客户端接口，例如 `stub.Echo(...)`。
2. 保存抽象类型 `google::protobuf::RpcChannel*`。
3. 根据生成代码中的方法索引获取对应的 `MethodDescriptor`。
4. 将调用转发给 `Channel::CallMethod`。

生成代码中的调用大致如下：

```cpp
void EchoService_Stub::Echo(
    google::protobuf::RpcController* controller,
    const EchoRequest* request,
    EchoResponse* response,
    google::protobuf::Closure* done) {
  channel_->CallMethod(descriptor()->method(0),
                       controller, request, response, done);
}
```

`Stub` 本身不负责序列化、网络连接、负载均衡或响应解析，它只是业务接口和通用 `Channel` 之间的适配层。

### CallMethodInternal

`EchoService_Stub::Echo` 首先调用 `Channel::CallMethod`，随后进入 `CallMethodInternal`。它是客户端一次完整 RPC 的入口，主要流程如下：

1. 初始化 `Controller`，填充超时、重试、连接方式和协议等参数。
2. 锁定 `Controller` 对应的 `correlation_id`，防止同一个 `Controller` 被并发使用。
3. 对整个 Protobuf 请求执行一次序列化，结果保存到 `request_buf`。
4. 根据超时设置注册定时器，并处理 backup request。
5. 调用 `Controller::IssueRPC`，发起第一次 RPC 尝试。
6. 如果是同步调用，调用 `Join(correlation_id)` 等待响应；如果是异步调用，则发送后立即返回。

因此，`CallMethodInternal` 负责建立一次完整 RPC 的生命周期，而 `IssueRPC` 负责其中一次具体的发送尝试。发生重试或 backup request 时，`IssueRPC` 可能会被多次调用，但 `CallMethodInternal` 在一次 RPC 中只执行一次。

### IssueRPC

`IssueRPC` 负责完成一次具体的 RPC 发送，主要流程如下：

1. 如果是直接通过服务器地址连接，则直接通过 `LoadBalancer::SelectServer` 选择一个目标节点。
2. 根据 client 连接类型创建 Socket，具体细节在后面。
3. 调用 `pack_request` 打包请求，并写入当前尝试对应的 `correlation_id`。
4. 通过 `Socket::Write` 将请求发送出去。
5. 响应到达后，客户端会先进入 `ProcessRpcResponse`，根据响应中的 `correlation_id` 找回对应的 `Controller`，完成响应反序列化，并最终执行：

```text
同步调用：唤醒 Join
异步调用：执行 done->Run()
```

## Channel

`Channel` 是客户端侧的通信入口，不是实际 TCP 连接。

它主要有两种初始化方式：

1. 直接指定服务端地址。
2. 命名服务加负载均衡。

注意：

1. `Channel::Init` 不是线程安全的，必须在暴露给多个线程使用前完成。
2. `Channel::Init` 不建立真实 TCP 连接。连接通常在第一次发送 RPC、进入 `Socket::Write` 后才建立。

### 直接指定服务端地址

```cpp
int Channel::Init(const char* server_addr, int port, const ChannelOptions* options);
```

主要流程：

1. `GlobalInitializeOrDie`：初始化协议注册、EventDispatcher、bthread 等全局资源。
2. `FindProtocol`：查找并校验客户端协议实现。
3. 解析服务端地址。
4. `InitSingle`：初始化 Channel 配置和主 Socket。

#### Channel::InitSingle

1. `InitChannelOptions`：设置相关配置。
2. 保存服务端地址、scheme 和 service name。
3. `ComputeChannelSignature`：生成连接配置签名。
4. 创建 SSL 上下文并准备 SocketOptions。
5. `SocketMapInsert`：
   - 如果已有相同目标和相同连接配置的主 Socket，则增加引用并复用。
   - 如果没有，则创建主 Socket 并加入 `SocketMap`。

此时只创建了逻辑主 Socket，通常还没有 fd。

### 命名服务与负载均衡

```cpp
int Channel::Init(const char* ns_url, const char* lb_name, const ChannelOptions* options);
```

创建 `LoadBalancerWithNaming` 并初始化：

1. 负载均衡算法。
2. 命名服务线程。
3. 将 Channel 对应的负载均衡器注册为命名服务观察者。

命名服务节点变化后，会通过回调更新负载均衡器：

```cpp
OnAddedServers
OnRemovedServers
```

#### 什么是命名服务

命名服务负责把服务名解析成可用节点列表：

```text
user_service
  -> 10.0.0.1:8000
  -> 10.0.0.2:8000
  -> 10.0.0.3:8000
```

常见实现包括 DNS、静态列表、文件、ZooKeeper、Nacos、Consul、etcd 和 Kubernetes Service。

职责区分：

1. 命名服务：有哪些节点可用
2. 负载均衡：本次请求选择哪个节点

#### 命名服务线程

`GetNamingServiceThread` 以：

```text
protocol + service_name + channel_signature
```

作为 key 查询全局 map：

- 已存在则复用并增加引用。
- 不存在则创建 NamingServiceThread。

创建后的执行方式有两种：

1. 命名服务仅查询一次：在当前调用上下文中直接执行。
2. 命名服务需要持续轮询或监听：创建 bthread 执行 `RunNamingService`。

发现节点变化后，命名服务调用 `ResetServers` 更新节点，并通知所有观察者。

NamingServiceThread 由多个 Channel 共享，使用引用计数管理。最后一个引用释放后才停止并销毁。

## Socket

### 主 Socket 与子 Socket

两者都是同一个类型 `brpc::Socket`，区别在于承担的职责。

**主 Socket**

- 保存在 `SocketMap` 中。
- 表示目标节点和连接配置。
- 可能持有 SocketPool。
- 多个配置相同的 Channel 可以共享。
- 不一定持有 fd。

**子 Socket**

- 表示实际物理连接。
- 持有真实 fd。
- pooled 模式下由 SocketPool 管理。
- short 模式下每次 RPC 临时创建。
- single 模式下不使用子 Socket，主 Socket 自己绑定 fd。

### 连接模式

| 模式   | 发送 Socket               | 物理连接                            |
| ------ | ------------------------- | ----------------------------------- |
| single | 主 Socket                 | 主 Socket 自己绑定唯一 fd           |
| pooled | 从 SocketPool 借子 Socket | 每个子 Socket 绑定一个 fd，用后归还 |
| short  | 每次创建临时子 Socket     | 请求结束后 `SetFailed` 并回收       |

无论哪种模式，实际 fd 通常都在第一次 `Socket::Write` 时建立。

### 主 Socket 的创建

主 Socket 有两个创建时机：

1. `Channel::Init` 直接访问单节点时。
2. 命名服务发现新节点时。

创建链路：

```text
SocketMapInsert
  -> SocketMap::Insert
  -> GlobalSocketCreator::CreateSocket
  -> InputMessenger::Create
  -> Socket::Create
  -> VersionedRefWithId<Socket>::Create
  -> Socket::OnCreated
```

`SocketMap::Insert` 会先查重。已有相同 `SocketMapKey` 时直接复用并增加引用。

`InputMessenger::Create` 会补充输入处理参数：

```text
options.user = this
options.on_edge_triggered_events = OnNewMessages
options.need_on_edge_trigger = true
```

`Socket::OnCreated` 负责初始化：IOEvent、TCP transport、目标地址和本地地址、输入消息处理回调、写队列等。

客户端主 Socket 创建完成后，通常仍是：

```text
Socket 对象已存在
fd 无效
TCP 连接未建立
```

### 子 Socket 的创建

子 Socket 是否创建取决于连接模式：

- single：不需要子 Socket。
- pooled：`IssueRPC` 时先从池中借，没有空闲子 Socket 才创建。
- short：每次 `IssueRPC` 都创建临时子 Socket。

pooled 和 short 都通过：

```text
InputMessenger::Create
  -> Socket::Create
```

创建子 Socket。

子 Socket 创建时通常也没有 fd。真正的 fd 在第一次 `Socket::Write` 中由 `ConnectIfNot` 建立，并在连接成功后绑定到子 Socket。

### 版本化资源控制

`VersionedRefWithId` 是带版本号的资源池管理机制。

资源 ID 由两部分组成：

```text
高 32 位：版本号
低 32 位：资源池槽位
```

例如：

```text
Socket A: version=3, slot=7 -> SocketId=(3,7)
Socket B: version=5, slot=7 -> SocketId=(5,7)
```

如果 slot 7 已经复用给 Socket B，旧 ID `(3,7)` 在访问时会因为版本不匹配而失败，从而避免 ABA 问题。

创建流程：

1. 从资源池获得空闲槽位。
2. 提升版本号并生成 SocketId。
3. 调用 `Socket::OnCreated` 初始化对象。
4. 返回 SocketId。

访问时通过 `Socket::Address`：

1. 根据槽位找到对象。
2. 增加引用计数。
3. 校验版本号。
4. 返回带自动释放逻辑的 `SocketUniquePtr`。

引用计数归零后，才调用 `BeforeRecycled`，关闭 fd 并将对象归还资源池。

### 整体关系

```text
Channel
  -> 使用配置和负载均衡选择主 Socket

SocketMap
  -> 保存目标地址到主 SocketId 的映射

主 Socket
  -> single：自己绑定 fd
  -> pooled：持有 SocketPool
  -> short：作为临时子 Socket 的共享状态入口

SocketPool
  -> 保存可复用的子 SocketId

子 Socket
  -> 持有真实 fd

VersionedRefWithId
  -> 管理 Socket 对象槽位、版本和引用计数
```

## 各种池

1. SocketPool：前面已经有提及，物理 Socket 的池，在 pooled 模式下可以复用 Socket。
2. 版本化资源池：比如 `Socket` 类内存本身就是从版本化资源池中获取的，管理 `Socket` 的内存和生命周期。
3. 通用对象池：`WriteRequest`、`Span`、`RPCPBMessages` 等对象可以从池中获取并复用。
4. 缓冲区池：保存 IO Buf 内存。
5. bthread 栈池：bthread 的执行栈内存可以被复用。

## 问题

### Controller 在什么时刻创建，在什么时刻失效？

在一次请求前创建，保存请求需要的上下文信息，这次请求结束后，可以销毁，或者给下次请求复用。

### call_id 和每次尝试的 correlation_id 有什么关系？

`call_id`：一次 RPC 对应的 ID。

`correlation_id`：某一次具体调用尝试中使用的 ID，基于 call_id 计算得到的版本号，实际上就是 `call_id` + 尝试次数。

通过这样设计，可以避免仅使用一个 ID 的情况下，无法区分重试的响应和旧的响应的问题，每次发起的 ID 不同，可以识别是哪次响应。

### 请求序列化发生几次？重试时会不会重新序列化？

`CallMethodInternal` 中会对请求进行序列化，然后调用 `IssueRPC` 真正发起请求，如果失败了，在 `ProcessRpcResponse` 中会直接调用 `IssueRPC` 重试，不会重新序列化。

## TODO

1. IO Buf、零拷贝。
2. bthread 实现。
