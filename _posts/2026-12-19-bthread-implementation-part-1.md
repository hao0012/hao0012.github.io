---
title: bthread
date: 2026-12-19 15:43:47 +0800
last_modified_at: 2026-12-20 14:37:33 +0800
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

```text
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

1 bthread = 1 TaskMeta + 1 独立 ContextualStack + 1 bthread_t
```

## TaskControl

进程全局的 bthread 调度管理器，管理 pthread worker 的创建、销毁和 bthread 的调度等。

### pthread worker 类型

1. 普通 worker：通用的 worker，执行普通的 bthread 任务，配置中指定个数，运行时可以手动增加，不支持自动减少。
2. reserved worker：主要用于补偿阻塞调用导致的 worker 并发度下降问题。例如 `EventDispatcher` 执行 `epoll_wait` 后阻塞，这时就需要额外的 reserved worker 来保持并发能力。

### tag

tag 是 `TaskControl` 内部的调度分区，一个 tag 中包含 n 个 pthread worker。新创建一个 worker 时，会轮询分配到某个 tag 中。

bthread 的 `attr.tag` 决定了它属于哪一个 tag。

每个 tag 有独立的并发配置，可以隔离不同的任务类别。例如，可以配置 tag0 专门处理普通任务，tag1 专门处理 `EventDispatcher` 的任务等等。

通过 `-cpu_set` 配置，可以按 tag 配置 CPU 核的集合，比如：

```text
tag 0 -> CPU 0-3
tag 1 -> CPU 4-7
```

### 创建和销毁

#### TaskControl::init

1. 设置普通 pthread worker 的数量 `_normal_concurrency`。
2. 解析 CPU 绑定列表，其中记录了 tag 绑定到哪个 CPU 上。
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

#### TaskControl::stop_and_join

1. `stop_and_join_epoll_threads`：暂停 epoll threads。
2. 将 tag 中的组数设置为 0，从而关闭获取任务的入口。
3. 调用每个 tag 下的 `ParkingLot.stop`。
4. 向每个 pthread worker 发送中断，让阻塞的 worker 能检查到当前已停止的状态。
5. 逐个执行 `pthread_join`。

## ParkingLot

`ParkingLot` 是对 futex 的使用封装。1 个 tag 中默认有 4 个 `ParkingLot`，tag 中的每个 group 都会被分配 1 个 `ParkingLot`，也就是说 1 个 `ParkingLot` 可能被 n 个 group 共享。

当 pthread worker 没有可运行的 bthread 时，会通过 `ParkingLot` 进入睡眠；当其他 pthread worker 向当前 pthread worker 投递任务时，会通过 `ParkingLot` 把当前 pthread worker 唤醒。

核心字段是 `_pending_signal`，它的含义是一个带停止标志的通知版本号，记录 signal 唤醒的次数：

```text
高 31 位：signal 计数，每次 signal(n) 加 2n
最低位  ：stop 标志，stop() 把它置 1
```

### wait

```cpp
void wait(const State& expected_state) {
  if (get_state().val != expected_state.val) {
    return;
  }

  if (!_no_signal_when_no_waiter) {
    futex_wait_private(&_pending_signal, expected_state.val, NULL);
    return;
  }

  _waiter_num.fetch_add(1, butil::memory_order_relaxed);
  butil::atomic_thread_fence(butil::memory_order_seq_cst);
  if (_pending_signal.load(butil::memory_order_relaxed) == expected_state.val) {
    futex_wait_private(&_pending_signal, expected_state.val, nullptr);
  }
  _waiter_num.fetch_sub(1, butil::memory_order_relaxed);
}
```

1. fast path：第一步先判断 `_pending_signal` 和传入的参数是否一致。如果不一致，说明执行期间 `ParkingLot` 在其他地方调用了 `signal` 或 `stop`，可能有任务来了，所以不需要睡眠，pthread 返回去检查队列。
2. 未开启 `_no_signal_when_no_waiter`：这是大多数情况，`futex_wait` 进入睡眠。
3. 开启 `_no_signal_when_no_waiter`：执行 futex 的 waiter 优化做法。

#### _no_signal_when_no_waiter 是什么

开启后，当 `ParkingLot` 上没有正在等待的 worker 时，`signal()` 就不调用 `futex_wake` 去唤醒谁。这是 futex 的常见优化做法。

### signal

增加 `_pending_signal` 计数，然后通过 `futex_wake` 唤醒等待的 pthread。

```cpp
int signal(int num_task) {
  _pending_signal.fetch_add((num_task << 1), butil::memory_order_release);
  if (_no_signal_when_no_waiter) {
    butil::atomic_thread_fence(butil::memory_order_seq_cst);
    if (_waiter_num.load(butil::memory_order_relaxed) == 0) {
      return 0;
    }
  }
  return futex_wake_private(&_pending_signal, num_task);
}
```

