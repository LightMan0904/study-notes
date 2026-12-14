# 常用测试工具（车载测试向）

> 范围：tcpdump/Wireshark、SecureCRT、CANoe、ZCANPRO 的核心功能、关键参数、操作步骤和实战定位；以及 AI 辅助生成仿真资产、AI Vibe Coding 方法论。
> 只记录通用工具用法和匿名化场景；不含公司自研工具、客户/项目/车型、真实 DBC/日志/pcap/IP/MAC/VIN、软件截图或 license。

## 1. 这套资料怎么用

这组笔记讲“工具怎么用、怎么组合起来定位问题”；协议理论只做工具所需的最小回顾：

- 协议理论：看 [bus-protocols](../bus-protocols/README.md)；
- CAPL/Panel/DBC 语法：看 [programming-languages/capl](../programming-languages/capl/README.md)；
- Linux/网络基础：看 [linux](../linux/README.md)；
- 蓝牙 HCI：看 [bluetooth](../bluetooth/README.md)；
- 功耗测量：看 [power-management](../power-management/README.md)。

推荐顺序：

`README` → `01`（网络）→ `02`（串口）→ `03`（CANoe 数据面）→ `04`（CANoe 控制/自动化）→ `07`（用 AI 批量产出仿真资产）→ `08`（AI Vibe Coding 方法论）→ `05`（ZCANPRO）→ `06`（工具组合）→ `99`（术语）

## 2. 文件索引

| 文件 | 工具 | 主要内容 |
|---|---|---|
| [01-网络抓包与定位(tcpdump-wireshark).md](<01-网络抓包与定位(tcpdump-wireshark).md>) | tcpdump + Wireshark | 抓包点、命令/过滤、Wireshark 分析、设备 vs 平台定界 |
| [02-串口抓取与日志(securecrt).md](<02-串口抓取与日志(securecrt).md>) | SecureCRT | 串口参数、日志/时间戳、启动日志、脚本与电气坑 |
| [03-CANoe录制回放与信号仿真(canoe-logging-replay).md](<03-CANoe录制回放与信号仿真(canoe-logging-replay).md>) | CANoe | 录制格式、触发/过滤、回放、Trace/Graphics、报文/信号仿真 |
| [04-CANoe诊断CAPL-Panel与DBC(canoe-diagnostics-capl-panel-dbc).md](<04-CANoe诊断CAPL-Panel与DBC(canoe-diagnostics-capl-panel-dbc).md>) | CANoe | UDS 诊断、CAPL、Panel、DBC、AI 辅助与审查 |
| [05-ZCANPRO录制回放与触发(zcanpro).md](<05-ZCANPRO录制回放与触发(zcanpro).md>) | ZCANPRO | 设备管理、收发/过滤、录制回放、触发配置、诊断 |
| [06-工具组合与设备平台定界(toolchain-triage).md](<06-工具组合与设备平台定界(toolchain-triage).md>) | 组合 | 现象→工具矩阵、两端抓包、多源时间对齐、证据包、补充工具 |
| [07-AI辅助生成仿真资产(ai-assisted-simulation-assets).md](<07-AI辅助生成仿真资产(ai-assisted-simulation-assets).md>) | CANoe + AI | 矩阵→DBC/CAPL/Panel 的链路、六类坑、校验器设计、AI 协作与评审清单 |
| [08-AI辅助VibeCoding方法论(ai-vibe-coding-methodology).md](<08-AI辅助VibeCoding方法论(ai-vibe-coding-methodology).md>) | AI + 测试工程 | 从 0 落地工具的阶段、证据驱动协作循环、真实案例与避坑清单 |
| [99-术语表(glossary).md](<99-术语表(glossary).md>) | — | 工具/格式/协议术语速查 |

## 3. 现象 → 工具矩阵

| 现象/任务 | 先看 | 关键动作 |
|---|---|---|
| 设备不启动、内核 panic、服务起不来 | SecureCRT | 上电前开日志，抓 U-Boot/内核/服务启动 |
| 上报平台失败、OTA 下载失败、平台收不到 | tcpdump + Wireshark | 设备端和平台端同时抓包，对比握手/请求/响应 |
| DoIP/HTTP/MQTT 超时 | tcpdump + Wireshark | 看 TCP 重传、零窗口、RST、TLS、DNS、端口 |
| CAN 报文丢失、信号时序不对 | CANoe / ZCANPRO | Trace/Graphics、触发记录、信号对比、回放 |
| UDS 诊断/刷写失败 | CANoe Diagnostic Console / ZCANPRO | 看会话、安全、NRC、传输层、ECU 状态 |
| 缺节点/需要模拟报文 | CANoe IG/Simulation/CAPL/Panel；ZCANPRO | DBC 符号发送、周期/事件、校验/计数 |
| 偶发问题、现场难复现 | CANoe/ZCANPRO 触发记录；tcpdump `-C/-W` 轮转 | 触发条件 + pre/post + 原始数据 |
| 多源数据对不上 | 组合 | 用同一事件标记对齐 CAN/串口/网络/视频时间 |

## 4. 现有理论笔记的对应关系

