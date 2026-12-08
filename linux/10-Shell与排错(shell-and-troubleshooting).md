# Shell 与现场排障：从命令到证据

> 更新：2026-12-08 ｜ 标签：Linux, Shell, 排障, 证据采集 ｜ 适用：AArch64 嵌入式 Linux（5.10）
> 目标：把零散命令组织成可复用的排障动作；所有示例用通用路径，不包含真实项目数据。

## 1. 这一篇讲什么

前面几篇是“单个命令怎么用”，这一篇解决“现场怎么串起来用”：

- Shell 的管道、重定向、变量、后台任务，让你少敲重复命令；
- 几个测试常用的一行流；
- 一个可在设备上跑的日志/证据采集小脚本；
- 一套“先定界、再定因”的现场排障流程；
- 证据怎么留、怎么脱敏。

## 2. Shell 基础

### 2.1 重定向与管道

| 写法 | 作用 | 示例 |
|---|---|---|
| `>` | 覆盖输出到文件 | `date > /tmp/time.txt` |
| `>>` | 追加 | `echo "retry" >> /tmp/run.log` |
| `2>` | 只重定向错误 | `cmd 2> /tmp/err.log` |
| `2>&1` | 错误合并到标准输出 | `cmd > /tmp/all.log 2>&1` |
| `\|` | 管道，把前一个命令的输出给下一个 | `ps -ef \| grep app` |
| `tee` | 同时输出到屏幕和文件 | `cmd \| tee -a /tmp/run.log` |

注意：`&>` 是 bash 写法，BusyBox `sh` 不一定支持；用 `> file 2>&1` 更稳。

### 2.2 退出码与逻辑组合

```bash
cmd
echo $?                 # 0 成功，非 0 失败
cmd1 && cmd2            # cmd1 成功才执行 cmd2
cmd1 || cmd2            # cmd1 失败才执行 cmd2
cmd1; cmd2              # 顺序执行，不管成败
```

### 2.3 变量与环境

```bash
NAME=app
echo "$NAME"            # 双引号会展开变量
echo '$NAME'            # 单引号原样输出
export APP_HOME=/data/app
echo "$PATH"            # 命令搜索路径
env | grep APP          # 看环境变量
```

- 变量赋值等号两边不能有空格；引用时加双引号，避免空格/空值出错。
- `PATH` 决定 `app` 能否直接执行；临时加路径：`export PATH="$PATH:/data/app/bin"`。

### 2.4 后台任务

```bash
long_run > /tmp/long.log 2>&1 &    # 后台运行
jobs                                # 看当前 shell 的后台任务
fg %1                               # 调到前台
bg %1                               # 放回后台
kill %1                             # 按 job 号结束
nohup long_run > /tmp/long.log 2>&1 &   # 退出终端后继续跑
```

注意：`nohup` 只防 SIGHUP，不保证进程一定活着；服务化启动优先用 init/systemd。

### 2.5 引号、通配符与命令替换

```bash
rm /data/log/app.log.1          # 精确路径
rm /data/log/app.log.*          # 通配符：先 echo 展开确认！
echo "a b"                      # 一个参数
echo a b                        # 两个参数
now=$(date '+%F %T')            # 命令替换
n=$((1 + 2))                    # 算术
[ -f /data/app.conf ] && echo exists
[ -d /data/log ] || mkdir -p /data/log
```

**高危习惯**：`rm -rf $DIR/*` 在 `DIR` 为空或写错时会删到当前目录；先 `echo "$DIR"`，再执行。

## 3. 测试常用一行流

```bash
# 1. 日志里数错误行数（按行，不是按出现次数）
grep -c "ERROR" /var/log/app.log

# 2. 数某个词出现次数
grep -o "ERROR" /var/log/app.log | wc -l

# 3. 看最后 1000 行里的错误及上下文
tail -n 1000 /var/log/app.log | grep -n -C 2 "ERROR"

# 4. 统计访问日志里出现最多的前 10 个来源
awk '{print $1}' /var/log/access.log | sort | uniq -c | sort -rn | head -10

# 5. 找 7 天前的日志
find /data/log -type f -name "*.log" -mtime +7

# 6. 找大于 100M 的文件
find /data -type f -size +100M

# 7. 找进程但排除 grep 自己
ps -ef | grep "[a]pp"

# 8. 按进程名结束（先确认 PID）
pidof app && kill -TERM $(pidof app)

# 9. 只跑 10 秒，超时退出（若支持 timeout）
timeout 10 /data/app/bin/app --selftest

# 10. 每秒看一次磁盘（若支持 watch）
watch -n 1 'df -h /data'

# 11. 目录占用从大到小（sort -h 不支持时用 du -k + sort -n）
du -sh /data/* | sort -h

# 12. 持续观察某个文件（Ctrl+C 退出）
while true; do date; tail -n 1 /var/log/app.log; sleep 2; done
```

