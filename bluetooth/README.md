# 蓝牙与车载音频（测试向）

> 范围：Bluetooth Classic（BR/EDR）在车机上的配对/回连、HFP 电话、A2DP 音乐、AVRCP 控制、PBAP 通讯录、音频焦点与排障；BLE 只做概念区分。
> 只记录通用协议知识、测试方法和工具用法；不含公司、客户、车型、项目代号、内部型号、具体手机品牌清单、真实 IP 或真实日志。

## 1. 这套资料怎么用

**系统学一遍**：

`README` → `01` → `02` → `03` → `04` → `05` → `06` → `07` → `glossary`

> README 和术语表是索引/速查，不按 6 段式；01–07 采用统一的 6 段结构。

- 01 蓝牙基础：Classic/BLE、协议栈、Profile、配对绑定。
- 02 配对与回连：首次配对、绑定、SDP、自动回连、多设备、兼容性。
- 03 电话：HFP/PBAP、SLC、AT 命令、CLCC/+CIEV、通话状态与音频路由。
- 04 音乐：A2DP/AVRCP、codec、绝对音量、元数据、卡顿。
- 05 音频焦点与路由：来电/导航/提示音/切源的打断与恢复。
- 06 测试方法：分层矩阵、工具链、兼容性、证据。
- 07 排障：连不上、卡顿、无声音、回声等高频问题的定位路径。

**按问题查**：

| 现象 / 需求 | 先看 |
|---|---|
| 首次配对失败、配对后连不上 | 02 |
| 开机/休眠后不回连、双手机抢连 | 02 |
| 来电/去电没有声音、联系人不显示 | 03 |
| 音乐卡顿、控制无效、音量不同步 | 04 |
| 来电后音乐不恢复、导航播报异常 | 05 |
| 不知道怎么布点、抓什么日志 | 06 |
| 连不上/无声音/回声，要从哪层查 | 07 |
| 术语和角色分不清 | glossary |

## 2. 文件索引

| 文件 | 内容 | 测试相关度 |
|---|---|---|
| [01-蓝牙基础(bluetooth-basics).md](<01-蓝牙基础(bluetooth-basics).md>) | Classic/BLE、射频拓扑、协议栈、Profile、配对绑定 | 高 |
| [02-配对与回连(pairing-and-reconnect).md](<02-配对与回连(pairing-and-reconnect).md>) | 配对、绑定、SDP、回连、多设备、兼容性 | 高 |
| [03-蓝牙电话(hfp-phone).md](<03-蓝牙电话(hfp-phone).md>) | HFP/PBAP、SLC、AT 命令、通话状态、音频路由 | 高 |
| [04-蓝牙音乐(a2dp-music).md](<04-蓝牙音乐(a2dp-music).md>) | A2DP/AVRCP、codec、绝对音量、元数据、卡顿 | 高 |
| [05-音频焦点与路由(audio-focus-and-routing).md](<05-音频焦点与路由(audio-focus-and-routing).md>) | 音频焦点、打断矩阵、恢复与路由 | 高 |
| [06-蓝牙测试(bluetooth-testing).md](<06-蓝牙测试(bluetooth-testing).md>) | 分层测试、工具链、兼容性、证据 | 高 |
| [07-蓝牙排障(bluetooth-troubleshooting).md](<07-蓝牙排障(bluetooth-troubleshooting).md>) | 分层定界、四类高频症状、HCI 日志 | 高 |
| [99-术语表(glossary).md](<99-术语表(glossary).md>) | 术语速查 | 工具 |

## 3. Profile 速查

| Profile | 角色 | 主要用途 | 传输/依赖 | 测试重点 |
|---|---|---|---|---|
| HFP | AG（手机）/ HF（车机） | 免提通话、通话控制 | AT 命令 + SCO/eSCO | SLC、CLCC/+CIEV、SCO 路由、回声 |
| HSP | AG / HS | 早期耳机级通话控制 | AT 命令 + SCO | 兼容性、基础接听/挂断 |
| A2DP | Source（手机）/ Sink（车机） | 立体声音乐 | AVDTP + L2CAP | codec、流建立、卡顿、延迟 |
| AVRCP | CT（控制端）/ TG（目标端） | 播放控制、元数据 | AVCTP | 播放/暂停/切歌、元数据、绝对音量 |
| PBAP | PCE（客户端）/ PSE（服务端） | 通讯录、通话记录 | OBEX | 同步时机、数量、失败重试、来电显示 |
| MAP | MCE / MSE | 短信访问 | OBEX | 短信通知、读取、兼容性 |
| SPP | 双方 | 串口透传 | RFCOMM | 老设备兼容、数据透传 |
| HID | Host / Device | 键鼠/遥控 | L2CAP | 车机作为 Host 的输入设备 |
| GATT（BLE） | Client / Server | BLE 服务/特征 | ATT/GATT | 数字钥匙、传感器；本目录只概述 |

> 记住一条：**配对/绑定成功只说明链路和密钥就绪，不代表某个 Profile 已经建链，更不代表音频通路可用。**

## 4. 测试维度总览

