# 车载总线与协议（测试向）

> 范围：CAN / CAN FD、ISO-TP + UDS/DoCAN、LIN、车载以太网、DoIP、SOME/IP。
> 只记录通用技术知识与测试方法；不含公司、客户、项目、车型、内部型号、真实 IP 或真实日志。

## 1. 这套资料怎么用

**系统学一遍**（建议顺序）：

`README` → `01` → `02` → `03` → `04` → `05` → `06` → `07` → `08` → `09` → `10` → `11` → `glossary`

- CAN 主线：01 物理层/帧/仲裁 → 02 错误处理 → 03 CAN FD → 04 ISO-TP/UDS → 05 CAN 测试。
- LIN：06 一篇覆盖协议与测试。
- 车载以太网：07 PHY/协议栈 → 08 DoIP → 09 SOME/IP → 10 以太网测试。
- 收尾：11 总线对比与选型；术语表随时查。

**按问题查**：

| 现象 / 需求 | 先看 |
|---|---|
| 完全没通信、终端电阻、电平异常 | 01、05 |
| 错误帧多、节点掉线、Bus-Off | 02、05 |
| 报文超过 8 字节 / 64 字节、FD 配置 | 03 |
| 诊断多帧、刷写、NRC、会话/安全访问 | 04 |
| DBC 解码、字节序、采样点、总线负载 | 05 |
| 车窗/座椅/雨刮等 LIN 子网不通 | 06 |
| 车载以太网 link、PHY、VLAN、时延 | 07、10 |
| DoIP 连不上、路由激活失败 | 08、10 |
| SOME/IP 服务发现不到、方法/事件异常 | 09、10 |
| 总线选型、分层架构、迁移 | 11 |

## 2. 文件索引

| 文件 | 内容 | 测试相关度 |
|---|---|---|
| [01-CAN基础(can-basics).md](<01-CAN基础(can-basics).md>) | CAN 物理层、位时序、帧结构、仲裁 | 高 |
| [02-CAN错误处理(can-error-handling).md](<02-CAN错误处理(can-error-handling).md>) | 五类错误、TEC/REC、Error Passive、Bus-Off、恢复 | 高 |
| [03-CAN-FD(can-fd).md](<03-CAN-FD(can-fd).md>) | CAN FD 帧、BRS/ESI、DLC、CRC、ISO/non-ISO | 高 |
| [04-CAN传输层与UDS(can-tp-and-uds).md](<04-CAN传输层与UDS(can-tp-and-uds).md>) | ISO-TP、UDS 服务/NRC、会话/安全访问、刷写、DoCAN | 高 |
| [05-CAN测试(can-testing).md](<05-CAN测试(can-testing).md>) | CANoe/DBC/CAPL、采样点、总线负载、字节序、NM 概述 | 高 |
| [06-LIN总线(lin).md](<06-LIN总线(lin).md>) | LIN 物理层、帧、调度表、睡眠/唤醒、诊断与测试 | 中 |
| [07-车载以太网(automotive-ethernet).md](<07-车载以太网(automotive-ethernet).md>) | 100BASE-T1/1000BASE-T1、拓扑、VLAN、TSN、协议栈 | 高 |
| [08-DoIP诊断(doip).md](<08-DoIP诊断(doip).md>) | DoIP 发现、路由激活、诊断报文、与 DoCAN 对比 | 高 |
| [09-SOMEIP(someip).md](<09-SOMEIP(someip).md>) | SOME/IP 消息头、Method/Event/Field、SD、与 DoIP 区别 | 中高 |
| [10-以太网测试(ethernet-testing).md](<10-以太网测试(ethernet-testing).md>) | 以太网分层测试、抓包、性能、故障注入 | 高 |
| [11-总线对比(bus-comparison).md](<11-总线对比(bus-comparison).md>) | CAN/CAN FD/LIN/以太网对比、选型、迁移 | 中 |
| [99-术语表(glossary).md](<99-术语表(glossary).md>) | 术语速查 | 工具 |

## 3. 总线速查

| 总线 | 速率 | 拓扑 / 双工 | 最大载荷 | 典型场景 | 测试重点 |
|---|---|---|---|---|---|
| CAN | 125 k–1 Mbps | 线性多主 / 半双工 | 8 B | 动力、底盘、车身控制 | 终端、仲裁、错误帧、采样点 |
| CAN FD | 仲裁段 ≤1 Mbps；数据段常见 2/5 Mbps，最高 8 Mbps | 线性多主 / 半双工 | 64 B | 刷写、标定、ADAS 数据 | BRS/DLC/CRC、数据段采样点、混跑 |
| LIN | 1–20 kbps | 单主多从 / 半双工 | 8 B | 车窗、座椅、后视镜、雨刮 | 调度表、PID/校验和、睡眠唤醒 |
| 100BASE-T1 | 100 Mbps | 点对点 / 交换机，全双工 | 1500 B MTU | 摄像头、雷达、骨干网 | 链路/主从、VLAN、时延/丢包 |
| 1000BASE-T1 | 1 Gbps | 点对点 / 交换机，全双工 | 1500 B MTU | 高带宽骨干、域控互联 | PHY、带宽、TSN、EMC |

