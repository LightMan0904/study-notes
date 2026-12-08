# DoIP 诊断传输：车辆发现、路由激活与 UDS over IP

> 更新：2026-12-08 ｜ 标签：DoIP、ISO 13400-2、UDS、车载以太网、诊断测试 ｜ 适用：车载总线测试 / 复习

## 1. 这一篇讲什么

DoIP（Diagnostics over Internet Protocol）解决的是「诊断仪怎样通过 IP 网络找到车辆、建立诊断通道，并把 UDS 报文送到某个 ECU」。它定义传输、寻址、连接管理和错误处理，不定义具体的诊断服务。

- 先分清三层：UDS 是应用层诊断协议，DoIP 是诊断传输层，TCP/UDP + IP 是承载。
- 本文主线：DoIP 实体与端口 → 通用头 → 逻辑地址 → 车辆发现 → 路由激活 → 诊断报文 → alive check。
- 重点放在测试视角：正常流程、否定场景、抓包点、判据和证据。
- TLS、防火墙、IP 自动配置等可选能力只做提示，细节以标准和项目配置为准。
- 不把 DoIP 与 SOME/IP 混在一起：前者是车外诊断通道，后者是车内服务通信。

一句话：DoIP 是 UDS 的「以太网运输层」，不是 UDS 的替代品。

## 2. 核心内容

### 2.1 角色与两个 13400

| 角色 | 常见称呼 | 主要职责 |
|---|---|---|
| 诊断仪 | client DoIP entity / tester | 发现车辆、建立 TCP、发起路由激活、发送 UDS、接收响应 |
| 车辆侧 DoIP 实体 | server DoIP entity | 响应发现、管理 TCP 连接、校验逻辑地址、路由诊断报文 |
| 边缘节点 / 网关 | edge node / gateway | 连接外部诊断网络与车内网络，必要时做 DoIP 与 DoCAN 等协议转换 |
| 目标 ECU | sub-component | 真正执行 UDS 服务；可能没有独立 IP，只暴露一个逻辑地址 |

| 承载 | 端口 | 主要用途 | 关键点 |
|---|---|---|---|
| UDP | 13400 | 车辆识别请求、车辆公告/识别响应、部分状态查询 | 无连接、可广播/组播，发现阶段可能丢包 |
| TCP | 13400 | 路由激活、诊断报文、alive check | 面向字节流，路由激活按 TCP 连接生效 |

两个 13400 不冲突：一个是 UDP，一个是 TCP。只抓 TCP 会漏掉发现阶段；只抓 UDP 又看不到诊断会话。

较新版本的 ISO 13400-2 还定义了 TLS 等安全能力，其部署方式、端口和证书体系以标准版本和项目配置为准。

### 2.2 通用头：8 个字节先看什么

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| 0 | 1 | Protocol Version | 常见 0x02 或 0x03，具体对应哪个标准版本以项目为准 |
| 1 | 1 | Inverse Protocol Version | 等于 `version ^ 0xFF`，用于版本校验 |
| 2 | 2 | Payload Type | 大端序，决定后面的载荷怎么解析 |
| 4 | 4 | Payload Length | 大端序，只算 8 字节头之后的 payload 字节数 |

```text
02 FD 00 01 00 00 00 00
│  │  │     └─ payload length = 0
│  │  └──── payload type = 0x0001 (vehicle identification request)
│  └─────── inverse version = 0xFD (0x02 ^ 0xFF)
└────────── protocol version = 0x02
```

上图只示意字段关系，不是实际抓包日志。

- 版本或反码不匹配时，接收方通常会丢弃报文，或回一条通用头否定应答（Generic DoIP header NACK）。
- `payload length` 不是整帧长度；整帧长度等于 8 加 payload length。
- TCP 上必须「先读满 8 字节头，再按长度读满 payload」。一次 `recv` 可能只拿到半个头，也可能一次拿到多条报文。
- UDP 上一条报文通常在一个 datagram 内，但仍要检查长度、截断和来源地址。
- 长度字段合法不代表内容合法；payload type 与长度、连接类型不匹配时仍应报错。

### 2.3 常见 payload type

