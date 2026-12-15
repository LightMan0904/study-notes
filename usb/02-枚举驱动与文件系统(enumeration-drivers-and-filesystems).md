# USB 枚举、驱动与文件系统

> 更新：2026-12-15 ｜ 标签：USB 枚举, 描述符, 驱动绑定, MSC/UAC/UVC/CDC/NCM/RNDIS/HID/DFU, 设备节点, udev, FAT32/exFAT/NTFS/ext4, 挂载, 安全弹出 ｜ 适用：USB 测试 / 复习与能力自查

## 1. 这一篇讲什么

- 读者背景：车机、记录仪、TBOX、机器人方向的测试工程师；高频问题是“插上不识别、识别了没盘、挂载失败、只读、设备名乱变、重启后找不到”。
- 目标：把“插入 → 可用”拆成可观测的链路；读懂描述符、驱动绑定、设备节点与挂载；分清 FAT32/exFAT/NTFS/ext4 的边界；会做稳定识别与 udev；会测枚举/挂载/文件系统并留证据。
- 本篇是 01 场景与 03–07 功能之间的“中间层”：01 讲角色/供电/场景，本文讲 L2 枚举/驱动、L3 节点/挂载、L4 文件系统；11 讲故障定界，08 讲静态/动态。
- 约定：命令只做示例，`<bus>`、`<dev>`、`<sdX>`、`<mountpoint>`、`<vid>:<pid>`、`<serial>` 均为占位；输出为结构示意与占位，不是实际抓取记录；阈值写“示例，按项目规格”。命令与路径以目标系统为准。
- 脱敏：示例统一用匿名场景与占位符（某车机/某记录仪/某机器人/匿名项目、品牌 A/B、生成媒体）；仅使用公开知识与生成数据，不引用非公开资料或未脱敏记录；对外材料先脱敏。

## 2. 核心内容

### 2.1 总链路：从插入到应用可用

```text
① 物理接入与供电
   插头接触 → Host 检测到设备（Type-C 看 CC；Type-A 由端口检测）→ VBUS 稳定 / Host 复位
        ↓
② 枚举（Host 主导，控制传输 EP0）
   默认地址 0 → 读设备描述符 → Set Address → 读配置/接口/端点/字符串/BOS → Set Configuration
        ↓
③ 驱动绑定
   VID/PID/Class/接口匹配驱动 → probe → 失败重试/用户态工具（如 DFU 工具）
        ↓
④ 设备节点 / 挂载
   存储：/dev/sdX → 分区 → 文件系统识别 → 挂载；UVC：/dev/video*；串口：/dev/ttyACM* 或 /dev/ttyUSB*
        ↓
⑤ 应用可用
   扫描媒体 / 录像 / 升级 / 取流 / ROS2 节点；应用必须处理“设备晚到、早走、重枚举”
```

- Host 主导枚举：设备不会主动“连上来”；设备可能处在仅充电、DFU、异常固件或模式未切换状态，此时看不到常规描述符或节点。
- 角色：Host（车机/PC 等）提供 VBUS 并发起枚举，Device（U 盘、相机、被 PC 调试的车机等）只响应；角色由端口与模式决定，切换角色或模式会重新枚举。
- 每个阶段有独立失败模式与耗时：`lsusb` 能看到 ≠ 驱动绑定 ≠ 挂载成功 ≠ 应用可用；排查要按 ①→⑤ 走，不要跨层。
- 冷启动、热插拔、重启、休眠唤醒、Hub 变化走的是不同路径；用例必须覆盖全部，而不是只测热插拔。

### 2.2 枚举阶段与枚举时间：看什么、怎么量

| 阶段 | Host / 设备动作 | 观测点 | 常见失败 |
|---|---|---|---|
| 接入/供电 | 端口上电、检测设备、复位；设备上电并匹配终端 | VBUS/电流、CC 状态、`dmesg` 首行、设备指示灯 | 供电不足、线材/接触、Type-C CC 未协商、仅充电线 |
| 复位与默认地址 | Host 复位总线；设备响应地址 0 的 EP0 | `dmesg` “new … device”；`lsusb` 暂不出现或出现异常 | 复位超时、反复重枚举、控制器异常 |
| 设备描述符 | 先读前 8 字节，再读完整设备描述符 | `lsusb`、`lsusb -v`、`usbmon` 控制传输 | 描述符读失败、长度异常、CRC/超时 |
| 地址与配置 | Set Address；读配置/接口/端点/字符串/BOS；Set Configuration | 描述符摘要、`dmesg` “New USB device found” | 描述符不完整、bMaxPower 超限、配置/备用设置不支持 |
| 驱动绑定 | 按 VID/PID/Class 或接口匹配；probe | `/sys/bus/usb/devices/<...>/driver`、`dmesg`、`lsmod` | 无驱动、probe 报错、固件缺失、接口被占用 |
| 节点/挂载 | 创建块/字符设备；扫描分区；识别文件系统并挂载 | `lsblk -f`、`blkid`、`mount`/`findmnt` | 文件系统不支持/损坏、多分区只认第一分区、只读、挂载点冲突 |
| 应用可用 | 应用打开节点/文件并开始业务 | 应用日志、界面状态、取流/录像/升级结果 | 应用仍用旧路径、扫描时机太早、权限、缓存未刷新 |

