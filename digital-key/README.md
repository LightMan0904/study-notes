# 汽车数字钥匙（BLE / UWB / NFC）测试资料

> 范围：数字钥匙演进、BLE 数字钥匙、UWB 安全测距、NFC/卡片钥匙、车控全链路与集成、安全与攻防测试、兼容/性能/稳定性、自动化台架、测试设计与排障、学习路径与岗位准备。
> 定位：从零进入数字钥匙测试的学习笔记；以测试视角讲技术，不展开协议栈实现/射频硬件/密码学证明。
> 脱敏：不写具体公司、招聘方、客户、车型、项目、内部型号、手机/模块品牌、真实密钥/证书/日志/截图；示例用“手机 A/B”“车辆 A/B”“某数字钥匙模块”。

## 1. 先把名词说清楚：它们到底是什么

在说“能干什么”之前，先把缩写展开、说清它们是什么技术：

| 缩写 | 英文全称 | 中文 | 它到底是什么（物理/技术上） | 在数字钥匙里干什么 |
|---|---|---|---|---|
| **NFC** | Near Field Communication | 近场通信 | **13.56 MHz 的感应耦合近场无线通信**：读卡器产生射频场，卡片/手机靠近后通过磁场耦合取电并交换数据，距离通常厘米级；相关标准 ISO/IEC 14443、NFC Forum | 贴近读卡区解锁/启动；手机/卡片模拟；低电/无电备用 |
| **BLE** | Bluetooth Low Energy | 低功耗蓝牙 | **Bluetooth SIG 定义的 2.4 GHz 低功耗无线技术**：用广播/扫描发现设备，建立连接后用 GATT 读写/通知少量数据；低功耗、短包、间歇通信。与 Classic（BR/EDR）蓝牙音频是两条路线 | 手机与车端之间的连接、认证、车控命令；通常是整个流程的“入口” |
| **UWB** | Ultra-Wideband | 超宽带 | **用很宽的频带（数百 MHz 以上）发射窄脉冲的无线技术**：靠测量无线电飞行时间（ToF）算出距离，可达分米级；IEEE 802.15.4z 定义其物理层，STS 用于安全测距 | 测手机相对车辆的距离/方位；支撑走近解锁、上车启动；防中继 |
| **RKE** | Remote Keyless Entry | 遥控无钥匙进入 | 传统的 Sub-GHz 射频遥控钥匙（按键解闭锁） | 数字钥匙之前的遥控钥匙；现在作为兜底/对比 |
| **PEPS** | Passive Entry Passive Start | 无钥匙进入及启动 | 钥匙靠近时由低频（LF）唤醒、再经高频回传完成认证 | 传统智能钥匙/启动授权基础；数字钥匙也要与它配合 |
| **SE** | Secure Element | 安全元件 | 手机或车端的**安全芯片**，独立存储密钥/证书、执行密码运算 | 保管数字钥匙凭证、参与认证；防密钥被导出 |
| **CCC** | Car Connectivity Consortium | 汽车连接联盟 | 制定手机数字钥匙标准的行业联盟 | CCC Digital Key 3.0/4.0 与认证 |
| **ICCOA** | 智慧车联开放联盟 | — | 中国手机-汽车互联联盟 | ICCOA 数字车钥匙标准（DK 4.0） |
| **FiRa** | FiRa Consortium | — | UWB 互操作与认证组织 | UWB 测距/定位认证参考 |

> 还有两个常混的蓝牙概念：**Classic（BR/EDR）** 是 2.4 GHz 上用于音频/电话的传统蓝牙；**BLE** 是同一频段上为低功耗、短包通信设计的另一条路线。车机蓝牙音乐走 Classic 为主（见 [bluetooth](../bluetooth/README.md)），数字钥匙走 BLE。

## 2. 为什么单开这个目录

`bluetooth/` 讲的是 **Classic（BR/EDR）在车机上的配对、电话、音乐与音频焦点**；BLE 只在 README 里概述了一句“数字钥匙、传感器”。

数字钥匙不是“蓝牙音频的延伸”，它是：

- **NFC + BLE + UWB 三种技术组合**；
- 手机/手表/卡片 + 车端模块 + 安全芯片/SE + 云/账号 + 车身控制（BCM/PEPS/VCU）；
- 既要测“能不能解锁”，又要测 **安全（中继/重放/越权）、兼容、性能、压力、自动化**。

所以放成顶级目录 `digital-key/`，与 `bluetooth/`、`usb/`、`ota/` 同级，互相链接、不重复。

