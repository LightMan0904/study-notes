# 第 1 章 ROS2 介绍与安装（学习笔记）

> 更新：2026-12-08 ｜ 标签：ROS2, 架构, DDS, 环境搭建 ｜ 来源：鱼香ROS《动手学ROS2》第 1 章（Humble）

## 1. 本章要解决什么

- 读者背景：做过 Linux 下的车载功能测试（CAN/UDS、日志定界），现在要补机器人侧的「运行环境 + 通信底座」。
- 本章不追求会写节点，只解决三件事：把 Linux/Ubuntu 补到能装、能看日志、能改配置的最小集；讲清 ROS2 是什么、为什么从 ROS1 换过来；在 Ubuntu 22.04 上装好 Humble 并跑通第一条发布-订阅链路。
- 原文路线：Linux 基础 5 节 → ROS2 前世今生与对比 → 安装与初体验 → 系统架构与 DDS 中间件。

## 2. 核心概念

### 2.1 ROS1 的问题与 ROS2 的动机

ROS 不是操作系统，而是装在 Linux/Windows/macOS 上的**软件库和工具集**，用话题、服务、参数、动作把机器人各组件连起来。ROS1 的硬伤：

- **中心化 Master 单点**：节点通信建立要经过主节点，主节点挂掉则全网通信异常。
- 通信基于 TCP，实时性差、系统开销大；对 Python3 支持差、消息机制不兼容、无加密机制。
- 老架构上不断打补丁，越来越臃肿，祖传代码难维护。

ROS2 的动机：保留「不重复造轮子」的思路，重做通信底座（改用 DDS、去掉 Master），补上实时性、多机协同、加密、生命周期管理等商用能力。

### 2.2 ROS1 vs ROS2（测试关心的差异）

| 维度 | ROS1 | ROS2 |
| --- | --- | --- |
| 通信核心 | 自研通信 + TCP，经 Master | 第三方 DDS，节点对等发现 |
| 单点故障 | Master 挂 → 全挂 | 无中心，支持 1:1 / 1:n / n:n |
| QoS | 基本没有 | 可靠性、持久性、寿命等可配置 |
| 平台 | 以 Linux 为主 | Linux / Windows / macOS / RTOS |
| 构建系统 | catkin | ament / colcon |

### 2.3 ROS2 五层架构

从下往上（对应原文「系统架构」「中间件 DDS 架构」两节）：

```
L5  rclcpp / rclpy / 应用   ← 语言客户端库 + 自己写的节点、launch、ros2cli、rqt
     ▲
L4  RCL / rclc              ← ROS Client Library 的 C 核心，rclc 为 C 客户端基础
     ▲
L3  RMW 抽象层              ← rmw 接口，统一屏蔽各家 DDS 差异
     ▲
L2  DDS 实现层              ← Fast DDS / Cyclone DDS / Connext 等具体实现
     ▲
L1  OS 层                   ← Linux / Windows / macOS / RTOS，负责硬件与底层网络
```

- 上层只认 RMW 接口，换 DDS 实现不用改业务代码；但**默认实现差异会直接影响发现、传输和性能**。
- 定界先看落在哪层：`ros2 node list` 看不到对端，大概率在 L2/L3 的发现与网络；节点可见但收不到数据，先查话题与 QoS，再怀疑网络。原文另列的 Java、Node.js 等社区语言库仅给外链，不展开。

### 2.4 DDS：ROS2 的通信底座

DDS（Data Distribution Service）是 OMG 制定的分布式通信标准，核心模型是**发布/订阅**：

- **参与者（Participant）** 围绕「主题」收发结构化数据，通信匿名、解耦；节点上线后**自动发现**同域的其他参与者，这是 ROS2 去掉 Master 的关键。
- **RTPS**：实时发布订阅协议，可跑在 UDP / TCP / 共享内存上，也是不同 DDS 实现互操作的基础。
- **QoS**：可靠性、持久性、冗余、寿命、传输设置等策略可调；ROS2 用 `rmw_qos_profile_*` 预设映射给上层。

| 优势 | 劣势 |
| --- | --- |
| 发布/订阅解耦，天然多对多；自动发现，无中心节点 | API 复杂、配置项多 |
| 延迟低、吞吐量高；丰富 QoS | 系统开销相对大（原文标注待数据论证） |
| RTPS 跨传输互操作 | 依赖底层网络与组播，不同 DDS 实现行为有差异 |

### 2.5 Humble 与 Ubuntu 22.04

- Humble 是 ROS2 的 **LTS 发行版**，官方二进制包针对 **Ubuntu 22.04（jammy）** 构建；书中入门篇装的就是 22.04 虚拟机（原文以截图操作为主）。
- 版本配对是硬约束：**ROS2 发行版 ↔ Ubuntu 版本** 必须对应，跨版本安装会依赖冲突或找不到包。
- 历史版本 Foxy 对应 20.04；原文截图拍摄较早，可能来自 Foxy 时代。原文中的「ROS2 版本对照表」是图片，**原文未展开**成文字。

