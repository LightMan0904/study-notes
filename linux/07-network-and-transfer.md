# 网络与文件传输：ping、ip、ss、ssh、scp、sz/rz

> 更新：2026-12-08 ｜ 标签：Linux, 网络, 文件传输, 串口 ｜ 适用：AArch64 嵌入式 Linux（5.10）

## 1. 这一篇讲什么
面向 AArch64 + Linux 5.10 的车载 Linux 设备（命令集可能是 BusyBox、根文件系统可能只读）。目标是在设备侧定位网络问题，并在 PC 与设备之间可靠搬运日志、升级包；不追求背命令。

- 覆盖：ping、ip / ifconfig / route、DNS、ss / netstat、curl / wget、nc、tcpdump、ssh、scp / sftp / rsync、**sz / rz（ZMODEM）**、iptables / nft 只读排查。
- 约定：设备 `192.0.2.10`、平台 / PC `192.0.2.20`、主机名 `device.local`；`192.0.2.0/24` 是 RFC 5737 文档保留地址，可安全写进公开笔记。
- BusyBox 差异：`ss`、`rsync`、`tcpdump`、`scp`、`getent` 等可能根本没有。先 `command -v 命令` 确认，不确定的选项以 `命令 --help`（或 `busybox 命令 --help`）为准。
- 边界：只写测试、调试与运维用途；远程登录、抓包、改配置只在自己负责且已授权的设备和管理网内做。

## 2. 核心内容
### 2.1 ping：先确认三层可达
**作用**：用 ICMP echo 验证 IP 层连通、时延和丢包，是网络排障的敲门砖。

| 常用选项 | 说明 |
| --- | --- |
| `-c 4` | 发 4 个包就停；不加会一直发，容易忘 |
| `-i 0.5` | 间隔秒数，普通用户一般只能 ≥1 秒 |
| `-s 1400` | 指定 payload 大小，测 MTU / 大包 |
| `-I eth0` | 指定出接口或源地址，多网卡设备必用 |
| `-W 2` / `-w 10` | 单包超时 / 整体超时（秒） |

```sh
ping -c 4 -I eth0 192.0.2.20
ping -c 4 -s 1400 -W 2 192.0.2.20   # 大包不通、小包通 → 查 MTU / 分片
ping -c 3 device.local              # 顺便验证 DNS
```
**测试场景**：设备「无网络」时先 ping 网关和平台；用 `-s` 逐步加大包，看是否只有小包通；两台设备互 ping 校验 IP 冲突。
**注意/坑**：平台或防火墙禁 ICMP 时，**ping 不通不代表网络不可达**，必须用 `nc` / `curl` / 抓包复核；反之 ping 通也只说明 IP 层通，不代表端口和业务正常。BusyBox 的 ping 一般支持 `-c/-i/-s/-I/-W`，个别裁剪版没有 `-I` 或 `-s`。

### 2.2 ip / ifconfig / route：地址、链路、路由、邻居
**作用**：`ip` 属 iproute2，替代 `ifconfig` / `route` / `arp`，查网卡状态、IP、路由和 ARP 邻居。

| 子命令 | 说明 |
| --- | --- |
| `ip a` | 看 IPv4/IPv6 地址、掩码、UP/DOWN |
| `ip link show eth0` | 看链路层状态、MTU、MAC（`-s` 带统计） |
| `ip route` | 看路由和默认网关 |
| `ip neigh` | 看 ARP 邻居表（旧命令 `arp -a`） |
| `ifconfig -a` / `route -n` | 老命令，BusyBox 环境更常见 |

