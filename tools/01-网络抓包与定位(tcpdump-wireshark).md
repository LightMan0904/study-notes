# 网络抓包与定位：tcpdump 与 Wireshark 实战

> 更新：2026-12-09 ｜ 标签：tcpdump、Wireshark、网络抓包、定界、OTA、MQTT、DoIP ｜ 适用：车载测试工具 / 复习与能力自查

## 1. 这一篇讲什么

网络抓包回答三个问题：包有没有到、长什么样、在哪一跳断掉。它和 CAN/串口是互补关系：CAN 看车内信号，串口看设备控制台，抓包看 IP 层和应用层会话。

- 能回答：DNS 是否解析、TCP 是否建链、TLS 卡在哪、HTTP/MQTT/DoIP 是否有请求和响应、谁先超时。
- 不能回答：CAN 报文为什么没发、应用线程为什么阻塞、串口为什么没输出，这些要换工具。
- 覆盖设备端、PC/测试端、交换机镜像或网关侧；示例只用文档地址段（192.0.2.0/24、198.51.100.0/24、203.0.113.0/24）和保留域名（example.com），不对应真实环境。
- 工具版本、菜单名称以当前安装版本为准；本文只写通用路径、参数含义和判据。

一句话：抓包是带着假设去证明“包到没到、在哪断、谁的责任”，不是抓下来随便看看。

## 2. 核心功能与关键参数

### 2.1 定位与边界

| 问题 | 抓包能否回答 | 说明 |
|---|---|---|
| 设备有没有发请求 | 能，但取决于抓包点 | 在设备网口抓最直接；镜像口可能丢包 |
| 平台有没有回响应 | 能，但要两端对照 | 只看一端无法区分“没发”和“没收到” |
| TLS 里传了什么 | 一般不能 | 应用数据加密；只能看握手、证书、告警和时序 |
| CAN 信号为什么错 | 不能 | 换 CAN 工具，不要用网络抓包代替 |

抓包的价值在“定界”：先证明哪一段链路、哪一方、哪一层出了问题，再把证据交给能定因的人。

### 2.2 抓包点：各自能看到什么

| 抓包点 | 能看到 | 盲区/风险 |
|---|---|---|
| 设备网口/无线 | 设备实际收发的帧、重传、协议栈行为 | 抓包本身占 CPU/磁盘；无线可能只看到空口侧 |
| PC/测试端 | 测试工具发出的激励和收到的响应 | 不代表设备内部处理，也不代表其他节点 |
| 交换机镜像口 | 多端口聚合流量，适合对照 | 镜像可能丢包、可能剥离或保留 VLAN Tag |
| 网关/云侧 | NAT 后的流量、平台入口、负载均衡行为 | 地址已被 NAT；看不到车内单播 |

规则：同一现象至少在两个点抓；只抓一端时，结论最多写到“该端没有看到响应”。

### 2.3 tcpdump 关键参数

| 参数 | 作用 | 注意 |
|---|---|---|
| `-i <if>` | 指定接口 | 先 `-D` 列接口；`any` 方便但丢失链路层信息 |
| `-nn` | 不解析主机名和端口名 | 排障时避免 DNS 反向解析拖慢或误导 |
| `-s 0` | 抓完整帧 | 旧版本默认 snaplen 较小，会截断应用层 |
| `-w <file>` | 写 pcap，不解析 | 长时间抓包必须落盘，不要只刷屏 |
| `-c <n>` | 抓够 n 个包退出 | 适合复现一次固定动作 |
| `-G <s>` / `-W <n>` | 每 s 秒轮转 / 最多 n 个文件 | `-w` 文件名要带时间格式，否则会覆盖 |
| `-Z <user>` | 打开输出文件前切换用户 | 以 root 启动后、打开 savefile 前降权；输出文件属主为指定用户 |
| `-Q <方向>` | 只抓方向（in/out/inout） | 部分平台/链路类型不支持，报错就换普通过滤 |
| `-D` | 列出可抓接口 | Windows 上接口名较长，可用编号 |
| `-e` | 打印链路层头 | 看 MAC、VLAN Tag 时必加 |
| `-tttt` | 人类可读日期时间 | 跨天/跨源对齐时比 epoch 更直观 |
| `--time-stamp-precision=nano` | 纳秒时间戳（平台支持时） | 写 pcapng 才保留；pcap 常见微秒 |
| `-j <type>` | 指定时间戳类型 | 硬件/主机时间戳不同，跨设备对比要统一 |