## 3. 关键命令与最小示例

### 3.1 安装与环境（只记要点，不贴脚本）

| 事项 | 要点 |
| --- | --- |
| 前置与源 | Ubuntu 22.04 且 `lsb_release -cs` 为 `jammy`；按 ROS2 官方文档添加 apt 源与密钥后 `sudo apt update` |
| 安装 | `sudo apt install ros-humble-desktop`（桌面版含 rqt、turtlesim；资源受限设备可用基础版） |
| 环境生效 | `source /opt/ros/humble/setup.bash` 仅当前终端；写入 `~/.bashrc` 后新终端自动生效 |
| 安装目录 | `/opt/ros/humble`，多版本按 `/opt/ros/<distro>` 并存 |
| 卸载思路 | `sudo apt remove 'ros-humble-*'` 后 `sudo apt autoremove`，再清源与 `~/.bashrc` 里的 source 行 |
| 一键脚本 | 确实省事、可用，但**执行前先打开脚本审查**：确认改了哪些源、装了哪些包；本文不复制其中的第三方源/密钥命令 |

### 3.2 装完先自检

```bash
ros2 --help          # 能列出子命令，说明环境基本可用
ros2 doctor          # 体检发行版、RMW、网络，末尾给总体结论
echo $ROS_DISTRO     # 期望输出 humble
```

### 3.3 最小通信链路（原文初体验的两个游戏）

| 命令 | 作用 | 可观察现象 |
| --- | --- | --- |
| `ros2 run demo_nodes_cpp talker` | 发布者节点，周期发消息 | 终端持续打印 `Publishing: 'Hello World: N'` |
| `ros2 run demo_nodes_py listener` | 订阅者节点，收消息 | 每收到一条打印 `I heard: [Hello World: N]` |
| `ros2 run turtlesim turtlesim_node` | 海龟仿真节点 | 弹出窗口，海龟停在中央 |
| `ros2 run turtlesim turtle_teleop_key` | 键盘遥控，发布速度指令 | 该终端按方向键，窗口内海龟移动并画轨迹 |
| `rqt_graph` | 节点/话题计算图 | 看到 talker→listener 或 teleop→turtlesim 的箭头 |
| `ros2 doctor` | 环境体检 | 逐项检查并给出总体结果 |

- talker 与 listener 分别在**两个终端**启动，这是观察发布-订阅的最小实验：停掉一端，另一端马上感知不到新消息。
- 看数据走向用三个短命令：`ros2 node list`、`ros2 topic list`、`ros2 topic echo /turtle1/cmd_vel`。

### 3.4 Linux 最小集（够转 ROS2 就行，不当 Linux 教程）

| 主题 | 需要会的 |
| --- | --- |
| 文件、目录、权限 | `ls -al`、`cd`、`pwd`、`mkdir -p`、`cp`、`mv`、`rm -rf`（先核对路径）；`sudo` 提权、`chmod` 改权限 |
| 包管理 | `apt update`、`apt install`、`apt remove`；apt 走「换源 + 预编译包」路线，源码编译是另一条路 |
| 编译型 vs 解释型 | C++ 需 `g++` 编译后运行（`./a.out`）；Python 由解释器直接跑。ROS2 里对应 `colcon build` 与直接 `python3` |
| 工作习惯 | VS Code：装 C++/Python 插件、用集成终端、`code ./` 打开当前目录 |

- 虚拟机的安装过程原文以截图为主（Ubuntu 22.04 镜像，磁盘 80G、内存 8G 为示例值），无可提炼命令。
- 中文输入法、聊天软件等桌面内容只给外链或截图，**原文未展开**；CPU 架构、权限管理细节同样只给要点或外链。

## 4. 测试视角

把「环境」当成被测对象：先证明基线一致，再做功能验证；出现不一致时按层定界。

### 4.1 环境一致性清单

| 检查项 | 命令 | 通过标准 |
| --- | --- | --- |
| Ubuntu 版本 | `lsb_release -a` | 22.04 / jammy |
| ROS 发行版 | `echo $ROS_DISTRO` | `humble` |
| 包来源 | `apt-cache policy ros-humble-desktop` | 已装版本与源清晰，不是混装 |
| 环境变量 | `env`（筛 ROS_/AMENT_/COLCON_ 前缀） | 只有一套发行版路径残留 |
| 功能与包 | `ros2 doctor --report`、`ros2 pkg list` | 无明显 FAIL，包数量可作两机对比基线 |

### 4.2 source 顺序与「串环境」