## 3. 三条分工：它们组合起来能干什么

| 技术 | 主要作用 | 关键特点 | 测试重点 |
|---|---|---|---|
| **NFC** | 贴近刷卡解锁/启动、低电/无电备用 | 读卡器 + 安全芯片/SE、卡应用 | 贴近距离/角度/保护套、场强、多卡、配发/注销、低电 |
| **BLE** | 建立连接、认证、传输车控命令、远程车控 | GATT、连接/回连、后台/省电 | 配对/绑定、回连、后台/省电、多手机、命令时序、长稳 |
| **UWB** | 安全测距/定位，实现“走近即解锁、上车即启动” | 锚点、STS 安全测距、标定、多径 | 距离/角度精度、锚点标定、遮挡、误触发/漏触发、中继攻击、降级 |

> 一句话：**BLE 负责“连上并认证”，UWB 负责“证明你在地理上真的在车边”，NFC 负责“贴近/低电兜底”**。BLE 的 RSSI 不能当作安全距离证据。

## 4. 阅读路径

**从零入门（8 周节奏）**：

`README` → `01` 全景 → `02` BLE → `03` UWB → `04` NFC → `05` 车控 → `06` 安全 → `07` 兼容/性能/稳定 → `08` 自动化 → `09` 测试设计与排障 → `10` 学习路径

**按问题查**：

| 问题 | 先看 |
|---|---|
| 数字钥匙是什么、和 RKE/PEPS 什么关系 | 01 |
| 手机连不上、回连慢、后台被杀、多手机抢连 | 02、09 |
| UWB 距离不准、误触发、锚点标定 | 03 |
| NFC 刷不上、低电备用、卡片配发/注销 | 04 |
| 解锁成功但车没反应、状态不同步、多用户/分享 | 05 |
| 中继攻击、重放、越权、丢失手机、日志泄露 | 06 |
| 兼容性、解锁时延、压力、长稳、静态/动态 | 07 |
| 台架怎么搭、手机/仪器怎么自动化、怎么进 CI | 08 |
| 偶发问题怎么定界、证据怎么留 | 09 |
| 怎么学、怎么对应岗位要求、面试怎么讲 | 10 |
| 术语 | 99 |

## 5. 文件索引

| 文件 | 内容 |
|---|---|
| [01-数字钥匙全景与演进(digital-key-landscape).md](<01-数字钥匙全景与演进(digital-key-landscape).md>) | 机械钥匙→RKE→PEPS→数字钥匙；NFC/BLE/UWB 分工；角色与生态；CCC/ICCOA/国标 |
| [02-蓝牙BLE数字钥匙(ble-digital-key).md](<02-蓝牙BLE数字钥匙(ble-digital-key).md>) | BLE 基础、GATT、配对/绑定、数字钥匙会话与认证、命令、回连、后台/省电 |
| [03-UWB与安全测距(uwb-and-secure-ranging).md](<03-UWB与安全测距(uwb-and-secure-ranging).md>) | 802.15.4z、STS、ToF/TWR、锚点布局/标定、无感进入、防中继、测试 |
| [04-NFC与卡片数字钥匙(nfc-and-card-key).md](<04-NFC与卡片数字钥匙(nfc-and-card-key).md>) | 读卡器/SE、APDU、贴近/角度/保护套、低电备用、配发/注销 |
| [05-车控链路与系统集成(vehicle-control-and-integration).md](<05-车控链路与系统集成(vehicle-control-and-integration).md>) | 手机/云→车端→SE→BCM/PEPS/VCU；命令、状态同步、权限/分享、降级 |
| [06-安全与攻防测试(security-and-attack-testing).md](<06-安全与攻防测试(security-and-attack-testing).md>) | 中继、重放、重绑定、越权、密钥/证书、SE/安全启动、R155/R156、21434、44495/44496 |
| [07-兼容性能与稳定性测试(compatibility-performance-stability).md](<07-兼容性能与稳定性测试(compatibility-performance-stability).md>) | 手机/系统/芯片兼容、环境、距离/角度、解锁时延、误触发/漏触发、压力、长稳 |
| [08-自动化测试与台架(automation-and-bench).md](<08-自动化测试与台架(automation-and-bench).md>) | 台架拓扑、仪器/手机/车端自动化、CI、证据、常见坑 |
| [09-测试设计与排障(test-design-and-troubleshooting).md](<09-测试设计与排障(test-design-and-troubleshooting).md>) | 需求→用例→判据→证据；全链路分层定界；高频症状与排障表 |
| [10-学习路径与岗位准备(learning-path-and-interview-prep).md](<10-学习路径与岗位准备(learning-path-and-interview-prep).md>) | 0–8 周路径、练习项目、岗位关键词映射、面试讲法 |
| [99-术语表(glossary).md](<99-术语表(glossary).md>) | 数字钥匙、RKE、PEPS、BLE、GATT、UWB、STS、NFC、SE、CCC、ICCOA、中继攻击等 |

