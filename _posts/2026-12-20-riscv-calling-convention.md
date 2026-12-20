---
title: risc-v calling convention与各种切换
date: 2026-12-20 22:02:02 +0800
categories: [操作系统]
tags: [RISC-V, "calling convention", 上下文切换, 内核, 协程]
media_subpath: /assets/img/posts/riscv-calling-convention
---

## calling convention 定义

调用约定规定函数调用发生时，寄存器、栈指针和返回地址等上下文由谁负责保存和恢复。

![RISC-V 寄存器调用约定](image-20261023192111811.png){: .w-50 }

1. Caller-saved：Callee 可以随意修改。Caller 如果调用后还要使用某个值，必须在调用前保存，调用后恢复。
2. Callee-saved：Callee 如果修改了这类寄存器，必须在修改前保存原值，返回前恢复，使 Caller 察觉不到修改。

`s0-s11` 这些寄存器主要是用来长期保存数据的。

## 为什么搞成 Caller + Callee 双方保存，由其中一方保存所有的寄存器不行吗？

这是一种代价分摊。Caller 通常知道哪些值在调用后仍然存活，Callee 知道自己实际修改了哪些寄存器。双方分别保存自己掌握信息的那部分，可以避免其中一方无条件保存全部寄存器。

### 全部由 Caller 保存

所有普通寄存器都由 Caller 负责。Caller 需要在每次调用前，按最坏情况保存所有调用后仍会使用的值。

缺点：

1. Caller 保存寄存器开销更大，可能保存哪些不需要被保存的寄存器（即使 Callee 根本不修改某个寄存器，Caller 也需要保存它）。

优点：

1. Callee 不需要保存普通寄存器，Leaf Function 和短函数可以非常轻量。
2. 如果 Caller 在调用点没有活跃的 Caller-saved 值，就几乎不需要保存。

### 全部由 Callee 保存

Callee 需要保证所有被它修改的寄存器在返回时恢复原值。

Callee 并不知道 Caller 后续还会用哪些寄存器。如果某些寄存器不会被 Caller 在后续使用，那 Callee 也就没有必要保存，这样看来，全部由 Callee 保存的开销更大。

缺点：

1. 短函数和频繁调用的 Leaf Function 会付出固定的保存成本（短函数或 Leaf Function 中使用的 `t0-t6` 每次都需要保存）。

优点：

1. Caller 可以把长期变量稳定地放在寄存器中跨调用使用。
2. Callee 如果完全没有修改某个寄存器，Caller 就不需要为它付出保存成本。

## 一个寄存器究竟是由 Caller 还是 Callee 保存

### Caller-saved

#### a0-a7

`a0-a7` 用于传递整数参数，其中 `a0/a1` 用于整数返回值。

Caller 把参数放入这些寄存器，调用结束后通常不再关心原来的参数值。Callee 则可以继续把它们作为临时寄存器使用。

返回值也必须写入 `a0/a1`。如果要求 Callee 保持 `a0/a1` 原值，就会和返回结果发生冲突。因此返回寄存器必须允许 Callee 修改。

#### t0-t6

`t0-t6` 用于保存生命周期较短的中间结果或临时量。

临时量通常不会跨越函数调用使用。如果 Callee 还必须保存这些寄存器，就会为 Caller 很可能已经不再需要的数据付出成本。

一个加法的例子。

在 Caller-saved 约定下，简单函数可以直接使用临时寄存器：

```asm
add:
    lw   t0, 0(a0)
    addi a0, t0, 1
    ret
```

如果 `t0` 是 Callee-saved，则必须增加保存和恢复：

```asm
add:
    addi sp, sp, -16
    sd   t0, 0(sp)

    lw   t0, 0(a0)
    addi a0, t0, 1

    ld   t0, 0(sp)
    addi sp, sp, 16
    ret
```

#### ra

`ra` 表示返回地址。

如果由 Callee 负责保存，A 函数调用 B 函数，B 返回的时候，`ra` 就被设置成了 A 的返回地址，这是错误的。