```sh
ip -br a && ip route && ip neigh
ip link set eth0 up
ip addr add 192.0.2.10/24 dev eth0 && ip route add default via 192.0.2.1
ifconfig eth0 192.0.2.10 netmask 255.255.255.0 up   # 没有 ip 时
```
**测试场景**：设备拿不到 IP 时看是否 DHCP 失败（地址为空或 169.254.x.x 自配）；平台连不上时查默认路由是否指向正确网关；同网段 ping 不到先看 ARP 邻居有没有条目。
**注意/坑**：`ip` / `ifconfig` 改的是**运行时配置**，重启或重新插拔后失效；只读根文件系统上改 `/etc/network/interfaces` 会报 `Read-only file system`，测试期用命令临时配，持久化走系统侧配置流程。**通过 SSH 改 IP/路由可能立刻失联**，优先用串口/本地终端操作，改前记录原配置。`ip -br` 需要较新版本，老版本 / BusyBox 用 `ip a`。清 ARP 缓存 `ip neigh flush dev eth0`（若支持）慎用。

### 2.3 DNS：/etc/resolv.conf、nslookup、getent hosts
**作用**：确认域名能否解析、DNS 服务器是否可达；平台地址用域名时，「能上网但传不上去」常死在 DNS。

| 命令 | 说明 |
| --- | --- |
| `cat /etc/resolv.conf` | 看 `nameserver`；空文件或地址失效是常见故障 |
| `nslookup 域名 [服务器]` | BusyBox 一般自带；老版本可能不支持指定服务器 |
| `getent hosts 域名` | 按 glibc NSS 顺序解析（含 `/etc/hosts`）；BusyBox 可能无 |
| `cat /etc/hosts` | 静态映射，优先级通常高于 DNS |

```sh
cat /etc/resolv.conf && cat /etc/hosts
nslookup device.local
nslookup device.local 192.0.2.20   # 指定 DNS，区分「DNS 坏」还是「网络坏」
getent hosts device.local
```
**测试场景**：上传失败时区分「解析不到域名」和「IP 通但端口不通」；设备时间不同步导致 TLS 失败时，顺手确认 DNS 是否也失效。
**注意/坑**：`resolv.conf` 常被 `udhcpc` 等 DHCP 程序或网络管理进程重新生成，手改后重启被覆盖；只读根文件系统上无法持久修改。判断方法：`ping 192.0.2.20` 通而 `ping device.local` 不通，基本可判 DNS；临时可在 `/etc/hosts` 写死映射验证。

### 2.4 ss / netstat：端口监听与连接
**作用**：看本机哪些端口在监听、连接处于什么状态，回答「服务起来了吗」「连到平台了吗」。

| 命令 | 说明 |
| --- | --- |
| `ss -lntp` | TCP 监听端口 + 进程，最常用 |
| `ss -lnup` | UDP 监听端口 |
| `ss -tnp` | 已建立的 TCP 连接（`-a` 看全部状态） |
| `ss -s` | 连接数汇总（TIME_WAIT / CLOSE_WAIT 异常多时用） |
| `netstat -lntp` | BusyBox 常用替代；`-p` 显示进程可能不支持 |

```sh
ss -lntp
ss -tnp | grep 192.0.2.20      # 到平台的上传连接状态
netstat -lntp                  # 没有 ss 时
cat /proc/net/tcp              # 连 netstat 都没有时；端口是十六进制，0x01BB = 443
```
**测试场景**：平台上传失败先确认设备侧有没有发起连接；升级包下载卡住时看是否停在 `SYN_SENT`；端口未监听多半是服务没起、起慢了，或只绑在 `127.0.0.1`。
**注意/坑**：`ss` 通常**不在 BusyBox 里**（属 iproute2），BusyBox 的 `netstat` 选项也少。状态要会读：`SYN_SENT` 是本地在重试、对端没回；`TIME_WAIT` 多说明短连接频繁；`CLOSE_WAIT` 多说明应用没关连接。

### 2.5 curl / wget：应用层验证
**作用**：在设备上直接发 HTTP(S) 请求，一次验证「DNS + 路由 + 端口 + TLS + 业务返回」整条链路。