- 枚举时间要分段定义并分别记录：T1 插入→主机看到设备；T2 →驱动就绪；T3 →节点/挂载完成；T4 →应用可用。只测 `lsusb` 很快，不代表用户可用。
- 测量：用主机与设备日志时间戳、视频帧或 GPIO 触发示波器标记插入时刻；先对齐时钟（见 11）；重复 N 次，记录分布、最差值、失败次数与重试次数。阈值示例（按项目规格）：T1 ≤ 3 s、T4 ≤ 10 s。
- 规范里的枚举时序限制针对总线阶段；整机“可用时间”还包含驱动加载、分区扫描、文件系统挂载与应用扫描。不要拿规范限值直接当产品指标；规格未定义时先与需求方确认基线。

### 2.3 描述符：身份、配置与异常

| 描述符 | 关键字段 | 测试关注 |
|---|---|---|
| 设备 | bcdUSB、bDeviceClass/SubClass/Protocol、bMaxPacketSize0、idVendor/idProduct、bcdDevice、iSerialNumber、配置数 | VID/PID 用于驱动与 udev；类为 0 表示类定义在接口（复合设备常见）；序列号为空/重复会导致识别漂移 |
| 配置 | bConfigurationValue、bmAttributes（总线供电/自供电/远程唤醒）、bMaxPower、接口数 | bMaxPower 单位随速率不同（USB 2.0 高速为 2 mA、SuperSpeed 为 8 mA）；声明的供电与实测电流/浪涌是否一致 |
| 接口 | 接口号、备用设置、类/子类/协议、端点数 | 复合设备按接口绑定驱动；类码不符会导致驱动不匹配或功能缺失；备用设置影响取流/音频 |
| 端点 | 地址/方向、传输类型、最大包长、间隔；USB 3.x 伴随描述符 | 等时带宽与中断间隔决定实时性；包长/端点数量异常会导致取流失败或带宽不足 |
| 字符串 | 厂商、产品、序列号（UTF-16LE） | 中文显示、乱码、长度；序列号唯一性；产品字符串可能随固件/模式变化，不能当唯一标识 |
| BOS（USB 3.x） | 能力描述符 | 平台兼容性与能力声明；异常可能影响 3.x 协商或驱动选择 |
| IAD | 接口关联 | UVC 视频 + UAC 音频等组合功能；缺 IAD 可能导致系统把功能拆错 |

- 描述符异常怎么测：只在实验室受控设备/夹具或隔离台架上做（例如声明超限 bMaxPower、缺字符串、重复序列号、错误接口类、端点参数异常）；不要在在用的车机/机器人上做模糊测试；用 `usbmon`/分析仪定位卡在哪个 `GET_DESCRIPTOR`，保存正常与异常对照。
- “能枚举但不稳定”也可能是描述符与实际不符：声明电流偏大触发端口保护、等时带宽超限、远程唤醒声明不符导致休眠异常。先看描述符与供电波形，再怀疑驱动。
- 多配置/多接口设备要确认选中的配置与接口：默认配置未必是业务所需；复合设备“有一个接口没绑定”会表现为部分功能缺失。

### 2.4 常见设备类与驱动绑定

