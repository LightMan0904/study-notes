# 内核、启动与设备（Linux 测试笔记）

> 更新：2026-12-08 ｜ 标签：Linux, 内核, 启动链路, dmesg, 设备树, 模块, 时间同步 ｜ 适用：AArch64 嵌入式 Linux（5.10）

## 1. 这一篇讲什么

- 读者背景：商用车上测 Linux 设备（记录仪/中控类，AArch64、内核 5.10），命令集可能是 BusyBox，根文件系统可能只读。
- 要回答：设备「是什么」（内核/架构/启动参数）、「怎么起来的」、驱动和设备「在不在」、「时间对不对」；覆盖 `uname` 与身份文件、启动链路与串口日志、`dmesg`、内核模块、`/proc` 与 `/sys` 只读观测、AArch64 架构、时间同步。
- 不在本篇：进程/信号/资源（05 篇）、分区升级流程（只给判据）、网络抓包。原则：rootfs 可能只读，本篇以**只读观测**为主；写 `/sys`、改 RTC、清 dmesg 都会改变状态，单独加警告。
- 约定：示例用 `app` / `app.log` / `192.0.2.x`；串口日志只给格式示意，**不贴真实日志、型号、序列号、MAC**。

## 2. 核心内容

### 2.1 身份信息：uname 与相关文件

**作用**：拿到设备先记一组基线，后续对比升级前后、正常机与故障机都靠它。

| 命令/文件 | 作用 | 备注 |
| --- | --- | --- |
| `uname -a` | 内核名/主机名/版本/构建信息/架构 | 都支持，输出长度不同 |
| `uname -r` / `uname -m` | 内核版本 / 机器架构（`aarch64`） | 与模块目录直接对应 |
| `cat /proc/version` | 内核版本 + 编译器 + 构建时间 | procfs，几乎都有 |
| `cat /etc/os-release` | 发行版 `PRETTY_NAME`/`ID`/`VERSION_ID` | Buildroot 可能没有 |
| `cat /proc/cmdline` | 内核实际收到的启动参数 | 判断 `root=`、`ro`、`console=` |
| `nproc` | 可用 CPU 核数（受 affinity/cgroup 限制） | 缺失用 `grep -c ^processor /proc/cpuinfo` |
| `getconf LONG_BIT` | 用户态位宽 32/64 | 若支持，BusyBox 可能裁剪 |

```bash
uname -a
# Linux host 5.10.110 #1 SMP PREEMPT ... aarch64 GNU/Linux      ← 格式示意
cat /proc/cmdline
# console=ttyS0,115200 root=/dev/mmcblk0p2 ro rootwait quiet   ← 格式示意
nproc; getconf LONG_BIT                                        # 若支持
```

- **测试场景**：设备基线记录；升级前后对比内核版本和启动参数；应用跑不起来先确认架构。
- **注意/坑**：`uname -m=aarch64` 不代表用户态是 64 位，要结合 `getconf LONG_BIT`；`/proc/cmdline` 是内核实际收到的参数，不一定等于 U-Boot 环境变量；`/etc/os-release` 常是构建系统写的通用值，不能判断硬件平台；主机名可能整批相同，**不能当设备唯一标识**。

### 2.2 启动链路与串口日志

**作用**：知道每段日志由谁打印，才能把「起不来」定界到某个阶段。

```text
上电/复位 → SoC BootROM（厂商固化）→ SPL/一级引导（部分 SoC）→ U-Boot（DRAM、bootargs、kernel+dtb）
  → 内核初始化内存/驱动，挂 initramfs 或直接挂 rootfs
  → initramfs 的 /init（可选：等存储、选 A/B 分区）→ switch_root
  → 真实 rootfs 的 /sbin/init：systemd / SysV init / BusyBox init → 启动脚本、服务、应用
```

- 同一路串口依次输出这几段：U-Boot 是裸机输出（无 `[ 时间戳]`），内核有 `[ 0.000000]` 单调时间前缀，init 之后是用户态服务日志。串口参数常见 115200 8N1，抓日志优先存**原始文本**。
- 看日志顺序：先看最后一行卡在哪（`=>` = 没进内核；内核停住 = 内核/驱动/根挂载；init 后停 = 启动脚本）→ 再从头找**第一处错误**（`## Error`、`Waiting for root device`、`Unable to mount root fs`、`No init found`、`Kernel panic`、`segfault`）→ 记时间线。

