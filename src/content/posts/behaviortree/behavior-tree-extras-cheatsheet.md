---
title: "番外与速查：同步/异步、AsyncSequence、跨树黑板"
published: 2026-12-17
description: "三个高频番外问题的完整推演，外加控制节点、装饰器、条件属性与端口四张速查表，20 条常见误区清单和 A 组自测问题。"
image: ""
tags: ["行为树", "BehaviorTree.CPP", "C++", "速查"]
category: 行为树专题
slug: behavior-tree-extras-cheatsheet
series: "行为树知识图谱 · BehaviorTree.CPP v4"
seriesOrder: 6
draft: false
lang: "zh-CN"
---

## 番外一 · 同步节点 vs 异步节点

> **本节推导线**：怎么判断一个节点该同步还是异步？→ 两者在时间轴上差在哪？→ 异步节点必须满足哪几个条件？→ 具体哪些场景该用哪种？

**第 1 步：怎么判断一个节点该同步还是异步？**

一句话：**同步 = 你在 tick 里等世界；异步 = 你回到主循环，每帧问世界一次。**

判断标准只有一条：**这件事的结果是不是需要等外部世界才能知道**。

这与 STM32 的阻塞 / 中断式写法一一对应：

| | HAL 写法 | 在树里对应 |
|---|---|---|
| 同步 | `HAL_UART_Transmit(...)` 阻塞到发完 | `tick()` 里阻塞调用 |
| 异步 | `HAL_UART_Transmit_IT(...)` + 回调置标志 + 主循环查 | `onStart()` 发 → `onRunning()` 查 |
| 取消 | `HAL_UART_Abort_IT()` | `onHalted()` |

**第 2 步：两者在时间轴上差在哪？**

```mermaid
sequenceDiagram
    participant L as 主循环
    participant S as 同步 MoveTo
    participant A as 异步 MoveTo
    participant E as 急停分支

    Note over L,S: 同步：整棵树被占用 2 秒
    L->>S: tick
    Note over S: 阻塞 2000ms
    Note over E: 这 2 秒内急停完全无响应
    S-->>L: SUCCESS

    Note over L,A: 异步：每 10ms 返回一次
    L->>A: tick → onStart → RUNNING
    L->>E: tick（急停可被检查）
    L->>A: tick → onRunning → RUNNING
    L->>E: tick（发现急停 → halt A）
```

**第 3 步：异步节点必须满足哪几个条件？**

1. **外部工作真的在推进**（线程、定时器、DMA、驱动回调）；
2. **`tick()` 可重复、无副作用**（是"查询"不是"再启动"）；
3. **`halt()` 真能取消** —— 否则抢占失效，"以为停了还在动"。

**第 4 步：具体哪些场景该用哪种？**

| 该用同步 | 必须用异步 |
|---|---|
| 读传感器、算值、发一帧 CAN、置标志 | 电机移动到位置 |
| 一次性、原子、短操作 | 机械臂抓取 |
| 不需要等外部世界 | 等待充电、通信握手 |
| | 任何耗时可能超过一个 tick 周期的操作 |

> 异步的真实代价：代码量三倍、要处理超时/取消、调试更难。**能同步就同步。**

**收敛：一句话记住**

> 判断只问一句"结果要不要等外部世界"：不要就同步阻塞、要就异步返回 RUNNING 每帧查；异步还必须满足"真在推进 + tick 可重复 + halt 真能取消"。

**易错点**

- 误以为异步节点一定更好 → 它代码量三倍、要处理超时/取消，**能同步就同步**。
- 误以为异步节点的 `tick()` 可以"再启动一次" → 它必须是"查询"而非"再启动"，要无副作用、可重复。

## 番外二 · AsyncSequence 到底有什么用

> **本节推导线**：`AsyncSequence` 靠什么机制"异步"？→ 为什么说多数情况下无效？→ 那它唯一有效的场景是什么？→ 实际该怎么用它？

**第 1 步：`AsyncSequence` 靠什么机制"异步"？**

一句话：`AsyncSequence` 只在"**瞬时完成的孩子**"之间插入帧边界。而在大多数用法下（`tickWhileRunning()`），这个让出会被 `wake_up` 立刻追回来，**效果归零**。