| 设备类 | 典型设备 | Linux 驱动（示例，随内核） | 常见节点/接口 | Windows/Android 差异与测试点 |
|---|---|---|---|---|
| MSC（0x08） | U 盘、读卡器、移动硬盘 | `usb-storage`、`uas` | `/dev/sdX`、`/dev/sdX1` | Windows 内置；Android 主机支持取决于内核/vold/厂商；重点测文件系统、4GB、吞吐、安全弹出 |
| UAC（0x01） | 麦克风、音箱、耳机 | `snd-usb-audio` | `/dev/snd/*`、ALSA | Windows 内置；Android 外设支持有限；测采样率/格式、爆音、插拔音频路由 |
| UVC（0x0E） | 相机、视觉传感器 | `uvcvideo` | `/dev/video*`，常含 metadata 节点 | Windows 内置 UVC；Linux 用 V4L2；取流节点按 capabilities 确认；测分辨率/帧率/带宽 |
| CDC-ACM | 串口桥、调试口 | `cdc_acm` | `/dev/ttyACM*` | Windows 生成 COM 口，换口易漂移；Android 主机支持取决于系统；测端口、权限、流控 |
| CDC 网络 | ECM/NCM 网卡 | `cdc_ether`、`cdc_ncm` | `usb*`/`eth*` 等（命名随系统） | Windows 对 NCM 支持依版本/驱动；测驱动绑定、IP/DHCP、吞吐、休眠 |
| RNDIS | 手机共享/USB 网卡 | `rndis_host` | `usb*`/`eth*` 等 | Windows 最常见；Linux 需驱动；测绑定、吞吐、休眠与重连 |
| HID（0x03） | 键鼠、手柄、消费按键 | `usbhid` | `/dev/input/event*`、hidraw | Windows 内置；测热插拔唤醒、映射、休眠与供电 |
| DFU（0xFE） | 相机/雷达/主控的升级模式 | 用户态工具（如 `dfu-util`）或厂商工具 | 非常规节点；以工具与 VID/PID 为准 | Windows 常需专用驱动；进入/退出 DFU 后 VID/PID 可能变化；测断电恢复、防误升级 |
| 厂商自定义（0xFF） | 雷达/IMU、调试口、ADB、串口桥 | 厂商驱动；串口桥常见 `ftdi_sio`/`cp210x`/`ch341` | `/dev/ttyUSB*` 或自定义节点 | ADB 不是标准设备类，是厂商接口 + 用户态协议；Android 走 adbd/授权，Linux 用 adb 工具（见 [adb](../adb/README.md)） |

- 复合设备（如 UVC 摄像头 + UAC 麦克风）：内核按接口分别绑定 `uvcvideo` 与 `snd-usb-audio`；测试要分别验证视频与音频，并测并发；某个接口未绑定时，整个设备仍可能“已被识别”。
- Android/Linux 差异：
  - Linux 主机：内核驱动 + udev + 文件系统模块；权限与节点由 udev 决定；嵌入式内核常裁剪，驱动/文件系统可能缺失；`lsusb`/`dmesg` 等工具也可能被裁掉，先确认工具是否存在。
  - Android 主机：没有 udev；存储由 vold/系统服务挂载，应用通过 USB Host API/`UsbManager` 获取设备与权限，常弹授权框；exFAT/NTFS 支持、相机/串口支持取决于内核与厂商；SELinux 与权限模型会限制节点访问。不要用“PC 能识别”推断车机 Android 能。
  - Android/Linux 设备作为外设（gadget）：可暴露 ADB、MTP/PTP、RNDIS/NCM、DFU 等；模式切换会重新枚举（VID/PID 可能变化）；测试要覆盖切换、重启后模式保持与失败回退。
  - Windows 主机：串口 COM 号、DFU/厂商驱动、驱动签名是额外变量；“同一个设备换口后 COM 号变了”要在记录里写清。
- MTP/PTP 手机通常不是 MSC 盘，不会出现 `/dev/sdX`；用 MTP 用户态工具或厂商方案，不要用 U 盘那套思路排查。
- 驱动绑定的观察：`lsusb -t`（树、速率、驱动）、`dmesg`、`/sys/bus/usb/devices/<bus>-<port>/driver`、`lsmod`、`udevadm info`；“无驱动”“probe 失败”“用户态工具缺失”是三件不同的事。

### 2.5 文件系统：先选对，再谈兼容

| 文件系统 | 单文件/卷要点 | 平台与驱动 | 测试关注 |
|---|---|---|---|
| FAT32 | 单文件 ≤ 4 GiB − 1 字节；Windows 自带格式化工具常见卷上限 32 GB（工具不同会变）；无日志 | 兼容最广；Linux `vfat`；Windows/macOS 原生 | 4GB 边界、簇大小、长文件名/中文、异常拔出、fsck |
| exFAT | 支持大文件与大容量；无 4GB 单文件限制；无日志 | Windows/macOS 原生；Linux 5.4 起有内核支持（5.7 起换实现），旧内核/裁剪系统需确认 | 大文件、反复插拔/断电、修复工具、Host 是否支持 |
| NTFS | 大文件；Windows 默认；日志/权限/ACL | Windows 原生；Linux 5.15 起有 `ntfs3`，旧内核常用 `ntfs-3g` | 只读/脏卷、日志重放、Windows 快速启动影响、车机支持 |
| ext4 | Linux 原生、日志、权限；Windows 不能原生读写 | 机器人/嵌入式存储常用；Linux 内核模块 | 断电、只读 remount、fsck、权限、Host 是否支持 |

