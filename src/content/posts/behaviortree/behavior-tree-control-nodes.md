---
title: "控制节点与装饰器：从 Sequence 到 Retry（A2–A5）"
published: 2026-12-17
description: "Sequence 三种形态的记忆差异、Fallback 的优先级抢占、Parallel 的阈值语义，以及 Retry / Repeat / Delay / Timeout 五个装饰器的行为对比。"
image: ""
tags: ["行为树", "BehaviorTree.CPP", "C++", "机器人"]
category: 行为树专题
slug: behavior-tree-control-nodes
series: "行为树知识图谱 · BehaviorTree.CPP v4"
seriesOrder: 2
draft: false
lang: "zh-CN"
---

> 本篇覆盖 A2–A5。前置知识见 [A1 · Tick 驱动模型](/posts/behavior-tree-tick-model/)。

## A2 · Sequence vs ReactiveSequence

> **本节推导线**：为什么"依次执行孩子"要拆成两种节点？→ 差在"每帧从第几个孩子开始" → 那第三种 `SequenceWithMemory` 又是什么？→ 同样的树，三者表现有何不同？→ 实际怎么选？→ 最经典的坑是什么？

**第 1 步：为什么"依次执行孩子"要拆成两种节点？**

`Sequence` 和 `ReactiveSequence` 的 AND 语义完全相同（都是"孩子从左到右依次执行，全成功才成功"）。它们唯一的差别，藏在**每一帧从第几个孩子开始**：

- `Sequence`：记住进度（`current_child_idx_`），下帧从上次的位置续跑 → 快，但**不可打断**；
- `ReactiveSequence`：每帧从第 0 个孩子重评 → 慢，但**可抢占**。

这个差别看似微小，却决定了"前置条件失效时，正在跑的动作能不能被立刻停下"，所以值得单独拆开讲。

**第 2 步：其实有三种，不是两种**

| 节点 | 记忆进度 | 孩子 RUNNING | 孩子 FAILURE | `halt()` 后 |
|---|---|---|---|---|
| `Sequence` | `current_child_idx_` | 短路返回，下帧续跑该孩子 | **重置从头**（`resetChildren()` + `idx=0`） | 进度清零 |
| `SequenceWithMemory` | `current_child_idx_` | 同上 | **保留进度**，下次重试失败的那个孩子 | **进度不清零** |
| `ReactiveSequence` | 无 | `haltChild` 掉其他孩子 | 整体 FAILURE | 清 `running_child_` |

先看前两种，它们的控制流几乎一样，差别只在"失败分支"那一行：

```mermaid
flowchart TD
    subgraph S["Sequence（带记忆）"]
        S1["从 idx 开始"] --> S2{"孩子状态"}
        S2 -->|"RUNNING"| S3["短路返回 RUNNING<br/>idx 不变"]
        S2 -->|"SUCCESS"| S4["idx++"]
        S4 --> S5{"还有孩子?"}
        S5 -->|"是"| S2
        S5 -->|"否"| S6["SUCCESS + resetChildren"]
        S2 -->|"FAILURE"| S7["resetChildren + idx=0<br/>FAILURE"]
    end

    subgraph R["ReactiveSequence（每帧重评）"]
        R1["从 0 开始"] --> R2{"孩子状态"}
        R2 -->|"SUCCESS"| R3["下一个孩子"]
        R3 --> R2
        R2 -->|"RUNNING"| R4["halt 其他所有孩子<br/>返回 RUNNING"]
        R2 -->|"FAILURE"| R5["resetChildren<br/>整体 FAILURE"]
    end
```

> **关键点：`SequenceWithMemory` 的名字极具误导性**
> `Sequence` **也有**记忆。`WithMemory` 指的是"**失败后仍然保留记忆**"，更准确的名字应该是 `SequenceResumableOnFailure`。
> 真正"没记忆"的那个叫 `ReactiveSequence`。

**第 3 步：同样的树、同样的事件，三者表现有何不同？**

树 `[A, B, C]`，C 在第 3 轮失败：

```mermaid
sequenceDiagram
    participant L as 主循环
    participant S as Sequence
    participant M as SequenceWithMemory
    participant R as ReactiveSequence

    Note over L,R: 轮 1-2：三者行为相同
    L->>S: tick
    S-->>L: RUNNING（停在 B）
    L->>M: tick
    M-->>L: RUNNING（停在 B）
    L->>R: tick
    R-->>L: RUNNING（每轮重评 A，并 halt 其他人）

    Note over L,R: 轮 3：C 失败
    L->>S: tick
    S-->>L: FAILURE（idx 归零）
    L->>M: tick
    M-->>L: FAILURE（idx 仍为 2）
    L->>S: 轮 4 从 A 重新开始
    L->>M: 轮 4 只重试 C
```

