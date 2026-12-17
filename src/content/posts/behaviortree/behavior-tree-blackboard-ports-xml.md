---
title: "数据层：黑板、端口与 XML（A6–A8）"
published: 2026-12-17
description: "黑板的读穿透写隔离与多实例隔离、端口三个方向与方向约束的真实实现、XML 各元素与 TreeNodesModel 的作用边界。"
image: ""
tags: ["行为树", "BehaviorTree.CPP", "C++", "黑板", "XML"]
category: 行为树专题
slug: behavior-tree-blackboard-ports-xml
series: "行为树知识图谱 · BehaviorTree.CPP v4"
seriesOrder: 3
draft: false
lang: "zh-CN"
---

> 本篇覆盖 A6–A8。节点执行模型见 [A1 · Tick 驱动模型](/posts/behavior-tree-tick-model/)。

## A6 · 黑板

> **本节推导线**：黑板到底是用来干什么的？→ 为什么不用成员变量？→ 为什么不用全局变量？→ 黑板怎么实现"多实例隔离"？→ "每个 entry 一把锁"保证了什么、又没保证什么？

**第 1 步：黑板到底是用来干什么的？**

一句话：黑板是**随 `Tree` 存在、分层组织、类型安全**的共享数据层；成员变量是节点私有记忆；全局变量则无生命周期、无隔离、无分层。

```cpp
struct Entry {
    Any value;                          // 类型擦除的载荷
    TypeInfo info;                      // 类型信息，存取时校验
    StringConverter string_converter;   // XML 字符串 → T
    mutable std::mutex entry_mutex;     // 每个 entry 一把锁
    uint64_t sequence_id = 0;
    std::chrono::nanoseconds stamp{0};  // 写入时间戳
    std::shared_ptr<EntryUpdatedSignal> update_signal;  // 变更订阅
};

std::unordered_map<std::string, std::shared_ptr<Entry>> storage_;
std::weak_ptr<Blackboard> parent_bb_;                          // 父黑板
std::unordered_map<std::string, std::string> internal_to_external_;  // remap 表
```

它不只是"存值"，还带**类型检查、字符串转换、时间戳、变更通知、父子分层、重映射**。

**第 2 步：为什么不用成员变量？**

| 原因 | 说明 |
|---|---|
| 生命周期不可控 | 每次 `createTree` 都 `new` 一批新节点对象 |
| **兄弟节点之间没有数据通道** | `TreeNode` 只有 `parent` / `children`，没有 sibling 访问器 |

成员变量该存什么：**节点自己的进度、缓存、句柄**（`current_child_idx_`、`retry_count_`、`last_goal_`）。

**第 3 步：为什么不用全局变量？**

| 问题 | 后果 |
|---|---|
| 无法多实例 | 导航树 + 安全树（或两个机器人）互相覆盖 |
| 测试无法隔离 | 上个用例污染下一个 |
| 生命周期说不清 | 谁初始化、何时重置、重建树时清不清 |
| 无法分层 | 子树无法拥有"每实例一份的同名变量" |
| 不可观测 | Backup/Restore、`.btlog`、Groot2 全都接不上 |

**第 4 步：黑板怎么实现"多实例隔离"？**

靠父子分层。每棵子树拿到一个"子黑板"，它持有指向父黑板的 `parent_bb_`：

```mermaid
flowchart TD
    ROOT["根黑板<br/>battery=87, mission_id=7"]
    SUB1["子树黑板 #1<br/>target=wp1"]
    SUB2["子树黑板 #2<br/>target=wp2"]

    ROOT -->|"parent_bb_"| SUB1
    ROOT -->|"parent_bb_"| SUB2

    SUB1 -.->|"读 battery：本地没有<br/>向上找到根"| ROOT
    SUB2 -.->|"读 battery：同上"| ROOT
    SUB1 -.->|"写 battery：只写本地<br/>根黑板不受影响"| SUB1
```

> **关键点：读穿透，写隔离**
> **读**：先找本地，找不到沿 `parent_bb_` 向上找。
> **写**：只写本地，除非通过 remap 或 `{@key}` 显式指定根黑板。
> 这个设计让 `<SubTree>` 可以被多次实例化、各自持有独立的同名变量。

**第 5 步："每个 entry 一把锁"保证了什么、又没保证什么？**

- 不同 key 并发读写 → 不互相阻塞；
- 同一个 key 的单次读写 → 有保护；
- **读-改-写** 复合操作 → 可能被插入，需要业务自己保证。

> 黑板保证"不崩"，不保证"业务正确"。

**收敛：一句话记住**

