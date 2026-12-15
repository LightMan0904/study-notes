# 机器人常用总线（测试与调试向）

> 更新：2026-12-15 ｜ 标签：机器人、CAN、CANopen、EtherCAT、Modbus、现场总线、测试、部署、调试 ｜ 适用：机器人测试 / 部署 / 调试 / 转岗学习

机器人通信不只有 ROS2/DDS 这一层。关节伺服、IO、底盘、电池、充电桩、传感器等设备，现场通常走 **CANopen、EtherCAT、Modbus** 等总线或串口；上层应用再通过驱动/网关把这些数据接进 ROS2 话题。测试只盯 ROS2，很容易在“总线没通/从站没起来/寄存器不对”时误判。

本模块只整理这三类总线的**机器人测试、部署、调试视角**：每条总线怎么定位、现场怎么接、协议看什么、怎么测、出问题怎么分层定界。不是协议百科，不写协议栈实现。

## 1. 三条总线先看谁

| 优先级 | 总线 | 机器人里的典型位置 | 测试/调试第一入口 |
|---|---|---|---|
| P0 | **EtherCAT** | 机械臂/人形关节伺服、实时 IO、运动控制 | 拓扑、主从状态、WKC、DC、周期/抖动 |
| P0 | **CANopen / CAN FD** | AGV/AMR 底盘、BMS、电机驱动、传感器 | NMT、PDO/SDO、心跳、终端电阻、错误帧 |
| P1 | **Modbus RTU/TCP** | 充电桩、电源、BMS、温控、传感器、PLC | 串口参数、从站地址、寄存器表、超时/字节序 |

按机器人类型选读：

- **移动机器人 / AGV / AMR**：优先 CANopen、Modbus/RS-485、Ethernet + ROS2；EtherCAT 视底盘/执行机构架构选学。
- **工业机械臂 / 协作机器人**：优先 EtherCAT，再补 CANopen、功能安全；客户现场涉及 PLC 时再看 PROFINET/EtherNet/IP。
- **人形 / 双足**：优先 EtherCAT/CAN FD、Ethernet/PTP、相机链路；安全总线按产品补。
- **服务机器人**：优先 CANopen/Modbus、RS-485、Ethernet + ROS2；EtherCAT 按执行器方案选学。

> 只选一个先学：**Ethernet/Wireshark 是通用底座，EtherCAT 是机器人专属度最高的实时总线**；只记五个名字则是 EtherCAT、CANopen/CAN FD、Ethernet+PTP、ROS2/DDS、RS-485/Modbus。

## 2. 阅读顺序

1. [01 机器人总线地图](<01-机器人总线地图(robot-bus-map).md>)：先建立“机器人通信分层 + 三总线分工”的全局图。
2. [02 CAN 与 CANopen](<02-CAN与CANopen(can-and-canopen).md>)：底盘、电池、电机、传感器。
3. [03 EtherCAT](<03-EtherCAT(ethercat).md>)：关节伺服、实时 IO、DC/WKC。
4. [04 Modbus](<04-Modbus(modbus).md>)：充电桩、电源、传感器、外围设备。
5. [05 总线测试与排查清单](<05-总线测试与排查清单(bus-test-checklist).md>)：把三篇串成一条可执行的排查路径。
6. [99 术语表](<99-术语表(glossary).md>)：遇到缩写随时查。
7. [98 待补充资料清单](<98-待补充资料清单(backlog-checklist).md>)：后续按顺序扩展。

学习时每个概念都问三句：**怎么接？怎么观测？怎么造故障？** 答不出来就说明还停在名词层面。

## 3. 文件索引