看轮 4 的区别：`Sequence` 从头（重跑 A、B），`SequenceWithMemory` 只重试 C。这就是"失败时是否清零"带来的直接后果，也正是 [A1 第 5 步](/posts/behavior-tree-tick-model/) 埋下的伏笔。

**第 4 步：实际怎么选？**

| 你的孩子是 | 用 |
|---|---|
| 有副作用的**步骤**，做完不该重做 | `Sequence` |
| 失败了要**从头重来**的流程 | `Sequence` |
| 失败了可**原地重试**的幂等流程 | `SequenceWithMemory` |
| **守卫条件**，必须每帧成立并打断后续 | `ReactiveSequence` |

**第 5 步：最经典的坑——把动作放进 ReactiveSequence**

`ReactiveSequence` 每帧从第 0 个孩子重评，意味着**靠前的孩子每帧都会被 tick 一次**。如果靠前的是有副作用的动作，就会每帧重复执行：

```xml
<!-- 错：OpenDoor 会被每帧重复执行 -->
<ReactiveSequence>
    <OpenDoor/>
    <MoveForward/>
</ReactiveSequence>

<!-- 对：条件在前，动作收进内层 Sequence -->
<ReactiveSequence>
    <CheckBattery/>
    <Sequence>
        <OpenDoor/>
        <MoveForward/>
    </Sequence>
</ReactiveSequence>
```

这正好呼应 [A1 第 6 步](/posts/behavior-tree-tick-model/) 的结论：`ReactiveSequence` 打断动作的机制是"每帧重评 + halt"，而重评的代价就是"靠前的动作被反复执行"。

**收敛：一句话记住**

> `Sequence` 做完不回头、失败从头来；`SequenceWithMemory` 做完不回头、失败原地重试；`ReactiveSequence` 每帧从第一个条件重新判、随时可被打断（所以动作要收进子树）。

**易错点**

- 误以为"树失败退出后，下次必然从头" → 只有 `Sequence` 因为自己写了 `idx=0` 而从头；`SequenceWithMemory` 不会。
- 误以为"RUNNING 的节点不会重复执行" → 恰恰相反，**RUNNING 的节点每帧都会被重新 tick**，这是它继续工作的方式；不重复的是已 SUCCESS 的兄弟。
- 误以为"新建的树会继承上一棵树的进度" → 进度是**对象实例的私有成员**，`createTree` 每次都是全新对象。

## A3 · Fallback 与优先级抢占

> **本节推导线**：`Fallback` 和 `Sequence` 是什么关系？→ OR 语义具体怎么推进？→ "优先级抢占"从哪里冒出来？→ 普通 `Fallback` 为什么抢不动？→ 被抢占的分支后来去哪了？

**第 1 步：`Fallback` 和 `Sequence` 是什么关系？—— 对偶**

`Fallback` 是 `Sequence` 的对偶：`Sequence` 是 AND（全成功才成功），`Fallback` 是 OR（任一成功即成功）。把 AND 语义里的"成功/失败"对调，就得到 OR 语义：

| 维度 | `Sequence`（AND） | `Fallback`（OR） |
|---|---|---|
| 推进条件 | 孩子 SUCCESS | 孩子 **FAILURE** |
| 整体成功 | 全部孩子成功 | **任一**孩子成功 |
| 整体失败 | **任一**孩子失败 | 全部孩子失败 |
| 遇 RUNNING | 短路返回，下帧续跑 | 同 |
| 记忆 | `current_child_idx_` | `current_child_idx_` |

**第 2 步：OR 语义具体怎么推进？**

`Fallback` 从左到右 tick 孩子，**第一个非 FAILURE 的孩子决定整体结果**：它 SUCCESS 就整体成功，RUNNING 就短路返回并记住它。因为孩子按书写顺序被求值，所以"写在前面 = 优先被尝试"——这就是"优先级"的由来。但此刻它只是"先试谁"，还谈不上"抢占"。

**第 3 步："优先级抢占"从哪里冒出来？**

问题在于：一旦某个孩子 RUNNING，普通 `Fallback` 会记住它，下一帧接着从它开始，前面的高优先级分支就再也没机会被求值。要让"更高优先级"能中途打断"更低优先级"，必须**每帧从第 0 个孩子重评，并且 halt 掉其他正在跑的孩子**——这正是 `ReactiveFallback`。

