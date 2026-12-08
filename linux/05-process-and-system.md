# 进程与系统观测（Linux 测试笔记）

> 更新：2026-12-08 ｜ 标签：Linux, 进程, 信号, 服务管理, 资源观测, BusyBox ｜ 适用：AArch64 嵌入式 Linux（5.10）

## 1. 这一篇讲什么

- 读者背景：商用车上测 Linux 设备（记录仪/中控类，AArch64、内核 5.10），命令集可能是 BusyBox，根文件系统可能只读。
- 要解决的问题：设备「卡死 / 变慢 / 服务没起来」时，用最小命令集确认——进程在不在、谁在吃 CPU/内存、服务是否自启、卡在哪一步。
- 本篇覆盖：`ps` / `pgrep` / `pidof`、`top`、`kill` 与信号、`systemctl` / `service` / `/etc/init.d`、`free` / `uptime` / `vmstat` / `/proc`。
- 不在本篇：网络抓包、存储挂载、内核日志与启动链路（见 09 篇）。
- 示例约定：进程名用 `app`，日志用 `app.log`，目录用 `/data/app`；地址用文档保留段 `192.0.2.x`。只给命令和输出格式，**不含真实设备数据**。
- 只读 rootfs：这些命令本身都能跑；要落盘的证据写到 `/tmp`（tmpfs）或外挂可写分区，写之前先 `mount` 或 `df` 确认。

## 2. 核心内容

### 2.1 查进程：ps / pgrep / pidof

**作用**：看某一瞬间有哪些进程、按名字拿 PID。BusyBox 与 GNU/procps 的选项差异很大，先 `ps --help`（若支持）确认。

| 命令 | 作用 | 兼容性 |
| --- | --- | --- |
| `ps` | 当前终端相关进程 | 都支持，默认列 PID/USER/VSZ/STAT/COMMAND |
| `ps -ef` | 全系统 + UID/PPID/CMD | GNU；BusyBox 视版本，部分不认 `-e`/`-f` |
| `ps aux` | 全系统 + CPU/内存占比（BSD 风格） | GNU；BusyBox 多数不支持 |
| `ps -o pid,ppid,stat,args` | 自选列 | 两边常见支持，BusyBox 可用列名较少 |
| `pgrep -x app` / `pidof app` | 按名字拿 PID，脚本友好 | `-f` 匹配完整命令行，`-x` 精确进程名 |
| `pidof -s app` | 只输出一个 PID | 判断「是否在跑」时够用 |

```bash
ps; ps -ef                # BusyBox 报错就退回 ps
ps -ef | grep '[a]pp'     # 方括号技巧，排除 grep 自身
pgrep -x app; pidof app   # 按名字拿 PID
ps -o pid,ppid,stat,args  # 若支持
```

- **测试场景**：确认应用在不在、有没有重复实例、父进程是谁、重启前清残留。
- **注意/坑**：`grep app` 会匹配到 grep 自己；`ps` 是快照，判断卡死要结合状态和 `/proc/<pid>`；BusyBox 不认 `ps aux` 不代表系统异常。

### 2.2 top：实时观测与留证

**作用**：实时看系统负载和进程占用；`-b -n 1` 输出一屏纯文本，适合留证和贴报告。

| 选项 | 作用 | 兼容性 |
| --- | --- | --- |
| `top` / `top -d 2` | 交互刷新 / 指定刷新间隔 | 都支持 |
| `top -b -n 1` | 批处理，输出一屏后退出 | GNU；BusyBox 多数支持（1.20+） |
| `top -p <pid>` / `top -H` | 只看指定 PID / 线程视图 | GNU；BusyBox 多不支持 |

```bash
top                        # 交互：q 退出，h 帮助（若支持）
top -b -n 1 | head -n 15   # 留证：系统汇总 + 前几个进程
top -b -n 1 > /tmp/top.txt # 只读 rootfs：证据写到 tmpfs
```

