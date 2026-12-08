# ADB 架构与环境搭建（嵌入式 Linux 设备）

> 更新：2026-12-08 ｜ 标签：ADB, adb server, 设备授权, USB 调试, 多设备, 连接排障 ｜ 适用：Windows + platform-tools；设备为嵌入式 Linux（Android 专属处单独标注）

## 1. 这一篇讲什么

- 读者背景：在 TBOX、记录仪、屏类产品这类嵌入式 Linux 设备上简单使用 ADB，PC 端是 Windows，工具是官方 platform-tools。
- 目标：说清 adb 的三段结构；读懂 `adb devices -l` 的每一列；遇到连不上能按固定顺序排查；会做授权、多设备选择和网络调试；把一次成功的连接固化成台架基线。
- 配套：[02-命令与Shell(commands-and-shell).md](<02-命令与Shell(commands-and-shell).md>) 讲命令与 shell；03 讲文件、日志与证据；04 讲端口转发与自动化；05 讲排障专题；06 讲脚本封装。
- 约定：`<serial>` 是设备序列号占位符（网络 ADB 时是 `IP:端口`），`192.0.2.10` 是文档保留地址；命令统一写 `adb -s <serial> ...`，方便直接复用到多设备台架。

## 2. 核心内容

### 2.1 三段结构：client、server、adbd

ADB 不是「一个程序直接连设备」，而是三段协作；client 不直连设备，只和本地 server 说话：

```text
PC                                         PC                              设备
adb client ──localhost TCP 127.0.0.1:5037──> adb server ──USB 或 TCP transport──> adbd
```

- `adb client`：在 PC 上敲的那个命令，负责解析参数、发请求，命令结束就退出。
- `adb server`：常驻后台的进程，默认监听 PC 本地 `127.0.0.1:5037`；负责扫描 USB、维护设备表（transports）、把请求转给对应设备。`adb devices` 查的就是 server 的列表。
- `adbd`：设备端的守护进程，接收 server 转来的服务请求（如 `shell:`、`sync:`），在设备上执行并回传结果。
- USB/TCP 只是 transport：USB 是传输通道，TCP（模拟器、网络 ADB）也是；换 transport 不改变上层 `adb shell`、`push`、`pull` 的用法，但会影响 serial 形式和稳定性。
- 请求很轻量：client 发的是 `host:devices`、`host:transport:<serial>`、`shell:<cmd>` 这类服务请求；server 是设备表的唯一权威，client 看到的列表可能滞后一两秒。由此推论：client 退出不影响 server，但 server 异常时所有 client 一起报错，`adb kill-server` 会断开所有人的设备连接。
- 嵌入式注意：设备端 adbd 可能是厂商裁剪或定制的，Android 专有服务不一定存在，但 `shell`、`sync`（push/pull）通常保留；以设备实际支持为准，不要假设它等于 Android 手机。

### 2.2 安装 platform-tools 与版本管理

官方 platform-tools 是压缩包，解压后就能用，里面主要是 `adb` 和 `fastboot`；不需要装完整 IDE。建议放到固定目录并加入 PATH，保证所有 shell 调用同一份。

```powershell
adb version                       # 看 client 版本
where.exe adb                     # 看 PATH 上有几份 adb（CMD 里用 where adb）
adb start-server                  # 显式启动/确认 server
adb kill-server                   # 出问题或切版本时清掉 server
```

- 不要混用旧 adb：包管理器、IDE、手机助手可能各带一份旧版；PATH 顺序不同，实际执行的就不是你以为的那个。`where.exe adb` 出现两条以上就整理 PATH，只留一份。
- client 与 server 版本不一致的典型报错：`adb server version (41) doesn't match this client (39); killing...`，后面还可能跟 `error: could not install *smartsocket* listener: cannot bind to 127.0.0.1:5037`。
- 处理：先 `adb kill-server`，再用目标版本的 adb 执行 `adb start-server`，最后 `adb devices` 确认；必要时重开终端。`adb version` 里 `Android Debug Bridge version` 和 `Version 3x.x.x` 两段都记进台架记录。
- 5037 被占用：报 `cannot bind to 127.0.0.1:5037` 或 `failed to connect to '127.0.0.1:5037'`，多半是另一个 adb 或工具占着端口，先找占用进程。server 未运行时 client 会自动拉起它，「第一次命令慢几秒」正常；端口冲突、权限不足才会拉起失败。
- 升级 platform-tools 后，使用旧路径的脚本、IDE、自动化平台都要同步更新；多版本共存时用绝对路径调用，`adb kill-server` 与 `adb start-server` 必须是同一份二进制。

