---
title: "行为树知识地图与 Tick 驱动模型（A1）"
published: 2026-12-17
description: "行为树没有线程也没有时钟，靠主循环反复 tick 驱动。从 tickRoot 入口、节点内部执行流水线、五种状态到根节点复位，建立整套知识的地基。"
image: ""
tags: ["行为树", "BehaviorTree.CPP", "C++", "机器人"]
category: 行为树专题
slug: behavior-tree-tick-model
series: "行为树知识图谱 · BehaviorTree.CPP v4"
seriesOrder: 1
draft: false
lang: "zh-CN"
---

## 关于这个系列

这份系列基于本地仓库 `d:\gitHub_project\BehaviorTree.CPP`（BehaviorTree.CPP v4）的源码逐题核对整理。所有结论均可在仓库中找到对应实现。

每个知识点包含四块：

1. **一句话结论** —— 先记住这一句；
2. **机制** —— 为什么是这样，配源码；
3. **图示** —— Mermaid 图，用于建立结构直觉；
4. **常见误区** —— 讨论中实际踩过的坑。

**建议阅读顺序**：先看知识地图，再按 A1 → A12 顺序读。A1 是地基，后面所有结论都是它的推论。

> **贯穿全系列的一条主线**
> 行为树没有全局状态：**它每帧从根重新推导一条执行路径，把"进度"分散存放在各个节点的成员变量里**。
> 记住这一句，A 组所有问题（记忆性、可打断性、响应式、性能开销）都能自己推出来。

## 知识地图

```mermaid
flowchart TD
    ROOT["行为树基础理论 A 组"] --> A1["A1 Tick 驱动模型<br/>地基"]
    ROOT --> CTL["控制节点语义"]
    ROOT --> DATA["数据与接口"]
    ROOT --> COMP["对比与设计"]

    A1 --> A2["A2 Sequence vs ReactiveSequence"]
    A1 --> A4["A4 Parallel / ParallelAll"]
    A2 --> A3["A3 Fallback / 优先级抢占"]
    A3 --> A12["A12 响应式 reactive"]
    A2 --> A12

    CTL --> A5["A5 装饰器家族<br/>Retry / Repeat / Delay / Timeout / Inverter"]
    CTL --> A9["A9 条件节点 vs 动作节点"]
    A9 --> A10["A10 前置/后置条件<br/>_skipIf / _while / _post"]

    DATA --> A6["A6 黑板<br/>分层共享数据"]
    A6 --> A7["A7 端口机制<br/>Input / Output / InOut"]
    A7 --> A8["A8 XML 格式<br/>TreeNodesModel / SubTree / include"]

    COMP --> A11["A11 行为树 vs FSM / HFSM"]

    A2 --> EX1["番外：同步 vs 异步节点"]
    EX1 --> EX2["番外：AsyncSequence 到底有什么用"]
    A6 --> EX3["番外：跨树共享黑板"]
```

## A1 · Tick 驱动模型

> **本节推导线**：树没有线程，谁在驱动它？→ 只有一个 tickRoot 入口 → 那一个节点被 tick 时内部发生了什么？→ 节点返回什么状态？→ 最特殊的是哪个？→ 一轮结束后树去哪了？→ 为什么选轮询不选事件驱动？

**第 1 步：树没有线程，谁在驱动它？**

行为树没有自己的线程、没有内部时钟。它"动"起来的唯一原因，是你的主循环每次调用 `tickRoot()`。而 `tickRoot()` 里只有一行核心逻辑（`src/bt_factory.cpp`）：

```cpp
NodeStatus status = rootNode()->executeTick();   // 树本身不"动"
```

所以第一步先立住一个结论：**主循环才是发动机，树只是被反复驱动的"状态推导器"。**

**第 2 步：一个节点被 tick 时，内部发生了什么？**

`executeTick()` 是每个节点的统一包装器（`src/tree_node.cpp`），它把一次 tick 串成一条流水线：

```text
checkPreConditions()  ──►  你的 tick()  ──►  checkPostConditions()  ──►  setStatus()
  可能改写状态            状态的主要来源      完成态时执行脚本        存入 _p->status
```

```mermaid
flowchart TD
    MAIN["主循环<br/>tickWhileRunning / tickOnce"] --> ROOT["rootNode()->executeTick()"]
    ROOT --> PRE["checkPreConditions()"]
    PRE -->|"短路"| POST
    PRE -->|"放行"| TICK["节点的 tick()"]
    TICK --> POST["checkPostConditions()"]
    POST --> SET["setStatus(new_status)<br/>SKIPPED 除外"]
    SET --> RET["返回状态给父节点"]
    RET --> BUB["状态沿调用栈冒泡"]
    BUB --> MAIN
```