| 常用选项 | 说明 |
| --- | --- |
| `curl -v URL` | 看解析、连接、TLS、请求/响应全过程，排障首选 |
| `curl -I URL` | 只看响应头（HEAD） |
| `--connect-timeout 5 -m 30` | 连接 / 整体超时，避免卡死 |
| `-o 文件` / `-T 文件 URL` | 下载到文件 / 上传（PUT） |
| `-k` | 忽略证书校验，**仅限实验室自签证书**，生产别用 |

```sh
curl -v --connect-timeout 5 -m 30 http://192.0.2.20/health
curl -o /tmp/pkg.bin https://192.0.2.20/pkg/fw.bin
curl -T /tmp/app.log https://192.0.2.20/upload/app.log
wget -O /tmp/fw.bin https://192.0.2.20/pkg/fw.bin   # BusyBox 常见
echo $?   # 6 解析失败 / 7 连不上 / 28 超时 / 35 TLS 握手失败 / 60 证书校验失败
```
**测试场景**：平台上传失败时用 curl 直接打接口，区分设备网络、平台接口、证书 / 时间三类问题；日志 / 升级包回传前先用 curl 验证通道，再改应用配置。
**注意/坑**：`-v` 输出按顺序看 `Connected to`（TCP 通）、`SSL certificate`（TLS 问题常是设备时间不对或缺 CA）、`HTTP/1.1 200`（应用层通）。BusyBox 的 wget 可能**不支持 HTTPS**，也没有 `--no-check-certificate`；`curl` 很多设备根本没有，先 `command -v curl wget`。有代理环境变量（`http_proxy`）时会干扰测试。

### 2.6 nc / tcpdump / iptables：端口探测、抓包与防火墙只读检查
**作用**：`nc` 测端口通不通；`tcpdump` 抓 pcap 看「发出去了吗、对端回了吗」；`iptables` / `nft` 只读确认有没有规则挡端口。

| 命令 | 说明 |
| --- | --- |
| `nc -zv -w 3 主机 端口` | `-z` 只探测不发送，`-v` 显示结果，`-w 3` 超时 3 秒；BusyBox nc 可能不支持 `-z` |
| `tcpdump -i any -nn -s 0 -w /tmp/x.pcap` | 抓包写文件；`-s 0` 不截断，`-nn` 不解析 |
| `tcpdump -c 100` / `-r 文件` | 抓 N 个包停 / 读回 pcap |
| `iptables -S`、`-L -n -v` | 看规则和包计数（只读） |
| `nft list ruleset` | 有 nft 时看规则（只读） |

```sh
nc -zv -w 3 192.0.2.20 1883
tcpdump -i eth0 -nn -c 100 port 443 or port 1883
tcpdump -i any -nn -s 0 -w /tmp/net.pcap
iptables -L -n -v    # 看 INPUT/OUTPUT 有没有 DROP 命中
```
**测试场景**：平台提示端口未监听时从设备侧探测确认是谁的问题；上传失败时抓包确认 SYN 有没有发出、有没有 RST、TLS ClientHello 到没到；本机 `nc` 不通时看是否被本机防火墙挡。
**注意/坑**：`nc` 的 `Connection refused` 通常表示端口没服务，**超时**更可能是路由或防火墙丢包；UDP 探测结果不可信，需抓包。`tcpdump` **不是 BusyBox 组件**，设备上很可能没有；抓包要 root，`-w` 写 `/tmp`（内存盘）注意大小且随重启丢失。**不要**为把测试跑通就 `iptables -F` 或加宽规则，那属于改配置，要走变更流程并在测试后恢复。真实 pcap 不要提交到公开仓库。

### 2.7 ssh：远程登录
**作用**：登录设备执行命令、拉日志、开端口隧道；设备侧可能是 OpenSSH，也可能是精简的 dropbear。

