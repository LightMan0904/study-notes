# Linux 文件系统结构与路径

> 更新：2026-12-08 ｜ 标签：Linux, FHS, 目录结构, 只读根, 路径 ｜ 适用：AArch64 嵌入式 Linux（5.10）

## 1. 这一篇讲什么

- 读者背景：在 AArch64 商用车上位设备（记录仪、中控类）上做测试，命令集可能是 BusyBox，根文件系统可能只读。
- 目标：看到目录能说出用途；判断根是否只读、哪里能写；按「日志 / 配置 / 二进制」的规律快速定位文件。
- 约定：示例用通用路径（`/data/app`、`/var/log/app.log`、`/mnt/usb`）；选项不确定时以 `cmd --help` 或 `busybox cmd --help` 为准；挂载与权限细节见 06、08。

## 2. 核心内容

### 2.1 FHS 目录树（嵌入式骨架）

FHS 规定各目录该放什么；嵌入式会裁剪，但骨架和用途不变。

```text
/                       根，所有路径的起点
├── bin/                基础命令（ls、cp、sh）：单用户/救援模式也要能用
├── sbin/               系统管理命令（mount、fsck、ip）：通常要 root
├── lib/                共享库与动态链接器（AArch64 上是 ld-linux-aarch64.so.1）
├── usr/                用户级程序与只读数据：bin/、sbin/、lib/、share/、local/
├── etc/                系统与应用配置（纯文本）：网络、启动脚本、服务配置
├── var/                运行中会变化的数据：log/ 日志、lib/ 状态、spool/ 队列
├── tmp/                临时文件：程序运行期间的中间产物
├── run/                本次开机的运行时状态：pid 文件、socket、锁
├── dev/                设备节点：mmcblk*、sd*、ttyS*、null、zero
├── proc/               内核与进程信息伪文件系统（内存，不占磁盘）
├── sys/                内核设备/驱动视图：/sys/class、/sys/firmware
├── mnt/                手动临时挂载点：U 盘、SD、NFS
├── media/              可移动介质挂载点（嵌入式常只留空目录）
├── opt/                第三方或厂商可选软件包（约定俗成，各设备差异大）
├── boot/               内核与引导文件：Image、dtb、引导配置
├── root/               root 用户的家目录
├── home/               普通用户家目录（设备可能只有 root，没有普通用户）
└── data/               厂商扩展的可写分区：用户数据、日志、升级包（以设备为准）
```

| 目录 | 放什么 | 测试时看什么 |
|---|---|---|
| `/bin` | 基础命令 | 是否 BusyBox 软链或 applet；`ls -l /bin/ls` |
| `/sbin` | 管理类命令 | 脚本里 `PATH` 是否含它；`mount`、`fsck` 是否可用 |
| `/lib` | 共享库、内核模块入口 | 程序报 `not found` 时查库是否缺失；AArch64 库路径 |
| `/usr` | 用户程序与只读资源 | 自研程序常装 `/usr/bin` 或 `/opt`；确认是否独立分区 |
| `/etc` | 配置 | 只读根上能否改；是否被 overlay 覆盖；服务启动脚本 |
| `/var` | 可变数据 | 缓存、状态是否落盘；重启后是否还在 |
| `/var/log`、`/var/lib` | 日志、应用状态/数据库 | 找日志；判断是否 tmpfs；升级是否保留配置 |
| `/tmp` | 临时文件 | 能否写；重启是否丢；不要放要长期保留的证据 |
| `/run` | 运行时状态 | pid/socket 在这里；重启必丢，不能当存储 |
| `/dev` | 设备节点 | 串口、存储卡、USB 设备号；devtmpfs 自动生成 |
| `/proc` | 内核/进程信息 | `/proc/cmdline` 看启动参数；`/proc/mounts` 看挂载；`/proc/<pid>/exe` 定位程序 |
| `/sys` | 设备/驱动视图 | 电源、温控、总线状态；伪文件可写但重启丢，别当配置存储 |
| `/mnt`、`/media` | 临时挂载点、可移动介质 | U 盘/SD 挂载；重启后挂载不保留；`/media` 可能不存在 |
| `/opt` | 厂商软件包 | 应用目录、版本文件、依赖库 |
| `/boot` | 内核与引导 | 内核版本、dtb、启动参数；只读根上通常不可写 |
| `/root` | root 家目录 | 脚本、`.ssh`、命令历史；常见为只读 |
| `/home` | 普通用户 | 设备可能没有；有则看用户与权限 |
| `/data` | 厂商可写分区 | 日志/升级包/配置放这里；确认挂载点、容量、是否持久（以设备为准） |

