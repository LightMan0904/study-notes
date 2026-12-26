# Study Notes

个人技术学习笔记，持续整理中。

> 本仓库只记录**通用技术知识、协议原理、工具用法和测试方法**。
> 不包含公司内部资料、客户信息、项目信息、内部型号、真实日志或工单数据。

## 目录

| Directory | 主题 | 状态 |
|---|---|---|
| [bus-protocols](bus-protocols/) | 总线与协议 | 已整理（CAN/CAN FD、LIN、车载以太网、DoIP、SOME/IP） |
| [bluetooth](bluetooth/) | 蓝牙与车载音频 | 已整理（配对/回连、HFP/PBAP、A2DP/AVRCP、音频焦点、测试排障） |
| [voice-testing](voice-testing/) | 智能语音测试（机器人/车载） | 已整理（语音链路与声学、前段/唤醒、ASR、NLU/对话、TTS、端到端、测试设计与用例库） |
| [digital-key](digital-key/) | 汽车数字钥匙（BLE / UWB / NFC） | 已整理（全景、BLE、UWB、NFC、车控、安全、兼容/性能/稳定、自动化、测试设计、学习路径） |
| [linux](linux/) | Linux 使用与排错 | 已整理（命令与排错） |
| [adb](adb/) | ADB 调试与自动化 | 已整理（TBOX/车机） |
| [tools](tools/) | 常用工具与效率方法 | 已整理（tcpdump/Wireshark、SecureCRT、CANoe、ZCANPRO、工具组合、AI 辅助方法） |
| [power-management](power-management/) | 电源管理 | 已整理（架构/信号、状态机、休眠唤醒、MCU 时序、电压、功耗、测试） |
| [ota](ota/) | OTA 升级 | 已整理（架构/包、下载、安全、条件、安装回滚、上报、测试、主机厂方案） |
| [test-foundations](test-foundations/) | 测试基础与问题定位 | 已整理（流程、策略、设计、用例、环境、缺陷、度量、定位、非功能、座舱/智驾/机器人专项对比） |
| [ai-assisted-testing](ai-assisted-testing/) | AI 辅助测试与工程 | 已整理（总目录、Prompt、测试设计、代码/脚本、仿真资产、验证证据、安全隐私、工具工作流） |
| [adas-parking](adas-parking/) | HAP 高级泊车 | 已整理（APA/RPA、记忆泊车、AVP、感知、规控安全、HMI、测试、OEM/供应链） |
| [robot-testing](robot-testing/) | 机器人测试 | 已整理（ROS2 入门、测试手册、常用总线） |
| [adas-vs-robotics](adas-vs-robotics/) | 智驾 vs 机器人 | 已整理（链路、传感器、定位、规控、中间件、测试、安全、能力迁移） |
| [programming-languages](programming-languages/) | 编程语言（Python / CAPL） | Python / CAPL 笔记 |
| [commercial-vehicle-standards](commercial-vehicle-standards/) | 商用车标准、协议与合规 | 已整理（标准地图、记录仪、808、1076/1078、苏标、联调、合规测试） |
| [tbox-telematics](tbox-telematics/) | 商用车 TBOX 与车联网 | 已整理（产品图谱、匿名同行对比、乘用车公开方案、合规、趋势、市场/路线、集成/测试） |
| [usb](usb/) | USB 测试 | 已整理（USB 基础、枚举/文件系统、音乐、图片/视频、录像、升级、兼容/供电、静态/动态、机器人、工具/排障） |

## 写作约定

- 一篇笔记一个 Markdown 文件，文件名使用 `x-中文(英文).md`，例如 `01-CAN基础(can-basics).md`；目录 `README.md` 保留为入口。
- 笔记开头写标题、日期和标签
- 图片放在 `assets/<topic>/` 下，引用时使用相对路径
- 引用文章或书籍时写自己的总结，不整段复制受版权保护的内容
- 发布前检查：不含公司名、客户名、项目名、内部型号、内网地址、真实日志、截图中的本机路径

## 更新记录