| 常用选项 | 说明 |
| --- | --- |
| `ssh 用户@主机` | 登录 |
| `-p 端口` | 指定 SSH 端口（注意小写） |
| `-i 私钥` / `-v` | 指定密钥（权限需 600）/ 调试输出，登录失败首选 |
| `-N -L 本地:目标:端口` | 不开 shell，只做本地端口转发 |
| `-o ConnectTimeout=5` | 连接超时（dropbear 可能不支持） |

```sh
ssh root@192.0.2.10
ssh -p 2222 -i ~/.ssh/device_key -v root@device.local
ssh -N -L 8080:127.0.0.1:80 root@192.0.2.10   # 设备 80 映射到本机 8080
```
**测试场景**：串口被业务占用或没有串口时走 ssh 看日志；用 `-L` 在 PC 上访问设备本地管理页面做回环测试；自动化脚本用密钥登录。
**注意/坑**：dropbear 选项比 OpenSSH 少（`-o` 可能不认），以设备 `ssh --help` 为准；设备重刷镜像后 host key 变化会报 `REMOTE HOST IDENTIFICATION HAS CHANGED`，确认是自己设备后删 `~/.ssh/known_hosts` 对应行；只读根文件系统时 `~/.ssh` 可能不可写。登录失败先用 `-v` 看卡在解析、TCP 还是认证。示例用 root 是为了设备测试；生产/外场应使用普通用户并按需提权，不要长期开放 root 直登。

### 2.8 scp / sftp / rsync：PC ↔ 设备传文件
**作用**：走 SSH 通道传文件，是设备测试最常用的「日志带走、升级包送进去」方式；sftp 可续传，rsync 可增量同步。

| 命令 | 说明 |
| --- | --- |
| `scp 文件 用户@主机:/路径` | 上传；参数反过来是下载 |
| `scp -r 目录 ...` | 递归拷目录 |
| `-P 端口` | 注意大写 `-P`（ssh 是小写 `-p`） |
| `-C` / `-p` / `-l 5000` | 压缩 / 保留时间戳 / 限速（Kbit/s） |
| `sftp` + `get`/`put`/`reget` | 交互传输，`reget` 续传已下载部分 |
| `rsync -avz --partial` | 增量同步；`--append-verify` 断点续传（设备一般无 rsync） |

```sh
scp /tmp/app.log root@192.0.2.10:/tmp/app.log          # 上传
scp -P 2222 root@192.0.2.10:/var/log/app.log ./        # 下载
sftp root@192.0.2.10     # 进入后：get app.log / reget app.log / put fw.bin
rsync -avz --partial -e 'ssh -p 22' root@192.0.2.10:/var/log/app/ ./logs/
rsync -av --partial --append-verify /tmp/fw.bin root@192.0.2.10:/tmp/
```
**测试场景**：日志 / 升级包回传；设备只读根文件系统时传到 `/tmp` 或数据分区；网络不稳的现场用 rsync 反复拉大日志、推升级包。
**注意/坑**：`scp` 默认**覆盖不提示**，覆盖前确认目标路径；写不进多半是远端用户权限或只读根文件系统；`/tmp` 是内存盘，重启即丢，先 `df -h` 看空间。**scp 不能断点续传**，大文件失败要整个重传，优先 `sftp reget` 或 rsync。BusyBox 通常**不带 scp**（设备上常见 dropbear 附带的 scp）；新版 OpenSSH 的 scp 默认走 SFTP 协议，连老设备不兼容时可加 `-O`；`--append-verify` 与 `--compress` 部分版本不兼容，续传时去掉 `-z`。

### 2.9 sz / rz（重点）：串口 / 终端里的 ZMODEM 传输
**作用**：`sz`（send，设备→PC）和 `rz`（receive，PC→设备）来自 lrzsz，走 **ZMODEM** 协议，**复用当前串口或终端会话**，设备不需要网络、不用起服务，是车载设备导出日志、临时传文件最常用的「土办法」。

