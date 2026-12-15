# USB 测试术语速查

> 配合 [README](README.md) 使用；索引/术语表为体例例外，不套正文模板。
> 本表不写具体公司名、项目名、产品型号、U 盘序列号。

| 术语 | 中文/解释 | 测试关注点 |
|---|---|---|
| USB | 通用串行总线 | 角色、枚举、供电、数据、兼容性 |
| Host | 主机，发起枚举/读写 | 车载 Host、Hub、供电 |
| Device | 设备，被主机枚举 | U 盘、手机、相机、串口 |
| OTG | On-The-Go，角色切换 | Host/Device 切换、供电 |
| Type-A | 常见矩形 USB 接口 | 插拔、接触、线材 |
| Type-C | 正反插接口 | 正反插、CC、PD、角色 |
| USB 2.0 | 480 Mbps 等 | 兼容性、枚举、供电 |
| USB 3.x | 5/10/20 Gbps 等 | 带宽、干扰、供电、兼容 |
| 枚举 | Enumeration | 描述符、地址、配置、时间 |
| 描述符 | Descriptor | 设备/配置/接口/端点/字符串 |
| 端点 | Endpoint | 控制/批量/中断/等时 |
| 设备类 | USB Class | MSC/UAC/UVC/CDC/HID/DFU |
| MSC | Mass Storage Class | U 盘、读卡器、移动硬盘 |
| UAC | USB Audio Class | USB 音频设备 |
| UVC | USB Video Class | USB 摄像头 |
| CDC | Communications Device Class | 串口/网络等 |
| NCM/RNDIS | USB 网络协议 | USB 共享网络、吞吐/休眠 |
| HID | Human Interface Device | 键鼠/控制器 |
| DFU | Device Firmware Upgrade | 固件升级/恢复 |
| VBUS | USB 供电：传统 5V；PD 可协商 9/15/20V 及 EPR 更高档位（最高 48V） | 电压、电流、浪涌、休眠、PD 档位/协商 |
| BC1.2 | Battery Charging 1.2 | 充电识别、电流 |
| USB PD | Power Delivery | 供电协商、角色、功率 |
| 过流 | Overcurrent | 保护、限流、恢复 |
| 浪涌 | Inrush | 插拔/启动瞬间电流 |
| Hub | USB 集线器 | 供电、拓扑、带宽、级联 |
| 级联 | Cascading | 层级、延迟、兼容性 |
| 线材 | Cable | 数据线/充电线、屏蔽、阻抗 |
| 接触不良 | Intermittent contact | 振动、插拔、氧化、异物 |
| 热插拔 | Hot plug | 带电插拔、枚举、悬挂/恢复 |
| 安全弹出 | Safe remove | 缓存落盘、文件系统一致性 |
| 枚举失败 | Enumeration failure | 描述符、供电、驱动、线材 |
| 设备节点 | Device node | `/dev/video*`、`/dev/ttyUSB*` |
| udev | Linux 设备管理 | 命名、权限、规则、漂移 |
| 文件系统 | Filesystem | FAT32/exFAT/NTFS/ext4 |
| FAT32 | 32 位文件分配表 | 4GB 单文件限制、兼容性 |
| exFAT | 扩展 FAT | 大文件、兼容性、修复 |
| NTFS | Windows 文件系统 | 读写、权限、兼容性 |
| ext4 | Linux 文件系统 | 挂载、权限、日志 |
| 分区 | Partition | 多分区、分区表、挂载 |
| 簇大小 | Cluster size | 空间利用率、读写性能 |
| 挂载 | Mount | 只读/读写、失败、卸载 |
| 只读 | Read-only | 文件系统错误、写保护 |
| fsck | 文件系统检查 | 断电后修复、损坏 |
| 文件哈希 | Hash | 传输/录制/升级完整性 |
| 文件损坏 | Corruption | 断电、拔出、坏块、缓存 |
| 分段 | Segmentation | 时长/大小、命名、索引 |
| 循环存储 | Cyclic storage | 容量满、删最旧、当前文件 |
| 当前文件保护 | Current file protection | 循环删除、断电 |
| 索引 | Index | 文件列表、缩略图、重建 |
| 回放 | Playback | 可播放、时间、跨段、seek |
| 码率 | Bitrate | 画质/存储/带宽 |
| 帧率 | FPS | 流畅度、掉帧 |
| 掉帧 | Dropped frames | 写入/解码/带宽/振动 |
| 音画同步 | A/V sync | 编码、缓冲、传输 |
| 音源 | Source | USB/蓝牙/收音机/在线 |
| 音频焦点 | Audio focus | 抢占、混音、静音、恢复 |
| 断点续播 | Resume | 位置、重启、换源 |
| 元数据 | Metadata | ID3/封面/EXIF/标签 |
| ID3 | MP3 标签 | 标题/歌手/专辑/封面 |
| EXIF | 图片元数据 | 旋转/方向/时间 |
| 缩略图 | Thumbnail | 生成、缓存、损坏 |
| 解码 | Decode | 格式/编码/分辨率/硬件 |
| 升级包 | Upgrade package | 结构、清单、签名、版本 |
| 签名 | Signature | 完整性、来源、防伪造 |
| 版本 | Version | 匹配、防降级、回读 |
| 回滚 | Rollback | 失败恢复、双分区 |
| Recovery | 恢复模式 | 变砖防护、恢复升级 |
| 防变砖 | Brick prevention | 双分区/recovery/看门狗 |
| 静态环境 | Static | 台架/静止/常温/稳压 |
| 动态环境 | Dynamic | 行驶/运动/振动/电源/温度/RF |
| 电压跌落 | Voltage dip | crank/负载/重启 |
| 温循 | Thermal cycling | 高温/低温/循环 |
| 振动 | Vibration | 接触、写入、掉帧 |
| EMC | 电磁兼容 | 干扰/抗扰 |
| 2.4GHz | 蓝牙/WiFi 频段 | USB 3.x 干扰 |
| 插拔寿命 | Mating cycles | 连接器磨损/接触 |
| 长稳 | Long-run | 泄漏、发热、文件系统、掉帧 |
| 证据链 | Evidence | dmesg/usbmon/电流/文件哈希 |
| 脱敏 | Desensitization | 序列号/文件名/媒体/日志 |