> ⚠️ 危险：进 U-Boot 后敲 `setenv`/`saveenv`/`erase`/`mmc write` 可能改引导配置或覆盖分区，让设备彻底起不来；测试阶段只做 `printenv`、`help` 等只读操作。重启/断电同样危险：先 `sync`，能正常关机就 `poweroff`；`reboot -f` 和直接拔电等同硬复位，可能丢日志、损坏可写分区。

- **测试场景**：开机失败定界、升级后首次启动验证、异常复位后还原现场。
- **注意/坑**：串口日志要存完整文本，截图会丢时间戳；只看最后一行不够，第一处错误才是根因线索。

### 2.3 dmesg：内核日志

**作用**：读内核环形缓冲区，驱动加载、设备枚举、文件系统错误、oops/panic 都在这里。缓冲区有限（常见 64 KiB），开机久了早期日志被覆盖，现场要尽快导出。

| 选项 | 作用 | 兼容性 |
| --- | --- | --- |
| `dmesg` | 输出缓冲区全部内容 | BusyBox 支持 |
| `dmesg -T` | 人类可读的墙钟时间 | util-linux；BusyBox 不支持 |
| `dmesg -w` | 跟随新日志（类似 tail -f） | util-linux；BusyBox 无 |
| `dmesg -l err,warn` | 按日志级别过滤 | 新版 util-linux；旧版可能没有 |
| `dmesg \| tail -n 50` | 看最近日志 | 都支持，BusyBox 最实用 |
| `dmesg -c` | 输出并**清空**缓冲区 | 危险，见下 |

```bash
dmesg | tail -n 50                    # 最近的日志
dmesg | head -n 50                    # 最早还能看到的那段
dmesg -T | tail -n 30                 # util-linux：带墙钟时间
dmesg | grep -iE 'usb|mmc|eth|wlan'   # 设备枚举
dmesg | grep -iE 'oops|panic|BUG:|hung task|out of memory|error'
```

- 关键字：`Internal error: Oops` / `Kernel panic`（内核异常/panic）、`Call trace` / `PC is at`（调用栈/出错地址）、`hung task` / `soft lockup`（D 状态/软锁死）、`Out of memory: Killed process`（OOM）、`mmc0: error -110`（存储超时）、`error -71`（USB 枚举失败）、`EXT4-fs error`（文件系统/掉电/坏块）。

> ⚠️ 危险：`dmesg -c`、`dmesg --clear`、往 `/dev/kmsg` 写内容会清空或污染内核日志，直接毁掉现场证据。排查期间**只读不写**；需要「干净的开机日志」就先导出再重启重新抓。`/proc/kmsg` 是消费式读取，读走就没了且同时只允许一个读者，别和 `dmesg` 抢。

- **测试场景**：USB/SD 不识别先看枚举、驱动 probe 失败、异常重启后查 oops/panic、确认是否被 OOM killer 杀。
- **注意/坑**：`-T` 时间用当前系统时间反推，RTC/时区不准时显示就是错的；缓冲区会覆盖；`quiet` 或 printk 级别调高时串口看不到但缓冲区可能有——**串口没看到不代表没发生**。不确定的选项以设备上 `cmd --help` 为准。

### 2.4 内核模块：lsmod / modprobe / insmod / rmmod / modinfo

**作用**：确认驱动模块有没有加载、能不能手动加载、为什么版本不匹配。

| 命令 | 作用 | 备注 |
| --- | --- | --- |
| `lsmod` | 已加载模块、大小、被谁引用 | 即 `/proc/modules` 的可读版 |
| `modprobe <name>` | 按模块名加载，自动处理依赖 | 依赖 `/lib/modules/$(uname -r)/` 完整 |
| `modprobe -r <name>` / `rmmod <name>` | 卸载模块 | 有引用或内核内置会失败 |
| `insmod <path.ko>` | 直接加载指定 .ko | 不处理依赖，要写全路径 |
| `modinfo <name>` | 路径、依赖、vermagic、参数 | 有的系统没有 |

```bash
uname -r; lsmod
ls /lib/modules/$(uname -r)/          # 目录必须与运行内核一致
modprobe -v usb_storage               # -v 打印实际动作
insmod /lib/modules/$(uname -r)/kernel/drivers/xxx/xxx.ko debug=1
rmmod xxx                             # 先确认引用计数为 0
```

**版本匹配**：`.ko` 的 vermagic 必须与运行内核版本、关键配置一致，否则报 `version magic '...' should be '...'` 或 `invalid module format`；升级内核后 `/lib/modules` 没跟着换，外部模块全部加载失败。

