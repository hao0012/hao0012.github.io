---
title: bthread 的实现（一）
date: 2026-12-19 15:43:47 +0800
categories: [brpc]
tags: [bthread, brpc, 调度, "C++"]
---

## bthread_id_t

### 组成

从外部看是一个 64 位 ID：

```text
高 32 位：版本号
低 32 位：内存池槽位
```

在内部，通过这个 ID 可以查找到对应的 `bthread::Id`，其中保存的成员有版本号、锁、`Controller*`、错误回调函数等。

### 生命周期

RPC 对应的 `Controller` 在第一次需要 `call_id` 时，会创建 `bthread_id`。`bthread_id` 在整个 RPC 执行过程中被复用，RPC 完成后销毁。

### 作用

`bthread_id` 用来给 RPC 请求做并发控制：

1. 请求的响应先于发送完成。
2. 定时器设置的时间太短，导致定时器设置逻辑全部完成前就触发了。
3. 重试请求，产生多个响应，旧响应提前返回。
4. 取消 RPC。

一次请求涉及多个阶段：请求发送、响应、超时处理、取消处理、重试处理、`done` 回调。这些阶段可能被不同的 bthread 并发执行，执行时都要读写 `Controller`（保存一次 RPC 相关的数据），因此需要保证并发安全。

bthread 支持的核心操作：

1. `lock` / `unlock`：独占当前 `bthread_id` 及其对应的 `Controller`，其他对这个 RPC 的操作需要等待。
2. `unlock_and_destroy`：释放锁并销毁 ID，RPC 完成后执行这一步。
3. `error`：异步操作执行失败，比如超时、连接断开、取消 RPC 等，调用 `error` 进行通知。其中会先检查 ID 是否上锁：
   1. 未上锁：取得锁并执行处理函数。
   2. 已上锁：把任务放到 pending queue，等持锁方调用 `unlock` 时，`unlock` 中检查 pending queue，执行处理函数。
4. `join`：等待 `bthread_id` 上的异步 RPC 执行完成。

通过加锁、独立请求编号来保证并发安全：

1. 响应先于发送完成：发送方 bthread 在发送时会持有锁，响应处理 bthread 在获取锁的时候会等待。
2. 定时器设置的时间太短：定时器触发之后调用 `error` 触发处理流程。
3. 重试产生多个响应：整个 RPC 会持有一个独有的 `call_id`，每次发起请求都会有一个不同的 `correlation_id`，通过检查响应的 `correlation_id`，可以识别出旧请求的响应。
4. 取消 RPC：调用 `error` 触发处理流程。

注意：

1. `bthread_id` 并不和某个 bthread 绑定，而是和一次 RPC 绑定。一个 RPC 有多个处理阶段，不同阶段可能是由不同的 bthread 处理的。
2. 一个 bthread 对应一个处理函数。它可能只处理一次 RPC 的一个阶段，也可能处理多个阶段；是否用新的 bthread 处理任务，取决于当前的 bthread 是否被阻塞。

## bthread_t

`bthread_t` 同样是 64 bit：

```cpp
高 32 位：TaskMeta 槽位版本
低 32 位：ResourcePool 槽位
```

它指向一个 `TaskMeta` 池中的槽位，`TaskMeta` 中保存了这个 bthread 的各种数据。

## bthread 的三个元数据

`TaskControl`、`TaskGroup` 和 `TaskMeta` 这三个结构的作用和关系：

```text
TaskControl = 进程全局的 bthread 调度器

pthread worker（内核线程）
  -> TaskGroup
      -> main TaskMeta
      -> 当前正在运行 bthread 的 TaskMeta
      -> 本地 bthread 队列
      -> 远程 bthread 队列
      -> ParkingLot

1 bthread = 1 TaskMeta + 1 独立 ContextualStack + 1 bthread_t
```

### TaskControl

进程全局的 bthread 调度管理器，管理 pthread worker 和 bthread 的分配调度。

#### pthread worker 类型

1. 普通 worker：通用的 worker，执行普通的 bthread 任务，配置中指定个数，运行时可以手动增加，不支持自动减少。
2. 预留 worker：主要用于补偿阻塞调用导致的 worker 并发度下降问题。例如 `EventDispatcher` 执行 `epoll_wait` 后阻塞，这时就需要额外的 reserved worker 来保持并发能力。