```xml
<ReactiveFallback>
    <Sequence><EmergencyStop/><StopMotors/></Sequence>     <!-- ① 最高 -->
    <Sequence><ObstacleAhead/><AvoidObstacle/></Sequence>  <!-- ② 次高 -->
    <Navigate/>                                            <!-- ③ 最低 -->
</ReactiveFallback>
```

```mermaid
sequenceDiagram
    participant R as ReactiveFallback
    participant E as ①急停分支
    participant O as ②避障分支
    participant N as ③Navigate

    Note over R,N: 平时
    R->>E: tick（FAILURE）
    R->>O: tick（FAILURE）
    R->>N: tick（RUNNING）
    R->>E: haltChild
    R->>O: haltChild
    R-->>R: 返回 RUNNING

    Note over R,N: 急停触发的那一帧
    R->>E: tick（SUCCESS → 动作 RUNNING）
    R->>N: haltChild（正在移动的动作被终止）
    R-->>R: 返回 RUNNING（抢占完成）

    Note over R,N: 急停解除
    R->>E: tick（FAILURE）
    R->>O: tick（FAILURE）
    R->>N: tick（从头重新开始，进度已丢失）
```

> **关键点：抢占不是"每帧重走"自动带来的**
> 它由这两句直接造成：
> ```cpp
> case RUNNING: for(i != index) haltChild(i); return RUNNING;
> case SUCCESS: resetChildren(); return SUCCESS;   // 也会 halt 正在跑的兄弟
> ```

**第 4 步：普通 `Fallback` 为什么抢不动？**

`Fallback` 一旦某孩子返回 RUNNING，`current_child_idx_` 就**锁在它身上**，下帧 `while` 从它开始 —— 前面的高优先级分支**根本不会被求值**，连"发现急停"的机会都没有。

| | 普通 `Fallback` | `ReactiveFallback` |
|---|---|---|
| 选定 RUNNING 分支后 | **锁定**，前面的不再求值 | 每帧从 0 重评 |
| 高优先级能否抢占 | 否 | 是 |
| 进度 | 记住 | 不记住 |

**第 5 步：被抢占的分支后来去哪了？**

时序图最后一段已经画出结局：急停解除后，`Navigate` 被重新 tick，**进度已丢失，从头重新开始**。这正是"抢占"付的代价——它买的是"对世界变化的即时反应"，付的是"进度的确定性"。呼应 A2 第 4 步的结论：reactive 节点统统不记进度。

**收敛：一句话记住**

> `Fallback` 是 OR，从左到右"先试优先级高者"；`ReactiveFallback` 每帧重评 + halt 其他，才把"优先级"升级成"抢占"。被抢占的分支恢复时从头再来。

**易错点**

- 误以为 `ReactiveFallback` 会"记住上次失败的点" → **完全相反**，它没有任何进度记忆。记住进度的是 `SequenceWithMemory`。
- 误以为"孩子顺序只是书写顺序" → **顺序即优先级**。把 `Navigate` 写在第一位，急停永远轮不到。
- 忘记"被抢占的分支会丢失进度"，恢复时从头开始。
- 忘记留兜底分支：全部失败 → 整体 FAILURE → 整树退出。

## A4 · Parallel / ParallelAll

> **本节推导线**：`Parallel` 的"并行"是不是多线程？→ 那它一帧里到底做了什么？→ 阈值怎么配置，负数又是什么意思？→ `ParallelAll` 和它差在哪？→ "谁先凑够谁赢"会带来什么坑？

**第 1 步：`Parallel` 的"并行"是不是多线程？**

不是。`Parallel` 在**同一帧内依次 tick 所有孩子**，是"逻辑并行"而非真并行：谁先凑够阈值谁决定结果，然后 halt 剩余分支；`ParallelAll` 则硬等全部孩子结束，再看失败数是否超限。

**第 2 步：阈值怎么配置？负数又是什么意思？**

阈值用 Python 切片式的负数索引语义，让"倒数第几个"这类意图写起来更自然：

```cpp
InputPort<int>("success_count", -1, ...);
InputPort<int>("failure_count",  1, ...);

successThreshold() = (t < 0) ? (n + t + 1) : t;   // n = 孩子数
```

| 配置（n=3） | 实际阈值 | 含义 |
|---|---|---|
| `success_count=-1`（默认） | 3 | 全部成功 |
| `success_count=-2` | 2 | 允许 1 个失败 |
| `success_count=1` | 1 | 任一成功即可 |
| `failure_count=1`（默认） | 1 | 任一失败即失败 |
| `failure_count=-1` | 3 | 全部失败才失败 |