**前提**：① 设备装了 lrzsz（`command -v sz rz`；BusyBox **不含** sz / rz）；② 终端软件支持并开启 ZMODEM——SecureCRT（`Transfer → Zmodem`）、Xshell（文件传输菜单）、MobaXterm（一般自动识别）；PuTTY 原生不支持，需插件或换工具；③ 串口 / 终端是 8 位透明通道，没有别的程序抢着往同一路串口打日志。

| 常用选项 | 说明 |
| --- | --- |
| `sz -b 文件` | 二进制传输，升级包 / 压缩包 / 抓包必加 |
| `sz -e 文件` | 转义控制字符，纯文本日志更稳（常连写成 `-be`） |
| `sz 文件1 文件2` | 一次发多个文件 |
| `rz -bey` | 接收：`-b` 二进制、`-e` 转义、`-y` 允许覆盖（以版本支持为准） |

```sh
sz -be /var/log/app.log      # 设备侧执行，随后在终端软件里选择保存目录
sz -be /tmp/fw.bin
rz -bey                      # 先进入接收，再在终端软件里选择要发的文件
```
**串口参数**：控制台常用 115200 8N1。`stty -F /dev/ttyUSB0 115200 cs8 -cstopb -parenb` 设置、`stty -F /dev/ttyUSB0 -a` 回读（`-F` 见版本支持）；`screen /dev/ttyUSB0 115200` 直接开串口会话（退出 `Ctrl-A K`），`minicom -D /dev/ttyUSB0 -b 115200` 用 `Ctrl-A S` / `Ctrl-A R` 收发文件。波特率不一致时终端只会乱码，先对齐参数再传。

**测试场景**：设备无网络或网络不通时从串口导出日志 / 黑匣子数据；现场推小升级包、配置文件；调试阶段传单个脚本验证（用完即删）。

**注意/坑**：
- **终端 / 串口必须支持 ZMODEM 才能用**，这是硬前提；终端里不弹传输对话框，多半是终端没开启或设备 `sz` 没起来。
- **文本 / 二进制选错**：升级包、压缩包、pcap 一律 `-b`，用 `-a` 会改写换行导致文件损坏；两端务必 `md5sum` / `sha256sum` 对比。
- **覆盖**：`rz` 遇到同名文件默认可能跳过或提示，传前 `ls` 确认；`sz` 传到 PC 时同名文件由终端软件决定覆盖 / 改名；各版本选项有差异，以设备 `sz --help` / `rz --help` 为准。
- **大文件易超时**：ZMODEM 无可靠断点续传，串口 115200 约 11 KB/s，100 MB 要传很久；大日志先 `gzip` 分段，或改用 scp。
- **串口流控**：控制台同时打印内核 / 应用日志会打断 ZMODEM，传输前临时降低打印级别（如 `echo 1 > /proc/sys/kernel/printk`，测完恢复）；建议开硬件流控（RTS/CTS）、关软件流控（`stty -ixon`），以设备串口配置为准。
- 只在本机串口和已授权会话里使用，不要用它绕过认证或从非授权设备取数据。

### 2.10 BusyBox 差异速查
| 能力 | BusyBox 是否有 | 替代方案 |
| --- | --- | --- |
| `ss` / `ss -lntp` | 通常没有（属 iproute2） | `netstat -lnt`，或看 `/proc/net/tcp` |
| `scp` / `sftp` | 通常没有 | dropbear 附带的 `scp`；或 `sz/rz`、U 盘 |
| `rsync` | 通常没有 | `sftp reget`、分段 `gzip` 后重传 |
| `tcpdump` | 没有 | 设备侧应用日志 + `/proc/net`；抓包移到 PC 侧 |
| `ip` | 有基础 applet，选项少 | `ifconfig` / `route` / `arp` |

## 3. 网络排障顺序
按「链路/网卡 → IP/路由 → DNS → 端口/服务 → 应用层」逐层确认，**每层留下证据再往下走**：

