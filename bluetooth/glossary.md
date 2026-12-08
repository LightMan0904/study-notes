# 蓝牙与车载音频术语速查

> 配合 [README](README.md) 使用；以 Bluetooth Classic 为主，BLE 只收基础概念。

| 术语 | 全称 / 中文 | 一句话解释 | 测试关注点 |
|---|---|---|---|
| Bluetooth Classic | 经典蓝牙（BR/EDR） | 面向音频、通话、串口的经典蓝牙体系 | 配对、Profile、音频链路 |
| BLE | Bluetooth Low Energy | 低功耗蓝牙，走广播/GATT，不是 Classic 的升级版 | 数字钥匙、传感器；与 Classic 并存 |
| BR/EDR | Basic Rate / Enhanced Data Rate | Classic 的基础速率/增强速率，EDR 可到 2/3 Mbps | 连接质量、吞吐、兼容性 |
| AFH | Adaptive Frequency Hopping | 自适应跳频，避开受干扰信道 | 2.4G 共存、抗干扰 |
| Piconet | 微微网 | 1 个主设备 + 最多 7 个活跃从设备的蓝牙网络 | 多设备连接、主从角色 |
| Scatternet | 散射网 | 多个 piconet 通过共享设备互联 | 多设备并发、角色切换 |
| HCI | Host Controller Interface | 主机协议栈与控制器之间的接口 | HCI 日志、命令/事件、断连原因 |
| L2CAP | Logical Link Control and Adaptation Protocol | 逻辑链路与适配层，承载上层协议 | 信道、MTU、分段 |
| RFCOMM | 串口仿真协议 | 在 L2CAP 上模拟串口 | SPP、老设备兼容 |
| SDP | Service Discovery Protocol | 查询对端支持哪些服务/Profile | 配对后 Profile 找不到 |
| OBEX | Object Exchange | 对象交换协议，PBAP/MAP 使用 | 通讯录、短信同步 |
| AVDTP | Audio/Video Distribution Transport Protocol | A2DP 的传输协议 | 音乐流建立、codec 协商 |
| AVCTP | Audio/Video Control Transport Protocol | AVRCP 的控制传输协议 | 播放控制、元数据 |
| SCO | Synchronous Connection-Oriented | 面向连接的同步链路，传统通话音频 | 通话是否有声音、SCO 建立 |
| eSCO | extended SCO | 增强同步链路，支持重传/更高音质 | 通话质量、mSBC |
| HFP | Hands-Free Profile | 免提通话 Profile，手机 AG、车机 HF | SLC、AT 命令、通话状态 |
| AG | Audio Gateway | HFP 中提供通话/音频网关的一端（通常手机） | 手机侧能力、AT 响应 |
| HF | Hands-Free unit | HFP 中免提端（通常车机） | SLC、SCO、音频路由 |
| SLC | Service Level Connection | HFP 的 AT 命令服务级连接 | 建立失败、能力协商 |
| AT command | Attention 命令 | HFP 控制通道上的文本命令 | CLCC、CHLD、VGS/VGM、codec |
| CLCC | List Current Calls | 车机主动查询当前所有通话的快照 | 三方通话、状态对账 |
| +CIEV | Call Indicator Event | 手机主动推送的通话/信号等状态 | 状态通知丢失、时序 |
| CALL_HELD | 呼叫保持指示 | 手机主动通知“有通话被保持”；部分协议栈/HAL 日志标签，HFP 没有同名 AT 命令 | 与 CLCC 对账，不能只依赖它 |
| PBAP | Phone Book Access Profile | 通讯录/通话记录访问 | 同步数量、时机、失败重试 |
| PCE / PSE | PBAP Client / Server | 通讯录客户端/服务端 | 车机拉取、手机提供 |
| MAP | Message Access Profile | 短信访问 Profile | 短信通知、读取、兼容性 |
| SPP | Serial Port Profile | 串口透传 Profile | 老设备、数据透传 |
| A2DP | Advanced Audio Distribution Profile | 高质量立体声音乐流 | Source/Sink、codec、卡顿 |
| Source / Sink | 音源 / 接收端 | A2DP 中手机通常是 Source，车机是 Sink | 角色、流方向 |
| AVRCP | Audio/Video Remote Control Profile | 音乐控制与元数据 | CT/TG、播放控制、绝对音量 |
| CT / TG | Controller / Target | AVRCP 的控制端/目标端 | 控制命令、响应 |
| Codec | 编解码器 | 音频压缩格式，如 SBC、AAC、mSBC | 协商结果、音质、延迟 |
| SBC | Subband Codec | A2DP 必选的基础 codec | 兼容性兜底 |
| AAC | Advanced Audio Coding | A2DP 可选 codec，音质/延迟取决于实现 | 手机/车机支持差异 |
| mSBC | modified SBC | HFP 宽带语音 codec | 通话音质、SCO/eSCO |
| Absolute Volume | 绝对音量 | 手机与车机音量双向同步的机制 | 音量跳变、不同步 |
| Audio Focus | 音频焦点 | 谁有权占用音频通路、谁该暂停/压低 | 来电、导航、切源、恢复 |
| Ducking | 压低 | 导航/提示音时临时降低音乐音量 | 压低后是否恢复 |
| AEC | Acoustic Echo Cancellation | 回声消除 | 通话回声、麦克风拾音 |
| RSSI | Received Signal Strength Indicator | 接收信号强度 | 距离、遮挡、干扰 |
| Coexistence | 共存 | 蓝牙与 WiFi 共用 2.4G 频段的干扰协调 | 音乐卡顿、WiFi 速率下降 |
| SSP | Secure Simple Pairing | 安全简单配对（Just Works/数字比较/密码/OOB） | 配对方式、兼容性 |
| Bond | 绑定 | 保存配对密钥，下次免配对 | 旧 bond 残留、回连失败 |
| Link Key | 链路密钥 | 绑定后用于认证/加密的密钥 | 认证失败、bond 损坏 |
| HCI snoop log | HCI 监听日志 | 手机/车机侧抓取的 HCI 交互记录 | 排障核心证据 |
| btsnoop | 蓝牙 HCI 日志格式 | Wireshark 可直接解析的日志文件 | 时间线、协议层定位 |