> 默认组合 = **全部成功才算成功，任一失败即失败**，等价于 AND。

**第 3 步：一帧里的判定流程长什么样？**

```mermaid
flowchart TD
    START["Parallel::tick()"] --> LOOP{"遍历孩子 i"}
    LOOP -->|"已完成"| NEXT["跳过"]
    NEXT --> LOOP
    LOOP -->|"未完成"| TICK["child->executeTick()"]
    TICK --> ACC["累加 success / failure"]
    ACC --> C1{"成功数 ≥ 阈值?"}
    C1 -->|"是"| SUCC["resetChildren()<br/>返回 SUCCESS"]
    C1 -->|"否"| C2{"失败数 ≥ 阈值<br/>或不可能成功?"}
    C2 -->|"是"| FAIL["resetChildren()<br/>返回 FAILURE"]
    C2 -->|"否"| LOOP
    LOOP -->|"遍历结束"| SK{"全部 SKIPPED?"}
    SK -->|"是"| SKP["返回 SKIPPED"]
    SK -->|"否"| RUN["返回 RUNNING"]
```

关键细节：

- `completed_list_` 记住已完成的孩子，**不会重复 tick**；
- 「不可能成功」的提前失败判断：`(children_count - failure_count_) < required_success_count`；
- 阈值大于孩子数时**运行时抛 `LogicError`**，不会静默卡死。

**第 4 步：`ParallelAll` 差在哪？—— 硬等全部结束**

```mermaid
flowchart TD
    S["ParallelAll::tick()"] --> L["tick 所有未完成孩子"]
    L --> W{"已完成 + 跳过 ≥ 孩子数?"}
    W -->|"否"| R["返回 RUNNING（硬等）"]
    W -->|"是"| C{"failure_count ≥ max_failures?"}
    C -->|"是"| F["FAILURE"]
    C -->|"否"| SU["SUCCESS"]
```

只有一个参数 `max_failures`（**必填**，缺失抛 `RuntimeError`）。

| | `Parallel` | `ParallelAll` |
|---|---|---|
| 参数 | `success_count` + `failure_count` | `max_failures` |
| 何时返回 | 任一阈值达成（含提前失败） | **必须等全部结束** |
| 提前退出 | 会 halt 仍在运行的分支 | 不提前 |
| 被永不结束的分支拖住 | 只要其它分支能凑够阈值就不受影响 | **会被拖死** |

**第 5 步："谁先凑够谁赢"会带来什么坑？—— 抖动与卡死**

```mermaid
flowchart LR
    J["抖动"] --> J1["success_count 和 failure_count<br/>都很小时"]
    J1 --> J2["第一个完成的孩子<br/>就决定了结果"]
    J2 --> J3["同一场景多次运行<br/>结果不同"]
    J3 --> J4["对策：<br/>success_count + failure_count > n"]

    K["卡死"] --> K1["有分支永不结束"]
    K1 --> K2["阈值永远无法达成"]
    K2 --> K3["ParallelAll 最容易被拖死"]
    K3 --> K4["对策：Timeout / 外部超时"]
```

> **关键点：抖动 = 结果由"谁先完成"决定，而不是由"最终状态"决定**
> 典型错误：`success_count="1" failure_count="1"`。你以为表达了"任一成功即成功"，实际表达的是"**先到先得**"。
> 想表达"任一成功即成功"，正确配置是 `success_count="1" failure_count="-1"`。

**收敛：一句话记住**

> `Parallel` 是同帧依次 tick 的"逻辑并行"，阈值谁先到谁裁决、随后 halt 其余；`ParallelAll` 必须等所有分支收尾才判定，最怕永不结束的分支。

**易错点**

- 误以为 `Parallel` 会开多线程 → 它只是**逻辑并行**，同一线程同帧依次 tick。
- 误以为阈值是"最大成功数" → 它们是"**达到即触发**"的数量。
- 忽略"提前退出会 halt 其它分支"，导致异步节点被意外取消。

## A5 · 装饰器家族

> **本节推导线**：五个装饰器分别改什么？→ `Retry` 和 `Repeat` 为什么是一对镜像？→ `Delay` 和 `Timeout` 都在"等"，差别在哪？→ `Delay` 到底会不会阻塞整棵树？

**第 1 步：五个装饰器分别改什么？**

