---
title: "条件节点与前置后置条件（A9–A10）"
published: 2026-12-17
description: "条件与动作的契约差异、条件偷偷返回 RUNNING 为何会让整树死等、慢查询的缓存分层方案，以及 _skipIf / _while / _post 的求值时机。"
image: ""
tags: ["行为树", "BehaviorTree.CPP", "C++", "机器人"]
category: 行为树专题
slug: behavior-tree-conditions-guards
series: "行为树知识图谱 · BehaviorTree.CPP v4"
seriesOrder: 4
draft: false
lang: "zh-CN"
---

> 本篇覆盖 A9–A10。Tick 执行流水线见 [A1 · Tick 驱动模型](/posts/behavior-tree-tick-model/)。

## A9 · 条件节点 vs 动作节点

> **本节推导线**：条件和动作的契约差在哪？→ 框架从类型上禁止条件返回 RUNNING 了吗？→ 如果条件偷偷返回 RUNNING 会怎样？→ 慢查询的条件该怎么办？→ "查不到数据"能当成"条件为假"吗？

**第 1 步：条件和动作的契约差在哪？**

一句话：条件是**瞬时、无副作用、O(1) 的谓词**，只返回 SUCCESS/FAILURE；动作是**可能耗时、有副作用、可返回 RUNNING 的任务**。

| | `ConditionNode` | `ActionNode` / `StatefulActionNode` |
|---|---|---|
| 语义 | 谓词："世界现在是什么状态" | 任务："去改变世界" |
| 允许返回值 | 只应 SUCCESS / FAILURE | 任意，含 RUNNING |
| 耗时 | 微秒级，O(1) | 可长可短 |
| 副作用 | 不应有 | 有 |
| 是否会被重复执行 | 经常（reactive 下每帧） | 按控制节点语义 |

**第 2 步：框架从类型上禁止条件返回 RUNNING 了吗？**

```cpp
class ConditionNode : public LeafNode {
public:
    virtual void halt() override final { resetStatus(); }   // "Do nothing"
    virtual NodeType type() const override final { return NodeType::CONDITION; }
};
```

> **关键点：框架并没有从类型上禁止返回 RUNNING**
> `ConditionNode` **没有**把 `tick()` 声明为 `final`，所以子类返回 RUNNING 编译能过、运行不崩。
> 但 `halt()` 是 `final` 且空实现 —— 这个设计说明"**你这辈子不该持有需要清理的资源**"。

**第 3 步：如果条件偷偷返回 RUNNING 会怎样？**

不是崩溃，是**语义崩塌**：

```xml
<ReactiveSequence>
    <IsDoorOpen/>      <!-- 若返回 RUNNING -->
    <OpenDoor/>
</ReactiveSequence>
```

`ReactiveSequence` 看到第一个孩子 RUNNING，就 halt 掉 `OpenDoor` 并返回 RUNNING。于是每一帧都重新 tick `IsDoorOpen`，`OpenDoor` 永远等不到执行 —— **整棵树安静地死等**，没有报错。

这正是条件节点"三件绝对不该做的事"里最隐蔽的一条（等待），其余两条是副作用和慢 I/O：

| 不该做 | 原因 |
|---|---|
| 有副作用（发指令、开门） | reactive 下每帧重评 → 每帧发一次指令 |
| 阻塞式慢 I/O（Modbus 10ms） | 一帧内可能被多个 reactive 节点各调一次 |
| 等待（返回 RUNNING） | 会让控制节点死等 |

**第 4 步：慢查询的条件该怎么办？（工程重点）**

> **缓存 + 分层：判断用"世界模型"，执行用"真实测量"。**

```mermaid
flowchart LR
    BMS["BMS 硬件"] -->|"Modbus 10ms"| TH["感知层<br/>主循环 / 独立线程 / 定时器"]
    TH -->|"1 Hz 写入"| BB["黑板 battery"]
    BB -->|"读内存 100ns"| COND["条件节点 IsBatteryLow"]
    COND -->|"SUCCESS/FAILURE"| TREE["行为树决策"]
```

