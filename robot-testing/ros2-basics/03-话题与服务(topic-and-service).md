# 第 3 章 话题、服务与接口（学习笔记）

> 更新：2026-12-08 ｜ 标签：ROS2, 话题, 服务, 接口, QoS ｜ 来源：鱼香ROS《动手学ROS2》第 3 章（Humble）

## 1. 本章要解决什么

上一章解决"节点怎么跑起来"，这一章解决**节点之间的数据怎么传**，三件事：

- **通道**：进程内 / 同机跨进程 / 跨机，对应共享内存、TCP/UDP，以及屏蔽这些差异的**中间件**。
- **模型**：**话题**（发布/订阅，单向、高频、多对多）和**服务**（请求/响应，一问一答）。
- **约定**：**接口**（.msg / .srv / .action）定义字段，序列化保证跨语言、跨平台。

从测试岗换算成三句话：**通不通**看 `ros2 topic list` / `info`、`rqt_graph`；**对不对**看 `ros2 topic echo`、`ros2 interface show`；**为什么不通**查 QoS、类型、服务端是否在线、`ROS_DOMAIN_ID`。

原有的 CAN/UDS 经验可以借用但别硬套：CAN 报文 ≈ 带 ID 的字节流，话题 ≈ **带名字和类型的消息流**；UDS 一问一答 ≈ 服务，但 ROS2 服务没有 UDS 那种标准否定响应码，也没有会话保持。

## 2. 核心概念

### 2.1 通信底座：从字节到中间件

- 通信要解决两件事：**怎么连**（网络 / 进程间）、**怎么约定格式**（字段、长度、错误检测）。
- 只有 TCP/UDP 还不够：分布式系统要**自动发现、类型协商、QoS、序列化**，这就是**通信中间件**；ROS2 把通信层交给 DDS（Humble 常用 Fast DDS）。

| 层 | 代表 | 特点 | 和 ROS2 的关系 |
|---|---|---|---|
| 网络传输 | TCP / UDP | TCP 可靠但慢；UDP 快但会丢 | DDS 都可选，数据默认走 UDP，可靠性由 QoS 兜底 |
| 进程间 | 共享内存 SHM | 同机高吞吐、低时延，`ipcs -m` 可观察 | Fast DDS 可开启 SHM 传输 |
| 消息库 | **ZMQ** | 极轻量，自带 pub/sub、req/rep 套接字；需自己定协议、自己管发现 | **不是** ROS2 通信层，只在资源受限或非 ROS 场景当轻量替代 |
| 中间件 | **DDS（Fast DDS 等）** | 标准化 RTPS，自带发现与 QoS，有类型系统 | ROS2 默认通信底座 |

### 2.2 话题：发布 / 订阅

- 发布者往一个**话题名**上发，订阅者订阅同名收；双方互不知道对方存在，靠 DDS 自动配对。拓扑支持 1:1、1:n 广播、n:1 汇聚、n:n 总线式，节点也可订阅自己发布的话题。
- 特性：**单向、无应答、无返回**，适合周期性流数据（传感器值、状态、控制指令广播）；要"拿到结果"用服务。
- **序列化**：接口生成各语言类，发送方序列化成字节、接收方反序列化，因此能跨语言（C++/Python 互通）、跨平台、跨设备。
- **铁律：同一话题上所有发布者和订阅者必须用相同消息接口**。不一致时 DDS 不建连接，**通常不报错**。
- 看拓扑用 **`rqt_graph`**：节点是圆圈、话题是连线，一眼看清谁发谁收、断在哪，可用 Hide / Group 过滤。

### 2.3 服务：请求 / 响应

- 客户端发**请求**，服务端处理后返回**响应**；适合作业型短任务（开关、标定、查询）。
- 两条硬规则：**同一服务名有且只有一个提供者**；**同一服务可被多个客户端调用**。

| 维度 | 话题 | 服务 |
|---|---|---|
| 方向 | 单向 | 请求 → 响应 |
| 端点关系 | 多对多 | 1 个服务端 : n 个客户端 |
| 适合 | 流数据、状态广播 | 短命令、查询、配置 |
| 失败表现 | 收不到 / 丢帧 / 频率掉 | 调用超时、无响应、结果不对 |

