---
title: 线程模型对比
date: 2026-12-15 00:33:13 +0800
categories: [brpc]
tags: [线程模型, Reactor, bthread, "C++", RPC]
---

| 模型                    | 映射关系                         | 优点                                                         | 缺点                                                         | 适用场景                                                     |
| ----------------------- | -------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 连接独占线程/进程       | 1 连接 -> 1 线程/进程            | 实现最简单；阻塞 IO 天然可用；多线程/多进程可并行；隔离性好  | 栈和内核资源浪费；上下文切换成本高；扩展受 C10K 限制         | 低并发连接；阻塞式传统服务；第三方阻塞库多；实现简单优先     |
| 单线程 Reactor          | N 连接 -> 1 线程 -> 1 event loop | 无线程竞争；锁少；实现相对简单；cache locality 好；适合大量连接 | 只能用 1 个核；一个慢回调/阻塞调用卡住全部连接；业务回调必须短且非阻塞 | 纯网络转发、静态文件服务、轻量代理、大量连接但每请求很短     |
| N:1 用户线程            | N 任务 -> 1 OS 线程              | 上下文切换便宜；大量任务；单线程数据竞争少；cache 友好；同步风格 | 只能使用 1 个核；任务若不主动让出会卡住                      | 非阻塞 IO 服务；严格协作式任务；多进程扩展模型               |
| 多线程 Reactor + worker | 1 事件线程 + W worker            | 可用多核；阻塞回调只占用一个 worker；容易做线程池和队列      | 全局队列/锁竞争；跨线程 cache 迁移；callback/状态机复杂；worker 全阻塞仍停摆；线程数需要调优 | 通用 RPC、网关、业务中混有同步等待和阻塞操作的网络服务       |
| M:N 用户线程            | M 用户任务 -> N worker pthread   | 任务创建便宜；可使用多核；同步代码风格；某个任务阻塞可让出 worker；本地队列和 work stealing 提高扩展性 | 调度器复杂；阻塞系统调用可能占住 worker；TLS、锁、信号、第三方库兼容性复杂；调试和栈追踪困难 | 高并发 RPC、大量同步等待、请求数远大于核数、业务代码希望保持同步风格 |

| 能力           | 连接独占线程                 | 单线程 Reactor       | N:1                   | 多线程 Reactor                       | M:N                                 |
| -------------- | ---------------------------- | -------------------- | --------------------- | ------------------------------------ | ----------------------------------- |
| 多核利用       | 可以，按线程并行             | 不可以，单核         | 不可以，单核          | 可以                                 | 可以                                |
| 阻塞 IO 友好   | 很好                         | 很差                 | 很差                  | 中等，可能占住 worker                | 中等，最好使用 bthread 原语         |
| 超大量连接     | 差                           | 好                   | 好                    | 好                                   | 好                                  |
| 超大量等待任务 | 差                           | 依赖异步写法         | 好                    | 中等                                 | 好                                  |
| 上下文切换成本 | 内核线程切换                 | 事件回调，无任务切换 | 用户态 Fiber 切换，低 | 内核线程 + 队列切换                  | 用户态调度，通常比线程便宜          |
| 编程风格       | 同步阻塞                     | 回调/事件驱动        | 同步协程式            | 回调 + worker                        | 同步 bthread 风格                   |
| 数据竞争       | 按线程隔离，但共享状态仍需锁 | 少                   | 单线程内少            | 多                                   | 多，任务可能迁移                    |
| 调试难度       | 低                           | 低到中               | 中                    | 中到高                               | 高                                  |
| 实现复杂度     | 低                           | 中                   | 高                    | 中                                   | 很高                                |
| 典型代表       | -                            | libevent、libev      | Boost.Fiber           | Boost.Asio + worker、多数 RPC 线程池 | brpc bthread、Go runtime 类线程模型 |

## 单线程 Reactor

一个线程一直执行循环，每次使用 `poll` 等 IO 多路复用函数注册 fd 监听事件，当事件发生，就调用对应的处理回调函数：

```cpp
std::vector<pollfd> fds{{listen_fd, POLLIN, 0}};

while (poll(fds.data(), fds.size(), -1) > 0) {
    for (size_t i = 0; i < fds.size(); ++i) {
        if (!(fds[i].revents & POLLIN)) continue;

        if (fds[i].fd == listen_fd) {
            int fd = accept(listen_fd, nullptr, nullptr);
            fds.push_back({fd, POLLIN, 0});
        } else {
            char buf[4096];
            ssize_t n = recv(fds[i].fd, buf, sizeof(buf), 0);
            if (n > 0) send(fds[i].fd, buf, n, 0);
        }
    }
}
```

静态文件服务：文件直接存放在本地、对外仅提供文件的服务器，这种服务器的接口耗时主要花在 IO 上，单线程 Reactor 适合这里主要是因为这种服务的逻辑简单，不过 IO 仍然可能阻塞，可能需要 `sendfile` 等零拷贝的方法。

## 多线程 Reactor

一个线程运行循环，当事件发生，由若干个 worker 线程调用对应的处理回调函数进行处理，通常通过队列来传递任务：

```cpp
std::mutex mu;
std::condition_variable cv;
std::queue<std::function<void()>> jobs;

auto worker = [&] {
  for (;;) {
    std::function<void()> job;
    {
      std::unique_lock<std::mutex> lock(mu);
      cv.wait(lock, [&] { return !jobs.empty(); });
      job = std::move(jobs.front());
      jobs.pop();
    }
    job();
  }
};

for (int i = 0; i < 4; ++i) std::thread(worker).detach();
while (poll(&pfd, 1, -1) > 0) {
  if (pfd.revents & POLLIN) {
    int c = accept(listen_fd, nullptr, nullptr);

    {
      std::lock_guard<std::mutex> lock(mu);
      jobs.push([c] {
        char buf[4096];
        ssize_t n = recv(c, buf, sizeof(buf), 0);
        if (n > 0) send(c, buf, n, 0);
      });
    }
    cv.notify_one();
  }
}
```

## N:1 线程

```cpp
#include <boost/fiber/all.hpp>

void task(int id) {
  std::cout << id << ": start\n";
  boost::this_fiber::sleep_for(std::chrono::milliseconds(5));
  std::cout << id << ": end\n";
}

int main() {
  boost::fibers::fiber a(task, 1);
  boost::fibers::fiber b(task, 2);

  a.join();
  b.join();
}
```

## M:N 线程

```cpp
#include <bthread/bthread.h>

void* task(void*) {
  for (int i = 0; i < 3; ++i) {
    std::cout << bthread_self() << "\n";
    bthread_usleep(1000);
  }
  return nullptr;
}

int main() {
  bthread_setconcurrency(2); // 内核级线程数 2

  bthread_t tids[10]; // 用户级线程数 10
  for (auto& tid : tids) {
    bthread_start_background(&tid, nullptr, task, nullptr);
  }
  for (auto tid : tids) {
    bthread_join(tid, nullptr);
  }
}
```
