# ADB 故障排查：从「设备不出现」到「端口连不上」

> 更新：2026-12-08 ｜ 标签：ADB, 故障排查, USB, 5037, Windows, 多设备 ｜ 适用：Windows + platform-tools；设备为嵌入式 Linux（Android 专属处单独标注）

## 1. 这一篇讲什么

ADB 只有一条链路：**PC 上的 adb client → 本机 adb server（127.0.0.1:5037）→ 设备端 adbd**。链路中任何一段出问题，表现出来的都是「命令失败」，但修的地方完全不同。上一篇讲命令，这一篇讲**怎么按层定位、每层用什么最小命令验证、修不了时留下什么证据**。

读者会得到：

- 固定的六层排障顺序（物理 → 可见性 → server/版本 → 授权 → shell → 文件/端口），以及为什么不要跳层；
- `device` / `offline` / `unauthorized` / `no permissions` / 空列表五种状态的检查和修复；
- 九类高频报错（版本不匹配、daemon 连不上、5037 被占、多设备、`closed`、推送权限、forward、pull、网络 ADB）的定位路径；
- Windows 专节：驱动、调试口、PowerShell 引号与二进制重定向、多个 `adb.exe`、带空格路径；
- TBOX/记录仪与屏类自动化平台的差异、「不要做」清单和证据保存方法。

约定：设备相关命令统一写成 `adb -s <serial> ...`；`adb devices`、`adb version`、`adb connect` 是 server 级命令，没有 `-s` 可带，属正常。仅 Android 才有的行为会单独标注。

## 2. 核心内容

### 2.1 排障顺序：六层，一次只改一件事

原则有三个：**从物理到逻辑、从本机到设备、先读状态再改配置**。每次只换一个变量（线、口、server 状态、设备），并把每一步输出记下来，否则最后说不清是哪一步修好的。

| 层 | 先问什么 | 最小验证 | 通过标准 |
|---|---|---|---|
| 0 物理/USB/供电 | 设备上电了吗？插的是调试 USB 口吗？线能传数据吗？ | 设备管理器 / `Get-PnpDevice`；换线换口 | 系统能枚举到 ADB 接口 |
| 1 设备可见性 | `adb devices -l` 有序列号和状态吗？ | `adb devices -l` | 出现 `device` |
| 2 server 与版本 | 5037 被别的 adb 占了吗？client 版本是哪份？ | `adb version`、查 5037 占用 | server 正常启动且版本一致 |
| 3 授权 | 设备是否等待授权？key 是否匹配？ | 设备端弹窗/授权文件 | 状态变为 `device` |
| 4 shell | 能进设备 shell 吗？ | `adb -s <serial> shell echo ok` | 输出 `ok` |
| 5 文件/端口 | push/pull、forward/reverse 通吗？ | 小文件 + 空闲端口 | 往返成功且数据完整 |

六层的最小验证命令，按顺序执行并保存输出：

```powershell
adb devices -l
adb version
where.exe adb
adb -s <serial> shell "echo ADB_OK"
adb -s <serial> forward --list
```

**关键判据：第 4 层 shell 通了，才说明「ADB 链路本身」基本健康。** 第 5 层失败通常不是 USB 的问题，而是目标路径不可写、文件不存在、PC 端口被占、helper 没起来，不要再回头换线。

### 2.2 状态表：`adb devices` 看到什么，下一步查什么

| 状态 | 含义 | 先查什么 | 常见修复 |
|---|---|---|---|
| `device` | 已授权且可用 | 直接验证 shell；失败就进入第 4/5 层 | 一般无需修 |
| `offline` | transport 在，但通信不通 | 设备是否重启中/adbd 异常/USB 不稳 | 重插线换口 → `adb reconnect` → 重启设备 adbd 或整机 |
| `unauthorized` | 设备拒绝本机 key | Android 授权弹窗是否确认；PC 的 `adbkey` 归属 | 确认弹窗；仅 Android 可撤销授权后重连；嵌入式 Linux 需把 PC 公钥加入设备端授权文件（路径以设备为准） |
| `no permissions` | 系统识别到 USB 但当前用户无权限 | 主机侧权限/驱动。Linux 主机多为 udev 规则问题；Windows 上更常见的是驱动或接口选错 | Linux：配置 udev；Windows：装对 ADB 驱动、确认不是普通 USB 复合接口 |
| 空列表 | 完全没看到 transport | 供电、线、调试口、驱动；server 是否在跑 | 依次排查，别急着 kill-server |
| `????????????` | 有设备但读不到信息 | 同 `no permissions` | 同上，优先看驱动 |