| 文件 | 内容 | 状态 |
|---|---|---|
| [README.md](README.md) | 模块入口、优先级、阅读顺序、边界 | 已整理 |
| [01-机器人总线地图(robot-bus-map).md](<01-机器人总线地图(robot-bus-map).md>) | 分层、三总线对照、机器人类型、ROS2/DDS 关系、常见误解 | 已整理 |
| [02-CAN与CANopen(can-and-canopen).md](<02-CAN与CANopen(can-and-canopen).md>) | CAN/CANopen 区别、对象字典、NMT/PDO/SDO/EMCY、部署、测试 | 已整理 |
| [03-EtherCAT(ethercat).md](<03-EtherCAT(ethercat).md>) | 拓扑、状态机、WKC、DC、CoE、测试与调试 | 已整理 |
| [04-Modbus(modbus).md](<04-Modbus(modbus).md>) | RTU/TCP、RS-485、寄存器/功能码、测试与排障 | 已整理 |
| [05-总线测试与排查清单(bus-test-checklist).md](<05-总线测试与排查清单(bus-test-checklist).md>) | 五层排查、首查表、异常注入、证据包、用例模板 | 已整理 |
| [98-待补充资料清单(backlog-checklist).md](<98-待补充资料清单(backlog-checklist).md>) | 已完成项、后续顺序、目标文件、完成标准 | 维护中 |
| [99-术语表(glossary).md](<99-术语表(glossary).md>) | 总线通用 + CANopen/EtherCAT/Modbus 术语速查 | 已整理 |

## 4. 与其他资料的边界

- **CAN 物理层、仲裁、错误处理、CAN FD、CAN 测试**：见 [bus-protocols](../../bus-protocols/README.md)。本模块不重写 CAN 基础，只补 CANopen 和机器人关注点。
- **CAN/以太网 vs ROS2/DDS 的跨域对比、时间/数据/测试影响**：见 [adas-vs-robotics/05 中间件时间与数据](<../../adas-vs-robotics/05-中间件时间与数据(middleware-time-and-data).md>)。
- **ROS2 节点/话题/服务/参数/Action、QoS、rosbag**：见 [robot-testing/ros2-basics](../ros2-basics/README.md) 和 [测试手册](<../10-测试手册(test-playbook).md>)。
- **术语**：本模块查 [99 术语表](<99-术语表(glossary).md>)；CAN 基础术语查 [bus-protocols/99](<../../bus-protocols/99-术语表(glossary).md>)；ROS2 术语查 [ros2-basics/99](<../ros2-basics/99-术语表(glossary).md>)。

本模块暂不展开：**PROFINET/EtherNet/IP、TSN、IO-Link、Ethernet/PTP、FSoE/PROFIsafe/CIP Safety**。它们在总线地图和术语表里只标位置与基础概念，后续按 [98 清单](<98-待补充资料清单(backlog-checklist).md>) 的顺序再补；项目上遇到具体型号，以设备手册和主站工具为准。

## 5. 编号约定

- `01–05`：正文，按“地图 → 三种总线 → 测试清单”阅读。
- `06–15`：留给后续正文，目标文件名在 98 清单里先占位。
- `98`：待补充资料清单，维护用，不是正文。
- `99`：术语表，遵循仓库 `99-术语表` 的约定。

## 6. 写作与测试口径

- 参考官方/标准入口：CiA 301/402/306、IEC 61158/61784-2、ETG 规范与 ESI、Modbus Organization 的 Application Protocol / Serial Line / TCP 规范、TIA-485；只做自己的总结，不整段复制付费规范。
- 阈值、周期、波特率、超时等写“常见值/示例”，实际以项目规格、设备手册和官方最新版本为准。
- 工具命令是通用示例，可能随版本/主站/驱动不同；使用前核对 `--help` 和现场工具版本。本仓库的命令**不代表已在真实机器人或台架上执行过**。
- 不含公司、客户、项目、车型、内部型号、真实序列号、真实 IP、真实日志；示例用 `can0`、`192.0.2.10`、Node ID `1` 等占位。
- 不放图片、脚本、缓存；图用 ASCII，命令放代码块。
- 测试工程师的目标是**定界和取证**：能判断问题在物理层、协议状态、数据映射还是应用/ROS2，不需要自己写主站/从站协议栈。

## 7. 更新记录

- 2026-12-15：新增 `robot-testing/robot-buses/`，整理机器人常用总线 CANopen / EtherCAT / Modbus、测试排查清单、术语表和待补充资料清单。
