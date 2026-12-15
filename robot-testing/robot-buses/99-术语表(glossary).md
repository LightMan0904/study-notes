# 机器人总线术语表（CANopen / EtherCAT / Modbus）

> 更新：2026-12-15 ｜ 标签：机器人、总线、术语、CANopen、EtherCAT、Modbus ｜ 适用：机器人测试 / 部署 / 调试速查

用法：先按“术语”查，重点看最后一列“测试/调试关注”。本表是测试速查，不是标准词典；只收与机器人总线相关的常用术语，标准定义以官方最新版本为准。CAN 物理层/错误处理术语见 [bus-protocols/99](<../../bus-protocols/99-术语表(glossary).md>)，ROS2/DDS 术语见 [ros2-basics/99](<../ros2-basics/99-术语表(glossary).md>)。

## 1. 通用总线与网络

| 术语 | 英文/缩写 | 一句话解释 | 测试/调试关注 |
|---|---|---|---|
| 现场总线 | Fieldbus | 面向现场设备（传感器、执行器、驱动）的工业通信网络，传统上以串行/总线型为主 | 物理层、终端、地址、主从、实时性、错误处理 |
| 工业以太网 | Industrial Ethernet | 在以太网上承载工业实时/控制协议的统称，如 EtherCAT、PROFINET、EtherNet/IP | 不是“能 ping 通”就够；还要看实时协议、拓扑、周期 |
| 主站/从站 | Master / Slave | 主站发起配置/周期/请求，从站响应或执行；CAN 物理层本身是多主仲裁，CANopen 用 NMT 主站管理 | 谁发周期、谁配置、谁恢复；从站是否在线/进状态 |
| 网关 | Gateway | 在不同总线/协议/网段之间转换数据的设备或软件 | 两侧配置是否都通；地址/寄存器/单位/超时映射 |
| PLC | Programmable Logic Controller | 工业控制器；常通过 PROFINET/EtherNet/IP/Modbus 与机器人/IO 交互 | 设备名/IP、GSD/EDS、地址映射、轮询/报警 |
| BMS | Battery Management System | 电池管理系统；常通过 CAN/CANopen 或 Modbus 上报电压/电流/SOC/告警 | 报文/寄存器定义、单位/精度、告警与恢复 |
| HMI | Human-Machine Interface | 人机界面/触摸屏；可能走 Modbus、Ethernet 或厂商协议 | 数据地址/刷新周期、掉线提示、权限 |
| 终端电阻 | Termination | 总线两端的匹配电阻（CAN/RS-485 常见 120 Ω），用于抑制反射 | 断电测阻值；两端是否都有；中间节点不要乱加 |
| 偏置 | Bias | 总线空闲时维持确定电平的电阻/电路（RS-485 常见） | 空闲误触发、长线/多节点时是否稳定 |
| 轮询 | Polling | 主站按周期逐个向从站发请求；Modbus 典型模式 | 轮询周期、超时、重试、从站忙/掉线时的行为 |
| 周期 | Cycle | 主站/控制循环重复执行的间隔 | 周期是否过短、实际抖动、CPU/主站能否跟上 |
| 抖动 | Jitter | 周期/响应时间的波动 | 伺服/控制质量；EtherCAT DC/主站负载相关 |
| PTP / gPTP | Precision Time Protocol / generalized PTP | IEEE 1588 / 802.1AS 时间同步；TSN/车载/机器人多传感器常用 | 主时钟、同步精度、跳变/失锁；与 EtherCAT DC 区分 |
| TSN | Time-Sensitive Networking | 一组以太网确定性增强标准（802.1AS/Qbv/Qav/Qbu 等） | 调度/优先级、时间同步、抖动/丢包；不是独立现场总线 |
| EMC | Electromagnetic Compatibility | 电磁兼容性；干扰/接地/屏蔽对总线稳定性的影响 | 电机/电源/充电设备旁的误码、掉站、重启 |
| 错误注入 | Fault Injection | 人为制造断线、错地址、丢包、超时等异常，观察检测与恢复 | 注入是否可复现、预期来自需求/安全规范、证据完整 |