- 字段：`load average` 是 1/5/15 分钟平均负载（与 `uptime`、`/proc/loadavg` 同源）；`%Cpu(s)` 看 `us`/`sy`/`wa`/`id`；`RES` 是实际占用的物理内存，`VSZ` 是虚拟地址空间（远大于 RES 很正常）。
- 僵尸：进程状态列出现 `Z`（GNU top 汇总行还有 zombie 计数）；只占少量内核内存、不占 CPU，堆积多了才需要处理。
- 交互键：`q` 退出；`h`/`?` 帮助；`1` 展开每核、`P`/`M` 排序（GNU；BusyBox 可能只有固定排序，以设备上 `top --help` 和实际按键为准）。
- **测试场景**：CPU 高时找元凶、卡死时看状态、内存上涨看趋势、重启后对比基线。
- **注意/坑**：**第一屏 CPU% 不可靠**（GNU top 首次显示自开机平均值），等 2~3 次刷新或换 `vmstat 1`；load 高不一定是 CPU 忙（等 IO 也算）；BusyBox 字段更少，没有 `%MEM`。

### 2.3 kill：发信号，不是「杀」

**作用**：`kill` 的实质是给进程发信号，默认 `SIGTERM`（15），决定程序「怎么退出」。

| 信号 | 编号 | 含义 | 用途 |
| --- | --- | --- | --- |
| SIGHUP | 1 | 挂断 | 部分服务用它重载配置 |
| SIGINT | 2 | 中断（Ctrl+C） | 让前台程序正常退出 |
| SIGTERM | 15 | 请求终止 | **首选**，程序可捕获并清理 |
| SIGKILL | 9 | 强制杀死 | 不可捕获，最后手段 |
| SIGSTOP/SIGCONT | 19/18 | 暂停/继续 | 冻结现场保留证据 |

| 命令 | 说明 |
| --- | --- |
| `kill -TERM <pid>` / `kill -9 <pid>` | 默认发 TERM；`-9` 为强制 |
| `kill -0 <pid>` | 只探测存在，用返回码判断；不支持时 `test -d /proc/<pid>` |
| `kill -l` | 信号清单，编号与架构有关，以本机为准 |
| `killall app` / `pkill -x app` | 按名字杀；`pkill -f` 按命令行匹配 |

```bash
kill -TERM 1234; sleep 3; kill -0 1234    # 先礼，再探测
kill -9 1234                              # 后兵：记录现场后才用
pkill -TERM -f '/data/app/app --mode=normal'
```

**先 TERM 后 KILL**：TERM 让程序有机会刷盘、关日志、释放设备节点；直接 KILL 可能丢数据、留锁文件。等待超时按业务定（比如 5~10 秒），超时再升级。

> ⚠️ 危险：`kill -9` 不可捕获、无清理，可能丢日志/配置、占着设备不复位；车载上杀错进程还可能触发看门狗复位。只在 TERM 无效且已记录现场后使用。

**僵尸进程**：`Z` 状态 = 子进程已退出、父进程还没 `wait()` 收尸。kill 僵尸没有作用（它已经死了），要让父进程恢复（重启父进程/服务）来回收，或重启系统。

- **测试场景**：验证「无响应 → TERM → 超时 → KILL → 是否自动拉起」流程；复现父进程不回收子进程导致的僵尸堆积。
- **注意/坑**：**PID 复用**——隔久了再 kill 可能杀错新进程，执行前用 `ps -o pid,cmd -p <pid>`（若支持）再确认；只杀父进程不够，子进程/线程可能残留并占端口/设备。`killall` 名字匹配规则 GNU 与 BusyBox 不同，先 `pgrep -a` 看清。

### 2.4 服务：systemd / SysV / BusyBox init

**作用**：确认服务在不在跑、是不是开机自启。先判断 init 类型，别照抄 Ubuntu 教程。

```bash
cat /proc/1/comm            # systemd / init / busybox，最通用
readlink -f /sbin/init      # 若支持
ls /etc/init.d/; cat /etc/inittab 2>/dev/null
```

| 命令 | 作用 | 备注 |
| --- | --- | --- |
| `systemctl status app` | 状态、主 PID、退出码、最近日志 | 加 `--no-pager` 看全 |
| `systemctl start/stop/restart app` | 立即启停/重启 | restart 会换新 PID |
| `systemctl enable/disable app` | 开/关开机自启 | **不等于**立即启动/停止 |
| `systemctl is-active` / `is-enabled app` | 运行 / 自启状态 | 用返回码判断，脚本友好 |
| `journalctl -u app -b --no-pager` | 本次启动的服务日志 | 无 journald 时无效 |

```bash
systemctl status app.service --no-pager
systemctl is-active app.service; echo "rc=$?"
systemctl enable app.service    # 只影响下次启动
service app status              # 无 systemd 时；或直接 /etc/init.d/app status
```

