# 第 4 章 参数、Action 与生命周期（学习笔记）

> 更新：2026-12-08 ｜ 标签：ROS2, 参数, Action, 生命周期 ｜ 来源：鱼香ROS《动手学ROS2》第 4 章（Humble）

## 1. 本章要解决什么

第 3 章的话题/服务解决了“发数据”和“调一次接口”，但机器人控制还有两类需求没覆盖：**节点的行为要能不改代码就调整**、**长任务要能看进度、能中途取消**。本章给三样东西：

- **参数**：把写死在源码里的值（周期、阈值、日志级别）变成节点对外的配置项，一条命令就能改——也就是“参数让节点可配置”。
- **Action**：为“发一个目标、跑几十秒、中间要反馈、随时可取消”的任务（导航到点、机械臂抓取）准备的通信方式。
- **生命周期节点**：把“启动顺序”变成可查询、可控制的状态机，解决 ROS1 里启动顺序不可控（传感器还没起来就开始读数据）的问题。

开环/闭环一句话带过：开环按预设命令执行、不校正；闭环用传感器反馈实时修正，机器人控制里闭环更常用，而参数正是把闭环控制器的增益、周期做成可调项的手段（原文开环/闭环小节仅概念介绍，未展开控制算法——**原文未展开**）。

## 2. 核心概念

### 2.1 参数

| 要点 | 说明 |
|---|---|
| 定义 | 参数是**节点的一个配置值**（键值对：名字 + 值），可理解为“节点的设置” |
| 作用域 | 属于**某个节点**，不是全局参数服务器；同名参数在不同节点上互不影响 |
| 类型 | `bool` / `int64` / `float64` / `string` 及各自数组；另有 `byte[]`（可放图片、点云等原始字节） |
| 运行时修改 | 立即生效，但**只存在于内存**：节点重启后回到默认值 |
| 持久化 | `set` 不落盘；要 `dump` 成 yaml，再 `load` 或启动时 `--params-file` 带回 |
| 底层原理 | 参数不是独立“总线”，是用**服务**实现的读写（见 2.4） |
| 公共参数 | `use_sim_time` 每个节点都带，决定是否用 `/clock` 仿真时间；默认 false，`ros2 param list` 里能直接看到 |

### 2.2 Action：为什么服务不够

用服务做“移动到目标点”会卡在三件事上：**目标有没有被接住说不清**（服务调用返回前对执行一无所知）；**跑到一半到哪了没有反馈**（只有最后一次性返回）；**想让它停下来没有通道**（无法通知服务端取消）。

Action 用三部分补上：**目标（goal）**——客户端说做什么，服务端明确答复接受/拒绝；**反馈（feedback）**——执行中周期性汇报进度；**结果（result）**——结束时给出终态与结果码（SUCCEEDED / ABORTED / CANCELED）。适合导航、机械臂这类长任务。

> 拆分模型记牢：**一个 Action = 3 个服务 + 2 个话题**。服务：发送目标、取消执行、获取结果；话题：反馈、状态。排查命令见 3.2。

### 2.3 四种通信机制对比

| 机制 | 方向 | 同步/异步 | 有无反馈 | 典型场景 | 测试手段 |
|---|---|---|---|---|---|
| 话题 Topic | 单向发布-订阅 | 异步 | 无（发布者不知道谁收） | 传感器数据、状态广播 | `ros2 topic list/echo/hz/info`，看频率、内容、QoS |
| 服务 Service | 双向请求-应答 | 同步（客户端等响应） | 无中间反馈，只有最终响应 | 一次性命令、查配置 | `ros2 service list/type/call`，看响应与超时 |
| 参数 Param | 双向（基于服务） | 同步 | 无 | 节点配置、调试 | `ros2 param list/get/set/describe/dump/load`，看类型/范围/持久化 |
| 动作 Action | 双向（目标→反馈/结果） | 异步 | 有（feedback + status） | 导航、机械臂等长任务 | `ros2 action list/info/send_goal --feedback`，看结果码/取消/反馈周期 |

### 2.4 参数的原理：就是服务

运行任意节点后 `ros2 service list`，会多出 6 个参数相关的服务，例如 `/<node>/list_parameters`、`get_parameters`、`set_parameters`、`describe_parameters`、`get_parameter_types`、`set_parameters_atomically`。`ros2 param list/get/set` 本质是在调这些服务，所以“参数能不能远程改”最终取决于这些服务在不在、DDS 层能不能通。

### 2.5 生命周期节点