### 2.2 只读根文件系统与可写分区

嵌入式常见：只读 squashfs/erofs 根 + 可写 `/data` + tmpfs 的 `/run`、`/tmp`；也有设备用 overlayfs 叠加可写层。注意 `df` 只看容量、看不到 `ro`/`rw`，判断只读必须看挂载选项。

```sh
grep ' / ' /proc/mounts        # 最通用：选项里 ro=只读、rw=可写
findmnt -no SOURCE,FSTYPE,OPTIONS / 2>/dev/null || echo "no findmnt"   # 有则更直观
touch /.rw_probe 2>&1 && { echo "根可写"; rm -f /.rw_probe; } || echo "只读或权限不足"
df -h                                    # 各挂载点容量，找有空间的可写位置
mount | grep data                        # 看 /data 等自定义挂载
findmnt -T /data 2>/dev/null || cat /proc/mounts | grep ' /data '
```

`mount` 常用选项：

| 选项 | 作用 | 备注 |
|---|---|---|
| `-t <类型>` | 按类型过滤/指定 | 如 `-t ext4`、`-t tmpfs` |
| `-o remount,rw /` | 把已挂载的根重挂为可写 | 仅 root；**有风险**，改完应 `remount,ro` 恢复 |
| `-o ro` / `noexec` / `nodev` | 只读 / 禁执行 / 禁设备节点 | 挂 U 盘排障时更安全 |
| `-a` | 按 fstab 挂全部 | 嵌入式未必有 fstab |

重启后数据是否还在：

| 目录 | 重启后 | 说明 |
|---|---|---|
| `/run` | 丢失 | tmpfs，pid/socket 每次重建 |
| `/tmp` | 多数丢失 | 常为 tmpfs 或启动时清空 |
| `/var/log` | 可能丢失 | 若 tmpfs 或软链到 `/run`，日志重启就没了 |
| `/var/lib` | 视实现 | 只读根上不可写；overlay 上层是否在 `/data` 决定去留 |
| `/data` | 保留 | 独立可写分区；掉电仍可能损坏，不能替代 `sync` |
| `/home`、`/root` | 视分区 | 仅在独立可写分区上才保留 |
| `/mnt`、`/media` | 不保留 | 挂载动作本身不保留，重启要重挂 |

注意：`mount | grep ' / '` 可能匹配到不相关行，用 `/proc/mounts` 更稳；重挂可写只用于临时排障，验证完恢复只读，避免污染升级校验基准。

### 2.3 路径、通配符、空格与软链接

- **绝对路径**从 `/` 开始；**相对路径**从当前目录（`pwd`）算。`.` 当前目录、`..` 上级、`~` 当前用户家目录；`cd -` 回上一个目录（ash/BusyBox sh 可用，个别精简 shell 不支持）。
- `~` 和 `~user` 由 shell 展开，单引号内不展开；服务进程的 `HOME` 可能是 `/` 甚至未设置，脚本里不要依赖 `~`。
- **通配符**由 shell 展开：`*` 任意串（不含 `/`，默认不匹配隐藏文件）、`?` 单个字符、`[abc]`/`[!abc]` 字符集。`find -name "*.log"` 加引号是为了不让 shell 先展开。
- **空格/特殊字符**必须加引号：`"my file.log"`、`'$HOME'`；变量引用写成 `"$dir"`，否则变量为空时参数会消失。
- **软链接**用 `ln -s 目标 链接名`；相对目标按「链接所在目录」解析，不是按当前目录，链接一移动就可能断。`ls -l` 显示 `-> 目标`，`readlink` 只输出目标文本，`readlink -f` 规范化（BusyBox 可能不支持 `-f`，失败则退回 `readlink` 或 `realpath`）。

```sh
cd /data/app                 # 绝对路径
cd ../conf                   # 相对路径：当前目录的上级下的 conf
ls -l /data/app/*.conf       # shell 展开通配符
ls -l "/data/app/my config.conf"   # 含空格，必须引号
ln -s /data/app/bin/agent /data/app/agent    # 绝对目标：链接移动后仍指向原文件
ln -s ../bin/agent /data/app/agent2          # 相对目标：按 /data/app 解析
readlink /data/app/agent                     # 输出 /data/app/bin/agent
```

注意：`cp -a` 保留软链接本身，默认 `cp`/`cp -L` 复制的是链接指向的内容；`find -L` 会跟随链接，遇到循环会报 `Too many levels of symbolic links`。