- 分区表：MBR（传统，常见 4 主分区/扩展分区；512 字节扇区下超过 2 TiB 受限）与 GPT（大容量、备份表）；部分车机/机器人 Host 只认 MBR 或只认第一分区；也有“无分区表”的 superfloppy。测试至少覆盖：单分区、多分区（首/非首）、MBR/GPT 中 Host 声明支持的类型。
- 隐藏/恢复分区、未格式化分区、多分区卷标重复，都会让“盘在但没内容/挂载错分区”；应用扫描逻辑不要假设只有一个分区。
- 簇大小：常见 4–32 KB（示例，按项目规格）；簇大 → 小文件浪费空间、顺序大文件可能更快；簇小 → 元数据/碎片开销大；部分 Host 对大簇支持有限。音乐（多小文件）与录像（少大文件）要分别测空间利用率与吞吐。
- 4GB 边界：FAT32 单文件上限为 4 GiB − 1 字节；升级包/长录像可能撞线。用例覆盖 `4 GiB−1`、`4 GiB`、`4 GiB+1` 字节，观察失败阶段（拷贝中断/截断/应用报空间不足）、错误提示与已有文件是否受损；需要大文件就换 exFAT/NTFS 或分段，不要靠改后缀。
- 长文件名/中文/特殊字符：FAT 长文件名最多 255 字符，磁盘上按 UTF-16LE 存储；Linux 挂载的 `iocharset`/`utf8` 等选项会影响显示。重点测中文、空格、`#&%`、括号、超长名、深目录、8.3 短名冲突、大小写仅差（FAT 不区分大小写）、首尾空格/点、前导点、非法字符 `\ / : * ? " < > |`、Unicode 归一化（组合字符与预组合字符）以及不同 Host 的截断/乱码/无法删除。
- 权限与只读：FAT/exFAT 没有 Unix 权限，靠挂载 `uid/gid/umask`；ext4/NTFS 有权限/ACL。只读的常见来源：物理写保护、挂载 `ro`、文件系统错误后 `remount-ro`、脏标记、权限不足、空间满、应用自身只读策略。用 `mount`/`findmnt` 看选项、`dmesg` 看 remount/IO 错误，再区分物理与逻辑。
- fsck 与修复：FAT 用 `fsck.vfat`、ext4 用 `e2fsck`、exFAT 用 `fsck.exfat` 或兼容工具（名称/选项随发行版）；先只读检查（如 `-n`），修复前卸载并做镜像备份，修复可能删除或改写文件；NTFS 严重问题回 Windows 检查更完整。不要对已挂载分区跑 fsck。
- 安全弹出：先停业务（暂停录像、关闭文件与句柄）→ `sync` → `umount`/弹出 → 等系统完成 → 再拔。卸载忙时查占用（`fuser -m`/`lsof`，若系统有），不要反复硬拔；UI 的“安全弹出”必须真的完成卸载/断电。异常拔出是另一类用例，要单独验证。
- 挂载位置与证据：桌面发行版常见 `/media/<user>/<label>` 或 `/run/media/...`，嵌入式常见 `/mnt/<name>`，Android 由系统服务管理；挂载点冲突、残留挂载（设备已拔但挂载还在）要查 `mount`/`findmnt`、`lsblk` 与 `dmesg`。

### 2.6 稳定识别：设备名漂移、序列号与 udev

- 漂移来源：`/dev/sdX` 按发现顺序、`/dev/video*` 按 probe 顺序、`/dev/ttyUSB*`/`ttyACM*` 按枚举顺序；重启、换口、换 Hub、插拔先后、冷启动、枚举重试都会改变编号。把设备名写死在应用或脚本里，是“换口就找不到”的常见根因。
- 序列号：`lsusb -v -d <vid>:<pid>` 看 iSerialNumber 与对应字符串；`udevadm info` 看 `ID_SERIAL`/`ID_SERIAL_SHORT`。很多设备无序列号、多个同批设备序列号相同，甚至每次上电变化；不能假设唯一。测试要专门准备“同型号多台”场景。
- 稳定标识来源：
  - by-id（`/dev/disk/by-id`、`/dev/serial/by-id`、`/dev/v4l/by-id`）：依赖序列号/型号；序列号不唯一就不稳。
  - by-path（`.../by-path`）：依赖物理端口路径；固定接线时稳，换口/换 Hub 会变。
  - by-uuid / by-label：文件系统 UUID/卷标；重复卷标、重新格式化会变；未格式化/不支持的文件系统没有稳定 UUID。
  - udev 自定义符号链接：按 VID/PID/序列号/端口匹配；多设备时必须保证匹配条件能区分个体。
  - Android：无 udev；应用用 `UsbManager` 设备信息/序列号与权限，跨重启不保证稳定；需要硬件固定端口或在应用层建立映射。
- udev 规则示例（占位，写在 `/etc/udev/rules.d/`，文件名带优先级；先 `udevadm info -a -n /dev/<node>` 确认实际属性）：

```text
SUBSYSTEM=="tty", ATTRS{idVendor}=="<vid>", ATTRS{idProduct}=="<pid>", ATTRS{serial}=="<serial>", SYMLINK+="robot/serial_a", MODE="0660", GROUP="<group>"
```