最小可用命令、轮转与后台运行：

```bash
sudo tcpdump -i eth0 -nn -s 0 -w /tmp/cap.pcap \
  'host 192.0.2.10 and (tcp port 443 or udp port 53)'

# 每 5 分钟轮转，最多 12 个文件；文件名带时间，避免覆盖
sudo tcpdump -i eth0 -nn -s 0 \
  -G 300 -W 12 -w '/tmp/cap-%Y%m%d-%H%M%S.pcap' 'tcp port 443'

# 后台抓包；权限也可用 setcap cap_net_raw,cap_net_admin+eip 授予
sudo nohup tcpdump -i eth0 -nn -s 0 -w /tmp/cap.pcap 'port 13400' \
  >/tmp/tcpdump.out 2>&1 &
```

- 首选 `sudo`；后台运行前确认不需要交互输入密码；`setcap` 方便但升级/重装后可能失效，且扩大了工具权限。
- `-Z` 在打开输出文件前切换用户，pcap 属主会变成指定用户；需要 root 属主共享时不要用 `-Z`，或事后显式改权限。
- 抓包前看磁盘：`df -h /tmp`；抓包后看丢包：正常结束会打印 `packets dropped by kernel`，Linux 还可用 `ip -s link show eth0` 对照。
- 丢包时优先缩小 BPF、换更快的盘、加大 `-B`；不要一边全量抓一边抱怨“设备没发”。

### 2.4 BPF：抓包过滤

BPF 是内核态过滤，语法与 Wireshark 显示过滤不同。先想清楚“只要哪几条流”，再开抓。

| 目的 | 表达式示例 |
|---|---|
| 单主机 | `host 192.0.2.10` |
| 网段 | `net 198.51.100.0/24` |
| 端口 | `port 13400`、`tcp port 443`、`udp port 53` |
| 协议 | `tcp`、`udp`、`icmp`、`arp` |
| VLAN | `vlan 100`、`vlan and tcp port 13400` |
| TCP 标志 | `tcp[tcpflags] & tcp-syn != 0` |

- `host` 同时匹配源和目的；只要单向就写 `src host` / `dst host`；`port 53` 同时匹配 TCP/UDP 53。
- TCP 标志可组合：`tcp[tcpflags] & (tcp-syn|tcp-ack) != 0` 表示匹配 SYN 或 ACK，按位与的括号不要漏。
- 带 VLAN 的帧，偏移会变化；过滤拿不准先 `-e` 小流量试抓。BPF 报 `syntax error` 时，先检查它是不是 Wireshark 显示过滤语法。

### 2.5 Wireshark：从“看包”到“取证”

| 功能 | 用途 | 注意 |
|---|---|---|
| 显示过滤 | 在已抓流量里缩小范围 | 不减少抓包量；与 BPF 语法不同 |
| Follow TCP/UDP Stream | 还原一次会话的往返内容 | 只对完整会话有意义；TLS 下仍是密文 |
| Expert Information | 快速看重传、乱序、RST、零窗口等异常 | 是线索不是结论，要回到具体包 |
| Statistics / I/O Graph | 看速率、包数、并发随时间变化 | 时间轴要和业务动作对齐 |
| TCP Analysis | 看重传、重复 ACK、零窗口、RST | 先确认抓包点没有丢包 |
| Decode As | 非标准端口按指定协议解码 | 解错会制造“假协议”结论 |
| Time Shift | 平移时间轴做两端对比 | 只改显示，不改原始时间戳 |
| Merge | 合并两端 pcap | 先统一时间源，再合并 |