它的触发条件有 4 个，必须**同时成立**：

```cpp
if(asynch_ && requiresWakeUp() && prev_status == IDLE && current_child_idx_ < children_count) {
    emitWakeUpSignal();
    return NodeStatus::RUNNING;
}
```

| 条件 | 含义 |
|---|---|
| `asynch_` | 声明为 `AsyncSequence` |
| `requiresWakeUp()` | 树已初始化（正常都成立） |
| `prev_status == IDLE` | 孩子是**本帧内一次性完成**的 |
| 不是最后一个孩子 | 后面还有孩子可跑 |

**第 2 步：为什么说多数情况下无效？**

```mermaid
flowchart LR
    A["AsyncSequence 让出<br/>emitWakeUpSignal + RUNNING"] --> B{"主循环用哪种 tick?"}
    B -->|"tickExactlyOnce"| C["✅ 真的一帧只推进一个"]
    B -->|"tickOnce"| D["❌ 唤醒信号导致内层循环补帧"]
    B -->|"tickWhileRunning"| E["❌ 内层循环反复补帧<br/>效果完全抵消"]
```

| 调用方式 | 一次调用跑几帧 | Async 有效? |
|---|---|---|
| `tickExactlyOnce()` | 严格 1 帧 | 是 |
| `tickOnce()` | 1 帧 + 唤醒补帧 | 基本被抵消 |
| `tickWhileRunning()` | 循环到非 RUNNING | 完全被抵消 |

**第 3 步：那它唯一有效的场景是什么？**

**4 个条件同时成立**：`tickExactlyOnce` 驱动 + 步骤很多 + 每步极轻 + 单帧预算紧。

例：5ms 控制周期，20 步自检（每步 50μs）。普通 `Sequence` 一帧 1ms 出现尖峰；`AsyncSequence` 每帧只做一步，22 帧（100ms）完成，帧耗时平稳。

> **本质是拿"总时长"换"单帧稳定性"。**

**第 4 步：实际该怎么用它？**

> **默认忘掉它，永远写 `Sequence` / `Fallback`。** 只有实测发现"单帧尖峰 + 一帧内跑完很多轻步骤"且主循环是 `tickExactlyOnce` 时，才考虑它。

**收敛：一句话记住**

> `AsyncSequence` 只在"瞬时完成的孩子"之间插帧边界、拿总时长换单帧平稳；但 `tickWhileRunning` 会让它效果归零，所以默认别用。

**易错点**

- 误以为它能让异步节点更快 → 它与异步节点**无关**。
- 误以为孩子是异步节点时也有效 → `prev_status == RUNNING` 不触发。
- 误以为它能省时间 → 它只是切细帧，墙钟几乎不变。

## 番外三 · 跨树共享黑板

> **本节推导线**："跨树"到底有哪几种情况？→ 什么时候真的需要共享一个黑板实例？→ 任务交接该用共享还是快照？→ 各种数据到底该放哪？

**第 1 步："跨树"到底有哪几种情况？**

| 类型 | 机制 | 常见度 |
|---|---|---|
| 子树黑板（父子） | 子黑板持有父指针，同名键向上查找 | 极多，是主要用法 |
| 两棵树共享同一 `Blackboard` 实例 | 同一个对象传给两次 `createTree` | 少 |
| 状态搬迁 | `BlackboardBackup` → `BlackboardRestore` | 少但明确 |

**第 2 步：什么时候真的需要共享一个黑板实例？**

**多棵树并行监控同一份世界状态**：导航树 + 安全树共享 `battery` / `emergency_stop` / `localization`。

```cpp
auto world = BT::Blackboard::create();
auto nav_tree    = factory.createTreeFromText(nav_xml,    world);
auto safety_tree = factory.createTreeFromText(safety_xml, world);
```

代价：

1. 键没有命名空间，容易冲突；
2. 写入方不可追溯，调试困难；
3. **破坏"输入集中"优势**，可复现性下降；
4. 线程安全只到"不崩"，读-改-写仍会丢更新。

> **只共享"只读的世界状态"（传感器快照、配置），不要共享"谁都能写的中间变量"。**