> 黑板是随树存在的分层共享数据层：读穿透、写隔离，解决的是"节点之间、树与子树之间"的数据通道，而不是"谁都能写的全局状态"。

**易错点**

- 误以为黑板就是"全局变量" → 它是随树存在、分层的；子树可各自持有独立的同名键。
- 误以为"写黑板会写到父级" → 写只写本地，读才向上穿透。
- 误以为"有锁就线程安全到业务正确" → 锁只保证不崩，读-改-写仍会丢更新。

## A7 · 端口机制

> **本节推导线**：端口和黑板键是同一个东西吗？→ 端口有三个方向，分别能干什么？→ "方向约束"到底是怎么生效的？→ XML 里 `port="..."` 有哪几种写法？→ `@remap` 其实藏着几件事？

**第 1 步：端口和黑板键是同一个东西吗？**

不是。端口是节点的**带方向的类型契约**，黑板键是**树的数据名**；`port="{key}"` 在 XML 里建立映射。两者是**两个独立命名空间**，关系是**多对一**。

**第 2 步：端口有三个方向，分别能干什么？**

| 方向 | 声明 | `getInput` | `setOutput` | 能否绑字面量 |
|---|---|---|---|---|
| `INPUT` | `InputPort<T>` | 是 | 否 | 是 |
| `OUTPUT` | `OutputPort<T>` | 否 | 是 | **否，必须绑 `{key}`** |
| `INOUT` | `BidirectionalPort<T>` | 是 | 是 | 通常需要 `{key}` |

**第 3 步："方向约束"到底是怎么生效的？**

```mermaid
flowchart TD
    P["providedPorts()<br/>PortInfo.direction()"] --> X["createTree 时<br/>xml_parsing 分装"]
    X --> IN["config.input_ports"]
    X --> OUT["config.output_ports"]
    IN --> GI["getInput() 查 input_ports"]
    OUT --> SO["setOutput() 查 output_ports"]
    GI -->|"查不到"| ERR1["报错"]
    SO -->|"查不到"| ERR2["报错"]
```

分装规则：

```cpp
if(direction != PortDirection::OUTPUT) config.input_ports.insert(remap_it);   // INPUT + INOUT
if(direction != PortDirection::INPUT)  config.output_ports.insert(remap_it);  // OUTPUT + INOUT
```

> **关键点：方向约束不是"运行时检查"，而是"构建期分表 + 运行期查表"**
> 在 OUTPUT 端口上调 `getInput` 失败，不是因为它"检查了方向"，而是因为该端口**从没被放进 `input_ports`**。
> 推论：`OUTPUT` 端口的默认值必须是 `{...}` 形式，否则不会进 `output_ports`，`setOutput` 直接报错。
> 边界：绕过端口直接摸 `config().blackboard->set(...)`，所有契约形同虚设。

**第 4 步：端口名和黑板键在 XML 里怎么对上？**

```xml
<MoveTo target_x="{goal_x}" reached_x="{cur_x}"/>
```

| 名字 | 身份 |
|---|---|
| `target_x` / `reached_x` | **端口名**，属于节点接口，写在 `providedPorts()` |
| `goal_x` / `cur_x` | **黑板键**，属于树的数据层 |

```mermaid
flowchart LR
    CODE["节点代码<br/>InputPort target_x"] -->|"端口名"| XML["XML<br/>target_x={goal_x}"]
    XML -->|"映射线"| BB["黑板键 goal_x"]
    BB -->|"entry"| ENTRY["Blackboard::Entry"]

    CODE2["节点代码<br/>OutputPort cur_x"] --> XML2["XML<br/>reached_x={cur_x}"]
    XML2 --> BB2["黑板键 cur_x"]
```

> 一个黑板键可以被**任意多个**端口绑定（fan-out）；一个端口最多绑一个键。

**第 5 步：XML 里 `port="..."` 有哪几种写法？**

| 写法 | 含义 |
|---|---|
| 不写 | 用 `providedPorts()` 的默认值 |
| `port="123"` | 字面量，走 `convertFromString<T>` |
| `port="{key}"` | 绑定**当前层**黑板键 |
| `port="{@key}"` | 直通**根黑板**，跳过所有层级 |

这第四种 `{@key}` 正是 `@remap` 机制的一部分——它其实是一件事拆成了三种用法：

```xml
<!-- (a) 根黑板直通：唯一能在子树里写父级的官方途径 -->
<SetGoal goal="{@mission_goal}"/>

<!-- (b) SubTree 显式重映射：把子树变成"带参数的函数" -->
<SubTree ID="Navigate" target="{wp1}"/>
<SubTree ID="Navigate" target="{wp2}"/>

<!-- (c) 自动同名映射：省事但制造隐式耦合，生产代码慎用 -->
<SubTree ID="Navigate" _autoremap="true"/>
```