> ⚠️ 危险：`rmmod`/`modprobe -r` 卸载正在使用的驱动（存储、网络、显示、CAN）可能立刻卡死、丢数据或黑屏；车载上卸载电源/看门狗相关模块可能直接复位。只在引用计数为 0 且清楚后果时操作。

- **测试场景**：设备节点不存在时确认驱动是否加载、手动 `modprobe` 验证可用、对比正常机与故障机 `lsmod`、升级后验证模块版本。
- **注意/坑**：`insmod` 不解决依赖，容易报 `Unknown symbol`；`modprobe` 找不到模块先查模块目录是否存在、`modules.dep` 是否生成；只读 rootfs 不阻止加载模块（模块读入内存），但需要写缓存/配置的步骤会失败。

### 2.5 /proc 与 /sys：只读观测优先

**作用**：不装工具也能看 CPU、设备树、网卡、块设备、LED、温度。**原则先读不写**：它们是内存文件系统，rootfs 只读不影响它们，写 `/sys` 等于直接改驱动/硬件状态。

| 路径 | 能看什么 |
| --- | --- |
| `/proc/cpuinfo`、`/proc/meminfo` | 每核信息（AArch64 有 `CPU implementer`/`architecture`/`variant`/`part`）、内存明细 |
| `/proc/device-tree/`（或 `/sys/firmware/devicetree/base`） | 设备树：`model`、`compatible`、`chosen/bootargs`、外设节点 |
| `/proc/devices` / `/proc/interrupts` | 已注册设备主设备号 / 每核中断计数 |
| `/sys/class/net/` | 网卡 `operstate`、`speed`、`address`（真实 MAC，别外传） |
| `/sys/class/block/` | 块设备 `size`（512B 扇区）、`ro`（只读标志）、`removable` |
| `/sys/class/leds/` | LED 的 `brightness`、`max_brightness`、`trigger` |
| `/sys/class/thermal/thermal_zone*/temp` | 温度（常见毫摄氏度，以驱动为准） |

```bash
cat /proc/device-tree/model; echo
tr '\0' '\n' < /proc/device-tree/compatible
cat /sys/class/net/eth0/operstate                  # up / down
cat /sys/class/block/mmcblk0p2/ro                  # 1 = 只读
cat /sys/class/thermal/thermal_zone0/temp 2>/dev/null
```

> ⚠️ 危险：写 `/sys`（改 LED 的 `brightness`、`trigger`，写复位/调压/GPIO 节点等）会**立刻改变硬件状态**，车载上可能影响背光、指示灯语义、供电甚至触发保护；点灯/复位类操作必须有硬件文档和可恢复方案，不在生产/在用设备上试。本篇只给读操作。

- **测试场景**：确认网卡链路（`operstate`/`speed`）、分区是否只读（`ro=1`）、设备树里有没有目标外设、温度降频佐证、USB/SD 识别查 `/sys/class/block` 与 `/sys/bus/usb/devices`。
- **注意/坑**：很多文件需 root；`/proc/device-tree` 不存在时用 `/sys/firmware/devicetree/base`；thermal 单位不统一；只读 rootfs 与 `/sys` 可写无关，别把「能写」当成「可以写」。

### 2.6 AArch64：架构与二进制

**作用**：确认二进制能不能跑、`Exec format error` 从哪来、动态库缺不缺。

| 命令 | 作用 | 备注 |
| --- | --- | --- |
| `uname -m` | `aarch64`（ARM 64 位） | 只代表内核架构 |
| `file <bin>` | 架构、位数、是否动态链接、解释器 | 可能没装，BusyBox 无 |
| `readelf -h <bin>` | ELF 头 Machine/Class | binutils，可能没装 |
| `ldd <bin>` | 动态库依赖 | 若支持；会触发加载器执行 |

```bash
file /data/app/app
# ELF 64-bit LSB executable, ARM aarch64, dynamically linked,
# interpreter /lib/ld-linux-aarch64.so.1        ← 格式示意
./app
# -sh: ./app: not found          ← 常见于动态链接器缺失
# -sh: ./app: Exec format error  ← 架构不对
```

- `aarch64` = ARMv8-A 64 位，`armv7l` = 32 位 ARM；x86/x86_64 二进制不能直接跑。32 位 ARM 程序在开了 COMPAT 的 aarch64 内核上**可能**能跑（要有 32 位库）。
- **测试场景**：替换应用后跑不起来先 `file` 对架构、从别的设备拷来的工具跑不了、交叉编译产物验证。
- **注意/坑**：`not found` 不一定是文件不存在（可能是缺动态链接器）；`file`/`readelf` 可能都没装，可用 `head -c 4 app | od -c` 看 `177 E L F`（BusyBox 有 od 时）。