### 2.3 设备状态：从 `adb devices` 读信息

先看状态再决定查什么，常见状态的含义完全不同：

| 状态 | 含义 | 常见原因 | 下一步 |
|---|---|---|---|
| `device` | 已授权、在线可用 | 正常 | 直接执行命令 |
| `offline` | 连接在，但 adbd 不响应 | adbd 崩溃或重启中、USB 不稳定、接口被其他程序占用、虚拟机直通异常 | 重插、换口换线、`adb reconnect`、`adb kill-server` 后重试 |
| `unauthorized` | 设备不信任这台 PC 的密钥 | 未点授权弹窗、key 不匹配、server 用了另一个账户的 key | 看设备授权弹窗/设置，检查密钥，见 2.4 |
| `no permissions` | 系统层没给 USB 访问权限（Linux 常见） | udev 规则缺失、用户不在对应组 | 配置 udev 规则，见 2.6 |
| 空列表 | 一个设备都没枚举到 | 充电线、调试口不对、没供电、驱动缺失、adbd 未运行 | 按 2.9 的清单逐项查 |

`adb devices -l` 比 `adb devices` 多出产品信息和 transport 编号，排障时优先用：

```text
List of devices attached
<serial>               device product:demo model:DemoDevice device:demo transport_id:1
192.0.2.10:5555        device product:demo model:DemoDevice device:demo transport_id:2
```

- 第一列 serial：USB 设备是设备序列号；网络 ADB 是 `IP:端口`；序列号为空或重复时用 transport_id 区分。
- `product` / `model` / `device` 是设备自报信息，厂商可能改成通用值，不能当唯一标识；`transport_id` 是 server 本次运行分配的连接编号，重连后会变，serial 重复时用 `-t <transport_id>` 指定。
- `adb get-state` 只返回状态值；`adb wait-for-device` 等到状态变成 `device` 才返回，但不等系统启动完成。`offline` 与 `unauthorized` 是两回事：前者通信不上，后者授权没通过；设备刚重启时可能短暂 `offline`，先等几秒再判断。
- Android 专属：还会出现 `recovery`、`sideload`、`bootloader` 等状态；嵌入式设备一般只有 `device`、`offline`、`unauthorized`。

### 2.4 授权与 adbkey

- Android 设备：打开 USB 调试后首次连 PC，设备弹 RSA 指纹授权框；勾「始终允许」后记住这台 PC 的公钥。全程不弹窗、直接 unauthorized，通常是弹窗被忽略或密钥不匹配。
- PC 侧默认密钥：`~/.android/adbkey`，Windows 上是 `%USERPROFILE%\.android\adbkey`，公钥是同目录的 `adbkey.pub`；adb server 用这对密钥完成认证，client 不单独持有。
- 授权是「PC 密钥 ↔ 设备授权记录」的对应关系：换 PC、换 Windows 用户、换密钥、设备清数据，任意一边变了都会回到 unauthorized。
- 设备侧（仅 Android，需 root 才能查看）：授权记录一般落在 `/data/misc/adb/adb_keys`；嵌入式设备更可能是出厂预置授权、白名单或厂商工具完成授权，没有界面弹窗是正常现象。某些生态还有厂商密钥目录机制（如 `ADB_VENDOR_KEYS`），是否启用由厂商决定。
- 不要随手删 `adbkey`：删掉以后这台 PC 对所有设备都变成未授权，所有台架都要重新授权。确实要换密钥，先备份 `%USERPROFILE%\.android`，再按流程重新授权。
- 排查顺序：设备端是否真的打开了调试；屏幕上是否有弹窗；重新插拔后是否重新枚举；Windows 上 adb 是否被管理员权限或另一个账户启动过（server 可能用的是那个账户的 key）。嵌入式设备没有 UI 时按设备文档处理，不做未确认的内部解锁。

### 2.5 多设备选择