#### tag

tag 是 `TaskControl` 内部的调度分区，其中包含若干个 pthread worker。bthread 的 `attr.tag` 决定了它会进入哪一个 tag 调度；新创建一个 worker 时，会轮询分配到某个 tag 中。

每个 tag 有独立的并发 pthread worker 数配置。通过 tag 分区，可以隔离不同的任务类别，比如可以配置 tag0 专门处理普通任务，tag1 专门处理 `EventDispatcher` 的任务等等。

通过 `-cpu_set` 配置，可以按 tag 配置 CPU 核的集合，比如：

```cpp
tag 0 -> CPU 0-3
tag 1 -> CPU 4-7
```

#### TaskControl::init

1. 设置普通 pthread worker 的数量 `_normal_concurrency`。
2. 解析 CPU 绑定列表，其中记录了每个 tag 绑定到哪个 CPU 上。
3. 对每个 tag：
   1. 初始化 tag 下的 `TaskGroup` 为 0。
   2. 初始化普通 worker 和预留 worker 数为 0。
4. 创建 n 个普通 worker，将 worker 均匀分给 tag。例如 tag 数为 2，worker 数为 4：

   ```text
   worker 0 -> tag 0
   worker 1 -> tag 1
   worker 2 -> tag 0
   worker 3 -> tag 1
   ```

#### TaskControl::worker_thread

每个 worker 都执行 `worker_thread`：

1. `create_group`：创建 worker 自己的 `TaskGroup`，其中会调用 `TaskGroup::init`。
2. 将 `TaskGroup` 加入到对应的 tag 中。
3. 执行 `TaskGroup::run_main_task`，真正执行任务。

#### TaskControl::choose_one_group

当在普通 pthread 或者不同 tag 的 pthread worker 中创建了一个 bthread，需要把 bthread 放到它所在的 tag 下的某个 group 时，会调用这个函数。它会在指定 tag 下随机选一个 group。

### TaskGroup

每个 `TaskGroup` 中含有：

1. 1 个本地工作窃取队列 `_rq`：保存当前 worker 投递的任务。
2. 1 个远程队列 `_remote_rq`：保存其他 worker 投递的任务。
3. 1 个栈 `ContextualStack`：当前 pthread worker 上的 bthread 都用这个栈来运行。
4. 1 个 `TaskMeta`：元数据。

#### TaskGroup::init

1. 初始化 2 个队列。
2. 初始化 pthread worker 的主工作栈 `ContextualStack`。
3. 初始化 pthread worker 的主 `TaskMeta`。

#### TaskGroup::run_main_task

pthread worker 运行的主循环：

```cpp
while (wait_task(&tid)) {
  sched_to(&dummy, tid);

  if (_cur_meta->tid != _main_tid) {
    task_runner(1);
  }
}
```

1. `wait_task` 从本地、远程队列中获取下一个 bthread；都没有的话去其他 group 偷；如果还是没有，则 pthread 进入 `ParkingLot` 睡眠。
2. `sched_to` 切换到对应的 bthread 上运行。
3. 返回后，处理直接运行在 main stack 上的 bthread 任务。正常情况下 bthread 应该在自己的栈上运行，少数任务使用 pthread 的栈。

### TaskMeta

`TaskMeta` 保存 bthread 或 pthread worker 运行的各种数据，其中有：

1. bthread 的 tid。
2. worker tid：运行当前 bthread 的 pthread worker 的 ID。
3. status：比如就绪、挂起、结束等等。
4. 用户任务 `fn`、参数 `arg`。
5. `bthread_attr_t`：记录栈类型、tag 等。
6. `ContextualStack*`：bthread 或 pthread worker 的执行栈。

## 提问

### 多个 bthread 是独立栈还是共享栈？

是独立栈，每个 bthread 有自己的一个小 stack，并且 pthread worker 也有自己的独立栈。

stack 是从栈池中获取的，可以被复用。

### 工作队列满了怎么办？

创建 bthread 的线程会等待，直到工作队列有空间。