- 规则要点：`ATTRS` 沿父设备向上匹配，`ATTR` 只看当前设备；`SYMLINK+=` 只增加符号链接，不能改内核节点名；`KERNEL=="ttyUSB0"`、`video0` 这类写法本身就会漂移；`TAG+="uaccess"` 可配合登录用户权限；改完规则执行 `udevadm control --reload`，再 `udevadm trigger` 或重新插拔；用 `udevadm test`/`udevadm info` 验证匹配，`udevadm verify` 检查语法。多台同型号设备且无序列号时，用物理端口路径区分（以 `udevadm info -a` 的父设备属性为准），不要只按 VID/PID。
- UVC 注意：一台相机可能生成多个 `/dev/video*`（含 metadata 节点），按 `index`/capabilities 确认取流节点；只按 `video0` 写死更容易错。用 by-id/by-path 或按序列号+`index` 的规则，并通过实际取流验证映射。
- 多设备与 Hub：`lsusb -t` 记录总线、端口与速率；Hub 会改变物理路径与带宽/供电；同型号相机/串口靠“固定物理口 + by-path/udev”区分。换 Hub/换口后映射变化要重新验证，不要沿用旧规则猜测。
- 启动顺序与冷/热插拔：冷启动预插、运行中插入、主机重启、休眠唤醒、应用先起/后起，都会产生竞态；应用启动时只扫一次、设备晚到就找不到，是常见缺陷。测试要覆盖“设备先于应用”“应用先于设备”“设备中途掉线重连”三种顺序。

### 2.7 观测点、命令与证据

| 环节 | 观察什么 | 命令/工具（示例） | 通过判据（示例，按项目规格） |
|---|---|---|---|
| 供电/接入 | VBUS、电流、浪涌/跌落、CC/角色 | 万用表/示波器/电流探头、Type-C 分析仪（可选） | 电压在规格内；插入无明显异常跌落/过流 |
| 枚举 | 是否出现、速率、复位/重试 | `lsusb`、`dmesg`、`journalctl -k`、设备管理器 | 规定时间内出现；无反复 reset/重枚举 |
| 描述符 | VID/PID、类、接口、端点、bMaxPower、序列号 | `lsusb -v`、`usbmon`、USB 分析仪 | 描述符完整；身份/类/供电声明符合预期 |
| 驱动 | 是否绑定、probe 结果、所需接口是否齐全 | `lsusb -t`、`dmesg`、`lsmod`、`/sys/bus/usb/devices/.../driver` | 所需接口均绑定；无 probe 失败 |
| 节点/挂载 | 分区、文件系统、挂载点、只读标志 | `lsblk -f`、`blkid`、`mount`、`findmnt`、`df -h` | 分区/FS 被识别；挂载点与选项正确；可读写（或预期只读） |
| 文件 | 文件名、大小、哈希、写入落盘 | `ls`、`stat`、`sha256sum`、生成文件写入并回读 | 列表/大小/哈希一致；写入后落盘可读 |
| 应用 | 扫描/播放/录像/升级/取流、可用时间 | 应用日志、界面、帧率/时延统计 | T4 在规格内；无崩溃/卡死；异常后可恢复 |
| 稳定识别 | 节点/by-id/by-path/symlink 是否稳定 | `ls -l /dev/...`、`udevadm info`、`udevadm monitor` | 重启/冷启/换序后映射一致；应用不接错设备 |

```text
# 1) 设备与拓扑（示例；设备号均为占位）
lsusb
lsusb -t
lsusb -d <vid>:<pid> -v          # 完整描述符；部分字段需 root
lsusb -s <bus>:<dev> -v

# 2) 内核视角（示例）
dmesg -w
dmesg | grep -i -E 'usb|scsi|sd|ext4|fat|exfat|ntfs'
journalctl -k -b                 # 有 systemd 的系统；嵌入式按实际日志服务

# 3) 节点、分区、挂载（示例；<sdX> 先 lsblk -f 确认）
ls -l /dev/disk/by-id/ /dev/disk/by-path/
lsblk -f
blkid /dev/<sdX><n>
mount | grep <mountpoint>
findmnt <mountpoint>
df -h <mountpoint>

# 4) udev（示例）
udevadm info --query=all --name=/dev/<node>
udevadm info -a --name=/dev/<node>
udevadm monitor --udev --property
```

```text
# dmesg 结构示意（字段全部为占位，不是实际抓取记录）
[<time>] usb <bus>-<port>: new high-speed USB device number <n> using <hcd>
[<time>] usb <bus>-<port>: New USB device found, idVendor=<vid>, idProduct=<pid>
[<time>] usb <bus>-<port>: Product: <product>, Manufacturer: <vendor>
[<time>] usb <bus>-<port>: SerialNumber: <serial>
[<time>] usb-storage <bus>-<port>:<cfg>: USB Mass Storage device detected
[<time>] sd <n>:0:0:0: [<sdX>] Attached SCSI removable disk
```