**第 3 步：任务交接该用共享还是快照？**

用快照，而不是共享实例：

```cpp
auto snapshot = BT::BlackboardBackup(tree_a);
// ... 换一棵树
BT::BlackboardRestore(snapshot, tree_b);
```

快照是死连接，没有并发写、没有隐式污染。

**第 4 步：各种数据到底该放哪？**

| 数据 | 放哪 |
|---|---|
| 树内中间数据、任务参数 | 黑板 |
| 子树输入输出 | **端口 + remap**，不要靠同名键裸读 |
| 硬件句柄、ROS 接口、日志器 | **构造注入**（`registerNodeType<T>("X", &robot)`） |
| 跨树共享 | 优先只读世界状态；交接用 Backup/Restore |

> 黑板是存**数据**的，不是依赖注入容器。把 `RobotInterface*` 塞进黑板是最常见的坏味道。

**收敛：一句话记住**

> 跨树共享优先用"只读世界状态"的同一实例；任务交接用 Backup/Restore 快照；硬件句柄走构造注入而不是塞进黑板。

**易错点**

- 误以为黑板是依赖注入容器 → 硬件句柄应构造注入（`registerNodeType<T>("X", &robot)`）。
- 误以为任务交接要共享实例 → 交接用 Backup/Restore 快照，避免并发写和隐式污染。

## 速查表

### 控制节点

| 节点 | 语义 | 记忆 | 可打断 | 一帧走几条路径 |
|---|---|---|---|---|
| `Sequence` | AND | 是 | 否 | 1 |
| `SequenceWithMemory` | AND，失败保留进度 | 是 | 否 | 1 |
| `ReactiveSequence` | AND，每帧重评 | 否 | 是 | 1 |
| `Fallback` | OR | 是 | 否 | 1 |
| `ReactiveFallback` | OR，每帧重评 | 否 | 是 | 1 |
| `Parallel` | 阈值达成即返回 | 已完成集合 | 是（halt 剩余） | 多条 |
| `ParallelAll` | 全完成再判定 | 已完成集合 | 否（硬等） | 多条 |

### 装饰器

| 装饰器 | 参数 | 关键语义 |
|---|---|---|
| `Inverter` | — | SUCCESS↔FAILURE，RUNNING/SKIPPED 透传 |
| `RetryUntilSuccessful` | `num_attempts` | 失败重试，成功即止 |
| `Repeat` | `num_cycles` | 成功重复，失败即止 |
| `Delay` | `delay_msec` | 不 tick 孩子，非阻塞 |
| `Timeout` | `msec` | 超时 halt 孩子 + FAILURE |

### 前置/后置条件

| 属性 | 时机 | 效果 |
|---|---|---|
| `_skipIf` | 启动一次 | 真→SKIPPED |
| `_successIf` | 启动一次 | 真→SUCCESS |
| `_failureIf` | 启动一次 | 真→FAILURE |
| `_onlyIf` | 启动一次 | 假→SKIPPED |
| `_while` | **每帧** | 假→halt+SKIPPED |
| `_onStart` | 启动一次 | 执行脚本 |
| `_onSuccess`/`_onFailure`/`_onHalted`/`_post` | 完成后 | 执行脚本 |

### 端口

| 方向 | 读 | 写 | 需绑键 |
|---|---|---|---|
| `INPUT` | 是 | 否 | 否 |
| `OUTPUT` | 否 | 是 | **是** |
| `INOUT` | 是 | 是 | 通常 |

## 常见误区清单