`_autoremap` 的坑：依赖隐式、改名即断；`_` 开头的键不参与自动映射（可留私有变量）。

**收敛：一句话记住**

> 端口是节点的带方向类型契约，黑板键是树的数据名，二者多对一；方向约束靠"构建期分表"实现，`OUTPUT` 必须绑键、`{@key}` 直通根黑板。

**易错点**

- 误以为端口和黑板键"一一对应" → 是**多对一**。
- 误以为 `OutputPort` 是"从黑板读" → 它是**写**黑板。
- 误以为 `_autoremap` 是好东西 → 它让依赖从 XML 里消失，排查困难。

## A8 · XML 格式

> **本节推导线**：XML 里到底能写哪几样东西？→ `<TreeNodesModel>` 是干嘛的、能删吗？→ 为什么要把树放在 XML 而不是 C++ 里写死？

**第 1 步：XML 里到底能写哪几样东西？**

一句话：`<BehaviorTree>` 定义树、`<SubTree>` 实例化并传参、`<include>` 做文件级复用、`<TreeNodesModel>` 是给工具看的元数据。把树的形态放在 XML，本质是把**高频变更的编排**与**低频变更的实现**分离。

```mermaid
flowchart TD
    ROOT["root<br/>BTCPP_format=4<br/>main_tree_to_execute=MainTree"]
    ROOT --> INC["include<br/>path=sub.xml"]
    ROOT --> BT1["BehaviorTree ID=MainTree"]
    ROOT --> BT2["BehaviorTree ID=Navigate"]
    ROOT --> MODEL["TreeNodesModel<br/>节点/端口声明"]
    BT1 --> SEQ["Sequence"]
    SEQ --> ST["SubTree ID=Navigate<br/>target={wp1}"]
    ST -.->|"实例化"| BT2
```

| 元素 | 作用 | 参与执行 |
|---|---|---|
| `<root BTCPP_format="4">` | 文件根，声明格式版本（必填） | — |
| `main_tree_to_execute` | 默认执行哪棵树（API 可覆盖） | 是 |
| `<BehaviorTree ID="...">` | 定义一棵树，ID 全局唯一 | 是 |
| `<SubTree ID="..."/>` | 实例化另一棵树（解析期展开） | 是 |
| `<include path="..."/>` | 合并另一个 XML（支持相对路径、检测循环） | 否，解析期 |
| `<TreeNodesModel>` | 节点/端口/类型声明 | 否，纯元数据 |

**第 2 步：`<TreeNodesModel>` 是干嘛的、能删吗？**

它**不影响执行**，删掉照样跑。作用是让 Groot2、XSD 校验器、代码生成器知道节点接口。

```xml
<TreeNodesModel>
    <Action ID="MoveTo">
        <input_port  name="target_x" type="double" default="0.0"/>
        <output_port name="reached_x" type="double"/>
    </Action>
</TreeNodesModel>
```

> **关键点：它是 `providedPorts()` 的"第二份副本"**
> 执行的事实来源是 C++ 的 `providedPorts()`；`TreeNodesModel` 只是文档。两者不一致时**没人报错**。
> 所以应该用 `bt4_nodes_model` 自动生成，而不是手写。

**第 3 步：为什么要把树放在 XML 而不是 C++ 里写死？**

| 收益 | 说明 |
|---|---|
| 改结构不重编译 | 调优先级、加兜底，改 XML 重启即可 |
| 可视化 | Groot2 的画布就是文件 |
| 可 diff / 可评审 | 一眼看出分支顺序变化 |
| 可静态校验 | XSD 在不运行时就检查节点名/端口名/类型 |
| 非 C++ 角色可编辑 | 行为设计师、测试工程师 |
| 与插件解耦 | 节点可来自动态库，XML 只引用名字 |

代价：拼写错误运行期才暴露；无 IDE 跳转；需要额外工具链。

**收敛：一句话记住**

> XML 放的是"编排"（易变）而不是"实现"（稳定）；`TreeNodesModel` 只是 `providedPorts()` 的文档副本，删了照跑、不一致没人报错。

**易错点**

- 误以为 `TreeNodesModel` 参与执行 → 它是纯元数据，删掉照样跑。
- 误以为 `TreeNodesModel` 和 `providedPorts()` 会自动保持一致 → 两者不一致没人报错，应用 `bt4_nodes_model` 自动生成。
- 误以为 XML 放树只是为了"好看" → 它的核心收益是**改编排不重编译**，把易变与稳定分离。
