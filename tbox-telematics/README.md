# 商用车 TBOX 与车联网：技术图谱、同行对比与路线图

> 范围：商用车 TBOX 的系统角色、产品能力、合规平台、记录仪/屏类集成、测试方法；乘用车 TBOX 只做公开方案对比；另含技术趋势、市场前景与路线图建议。
> 脱敏：不写具体主体名、品牌名、产品型号、客户名、官网 URL、截图、内部资料；主体统一用“某公司”，产品用“档位 A/B/C”，同行用“同行 A–E”，来源用“S1–S5”（每篇参考节定义）。

## 1. 这套资料怎么用

**系统学**：

`README` → `01` 全景对比 → `02` 产品图谱 → `03` 同行 → `04` 乘用车 → `05` 合规 → `06` 趋势 → `07` 市场 → `08` 路线 → `09` 集成 → `10` 测试 → `99` 术语

**按问题查**：

| 问题 | 先看 |
|---|---|
| 商用车 TBOX 和乘用车 TBOX 差在哪 | 01 |
| 某公司产品档位/能力矩阵/差距 | 02 |
| 同行 A–E 各做什么、公开能力如何 | 03 |
| 乘用车 TBOX 的公开方案/标准 | 04 |
| 808/1078/19056/DB32 怎么套到 TBOX | 05 |
| 5G/RedCap、eSIM、CAN FD/以太网、通信域控 | 06 |
| 市场前景、场景需求、风险 | 07 |
| 未来 0–36 个月可以怎么走 | 08 |
| TBOX 与记录仪/屏类怎么集成 | 09 |
| 怎么测、怎么排障、怎么留证据 | 10 |

## 2. 脱敏与来源规则

- **不写具体主体名/品牌名/产品型号/客户名/主机厂名/项目名/官网 URL/截图/内部资料。**
- 统一用 **“某公司”**，不使用第一人称主体称谓。
- 产品只写 **档位 A 紧凑型 / 档位 B 法规型 / 档位 C 旗舰型**，不写型号。
- 同行只写 **同行 A–E**：老牌网联/记录仪、汽车电子 Tier1、乘用车 TBOX、双线老牌 TBOX、MDVR 视频终端；具体见 03，不写公司名/型号/客户。
- 来源只写 **S1–S5 + 来源类型 + 日期**（每篇参考节定义），不写 URL；具体对应关系不落盘。
- 市场数据只写聚合趋势/区间，不写厂商名/排名。
- 官网宣传语标“官方宣传口径”，第三方数据标“第三方口径”，不把两者混成事实。

## 3. 两类 TBOX 的一句话区别

- **商用车 TBOX**：围绕营运车辆监管、车队管理、国六/新能源远程监控、视频/主动安全、记录仪/屏类集成；合规和平台准入权重高。
- **乘用车 TBOX**：围绕 OEM TSP、车主 App、eCall、数字钥匙、OTA、座舱/网关/中央计算；OEM 准入、网络安全、迭代节奏权重高。

> TBOX 不等于部标终端：TBOX 是车联网终端角色，部标终端是合规形态；两者可能合设，也可能分离。

## 4. 文件索引