BusyBox init 看 `/etc/inittab`，行格式 `<id>:<runlevels>:<action>:<process>`：`respawn` = 退出自动拉起（应用守护），`once` = 只跑一次，`sysinit` = 早期初始化。只读 rootfs 下 inittab 改不了，要改得 remount rw 或改可写分区，属产线/研发操作。

- **测试场景**：重启后服务没起来（先查 enable/inittab 再看依赖顺序）；手动能起、开机不自启；被 `Restart=` 策略自动拉起的「假象」（看 status 里的重启计数和退出码）。
- **注意/坑**：`enable` 只建链接不启动，`start` 也不改变自启；只读 rootfs 上 enable 报 `Read-only file system`，是环境问题；纯 BusyBox 可能根本没有 `systemctl`/`service`；`/etc/init.d/app status` 返回码约定 0=在跑，但各脚本实现不一致。

### 2.5 资源：free / uptime / vmstat / /proc

**作用**：判断是 CPU、内存、IO 还是「刚重启」问题，不需要装额外工具。

| 命令 | 作用 | 备注 |
| --- | --- | --- |
| `free -m` | 内存，单位 MiB | BusyBox 老版本可能只支持 `-k` |
| `uptime` | 当前时间、开机时长、1/5/15 分钟负载 | 与 `/proc/loadavg` 同源 |
| `vmstat 1` | CPU/内存/队列/swap/上下文切换 | BusyBox 多没有，用 `top -b -n 1` 替代 |
| `cat /proc/meminfo` | 内存明细 | 重点看 `MemAvailable` |
| `cat /proc/<pid>/status` | 进程状态、PPid、Threads、VmRSS | 无需装工具 |
| `ls -l /proc/<pid>/fd` | 打开的文件、socket、设备节点 | 需 root 或同用户 |

```bash
free -m; cat /proc/loadavg
uptime
top -b -n 1 | head -n 5
tr '\0' ' ' < /proc/1234/cmdline; echo   # 完整命令行
cat /proc/1234/status                     # State: R/S/D/Z
ls -l /proc/1234/fd                       # 卡在哪个文件/socket
```

- `State`：`R` 运行、`S` 可中断睡眠（正常等事件）、`D` 不可中断（多等 IO/驱动）、`Z` 僵尸、`T` 停止。
- 内存看 `available`（新程序还能用多少），不是 `free`；`buff/cache` 高通常可回收。
- **测试场景**：CPU 100%、内存泄漏趋势、IO 卡死、重启后 `uptime` 变小。
- **注意/坑**：一次 `free` 看不出泄漏，要看时间序列；`vmstat` 第一行是自开机平均；BusyBox 可能没有 `vmstat`/`free -h`，用 `/proc` 兜底。

## 3. 测试场景

**场景 1：应用卡死/崩溃**

- 现象：界面不刷新、无新日志，但进程还在；或进程直接消失。
- 判定：`grep '^State' /proc/<pid>/status`——`S` 可能在等事件，`D` 多半卡在 IO/驱动；`top` 里该进程 CPU 是否接近 0。崩溃则在应用日志/`dmesg` 里找 `segfault`。
- 动作：记录现场 → `kill -TERM` → 等 5~10 秒 → `kill -0` 复查 → 无效再 `kill -9` → 观察是否自动拉起。
- 边界：测试只做定界（应用卡死 vs 系统卡死），根因交开发。

**场景 2：CPU 占用 100%**

- 采集：`top -b -n 1`、`uptime`、`vmstat 1 5`（有的话）。
- 区分：`us` 高=用户态死循环/业务堆积；`sy` 高=系统调用/驱动频繁；`wa` 高=存储 IO 慢（不是 CPU 问题）；软中断高=网络/中断。
- 记录：进程/线程、持续时长、温度（`/sys/class/thermal/thermal_zone*/temp`，若存在）；内核线程高转内核/驱动方向。

**场景 3：内存泄漏**

- 采集：间隔 10 分钟记录 `free -m` 与 `/proc/<pid>/status` 的 `VmRSS`，至少 5~6 个点。
- 判据：`VmRSS` 单调上涨、`MemAvailable` 持续下降；OOM 时 `dmesg` 里会出现 `Out of memory: Killed process`。
- 避免误判：一次 `free` 看不出泄漏，page cache 可回收；看趋势和 `available`。

**场景 4：服务不自启**