### 2.7 时间：date / hwclock / timedatectl / NTP

**作用**：日志时间、抓包时间、业务时间对齐的前提；车载时间错乱很常见（RTC 电池、NTP 不可达、时区错）。

| 命令 | 作用 | 备注 |
| --- | --- | --- |
| `date` / `date -u` / `date +%s` | 系统时间 / UTC / epoch 秒 | epoch 跨设备对齐最可靠 |
| `hwclock -r` / `hwclock -w` | 读 RTC / 系统时间写入 RTC | 需 `/dev/rtc0`；`-w` 影响下次开机 |
| `timedatectl` | systemd 时间状态：时区、NTP 是否同步 | 仅 systemd |
| `chronyc tracking` / `chronyc sources -v` | chrony 同步状态、时间源、偏移 | 装了 chrony |
| `ntpq -p` | ntpd 对等节点、偏移 | 装了 ntpd |

```bash
date; date -u; date +%s
ls -l /etc/localtime; cat /etc/timezone 2>/dev/null
hwclock -r                       # 读 RTC
chronyc tracking                 # chrony：偏移、是否同步
timedatectl                      # systemd 环境
```

- **时区**：`/etc/localtime` 指向 zoneinfo 或直接是文件；日志要确认本地时间还是 UTC；只读 rootfs 下基本改不了。
- **对齐**：跨设备/跨日志统一换算成 epoch/UTC，报告里写明时区；不要拿两台设备的本地时间直接相减。
- **跳变**：NTP 首次同步可能步进几十秒；RTC 电池没电则每次上电回到 1970/2000，早期日志时间全错。

> ⚠️ 危险：`date -s`、`hwclock -w`、`timedatectl set-time` 会改系统/RTC 时间，可能导致日志乱序、业务判断错误、证书校验失败、记录类业务时序异常。改前确认没有关键业务在跑，并记录改前改后的值。

- **测试场景**：重启后回到 1970、日志与抓包时间对不上、`timedatectl` 显示未同步、多设备联调先对齐时间。
- **注意/坑**：`dmesg -T` 时间随系统时间反推，会跟着漂；只有 dmesg 默认单调秒稳定；`Asia/Shanghai` 没有 zoneinfo 时 `TZ` 静默失效。

## 3. 测试场景

**场景 1：开机失败**

- 现象与步骤：上电无显示、无串口输出，或卡在某一行 → 抓完整串口日志 → 判断卡在 U-Boot / 内核 / init → 看第一处错误 → 记当时是否插着升级介质、是否刚改过配置。
- 判据：`=>` = 引导阶段；`Waiting for root device` / `Unable to mount root fs` = 根文件系统；`No init found` = init 路径/权限；`Kernel panic` = 内核问题。证据留完整文本日志、上电时间、能否进恢复模式。

**场景 2：驱动缺失 / 设备节点不存在**

- 现象与步骤：应用报打不开 `/dev/xxx` 但硬件在位 → `lsmod` → `ls /lib/modules/$(uname -r)` → `modprobe -v <name>` → `dmesg | tail` 看 probe → 查 `/proc/devices` 主设备号。
- 常见原因：模块没打包进 rootfs、模块与内核版本不匹配、设备树节点缺失或 `status = "disabled"`、驱动依赖的时钟/供电没就绪。

**场景 3：USB 存储不识别**

- 现象与步骤：插 U 盘无反应，或识别了挂载失败 → `dmesg | tail -n 30` 看枚举 → `ls /sys/class/block/` 看新块设备 → `lsusb`（若支持）→ 换口/换线/换盘对照。
- 典型日志：`device descriptor read/64, error -71`（协议/供电）、`unable to enumerate USB device`、`over-current change`；证据留插拔前后 dmesg 差异、供电条件、是否只在这一台复现。

**场景 4：内核 panic / oops / 自动重启**

- 现象与步骤：设备突然重启，或串口打印调用栈后停住 → 抓 panic 前后完整串口日志（panic 后一般不再写盘，串口是唯一证据）→ 记录 `PC is at`、`Call trace` 和触发操作 → 重启后查 `/sys/fs/pstore`（若配置）→ 用 `uptime` 判断是复位还是重启。
- 证据：完整日志、复现步骤、内核版本、是否必现；不要只截一行 `Kernel panic`。