| 用途 | 数据来源 | 刷新方式 |
|---|---|---|
| 条件判断（要不要做某事） | 黑板缓存 | 定时刷（1Hz 足够）或硬件中断 |
| 动作执行（做到某个精确状态） | 节点内部直接查 | 异步节点每帧查 |

推荐的两段式写法：

```xml
<Sequence>
    <ReadBattery level="{battery}"/>          <!-- 动作：查 BMS，可能失败 -->
    <IsBatteryLow battery="{battery}"/>       <!-- 条件：读黑板，O(1) -->
    <GoCharge/>
</Sequence>
```

理由：

1. 查询失败可以显式 FAILURE，由上层 Fallback 处理；
2. 查询只发生一次，全树共享同一份快照；
3. 频率可控（挂在普通 `Sequence` 下只执行一次）。

**第 5 步："查不到数据"能当成"条件为假"吗？**

> **关键点：查询失败 ≠ 条件为假**
> 行为树只有 SUCCESS / FAILURE，没有"未知"。如果"查不到"返回 FAILURE，上层会当成"条件不满足"，可能**把故障当作正常**（BMS 挂了 → 认为电量正常 → 不去充电）。
> 所以要么把"未知"显式建模（用时间戳判断数据是否新鲜），要么把它做成动作、让失败走 Fallback。

**安全关键信号（急停、碰撞、超温）不要依赖这条链路**：它们必须走硬件中断 / 独立安全回路。行为树负责策略，不负责安全。

**收敛：一句话记住**

> 条件是瞬时、无副作用、O(1) 的谓词，框架不拦你返回 RUNNING，但那样会让 reactive 节点死等；慢查询用"黑板缓存 + 分层"，且查询失败 ≠ 条件为假。

**易错点**

- 误以为 `ConditionNode` 从类型上禁止返回 RUNNING → 它没把 `tick()` 设为 final。
- 误以为"查不到数据"可以当"条件不满足" → 会把故障当正常，必须显式建模"未知"。

## A10 · 前置/后置条件

> **本节推导线**：前置条件是干嘛的、解决了什么问题？→ 有哪些前置条件、按什么顺序求值？→ 为什么说只有 `_while` 每帧求值？→ 后置条件是干什么的？→ 脚本里怎么写、`already_at_goal` 又是从哪来的？

**第 1 步：前置条件解决了什么问题？**

需求："如果已经在目标点，就别移动了"。

没有这个机制只能改树结构：

```xml
<Fallback>
    <Sequence>
        <Inverter><AlreadyAtGoal/></Inverter>
        <MoveToGoal/>
    </Sequence>
    <AlwaysSuccess/>
</Fallback>
```

有这个机制后：

```xml
<MoveToGoal _skipIf="already_at_goal"/>
```

> 本质是：**给单个节点挂一个"入口守卫"，条件满足就绕过它，不改变树的形状**。

一句话：前置条件是**入口闸门**（只在节点从 IDLE 启动时判一次），只有 `_while` 是**全程守卫**（RUNNING 时也判，假则 halt）；后置条件是**完成回调**。

**第 2 步：有哪些前置条件、按什么顺序求值？**

| 属性 | 求值时机 | 条件为真 | 条件为假 |
|---|---|---|---|
| `_failureIf` | 仅 IDLE/SKIPPED | 返回 FAILURE，不调 `tick()` | 正常执行 |
| `_successIf` | 仅 IDLE/SKIPPED | 返回 SUCCESS，不调 `tick()` | 正常执行 |
| `_skipIf` | 仅 IDLE/SKIPPED | 返回 SKIPPED | 正常执行 |
| `_while` | **IDLE 和 RUNNING** | — | IDLE 时假→SKIPPED；**RUNNING 时假→halt+SKIPPED** |
| `_onlyIf` | 仅 IDLE/SKIPPED | — | 返回 SKIPPED |
| `_onStart` | 仅 IDLE/SKIPPED | — | 不是条件，是首次 tick 前执行脚本 |