### 2.4 看文件类型：`ls -l`、`file`、`stat`

- **`ls -l` 首字符**就是类型：`-` 普通文件、`d` 目录、`l` 软链接、`c` 字符设备（`/dev/ttyS0`）、`b` 块设备（`/dev/mmcblk0`）、`s` socket、`p` 命名管道。后面 9 位是权限位，再往后是属主、大小、时间。
- **`file`**：按内容判断真实类型，看 ELF 架构（`ARM aarch64`）、脚本、文本编码、是否 CRLF。BusyBox 的 `file` 功能少，可能只认基本 magics。
- **`stat`**：看精确时间（`mtime`/`atime`/`ctime`）、大小、权限、inode。GNU 用 `-c` 指定格式；BusyBox 的 `stat` 选项少，`-c` 不可用就退回 `ls -l`。

```sh
ls -l /data/app/agent            # 首字符 -：普通文件；l：软链接
file /data/app/agent             # 例：ELF 64-bit LSB executable, ARM aarch64, ...
stat -c '%A %U:%G %s %y' /data/app/agent 2>/dev/null || stat /data/app/agent
```

测试与注意：升级包里的程序是不是 AArch64、脚本有没有执行位、日志时间与设备时间是否一致（`mtime` 异常说明时钟或解包有问题）；`ls -l` 时间只到分钟，秒级要看 `stat`。

### 2.5 定位文件：`which`、`command -v`、`find`、`readlink`

| 命令 | 作用 | 常用选项 | 坑 |
|---|---|---|---|
| `which` | 在 `PATH` 里找命令 | `-a` 列出全部命中（若支持） | 是外部命令，精简固件可能没有；不认 shell 内建/alias |
| `command -v` | 查命令实际来源（内建/函数/路径） | 无 | shell 内建，最可靠；脚本里优先用 |
| `readlink` | 读软链接目标 | `-f` 规范化（若支持） | 只给直接目标；`-f` 对断链报错 |
| `find` | 按名称/类型/时间/大小搜索 | 详见 02 | 遍历慢；`-name` 要加引号；只读目录也能搜 |

日志/配置/二进制通常在哪：

- 日志：`/var/log/`、`/data/log/`、`/tmp/`；也可能在 `/run/log/`（重启丢）或 `/var/log/journal/`（systemd）。
- 配置：`/etc/` 为主；厂商可能放 `/etc/config/`、`/data/cfg/`、`/opt/<app>/etc/`（以设备为准）。
- 程序：`/usr/bin`、`/usr/sbin`、`/bin`、`/sbin`、`/opt/*/bin`、`/data/app/bin`。
- 进程实际用的程序：`ls -l /proc/<pid>/exe`；工作目录：`ls -l /proc/<pid>/cwd`；启动命令：`tr '\0' ' ' < /proc/<pid>/cmdline`。

```sh
command -v tar                 # 有输出说明在 PATH 里；内建/函数也能查到
which mount                    # 若命令不存在会静默无输出（BusyBox 常见）
find /var/log /data -name "*.log" -mmin -60 2>/dev/null   # 近 1 小时动过的日志
readlink -f /data/app/agent 2>/dev/null || readlink /data/app/agent
```

注意：`which` 没输出时，先分清是「没这个命令」还是「没装 which」；用 `command -v` 交叉验证，或 `ls -l /bin /usr/bin | grep <cmd>`。

## 3. 测试场景

**场景 1：应用日志在哪、重启会不会丢**

```sh
ls -l /var/log /data/log 2>/dev/null                     # 先看两个常见日志目录
find /var/log /data -name "*.log" -mmin -60 2>/dev/null  # 近 1 小时写过的
df -h /var/log                                           # 所在分区还有空间吗
grep ' /var/log ' /proc/mounts                           # tmpfs 还是真实分区
```

判断：`/proc/mounts` 里 `/var/log` 是 `tmpfs` → 重启丢，回传前先打包；在 `/data` → 持久，但要盯容量。

**场景 2：判断根只读并找到可写位置**

```sh
grep ' / ' /proc/mounts                     # 看 ro/rw（最可靠）
touch /.rw_probe 2>&1 && rm -f /.rw_probe   # root 下写探测
df -h                                       # 找有空间的可写挂载点
cat /proc/mounts | grep -E 'ext4|tmpfs'     # 可写分区候选（grep -E 若支持）
```

判断：根 `ro` 且 `/data` 是 `rw` → 日志、配置、升级包都放 `/data`，别去改 `/etc`。

