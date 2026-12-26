# 机器人测试（学习索引）

> 目标：从车载电子 / 智驾功能测试转向机器人测试。
> 本目录只记录**通用技术知识、学习路线和测试方法**，不含公司、客户、项目、车型、真实日志或内部资料。

## 1. 起点与目标

已有背景（不写具体身份信息）：

- 做过车载 Linux 终端、智驾泊车 / 紧急制动等功能测试；
- 熟悉 CAN / UDS / 以太网、CANoe / 周立功、Linux 命令、日志抓取与初步定界；
- 有搭台架、跑实车、写测试报告和推动缺陷闭环的经验。

转机器人测试需要补的不是“测试方法”，而是**被测对象的知识**：

1. 机器人软件怎么组织：节点、话题、服务、参数、Action；
2. 机器人系统怎么通信：现场总线/工业以太网（CANopen / EtherCAT / Modbus）与 DDS、QoS、域 ID、多机发现；
3. 机器人问题怎么复现：launch、rosbag、RViz / RQT、仿真；
4. 测试怎么定界：应用 → 节点通信 → 中间件 → 网络 / 系统。

本目录的笔记围绕这四件事整理，来源见每篇开头的引用块。

## 2. 学习路线（核心 10–12 天；总线模块按岗位另加 3–5 天）

| 阶段 | 学什么 | 验收（能独立做到） | 对应笔记 |
|---|---|---|---|
| 0. 环境（0.5 天） | Ubuntu 22.04 + ROS2 Humble | `ros2 run demo_nodes_cpp talker` 与 `ros2 run demo_nodes_py listener` 能互通 | [第 1 章](<ros2-basics/01-ROS2介绍与安装(ros2-intro-and-install).md>) |
| 1. 概念（2 天） | 节点、工作空间、功能包、colcon | 自建一个包，编译并启动自己的节点 | [第 2 章](<ros2-basics/02-节点与构建(node-and-build).md>) |
| 2. 通信（3 天） | 话题、服务、接口、QoS | 能 `topic echo/pub`、`service call`、看得懂 `rqt_graph` | [第 3 章](<ros2-basics/03-话题与服务(topic-and-service).md>) |
| 3. 配置与控制（2 天） | 参数、Action、生命周期 | 能改参数、发 goal 看 feedback、取消任务 | [第 4 章](<ros2-basics/04-参数与动作(param-and-action).md>) |
| 4. 工具与复现（3 天） | launch、RViz、RQT、rosbag、Gazebo | launch 一键起系统；录包后能离线回放定位 | [第 5 章](<ros2-basics/05-常用工具(tools).md>) |
| 5. 测试方法（1 天） | 分层定界、验证矩阵、排障流程 | 拿到一个“收不到数据”的问题，能按流程定位到层 | [测试手册](<10-测试手册(test-playbook).md>) |
| 6. 总线（按岗位，3–5 天） | CANopen / EtherCAT / Modbus 的定位、部署、测试 | 能按总线地图选型；能对一条链路做物理→协议→应用初判 | [总线模块](robot-buses/README.md) |

学习时每个概念都问三句：**怎么启动？怎么观测？怎么造故障？** 答不出来就说明还没学会。

> 练习工程建议放在 `~/ros2_ws` 或虚拟机里，**不要放进本笔记仓库**；本仓库只沉淀结论。

## 3. 目录

| 文件 | 内容 | 状态 |
|---|---|---|
| [ros2-basics/](ros2-basics/) | 鱼香ROS《动手学ROS2》入门篇（第 1–5 章）整理 | 已整理 |
| [ros2-basics/README.md](ros2-basics/README.md) | 课程地图、62 个可见小节覆盖表、原文缺口 | 已整理 |
| [ros2-basics/99-术语表(glossary).md](<ros2-basics/99-术语表(glossary).md>) | 术语速查（中英对照 + 命令 + 测试关注点） | 已整理 |
| [10-测试手册(test-playbook).md](<10-测试手册(test-playbook).md>) | 机器人测试的分层定界、验证矩阵、录包规范 | 已整理 |
| [robot-buses/](robot-buses/) | 机器人常用总线（CANopen / EtherCAT / Modbus），含测试清单、术语表和待补充清单 | 已整理 |

## 4. 车载测试 ↔ 机器人测试对照