- `-s <serial>`：最常用，按 serial 选设备；脚本里一律显式带上。serial 必须和 `adb devices -l` 第一列完全一致，网络设备要写全 `IP:端口`。
- `-d`：只选 USB 连接的设备；`-e`：只选模拟器。设备/模拟器多于一个时会报 `adb: more than one device/emulator`，此时还是得用 `-s` 或 `-t`。
- `ANDROID_SERIAL`：环境变量，相当于默认的 `-s`；适合让一批子进程指向同一台设备，同时有 `-s` 时以 `-s` 为准。
- `-t <transport_id>`：按 server 的连接编号选设备，适合 serial 重复或为空的场景；重连后编号会变，不要写死在脚本里。
- 没有 `-s` 且只有一台设备时 adb 会自动选它；台架环境不要依赖这种「默认」。参数位置也要注意：`-s` 放在命令前，放错位置会被当成 shell 的参数。

```powershell
adb devices -l
adb -s <serial> shell "echo OK"
adb -t 1 shell "echo OK"
$env:ANDROID_SERIAL = "<serial>"; adb shell "echo OK"
```

### 2.6 Windows 驱动、数据线、调试口与供电

- 驱动：设备管理器里应出现 ADB 接口类设备；显示未知设备或黄色感叹号，说明驱动没装好。Android 设备可用官方 USB 驱动或厂商驱动；嵌入式板子常用板厂驱动，或用通用 USB 驱动绑定工具处理。
- 数据线：充电线可能没有数据线芯；线太长、太细、接触不良都会掉线。怀疑线材就换一根确认能传数据的短线，别在软件层反复折腾。
- 调试口：板子可能有调试、OTG、充电、主机等多个 USB 口，只有接了 adbd 的那个口能被 PC 看到；有的板子要拨码或跳线切 USB 模式，按硬件文档确认。
- 供电与 Hub/延长线：USB 口供电不足会反复枚举、连接中断，大电流设备用外部电源或带供电的 Hub；Hub 质量差、级联太多、线过长也会枚举不稳定，排障时先直连 PC，正常后再接回台架并复测。
- Linux PC：用 `lsusb` 查厂商/产品 ID；udev 规则放 `/etc/udev/rules.d/`，按厂商 ID 配 `MODE="0666"` 或对应组权限，然后 reload 规则并重新插拔；确认用户在 `plugdev` 等组里。改完规则必须重插才生效。
- 虚拟机与容器：USB 设备要直通给虚拟机（虚拟机 USB 过滤器，WSL 用 usbipd 一类工具）；同一时刻只能一个宿主系统占用，直通后记得释放。快照恢复后 USB 常失效，重新插拔即可。

### 2.7 USB 与 TCP 两种 transport 的差异

- serial 形式：USB 是设备序列号，TCP 是 `IP:端口`（如 `192.0.2.10:5555`）；上层命令完全一样，差别在稳定性、带宽和安全边界。一般优先 USB：带宽和稳定性更好，仅受线材/供电影响；TCP 受网络质量与 IP 变化影响，换 IP 后 serial 就变。
- 两条连接同时存在时 `adb devices -l` 会显示两行，用 `-s` 写清；`adb tcpip <端口>` 依赖设备 adbd 支持，嵌入式是否开放 TCP 调试以厂商文档为准。
- 插拔 USB 不会自动断开 TCP transport；网络 ADB 开着时拔线不等于设备离线，TCP 端口暴露的风险见场景 4。

### 2.8 连不上时的分层判断

按层次查比「一根筋重装」快，先定位到层，再动手：

- 物理层：`adb devices` 空列表 → 先查供电、线材、接口、驱动；设备管理器/`lsusb` 看不到设备时，不要去查授权。
- 传输层：有 serial 但 `offline` → 查 adbd 是否在跑，`adb reconnect`、重插。
- 授权层：`unauthorized` / `no permissions` → 查弹窗、adbkey 与运行账户、udev 规则。
- 命令层：能列出但命令报错 → 先 `adb shell "echo OK"` 确认链路，再查命令本身。

先用已知正常的设备和线做对照，别在物理层不通时重装 platform-tools；每层验证控制在一个观察点，把结果记下来。

### 2.9 首次连接 checklist：一次只改一个变量