- `usbmon`：`modprobe usbmon`（需 debugfs 与 root），看 `/sys/kernel/debug/usb/usbmon/`，抓 `0u` 或对应总线；用 Wireshark/文本分析 URB 的 `S`（提交）、`C`（完成）、`E`（提交错误），关联 `GET_DESCRIPTOR`、复位、超时。usbmon 记录的是驱动到主控制器之间的请求，并不保证逐总线事务；它含原始数据，可能带敏感信息（如设备/文件内容），只留在受控环境并脱敏。
- 嵌入式主机：`lsusb`/`lsblk`/`udevadm` 可能缺失或被裁剪；先确认工具是否存在，可用 `/sys/bus/usb/devices/`、`/sys/kernel/debug/usb/devices`、`/proc/partitions`、`dmesg` 替代部分观察。`dmesg` 环形缓冲区会覆盖，复现前开启持久日志或串口抓取，否则故障窗口可能丢失。
- 证据清单与脱敏：`lsusb -t`/`lsusb -v`、`dmesg`/`journalctl`、`usbmon` 抓包、`lsblk -f`/`blkid`、`mount`/`findmnt`、`udevadm info`、`fsck -n`、文件大小/哈希、应用日志；统一脱敏序列号、卷标、UUID、主机名、路径与文件名，原始样本与脱敏副本分开存放。
- 安全：任何 `mount`/`fsck`/`dd` 前先用 `lsblk -f` 确认 `<sdX>` 是测试盘，避免误写主机磁盘；先只读检查、再镜像、后修复；不要对已挂载分区做修复；VBUS 短路/过流只在限流电源台架做。

### 2.8 静态/动态：枚举基线 → 动态 → 复测

- 静态基线：固定主机口、线材、Hub、设备、文件系统与固件；记录“预插冷启动 ×N、运行中热插拔 ×N、重启、休眠唤醒”的 T1–T4、描述符摘要、节点/挂载、读写/哈希与应用行为；同型号多设备还要记录映射表。
- 动态中观察：振动/温变/电源波动/RF/机器人运动时，记录是否出现 disconnect/re-enumerate、节点或挂载变化、帧率/串口重连、IO 错误；保留动态时间窗。
- 动态后复测：① 立即复测（挂载、读文件/哈希、取流/录像）；② 预插冷启动复测；③ 文件系统只读检查与哈希；④ 节点映射与描述符对比；部分问题（脏文件系统、残留挂载、节点漂移）只在重启后暴露。
- 升级安全边界：行驶/运动过程中不实际刷写；动态阶段只验证禁升条件、异常后恢复和升级能力复测（详见 [08-静态与动态环境测试](<08-静态与动态环境测试(static-and-dynamic-environment).md>)、[11-故障排查与证据链](<11-故障排查与证据链(troubleshooting-and-evidence).md>)）；机器人额外关注振动后相机/串口映射与 ROS2 重连（详见 [09-机器人USB设备测试](<09-机器人USB设备测试(robot-usb-devices).md>)）。

### 2.9 与其他篇的分工

| 篇目 | 与本文的关系 |
|---|---|
| [01-USB基础与汽车机器人场景](<01-USB基础与汽车机器人场景(usb-basics-and-scenarios).md>) | 角色、接口、供电与场景地图；本文展开其 L2–L4 |
| [03-USB音乐与音源切换](<03-USB音乐与音源切换(usb-audio-and-source-switching).md>) | 挂载成功后的文件扫描、标签、播放与音源冲突 |
| [04-USB图片与视频](<04-USB图片与视频(usb-images-and-video).md>) | 文件可读后的格式/解码/缩略图/seek/音画同步 |
| [05-USB行车录像与循环存储](<05-USB行车录像与循环存储(usb-recording-and-cyclic-storage).md>) | 录像场景的分段、循环删除、当前文件保护与断电一致性 |
| [06-USB升级与故障恢复](<06-USB升级与故障恢复(usb-upgrade-and-recovery).md>) | 升级包读取与校验、失败恢复、回滚；与 DFU/文件系统衔接 |
| [07-USB兼容性供电与热插拔](<07-USB兼容性供电与热插拔(compatibility-power-and-hotplug).md>) | 设备/线材/Hub/供电矩阵与热插拔电气细节 |
| [08-静态与动态环境测试](<08-静态与动态环境测试(static-and-dynamic-environment).md>) | 静态基线、动态场景与复测方法 |
| [10-测试环境工具与自动化](<10-测试环境工具与自动化(test-environment-and-tools).md>) | 分析仪、电源/电流、温箱/振动台、夹具与自动化采集 |
| [11-故障排查与证据链](<11-故障排查与证据链(troubleshooting-and-evidence).md>) | 六层定位法、症状表、时间线与证据包 |