| 工具主题 | 理论/语法笔记 |
|---|---|
| CAN 物理层、DBC、采样点、总线负载 | [05-CAN测试(can-testing).md](<../bus-protocols/05-CAN测试(can-testing).md>) |
| 车载以太网、DoIP、抓包点 | [10-以太网测试(ethernet-testing).md](<../bus-protocols/10-以太网测试(ethernet-testing).md>) |
| CAPL 事件模型/报文信号/定时器 | [CAPL 目录](../programming-languages/capl/README.md) |
| Panel/sysvar | [03-Panel系统变量与CAN基础(panel-sysvars-and-can-basics).md](<../programming-languages/capl/03-Panel系统变量与CAN基础(panel-sysvars-and-can-basics).md>) |
| DBC/CANoe 场景 | [04-CANoe-DBC与场景(canoe-dbc-and-scenarios).md](<../programming-languages/capl/04-CANoe-DBC与场景(canoe-dbc-and-scenarios).md>) |
| AI 辅助 CAPL | [05-AI辅助CAPL(ai-assisted-capl).md](<../programming-languages/capl/05-AI辅助CAPL(ai-assisted-capl).md>) |
| tcpdump 基础 | [07-网络与传输(network-and-transfer).md](<../linux/07-网络与传输(network-and-transfer).md>) |
| 蓝牙 HCI | [06-蓝牙测试(bluetooth-testing).md](<../bluetooth/06-蓝牙测试(bluetooth-testing).md>) |
| 电流/功耗测量 | [06-功耗测量(power-consumption-measurement).md](<../power-management/06-功耗测量(power-consumption-measurement).md>) |

## 5. 还缺什么（补充工具）

| 缺口 | 建议工具 | 优先级 |
|---|---|---|
| CLI 抓包批处理 | 把 `tshark`/`capinfos` 固化成脚本，做批量 pcap 字段提取与统计（01 已入门） | 高 |
| 脚本化 CAN/UDS | `can-utils`（candump/cansend/cangen）、`python-can`、`python-udsoncan`、`can-isotp`、`Scapy` | 高 |
| 独立 CAN 工具 | `PCAN-View`、`Kvaser CanKing` | 高 |
| 设备侧深挖 | `adb bugreport`、`dumpsys`、`perfetto` | 高 |
| 故障注入/物理层 | `CANstress`、`CANscope`、示波器、逻辑分析仪 | 中 |
| 测试自动化 | `vTESTstudio`、`ECU-TEST`、pytest | 中 |
| 诊断描述 | `CANdelaStudio`/CDD/ODX | 中 |
| CANoe 替代/补充 | `Vehicle Spy`、`CANalyzer` | 中 |
| 蓝牙 | `btmon`、`btsnoop`、Wireshark HCI | 中 |
| 录像/存储 | `ffprobe`、`MediaInfo`、`TSDuck`、`H2testw`/`f3` | 中 |
| 功耗 | `PPK2`、`Joulescope`、电流探头、SMU | 中 |
| 平台侧 | `Postman`、`curl`、`MQTTX` | 中 |
| 时间同步 | NTP/PTP 工具 | 中 |

原则：先用现有工具把问题定界，再补“能补齐盲区”的工具；不要为了工具而工具。

## 6. 证据与时间对齐

一次可交接的定位，至少包含：

- 工具与版本：工具名/版本、适配器/固件、license/选项相关；
- 连接参数：通道、波特率、采样点、CAN FD、串口参数；
- 抓取条件：抓包点、过滤表达式、触发条件、pre/post、环形缓冲；
- 时间源：设备时间、PC 时间、CANoe 时间戳、串口时间戳、NTP/PTP；
- 原始数据：pcap/pcapng、BLF/ASC/MDF4、串口日志、Trace、视频；
- 对照：成功/失败各一份，说明变量只改了什么；
- 脱敏：IP/MAC/VIN/手机号/账号/客户信息。

## 7. 约定与安全

- 公开仓库不写公司自研工具名、内部路径、真实 DBC/日志/pcap、客户/项目/车型、license。
- 示例用 `192.0.2.x`、`<DEVICE_MAC>`、`0x100`、`DemoSignal` 等占位。
- 工具菜单/选项随版本变化，笔记写“以当前版本为准”；不复制厂商截图和手册。
- 串口注意 RS232/TTL 电平、TX/RX 交叉、共地、DTR/RTS 复位、流控、编码。
- 台架/实车操作注意：不要随意发模拟报文、诊断/刷写要有授权和回滚、电源/短路/总线故障注入要限流隔离。
- AI 辅助：不把公司 DBC/Panel/日志/代码贴公共 AI；AI 生成的 CAPL/XML/DBC 必须人工审查、编译、Trace 验证。
- AI 总目录：[ai-assisted-testing](../ai-assisted-testing/README.md)，汇总 Prompt、测试设计、代码/脚本、仿真资产、验证证据、安全隐私与工作流。

## 8. 更新记录

- 2026-12-09：新增 tools/ 工具笔记（tcpdump/Wireshark、SecureCRT、CANoe、ZCANPRO、工具组合）。
- 2026-12-09：新增 07 篇 AI 辅助生成仿真资产（矩阵→DBC/CAPL/Panel 链路、六类坑、校验器设计、评审清单）。