1. 电：设备正常上电，USB 供电足够；必要时接外部电源。
2. 线：用确认能传数据的线，直连 PC，不接长延长线和来路不明的 Hub。
3. 口：确认是接 adbd 的调试口，不是充电口或主机口。
4. 设备端：adbd 在运行（串口或登录 shell 里 `ps | grep adbd`；Android 看 USB 调试开关）。
5. 驱动：设备管理器无异常，Windows 能看到 ADB 接口。
6. server：`adb kill-server`、`adb start-server`、`adb devices -l` 走一遍。
7. 授权：状态应为 `device`；`unauthorized` 按 2.4 处理。
8. 版本：`adb version` 与 platform-tools 目录一致，PATH 里只有一份 adb。

- 记录基线：serial、transport_id、线编号、USB 口编号、驱动与 adb 版本，写进台架记录，以后先和基线对比。
- 一次只改一个变量：同时换线、换口、换驱动，成功不知道是谁修好的；能进 `adb shell` 只是第一层，业务是否就绪还要看进程和日志。

交接台架时的最小验证三连，每次跑一遍；三句都通过才算「这台设备在这台 PC 上可用」，任何一句失败按 2.8 分层查，换 PC、换账户、换口后重跑：

```powershell
adb devices -l
adb -s <serial> get-state
adb -s <serial> shell "echo ADB_OK"
```

## 3. 测试场景

**场景 1：新设备 bring-up（从通电到能跑 shell）**

```powershell
adb kill-server
adb start-server
adb devices -l
adb -s <serial> get-state          # 期望 device
adb -s <serial> shell "uname -a"   # 能出结果说明链路通
```

判断：列表为空按 2.9 从电、线、口、驱动顺序查；`unauthorized` 走授权；`offline` 查 adbd 与 USB 稳定性。记录 serial、transport_id 和物理位置，作为回归基线；断电重启后再连一次，确认不是只在当前状态可用。

**场景 2：昨天还好，今天 offline 或反复掉线**

```powershell
adb devices -l
adb kill-server; adb start-server
adb reconnect                        # 先让 server 重新握手一次
# 仍 offline：换数据线、换 USB 口，必要时直连 PC 复测
```

判断：如果设备串口或登录 shell 还能操作，说明设备活着，问题在 adbd 或 USB 侧；如果连枚举都没有（设备管理器、`lsusb` 看不到），先查线、口、供电和驱动。也可能是烧录工具、IDE、另一份 adb 占着接口，先关掉再试。记录「换线后恢复」这类结论，比只写「重新插拔好了」有交接价值。

**场景 3：多人共享台架 / 多设备并行**

```powershell
adb devices -l                     # 先确认现在有几台、serial 分别是什么
adb -s <serial> shell "uname -a"   # 脚本里始终显式 -s
adb -t 1 get-state                 # serial 重复时用 transport_id
```

- 每台设备贴 serial 标签，PC 上维护「serial → 物理位置/负责人」对照表。
- 自动化工具一律显式 `-s` 或设置 `ANDROID_SERIAL`，不要依赖「只有一台」的默认行为；transport_id 是临时编号，靠它选设备时每次执行前重新读取。
- 不要在别人跑任务时 `adb kill-server`：server 是共享的，一杀所有连接都断。

**场景 4：网络 ADB 与 USB 的取舍（仅实验室）**

```powershell
adb -s <serial> tcpip 5555                  # 让 adbd 监听 TCP，是否支持看设备
adb connect 192.0.2.10:5555
adb devices -l                              # 出现 192.0.2.10:5555 device
adb -s 192.0.2.10:5555 shell "uname -a"
adb disconnect 192.0.2.10:5555              # 用完断开
adb -s <serial> usb                         # 切回 USB（设备支持时）
```

- 适合设备装在封闭结构或高处、只有网口、需要移动测试的场景；只在隔离实验室网段使用，IP 用文档保留地址占位。
- 连接后 serial 变成 `192.0.2.10:5555`，后续命令都要用它；5555 只是习惯端口，实际以设备配置为准。
- 风险：网络抖动导致超时；IP 变化后连错设备；adbd 端口暴露在局域网，持有授权密钥的人都能操作；不要在办公网、公共 Wi-Fi、生产环境开启。
- 取舍：稳定性和带宽优先选 USB，只是为了布置灵活才用网络 ADB；用完断开，不要把「默认开着网络 ADB」的设备交出去。