> 术语速查见 [99-术语表](<99-术语表(glossary).md>)，目录入口见 [README](README.md)。

## 3. 测试视角

### 3.1 测试设计：先基线，再矩阵，再异常

- 基线先行：用已知正常的设备/线/口/Hub 建立“能枚举、能挂载、能读写、应用可用”的基线，再引入变量；一次只改一个变量。
- 分层不跳步：先确认 L1 供电/物理，再看 L2 枚举/驱动、L3 节点/挂载、L4 文件系统、L5 应用/解码；不要在 `lsusb` 都看不到时就改 udev 规则或重装应用。
- 每个用例写清：前置拓扑、设备/文件系统/固件、操作步骤、观测点、时间窗、判据（示例，按项目规格）、失败时保留哪些证据。
- 正例之外配异常：坏文件系统、多分区、只读、4GB 边界、长文件名/中文、满盘、异常拔出、断电、欠压、线材/Hub 切换、多设备、冷/热启动；并配“同设备同口同文件”的对照。

### 3.2 典型用例（示例，按项目规格）

| 编号 | 场景 | 关键步骤 | 观测与通过判据 |
|---|---|---|---|
| T01 | 预插冷启动枚举 | 断电→插设备→上电，重复 N 次；记录 T1–T4 与日志 | 每次枚举/挂载/应用可用；时间稳定在规格内；无 reset 循环 |
| T02 | 热插拔与重启恢复 | 运行中插拔 N 次；重启、休眠唤醒；观察自动重挂与重扫 | 无残留节点/挂载；应用自动恢复；失败可复现并留日志 |
| T03 | 多设备稳定识别 | 2 台同型号相机 + 串口 + 存储，固定口接入；重启/换插拔顺序 | by-id/by-path/符号链接映射稳定；应用不接错设备 |
| T04 | 描述符/兼容异常 | 隔离台架用受控异常设备；对照正常设备；抓 `usbmon`/`dmesg` | 能定位失败阶段；不挂死、不损坏主机；有明确错误与恢复路径 |
| T05 | 坏文件系统与修复 | 用镜像副本模拟脏卷/损坏；先只读检查、再修复；保留镜像 | 报错清晰、不卡死；修复后文件可读/哈希可核对；无法恢复时有结论 |
| T06 | 多分区/只读/边界文件 | 构造多分区、写保护/只读、4GB±1、中文/长名/特殊字符 | 行为符合规格；无截断/乱码/误删；挂载与挂载点可解释 |
| T07 | 安全弹出 vs 异常拔出 | 写入/录像中安全弹出；另做直接拔出/断电；再挂载/检查 | 安全弹出后盘可重挂且数据完整；异常拔出有提示、可恢复，丢失范围可解释 |
| T08 | Hub/线材/供电 | 直连 vs Hub、长线、欠压/多口并发；对比枚举与挂载 | 差异可量化；无反复枚举；异常可定位到供电/线材/拓扑 |
| T09 | 动态后复测 | 振动/温循/电源波动后立即复测，再冷启动复测 | 与静态基线一致；无节点漂移、挂载残留、文件损坏或哈希变化 |

### 3.3 判定与证据

- 枚举/挂载时间、重试次数、错误计数都要落到时间线；Host 与 DUT 时钟先对齐，失败窗口保存原始日志与脱敏副本。
- 判定结论写成“层 + 证据 + 影响”：例如“L2 枚举在供电跌落时复位，`dmesg` 时间线 + VBUS 波形对应；挂载未完成是结果而非根因”，避免只写“USB 不稳定”。
- 安全与隐私：不插来路不明的 U 盘（可能伪装成 HID 键盘）；测试媒体用生成文件；原始样本和序列号不公开；异常设备测试限定隔离台架；车辆与机器人测试遵守 11 的安全边界。

## 4. 常见误区

