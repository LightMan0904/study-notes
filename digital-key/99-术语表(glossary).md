# 数字钥匙术语速查

> 配合 [README](README.md) 使用；索引/术语表为体例例外，不套正文模板。
> 本表不写具体公司、品牌、车型、型号、真实密钥/日志。

| 术语 | 解释 | 测试关注点 |
|---|---|---|
| 数字钥匙 | 用手机/手表/卡片代替或补充物理车钥匙 | 功能、兼容、性能、安全、降级 |
| 物理钥匙 | 传统机械/遥控钥匙 | 兜底、应急、与数字钥匙冲突 |
| RKE | Remote Keyless Entry，遥控无钥匙进入：用 Sub-GHz 射频遥控钥匙按键解闭锁 | 解闭锁、距离、误触发、电池 |
| PEPS | Passive Entry Passive Start，无钥匙进入及启动：钥匙靠近时低频唤醒、高频回传认证 | 低频唤醒、高频回传、定位、防中继 |
| 数字钥匙 1.0/2.0/3.0 | CCC 等标准的演进代际 | 3.0 引入 BLE+UWB 无感进入/启动；4.0 扩展分享/车队 |
| CCC | Car Connectivity Consortium，汽车连接联盟 | 标准/认证、互操作 |
| ICCOA | 智慧车联开放联盟（中国） | 跨品牌手机/车互联、DK 4.0 |
| FiRa | UWB 互操作认证联盟 | UWB 测距/定位、认证 |
| Bluetooth SIG | 蓝牙技术联盟 | BLE、GATT、Channel Sounding |
| NFC Forum | NFC 论坛 | 贴近式刷卡、卡模拟 |
| BLE | Bluetooth Low Energy，低功耗蓝牙：2.4 GHz 低功耗无线技术；广播/扫描发现，连接后经 GATT 交互（与 Classic 音频蓝牙是两条路线） | 广播/连接/配对/回连/后台 |
| GAP | Generic Access Profile：BLE 广播、扫描、连接与安全过程的总规范 | 广播、扫描、连接角色 |
| GATT | Generic Attribute Profile：BLE 的数据组织与交互规范，用服务/特征/通知组织数据 | 服务/特征/通知、数据交互 |
| Service/Characteristic | GATT 服务/特征 | UUID、权限、订阅、通知 |
| Advertising | 广播 | 间隔、通道、可发现性、功耗 |
| Connection Interval | 连接间隔 | 时延、功耗、稳定性 |
| Pairing/Bonding | 配对/绑定 | 首次配对、重配对、删除、多手机 |
| LE Secure Connections | BLE 安全连接 | 加密、认证；MITM 保护取决于关联模型（Just Works 不具备） |
| 绑定信息 | Bonding 信息 | 存储、清除、换手机 |
| 回连 | Reconnect | 开机/休眠唤醒/出范围回来/后台 |
| RSSI | 接收信号强度 | 强度不等于距离；不能防中继 |
| HCI snoop | 手机侧蓝牙 HCI 日志 | 连接/断连原因、配对、GATT 交互 |
| 空口抓包 | 空口协议分析 | 广播/连接/命令时序 |
| UWB | Ultra-Wideband，超宽带：用很宽频带发射窄脉冲的无线技术，靠飞行时间（ToF）测距 | 测距、定位、方向、安全测距 |
| IEEE 802.15.4z | IEEE 的 UWB 物理层增强标准（HRP UWB PHY、STS 等） | HRP、STS、BPRF/HPRF |
| HRP | High Rate Pulse（repetition frequency）UWB 物理层路线；BPRF 更稳健、HPRF 速率更高 | 芯片/手机/锚点支持的 PHY、信道、模式 |
| STS | Scrambled Timestamp Sequence，加扰时间戳序列：按密钥生成的不可预测脉冲序列，用于安全测距 | 安全测距、防中继 |
| ToF | Time of Flight，飞行时间：无线电波传播时间，用于计算距离 | 距离计算、时钟/天线延迟 |
| TWR | Two-Way Ranging，双向测距：用往返时间折算距离 | 测距流程、误差 |
| 锚点/基站 | 车端 UWB 锚点 | 布局、数量、标定、天线延迟 |
| AoA | Angle of Arrival，到达角 | 方向判断、误触发 |
| 多径 | Multipath | 地库/金属/人体反射、精度下降 |
| 标定 | Calibration | 锚点位置/天线延迟/距离偏移 |
| 无感进入 | Passive Entry | 走近解锁、离车闭锁 |
| 无感启动 | Passive Start | 上车启动、车内定位 |
| 误触发 | False Trigger | 站旁边/隔壁车/路过被解锁 |
| 漏触发 | Missed Trigger | 走到车边不解锁 |
| NFC | Near Field Communication，近场通信：13.56 MHz 感应耦合，厘米级；读卡器射频场取电并交换数据 | 贴近刷卡、低电备用 |
| 读卡器 | NFC Reader（车端 PCD）：产生 13.56 MHz 射频场并读写卡/手机 | 场强、位置、角度、保护套 |
| 卡模拟 | Card Emulation | 手机/手表模拟卡片 |
| SE | Secure Element，安全元件：手机/车端安全芯片，存密钥/凭证并做密码运算 | 密钥存储、卡应用、防提取 |
| APDU | Application Protocol Data Unit，智能卡应用层数据单元（ISO/IEC 7816 系列） | 卡应用指令、认证、状态字 |
| 贴靠 | Tap/Touch | 距离/角度/位置、成功率 |
| 低电模式 | Low Battery Mode | 手机没电/NFC 备用/启动权限 |
| BCM | Body Control Module，车身控制模块 | 门锁/车窗/尾门执行 |
| PEPS 控制器 | 无钥匙进入/启动控制器 | 低频/高频、车内定位、启动授权 |
| VCU | Vehicle Control Unit，整车控制器 | 启动/动力授权 |
| 网关 | Gateway | 跨域路由、诊断、车控命令转发 |
| 车控命令 | Lock/Unlock/Start/Trunk 等 | 成功/失败/超时/重复/乱序 |
| 状态同步 | 车端/App/云/HMI 状态一致 | 延迟、冲突、离线 |
| 分享钥匙 | Key Sharing | 授权、有效期、权限、撤销 |
| 多用户 | 车主/家人/访客/代客 | 权限隔离、优先级、注销 |
| 有效期 | Key Validity | 过期、撤销、离线判断 |
| 数字钥匙管理 | Key Management | 配发、绑定、注销、丢失手机 |
| 远程车控 | 云/蜂窝远程控制 | 鉴权、时延、失败、离线 |
| 降级 | Fallback | 按项目定义（显式 BLE/NFC/物理钥匙或拒绝并提示）；没电/没网/关闭蓝牙 |
| 中继攻击 | Relay Attack | 转发合法信号骗距离判断；防护/测试 |
| 重放攻击 | Replay Attack | 重发旧命令；防重放/挑战响应 |
| 重绑定 | Re-binding | 重新配对/换手机/换密钥 |
| 越权 | Privilege Escalation | 访客越权/未授权分享 |
| 密钥提取 | Key Extraction | SE/调试口/日志/内存泄露 |
| 安全启动 | Secure Boot | 固件签名、信任链 |
| 防降级 | Anti-downgrade | 旧版本/旧证书拒绝 |
| 防回滚 | Anti-rollback | 版本回滚控制；与防降级区分 |
| TARA | Threat Analysis and Risk Assessment | 威胁/风险/措施 |
| UN R155/R156 | 网络安全管理体系/软件升级法规 | 型式批准、强制要求 |
| ISO/SAE 21434 | 道路车辆网络安全工程 | 网络安全目标、生命周期 |
| GB 44495/44496 | 整车信息安全/软件升级要求 | 国内合规、以官方为准 |
| 中继/距离边界 | Distance Bounding | UWB STS 给出距离上界 |
| 误触发率 | False Trigger Rate | 分母、场景、边界 |
| 漏触发率 | Missed Trigger Rate | 分母、场景、边界 |
| 解锁时延 | Unlock Latency | P50/P95、起止点 |
| 回连时间 | Reconnect Time | 开机/唤醒/出范围 |
| 唤醒时间 | Wake-up Time | 车端休眠唤醒 |
| 成功率 | Success Rate | 分母、场景、重试 |
| 长稳 | Soak | 内存/连接/泄漏、日志 |
| 压力测试 | Stress | 反复解闭锁、多手机、弱信号 |
| 兼容性 | Compatibility | 手机/OS/芯片/省电策略/车身 |
| 静态/动态 | Static/Dynamic | 静止/台架 vs 行走/振动/温度 |
| 台架 | Bench | 车端模块+电源+仪器+手机墙 |
| 仪器 | Tester/模拟器 | BLE/UWB/NFC 综测仪、衰减器、屏蔽箱 |
| SCPI | 可编程仪器标准命令 | 仪器自动化控制 |
| Appium/UI Automator | 手机 UI 自动化 | 脚本稳定、权限、日志 |
| ADB | Android Debug Bridge | 手机/车机日志、截图、安装 |
| HCI | Host Controller Interface | 蓝牙日志、HCI snoop |
| 证据链 | Evidence | HCI/空口/车端/CAN/App/时间线 |
| 定界 | Triage | 手机/链路/车端/SE/车控/执行 |