**场景 3：确认升级包/数据分区**

```sh
df -h                                             # /data 容量够不够解包
findmnt -T /data 2>/dev/null || cat /proc/mounts | grep ' /data '
cat /proc/cmdline                                 # 看 root= 与启动参数
blkid 2>/dev/null || cat /proc/partitions         # U 盘/SD 分区与文件系统类型（若支持）
mkdir -p /mnt/usb && mount /dev/sdX1 /mnt/usb     # /dev/sdX1 以设备实际为准
```

判断：U 盘是 `vfat` 时权限/属主不可靠、单文件不能超 4G；升级包先校验再解压（见 02）。

**场景 4：确认二进制架构与依赖**

```sh
uname -m                        # aarch64（内核运行架构）
file /usr/bin/app               # ELF 64-bit ... ARM aarch64 → 架构是否匹配
ls -l /lib/ld-linux-aarch64.so.1   # 动态链接器存在吗
readelf -h /usr/bin/app 2>/dev/null | head -20   # 若支持，看 ELF 头
ldd /usr/bin/app 2>/dev/null    # 若支持，看依赖库；BusyBox ldd 可能受限
```

判断：拿到的是 x86 程序会报 `Exec format error`；库缺失报 `not found`（先查 `/lib` 与 `LD_LIBRARY_PATH`）。

## 4. 速查表

| 命令 | 用途 | 示例 |
|---|---|---|
| `pwd` | 当前目录 | `pwd` |
| `ls -l` / `ls -ld` | 看类型/权限/属主 | `ls -ld /data` |
| `grep ' / ' /proc/mounts` | 判断根是否只读 | 看输出中的 `ro`/`rw` |
| `findmnt` | 看挂载树/某路径挂载点 | `findmnt -T /data` |
| `df -h` / `df -i` | 分区容量 / inode | `df -h` |
| `touch` | 写权限探测/更新时间 | `touch /.rw_probe` |
| `command -v` | 命令是否可用、路径 | `command -v tar` |
| `find` | 按条件找文件 | `find /data -name "*.log"` |
| `readlink` | 读软链接目标 | `readlink /data/app/agent` |
| `file` | 判断真实类型/架构 | `file /usr/bin/app` |
| `stat` | 精确时间/权限/大小 | `stat /data/app/agent` |
| `cat /proc/cmdline` | 看启动参数 | `cat /proc/cmdline` |
| `uname -m` | 确认架构 | `uname -m` |

## 5. 坑与注意

- `df` 不显示 `ro`/`rw`，判断只读必须看 `/proc/mounts` 或 `findmnt`。
- 只读根上 `touch`/`mkdir`/`cp` 失败是正常现象，先找可写挂载点，不要默认去 `remount,rw`。
- `/tmp`、`/run` 常是 tmpfs：日志、截图、证据放这里，重启或掉电就没了。
- `*` 不匹配隐藏文件；`rm` 前先 `ls`/`echo` 预演，变量用 `"$dir"` 并检查非空。
- BusyBox 精简固件可能没有 `which`、`findmnt`、`readlink -f`，用 `command -v`、`/proc/mounts`、`ls -l` 替代。
- 设备名不固定（`mmcblk*`、`sd*` 顺序会变），挂载前用 `blkid`/`mount`/`/proc/partitions` 确认，别猜。
- `/proc`、`/sys` 可写是伪文件系统语义，重启全丢，不能当配置存储；路径大小写敏感（FAT32 U 盘不敏感，ext4 敏感）。

## 6. 自测题（5 题）

1. `ls -l` 行首是 `-`、`d`、`l`、`b`，分别代表什么？答：普通文件、目录、软链接、块设备。
2. 不写文件的前提下，怎么判断根文件系统是否只读？答：`grep ' / ' /proc/mounts` 看选项是 `ro` 还是 `rw`；有 `findmnt` 时更直观。
3. `/run`、`/tmp`、`/data` 重启后哪些会丢？答：`/run` 必丢；`/tmp` 多数丢（tmpfs）；`/data` 是独立可写分区时保留。
4. 为什么脚本里推荐 `command -v` 而不是 `which`？答：`command -v` 是 shell 内建，BusyBox 精简固件可能没有 `which`，且它能查到内建/函数。
5. `ln -s ../bin/agent /data/app/agent` 中的 `../bin` 相对谁的？答：相对链接所在目录 `/data/app`，即 `/data/bin/agent`，不是当前工作目录。