> 速率为常见值；CAN FD 数据段上限、线缆长度、PHY 指标以 ISO/IEEE 标准和项目网络规范为准。

## 4. 测试方法总览

| 层 | 看什么 | 常用手段 |
|---|---|---|
| 物理层 | 终端电阻、CAN_H/L 电平、线束/连接器、EMC、眼图 | 万用表、示波器、网络分析/眼图工具 |
| 数据链路 | 帧格式、CRC/ACK、位填充、错误帧、总线错误 | CANoe/CANalyzer、LIN 分析仪、Trace |
| 网络/时序 | 周期、抖动、总线负载、优先级、LIN 调度、以太网时延 | Trace 统计、`topic`/pcap 分析、负载计算 |
| 应用/信号 | DBC 解码、物理值、状态机、信号超时 | CANoe Graphics/Panel、脚本、日志 |
| 诊断 | ISO-TP、UDS 会话/安全/NRC、刷写、DoIP | Diagnostic Console、CAPL、tcpdump/Wireshark |
| 鲁棒性 | 断线/短路、错误注入、掉电、唤醒、丢包/延迟 | CANstress、可编程电源、`tc`/交换机故障注入 |

证据链建议：**原始报文/pcap + 时间戳 + 测试配置 + 判据 + 结论**。能录包就录包，截图只作辅助。

## 5. 标准清单

| 标准 | 内容 |
|---|---|
| ISO 11898-1 | CAN 数据链路层与 CAN FD |
| ISO 11898-2 | CAN 高速物理层 |
| ISO 15765-2 | CAN 上的传输层（ISO-TP） |
| ISO 14229-1 | UDS 统一诊断服务 |
| ISO 14229-3 | UDS on CAN（DoCAN 的应用层） |
| ISO 13400-2 | DoIP |
| ISO 17987 系列 | LIN |
| IEEE 802.3bw | 100BASE-T1 |
| IEEE 802.3bp | 1000BASE-T1 |
| IEEE 802.1Q | VLAN / QoS |
| IEEE 802.1AS | gPTP 时间同步 |
| AUTOSAR SOME/IP | 面向服务的车载以太网中间件 |

> 标准以官方最新版为准；本目录是学习摘要，不替代标准原文。

## 6. 能力自查

| 关键词 | 对应笔记 | 目标 |
|---|---|---|
| CAN / ISO 11898-1/-2 | 01、02 | 能从物理层讲到错误处理 |
| ISO 15765-2 / UDS / DoCAN | 04 | 能讲清 TP 流控、UDS 服务和 NRC |
| CAN FD | 03 | 能讲 FD 帧、DLC/CRC、与经典 CAN 的差异 |
| CANoe / DBC | 05 | 能解码、造故障、留证据 |
| LIN | 06 | 能讲帧、调度表、睡眠唤醒 |
| 车载以太网 / DoIP | 07、08、10 | 能讲 PHY、DoIP 流程和抓包定位 |
| SOME/IP | 09 | 能讲服务发现、方法/事件和与 DoIP 的区别 |

## 7. 约定与边界

- 示例统一用“某 ECU / 某车型 / 台架 / 诊断仪”；IP 用 TEST-NET（`192.0.2.x`），不写真实地址。
- 不引用私人文档；技术结论以 ISO/IEEE/AUTOSAR/厂商公开文档为准，参考链接附在每篇末尾。
- 不复制标准/厂商文档长段落，不转贴原文图片；帧图用文本或表格重画。
- CAPL 语法与脚本实践放在 [../programming-languages/capl/](../programming-languages/capl/)；本目录只保留 CAN 测试所需的概览。
- 本目录不覆盖蓝牙、WiFi、OTA、电源管理、ADAS 项目测试；这些属于其他主题。

后续可扩展：CAN NM/唤醒细节、J1939、CANopen、TSN/AVB、SOME/IP-SD 深入、DoIP 刷写安全、交换机配置、EMC 测试。

## 8. 更新记录

- 2026-12-08：新增车载总线协议资料（CAN/CAN FD、ISO-TP/UDS、LIN、车载以太网、DoIP、SOME/IP）。