## 4. 一个小脚本模板

用途：现场一键收集基础信息，减少来回敲命令。脚本放 `/tmp` 或 `/data`，不要放只读根。

```sh
#!/bin/sh
# collect_evidence.sh - 采集基础排障信息
set -eu

if [ $# -lt 1 ]; then
    echo "usage: $0 <app_name>" >&2
    exit 2
fi

APP="$1"
TS=$(date +%Y%m%d_%H%M%S)
OUT="/tmp/evidence_$TS"
mkdir -p "$OUT"

log() { echo "[$(date '+%F %T')] $*"; }

log "collecting to $OUT"
{
    date
    uname -a
    uptime
    cat /etc/os-release 2>/dev/null || true
    free -m
    df -h
    df -i
    mount
    ps -ef
} > "$OUT/summary.txt" 2>&1

dmesg > "$OUT/dmesg.txt" 2>&1 || true
cp /var/log/messages "$OUT/" 2>/dev/null || true
cp "/var/log/$APP.log" "$OUT/" 2>/dev/null || true

tar -czf "/tmp/evidence_$TS.tgz" -C /tmp "evidence_$TS"
log "saved /tmp/evidence_$TS.tgz"
```

说明：

- `set -eu`：命令失败/变量未定义就退出，避免“看起来跑完了其实没采到”。
- `2>/dev/null || true`：某些日志文件不存在时不让脚本中断。
- 不调用 `dmesg -c`，不删除原日志；只复制，保留现场。
- BusyBox `sh` 不支持 `pipefail`；脚本里不要写 bash 专有语法。

## 5. 现场排障流程

### 5.1 先保护现场

1. 记录**发生时间**（精确到分钟）和操作步骤；
2. 能复现就先别急着重启；不能复现再考虑重启；
3. 有串口就抓串口日志；没有串口再抓 `dmesg`/应用日志；
4. 记录设备状态：`date`、`uptime`、`uname -a`、`df -h`、`free -m`。

### 5.2 分层定界

```
现象层：界面/功能/声音/显示不对
  ↓
进程层：进程在不在、CPU/内存、服务状态
  ↓
存储层：磁盘/inode、挂载、只读、文件权限
  ↓
网络层：网卡/IP/路由/DNS/端口/对端
  ↓
内核/硬件层：dmesg、驱动、USB/SD、供电、温度
```

每一层至少留一条命令输出；不要从“界面不对”直接跳到“改代码”。

### 5.3 一次只改一个变量

- 改配置前先 `cp` 备份；
- 记录“改前/改后”的输出；
- 每次只改一个参数，避免多个变量同时变化导致结论不可信。

### 5.4 重启/断电决策

- 优先软重启：`sync` 后 `reboot`；
- 设备卡死必须断电时，先尽量等写入完成；频繁直接断电会损坏文件系统；
- 重启后**先采集日志再清理**，很多日志会轮转或丢失。

## 6. 10 分钟定界表

| 现象 | 先看什么 | 命令 | 下一步 |
|---|---|---|---|
| 开机无显示/反复重启 | 串口、内核日志、供电 | `dmesg -T \| tail -100`、`cat /proc/cmdline`、`uptime` | 查启动卡在哪一步 |
| 应用崩溃/起不来 | 进程、应用日志、磁盘 | `ps -ef`、`tail -n 200 /var/log/app.log`、`df -h` | 看依赖/权限/空间 |
| 系统卡顿 | CPU、内存、IO | `top -b -n 1`、`free -m`、`vmstat 1` | 找高占用进程 |
| 存储满/写失败 | 空间、inode、大文件 | `df -h`、`df -i`、`du -sh /data/*` | 清理或扩容 |
| 网络不通/上传失败 | 网卡、IP、路由、DNS、端口 | `ip addr`、`ip route`、`ping 192.0.2.20`、`ss -lntp`、`cat /etc/resolv.conf` | 分段测链路/服务 |
| 文件传不进去 | 权限、空间、路径 | `ls -ld /data`、`df -h`、`scp -v file root@192.0.2.10:/data/` | 换 `scp`/`rz`/U 盘 |
| 时间不对 | 系统时间、RTC、NTP | `date`、`hwclock`、`timedatectl` | 校时后再复测日志 |
| 权限拒绝 | 权限、属主、挂载选项 | `ls -l`、`id`、`mount \| grep noexec` | 改权限或换目录 |
| 外设不识别 | 内核日志、设备节点 | `dmesg \| tail -50`、`lsblk`、`ls /dev` | 查驱动/供电/线缆 |
| 服务不自启 | 服务状态、启动脚本 | `systemctl status` 或 `/etc/init.d/<svc> status` | 查 enable/依赖 |