| 维度 | 覆盖内容 | 主要证据 |
|---|---|---|
| 配对/绑定 | 首次配对、取消、重配、删除、设备上限、SSP 方式 | HCI 日志、配对状态、UI |
| 回连 | 开机/ACC/休眠唤醒、手机蓝牙开关、出范围回来、回连失败重试 | 时间戳、连接状态、HCI |
| 连接保持 | 距离/遮挡、WiFi 干扰、手机省电、长时间连接 | RSSI、断连原因、HCI |
| 电话 | 来电/去电/接听/拒接/挂断、等待/保持/三方、通讯录、通话音频 | HFP 日志、CLCC、录音 |
| 音乐 | codec、播放控制、元数据、绝对音量、卡顿/延迟、切源 | A2DP/AVRCP 日志、音频路由 |
| 音频焦点 | 来电、导航、提示音、其他音源抢占、恢复 | 音频 dump、状态记录 |
| 多设备 | 双手机优先级、抢连、并发事件 | 连接状态、HCI、UI |
| 兼容性 | 不同厂商/系统版本、Profile 支持差异 | 兼容性清单、逐机记录 |
| 稳定性 | 反复配对/连接、长稳、异常恢复 | 循环记录、资源/日志 |

## 5. 工具链

| 工具 | 用途 | 注意点 |
|---|---|---|
| `bluetoothctl` | Linux/BlueZ 下扫描、配对、连接、查看信息 | 先 `power on`、`agent on`；记录 MAC/地址类型 |
| `btmon` | 抓 HCI 层交互，看命令/事件/断连原因 | `btmon -w file.btsnoop` 落盘；时间戳要和 app 日志对齐 |
| `btsnoop` / HCI snoop | 手机或车机的 HCI 日志 | Android 开发者选项可开；不同系统路径不同 |
| Wireshark | 解码 btsnoop、过滤 HCI/AVDTP/AVRCP/AT | 需要正确解析 Profile；显示过滤不是抓包过滤 |
| `journalctl -u bluetooth` | BlueZ 服务日志 | 发行版/服务名可能不同 |
| `dbus-monitor` | 观察 BlueZ D-Bus 状态变化 | 用 `path_namespace='/org/bluez'` 过滤，避免刷屏 |
| `adb logcat` | Android 车机协议栈/应用日志 | 带时间戳，按 tag 过滤 |
| `dumpsys bluetooth_manager` | Android 蓝牙状态、连接、Profile | 看绑定/连接/策略，不替代 HCI |
| `dumpsys audio` | Android 音频焦点、路由、音量 | 查“谁在播、走哪条通路” |
| `adb bugreport` | 系统快照 | 适合事后分析，体积大 |

## 6. 能力自查

| 关键词 | 对应笔记 | 目标 |
|---|---|---|
| Classic/BLE、协议栈、Profile | 01 | 能讲清 HCI/L2CAP/RFCOMM/SDP 和 Profile 角色 |
| 配对、绑定、SDP、回连 | 02 | 能解释“配对成功但连不上/没声音” |
| HFP、PBAP、CLCC、SCO | 03 | 能讲通话状态机、通讯录和通话音频 |
| A2DP、AVRCP、codec、绝对音量 | 04 | 能讲音乐流、控制、元数据和卡顿 |
| 音频焦点、ducking、恢复 | 05 | 能设计打断矩阵并判断状态是否一致 |
| 测试分层、工具、证据 | 06 | 能布点、抓 HCI、留可复现证据 |
| 分层排障 | 07 | 能按“手机→RF→配对→Profile→音频”定位 |

## 7. 标准与公开资料

- Bluetooth Core Specification（Bluetooth SIG）：<https://www.bluetooth.com/specifications/specs/>
- HFP 1.9、A2DP 1.4、AVRCP 1.6.2、PBAP 1.2、MAP 1.4：在 Bluetooth SIG 规范页检索对应 Profile（PBAP 1.2 已撤销，仅作历史/兼容参考；以 SIG 当前页面为准）。
- Android Bluetooth / AudioManager 开发者文档：<https://developer.android.com/develop/connectivity/bluetooth>
- BlueZ 文档：<https://www.bluez.org/>
- Wireshark Bluetooth 解析：<https://wiki.wireshark.org/Bluetooth>
- `btmon` 手册页：<https://manpages.debian.org/bookworm/bluez/btmon.1.en.html>

## 8. 约定与边界

- 示例统一用“某手机/某车机/某平台”，不写具体品牌型号、项目代号、车型、公司或客户。
- 测试时间、回连时间、缺陷数量等按项目规格，不把项目数字写成通用结论。
- 不复制真实日志、pcap、btsnoop 或截图；必要时只保留改写过的时间线/字段示例。
- 不配图片；协议栈、状态机、打断矩阵用表格和文本图表达。
- 本目录以 Classic 为主；BLE 的数字钥匙、GATT 服务、Mesh 等只做概念区分。BLE/数字钥匙系统测试见 [digital-key](../digital-key/README.md)。
- USB 音乐/音源切换/2.4GHz 共存：见 [usb](../usb/README.md)；本目录只讲蓝牙与车载音频。

## 9. 更新记录

- 2026-12-08：新增蓝牙与车载音频资料（配对/回连、HFP/PBAP、A2DP/AVRCP、音频焦点、测试与排障）。
