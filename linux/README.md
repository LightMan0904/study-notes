# Linux 使用与排错（嵌入式测试向）

> 适用环境：AArch64 嵌入式 Linux（示例为 5.10 内核），命令集可能是 BusyBox，根文件系统可能只读。
> 内容为通用 Linux 知识与测试经验整理，不含公司、客户、项目、内部型号、真实日志或真实网络信息。

## 1. 这套资料怎么用

两条路径，按需选择：

- **系统学一遍**：01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 → 10。
- **现场查命令**：先看下面的“命令覆盖矩阵”或“按现象查”，直接跳到对应文件。

约定：

- `$` 表示普通用户，`#` 表示 root；示例中的 `<pid>`、`<file>`、`/dev/sdX` 都是占位符。
- 设备上的命令可能是 BusyBox 精简版，选项与桌面发行版不同；**以 `cmd --help` 或 `busybox cmd --help` 为准**。
- 只读根文件系统上，`/etc`、`/usr` 等目录不能直接改；写文件优先放 `/data`、`/tmp`。
- 所有示例都用通用路径和文档保留地址（`192.0.2.x`），不要照抄到生产设备。

## 2. 命令覆盖矩阵

| 需求 | 主要文件 | 说明 |
|---|---|---|
| Linux 目录结构 | [01-文件系统结构(filesystem-structure).md](<01-文件系统结构(filesystem-structure).md>) | FHS、嵌入式扩展目录、只读根、路径 |
| `vi` | [04-vi编辑器(vi).md](<04-vi编辑器(vi).md>) | 模式、编辑、搜索替换、保存退出、恢复 |
| `tail`、`grep` | [03-文本与日志(text-and-logs).md](<03-文本与日志(text-and-logs).md>) | 日志查看、过滤、上下文、统计 |
| `tar` | [02-文件与归档(file-and-archive).md](<02-文件与归档(file-and-archive).md>) | 打包/解包、压缩、校验、权限 |
| `ps`、`top`、`kill` | [05-进程与系统(process-and-system).md](<05-进程与系统(process-and-system).md>) | 进程查看、资源占用、信号、服务 |
| `ping`、`scp`、`sz`、`rz` | [07-网络与传输(network-and-transfer).md](<07-网络与传输(network-and-transfer).md>) | 网络连通、远程拷贝、ZMODEM 传输 |
| `mount`、`df` | [06-存储与挂载(storage-and-mount).md](<06-存储与挂载(storage-and-mount).md>) | 挂载、磁盘/inode、只读根、U 盘/SD |
| `chmod` | [08-权限与用户(permissions-and-users).md](<08-权限与用户(permissions-and-users).md>) | 权限、属主、umask、用户组 |

补充内容：文件查找与打包（02）、文本与日志（03）、进程与系统（05）、存储（06）、网络（07）、权限（08）、内核/启动/设备（09）、Shell 与现场排障（10）。

## 3. 最常用命令速查

| 场景 | 命令 | 说明 |
|---|---|---|
| 看目录 | `ls -lah` | 含隐藏文件、人类可读大小、权限 |
| 看日志尾部 | `tail -n 100 /var/log/app.log` | 看最近 100 行 |
| 持续看日志 | `tail -f /var/log/app.log` | `Ctrl+C` 退出；轮转日志用 `-F`（若支持） |
| 搜错误 | `grep -n -C 3 "ERROR" /var/log/app.log` | 带行号、前后 3 行 |
| 分页看 | `less /var/log/app.log` | `/关键字` 搜索，`F` 跟随，`q` 退出 |
| 找文件 | `find /data -name "*.log" -mtime +7` | 找 7 天前的日志 |
| 打包 | `tar -czf /tmp/logs.tgz /data/log` | gzip 压缩；先确认路径 |
| 解包 | `tar -xzf /tmp/pkg.tgz -C /data/tmp` | 解到指定目录 |
| 校验 | `sha256sum pkg.tgz` | 与发布值比对 |
| 看进程 | `ps -ef \| grep app` | BusyBox 也支持 `ps -ef` |
| 实时资源 | `top` 或 `top -b -n 1` | 交互键因版本而异；批量输出适合留证 |
| 结束进程 | `kill -TERM <pid>` | 先 TERM，观察后再考虑 `-9` |
| 磁盘空间 | `df -h`；`df -i` | 空间满 vs inode 满 |
| 目录占用 | `du -sh /data/*` | 从大到小排查 |
| 看挂载 | `mount \| grep " / "`；`findmnt` | 判断根是否只读 |
| 改权限 | `chmod 755 script.sh` | 可执行；不要 `chmod -R 777` |
| 改属主 | `chown root:root file` | 需要 root；注意递归风险 |
| 网络连通 | `ping -c 4 192.0.2.20` | 不通不等于一定是网络坏（ICMP 可能被禁） |
| 看 IP/路由 | `ip addr`；`ip route` | 老系统可能只有 `ifconfig`/`route` |
| 看端口 | `ss -lntp` 或 `netstat -lntp` | 服务有没有监听 |
| 远程拷贝 | `scp file root@192.0.2.10:/data/` | 需要 SSH 和权限 |
| 串口/终端传文件 | `rz` 收、`sz file` 发 | 终端要支持 ZMODEM（SecureCRT/Xshell 等） |
| 编辑配置 | `vi /data/app.conf` | 先 `cp` 备份 |
| 看内核日志 | `dmesg -T \| tail -50` | `-T` 显示时间（若支持） |
| 看系统/内核 | `uname -a`；`cat /etc/os-release` | 确认架构与版本 |