1. 以为行为树"完全没有状态" —— 控制流无全局状态，但节点有局部状态。
2. 以为一次 tick 会遍历整棵树 —— 只走一条路径，O(深度)。
3. 以为 RUNNING 的节点不会被重复执行 —— 恰恰相反，它每帧都被重新 tick。
4. 以为树失败退出后再进会从头 —— 只有 `Sequence` 自己清零；`SequenceWithMemory` 不会。
5. 以为新建的树会继承上一棵树的进度 —— 进度是对象私有成员。
6. 以为 `SequenceWithMemory` 有记忆而 `Sequence` 没有 —— 两者都有，差别在失败时是否清零。
7. 以为 `ReactiveFallback` 会记住失败点 —— 它从第 0 个孩子重评。
8. 以为 `ReactiveSequence` 里可以随意放动作 —— 靠前的动作会被每帧重复执行。
9. 以为 `Fallback` 的孩子顺序只是书写顺序 —— **顺序即优先级**。
10. 以为 `Parallel` 是多线程 —— 同线程同帧依次 tick。
11. 把 `success_count=1, failure_count=1` 当成"任一成功即成功" —— 实际是"先到先得"（抖动）。
12. 以为 `ParallelAll` 会在一个孩子失败时立刻返回 —— 它必须等全部结束。
13. 以为 `Delay` 会暂停整棵树的 tick —— 它只暂停对自己孩子的 tick。
14. 以为 `Timeout` 超时返回 SKIPPED —— 固定返回 FAILURE。
15. 以为 `Inverter` 能反转 RUNNING —— 只反转终态。
16. 以为 `ConditionNode` 从类型上禁止返回 RUNNING —— 它没有把 `tick()` 设为 final。
17. 以为 `_skipIf` 每帧判断 —— 只在启动时判一次（被跳过时因 SKIPPED 不落地会重判）。
18. 以为 `AsyncSequence` 能让异步更快 —— 它与异步节点无关，且多数 tick 模式下无效。
19. 以为端口和黑板键一一对应 —— 是多对一；`OutputPort` 是**写**黑板。
20. 以为"查不到数据"可以当作"条件不满足" —— 会把故障当正常，必须显式建模"未知"。

## A 组自测问题清单

> 读完这个系列后，试着**合上文档**逐条回答下面的问题。答不出，再回到对应小节查证。

- **A1 · Tick 驱动模型**：行为树没有自己的线程和时钟，它是靠什么被驱动的？一次 tick 里，一个节点内部经历了哪几步？节点能返回哪几种状态，为什么 `SKIPPED` 最特殊？
- **A2 · Sequence vs ReactiveSequence**：`Sequence` 和 `ReactiveSequence` 都"从左到右依次执行孩子"，它们唯一的差别是什么？`SequenceWithMemory` 又是什么？三者面对"同一个孩子失败"时表现有何不同？
- **A3 · Fallback 与优先级抢占**：`Fallback` 和 `Sequence` 的对偶关系是什么？"高优先级抢占"是怎么实现的？普通 `Fallback` 为什么抢不动？
- **A4 · Parallel / ParallelAll**：`Parallel` 的"并行"是不是多线程？阈值（含负数）怎么换算？"谁先凑够谁赢"会带来什么坑？`ParallelAll` 和它差在哪？
- **A5 · 装饰器家族**：`Retry` 和 `Repeat` 为什么是一对镜像？`Delay` 和 `Timeout` 都在"等"，差别在哪？`Delay` 会阻塞整棵树吗？
- **A6 · 黑板**：黑板解决的是什么问题？为什么不用成员变量、也不用全局变量？"读穿透、写隔离"是什么意思？
- **A7 · 端口机制**：端口和黑板键是什么关系？三个方向（INPUT/OUTPUT/INOUT）各能做什么？"方向约束"到底是怎么生效的？
- **A8 · XML 格式**：XML 里各元素分别干什么？`TreeNodesModel` 能删掉吗？为什么要把树放在 XML 而不是 C++ 里写死？
- **A9 · 条件 vs 动作**：条件和动作的契约差在哪？条件返回 `RUNNING` 会发生什么？慢查询的条件该怎么办？"查不到数据"能当成"条件为假"吗？
- **A10 · 前置/后置条件**：前置条件在什么时机求值？为什么说只有 `_while` 是每帧求值？后置条件有哪些？
- **A11 · 行为树 vs FSM/HFSM**：BT 和 FSM 最本质的差别是什么？HFSM 能抹平这个差别吗？什么时候该选谁？
- **A12 · 响应式**：reactive 这个词到底在说什么？它和"异步"是一回事吗？买响应式要付出什么？

---

*本系列基于 BehaviorTree.CPP v4 源码与官方文档整理；源码行号可能随版本变动，请以符号名为准。*