## 2. CAN / CANopen

| 术语 | 英文/缩写 | 一句话解释 | 测试/调试关注 |
|---|---|---|---|
| CAN | Controller Area Network | 多主、广播、基于报文 ID 仲裁的现场总线 | 物理层/终端、波特率、错误帧、Bus-Off、总线负载 |
| CAN FD | CAN Flexible Data-Rate | CAN 帧增强：更大数据段、更高数据段速率 | 仲裁段/数据段配置、DLC、CRC、采样点、与经典 CAN 混跑 |
| CANopen | CANopen | 基于 CAN 的应用层/行规，定义对象字典、NMT、PDO、SDO 等 | Node ID、EDS/DCF、NMT 状态、PDO 映射、SDO、心跳/EMCY |
| 节点 ID | Node ID | CANopen 节点地址（常见 1–127），影响默认 COB-ID | 是否冲突、上电是否一致、换设备后是否匹配 |
| 网络管理 | NMT（Network Management） | CANopen 的节点状态/命令管理（启动、停止、复位等） | 谁发 NMT、节点是否到 Operational、复位/恢复行为 |
| 初始化 | Initializing / Boot-up | 节点上电/复位的初始阶段，常发 Boot-up 报文 | 上电时间、Boot-up/心跳、配置是否需要重新下发 |
| 预操作 | Pre-operational | 可做 SDO/参数配置，但不运行 PDO 控制 | 上电默认状态、配置流程、进 OP 的条件 |
| 操作 | Operational | PDO 正常交换，控制/反馈可用 | 进 OP 时间、PDO 超时/丢帧、故障回退 |
| 停止 | Stopped | 节点停止通信/输出，仍可响应部分 NMT | 停止后的安全状态、恢复命令/时间 |
| 过程数据对象 | PDO（Process Data Object） | 实时过程数据，按映射把对象字典对象放进 CAN 帧 | 映射/COB-ID/周期/超时/字节序/丢帧 |
| 接收/发送 PDO | RPDO / TPDO | 节点接收/发送的 PDO | 方向、映射、周期/事件类型、主站/从站视角 |
| 服务数据对象 | SDO（Service Data Object） | 读写对象字典的问答式服务，有应答，可快速/分段传输 | 对象存在/权限、超时、abort code、占用/并发 |
| COB-ID | Communication Object Identifier | CANopen 通信对象的 CAN 标识符；默认常由 Node ID 决定 | 默认值/重映射/冲突；与 EDS 对照 |
| 对象字典 | Object Dictionary | 设备参数/数据的索引表（Index + Sub-index） | 对象地址、类型、长度、权限、单位/缩放 |
| 设备描述 | EDS（Electronic Data Sheet） | 描述设备对象字典、PDO、默认值的文件 | 与设备/固件版本是否匹配；PDO/波特率/Node ID 配置 |
| 设备配置文件 | DCF（Device Configuration File） | 带具体配置值的设备配置文件 | 配置是否已下发/保存；重启后是否生效 |
| 紧急报文 | EMCY（Emergency） | 设备上报错误/故障的报文 | 错误码/错误寄存器、出现/清除、与心跳/看门狗的关系 |
| 心跳 | Heartbeat | 节点周期发送“我还活着”的报文 | 周期、丢失阈值、恢复；与 Node Guarding 不要混用 |
| 节点保护 | Node Guarding | 主站轮询节点状态的方式（与 Heartbeat 二选一） | 响应超时、主站策略、与心跳配置冲突 |
| 同步报文 | SYNC | CANopen 周期同步对象，用于协调同步 PDO | 周期、抖动、同步丢失时 PDO 行为 |
| 总线关闭 | Bus-Off | CAN 控制器错误严重时退出总线 | 错误计数、恢复策略、是否自动重连 |
| 驱动行规 | CiA 402 | CANopen 的伺服/驱动行规，定义控制字/状态字/模式等 | 控制字序列、状态字故障位、模式切换、目标/反馈、急停/复位 |
| 错误帧 | Error Frame | CAN 检测到错误时发送的特殊帧 | 错误帧增长、错误计数、节点/终端/干扰 |