- 步骤：判断 init 类型 → `is-enabled` 或查 inittab → 查启动脚本依赖（网络/存储/设备）→ 日志里找启动报错 → 手动执行启动脚本复现。
- 常见原因：enable 过但被 mask、inittab 行被注释、启动顺序早于依赖就绪、只读 rootfs 导致生成配置失败。

**场景 5：僵尸进程**

- 发现：`ps` 的 STAT 列带 `Z`，或 `/proc/<pid>/status` 里 `State: Z`。
- 处理：确认父进程 PPID → 重启父进程/服务让父进程回收；父进程已是 PID 1 则按系统层面问题处理。僵尸不占 CPU，堆积才会耗尽 PID。

## 4. 速查表

| 目标 | 命令 | 备注 |
| --- | --- | --- |
| 全部进程 | `ps -ef` / `ps` | GNU 用前者，BusyBox 先试 `ps` |
| 按名找进程 | `ps -ef \| grep '[a]pp'`、`pgrep -x app`、`pidof app` | 方括号排除 grep 自身 |
| 一屏留证 | `top -b -n 1` | 只读 rootfs 写 `/tmp` |
| 负载/开机时长 | `uptime`、`cat /proc/loadavg` | 1/5/15 分钟 |
| 内存 | `free -m`、`cat /proc/meminfo` | 重点看 available |
| 优雅退出 | `kill -TERM <pid>` | 默认信号 |
| 强制退出 | `kill -9 <pid>` | 危险，最后手段 |
| 探测存活 | `kill -0 <pid>` | 返回码判断 |
| 服务状态 | `systemctl status app`、`service app status` | 先判断 init 类型 |
| 开机自启 | `systemctl enable app`、`cat /etc/inittab` | 与启动分开验 |
| 进程详情 | `cat /proc/<pid>/status`、`ls -l /proc/<pid>/fd` | 无需额外工具 |

## 5. 坑与注意

1. **`kill -9` 丢数据**：跳过清理，日志/配置/共享内存可能不落盘；先 TERM，再按超时升级。
2. **PID 复用**：隔很久再 kill 可能杀错新进程，执行前再确认命令行。
3. **BusyBox 选项少**：`ps aux`、`ps -ef`、`top -p`、`free -h`、`pgrep -a`、`vmstat` 不一定有；不确定时 `cmd --help`，或直接读 `/proc`。
4. **只杀父进程不够**：子进程/线程可能残留并占端口、占设备，必要时按进程组或 `pgrep -f` 清。
5. **top 第一屏看平均值**：CPU% 不能按首次刷新读，等 2~3 次或换 `vmstat 1`。
6. **load average 高 ≠ CPU 忙**：D 状态等 IO 也计入 load。
7. **一次 free 判断泄漏**：看时间序列和 `available`，别被 page cache 误导。
8. **`enable` ≠ 启动**：自启和当前运行状态分开验证，两个返回码都要看。
9. **只读 rootfs**：enable、写脚本、生成配置失败是环境问题，不代表服务本身坏；记录现状并提需求。
10. **`/proc/<pid>` 读不到**：非 root 或内核开了 hidepid，别当成进程异常。
11. **别随手杀系统进程**：看门狗、电源管理、存储、CAN 收发相关进程，杀错可能直接复位或丢数据。

## 6. 自测题

1. BusyBox 设备上执行 `ps aux` 报 invalid option，说明系统坏了吗？怎么替代？
   **答**：不说明。BusyBox 的 ps 选项少，用 `ps`、`ps -o`（若支持）或直接看 `/proc`，`pgrep`/`pidof` 若存在也能用。
2. 应用收到 SIGTERM 没退出，下一步按什么顺序处理？
   **答**：记录现场 → 等超时（5~10 秒）→ `kill -0` 确认还活着 → 记录后 `kill -9` → 观察是否自动拉起并保留日志。
3. `kill -9 <zombie_pid>` 能清掉僵尸吗？为什么？
   **答**：不能。僵尸已经退出，只差父进程 `wait()` 回收；要重启父进程/服务，或重启系统。
4. `free` 里 free 很小但系统不卡，可能是什么原因？看哪个字段？
   **答**：buff/cache 占用了内存但可回收；看 `available`（或 `/proc/meminfo` 的 `MemAvailable`）。
5. top 第一屏 CPU 90%，能不能直接下结论「CPU 被打满」？
   **答**：不能。首次刷新可能是自开机以来的平均值；等 2~3 次刷新或 `vmstat 1` 看稳定值，再确认 `us`/`sy`/`wa` 哪项高。