### 2.4 接口：msg / srv / action

- 接口是一种**规范**：固定"传什么字段"，换设备、换语言不改上层（雷达统一输出 `sensor_msgs/msg/LaserScan`，作用像统一 USB 口）。
- 三类：`.msg`（话题，字段列表）、`.srv`（服务，请求 `---` 响应）、`.action`（动作，目标 `---` 结果 `---` 反馈，机制第 4 章展开），都用 `---` 分段。
- 内置包：`std_msgs`（`String`、`Int32` 等基础包装类型）、`example_interfaces`（`AddTwoInts`）、`sensor_msgs` / `geometry_msgs` / `nav_msgs`；`ros2 interface package <包名>` 可列出某包全部接口。
- **自定义接口三步**：① 建接口包（`ament_cmake` + `rosidl_default_generators`）→ ② 在 `msg/`、`srv/` 写文件 → ③ `colcon build` 生成 C++ 头文件与 Python 模块。`package.xml` 加 `member_of_group`（`rosidl_interface_packages`），`CMakeLists.txt` 用 `rosidl_generate_interfaces(...)`；字段嵌套了别的包的类型时，依赖和 `DEPENDENCIES` 都要写。
- **原始类型 vs 包装类型**：原始类型是 ROS2 内置的基本标量（`bool`、`byte`、`char`、`float32/64`、`int8/16/32/64`、`uint8/16/32/64`、`string`），加 `[]` 变数组；包装类型是**嵌套**（`Image` 含 `Header` 含 `Time`，拆到底都是标量）。序列化上：标量定长，`string` 和变长数组带**长度前缀**，定长数组省开销——跨语言、跨版本最易在这里出错。

### 2.5 QoS（最小补充）

> 原文这一节正文只有一条微信公众号外链，没有内容。**原文未展开，以下为最小补充（非原文）**，按常用资料整理，不代表原文观点：

| 策略 | 取值 | 含义 |
|---|---|---|
| Reliability | `RELIABLE` / `BEST_EFFORT` | 是否重传保证送达；传感器类常用 `BEST_EFFORT` |
| History / Depth | `KEEP_LAST(n)` / `KEEP_ALL` | 队列留几条；Depth 越小，处理慢时越容易丢旧数据 |
| Durability | `VOLATILE` / `TRANSIENT_LOCAL` | 后者给后启动的订阅者补发历史数据（类似 latched topic） |
| Deadline / Liveliness | 周期值 | 前者要求对方按周期更新、超时报警；后者检测发布者是否还活着 |

兼容性是最常踩的坑：QoS 不匹配时 DDS 直接**不建连接**，且往往不报错。

- 发布端 `RELIABLE` + 订阅端 `BEST_EFFORT`：**可兼容**，订阅端自愿降级。
- 发布端 `BEST_EFFORT` + 订阅端 `RELIABLE`：**不兼容**，订阅端可能完全收不到——话题在、订阅关系也在，就是没数据。

### 2.6 DDS 进阶要点

- **Fast DDS 是 DDS 的一个实现**，也是 ROS2 Humble 常用 RMW；同一套 RTPS 协议，原生 DDS 程序也能发/订消息（自己指定类型、话题名、域，传输层可选 UDP / TCP / 共享内存）。
- 与 ROS2 话题**在原理上可以互通**（同实现、同域、同话题名与类型映射）；原文只演示了原生 DDS 两个程序间收发，**未验证与 ROS2 节点互通**。Fast DDS 安装步骤原文有，**本笔记不展开**。

## 3. 关键命令与最小示例

先跑官方 demo 建立基线：`ros2 run demo_nodes_cpp talker` 与 `ros2 run demo_nodes_py listener`，再用 `rqt_graph` 看拓扑。

**话题 CLI**

| 命令 | 作用 | 测试用途 |
|---|---|---|
| `ros2 topic list` | 列出当前所有话题 | 话题是否存在 |
| `ros2 topic list -t` | 带消息类型 | 排除同名不同类型 |
| `ros2 topic info /chatter` | 发布者 / 订阅者数量 | 有人发吗、有人收吗 |
| `ros2 topic echo /chatter` | 打印实时内容 | 内容对不对 |
| `ros2 topic pub /chatter std_msgs/msg/String "{data: 'hi'}"` | 手动发布 | 造数据、验证订阅端 |
| `ros2 topic hz /chatter` | 统计发布频率 | **常用补充，原文未展开** |