一句话：`Inverter` 改结果；`Retry` 对**失败**有耐心；`Repeat` 对**成功**有耐心；`Delay` 是"等完再跑"；`Timeout` 是"跑不完就中止"。

| 装饰器 | 参数 | 做什么 | 返回什么 |
|---|---|---|---|
| `Inverter` | 无 | 结果取反 | SUCCESS↔FAILURE；RUNNING/SKIPPED 透传 |
| `RetryUntilSuccessful` | `num_attempts`（-1 无限） | 失败就重试 | 某次成功→SUCCESS；次数用完→FAILURE |
| `Repeat` | `num_cycles`（-1 无限） | 成功就重做 | 成功 N 次→SUCCESS；任一次失败→FAILURE |
| `Delay` | `delay_msec` | 先等，再 tick 一次孩子 | 透传孩子结果 |
| `Timeout` | `msec` | 限时 | 超时→halt 孩子+FAILURE；否则透传 |

**第 2 步：`Retry` 和 `Repeat` 为什么是一对镜像？**

把 `Retry` 图里的 SUCCESS 和 FAILURE 对调，就得到 `Repeat`——一个盯着 FAILURE 数次数，一个盯着 SUCCESS 数次数：

```mermaid
flowchart TD
    subgraph RT["Retry：盯着 FAILURE"]
        R1["tick 孩子"] --> R2{"结果"}
        R2 -->|"SUCCESS"| R3["立即返回 SUCCESS"]
        R2 -->|"FAILURE"| R4{"次数用完?"}
        R4 -->|"否"| R1
        R4 -->|"是"| R5["返回 FAILURE"]
        R2 -->|"RUNNING"| R6["返回 RUNNING"]
    end

    subgraph RP["Repeat：盯着 SUCCESS"]
        P1["tick 孩子"] --> P2{"结果"}
        P2 -->|"SUCCESS"| P4{"达到次数?"}
        P4 -->|"否"| P1
        P4 -->|"是"| P5["返回 SUCCESS"]
        P2 -->|"FAILURE"| P3["立即返回 FAILURE"]
        P2 -->|"RUNNING"| P6["返回 RUNNING"]
    end
```

| | `Retry` | `Repeat` |
|---|---|---|
| 计数的是 | FAILURE | SUCCESS |
| 放弃条件 | 尝试次数用完 | 出现一次失败 |
| 一句话 | 失败就重试 | 成功就重复 |

**第 3 步：`Delay` 和 `Timeout` 都在"等"，差别在哪？**

`Delay` 是"等完再跑"，计时期间不碰孩子；`Timeout` 是"跑不完就掐"，计时期间一直在 tick 孩子：

```mermaid
sequenceDiagram
    participant D as Delay(500ms)
    participant T as Timeout(500ms)
    participant C as 孩子

    Note over D: 计时期间不 tick 孩子
    D-->>D: 返回 RUNNING（不 sleep）
    D->>C: 到期后才第一次 tick

    Note over T: 计时期间一直 tick 孩子
    T->>C: 每帧 tick
    Note over T,C: 超时 → haltChild() + FAILURE
```

| | `Delay` | `Timeout` |
|---|---|---|
| 计时期间 | 不 tick 孩子 | 一直 tick 孩子 |
| 时间到了 | 才开始跑 | 还没完成就 halt 孩子 |
| 结果 | 透传孩子结果 | 超时→FAILURE |

**第 4 步：`Delay` 到底会不会阻塞整棵树？**

> **关键点：`Delay` 不阻塞主线程**
> 它没有 `sleep()`，而是"注册定时器 + 返回 RUNNING"，到期由 `emitWakeUpSignal()` 唤醒主循环。
> 准确说法是：**它只暂停"对它自己孩子的 tick"，不暂停整棵树的轮询。**

**收敛：一句话记住**

> `Retry` 盯着 FAILURE、`Repeat` 盯着 SUCCESS，互为镜像；`Delay` 是先等再跑、`Timeout` 是跑不完就掐，二者都不阻塞主循环。

**易错点**

- 误以为 `Delay` 会让整棵树停 3 秒 → 不会，其它分支照常运行。
- 误以为 `Timeout` 超时返回 SKIPPED → **固定返回 FAILURE**。
- 误以为 `Inverter` 能反转 RUNNING → 只反转终态。
- 误以为 `Timeout` 的 `halt` 发生在 tick 线程 → 它发生在 **TimerQueue 的工作线程**，孩子的 `halt()` 必须线程安全。
- `Timeout` 的 `msec <= 0` 等于**不设超时**，不会立刻失败。