补充：

- `offline` 不等于设备坏了。设备刚上电、系统还在启动、adbd 被重启，都会短暂 `offline`；等 10–30 秒再 `adb devices`，必要时 `adb reconnect`。
- `unauthorized` 时 `adb shell` 一定失败，先解决授权，后面所有命令才有意义。
- 空列表且设备管理器里是「未知设备/黄色感叹号」→ 驱动层；设备管理器正常但列表为空 → server/线/口/其他进程独占。

### 2.3 九类典型故障

**1）`adb server version (<server>) doesn't match this client (<client>); killing...`**

同一台 PC 上有两份以上 platform-tools（IDE 自带的、独立下载的、别的工具内置的）在争 5037，版本低的一方会被高版本 server 杀掉重来。先 `where.exe adb` 看所有路径，再 `adb version` 看实际执行的是哪份，统一 PATH 顺序或写死一份全路径；不要同时开两个工具的 adb。

**2）`cannot connect to daemon` / `failed to start daemon`**

先看 5037 是否被占、是否被安全软件拦，再 `adb start-server`。Windows 上查监听进程：`Get-NetTCPConnection -LocalPort 5037 -State Listen | Select-Object OwningProcess`，再用 `Get-Process -Id <pid>` 看是谁。确认是自己的残留进程再结束；别人 IDE/CI 的 adb 不要杀。

**3）5037 被占用**

5037 是**本机全局端口**，不是某个设备专用。同一台测试 PC 上多个自动化进程、多个 SDK、其他手机助手都可能来抢。隔离方案：为 CI 单独设 `$env:ANDROID_ADB_SERVER_PORT="5038"`，但**所有 adb client 和工具都必须用同一端口**，否则互相看不到 server，反而更难查。

**4）多设备 / `more than one device/emulator`**

`adb devices -l` 按序列号认设备，脚本里一律 `adb -s <serial>`，或设 `ANDROID_SERIAL=<serial>` 环境变量。`-d` 只在「本机确实只有一台 USB 设备」时用，共用台架上用 `-d` 等于抢设备。transport_id 也可用 `-t <transport_id>` 临时指定，但重启后可能变，不建议写死。

**5）`error: closed` / `protocol fault (couldn't read status)`**

常见于 USB 线材/接触不良、hub 供电不足、设备端 adbd 重启、旧 adbd 与 client 版本差距大、长命令输出被截断。处理顺序：换线换直连口 → `adb reconnect` → 缩小命令（先 `shell echo ok`，再逐步加长）→ 检查设备是否在重启。脚本里对长任务加超时和重试，不要无限等。

**6）`remote couldn't create file: Permission denied`**

推不进去先分三种：目标目录不存在、目录不可写、文件系统只读。用 `adb -s <serial> shell ls -ld /data/local/tmp` 看权限，`adb -s <serial> shell df -h` 看是否只读/满；优先用 `/data/local/tmp` 这类可写临时目录。`adb remount` 属于 Android 测试机操作（仅 Android），生产设备不要动。

**7）`adb forward failed` / 本地端口被占**

报错形如 `cannot bind listener: cannot bind to 127.0.0.1:<port>`。先 `adb forward --list` 看有没有上次残留，再查 PC 端口：`Get-NetTCPConnection -LocalPort <port>`。修复：移除自己的那条转发（`adb -s <serial> forward --remove tcp:<port>`），或换端口；需要自动分配时可用 `adb -s <serial> forward tcp:0 tcp:<dev_port>`，adb 会返回实际分配的端口。共享环境不要 `--remove-all`。

**8）`adb pull` 文件不存在 / 拉回来不完整**