`ros2 topic pub` 默认按 1 Hz 一直发，加 `--once` 只发一次，`-r 10` 改频率。

**接口 / 服务 CLI**

```bash
ros2 interface list                 # 当前环境可见的接口（source 后才含自定义接口）
ros2 interface show std_msgs/msg/String
ros2 service list                   # 起 examples_rclpy_minimal_service 后可见 /add_two_ints
ros2 service type /add_two_ints
ros2 service find example_interfaces/srv/AddTwoInts
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 5, b: 10}"
```

YAML 里**冒号后必须有空格**（`a: 5` 不是 `a:5`），否则调用直接解析失败。

**自定义接口骨架**

```bash
ros2 pkg create my_interfaces --build-type ament_cmake --dependencies rosidl_default_generators
# 写 msg/RobotStatus.msg、srv/MoveRobot.srv
colcon build --packages-select my_interfaces && source install/setup.bash   # 不 source 看不到新接口
```

**代码骨架**（C++；Python 对应 `create_publisher/create_subscription/create_service/create_client`）

```cpp
auto pub = node->create_publisher<std_msgs::msg::String>("chatter", 10);  // 10 = KEEP_LAST 深度
auto sub = node->create_subscription<std_msgs::msg::String>("chatter", 10, cb);
auto srv = node->create_service<example_interfaces::srv::AddTwoInts>("add", handler);
auto cli = node->create_client<example_interfaces::srv::AddTwoInts>("add");
if (!cli->wait_for_service(std::chrono::seconds(1))) { /* 服务端没上线，别发请求 */ }
```

服务端回调要填 `response` 并返回；客户端异步：C++ 用 `async_send_request(request, cb)`，Python 用 `call_async(request).add_done_callback(cb)`。回调都占执行器，**别在回调里 sleep**（见易错点 4）。

## 4. 测试视角

每条都是一个可执行测试点：**怎么观察、异常长什么样、往哪层定界**。

| # | 检查项 | 命令 / 手段 | 异常现象 | 定界方向 |
|---|---|---|---|---|
| 1 | 话题是否存在 | `ros2 topic list` | 列表里没有 | 节点没起、launch 参数错、namespace 不同、`ROS_DOMAIN_ID` 不同 |
| 2 | 有人发 / 有人收 | `ros2 topic info /x` | publisher / subscriber 数为 0 | 发端没启动、收端话题名写错 |
| 3 | 频率是否漂移 | `ros2 topic hz` | 低于设计值、抖动大、间歇断流 | 回调阻塞、CPU 打满、队列深度太小、网络丢包 |
| 4 | 内容与类型 | `echo` + `interface show` | 字段缺失、单位/坐标系不对 | 接口版本不一致、语义理解错 |
| 5 | QoS 是否匹配 | `ros2 topic info -v /x` | `echo` 有数据、业务节点不收 | 订阅端 `RELIABLE` 对发布端 `BEST_EFFORT` |
| 6 | 时间是否正确 | `ros2 topic echo /x` 看 `header.stamp` | 时间戳跳变、恒为 0 | 时钟源不同（`use_sim_time`、bag 回放） |
| 7 | 服务端是否唯一 | 起两个同名服务端再 `ros2 service list` | 调用结果时好时坏 | 架构违规：一个服务名只应有 1 个提供者 |
| 8 | 服务调用超时 | `ros2 service call` 卡住等待 | 一直等、最后超时 | 服务端没起、服务名不一致、回调阻塞、任务过长 |
| 9 | 接口版本一致性 | 两侧 `ros2 interface show <同类型>` 逐字段比对 | 类型名一样、字段不同，通信静默失败 | 两侧安装包版本不同 |
| 10 | 域隔离 | `echo $ROS_DOMAIN_ID` + `ros2 topic list` | 一台机器有、另一台没有 | 域 ID 不同、多机组播/发现被拦 |