常用显示过滤：

```text
ip.addr == 192.0.2.10 && tcp.port == 443
dns.qry.name contains "ota"
tls.handshake.extensions_server_name contains "example.com"
tcp.analysis.flags
http.response.code >= 400
mqtt || doip
```

- 看握手：`tcp.flags.syn == 1`，配合 `tcp.stream eq <n>` 跟单条流。
- 看证书/SNI：`tls.handshake.type == 1`（ClientHello）、`tls.handshake.type == 11`（Certificate）；证书过期、未知 CA、协议版本不匹配常伴随 `tls.alert_message`。
- 看 DoIP：先 `doip` 过滤，再看 payload type（诊断消息、ACK、NACK）和源/目的地址。
- 看 MQTT：`mqtt` 过滤后重点看 CONNECT/CONNACK、keepalive、DISCONNECT 和 TCP RST。
- 菜单名称随版本变化，找不到时用命令面板搜索功能名，以当前版本为准。

### 2.6 CLI 补充：可重复、可脚本化

| 工具 | 典型用途 | 示例 |
|---|---|---|
| `tshark` | 命令行解码、字段提取、统计 | `tshark -r cap.pcap -Y 'http.response.code >= 400'` |
| `capinfos` | 看时长、包数、文件大小、封装 | `capinfos cap.pcap` |
| `dumpcap` | 只抓包，开销低，适合长时间 | `dumpcap -i eth0 -b filesize:102400 -b files:20 -w cap.pcapng` |
| `mergecap` | 合并多个 pcap | `mergecap -w merged.pcap a.pcap b.pcap` |

- `tshark -i` 抓包同样需要权限；长抓优先 `dumpcap`，分析再回到 Wireshark；切时间段可用 `editcap -A/-B`（分别指定起止时间）。
- 合并前先确认两端时钟；时钟差太大时，合并只会得到“看起来更乱”的图。

## 3. 操作步骤与实战

### 3.1 设备 vs 平台：标准定界流程

流程：记录现象/时间/版本 → 选两个抓包点 → 两端同时开抓 → 复现一次 → 停抓查丢包 → 分层对比 → 对齐时间 → 输出证据包。

1. 先记录现象、时间（带时区）、设备/平台版本、网络拓扑、是否必现；再选设备网口 + 平台入口（或镜像口）作为两个抓包点。
2. 先开抓包再触发业务，复现一次失败即可；不要一边改配置一边抓，否则无法归因。
3. 停抓：先停业务再停抓包，检查 `dropped by kernel` 和文件大小。
4. 对比：按 DNS → TCP → TLS → 应用协议逐层看，先找“最后一条可见的包”，再比较两端的时间差与响应差。
5. 对齐：有时钟同步就用绝对时间，没有就用共同事件（如 ClientHello）做相对时间；最后出证据：pcap + 抓包点 + 版本 + 过滤表达式 + 时间源 + 复现步骤 + 成功对照。

两端对照表（异常优先看：重传、零窗口、RST、超时、证书/SNI、NAT/代理）：

| 对比项 | 设备端看到 | 平台端看到 | 常见结论 |
|---|---|---|---|
| DNS | 有 query，无 response | 无 query | 设备侧 DNS/网络问题 |
| TCP 握手 | 反复 SYN，无 SYN-ACK | 无 SYN | 链路、防火墙、NAT、端口不通 |
| TLS | ClientHello 后无 ServerHello | 无 ClientHello | 中间设备拦截或服务未监听 |
| HTTP | 发出请求，无响应 | 收到请求，处理超时 | 平台侧慢或后端依赖故障 |
| MQTT | CONNECT 无 CONNACK | 无 CONNECT | 地址/端口/TLS/认证问题 |
| DoIP | 有诊断请求，无 ACK/NACK | — | ECU 未处理或抓包点不对 |