## 3. EtherCAT

| 术语 | 英文/缩写 | 一句话解释 | 测试/调试关注 |
|---|---|---|---|
| EtherCAT | EtherCAT | 基于 Ethernet 的实时工业以太网，主站周期发帧、从站处理并转发 | 拓扑、状态机、WKC、DC、周期/抖动 |
| 主站 | Master | 发起周期帧、配置/管理从站的控制器 | 主站进程/实时线程、配置、周期、CPU 负载 |
| 从站 | Slave | 伺服、IO、网关等 EtherCAT 设备 | 在线/顺序/型号、ESI、状态、错误码 |
| 从站描述 | ESI（EtherCAT Slave Information） | 从站 XML 描述，含 PDO/DC/同步能力等 | ESI 与设备/固件匹配；PDO/DC 能力 |
| 拓扑 | Topology | 线型/菊花链、分支、环形冗余等连接方式 | 物理接线与主站扫描顺序一致；断线位置 |
| 端口顺序 | Port Order | 从站在主站上的发现/编号顺序 | 换线/换端口后顺序变化；与配置是否一致 |
| 别名 | Alias | 从站别名/地址配置 | 冲突、换设备后是否需重配 |
| 状态机 | INIT / PRE-OP / SAFE-OP / OP | EtherCAT 从站状态；INIT 初始化，PRE-OP 配置，SAFE-OP 安全输入/输出，OP 正常运行；BOOT 为可选固件状态 | 进入/回退条件、失败原因、重启后状态 |
| 工作计数器 | WKC（Working Counter） | 主站发出的帧被从站实际处理/回写的计数 | 期望/实际不一致 → 从站掉线/未处理/配置错误 |
| PDO 映射 | PDO Mapping | 把对象字典对象映射到 EtherCAT 过程数据 | 映射对象/长度/字节序；与 ESI/设备一致 |
| CoE | CANopen over EtherCAT | EtherCAT 上复用 CANopen 对象字典/PDO/SDO 概念 | SDO 读写、PDO 配置；不等于 CAN 物理层 |
| 分布式时钟 | DC（Distributed Clocks） | EtherCAT 的时钟同步机制，用于多从站/多轴同步 | 参考时钟、同步模式、漂移/失步、重启后重新同步 |
| 同步管理器 | SM（Sync Manager） | 从站内用于邮箱/过程数据缓冲的同步管理器 | PDO/邮箱配置；映射/缓冲问题 |
| 现场总线内存管理单元 | FMMU | 把从站内存映射到主站过程数据的硬件单元 | 映射/地址配置；数据是否刷新 |
| 热连接 | Hot Connect | 运行中插拔/识别从站组的能力（需配置） | 新从站识别/配置/拓扑变化；是否影响其他从站 |
| 冗余 | Redundancy | 环形/双路径冗余，断线时保持通信 | 断线切换/恢复、WKC/状态、恢复时间 |
| 安全 over EtherCAT | FSoE（FailSafe over EtherCAT） | EtherCAT 上的功能安全通信 | 安全地址/看门狗、急停/安全响应；按安全流程验证 |
| EoE / FoE | Ethernet / File over EtherCAT | 在 EtherCAT 上承载以太网/文件传输的可选能力 | 设备是否支持；不要与实时过程数据混淆 |

## 4. Modbus