### Callee-saved

#### sp

把 `sp` 作为 Callee-saved 寄存器是很自然的，有点类似于 C++ 的 RAII。在函数中使用 `sp` 时，会先减小 `sp` 的值，最后再增加 `sp` 的值，保证调用完成后 `sp` 的值不变，所以也就不需要 Caller 保存了。

改成 Caller 保存 `sp` 实际上有点多余，因为 Callee 内部使用 `sp` 时，还是需要先减小 `sp` 的值，然后再增大。

#### s0-s11

这些寄存器常用来保存“调用后仍然需要”的长期值。

这个长期值通常是对于 Caller 来说的。对于 Callee，因为执行完就结束了，并不会保存什么内容到 `sx` 寄存器中，所以如果由 Callee 负责保存 `sx`，因为 Callee 不怎么修改 `sx`，需要保存的就很少；如果由 Caller 保存，每次调用函数前都需要保存更多的寄存器。

## 用户态和内核态切换

1. 对于异步中断和异常：陷入内核可能发生在任意指令之间，运行时无法在切换点插入保存上下文的代码。即使分成 Caller 和 Callee 分别保存，内核也不知道哪些寄存器后面还会被使用，只能按最坏情况保存全部寄存器，所以没有分成 Caller 和 Callee 的必要。
2. 对于同步系统调用：理论上可以采用 Caller / Callee 分工，用户态保存 Caller 寄存器，内核态保存 Callee 寄存器；但内核通常仍然保存完整的 Trap Frame，因为在进入内核态的入口处需要统一处理中断、异常、系统调用、信号、调试和调度，所以实现一般也不会分成 Caller / Callee 分工保存。

Caller / Callee 分工依赖一个前提：切换发生在编译时已知的函数调用边界。

## 内核线程切换

### 流程

线程 A 切换为线程 B 的流程通常是：调用 `schedule()` 函数，这个函数中先选择下一个执行线程 B，然后调用 `switch` 进行真正的切换：

```cpp
void schedule() {
  // 选择下一个线程 B
  // 调用 switch 前，caller-saved 寄存器会被自动保存
  switch();
  // L1 -> switch 后的第一条指令
}

void switch() {
  // 保存机器中 A 的上下文，只需保存 callee-saved 寄存器中的值
  // 恢复 B 的 callee-saved 寄存器到机器中
  // 跳转到 B 的 L1 指令继续执行
}
```

### Caller-saved 寄存器为什么不用手动保存

其实需要保存 `ra` 的值，其他的 Caller-saved 寄存器都不需要保存：

1. `schedule` 中用到的 Caller-saved 寄存器会在调用 `switch` 前被自动保存。
2. `switch` 中仅仅做上下文的保存和切换，其中并没有跨调用使用的 Caller-saved 寄存器，所以也就不需要保存了。当线程恢复执行时，会从 `switch` 中的最后一条跳转指令开始执行，这条跳转指令会回到 `schedule`，这个过程中只涉及 PC。
3. `schedule` 中保存的 `ra` 是 `schedule` 执行完之后跳回的地址，而线程切换完之后，应该跳回的是 `schedule` 内部 `switch` 后的第一条指令 L1。这个地址没有被自动保存，所以需要我们手动保存。

### Callee-saved 寄存器为什么要手动保存

Callee-saved 寄存器如果在跳转前没有被手动保存，保存操作只能交给下一个线程 B 完成。即使 B 保存了 Callee-saved 寄存器，下次再切换线程也不一定会切换回线程 A，这个时候 B 保存的 A 的 Callee-saved 寄存器就无法恢复了。

核心原因：函数调用是对称的，函数 A 调用了函数 B，B 一定会返回到 A；而线程切换是非对称的，线程 A 切换到 B，B 不一定会切换回 A，也就无法保证 A 的 Callee-saved 寄存器能被 B 恢复。

## 协程切换

协程切换也是同理，在上下文切换的时候要保存 Callee-saved 寄存器和 `ra`。