| 状态 | 含义 |
|---|---|
| Unconfigured 未配置 | 起始状态；出错后也回到这里，方便重新配置 |
| Inactive 非活跃 | 资源（发布者/订阅者）和配置（参数、内部变量）已就绪，但**什么都不做**：不发布、不处理，数据可缓存但不可读 |
| Active 活跃 | 正常执行：收发数据、触发回调 |
| Finalized 已完成 | 节点被销毁，只能结束 |

主要迁移（概念）：`configure`（未配置→非活跃）、`activate`（非活跃→活跃）、`deactivate`（活跃→非活跃）、`cleanup`（非活跃→未配置）、`shutdown`（任意状态→已完成）；迁移途中还有 `configuring/activating/deactivating/cleaningup/errorprocessing` 等过渡态。价值在于启动顺序从“靠 sleep 碰运气”变成**查状态后按需迁移**：可重复、可恢复（Inactive 下改参数再 activate，不用重启进程）。

## 3. 关键命令与最小示例

### 3.1 参数 CLI

| 命令 | 作用 | 观察点 |
|---|---|---|
| `ros2 param list` | 列出所有节点及参数名 | 末尾固定有 `use_sim_time` |
| `ros2 param get <node> <param>` | 取值 | 返回值与类型（如 255 / integer） |
| `ros2 param set <node> <param> <value>` | 改值 | `Set parameter successful`，立即生效 |
| `ros2 param describe <node> <param>` | 看描述与约束 | 类型、描述、min/max 范围 |
| `ros2 param dump <node>` | 存快照到 `./<node>.yaml` | 文件里的节点名与参数列表 |
| `ros2 param load <node> <file>` | 把 yaml 写回运行中的节点 | 批量生效 |

```bash
ros2 run turtlesim turtlesim_node          # 终端 1
ros2 param list                            # 终端 2
ros2 param get /turtlesim background_b
ros2 param set /turtlesim background_b 10  # 背景色变化 = 参数生效
ros2 param dump /turtlesim                 # 生成 ./turtlesim.yaml
ros2 param load /turtlesim ./turtlesim.yaml
# 启动即加载：不用先 set 再 dump
ros2 run turtlesim turtlesim_node --ros-args --params-file ./turtlesim.yaml
```

运行时传单个参数：`ros2 run <pkg> <exe> --ros-args -p <name>:=<value>`。

### 3.2 Action CLI

```bash
ros2 action list                            # 动作名
ros2 action list -t                         # 带接口类型
ros2 action info /turtle1/rotate_absolute   # 有几个 client / server
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.6}"
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.5}" --feedback
```

不加 `--feedback` 时输出只有 goal 和 result；加上后能看到 `Feedback: remaining: ...` 逐渐收敛到 0，最后打印 `Goal finished with status: SUCCEEDED`。

取消：示例用 turtlesim 键盘节点的 F 键取消旋转（由另一个客户端发取消请求）；**Humble 的 `ros2 action` 没有 cancel 子命令**，代码里靠 `is_canceling()` / `is_cancel_requested` 在循环中检测——CLI 取消**原文未展开**，实测以代码客户端为准。自定义 Action 接口是一个 `.action` 文件三段式（goal / result / feedback，用 `---` 分隔），不是三个独立 msg 文件。

### 3.3 生命周期 CLI（补充，原文未展开）

```bash
ros2 lifecycle list /lifecycle_demo          # 当前状态下可用的迁移
ros2 lifecycle get /lifecycle_demo           # 当前状态
ros2 lifecycle set /lifecycle_demo configure
ros2 lifecycle set /lifecycle_demo activate
```

## 4. 测试视角

核心思路：每个机制都有“配置/请求进得去、响应/状态出得来”的通道，测试就是在这条通道上造异常。

### 4.1 参数

| 用例 | 怎么造 | 期望现象 |
|---|---|---|
| 类型不符 | `ros2 param set /turtlesim background_b "abc"` | 设置失败并报类型不匹配；旧值不变 |
| 越界 | 先 `describe` 看 min/max，再 `set` 超出范围的值（如 `background_r 300`） | 声明了范围的参数应被拒绝并给出原因；未声明范围时可能被接受，需在业务层确认 |
| 未声明参数 | `ros2 param get /turtlesim not_exist` | 报 `Parameter not set` 一类错误 |
| 修改不持久 | set 成功 → Ctrl+C 重启节点 → 再 get | 回到默认值（最容易被误判成 bug 的现象） |
| 多节点同名 | 两个节点都声明 `rcl_log_level`，分别 `param set` | 用全名指定，只影响目标节点 |
| 生效延迟 | set 后看节点日志输出 | 原文实现靠定时器轮询（示例 500ms），生效有延迟 |

观测命令：`ros2 param list`、`ros2 param get`、`ros2 service list | grep -E "get_parameters|set_parameters"`（确认参数服务在）。

### 4.2 Action

