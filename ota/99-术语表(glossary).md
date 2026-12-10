# OTA 术语速查

> 配合 [README](README.md) 使用；索引/术语表为体例例外，不套正文模板。

| 术语 | 全称 / 中文 | 一句话解释 | 测试关注点 |
|---|---|---|---|
| OTA | Over-the-Air | 通过无线网络下发并安装软件更新 | 全链路、条件、回滚、上报 |
| FOTA | Firmware OTA | 固件/系统级 OTA | 分区、刷写、回滚 |
| SOTA | Software OTA | 应用/座舱软件 OTA | 包、权限、兼容 |
| OTA Master | OTA 主控 | 负责下载、校验、分发、安装编排的车端节点 | 存储、编排、子 ECU |
| TSP | Telematics Service Provider | 车联网服务/平台侧 | 任务、版本、结果对账 |
| TBOX / TCU | Telematics Box / Control Unit | 车联网终端，常见 OTA 通道/网关 | 连接、中继、断网 |
| 网关 | Gateway | 跨网段转发、诊断路由 | 路由、带宽、诊断 |
| 子 ECU | 目标 ECU | 被 OTA Master 刷写的部件 | 版本、UDS/DoIP、回读 |
| campaign | 升级活动/任务批次 | 平台对一批车辆的升级任务 | 批次、灰度、区域 |
| 灰度 | Staged rollout | 先小批量验证再扩大 | 成功率、回滚、批次 |
| 任务 ID | Campaign/Task ID | 一次升级任务的唯一标识 | 幂等、去重、对账 |
| 版本核查 | Version check | 比较当前版本与目标版本 | 读版本、比较规则、防重复 |
| manifest | 升级清单 | 包元数据：版本、目标、哈希、签名等 | 字段完整性、签名 |
| 整包 | Full package | 完整固件/系统包 | 大小、下载、校验 |
| 差分包 | Delta package | 基于基线版本的差异包/差分数据 | 基线匹配、重建、校验 |
| 基线版本 | Base version | 差分包依赖的源版本 | 错基线导致失败 |
| 防降级 | Anti-rollback | 阻止安装更旧/有漏洞版本 | 版本号、计数器、签名 |
| 安全版本号 | Security version | 单调递增的安全版本计数 | 回滚保护、熔断 |
| 哈希 | Hash | 数据完整性摘要 | SHA-256 优先，MD5 仅兼容 |
| 签名 | Signature | 证明包来源与完整性 | 证书链、密钥、验签 |
| 证书链 | Certificate chain | 从根证书到签名证书的信任链 | 过期、吊销、错根 |
| 安全启动 | Secure boot | 启动时验证镜像签名 | 启动失败、回滚 |
| HSM | Hardware Security Module | 硬件安全模块，存密钥/做运算 | 密钥管理、性能 |
| TLS | Transport Layer Security | 传输加密 | 证书、SNI、中间人 |
| 证书固定 | Certificate pinning | 只信任指定证书/公钥 | 证书轮换、过期 |
| 防重放 | Anti-replay | 防止旧包/旧请求重复使用 | nonce、任务 ID、时间窗 |
| 错刷 | Wrong update | 错误车型/硬件/版本被安装 | 兼容性字段、拒绝 |
| Range | HTTP Range | 按字节范围请求，支持断点续传 | 206、offset、ETag |
| ETag | Entity Tag | 资源版本标识 | 包变更、续传一致性 |
| 206 | Partial Content | 范围请求成功响应 | 续传、长度、边界 |
| 断点续传 | Resume download | 从已下载 offset 继续 | 服务端支持、文件一致性 |
| 原子落盘 | Atomic write | 写完临时文件再 rename | 掉电、半包 |
| 暂存区 | Staging area | 下载/校验的临时存储 | 空间、清理、权限 |
| 升级分区 | Update partition | 存放待安装镜像的分区 | 大小、挂载、写保护 |
| A/B 分区 | A/B slots | 双系统/双分区，切换启动 | 槽位、标志、回滚 |
| recovery | Recovery system | 小型恢复系统，用于刷写/救砖 | 自身完整性、入口 |
| bootloader | 引导程序 | 启动/刷写/校验的第一段代码 | 写保护、回滚、看门狗 |
| 槽位 | Slot | A/B 中的一组分区 | 当前/目标、启动标志 |
| 启动标志 | Boot flag | 指示从哪个槽位启动/是否待验证 | 掉电、误切换 |
| 健康检查 | Health check | 新版本启动后的自检 | 失败回滚、超时 |
| 回滚 | Rollback | 回到旧版本/旧槽位 | 触发条件、版本回读 |
| 变砖 | Brick | 设备无法启动/无法恢复 | 断电、recovery、救砖 |
| 安装条件 | Install conditions | 允许安装的车辆/电源/用户条件 | ACC/Charge/挡位/车速/电量 |
| 安全窗口 | Safe window | 停驶、稳定供电的安装窗口 | 充电、电量、电源 |
| 用户确认 | User consent | 用户同意后下载/安装 | 弹窗、缓存、拒绝 |
| 预约升级 | Scheduled update | 用户预约安装时间 | 时间、条件、取消 |
| 强制升级 | Forced update | 不等待用户确认的更新 | 安全、法规、R 挡护栏 |
| 条件竞争 | Condition race | 条件在流程中变化 | 中途 ACC/挡位/电量变化 |
| 结果码 | Result code | 升级结果/失败原因 | 成功、失败、回滚、重试 |
| 版本回读 | Version readback | 升级后读取实际版本 | 防“显示成功但版本没变” |
| 离线补报 | Offline retry | 网络恢复后补传结果 | 幂等、重复、迟到 |
| 对账 | Reconciliation | 平台任务与车端结果核对 | 版本清单、失败分布 |
| 告警抑制 | Alarm suppression | 升级重启期间抑制误告警 | 定位/视频/离线 |
| GB 44496-2024 | 汽车软件升级通用技术要求 | 国内 OTA 安全/管理要求 | 用户确认、包保护、记录 |
| UN R156 | SUMS | 软件升级管理体系法规 | 流程、风险、记录 |
| ISO 24089 | Software update engineering | 软件升级工程标准 | 架构、流程、验证 |
| ISO/SAE 21434 | Cybersecurity engineering | 汽车网络安全工程 | 威胁分析、密钥、更新 |
| UDS | Unified Diagnostic Services | 统一诊断服务 | 0x34/0x36/0x37、例程 |
| DoIP | Diagnostic over IP | 基于 IP 的诊断/刷写 | 路由激活、TCP 13400 |
| JT/T 808 | 部标终端通信协议 | 商用车终端与平台通信 | 任务/结果/版本字段 |
| MQTT | Message Queuing Telemetry Transport | 发布/订阅消息协议 | 主题、QoS、离线消息 |