| 名称 | 常用编号 | 常用承载 | 作用 |
|---|---:|---|---|
| 车辆识别请求 | 0x0001 | UDP | 诊断仪询问「谁在线」 |
| 带 EID 的车辆识别请求 | 0x0002 | UDP | 按实体标识定向询问 |
| 带 VIN 的车辆识别请求 | 0x0003 | UDP | 按 VIN 定向询问 |
| 车辆公告 / 车辆识别响应 | 0x0004 | UDP | 车辆主动公告或应答，携带 VIN、逻辑地址、EID/GID 等信息 |
| 路由激活请求 | 0x0005 | TCP | 请求把测试仪逻辑地址绑定到当前 TCP 连接 |
| 路由激活响应 | 0x0006 | TCP | 返回激活结果、测试仪/实体逻辑地址 |
| alive check 请求 | 0x0007 | TCP | 检查对端连接是否仍然存活 |
| alive check 响应 | 0x0008 | TCP | 对 alive check 的应答 |
| 实体状态请求 | 0x4001 | UDP | 查询节点类型、并发 socket 数、最大数据尺寸等 |
| 实体状态响应 | 0x4002 | UDP | 返回实体能力与当前状态 |
| 诊断电源模式请求 | 0x4003 | UDP | 查询诊断相关电源状态 |
| 诊断电源模式响应 | 0x4004 | UDP | 返回电源模式信息 |
| 诊断报文 | 0x8001 | TCP | 源/目标逻辑地址 + UDS 数据 |
| 诊断报文肯定应答 | 0x8002 | TCP | DoIP 层已接收/路由，不等于 UDS 执行成功 |
| 诊断报文否定应答 | 0x8003 | TCP | 地址、长度、资源或路由失败 |

上表编号按公开资料整理；不同标准版本可能有新增或调整，最终以 ISO 13400-2 对应版本和项目诊断规范为准。实体状态和电源模式查询常见走 UDP，不应发在 TCP 诊断连接上；通用头否定应答常用 0x0000，具体结构也以标准为准。

### 2.4 逻辑地址与诊断报文

DoIP 诊断报文的核心结构很短：

| 字段 | 长度 | 说明 |
|---|---:|---|
| Source Address（SA） | 2 | 发送方逻辑地址，测试仪请求时通常是测试仪地址 |
| Target Address（TA） | 2 | 接收方逻辑地址，指向目标 ECU 或网关 |
| UDS Data | N | 完整 UDS 请求或响应，不含 ISO-TP 的 PCI 字节 |

- 逻辑地址是 16 位诊断寻址标识，不是 IP 地址，也不是 CAN ID。
- 响应方向会交换 SA/TA；抓包时要确认「响应里的 SA 是否等于请求里的 TA」。
- DoIP 实体要校验 SA 是否已通过路由激活、TA 是否可达；未知地址通常导致否定应答或无响应。
- 网关后面可能挂多个 ECU，逻辑地址用于区分它们；同一个 IP 上可以有多个逻辑地址。
- `0x8002` 只是 DoIP 层的肯定应答，`0x7F` 是 UDS 的否定响应，二者层次不同。

### 2.5 一次完整会话

```text
[上电 / 插入诊断仪]
        │
        ▼
UDP 13400：Vehicle Identification Request（可选带 EID/VIN）
        │
        ▼
UDP 13400：Vehicle Announcement / Identification Response
        │         （VIN、逻辑地址、EID/GID、further action 等）
        ▼
TCP 13400：三次握手，建立连接
        │
        ▼
TCP：Routing Activation Request（测试仪 SA、activation type）
        │
        ▼
TCP：Routing Activation Response（0x10 成功，或其他拒绝码）
        │
        ▼
TCP：Diagnostic Message 0x8001（SA/TA + UDS 请求）
        │
        ├── 0x8002 肯定应答（传输层）
        └── 0x8001 UDS 响应，或 0x8003 否定应答
        │
        ▼
Alive Check / TCP 关闭 / 超时重连
```

1. 链路和 IP 先通：地址可静态配置，也可由 DHCP、AutoIP 等机制分配，以项目为准。
2. 发现阶段：诊断仪发车辆识别请求，车辆回公告/识别响应；车辆也可能在链路 up 后主动公告。
3. 建 TCP：连接车辆 DoIP 实体的 13400 端口；并发 socket 数受实体能力限制。
4. 路由激活：把测试仪 SA 绑定到这条 TCP 连接，并声明激活类型；成功后才允许发诊断报文。
5. 诊断交换：先做一条最简单的 UDS 服务，例如 `10 03`、`22` 读一个通用 DID、`3E 00`，确认链路和会话都正常。
6. 保活：任一侧可发 alive check，对端回响应；超时无响应时关闭连接。
7. 关闭与重连：TCP 断开后，原路由激活失效；重连后必须重新做路由激活。

### 2.6 路由激活响应码