| 车载测试里常见的东西 | ROS2 里对应什么 | 差异 / 注意 |
|---|---|---|
| CANoe / 周立功录制、回放报文 | `ros2 bag record / play` | bag 按话题存，带时间戳；回放可倍速、可选话题 |
| Trace / Graphics 实时看报文 | `ros2 topic echo`、`ros2 topic hz`、`rqt_plot` | 话题是结构化消息，不是裸字节；先看类型再看内容 |
| ECU / 节点拓扑 | `ros2 node list`、`rqt_graph` | 无 Master，靠 DDS 自动发现；域不同就互相看不见 |
| UDS 诊断请求 / 响应 | `ros2 service call`、`param get/set`、action goal | 服务是“一问一答”，长任务用 Action，不一一等价 |
| 标定 / 配置字 | `ros2 param dump / load` + launch 参数 | 运行时 `param set` 默认不持久，重启会丢 |
| 台架 / 整车环境 | `launch` 起多节点、Gazebo 仿真 | launch 可参数化，天然适合做测试环境复现 |
| 日志时间对齐、时钟 | bag 时间戳、`use_sim_time`、`--clock` | 回放与仿真要注意时钟源，否则时序结论会错 |
| 拔线 / 丢帧 / 异常注入 | 杀节点、QoS 不匹配、`ROS_DOMAIN_ID` 隔离 | DDS 默认尽力发现，网络 / 组播问题很常见 |

更系统的跨域对比（感知-规划-控制、测试方法、安全标准、能力迁移）：[adas-vs-robotics](<../adas-vs-robotics/README.md>)。本目录继续保留 ROS2 入门和测试手册，不重复跨域内容。

机器人的智能语音测试（声学前段、唤醒、ASR、NLU/对话、TTS、语音交互端到端与测试设计）单独放在 [voice-testing](../voice-testing/README.md)；本目录不重复语音算法与声学内容，机器人系统的 ROS2、总线与复现方法仍以本目录为准。

机器人 USB 相机/雷达/IMU/串口/Hub/ROS2 测试：[usb](../usb/README.md)。

## 5. 机器人常用总线（CANopen / EtherCAT / Modbus）

机器人通信不只有 ROS2/DDS：关节伺服/IO、底盘/电池、充电/传感器等还常走现场总线。优先看：

| 总线 | 机器人里的典型场景 | 笔记 |
|---|---|---|
| CANopen / CAN FD | AGV/AMR 底盘、BMS、电机驱动、传感器 | [02 CAN 与 CANopen](<robot-buses/02-CAN与CANopen(can-and-canopen).md>) |
| EtherCAT | 工业机械臂/协作机器人/人形关节伺服、实时 IO | [03 EtherCAT](<robot-buses/03-EtherCAT(ethercat).md>) |
| Modbus RTU/TCP | 充电桩、电源、温控、传感器、PLC | [04 Modbus](<robot-buses/04-Modbus(modbus).md>) |

- 先读 [01 总线地图](<robot-buses/01-机器人总线地图(robot-bus-map).md>)，不清楚“当前是哪种总线问题”时不要直接扎进协议字段。
- 测试排查从 [05 总线测试与排查清单](<robot-buses/05-总线测试与排查清单(bus-test-checklist).md>) 开始；术语查 [99 术语表](<robot-buses/99-术语表(glossary).md>)；后续扩展按 [98 待补充资料清单](<robot-buses/98-待补充资料清单(backlog-checklist).md>) 的顺序补。
- 边界：CAN 物理层/错误处理/CAN FD 见 [bus-protocols](../bus-protocols/README.md)；跨域对比见 [adas-vs-robotics/05](<../adas-vs-robotics/05-中间件时间与数据(middleware-time-and-data).md>)；本模块只写机器人现场总线，不重复 CAN 基础与跨域对比。

## 6. 写作与引用约定

- 一篇笔记一个 Markdown 文件，文件名使用 `x-中文(英文).md`，例如 `01-ROS2介绍与安装(ros2-intro-and-install).md`。
- 开头写标题、更新日期、标签和来源；引用原文只做**自己的总结**，不整段复制、不转贴原文图片。
- 不写公司名、客户名、项目名、内部型号、真实日志、内网地址、个人信息。
- 命令以 ROS2 **Humble** 为准；原文截图若来自 Foxy，以 `ros2 <cmd> -h` 的实际输出为准。
- 原文未展开的小节明确标注“原文未展开”，补充内容标注“补充”，不与原文观点混写。

## 7. 更新记录

- 2026-12-08：新增 `robot-testing/`，整理鱼香ROS《动手学ROS2》「（一）ROS2入门篇」第 1–5 章。
- 2026-12-15：新增 `robot-buses/` 机器人常用总线模块（总线地图、CANopen、EtherCAT、Modbus、测试排查清单、98 待补充清单、99 术语表）。