先在设备侧确认：`adb -s <serial> shell ls -l <path>`。注意通配符展开、相对路径、`/data` 与 `/sdcard` 的映射，以及设备上 `stat` 命令不一定存在。文件可能还在写入，先让 helper 落盘关文件再拉；大文件用 pull（不经过文本管道），拉完比对大小与 `ls -l`，必要时校验哈希。`pull` 返回非 0 要当失败处理，不能只看文件出现了。

**9）网络 ADB 连不上**

按「设备在不在同一网络 → 设备端口有没有监听 → PC 能不能到」查：`ping 192.0.2.10`、`Test-NetConnection -ComputerName 192.0.2.10 -Port 5555`；设备侧确认地址和监听（Android 用 `adb -s <serial> tcpip 5555` 切到网络模式，仅 Android；嵌入式 Linux 以设备启动脚本为准）。IP 变了先 `adb disconnect` 旧地址再连新地址；跨网段/VLAN/防火墙都可能挡。网络 ADB 只在隔离实验室用，用完 `adb usb` 或关掉监听。

### 2.4 Windows 专节

- **驱动**：设备管理器里要有 ADB 接口，而不是「未知设备」或只有串口。复合设备可能同时出现多个接口，选 ADB 那个；装厂商提供的驱动，别用来路不明的驱动包。
- **调试口**：有些设备只有一个 USB 口的同时承担充电与调试，有些有独立调试口。插错口会表现为「能充电、不枚举」；同时避开无源 hub 和劣质延长线。
- **引号**：设备端重定向要放进双引号里，让 `>` 在设备上执行：`adb -s <serial> shell "ls -l /data/local/tmp > /data/local/tmp/list.txt"`。PowerShell 里用单引号保护 `$`：`adb -s <serial> shell 'echo $PATH'`。
- **二进制重定向**：`adb exec-out ... > file` 在 PowerShell 里可能被文本编码改写，截图/压缩包/抓包会坏。稳妥做法是让设备先写文件再 `pull`，或用 `cmd /c` 让 cmd 负责重定向。
- **多份 adb.exe**：`where.exe adb` 全部列出；PATH 顺序决定版本；带空格的路径用调用运算符：`& "C:\Program Files\platform-tools\adb.exe" version`。
- **编码**：控制台代码页影响可读性，不影响协议；不要依赖本机语言设置去解析设备输出。

### 2.5 TBOX/记录仪 vs 屏类自动化平台

| 维度 | TBOX / 记录仪 | 屏类自动化测试平台 |
|---|---|---|
| 主要用法 | `adb shell`、看进程/存储/日志、`dmesg`、拉 `/var/log` | push helper → 常驻 shell 启动 → `forward` → PC 连端口 → `pull` 结果 |
| 高频故障 | USB/供电、调试口、adbd 未起、日志目录权限、只读文件系统 | 5037 被同机多进程抢、forward 残留、端口占用、helper 没起来、pull 时序 |
| 排查重点 | 先把 shell 和日志通路打通；必要时用串口旁路确认系统在跑 | 先确认平台生命周期：起停顺序、清理是否彻底 |
| 少做的事 | 少用 forward/reverse；别在设备上乱装东西 | 别用固定端口硬编码、别 `--remove-all`、别共享 serial |

平台侧故障经常不是「USB 坏了」，而是**生命周期没管好**：上一次 helper 没停、forward 没删、结果文件没写完就拉。TBOX 侧则更靠物理层和 shell 层，ADB 不通时串口/网络仍然是可用旁路。

### 2.6 证据：故障时保存什么

至少留这四样，排障交接时最有用：

- `adb devices -l` 与 `adb version`（含 `where.exe adb`，证明用的是哪份 client）；
- 失败命令的完整输出（stdout + stderr）和返回码；
- 相关状态：`adb forward --list`、5037 占用进程、设备管理器截图（脱敏后）；
- 设备侧最小 shell 验证结果（`echo ok`、`uname -a`、`df -h`）。

需要更细的 client/server 日志时，可在当前 PowerShell 会话临时设 `$env:ADB_TRACE="all"`，重跑一次命令并重定向到文件，排查完关掉会话。日志里可能含序列号和路径，**对外提交前必须脱敏**。