| 响应码 | 含义 | 常见原因 | 测试动作 |
|---:|---|---|---|
| 0x00 | 未知源地址 | SA 不在车辆允许表内，或地址写错 | 核对诊断规范中的 tester SA |
| 0x01 | 并发 TCP socket 已满 | 旧连接未释放、多个测试仪同时占用 | 关闭空闲连接，检查实体状态响应 |
| 0x02 | 当前连接已激活，但 SA 与登记值不一致 | 同一 TCP 连接上换了 SA | 一条连接只用一个 SA，或重建连接 |
| 0x03 | SA 已登记在另一条 TCP 连接 | 重复建链、旧连接残留 | 复用已有连接，或先断旧连接 |
| 0x04 | 缺少认证 | 需要安全访问、证书或认证回调未通过 | 检查安全激活流程和配置 |
| 0x05 | 车辆侧确认被拒绝 | 策略、资源或确认回调拒绝 | 查车辆侧诊断状态和确认策略 |
| 0x06 | 不支持的激活类型 | activation type 与车辆配置不匹配 | 核对标准/项目定义的激活类型 |
| 0x07 | 要求加密连接 | 实体要求 TLS，当前是明文 TCP | 启用安全连接，或改用允许明文的端口配置 |
| 0x10 | 激活成功 | 正常路径 | 继续发诊断报文 |
| 0x11 | 激活成功，但仍需后续确认 | 部分版本/实现的确认流程 | 按标准完成确认后再判断可用性 |

只列常见值；完整编码、保留位和版本差异以 ISO 13400-2 为准。排障时不要只记录「激活失败」，要把响应码、SA、activation type 和 TCP 五元组一起留下。

### 2.7 最大长度与分段

- 通用头的长度字段是 4 字节，理论上可表达很大的 payload，但实际上限受 TCP 缓冲、实体资源和实现限制。
- 实体状态响应里可能带一个可选的 `max data size`，表示该实体能接收的最大 DoIP 报文；常见实现会给出 16 MiB 量级，但这不是所有项目都相同的固定值。
- DoIP 没有 CAN ISO-TP 那种 FF/CF/FC 分段。TCP 负责字节流的分段、重传和顺序，DoIP 负责消息边界。
- 单条 UDS 数据过大时，通常由 UDS 层分块完成（例如下载/上传类服务按块传输），块大小由项目定义。
- 超过实体能力时，常见表现是诊断否定应答（消息过大）或连接被关闭；具体行为以标准和实现为准。
- 测试记录至少要有：DoIP payload length、UDS 数据长度、TCP 分段情况、是否出现重传/零窗口。

### 2.8 DoIP 与 DoCAN 对比

| 维度 | DoIP | DoCAN |
|---|---|---|
| 承载 | Ethernet / IP；UDS 诊断走 TCP 13400，发现/状态走 UDP 13400 | CAN 或 CAN FD，配合 ISO-TP（ISO 15765-2） |
| 寻址 | IP + 端口 + DoIP 逻辑地址（SA/TA） | CAN ID，配合 ISO-TP 寻址与地址扩展 |
| 单帧/块大小 | 由 DoIP 长度字段、实体最大数据尺寸和 UDS 分块决定 | 经典 CAN 每帧 8 字节，CAN FD 最多 64 字节，靠 ISO-TP 分段 |
| 连接建立 | UDP 发现 → TCP 连接 → 路由激活 | 链路 up 即可通信，无 DoIP 式连接建立 |
| 典型用途 | 高带宽诊断、刷写、网关统一诊断入口 | 传统 ECU 诊断、低带宽场景、CAN 子网内部诊断 |

两者都能承载 UDS，差别在运输层。同一网络架构可能同时提供 DoIP 和 DoCAN 入口，但超时、并发和错误行为不一定完全一致，测试不能简单复用判据。

## 3. 测试视角

| 测试项 | 方法 | 判据 | 证据 |
|---|---|---|---|
| 车辆发现 | 发 UDP 车辆识别请求，或被动监听公告 | 收到合法响应，VIN/逻辑地址/EID 可解析 | pcap、源/目的 IP、响应时间 |
| 路由激活正常 | TCP 连接后发激活请求 | 收到 0x10，后续诊断可用 | pcap、响应码、SA |
| 路由激活异常 | 改错 SA、用错 activation type、重复连接 | 返回对应拒绝码，不误放行 | pcap、负向用例配置 |
| 未激活直接诊断 | 跳过路由激活，直接发 0x8001 | 被拒绝、无响应或连接关闭，且不产生 UDS 响应 | pcap、实体日志 |
| UDS over DoIP | 发 `10 03`、`22`、`3E 00` 等通用服务 | 收到正确的 UDS 正/负响应，SA/TA 正确 | pcap、UDS 解码 |
| 最大长度/分段 | 逐级增大 payload，观察 NACK 或断开 | 边界与实体声明一致，不出现半包/错位 | pcap、长度统计、超时记录 |
| alive check | 一侧发 0x0007，另一侧回 0x0008 | 正常应答；无应答时按配置超时关闭 | pcap、时间差 |
| TCP 断开/重连 | 中途断链、RST、拔线，再重连 | 能检测断开；重连后重新激活，不沿用旧状态 | pcap、重连时序 |
| 错误逻辑地址 | 改 TA 为未配置地址 | 返回 0x8003 或明确无路由，不串到其他 ECU | pcap、NACK 原因 |
| 并发连接 | 多测试仪/多 socket 同时激活 | 不超过实体能力，拒绝行为可解释 | 实体状态响应、pcap |