## 6. 标准与生态（版本以官方最新为准）

| 标准/生态 | 作用 | 说明 |
|---|---|---|
| CCC Digital Key | 手机数字钥匙全球标准 | 3.0（2021）引入 BLE+UWB 无感进入/启动；4.0（2026 公开信息）扩展多级分享、账号级钥匙管理、车队；CCC 认证 2025 纳入 BLE/UWB |
| ICCOA 数字车钥匙标准 | 中国手机-汽车互联生态 | DK 4.0（2025）引入 Bluetooth Channel Sounding，形成“中高端 UWB + 普惠 BLE CS”；跨品牌手表分享 |
| 中国《汽车数字钥匙系统技术规范》 | 推荐性国家标准 | 2024 年立项，后续征求意见/报批推进中；正式版本、编号与实施日期以官方为准 |
| IEEE 802.15.4z / FiRa | UWB 物理层与互操作认证 | HRP、STS 安全测距；FiRa 认证 |
| Bluetooth SIG | BLE / Channel Sounding | GATT、连接、配对、测距（CS）；版本以 SIG 为准 |
| NFC Forum / ISO/IEC 14443 等 | NFC 卡/读卡器 | 贴近式刷卡、卡应用 |
| UN R155 / R156 | 网络安全 / 软件升级法规 | 型式批准；项目规范不得低于适用法规 |
| ISO/SAE 21434 | 道路车辆网络安全工程 | TARA、安全目标、生命周期 |
| GB 44495 / GB 44496 | 整车信息安全 / 软件升级（国内） | 编号/版本以官方为准 |
| ISO 26262 / ISO 21448 | 功能安全 / SOTIF | 按项目适用；数字钥匙安全不能替代功能安全 |

> 标准/生态版本会变：引用、送检、发布前到官方平台复核；本目录不出“已合规/已认证”结论。

## 7. 与现有目录的关系

- 蓝牙 Classic 音频：[bluetooth](../bluetooth/README.md)；BLE（GATT）概念也在其 01 篇。
- UWB 在遥控泊车中的应用：[adas-parking/07](<../adas-parking/07-HMI接管与远程交互(hmi-and-takeover).md>)。
- 跨域安全与隐私测试：[test-foundations/cross-domain/06](<../test-foundations/cross-domain/06-安全与隐私测试对比(safety-and-privacy-comparison).md>)。
- 静态/动态环境：[usb/08](<../usb/08-静态与动态环境测试(static-and-dynamic-environment).md>)、[cross-domain/07](<../test-foundations/cross-domain/07-静态与动态环境对比(static-and-dynamic-comparison).md>)。
- 自动化与工具：[tools](../tools/README.md)、[ai-assisted-testing](../ai-assisted-testing/README.md)。
- OTA 安全/升级：[ota/04](<../ota/04-校验签名与升级安全(verification-and-security).md>)。

## 8. 写作与隐私约定

- 不写招聘方/公司/客户/项目/车型/内部型号/手机品牌/模块型号；示例用“手机 A/B”“车辆 A/B”“某数字钥匙模块”。
- 不写真实密钥、证书、MAC、VIN、日志、截图、抓包、项目数据；需要示例时用占位符或合成数据。
- 不提供可操作的攻击教程；中继/重放/越权只讲攻击面、测试方法与受控验证边界。
- 阈值/时延/距离/成功率写“示例，按项目规格”，不把示例当行业标准。
- 不配图片；用表格、链路图、检查单。

## 9. 更新记录

- 2026-12-21：新增 `digital-key/`，整理数字钥匙全景、BLE、UWB、NFC、车控集成、安全攻防、兼容/性能/稳定、自动化台架、测试设计/排障与学习路径。
- 2026-12-21：补充名词定义：README 第 1 节先解释 NFC/BLE/UWB/RKE/PEPS/SE，01–05 开头先定义再讲功能，术语表补充英文全称与“是什么”。