### 2.7 不要做

- **不要随手 `adb kill-server`**：同机其他会话、IDE、自动化会全部断开，还可能让 CI 误判；先查状态和占用，确实需要重启再 `adb start-server`。
- **不要删 `~/.android/adbkey`**：所有设备都要重新授权；在共用 PC 上还会影响别人。只在自己可控的机器、确认能重新授权时处理。
- **不要连无授权的生产/客户设备**：只连自己负责、已获授权的测试设备。
- **不要用 `-d` 抢共用台架**：多人/多进程环境一律 `-s <serial>`，交接时说明占用窗口。
- **不要 `adb forward --remove-all`、不要结束他人的 adb.exe**：先 `--list`、先确认 PID 归属。
- **不要在生产设备上 root/remount/删数据**：`adb root`、`adb remount`、清系统分区仅限测试机，且操作前记录原状态。
- **不要把原始日志、序列号、IP 贴进公共仓库或外部群**：贴之前先替换占位。

## 3. 测试场景

**场景 1：新台架首次接入（按六层冒烟）**

目标：确认台架 ADB 基线可用，并留下基线证据。步骤：设备管理器确认 ADB 接口 → `adb devices -l` 记下状态 → `adb version` → `adb -s <serial> shell echo ok` → push 一个小文本到 `/data/local/tmp` 再 pull 回来 → `adb forward --list` 确认无残留。判据：五步全部通过，且 pull 回内容与推送一致；任一步失败按第 2.1 节对应层定位，不要直接跳去重装 platform-tools。

**场景 2：设备列表突然变成空的**

目标：区分是物理层还是 server 层。步骤：先看设备管理器是否有 ADB 接口 → 有则 `adb devices -l` 重试一次 → 仍空则 `where.exe adb`、`adb version`、查 5037 占用 → 换线换口复测。判据：若设备管理器也没有接口，定位在物理/驱动；若接口在但列表空，重点查 server、其他 adb 进程、USB 口；记录每一步输出。

**场景 3：多设备台架并行测试**

目标：验证脚本不会连错设备。步骤：插两台设备，`adb devices -l` 记录两个 serial → 故意不带 `-s` 执行 `adb shell`，确认得到 `more than one device` 的明确报错 → 改脚本用 `-s` 或 `ANDROID_SERIAL`，分别执行 `shell echo ok`。判据：每台设备只收到发给自己的命令；脚本在无 `-s` 时能清晰报错而不是猜设备。

**场景 4：forward 端口冲突**

目标：验证平台遇到端口占用时能定位并恢复。步骤：先手工占用一个本地端口 → 对该端口做 `adb -s <serial> forward tcp:<port> tcp:<dev_port>`，确认失败信息 → 查 `adb forward --list` 和占用进程 → 换一个空闲端口重建 → 用 `tcp:0` 试自动分配 → 测试结束删除自己的转发。判据：能说清是「PC 端口被占」还是「forward 残留」；清理后 `--list` 里没有自己的条目。

**场景 5：隔离实验室里的网络 ADB**

目标：验证网络链路与失效恢复。步骤：USB 连接下切网络模式（Android 用 `tcpip <port>`，仅 Android）→ `adb connect 192.0.2.10:5555` → `adb devices -l` 确认 → 用 `Test-NetConnection` 验证端口可达 → 模拟改 IP/断网，确认旧条目清理与重连方法 → 用完恢复 USB 模式或关闭监听。判据：能解释「能 ping 通但 adb 连不上」的常见原因（端口没监听、网段/防火墙、IP 变了）；网络 ADB 用完必须关闭。

## 4. 速查表