求值顺序（第一个触发的决定结果）：
`_failureIf` → `_successIf` → `_skipIf` → `_while` → `_onlyIf` → `_onStart`

```mermaid
flowchart TD
    E["executeTick()"] --> P["checkPreConditions()"]
    P -->|"命中"| POST
    P -->|"放行"| T["tick()"]
    T --> POST["checkPostConditions()"]
    POST --> S["setStatus()<br/>SKIPPED 除外"]
    S --> R["返回给父节点"]

    P -.->|"顺序"| ORD["① _failureIf ② _successIf<br/>③ _skipIf ④ _while<br/>⑤ _onlyIf ⑥ _onStart"]
```

**第 3 步：为什么说只有 `_while` 每帧求值？**

```xml
<MoveToGoal _skipIf="already_at_goal"/>
```

- 启动时 `already_at_goal=false` → 开始移动；
- 移动过程中即使变成 true，**也照样继续移动** —— 因为 `_skipIf` 已不再检查。

```xml
<MoveToGoal _while="battery > 20"/>
```

- 启动时假 → SKIPPED；
- **运行中变假 → 立刻 halt 节点并返回 SKIPPED**。

> **一句话：`_skipIf` 是进门时的门卫，`_while` 是全程盯着的保安。**

**第 4 步：后置条件是干什么的？**

| 属性 | 何时执行 |
|---|---|
| `_onSuccess` | 返回 SUCCESS 后 |
| `_onFailure` | 返回 FAILURE 后 |
| `_onHalted` | 被 halt 后（含 `_while` 触发） |
| `_post` | 任何完成情形都会执行 |

```xml
<MoveToGoal
    _onSuccess="status := 'arrived'"
    _onFailure="status := 'failed'"
    _onHalted="status := 'interrupted'"/>
```

**第 5 步：脚本里怎么写、`already_at_goal` 又是从哪来的？**

脚本运行在 `Ast::Environment { blackboard, enums }` 上：

- 直接写黑板键名（**不加花括号**，这是与端口 `{key}` 的重要区别）；
- 支持比较、逻辑运算：`battery_level > 20`、`A==1`、`!flag`、`a and b`；
- 支持赋值：`result := 'ok'`；
- 枚举可通过 `registerScriptingEnums` 注册后比较。

而 `already_at_goal` 是**黑板上一个 `bool` 键**，不是声明出来的。三种来源：

```cpp
// ① 由节点写入（推荐）
setOutput("at_goal", robot_.atGoal());

// ② 主循环注入
bb->set("already_at_goal", robot.atGoal());

// ③ 建树后设初值，避免首次求值找不到键
tree.subtrees()[0]->blackboard->set("already_at_goal", false);
```

**键不存在时脚本会抛运行时异常**（不是返回 false）。

**收敛：一句话记住**

> 前置条件是"进门一次的门卫"，只有 `_while` 是"全程盯着的保安"（RUNNING 时也判、假则 halt）；后置条件是完成回调。脚本直接写黑板键名、不加花括号。

**易错点**

- 误以为 `_skipIf` 每帧判断 → 只在启动时判一次；被跳过时因 SKIPPED 不落地，下次 tick 会重判。
- 误以为"假"会进入某个特殊状态 → 假就是"什么都不发生，正常执行"。
- 忘记 `_skipIf` 产生的是 **SKIPPED 而非 SUCCESS** —— 在 `Parallel` 里二者计数不同（`skipped_count` vs `success_count`），所以它不完全是"纯语法糖"。
- 忘记 `_onStart` 在 `Retry`/`Repeat` 的**每一轮**都会执行。
- 忘记 `ThreadedAction` **完全跳过**所有前/后置条件检查。