注意顺序：状态的主要来源是**你写的 `tick()` 的返回值**，前置/后置条件只是"可能改写"它（详见 [A10 · 前置/后置条件](/posts/behavior-tree-conditions-guards/)）。状态产生后，沿调用栈原路"冒泡"回根。

**第 3 步：节点返回什么？—— 五种状态**

| 状态 | 何时出现 | 关键细节 |
|---|---|---|
| `IDLE` | 初始态；`halt` 或整轮结束后恢复 | **节点不允许主动返回 IDLE**（抛 `LogicError`）；`setStatus(IDLE)` 也被拒绝，必须用 `resetStatus()` |
| `RUNNING` | 动作没做完 | **唯一跨帧存活的状态**；下个 tick 会重新进入这个节点 |
| `SUCCESS` / `FAILURE` | 叶子完成，或控制节点聚合 | 完成态；`tickRoot` 收到后立刻复位根节点 |
| `SKIPPED` | 被前置条件跳过 | **不落地**：不调 `setStatus`，节点内部保持 IDLE |

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RUNNING: tick 返回 RUNNING
    IDLE --> SUCCESS: tick 返回 SUCCESS
    IDLE --> FAILURE: tick 返回 FAILURE
    IDLE --> SKIPPED: _skipIf 为真<br/>不落地, 内部仍 IDLE
    RUNNING --> RUNNING: 下个 tick 继续
    RUNNING --> SUCCESS: 完成
    RUNNING --> FAILURE: 失败
    RUNNING --> IDLE: 被 halt 或 _while 变假
    SUCCESS --> IDLE: resetStatus
    FAILURE --> IDLE: resetStatus
    SKIPPED --> IDLE: 保持 IDLE, 下帧重判
```

**第 4 步：五种里最特殊的是哪个？—— `SKIPPED`**

看状态机图里 SKIPPED 那条自环就明白了：它不像 SUCCESS/FAILURE 那样"落地"成节点的存储状态。

> **关键点：`SKIPPED` 是"通信态"不是"存储态"**
> `executeTick` 把 SKIPPED 返回给父节点，但**不会**写进节点自己的 `status`，节点内部保持 IDLE。
> 后果：被 `_skipIf` 跳过的节点，下一帧仍是 IDLE，会**重新求值条件**。
> 这正是它"每帧重判"的来源（A10 会反复用到这个性质）。

**第 5 步：一轮结束后，树去哪了？**

根节点一旦返回完成态（SUCCESS/FAILURE），`tickRoot` 只做一件事：

```cpp
if(isStatusCompleted(status)) {
    rootNode()->resetStatus();      // 只复位根节点自己
}
```

> **关键点：`resetStatus()` 只改自己的 `_p->status`**
> 它不递归、不碰孩子、更不碰 `current_child_idx_`。
> 所以"整棵树从零开始"并不是框架保证的，而是**各控制节点自己写的清零逻辑**——这正是下一篇 [A2 · Sequence vs ReactiveSequence](/posts/behavior-tree-control-nodes/) 里 `Sequence` 和 `SequenceWithMemory` 分歧的根源。

**第 6 步：为什么是轮询，而不是事件驱动？**

推到这一步自然会问：这种"每帧从根走一遍"的轮询，为什么值得选？

| 轮询的收益 | 说明 |
|---|---|
| **可预测** | 每个 tick 边界是一致快照，日志可逐帧回放 |
| **无重入** | 单线程 tick，不存在"执行到一半被事件打断" |
| **打断自然** | reactive 节点下个 tick 重评即可，不需要中断机制 |

| 轮询的代价 | 说明 |
|---|---|
| **延迟下限** | 最坏响应 = 一个 tick 周期 |
| **空转** | 没事也要走一遍 |
| **重复求值** | 条件节点被反复执行 |
| **电平而非边沿** | 短于周期的脉冲会被漏掉，需自己维护"上次值" |

所以 BT.CPP 实际是**混合模型**：轮询做骨架，`wake_up_` 事件做加速（`tickRoot` 内层循环里，若有唤醒信号则立即再 tick 一次，不必等下一个周期）。"事件"在这里只是缩短延迟的手段，不是驱动方式。

**收敛：一句话记住**

> 行为树没有全局状态：它每帧从根重新推导一条执行路径，把"进度"分散存放在各节点的成员变量里。主循环是发动机，tick 是传动，节点的状态是记忆。

**易错点**

- 误以为"行为树完全无状态" → 准确说法是**控制流无全局状态，但节点有局部状态**。
- 误以为"一次 tick 会遍历整棵树" → 只走一条实际路径，遇 RUNNING/FAILURE 立刻短路。