1. **“`lsusb` 能看到就是能用”**：看到设备只代表枚举到某一步，驱动、节点、挂载、应用都可能失败；按 T1–T4 分开看。
2. **“设备号写死没关系”**：`/dev/sda`、`/dev/video0`、`/dev/ttyUSB0` 都会漂移；必须用 by-id/by-path/udev 或应用层重扫。
3. **“序列号一定唯一”**：不少设备无序列号、同批重复或每次变化；同型号多设备必须用物理口或额外标识区分。
4. **“udev 规则只写 VID/PID 就行”**：多台同型号会抢同一个符号链接；要加序列号/端口等能区分个体的条件，并做重启验证。
5. **“改了 udev 规则马上生效”**：规则要 reload 并重新触发/插拔；用 `udevadm test`/`monitor` 验证；不要只改文件不验证。
6. **“应用没扫到=USB 没枚举”**：枚举/挂载可能正常，是应用扫描时机、路径、权限或缓存问题；先看 `lsblk`/`mount` 与节点。
7. **“FAT32 也能放 4GB 以上单文件”**：FAT32 单文件上限 4 GiB−1 字节；超过要分段或换文件系统；改扩展名无效。
8. **“exFAT/NTFS 所有主机都支持”**：是否支持取决于内核/驱动/厂商与项目规格；必须实测，不能用 PC 结果替代车机/机器人。
9. **“只读一定是写保护开关”**：还有挂载 `ro`、文件系统错误 remount、脏标记、权限、空间满、应用策略；看 `mount` 与 `dmesg` 区分。
10. **“中文乱码=文件坏了”**：可能是编码/字体/Unicode 归一化/显示截断；要区分“文件名显示异常”与“文件内容/播放异常”。
11. **“挂载失败就反复拔插”**：先留日志、看“不支持/损坏/脏卷/只认首分区/挂载点冲突”；反复热插拔可能掩盖现场。
12. **“fsck 可以直接在挂载分区上跑、修复不会丢数据”**：先卸载、只读检查、镜像备份；修复可能丢文件；不要对已挂载分区修复。
13. **“热插拔 N 次成功就算稳定”**：还要冷启动预插、重启、休眠唤醒、多设备、换口/Hub、振动/温度后复测与节点映射一致性。
14. **“只有枚举问题才需要抓 usbmon”**：`usbmon` 对枚举、驱动 probe、URB 超时、等时丢帧都有用；但它含原始数据，必须受控保存与脱敏。
15. **“Android 和 Linux 排查方法一样”**：Android 主机没有 udev，权限、挂载与服务模型不同；不要照搬 Linux 的节点/规则思路。

## 5. 自检题

1. `lsusb` 能看到设备，但 `/dev/sdX` 没出现；按链路说明可能卡在哪几步，各用什么证据区分。
   > 提示：设备出现→驱动/probe→SCSI 盘→分区→文件系统；查 `dmesg`、`lsusb -t`、`lsblk -f`（2.1、2.7）。
2. 两台同型号 UVC 相机接 Hub，重启后左右相机对调；给出两种稳定方案和验证方法。
   > 提示：靠物理端口路径（by-path）或唯一序列号（by-id）+ udev 符号链接；重启/换口验证映射（2.6）。
3. FAT32 单文件限制是多少？请设计 4GB 边界、多分区和中文/长文件名的测试，并说明预期现象。
   > 提示：4 GiB−1 字节；4GB−1/4GB/4GB+1、单/多分区、MBR/GPT、中文/特殊字符/长路径；记录失败阶段与数据完整性（2.5、3.2）。
4. U 盘在 PC 正常，车机/机器人上报“只读”或挂载失败；列出至少 5 类原因及区分方法。
   > 提示：文件系统/分区表不支持、脏标记/未安全弹出、物理写保护、权限/SELinux、挂载点冲突、供电/线材（2.5、2.7、11）。
5. 为什么“热插拔几十次成功”不足以证明稳定识别？请设计更完整的复测计划。
   > 提示：冷启动预插、重启、休眠唤醒、多设备/换口/Hub、振动/温度后复测、节点/挂载映射比对（2.6、2.8）。

## 6. 参考

- [USB 2.0 Specification（USB-IF）](https://www.usb.org/document-library/usb-20-specification)：第 9 章描述符与枚举、第 7 章电气与供电，含描述符字段、配置与端点定义。
- [USB 3.2 Revision 1.1（USB-IF）](https://www.usb.org/document-library/usb-32-revision-11-june-2022)：SuperSpeed 枚举、BOS/端点伴随描述符与电源预算，用于对照 2.0 差异。
- USB-IF *Device Class Specifications*（Mass Storage、Audio、Video、CDC/NCM、HID、DFU 等；见 [USB-IF 文档库](https://www.usb.org/documents)）：设备类行为与接口/端点约定。
- Linux 内核文档：[USB 子系统](https://docs.kernel.org/driver-api/usb/index.html)、[usbmon](https://docs.kernel.org/usb/usbmon.html)、[VFAT](https://docs.kernel.org/filesystems/vfat.html)、[NTFS3](https://docs.kernel.org/filesystems/ntfs3.html)；systemd [udev(7)](https://www.freedesktop.org/software/systemd/man/latest/udev.html)、[udevadm(8)](https://www.freedesktop.org/software/systemd/man/latest/udevadm.html)：驱动/抓包、长文件名与 UTF-16、设备数据库与规则语法。
- ISO 16750-3:2023 / -4:2023, *Road vehicles — Environmental conditions and testing for electrical and electronic equipment*（[机械负载](https://www.iso.org/standard/77579.html)、[气候负载](https://www.iso.org/standard/77580.html)）：动态后复测与振动/温度条件的设计参考（以现行版为准）。