### 3.2 证据包最小清单

- 原始 pcap 与环境：不要只给截图；文件名带时间/抓包点/方向，附工具版本（`tcpdump --version`、`tshark -v`）、接口/镜像配置、VLAN、NAT/代理。
- 过滤与时间：BPF 和显示过滤各写一条，别人能复现同样的视图；写清时间源（NTP/PTP/手动）、两端偏差、是否做过 Time Shift。
- 业务：设备/平台版本、配置、复现步骤、失败时刻、成功对照。
- 脱敏：IP/MAC/域名/账号/token 的处理方式；原始文件只给授权对象。

### 3.3 场景一：OTA 下载失败

> OTA 下载/断点续传的完整流程见 [OTA 下载与断点续传](<../ota/03-下载与断点续传(download-and-resume).md>)；这里只讲抓包定界。

- 先看 DNS：`dns.qry.name` 是否有 query、response code 是否 0、是否解析到预期地址。
- 再看 TCP 443：SYN 是否有 SYN-ACK；反复 SYN 重传通常是链路/防火墙/NAT。
- 看 TLS：SNI 是否是预期域名、证书链是否完整、是否过期、是否有 `unknown ca` 告警。
- 看 HTTP 与传输：GET 是否发出、返回 200 还是 206、`Content-Length` 是否对得上；同时看重传率、零窗口、吞吐骤降。
- 判据：没有 SYN-ACK → 网络侧；TLS 告警 → 证书/时间/中间设备；HTTP 4xx/5xx → 平台侧；下载中途停 → 链路/服务端。

### 3.4 场景二：上报平台失败

- 先分清协议：MQTT 看 CONNECT/CONNACK，HTTP 看请求/响应，自定义 TCP 看长度头。
- CONNACK 返回码非 0：认证、权限、client ID、协议版本，逐项对照平台配置。
- 有 CONNECT 无 CONNACK：查 TLS 握手、端口、负载均衡、访问控制；若平台侧看到请求而设备侧没响应，说明回程被拦或设备未处理。
- 连上又断：keepalive 与 NAT 空闲超时、client ID 冲突、平台侧踢下线、网络切换。

### 3.5 场景三：DoIP 刷写“静默失败”

- DoIP 基于 IP：UDP/TCP 13400；先确认车辆发现/路由激活，再看诊断消息。
- 静默失败常见于：请求发出但 ECU 没回、路由激活未通过、测试仪等待 P2 超时、VLAN 不通。
- 看路由激活响应与诊断消息：成功/拒绝码决定能否继续；payload type 区分诊断消息、ACK、NACK，NACK 会带原因码。
- 只抓到测试仪侧、没抓到 ECU 侧时，不能证明 ECU 收到；补一个镜像点或 ECU 侧抓包。
- 判据：有请求无 ACK/NACK → ECU/链路；有 NACK → 按原因码查；TCP 都建不上 → IP/VLAN/防火墙。

### 3.6 场景四：MQTT 掉线

- 看断线前最后几包：DISCONNECT、TCP RST、FIN，还是直接没有包。
- 周期性掉线（如每 5 分钟）优先怀疑 NAT/防火墙空闲超时小于 keepalive。
- 相同 client ID 重复登录会把旧连接踢掉；两端抓包能看到“新连接建立、旧连接 RST”。
- Wi-Fi/蜂窝切换会表现为重传、RST、DNS 重查；平台侧大量重连而设备侧只发一次时，查中间设备限流或拦截。

### 3.7 场景五：HTTP 接口超时