| 层 | 看什么 | 命令 | 通过标准 |
| --- | --- | --- | --- |
| 1 链路/网卡 | 网卡是否识别、UP，4G / 网线是否在线 | `ip link`、`dmesg \| tail`、`ethtool eth0`（若支持） | `state UP`、有速率 |
| 2 IP/路由 | 地址、掩码、默认网关、ARP | `ip a`、`ip route`、`ip neigh` | IP 正常、默认路由在、ARP 有对端 |
| 3 DNS | 域名能否解析 | `nslookup`、`getent hosts`、`ping device.local` | 解析出预期 IP |
| 4 端口/服务 | 对端端口开不开、本机是否监听 | `nc -zv`、`ss -lntp` | `succeeded` / 监听存在 |
| 5 应用层 | 协议和业务返回 | `curl -v`、抓包、应用日志 | 期望 HTTP 状态 / 业务响应 |

**记录要点**：先写清「设备侧 / 平台侧 / 中间网络」哪一段，再下结论；失败时补一次对照——换已知好的设备、换端口、让平台反连设备。ICMP 被禁的环境以 `nc` / `curl` 为准，不要用一句「ping 不通 → 网络不通」结案。

## 4. 传输方式对比表
| 方式 | 适用场景 | 前提 | 速度/体验 | 主要坑 |
| --- | --- | --- | --- | --- |
| scp / sftp | 有网络时传日志、升级包 | 设备有 ssh 服务端 + scp 工具 | 快、稳定；sftp 可续传 | BusyBox 常无；scp 不能断点续传；只读根文件系统写不进 |
| sz / rz | 串口 / 终端导出日志、临时传小文件 | lrzsz + 终端支持 ZMODEM | 慢（受波特率限制） | 大文件超时；文本 / 二进制选错；控制台日志打断 |
| curl / wget | 直接调平台 HTTP(S) 接口、拉升级包 | 工具存在 + 证书 / 时间正常 | 快、可脚本化 | BusyBox wget 可能无 HTTPS；证书 / 时间；无断点 |
| tftp | 小文件、U-Boot 阶段搬镜像 | 设备有 tftp 工具（BusyBox 常有）+ 服务端 | 简单、明文 UDP | 无认证无校验、UDP 丢包，只适合内网测试 |
| nfs | 挂载 PC 目录批量读写、反复测试 | 网络 + NFS 服务端 + 内核支持 | 像本地目录 | 端口 / 防火墙复杂；建议 `-o nolock,ro`；掉线卡住 |
| U 盘 | 无网络无串口时传包、取日志 | U 盘格式被内核支持（vfat 最稳） | 快、不依赖网络 | 需可写挂载点；拔前 `umount`；NTFS / exFAT 看内核 |

**一句话选择**：有网且有 ssh → scp / sftp（大文件 rsync）；只有串口 → sz / rz；验证接口 → curl / wget；无网现场 → U 盘。

## 5. 速查表
| 需求 | 命令 |
| --- | --- |
| 看地址 / 网卡 | `ip -br a`、`ifconfig -a` |
| 看路由 / ARP | `ip route`、`ip neigh`、`route -n`、`arp -a` |
| 测连通 / 丢包 / MTU | `ping -c 4 -I eth0 192.0.2.20`、`ping -c 4 -s 1400 192.0.2.20` |
| 看 DNS 配置 | `cat /etc/resolv.conf`、`cat /etc/hosts` |
| 解析域名 | `nslookup device.local`、`getent hosts device.local` |
| 看端口 / 连接 | `ss -lntp`、`ss -tnp`、`netstat -lntp` |
| 测端口 | `nc -zv 192.0.2.20 1883` |
| 应用层验证 | `curl -v http://192.0.2.20/health`，配合 `echo $?` |
| 抓包 | `tcpdump -i any -nn -s 0 -w /tmp/x.pcap` |
| 登录设备 | `ssh root@192.0.2.10` |
| 传文件（有网） | `scp -P 22 file root@192.0.2.10:/tmp/` |
| 续传（有网） | `sftp` 内 `reget`、`rsync --partial --append-verify` |
| 传文件（串口） | 设备上 `sz -be /var/log/app.log` 导出、`rz -bey` 接收 |
| 配串口参数 | `stty -F /dev/ttyUSB0 115200 cs8 -cstopb -parenb` |
| 开串口会话 | `screen /dev/ttyUSB0 115200`、`minicom -D /dev/ttyUSB0 -b 115200` |
| 查防火墙 | `iptables -S`、`iptables -L -n -v`、`nft list ruleset` |
| 校验传输文件 | `md5sum 文件`、`sha256sum 文件` |