| 术语 | 英文/缩写 | 一句话解释 | 测试/调试关注 |
|---|---|---|---|
| Modbus RTU | Modbus RTU | 串口二进制模式，帧尾 CRC，主从轮询 | 串口参数、从站地址、CRC、超时/重试、终端/偏置 |
| Modbus TCP | Modbus TCP | 以太网模式，MBAP 头 + PDU，默认端口 502 | IP/端口、Transaction ID、Unit ID、连接/重连 |
| Modbus ASCII | Modbus ASCII | 串口文本模式，LRC 校验；较少见 | 编码/校验、旧设备兼容 |
| RS-485 | TIA-485 | 两线/四线差分串行物理层，半双工常用于 Modbus RTU | A/B 极性、终端/偏置、屏蔽/接地、隔离、线长 |
| 从站地址 | Slave ID / Unit ID | RTU 的从站地址（1–247，0 通常广播）；TCP 的 Unit ID 可对应网关后设备 | 地址冲突、广播行为、TCP 网关映射 |
| MBAP | Modbus Application Protocol Header | TCP 报文头：Transaction ID、Protocol ID、Length、Unit ID | 事务匹配、长度/Unit ID 错误、抓包解析 |
| 事务 ID | Transaction ID | TCP 请求/响应配对标识 | 请求/响应是否错配、并发/超时 |
| 功能码 | Function Code | 指定操作类型（读/写线圈/寄存器等） | 功能是否支持、异常码、读写权限 |
| 线圈 | Coil | 1 位可读写数据（常见功能码 01/05/15） | 地址/读写、掉电保存、广播写 |
| 离散输入 | Discrete Input | 1 位只读输入（02） | 地址/极性、采样/刷新 |
| 输入寄存器 | Input Register | 16 位只读寄存器（04） | 地址、单位、数据格式/字节序 |
| 保持寄存器 | Holding Register | 16 位可读写寄存器（03/06/16） | 地址、权限、保存/重启值 |
| 寄存器表 | Register Map | 设备地址/类型/单位/缩放/读写权限的清单 | 0/1 基地址、数据类型、32 位拼接、单位 |
| 0 基 / 1 基 | 0-based / 1-based | 手册地址与协议地址的偏移差异（如 40001 可能对应协议地址 0） | 读写偏移 1 会导致“差一个寄存器” |
| 字节序/字序 | Byte / Word Order | 寄存器内大端；32 位量的高低字组合有多种 | ABCD/CDAB/BADC/DCBA、浮点、有符号/无符号 |
| CRC | Cyclic Redundancy Check | RTU 帧尾校验 | 帧错/干扰、波特率/终端问题；ASCII 用 LRC |
| 异常码 | Exception Code | 从站拒绝/失败时返回的代码（01/02/03/04/06 等） | 非法地址/值、设备故障/忙；是否阻塞后续轮询 |
| 轮询/超时 | Polling / Timeout | 主站请求后等待响应的时间；超时后重试/告警 | 超时/重试策略、雪崩、从站离线、TCP 半开 |
| 广播 | Broadcast | 串口地址 0 通常不要求响应 | 广播写是否支持/安全；不要用广播做关键配置 |

## 5. 测试常用词

| 术语 | 英文/缩写 | 一句话解释 | 测试/调试关注 |
|---|---|---|---|
| 首件/上台架检查 | Bring-up | 新设备/新台架第一次上电、接线、基础通信验证 | 先物理后协议；保留基线；不要一开始就跑全量 |
| 冒烟测试 | Smoke Test | 最小可运行路径，确认系统/通信基本正常 | 只覆盖主链路；失败先定界不继续扩展 |
| 基线 | Baseline | 已知正常状态的配置/数据/证据 | 后续异常与基线对比；版本/配置必须记录 |
| 证据链 | Evidence Chain | 从现象、配置、原始数据到结论的可复查链条 | 时间对齐、原始文件、判据、结论缺一不可 |
| 回归 | Regression | 修改/升级后重跑相关用例 | 关注配置/固件/映射变化；不要只跑旧成功项 |

## 6. 相关链接

- [本模块 README](README.md)
- [01 机器人总线地图](<01-机器人总线地图(robot-bus-map).md>)
- [02 CAN 与 CANopen](<02-CAN与CANopen(can-and-canopen).md>)
- [03 EtherCAT](<03-EtherCAT(ethercat).md>)
- [04 Modbus](<04-Modbus(modbus).md>)
- [05 总线测试与排查清单](<05-总线测试与排查清单(bus-test-checklist).md>)
- [98 待补充资料清单](<98-待补充资料清单(backlog-checklist).md>)
- [bus-protocols/99 术语表](<../../bus-protocols/99-术语表(glossary).md>)
- [ros2-basics/99 术语表](<../ros2-basics/99-术语表(glossary).md>)