**场景 5：unauthorized 排查（Android 无弹窗 / 嵌入式预授权）**

- Android：看设备屏幕是否有授权弹窗；必要时撤销 USB 调试授权后重新插拔。
- Windows 重点：确认 adb 没有被管理员权限或其他账户启动过，否则 server 用的密钥不是当前用户的。授权是密钥层的问题，换 USB 口通常没用；先备份 `%USERPROFILE%\.android`，再按设备/官方文档处理，不要直接删密钥。
- 嵌入式设备换固件、清数据后重新出现 unauthorized，先确认设备端授权记录是否被清，再走厂商授权流程；不做未确认的内部解锁操作。

## 4. 速查表

| 目的 | 命令 | 说明 |
|---|---|---|
| 看版本 | `adb version` | 只反映 PC 端 client 版本 |
| 重启 server | `adb kill-server`；`adb start-server` | 切版本、清状态 |
| 看设备列表 | `adb devices -l` | serial、state、product、model、transport_id |
| 看状态值 | `adb -s <serial> get-state` | device / offline / unknown |
| 等设备就绪 | `adb -s <serial> wait-for-device` | 到 device 状态即返回，不等系统启动完成 |
| 选设备 | `adb -s <serial>`；`-t <transport_id>`；`-d`；`-e` | 脚本一律显式 `-s` |
| 默认设备 | `ANDROID_SERIAL=<serial>` | 环境变量，`-s` 优先 |
| TCP 连接 | `adb connect 192.0.2.10:5555`；`adb disconnect ...` | 仅实验室使用 |
| 看 adb 路径 | `where.exe adb`（Windows）／`which -a adb`（Linux） | 排查旧版本混用 |
| 重连设备 | `adb reconnect` | offline 时先试，不行再插拔 |
| 连通性自检 | `adb -s <serial> shell "echo ADB_OK"` | 比只看 devices 更进一步 |
| 查看 5037 占用 | Windows：`netstat -ano \| findstr 5037`；Linux：`ss -lntp \| grep 5037` | server 起不来时查 |

## 5. 坑与注意

- 混用旧 adb：版本不一致、命令行为异常，先查 `where.exe adb`，只保留一份并统一工具链。
- 把设备当坏：先区分 `offline`、`unauthorized` 和空列表；`offline` 常是 adbd 或 USB 侧问题，重烧或重启设备前先换线换口。
- 删 `adbkey` 的代价：所有设备都要重新授权，共享台架先备份、先沟通；授权弹窗在设备屏幕上而不是 PC 上，嵌入式没有屏时要查串口或设备文档。
- 多设备不写 `-s`：最容易把命令发到错误设备，尤其是重启、清数据、推送 helper 这类操作。
- 共享 PC 上 `adb kill-server`：会打断别人的任务，先确认没人在跑。
- 网络 ADB 暴露端口：仅限实验室隔离网段，不用时关闭；不要在办公网或生产环境开启。
- 虚拟机直通与快照：直通异常时先回宿主系统验证设备本身正常；快照恢复后重新插拔 USB。
- 不要同时开手机助手、投屏、烧录工具等会接管 adb/USB 的软件；它们抢接口时的现象和驱动问题很像。

## 6. 自测题（5 题）

1. adb client 会直接连 adbd 吗？答：不会。client 通过本地 TCP 5037 找 server，server 再经 USB/TCP transport 连设备 adbd；USB/TCP 只是 transport。
2. `offline` 和 `unauthorized` 分别先查什么？答：offline 查 adbd 与 USB 稳定性，先重插、换线换口、重启 server；unauthorized 查授权弹窗与密钥，确认 server 用的是哪个账户的 key。
3. 为什么不能随手删 `~/.android/adbkey`？答：它是这台 PC 的身份，删了所有设备都要重新授权，共享台架上会影响所有人。
4. `-s`、`ANDROID_SERIAL`、`-t` 的差别？答：`-s` 按 serial 选；`ANDROID_SERIAL` 是默认设备的环境变量，`-s` 优先；`-t` 按 transport_id 选，适合 serial 重复，但重连后编号会变。
5. 网络 ADB 适合什么场景、风险是什么？答：仅实验室里不便接线或需要远程布置时用；风险是网络抖动、IP 变化、端口暴露导致误操作或被未授权访问，用完应断开。