## 6. 坑与注意
1. **IP 冲突**：两台设备配了相同 IP，表现为时通时不通、ARP 表 MAC 跳变；用 `arping`（若支持）/ 抓包确认，或逐台断网复测。
2. **DNS 被覆盖**：手改 `/etc/resolv.conf` 后还原，或只读根文件系统写不进；用 `/etc/hosts` 临时验证，长期找系统侧改配置。
3. **防火墙单向通**：设备能出去、平台进不来很常见；`nc` 双向测并抓包看回包。
4. **scp 权限 / 只读根文件系统**：先 `df -h` 再看目标目录是否可写；传到 `/tmp` 重启即丢。
5. **scp 覆盖不提示**：同名直接覆盖，覆盖正在运行的二进制或配置前先备份。
6. **sz/rz 覆盖文件**：`rz -y` 才允许覆盖，默认可能跳过；传前 `ls`，传后校验哈希。
7. **串口流控 / 参数不对**：波特率不一致乱码，硬件流控未开在高速率下丢字节；ZMODEM 中途失败先查这两项。
8. **ZMODEM 文本 / 二进制**：升级包用 `-a` 会被改换行导致校验失败；一定 `-b` 并两端比对哈希。
9. **时间不同步导致 TLS 失败**：`date -u` 看设备时间；时间错时 curl 报证书错误，不是网络错误。
10. **只读根文件系统**：`Read-only file system` 不是权限问题而是挂载方式；写 `/tmp`、`/var/volatile` 或数据分区。
11. **公开仓库脱敏**：日志、pcap、截图里的真实 IP、序列号、主机名、Wi-Fi 信息要替换；串口 / U 盘导出的原始文件不要直接进笔记仓库。

## 7. 自测题（5 题，附简短答案）
1. 平台禁了 ICMP，设备 `ping 192.0.2.20` 全超时，能直接判「设备无网络」吗？ → **答**：不能。先看 `ip a` / `ip route`，再用 `nc -zv 192.0.2.20 443` 或 `curl -v` 验证端口和应用层，必要时抓包看 SYN 有无回包。
2. `ss -lntp` 里没有 1883 端口，说明什么？下一步查什么？ → **答**：本机没有进程监听 1883。查服务是否启动 / 起慢、是否只绑在 `127.0.0.1`、日志有无报错；用 `netstat -lntp` 或 `/proc/net/tcp` 交叉确认。
3. 串口 `sz` 传到一半报错退出，常见原因有哪些？ → **答**：终端没开 ZMODEM；控制台日志打断；波特率 / 流控不匹配；大文件超时；文本 / 二进制模式选错被对端拒收。
4. scp 和 sz/rz 各适合什么场景？ → **答**：有网、要快、传大文件用 scp / sftp（可配 rsync）；无网络或只有串口、传小文件用 sz / rz。scp 稳定但不能续传，sz/rz 不依赖网络但慢、依赖终端支持。
5. 设备 ping 得通平台 IP，但 `ping device.local` 不通，最可能是什么问题？怎么验证？ → **答**：DNS 问题。看 `/etc/resolv.conf` 是否为空或 nameserver 不可达；`nslookup device.local 192.0.2.20` 指定服务器对比；`/etc/hosts` 临时写映射验证。