## 7. 证据采集与脱敏

- **采什么**：时间、版本（`uname -a`、`cat /etc/os-release`）、`dmesg`、应用日志、`df -h`/`df -i`、`free -m`、`ps -ef`、`mount`、网络状态、复现步骤。
- **怎么打包**：`tar -czf /tmp/evidence.tgz /tmp/evidence_xxx`；附 `sha256sum`，防止传输损坏。
- **脱敏**：外发前替换真实 IP/MAC、序列号、账号、客户名、车牌/位置等；只保留复现所需字段。
- **不要**：只发一张截图、只发“错误那一行”、把 `dmesg -c` 清空后的日志当证据。
- 公开仓库/外部群聊不要贴原始日志；先脱敏，再按最小必要原则提供。

## 8. 常见误操作

1. 在只读根文件系统上直接改 `/etc`，报 `Read-only file system`；应改 `/data` 或按流程 remount。
2. 日志/录像把 `/data` 写满，导致应用起不来；先 `df -h`，再清理并做轮转。
3. `kill -9` 结束正在写文件的进程，导致数据损坏；先 `TERM`。
4. `rm -rf` 用错变量或空格，删掉整个目录；执行前 `echo` 确认。
5. `chmod -R 777` 图省事，留下权限隐患；按最小权限设置。
6. U 盘/SD 卡不 `umount` 直接拔，文件系统损坏；先 `sync` + `umount`。
7. 配置改错不备份，设备起不来；改前 `cp file file.bak`。
8. 用 `tail -f` 看已轮转的日志，误以为“日志停了”；用 `-F`（若支持）或重新打开。
9. 直接断电代替重启，频繁掉电导致文件系统只读；先 `sync`、`reboot`。

## 9. 速查表

| 目的 | 命令 |
|---|---|
| 看时间 | `date '+%F %T'` |
| 看运行时长/负载 | `uptime` |
| 看内核/架构 | `uname -a` |
| 看发行版 | `cat /etc/os-release` |
| 看内核日志 | `dmesg -T \| tail -100` |
| 看磁盘/inode | `df -h`、`df -i` |
| 看目录占用 | `du -sh /data/*` |
| 看内存 | `free -m` |
| 看进程 | `ps -ef`、`top -b -n 1` |
| 看端口 | `ss -lntp` 或 `netstat -lntp` |
| 看挂载 | `mount`、`findmnt` |
| 看网络 | `ip addr`、`ip route`、`ping -c 4 192.0.2.20` |
| 采证据 | `tar -czf /tmp/evidence.tgz <dir>` |
| 校验文件 | `sha256sum <file>` |
| 安全重启 | `sync; reboot` |

## 10. 自测题

1. `cmd > /tmp/a.log 2>&1` 和 `cmd 2> /tmp/a.log` 有什么区别？
   答：前者把标准输出和错误都写入 a.log；后者只把错误写入，标准输出仍在屏幕。
2. `ps -ef | grep "[a]pp"` 里的方括号有什么用？
   答：避免匹配到 `grep` 自身进程，减少假结果。
3. 为什么要先 `kill -TERM` 再考虑 `kill -9`？
   答：TERM 给进程清理/保存的机会；KILL 不能被抓取，可能丢数据。
4. 设备提示 `Read-only file system`，你的排查顺序是什么？
   答：`mount | grep " / "` 确认根挂载 → 确认是否 squashfs/overlay → 优先改 `/data`/`/tmp` → 确需改系统文件再按流程 remount，并恢复只读。
5. 现场证据应该包含哪些内容？为什么要脱敏？
   答：时间、版本、dmesg、应用日志、df/free/ps/mount/网络状态、复现步骤；脱敏是避免泄露 IP/MAC/序列号/账号/客户数据。