### 内存序

关于内存序，将在 futex 文章中说明。

## TaskGroup

每个 `TaskGroup` 中含有：

1. 1 个本地工作窃取队列 `_rq`：保存当前 worker 投递的任务。
2. 1 个远程队列 `_remote_rq`：保存其他 worker 投递的任务。
3. 1 个栈 `ContextualStack`：当前 pthread worker 上的 bthread 都用这个栈来运行。
4. 1 个 `TaskMeta`：元数据。

### TaskGroup::init

1. 初始化 2 个队列。
2. 初始化 pthread worker 的主工作栈 `ContextualStack`。
3. 初始化 pthread worker 的主 `TaskMeta`。

### TaskGroup::run_main_task

pthread worker 运行的主循环：

```cpp
while (wait_task(&tid)) {
  sched_to(&dummy, tid);

  if (_cur_meta->tid != _main_tid) {
    task_runner(1);
  }
}
```

1. `wait_task`：从本地、远程队列中获取下一个 bthread；都没有的话去其他 group 偷；如果还是没有，则 pthread 进入 `ParkingLot` 睡眠。
2. `sched_to`：切换到对应的 bthread 上运行。
3. 返回后，处理直接运行在 main stack 上的 bthread 任务。正常情况下 bthread 应该在自己的栈上运行，少数任务使用 pthread 的栈。

### TaskGroup::wait_task

睡眠，被唤醒后调用 `steal_task` 取任务：

```cpp
bool TaskGroup::wait_task(bthread_t* tid) {
  do {
    if (_last_pl_state.stopped()) {
      return false;
    }
    _pl->wait(_last_pl_state);
    if (steal_task(tid)) {
      return true;
    }
  } while (true);
}
```

### TaskGroup::steal_task

先检查 `remote_rq` 中是否有任务，没有的话再去同 tag 的其他 group 中偷取任务。

```cpp
bool steal_task(bthread_t* tid) {
  if (_remote_rq.pop(tid)) {
    return true;
  }
  _last_pl_state = _pl->get_state();
  return _control->steal_task(tid, &_steal_seed, _steal_offset);
}
```

注意，这里没有从本地队列中取任务执行，是因为本地队列的任务处理被放在了 `sched` 中。

### TaskGroup::sched / ending_sched

bthread 主动让出执行时（`bthread_yield`），会调用 `sched` 从本地队列取下个 bthread 运行；bthread 执行结束时，会调用 `ending_sched`，原理一样：

```cpp
void TaskGroup::sched(TaskGroup** pg) {
  TaskGroup* g = *pg;
  bthread_t next_tid = 0;
#ifndef BTHREAD_FAIR_WSQ
  const bool popped = g->_rq.pop(&next_tid);
#else
  const bool popped = g->_rq.steal(&next_tid);
#endif
  if (!popped && !g->steal_task(&next_tid)) {
    next_tid = g->_main_tid;
  }
  sched_to(pg, next_tid);
}
```

## TaskMeta

`TaskMeta` 保存 bthread 或 pthread worker 运行的各种数据，其中有：

1. bthread 的 tid。
2. worker tid：运行当前 bthread 的 pthread worker 的 ID。
3. status：比如就绪、挂起、结束等等。
4. 用户任务 `fn`、参数 `arg`。
5. `bthread_attr_t`：记录栈类型、tag 等。
6. `ContextualStack*`：bthread 或 pthread worker 的执行栈。

## butex

butex 是 bthread 层面的 futex。它提供类似 futex 的 `butex_wait` 和 `butex_wake` 来控制 bthread 的睡眠和唤醒；butex 没有真正进入内核，只是在 bthread 层面进行控制。

### 数据结构

```cpp
struct ButexWaiter : public butil::LinkNode<ButexWaiter> {
  bthread_t tid;                        // 0 表示 pthread；非 0 表示 bthread
  butil::atomic<Butex*> container;      // 当前挂在哪个 butex 上，nullptr 表示已出队
};

struct ButexPthreadWaiter : public ButexWaiter {
  butil::atomic<int> sig;
};

struct ButexBthreadWaiter : public ButexWaiter {
  TaskMeta* task_meta;
  TimerThread::TaskId sleep_id;
  WaiterState waiter_state;
  int expected_value;
  Butex* initial_butex;
  TaskControl* control;
  const timespec* abstime;
};

typedef butil::LinkedList<ButexWaiter> ButexWaiterList;

struct Butex {
  butil::atomic<int> value;      // 给用户使用的 32 位值
  ButexWaiterList waiters;       // 等待者链表
  FastPthreadMutex waiter_lock;  // 保护 waiters 链表
};
```