| 现象 | 先执行 | 说明 |
|---|---|---|
| 看状态 | `adb devices -l` | 序列号 + 状态 + product/transport_id |
| 设备列表为空 | 设备管理器 → `adb version` → 查 5037 | 按物理 → server 顺序 |
| `unauthorized` | 看设备弹窗、确认 key 归属 | 授权前所有命令无效 |
| `offline` | `adb reconnect` | 不行再重插/重启 adbd |
| `no permissions` | Linux 查 udev；Windows 查驱动 | 主机侧问题 |
| 多设备 | `adb -s <serial>` / `ANDROID_SERIAL` | 不用 `-d` 抢设备 |
| server/版本异常 | `adb version`、`where.exe adb` | 统一 platform-tools |
| 5037 被占 | `Get-NetTCPConnection -LocalPort 5037 -State Listen` | 看 PID 归属再处理 |
| 设备端口通路 | `adb -s <serial> shell echo ok` | ADB 链路健康判据 |
| 推送权限 | `adb -s <serial> shell ls -ld /data/local/tmp` | 目录/权限/只读 |
| 转发残留 | `adb -s <serial> forward --list` | 只删自己的条目 |
| 本地端口占用 | `Get-NetTCPConnection -LocalPort <port>` | 换端口或 `tcp:0` |
| 拉文件核对 | 设备 `ls -l` + 本地大小/哈希 | pull 返回非 0 即失败 |
| 网络 ADB | `ping`、`Test-NetConnection ... -Port 5555` | 端口/网段/防火墙/IP 变化 |
| 留证据 | `adb devices -l`、`adb version`、失败输出 | 对外脱敏 |

## 5. 坑与注意

- **USB 线不等于数据线**：能充电不能传数据的线很常见；换线是最便宜的一步，别先怀疑设备。
- **hub 与供电**：无源 hub、延长线、前置面板 USB 口都可能导致 `offline`/掉线；调试优先直连主板后置口。
- **设备重启期间不要下结论**：上电后 10–30 秒内 `offline` 或空列表正常，等系统起来再看。
- **`adb devices` 是 transport 列表**：嵌入式 Linux 设备也会出现，不要用「是不是 Android」来判断能不能用 ADB。
- **不要跨层动手**：shell 没通就去改 forward、pull，只会增加变量；按 2.1 顺序来。
- **5037 是全局的**：改端口（`ANDROID_ADB_SERVER_PORT`）只适合完全隔离的 CI；同一工具链必须统一。
- **forward 是会话级资源**：异常退出最容易留残留；脚本里用 finally/上下文管理器清理。
- **pull 的通配符和目录语义**：在设备端展开还是本机展开要分清；大文件先落盘、后拉取、再校验。
- **PowerShell 重定向会改二进制**：截图、压缩包、pcap 不要用 `>`，用设备端落盘 + pull。
- **Android 与嵌入式 Linux 命令不同**：`logcat`/`pm`/`am`/`input`/`tcpip` 是 Android 专属，嵌入式设备先 `uname -a` 和 `which` 确认。
- **原始日志永远先脱敏**：序列号、IP/MAC、内部路径、账号信息在公开仓库里一律替换为占位。

## 6. 自测题（5 题，附简短答案）

1. **`adb devices` 空列表，但设备管理器里能看到黄色感叹号，先修哪一层？**
   物理/驱动层：先解决设备枚举，而不是 server 或授权；枚举正常后再看 `adb devices` 状态。

2. **设备显示 `unauthorized`，执行 `adb shell` 会怎样？应该先做什么？**
   会失败（设备拒绝连接）。先确认设备授权弹窗/授权文件，让状态变成 `device`，再执行 shell/文件/端口操作。

3. **`adb server version doesn't match this client` 的根因和修复思路？**
   本机存在多份不同版本的 platform-tools 在抢 5037。`where.exe adb` 找出全部，统一成一份并调整 PATH，避免同时运行多个带 adb 的工具。

4. **平台报 `cannot bind listener: cannot bind to 127.0.0.1:<port>`，怎么定位？**
   本地端口被占或 forward 残留：`adb forward --list` 查残留，`Get-NetTCPConnection -LocalPort <port>` 查占用进程；删自己的转发或换端口（可用 `tcp:0` 自动分配）。

5. **为什么不能把 `adb kill-server` 当排障第一步？**
   它影响本机所有 adb 会话（其他人、IDE、CI），会扩大故障面；应先读状态、查占用，确认必要且自己独占时再重启 server。