**场景 5：时间跳变 / 日志时间错乱**

- 现象与步骤：日志时间倒退或突跳、跨设备对不上 → `date` / `date -u` / `hwclock -r` 对比 → `ls -l /etc/localtime` → `timedatectl` 或 `chronyc tracking` → 找跳变时刻附近的日志。
- 常见原因：RTC 电池失效、NTP 源不可达、首次同步步进、时区错误、手动改过时间。

## 4. 速查表

| 目标 | 命令 | 备注 |
| --- | --- | --- |
| 内核与架构 | `uname -a`、`uname -r`、`uname -m` | 先记基线 |
| 启动参数 | `cat /proc/cmdline` | `root=`、`ro`、`console=` |
| 核数/位宽 | `nproc`、`getconf LONG_BIT` | 若支持 |
| 内核日志 | `dmesg \| tail -n 50` | 别用 `-c` 清 |
| 过滤关键字 | `dmesg \| grep -iE 'oops\|panic\|error\|fail'` | 先看第一处 |
| 已加载模块 | `lsmod` | 看引用计数 |
| 加载/卸载模块 | `modprobe -v <name>`、`rmmod <name>` | 危险操作先确认 |
| 设备树 | `cat /proc/device-tree/model` | 只读 |
| 网卡状态 | `cat /sys/class/net/eth0/operstate` | up / down |
| 分区只读 | `cat /sys/class/block/mmcblk0p2/ro` | 1 = 只读 |
| 架构判断 | `file <bin>` | 可能没装 |

## 5. 坑与注意

1. **`dmesg -c` 清证据 / 缓冲区覆盖**：排查期间只读不写，要干净开机日志就重启再抓；长时间运行后早期日志会被覆盖，问题机尽快导出。
2. **写 `/sys` 改硬件**：rootfs 只读不影响 `/sys` 可写，反而更容易误操作；没硬件文档不碰写节点。
3. **模块版本不匹配**：升级内核后 `/lib/modules/$(uname -r)` 必须同步，否则外部模块全部加载失败。
4. **直接断电**：先 `sync`，能正常关机就 `poweroff`；`reboot -f` 等同硬复位，可能丢日志、坏可写分区。
5. **`dmesg -T` 时间不可信**：RTC/时区/跳变都会带偏；取证记单调秒或 epoch。
6. **串口没打印 ≠ 没发生**：`quiet`/printk 级别会让部分日志不出串口，查 `/proc/sys/kernel/printk` 和缓冲区。
7. **BusyBox 工具缺失**：`dmesg -T/-w/-l`、`file`、`readelf`、`lsusb`、`modinfo`、`timedatectl` 都可能没有，用 `/proc`、`/sys` 和 `dmesg | tail` 兜底。
8. **U-Boot 操作有风险**：`saveenv`、`erase`、`mmc write` 可能让设备无法启动，只读操作优先。
9. **公开材料脱敏**：主机名、MAC、序列号、命令输出里的路径都可能带设备信息，写笔记前替换成占位符。

## 6. 自测题

1. `uname -m` 显示 `aarch64`，能不能说明设备上所有程序都是 64 位？
   **答**：不能。它只代表内核架构，用户态可能是 32 位（COMPAT），用 `getconf LONG_BIT` 和 `file` 看具体二进制。
2. 开机完全没输出，第一步做什么？怎么定位阶段？
   **答**：先确认串口参数和线材，抓完整串口日志；有 U-Boot 提示符=引导阶段，内核停住=内核/根挂载，init 后停=启动脚本，按第一处错误定界。
3. `dmesg -c` 和 `dmesg | tail` 有什么区别？为什么排查推荐后者？
   **答**：`-c` 输出后清空缓冲区会毁掉证据；`tail` 只读最近内容。要干净日志应重启后重新抓，不要清。
4. 模块加载报 `invalid module format`，最可能是什么原因？
   **答**：模块与运行内核版本/配置不匹配（vermagic 不一致），常见于升级内核后 `/lib/modules/$(uname -r)` 没更新，或用了别的内核编的 `.ko`。
5. 设备重启后时间是 1970，日志时间也全错，先查什么？
   **答**：先 `date`、`hwclock -r` 看系统时间和 RTC 是否一致，查 RTC 电池/驱动；再看 NTP/chrony 是否同步、时区是否配错。取证用 epoch 或单调时间。