三个高频组合拳：

- **"`echo` 有数据但业务无反应"**：按 **QoS → 类型 → 时间 → 话题名** 顺序排。`echo` 用自身默认 QoS，它能看到只说明"存在兼容组合"，**不能证明业务节点也收得到**。
- **"服务调用超时"**：先 `ros2 service list` 区分"没上线 / 上线不响应"，再用 `ros2 service type` 核对接口，最后查服务端是否卡在耗时回调。
- **"服务一跑，话题就停"**：服务回调里做长任务（`sleep`、死循环、等锁）会占住执行器，同节点的定时器和订阅回调一起停；多通信方式混跑时的相互阻塞，是机器人系统里很典型的隐藏缺陷。

留证：复现时 `ros2 bag record /a /b` 录包，事后离线 `echo`、回放、对时间轴（工具见第 5 章）。

## 5. 易错点

1. **QoS 不匹配不报错**：发 `RELIABLE`、收 `BEST_EFFORT` 能通，反过来收不到；"话题在、订阅者在、就是没数据"先查 QoS。
2. **同一话题必须同接口**：只升级一侧接口包后字段变了，DDS 直接不配对，日志通常什么都不打印。
3. **服务名重复**：同名起两个服务端，调用落到谁身上不确定；服务端唯一是设计约束。
4. **服务回调里做长任务**：`sleep`、死循环、等锁都会阻塞执行器，同节点定时器/订阅回调一起停，表现为"另一个话题突然没数据"。
5. **忘加依赖或忘 source**：C++ 少写 `find_package` / `ament_target_dependencies` 编译报找不到头文件；Python 少写 `setup.py` 的 `entry_points` 则 `ros2 run` 找不到；接口包不 `source install/setup.bash`，`ros2 interface list` 里就没有。
6. **`ros2 service call` 的 YAML 空格**：`{a: 5, b: 10}` 合法，`{a:5}` 解析失败——最常卡住新手的一步。
7. **把 `ros2 topic pub` 当一次性工具**：不加参数会一直发，污染正在观测的话题；只发一次用 `--once`。

## 6. 自测题

1. 一个话题有 3 个发布者、2 个订阅者，每个订阅者收到几路数据？3 个发布者必须遵守什么约束？
2. `ros2 topic echo` 能看到数据但你的节点回调不打印，至少说 3 种原因和验证命令。
3. 发布端 `BEST_EFFORT`、订阅端 `RELIABLE` 会怎样？反过来呢？为什么？
4. 自定义一个服务接口分几步？`.srv` 放哪个目录？`package.xml` 和 `CMakeLists.txt` 各要加什么？
5. `ros2 service call` 一直无响应，如何用 CLI 区分"服务没上线""服务名/类型不对""服务端阻塞"？

## 7. 原文与版本

- 原文：[鱼香ROS《动手学ROS2》Humble 版 第 3 章 章节导读](https://fishros.com/d2lros2/#/humble/chapt3/章节导读)
- 版本：**ROS2 Humble / Ubuntu 22.04**。原文部分截图来自 Foxy 时期，命令输出可能与 Humble 有差异，以本机 `ros2 <cmd> -h` 为准。
- 覆盖的原文小节：章节导读（1 节）；从底层理解通信、通信中间件之 ZMQ（2.1）；话题入门、话题之 RCLCPP / RCLPY 实现（2.2、3 节）；服务入门、服务之 RCLCPP / RCLPY 实现（2.3、3 节）；接口介绍、自定义接口 RCLCPP / RCLPY 实战（2.4、3 节）；原始数据类型与包装类型（2.4）；通信质量 QoS 配置指南（2.5，原文仅外链）；Fast-DDS 环境搭建、使用 DDS 进行订阅发布（2.6 要点，安装从略）。
- **原文缺口 / 边界**：QoS 原文只有外链，2.5 为补充内容、不代表原文；`ros2 topic hz` 原文未展开；Action 通信机制在第 4 章；Fast DDS 安装步骤与原生 DDS 代码不展开，"原生 DDS 可与 ROS2 话题互通"是原理说明、原文未验证；原文图片与示例代码不转载。