| 文件 | 内容 |
|---|---|
| [01-商用车与乘用车TBOX全景(commercial-vs-passenger-landscape).md](<01-商用车与乘用车TBOX全景(commercial-vs-passenger-landscape).md>) | 两类 TBOX 的法规/平台/功能/电源/集成/测试对比；TBOX vs 部标终端 |
| [02-产品技术图谱与能力矩阵(product-tech-map).md](<02-产品技术图谱与能力矩阵(product-tech-map).md>) | 某公司档位 A/B/C、能力矩阵、平台能力、差距/机会 |
| [03-商用车TBOX同行对比(commercial-tbox-vendor-comparison).md](<03-商用车TBOX同行对比(commercial-tbox-vendor-comparison).md>) | 同行 A–E 公开能力对比、证据等级、未公开项 |
| [04-乘用车TBOX公开方案对比(passenger-tbox-landscape).md](<04-乘用车TBOX公开方案对比(passenger-tbox-landscape).md>) | 乘用车 TBOX 架构/连接/eCall/数字钥匙/安全 |
| [05-合规平台与认证(compliance-platform-and-certification).md](<05-合规平台与认证(compliance-platform-and-certification).md>) | 808/1078/19056/DB32/国六/新能源；终端检测/平台准入 |
| [06-技术趋势与架构演进(technology-trends-and-architecture).md](<06-技术趋势与架构演进(technology-trends-and-architecture).md>) | 5G-A/RedCap、eSIM、CAN FD/以太网、边缘 AI、V2X、通信域控 |
| [07-市场前景与场景需求(market-outlook-and-scenarios).md](<07-市场前景与场景需求(market-outlook-and-scenarios).md>) | 商用车/乘用车驱动、场景、风险；第三方聚合数据 |
| [08-产品路线图与机会建议(product-roadmap-and-opportunities).md](<08-产品路线图与机会建议(product-roadmap-and-opportunities).md>) | 0–12/12–24/24–36 个月建议、优先级、风险 |
| [09-记录仪屏类与TBOX集成(recorder-display-integration).md](<09-记录仪屏类与TBOX集成(recorder-display-integration).md>) | 接口、角色、时间同步、数据/OTA 代理、故障隔离 |
| [10-测试设计与现场排障(test-design-and-troubleshooting).md](<10-测试设计与现场排障(test-design-and-troubleshooting).md>) | 网络/GNSS/远程/数据/电源/集成/OTA/安全测试与排障 |
| [99-术语表(glossary).md](<99-术语表(glossary).md>) | TBOX、eCall、APN、eSIM、GNSS、TSP、部标、通信域控等 |

## 5. 标准与合规地图

**商用车（版本以官方最新为准）**：

- JT/T 808—2019：终端通信协议；官方标准页记载替代 2011 版，2013 版常作历史对照。
- JT/T 1078—2016：视频通信协议；2022 复审结论为修订。
- GB/T 19056—2021：汽车行驶记录仪。
- GB 17691—2018：重型柴油车污染物排放限值及测量方法（远程排放管理车载终端相关）。
- GB/T 32960：电动汽车远程服务与管理系统技术规范（版本以官方为准）。
- DB32/T 3610.1/2/3—2025：江苏智能监控系统地标（平台/终端及测试方法/通信协议）；T/JSATL 2017 已废止。
- GB/T 35658—2017、JT/T 809—2019：平台技术要求/平台数据交换。

**乘用车（公开对比，不代表某公司产品）**：

- ISO/SAE 21434：道路车辆网络安全工程。
- UN R155/R156：网络安全/软件升级法规。
- GB 44495/44496：整车信息安全/软件升级（编号/版本以官方为准）。
- eCall/紧急呼叫：按市场法规/项目要求。

> 只写框架和测试启示，不出“已合规/已认证”结论；标准原文通过官方渠道获取。

## 6. 和现有目录的关系

- 商用车协议/合规：[commercial-vehicle-standards](../commercial-vehicle-standards/README.md)。
- 电源/休眠唤醒：[power-management](../power-management/README.md)。
- OTA：[ota](../ota/README.md)。
- 调试/日志：[adb](../adb/README.md)。
- 测试方法与证据链：[test-foundations/08](<../test-foundations/08-问题定位与证据链(problem-triage-and-evidence).md>)；非功能专项：[test-foundations/09](<../test-foundations/09-非功能与专项测试(non-functional-testing).md>)。
- 总线/诊断：[bus-protocols](../bus-protocols/README.md)。

本目录只做 TBOX 系统层、产品/同行对比、市场/路线和集成测试，不重复协议字段表、OTA 全链路和电源细节。

## 7. 写作与隐私约定

- 不写具体主体名/品牌/型号/客户/URL；不写真实日志、数据、DBC、车牌、VIN、终端号、IP。
- 示例用 `<终端标识>`、`<平台地址>`、`<场景>` 等占位。
- 不排名同行、不写“谁第一”；对比只按公开能力和证据等级。
- 市场数据只作趋势参考，不构成投资/经营建议；路线图标“公开信息推导/建议”。
- 不配图片；用表格、框图、来源卡。

## 8. 更新记录

- 2026-12-14：新增 `tbox-telematics/`，整理商用车 TBOX 产品图谱、匿名同行对比、乘用车公开方案、合规、趋势、市场、路线图、记录仪/屏类集成与测试。
