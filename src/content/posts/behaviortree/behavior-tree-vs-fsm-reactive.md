---
title: "行为树 vs FSM/HFSM 与响应式的本质（A11–A12）"
published: 2026-12-17
description: "状态存放方式决定了 BT 与 FSM 的根本差异，HFSM 也抹不平；以及 reactive 到底指什么、为何与异步正交、买响应式要付出什么代价。"
image: ""
tags: ["行为树", "BehaviorTree.CPP", "FSM", "架构设计"]
category: 行为树专题
slug: behavior-tree-vs-fsm-reactive
series: "行为树知识图谱 · BehaviorTree.CPP v4"
seriesOrder: 5
draft: false
lang: "zh-CN"
---

> 本篇覆盖 A11–A12。控制节点语义见 [A2–A5 · 控制节点与装饰器](/posts/behavior-tree-control-nodes/)。

## A11 · 行为树 vs FSM / HFSM

> **本节推导线**：BT 和 FSM 最本质的差别是什么？→ HFSM 能把这个差别抹平吗？→ 那到底什么时候该选谁？→ 两者能共存吗？

**第 1 步：BT 和 FSM 最本质的差别是什么？**

一句话：FSM 的"我在哪"是**显式的全局变量**；BT 的"我在哪"是**每帧从根推导出来的、分散在各节点里的局部状态**。

| | FSM | BT |
|---|---|---|
| 状态存放 | 一个全局当前状态指针 | 分散在各节点的成员变量 |
| 转移 | 显式枚举每条边 | 由控制节点组合语义决定 |
| 条件求值 | 转移瞬间算一次 | 默认每帧重评（reactive） |
| 并发 | 同一时刻只有一个状态 | 多分支可同时 RUNNING |
| 加新行为 | 要检查所有入边/出边 | 加一个分支或子树 |
| 开销 | 一次 switch | O(路径深度) + 条件重评 |

**第 2 步：HFSM 能把这个差别抹平吗？**

HFSM 是 FSM 阵营的反方辩护：

```mermaid
flowchart TD
    R["Robot"] --> I["Idle"]
    R --> S["Standing"]
    R --> W["Walking"]
    R --> E["Emergency<br/>任何状态都可跳入"]
    W --> W1["Normal"]
    W --> W2["Avoiding"]
```

层次分解把 N×M 的转移矩阵拆成"每层各自的小矩阵"，急停这类全局事件只写一次。

> **但本质差别还在**：HFSM 仍然要求你**显式枚举所有状态和转移**；BT 只要求你描述"如何组合行为"，状态是推导出来的。

**第 3 步：那到底什么时候该选谁？**

| 选 FSM / HFSM | 选 BT |
|---|---|
| 状态少且明确（3~6 个） | 任务可分解成层次化步骤 |
| **转移关系本身是业务重点**（安全、协议、UI 流程） | 需要频繁调整优先级与抢占 |
| 需要形式化验证 / 认证 | 需要大量复用（SubTree） |
| 状态互斥语义强（安全状态机） | 需要运行时可视化 / 热改 |

**第 4 步：两者能共存吗？**

能，混合架构有三种形态：

```mermaid
flowchart TD
    subgraph F1["① FSM 在外，BT 在内（最常见）"]
        M["运控模式状态机"] --> M1["Standing → BT_A"]
        M --> M2["Walking → BT_B"]
        M --> M3["Emergency → BT_SafeStop"]
    end

    subgraph F2["② BT 在外，FSM 在内"]
        T["顶层任务树"] --> T1["Navigate 节点<br/>内部是导航状态机"]
        T --> T2["Dock 节点<br/>内部是对接状态机"]
    end

    subgraph F3["③ 全 BT，用子树立表达模式"]
        S1["Switch2/3/...<br/>按模式键分派"] --> S2["SubTree A"]
        S1 --> S3["SubTree B"]
    end
```

BT.CPP 原生支持第 ③ 种：`src/controls/` 下有 `switch_node.cpp`（`Switch2`~`Switch6`）、`if_then_else_node.cpp`、`while_do_else_node.cpp`、`try_catch_node.cpp`、`finally_node.cpp`。

> **判断标准**：模式之间的转移规则本身是业务重点 → FSM；模式只是"任务分类" → BT 的 Switch + 子树。

**收敛：一句话记住**

> FSM 把"我在哪"存成一个显式变量、显式枚举每条转移；BT 把"我在哪"推导出来、只描述"如何组合行为"。转移规则是业务重点选 FSM，只是任务分类选 BT。

**易错点**

- 误以为"BT 开销是遍历整棵树" → 是 **O(路径深度)**，扁平宽树反而快。
- 误以为"BT 一定比 FSM 好" → 简单明确的状态机更省事、更易验证。

## A12 · "响应式（reactive）"到底指什么

> **本节推导线**：reactive 这个词到底在说什么？→ 它和"异步"是一回事吗？→ 这条线在 A 组里贯穿了哪些地方？→ 买响应式，付出的是什么？

**第 1 步：reactive 这个词到底在说什么？**

一句话：**响应式 = 每个 tick 都重新评估前提条件是否仍然成立，并据此推翻上一帧做出的决定。**

它有三层含义：

```mermaid
flowchart TD
    R["reactive"] --> M1["① 控制节点的响应式<br/>ReactiveSequence / ReactiveFallback<br/>每帧从第 0 个孩子重评"]
    R --> M2["② 整棵树的响应性<br/>轮询模型保证：每帧重新看世界<br/>延迟上限 = 一个 tick 周期"]
    R --> M3["③ reactive ≠ 异步<br/>前者是重评策略<br/>后者是时间归属"]
```

**第 2 步：它和"异步"是一回事吗？**

| | 说的是什么 |
|---|---|
| **reactive** | **重评策略**：每帧是否重新判断前提 |
| **异步** | **时间归属**：tick 里干完，还是交还主循环 |

两者完全正交：可以有异步的 reactive 子树，也可以有同步的非响应式 `Sequence`。

**第 3 步：这条线在 A 组里贯穿了哪些地方？**

| 有记忆（认定前提仍有效） | 响应式（每帧重新确认） |
|---|---|
| `Sequence` | `ReactiveSequence` |
| `Fallback` | `ReactiveFallback` |
| `_skipIf`（启动时判一次） | `_while`（每帧判，可打断） |
| `SequenceWithMemory`（失败也保留进度） | ——（记忆的极端） |

> **规律：凡是有 reactive 版本的东西，它换掉的都是"确定性带来的性能"，买的是"对世界变化的即时反应"。**

**第 4 步：买响应式，付出的是什么？**

| 买到的 | 付出的 |
|---|---|
| 守卫失效立即中止动作 | 靠前的有副作用动作**每帧重复执行** |
| 高优先级可抢占（急停、避障） | 条件被**反复求值**，必须 O(1) |
| 行为紧跟世界状态 | 被抢占的分支**丢失进度**，恢复时从头开始 |

**收敛：一句话记住**

> 响应式 = 每帧重新确认前提、据此推翻上一帧的决定，贯穿 ReactiveSequence/ReactiveFallback/`_while`；它与"异步"正交，买即时反应、付性能与进度。

**易错点**

- 误以为 reactive = 异步 → 两者正交：reactive 是重评策略，异步是时间归属。
- 误以为有 reactive 版本就一定更好 → 它买即时反应，付的是条件反复求值 + 靠前动作每帧重跑 + 被抢占分支丢进度。