抓包建议用 TEST-NET 地址段，例如测试仪 `192.0.2.10/24`、车辆实体 `192.0.2.20/24`，避免与真实车辆或办公网络冲突。

```bash
# Linux 抓包示例：接口名、过滤器按实际环境替换
sudo tcpdump -i eth0 -nn -s 0 -w doip.pcap 'port 13400'

# 只看 UDP 发现，或只看 TCP 会话
sudo tcpdump -i eth0 -nn -s 0 -w doip-udp.pcap 'udp port 13400'
sudo tcpdump -i eth0 -nn -s 0 -w doip-tcp.pcap 'tcp port 13400'
```

Wireshark 显示过滤常用：

```text
doip
udp.port == 13400
tcp.port == 13400
doip.type == 0x0001
doip.type == 0x0005
doip.response_code != 0x10
tcp.analysis.retransmission
```

- 先看 UDP 发现，再看 TCP 三次握手，再看路由激活，最后才看 `0x8001` 里的 UDS。
- `doip`、`someip` 是 Wireshark 显示过滤，不是 tcpdump 的 BPF 语法；tcpdump 用端口和协议过滤。
- 每条证据记录：抓包点、时间源、源/目的 IP、SA/TA、payload type、响应码、结果。
- 负向用例至少覆盖：错误 SA、跳过激活、错误 TA、TCP 中途断开、超时、重复激活。
- 判断是否通过不能只看 `ping` 或 TCP 建链成功，必须落到 UDS 响应或明确的 DoIP 否定应答。

## 4. 常见误区

- 把 DoIP 当成 UDS 的替代品。DoIP 只负责运输，诊断服务和否定响应仍由 UDS 定义。
- 认为 TCP 连上就能诊断。没有路由激活，或 SA 未登记，诊断报文仍可能被拒绝。
- 只抓 TCP 13400，忽略 UDP 13400 的发现/公告，导致「为什么找不到车」无法解释。
- 把 13400 只当 TCP 端口，或只当 UDP 端口。发现和诊断会话用的是两种承载。
- 把 `0x8002` 肯定应答当作 UDS 正响应。前者只是 DoIP 层接收/路由确认。
- 用一次 `recv` 的返回长度当一条 DoIP 报文。TCP 是字节流，必须按 8 字节头 + payload length 组帧。
- 把「16 MiB」当成所有项目的固定最大长度。实际值看实体状态响应和项目配置。
- 忽略路由激活是按 TCP 连接生效的；重连后直接复用旧状态，容易出现随机失败。

## 5. 自检题

1. DoIP 为什么同时使用 UDP 13400 和 TCP 13400？各自负责什么？
   提示：一个负责发现/公告，一个负责会话、激活和诊断。

2. 路由激活的作用是什么？收到 0x10 之外的响应码时，你会先查什么？
   提示：把 SA 绑定到 TCP 连接；再查地址、socket、认证、激活类型。

3. TCP 已连接但诊断请求没有响应，按什么顺序排查？
   提示：先看路由激活，再看 0x8001/0x8002/0x8003，再看 UDS 0x7F，最后看 alive check。

4. 如何理解 DoIP 的「最大报文长度」和「分段」？
   提示：4 字节长度、实体 max data size、TCP 字节流、UDS 分块四个层面分开看。

5. 为什么不能把 DoIP 的肯定应答当成 UDS 正响应？
   提示：一个在传输/路由层，一个在应用层；层次不同，失败原因也不同。

## 6. 参考

- ISO 13400-2:2025（现行版，替代 2019 版）：<https://www.iso.org/standard/87961.html>
- Wireshark DoIP 显示过滤字段：<https://www.wireshark.org/docs/dfref/d/doip.html>
- AUTOSAR SWS Diagnostic over IP（公开规范，可对照实现行为）：<https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_DiagnosticOverIP.pdf>
- tcpdump/libpcap 过滤器语法：<https://www.tcpdump.org/manpages/pcap-filter.7.html>
- RFC 5737（TEST-NET 文档地址段）：<https://www.rfc-editor.org/rfc/rfc5737>