- 先量三段：TCP 建链、TLS 握手、首字节/完整响应；建链慢查 DNS/SYN 重传/NAT/防火墙，TLS 慢查证书链/OCSP/服务端。
- 请求发出后长时间无响应：平台处理慢、后端依赖、代理超时；看平台侧是否收到。
- 大 POST 卡住：MTU/PMTUD 黑洞、分片被丢、代理限制；小请求正常不代表大请求正常。
- 4xx/5xx 不是“网络超时”，要把 HTTP 状态码和响应体一起留证。

## 4. 常见问题与注意事项

| 问题 | 表现 | 处理 |
|---|---|---|
| TLS 内容不可见 | 只有握手和密文 | 看 SNI/证书/告警/时序；解密需密钥和授权，不要默认能看明文 |
| 抓包点不对 | 一端“什么都没收到” | 换镜像口/设备侧；确认 VLAN、NAT、单播是否可见 |
| 网卡 offload | 抓到大包、校验和错误 | 抓包时临时关 TSO/GSO/LRO，记录改动并恢复 |
| 时间不同步 | 两端时间差几秒到几分钟 | 用 NTP/PTP；没有就按共同事件做相对时间 |
| pcap 截断 | 应用层字段缺失 | 用 `-s 0`；检查 Wireshark 的“Packet size limited”提示 |
| VLAN Tag 丢失 | 看不到 802.1Q | 用 `-e`；确认网卡/镜像是否剥离 Tag |
| 权限/丢包 | `permission denied` 或大量 dropped | 用 sudo/capability；加缓冲、缩过滤、换盘 |
| 隐私泄露 | pcap 含账号、token、VIN | 脱敏后再共享；原始文件按授权范围流转 |

- 需要临时关 offload 时可用 `ethtool -K <if> tso off gso off lro off`，抓完恢复；不同驱动支持的项不同。
- 先记录再抓，一次只改一个变量；同时换网线、改 VLAN、重启平台，无法归因。
- 不要在生产网络抓无关流量；只在授权范围和必要时间内抓。
- 不要把“Wireshark 能解码”当成“协议正确”，也不要把“没有抓到”当成“没有发送”；先证明抓包点能看到这条流。

## 5. 自检题

1. 同一条“平台没收到上报”，设备端和平台端同时抓包，如何用握手和最后一条包定界？
   提示：看 SYN/SYN-ACK 是否双向、请求是否到达、响应是否回程，最后一条包在哪端消失。

2. `tcpdump -i eth0 -nn -s 0 -w a.pcap 'tcp port 443'` 每个参数做什么？为什么不能直接用显示过滤代替 BPF？
   提示：`-i` 接口、`-nn` 不解析、`-s 0` 全帧、`-w` 落盘；BPF 在内核态先裁剪，显示过滤在解码后。

3. 为什么 HTTPS 抓包里看不到请求内容？如何证明是证书/SNI 问题而不是“平台没收到”？
   提示：TLS 加密应用数据；看 ClientHello 的 SNI、Certificate、Alert，以及平台侧是否有握手。

4. 交付一份可复现的 pcap 证据，至少包含哪些元数据？
   提示：版本、抓包点、过滤表达式、时间源、复现步骤、成功对照、脱敏说明。

## 6. 参考

- tcpdump 手册（参数、轮转、权限）：<https://www.tcpdump.org/manpages/tcpdump.1.html>
- pcap-filter 过滤语法：<https://www.tcpdump.org/manpages/pcap-filter.7.html>
- Wireshark 用户指南（抓包、过滤、TCP 分析）：<https://www.wireshark.org/docs/wsug_html_chunked/>
- Wireshark 显示过滤字段参考：<https://www.wireshark.org/docs/dfref/>
- tshark 手册（字段提取、统计、Follow）：<https://www.wireshark.org/docs/man-pages/tshark.html>

站内延伸：[车载以太网测试](<../bus-protocols/10-以太网测试(ethernet-testing).md>)、[Linux 网络与传输](<../linux/07-网络与传输(network-and-transfer).md>)。