- 2026-12-08：初始化目录结构
- 2026-12-08：新增 robot-testing/ROS2 入门篇学习笔记（鱼香ROS《动手学ROS2》第 1–5 章）
- 2026-12-08：新增 linux/ 嵌入式 Linux 使用与排错资料（目录结构、常用命令、网络/存储/权限、排障流程）
- 2026-12-08：新增 programming-languages/ Python 与 CAPL 笔记（AI 协作与代码审查向）
- 2026-12-08：新增 bus-protocols/ 车载总线协议资料（CAN/CAN FD、LIN、车载以太网、DoIP、SOME/IP）
- 2026-12-08：新增 adb/ ADB 调试与自动化资料（架构、命令、日志、forward、排障、脚本化）
- 2026-12-08：新增 bluetooth/ 蓝牙与车载音频资料（配对/回连、HFP/PBAP、A2DP/AVRCP、音频焦点、测试排障）
- 2026-12-08：新增 power-management/ 电源管理资料（架构/信号、状态机、休眠唤醒、MCU 时序、电压、功耗、上下电数据、测试）
- 2026-12-08：笔记文件统一改为 `x-中文(英文).md` 命名（目录 README 保留）
- 2026-12-09：新增 tools/ 工具笔记（tcpdump/Wireshark、SecureCRT、CANoe、ZCANPRO、工具组合）
- 2026-12-09：tools/ 新增 AI 辅助生成仿真资产（DBC/CAPL/Panel）实战篇：链路、六类坑、校验器与评审清单
- 2026-12-10：tools/ 新增 AI 辅助 Vibe Coding 方法论：从 0 落地测试工具、证据驱动协作与避坑清单
- 2026-12-10：新增 ota/ OTA 升级资料（架构、包/版本、下载、安全、条件/电源、安装/回滚、上报/监控、测试、主机厂方案）
- 2026-12-10：新增 test-foundations/ 测试基础与问题定位资料（流程、策略、设计、用例、环境、缺陷、度量、定位、非功能）
- 2026-12-11：新增 adas-parking/ HAP 高级泊车资料（全景、感知、APA/RPA、记忆泊车、AVP、规控安全、HMI、测试、OEM/供应链）
- 2026-12-11：commercial-vehicle-standards/ 从标准索引扩展为商用车协议与合规资料（GB/T 19056、JT/T 794/808/1076/1078、苏标/江苏地标、联调、合规测试）
- 2026-12-11：新增 adas-vs-robotics/ 智驾与机器人跨域对比（感知-规划-控制链路、传感器、定位建图、规控执行、中间件、测试方法、安全标准、能力迁移）
- 2026-12-14：新增 ai-assisted-testing/ AI 辅助测试总目录（Prompt、测试设计、代码/脚本、仿真资产、验证证据、安全隐私、工具工作流）
- 2026-12-14：新增 tbox-telematics/ 商用车 TBOX 与车联网资料（产品图谱、匿名同行对比、乘用车公开方案、合规、趋势、市场/路线、记录仪/屏类集成、测试）
- 2026-12-15：新增 robot-testing/robot-buses/ 机器人常用总线资料（CANopen、EtherCAT、Modbus、测试排查清单、术语表与待补充清单）
- 2026-12-15：新增 usb/ USB 测试资料（基础/枚举/文件系统、音乐、图片/视频、行车录像、升级、兼容/供电、静态/动态、机器人、工具与排障）
- 2026-12-15：test-foundations/cross-domain/ 新增汽车座舱/汽车智驾/机器人专项测试横向对比（性能、兼容、稳定、可靠、安全隐私、静态动态、证据链）
- 2026-12-21：新增 digital-key/ 汽车数字钥匙资料（BLE/UWB/NFC、车控链路、安全攻防、兼容/性能/稳定、自动化台架、测试设计与学习路径）
- 2026-12-26：新增 voice-testing/ 智能语音测试资料（语音链路/声学、声学前段与唤醒、ASR、NLU/对话、TTS、端到端与机器人场景、经历场景测试设计、质量属性、测试设计与用例库、环境数据工具、缺陷定位）