## 4. 按现象查

| 现象 | 先看 | 常用命令 |
|---|---|---|
| 开机无显示/反复重启 | 串口日志、内核日志、供电 | `dmesg -T \| tail -100`、`cat /proc/cmdline` |
| 应用崩溃/卡死 | 进程、日志、内存、磁盘 | `ps -ef`、`tail -f`、`free -m`、`df -h` |
| 系统卡顿 | CPU/IO/内存 | `top -b -n 1`、`vmstat 1`、`free -m` |
| 存储满/写失败 | 空间、inode、大文件 | `df -h`、`df -i`、`du -sh /data/*` |
| 网络不通/上传失败 | 网卡、IP、路由、DNS、端口 | `ip addr`、`ip route`、`ping`、`ss -lntp`、`cat /etc/resolv.conf` |
| 文件传不进去 | 权限、空间、路径、传输方式 | `ls -ld`、`df -h`、`scp -v`、`rz` |
| 时间不对 | 系统时间、RTC、NTP | `date`、`hwclock`、`timedatectl` |
| 权限拒绝 | 文件权限、属主、挂载选项 | `ls -l`、`id`、`mount \| grep noexec` |
| 外设不识别 | 内核日志、设备节点 | `dmesg \| tail`、`lsblk`、`ls /dev` |

## 5. 嵌入式差异：不要直接套桌面经验

| 命令/功能 | 桌面/GNU 常见行为 | 嵌入式/BusyBox 可能情况 |
|---|---|---|
| `ps` | `ps aux`、`ps -ef` 都支持 | 可能只支持 `ps`/`ps -ef`，没有 `aux` |
| `top` | 交互键丰富、可排序 | 按键少，建议 `top -b -n 1` 留证 |
| `grep` | `-P`、`--include`、递归完善 | 可能缺 `-P`/`--include`，用 `find + xargs` 替代 |
| `tar` | 支持 `--exclude`、`--strip-components` | 可能只支持基础 `-czf/-xzf` |
| `ss` | 常用 | 可能没有，用 `netstat -lntp` |
| `systemctl` | systemd 环境 | 可能用 `service`/`/etc/init.d`，或 BusyBox init |
| `journalctl` | systemd 日志 | 可能没有，查 `/var/log/messages` |
| `lsblk`/`blkid` | 常用 | 可能没有，查 `/proc/partitions`、`mount`、`dmesg` |
| `rsync`/`tcpdump`/`timeout`/`watch` | 常见 | 可能未安装，用 `scp`/`nc`/循环替代 |
| `vi` | vim 功能全 | BusyBox vi 功能少，复杂编辑在主机上做 |
| `file`/`lsof`/`readlink -f` | 常见 | 可能没有，用 `ls -l`、`/proc/<pid>` 替代 |

## 6. 安全红线

- **`rm -rf`**：先 `echo` 展开通配符确认，再执行；不要用未校验的变量做递归删除。
- **`dd`、`mkfs`、`fdisk`**：先 `lsblk`/`blkid` 确认设备名，写错设备会直接毁数据；测试前备份。
- **`mount -o remount,rw /`**：只读根改可写有风险（掉电/写坏），改完恢复只读；优先改 `/data`。
- **`kill -9`**：最后手段；先 `TERM`，给进程清理时间；可能丢数据。
- **`chmod -R 777`**：不要用；按“属主读写、其他人只读/执行”的最小权限设置。
- **带电拔卡/直接断电**：先 `sync`、`umount`，再断电；否则文件系统可能损坏。
- **`dmesg -c`**：会清空内核日志，排障时不要用；先保存 `dmesg > /tmp/dmesg.txt`。

## 7. 文件索引

| 文件 | 内容 |
|---|---|
| [01-文件系统结构(filesystem-structure).md](<01-文件系统结构(filesystem-structure).md>) | 目录结构、挂载点、路径、文件类型 |
| [02-文件与归档(file-and-archive).md](<02-文件与归档(file-and-archive).md>) | 文件操作、find、tar、校验、磁盘占用 |
| [03-文本与日志(text-and-logs).md](<03-文本与日志(text-and-logs).md>) | 查看/过滤/统计日志、sed/awk、journalctl |
| [04-vi编辑器(vi).md](<04-vi编辑器(vi).md>) | vi/vim 编辑、搜索替换、保存退出、恢复 |
| [05-进程与系统(process-and-system).md](<05-进程与系统(process-and-system).md>) | ps/top/kill、服务、内存、/proc |
| [06-存储与挂载(storage-and-mount).md](<06-存储与挂载(storage-and-mount).md>) | df/du/mount/umount、fstab、只读根、U 盘/SD |
| [07-网络与传输(network-and-transfer).md](<07-网络与传输(network-and-transfer).md>) | ping/ip/ss/ssh/scp/sz/rz、抓包 |
| [08-权限与用户(permissions-and-users).md](<08-权限与用户(permissions-and-users).md>) | chmod/chown/umask、用户组、特殊位 |
| [09-内核启动与设备(kernel-boot-and-devices).md](<09-内核启动与设备(kernel-boot-and-devices).md>) | uname/dmesg/模块/启动/时间/AArch64 |
| [10-Shell与排错(shell-and-troubleshooting).md](<10-Shell与排错(shell-and-troubleshooting).md>) | 管道重定向、脚本、现场定界与证据采集 |

## 8. 更新记录

- 2026-12-08：新增嵌入式 Linux 使用与排错资料（目录结构、常用命令、网络/存储/权限、排障流程）。