| 用例 | 怎么造 | 期望现象 |
|---|---|---|
| 目标被拒绝 | 发超出服务端接受范围的目标（示例按距离判断） | 客户端打印被拒绝，不进入反馈/结果阶段 |
| 服务端不存在 | 只起客户端、不起 server | 卡在 `wait_for_action_server` / `Waiting for an action server to become available` |
| 执行中取消 | 发 goal 后发取消请求 | 反馈停止或很快结束，结果码 CANCELED，服务端打印收到取消 |
| 反馈缺失 | `ros2 topic hz /<action>/_action/feedback` | 频率与预期周期一致才说明反馈在发；无反馈但 SUCCEEDED = 客户端没订阅 |
| 结果码分支 | 分别验证成功、取消、异常中止 | SUCCEEDED / CANCELED / ABORTED 三种都要有用例 |
| 负向/边界目标 | 发负数、0、上限值 | 原文示例把布尔表达式塞进了 `fabs()`，只对正值生效，补一条负值用例 |

### 4.3 生命周期

| 用例 | 怎么造 | 期望现象 |
|---|---|---|
| “在但不干活” | `ros2 node list` 有节点，但话题没数据；`ros2 lifecycle get` 显示 inactive | 节点存活 ≠ 在发布，先查状态再怀疑通信 |
| 迁移顺序错误 | 向 unconfigured 节点直接 `ros2 lifecycle set ... activate` | 报迁移不可用/非法迁移，状态不变 |
| 可恢复性 | deactivate → 改参数 → activate | 不重启进程，按新参数执行 |
| 启动顺序 | 保证“传感器 Active 后才激活算法节点” | 算法节点在 Inactive 期间不消费数据，避免读到未就绪数据 |

## 5. 易错点

1. **把 `param set` 当持久化配置**：改完重启就丢，必须 `dump` + `load` / `--params-file`（或 launch 参数）才留得住。
2. **以为参数是全局的**：参数挂在节点名下，同名参数互不影响；`set` 时少写节点名会失败。
3. **对未声明参数直接 get/set**：节点默认不允许未声明参数，报错是接口没声明，不是“通信坏了”。
4. **把 Action 的“没反馈”当丢包**：`send_goal` 不加 `--feedback` 本来就只打印 goal/result；要排查反馈得看 `_action/feedback` 话题。
5. **忘了 Action 的 5 个底层端点**：`ros2 topic list` / `ros2 service list` 里带 `_action` 的服务和话题，是排查“goal 发不出去”的直接入口。
6. **以为取消是“立刻停”**：取消是请求，服务端在循环里检查后才响应，取消后可能再走一步，测试要给允许的停止延迟。
7. **把生命周期状态当日志**：`ros2 node list` 有节点不代表它在工作，inactive 状态不发布数据；先 `ros2 lifecycle get` 再查话题。

## 6. 自测题

1. 参数支持哪些数据类型？`byte[]` 适合放什么？`param set` 与 `param dump/load` 在“持久化”上各负责什么？
2. 用服务相关命令证明“参数读写底层依赖服务”：你会用 `service list` 和 `service call` 做什么？
3. 服务已能“发目标、收结果”，为什么长任务仍需要 Action？说出至少两个服务补不上的点。
4. 从 `ros2 action info` 和 `topic/service list` 出发，列出一次 Action 调用涉及的 3 个服务、2 个话题，并说明各自排查什么。
5. 一个节点 `ros2 node list` 有、话题却没数据：按生命周期和参数两条线，分别给出你的前三条排查命令。

## 7. 原文与版本

- 原文：鱼香ROS《动手学ROS2》Humble 版，第 4 章「ROS2 通信之参数与动作」— <https://fishros.com/d2lros2/#/humble/chapt4/章节导读>
- 覆盖小节：章节导读 / 开环与闭环控制 / 参数通信 / 参数之 RCLCPP / 参数之 RCLPY / Action 通信与自定义接口 / Action 之 CPP / Action 之 RCLPY / 通信机制对比 / 参数通信原理 / 生命周期节点。
- 版本说明：正文按 **ROS2 Humble（Ubuntu 22.04）** 整理；原文部分截图与命令来自更早版本（Foxy 时期），CLI 细节以本地 Humble 实测 `ros2 <cmd> -h` 为准。
- 原文缺口（本文已标注，不补写原文没有的内容）：参数变更通知未展开；生命周期节点只有状态说明，C++/Python 实例与 CLI 被注释掉；开环/闭环仅概念介绍；Action 的 CLI 取消无子命令。标“补充”处为本笔记扩展，不与原文观点混写。
- 本文为学习笔记：只做结论提炼与测试视角扩展，不复刻原文段落与配图。