- ROS2 的 shell 环境靠叠加：**先 source 底包 `/opt/ros/humble/setup.bash`，再 source 自己的 `install/setup.bash`**；顺序反了会找不到下层依赖。
- 多版本共存时后 source 的覆盖先 source 的：先 foxy 再 humble，`$ROS_DISTRO` 显示 humble，但 `$AMENT_PREFIX_PATH` 可能残留 foxy，属典型串环境。
- 复现问题前先开干净 shell，并确认已叠了哪些环境：

```bash
env | grep -E 'ROS_|AMENT|COLCON'   # 看当前叠了哪些环境
ros2 doctor                        # 串环境常见症状：包找不到或版本错乱
```

### 4.3 ROS_DOMAIN_ID 与网络隔离

- 只有同一 `ROS_DOMAIN_ID` 的节点才能互相发现；默认 0。两终端设成不同值后 `ros2 node list` 互相看不到，是**验证域隔离**的标准手法。
- 取值受 DDS 端口计算限制（有效范围 0–232，Linux 上建议 0–101，避开内核临时端口），团队内要统一约定，避免测试机互相串扰。
- DDS 自动发现默认依赖组播与 UDP 端口（默认从 7400 起），跨机/容器场景常见问题：防火墙或云上网络禁组播 → 单机正常、跨机不通；容器未用 host 网络 → 同机跨容器不通。
- 只在本机调试可设 `export ROS_LOCALHOST_ONLY=1`；改过 domain 或网络后先 `ros2 daemon stop` 再重查，避免发现缓存造成误判。

### 4.4 可直接写成用例的故障注入

1. 杀掉 talker，listener 输出停止 → 验证订阅端不崩溃、可继续等待。
2. 两终端设不同 `ROS_DOMAIN_ID`，确认互不可见；改回同一值并重启 daemon，确认恢复。
3. 注释掉 `~/.bashrc` 里的 source 行，确认 `ros2` 命令报找不到；故障前后各抓一次 `ros2 node list` 与 `rqt_graph` 留档。

## 5. 易错点

1. **装完直接敲 `ros2` 报找不到**：没 source，或只 source 过没写进 `~/.bashrc`；非交互 shell 可能不读 bashrc。
2. **Ubuntu 与发行版不匹配**：22.04 配 humble、20.04 配 foxy，混装会依赖冲突或装出空包。
3. **叠加顺序错**：先工作空间后底包 → 依赖找不到；先 foxy 后 humble → 环境变量混杂。
4. **一键脚本盲目执行**：不审查就 sudo 跑，容易引入不认识第三方源和旧密钥，后续 apt 报错难排查。
5. **跨机不通先怀疑代码**：应先查 domain id、组播/防火墙、容器网络，再查节点逻辑；ROS2 通信问题多发生在发现阶段。
6. **`ros2 run` 参数写错**：格式是 `<包名> <可执行名>`，不是节点名；可用 `ros2 pkg executables <包名>` 查真名。
7. **turtlesim 按键没反应**：键盘焦点不在 teleop 终端，或装的是基础版导致工具缺失。

## 6. 自测题

1. **ROS1 的 Master 挂掉会怎样？ROS2 用什么机制去掉中心节点？** 全部节点通信失效；ROS2 用 DDS 自动发现替代 Master。
2. **从下往上述说 ROS2 五层**，「节点列表看不到对端」优先查哪层？OS → DDS 实现 → RMW → RCL/rclc → rclcpp/rclpy/应用；先查 RMW/DDS 的发现与网络。
3. **DDS 中 RTPS 与 QoS 各解决什么问题？** RTPS 是互操作的传输协议；QoS 是通信质量策略，如 reliability（可靠/尽力）。
4. **为什么 Humble 通常搭配 Ubuntu 22.04？换成 20.04 会怎样？** 官方二进制按 22.04 构建；不匹配会依赖冲突或找不到包。
5. **两终端跑 talker/listener 但 listener 无输出，按什么顺序排查？** 同一 domain id → source/`ROS_DISTRO` 一致 → `ros2 node list` 是否互见 → 重启 daemon → 网络/组播。

## 7. 原文与版本

- 原文入口：[第 1 章 章节导读](https://fishros.com/d2lros2/#/humble/chapt1/章节导读)
- 覆盖小节：章节导读、Linux 基础 5 节（Linux 与 Ubuntu、虚拟机安装、常用指令、编程工具、常用软件）、ROS2 前世今生、ROS 与 ROS2 对比、动手安装 ROS2、ROS2 初体验、ROS2 系统架构、中间件 DDS 架构。
- 版本说明：本笔记**以 Humble 为准**；原文部分截图来自较早版本（Foxy），界面与输出可能不同，以 Humble 实际结果为准。
- 标注为缺口（原文未展开）：CPU 架构、权限管理仅给外链；中文输入法、聊天软件仅外链或截图；ROS2 版本对照表为图片未转文字；虚拟机安装章节以截图操作为主，无可提炼命令。