一个 butex 上有若干 waiter，这些 waiter 可以是 bthread 或 pthread：

```text
Butex（一条 cacheline）
├── value = 状态字
├── waiter_lock
└── waiters: [ButexBthreadWaiter A] <-> [ButexPthreadWaiter P] <-> [ButexBthreadWaiter B]
                  │                            │                           │
             task_meta_A                  sig（futex 地址）            task_meta_B
             sleep_id                     tid = 0                    sleep_id
             waiter_state                                              waiter_state
             ...
```

### API

| 原语            | 作用                                                                                                                                                                  |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `butex_create`  | 从对象池分配一个 32 位、单进程内使用的同步字，返回可当作 `atomic<T>*` 使用的指针                                                                                      |
| `butex_destroy` | 归还对象池；不能在有并发 wait/wake 时随意销毁                                                                                                                         |
| `butex_wait`    | 如果 `*butex == expected`，挂起当前 bthread 或 pthread；否则立即返回 `EWOULDBLOCK`；成功被唤醒返回 0，超时返回 `ETIMEDOUT`，被中断返回 `EINTR`                         |
| `butex_wake`    | 最多唤醒等待队列头部 1 个等待者，返回实际唤醒数                                                                                                                        |
| `butex_requeue` | 唤醒 `butex1` 上最多 1 个等待者，并把其余等待者转移到 `butex2` 的等待队列                                                                                              |

还有一些其他原语，上面几个已经包含了核心功能。

### 创建、销毁

创建和销毁很简单，就是从对象池获取、归还 butex。

### butex_wait

1. fast path：检查 `Butex::value` 字段是否与参数一致。一致就进入等待，不一致就返回，因为可能期间已经发生了唤醒事件。
2. 如果当前是 pthread，那么走 `butex_wait_from_pthread`。
3. 如果是 bthread，在当前函数栈帧上创建 `ButexBthreadWaiter`。
4. 在所在的 `TaskGroup` 注册一个回调 `wait_for_butex`。
5. 然后调用 `sched` 切换到下一个 bthread；切换完成后，调度器会执行回调 `wait_for_butex`。
6. `wait_for_butex` 中将上一个 butex 插入等待队列。

#### wait_for_butex

1. 在 `waiter_lock` 上上锁。
2. 再次检查 value 是否变化。如果变化，就标记状态为 `WAITER_STATE_UNMATCHEDVALUE`，不睡眠；否则加入到 `Butex::waiters` 中。

#### butex_wait_from_pthread

和 bthread 等待的区别是，最后会调用 `futex_wait` 真正睡眠。

### butex_wake

1. fast path：检查 waiter 数量是否为 0，是的话直接返回。
2. 从队头摘下一个 waiter，根据类型分别处理：
   1. pthread：调用 `futex_wake`。
   2. bthread：如果和当前 bthread 在同一组，那么直接切换到刚被唤醒的 bthread 去执行；否则把 bthread 放到目标组的远程队列中。

## countdown_event

`CountdownEvent` 是 butex 最简单的用例，是一个倒计时器：初始化计数，多个线程各自完成时把计数减一，等待者阻塞到计数变成 0 才继续。它适合等待 N 个操作全部完成。

```cpp
int CountdownEvent::wait() {
  _wait_was_invoked = true;
  for (;;) {
    const int seen_counter =
      ((butil::atomic<int>*)_butex)->load(butil::memory_order_acquire);
    // 检查计数是否归 0
    if (seen_counter <= 0) {
      return 0;
    }
    // 未归 0 就继续等待
    if (butex_wait(_butex, seen_counter, nullptr) < 0 &&
        errno != EWOULDBLOCK && errno != EINTR) {
      return errno;
    }
  }
}

void CountdownEvent::signal(int sig, bool flush) {
  void* const saved_butex = _butex;
  const int prev = ((butil::atomic<int>*)_butex)
    ->fetch_sub(sig, butil::memory_order_release);
  if (prev > sig) {
    return;
  }
  butex_wake_all(saved_butex, flush);
}
```

## 提问

### bthread 是独立栈还是共享栈？

是独立栈，每个 bthread 有自己的小 stack，并且 pthread worker 也有自己的独立栈。

stack 是从栈池中获取的，可以被复用。

### 工作队列满了怎么办？

创建 bthread 的线程会等待，直到工作队列有空间。

### 工作队列为空了怎么办？

pthread worker 会进入睡眠，其他 pthread worker 来投递任务的时候会被唤醒。

### 工作队列原理是 chase-lev deque，当前 pthread 睡眠的话，怎么投递任务？

pthread worker 睡眠后，其他 pthread worker 来投递任务的时候会唤醒当前 pthread worker。唤醒后，worker 可能会执行 `epoll_wait` bthread，此时产生的读写任务会投递到自己的队列中。
