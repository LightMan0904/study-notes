# SOME/IP 服务通信：方法、事件、字段与服务发现

> 更新：2026-12-08 ｜ 标签：SOME/IP、SOME/IP-SD、AUTOSAR、车载以太网、面向服务 ｜ 适用：车载总线测试 / 复习

## 1. 这一篇讲什么

SOME/IP（Scalable service-Oriented MiddlewarE over IP）是车载以太网上常用的面向服务中间件，由 AUTOSAR 规范化；COVESA 生态中也有开源实现和相关资料。它让 ECU 之间以「服务」为单位调用方法、发布事件、读写字段，而不是只发原始报文。

- 三种交互：Method（远程调用）、Event（订阅后通知）、Field（get/set/subscribe 的组合）。
- 两套协议要分开看：SOME/IP 消息协议，以及 SOME/IP-SD 服务发现协议。
- 本文按「服务模型 → 消息头 → 消息类型 → SD → 序列化 → 与 DoIP 的区别」展开。
- 测试重点：服务能否被发现、能否订阅、请求/响应是否配对、版本和序列化是否一致。
- 服务 ID、实例 ID、端口、接口版本都由项目接口定义决定，本文不绑定具体项目。

一句话：SOME/IP 管「车内服务怎么调用」，DoIP 管「车外诊断仪怎么把 UDS 送进来」，两者都在以太网上，但解决的问题不同。

## 2. 核心内容

### 2.1 服务模型：Method、Event、Field

| 概念 | 交互方向 | 语义 | 常见消息类型 |
|---|---|---|---|
| Method | 客户端 → 服务端，可等待响应 | 一次远程过程调用，有请求和响应 | REQUEST / RESPONSE，或 REQUEST_NO_RETURN |
| Event | 服务端 → 客户端 | 服务端在状态变化时主动通知，客户端需先订阅 | NOTIFICATION |
| Field | 双向，按接口定义组合 | 一个可读、可写、可订阅的数据项 | getter/setter 用 Method，变化通知用 Event |

- Field 不是一种独立的消息类型，而是接口建模概念：读字段对应 getter 方法，写字段对应 setter 方法，订阅变化对应 notifier 事件。
- 一个 Field 可以只有 getter，也可以同时有 getter/setter/notifier，具体看接口定义。
- Method 可以是「有响应」的 REQUEST，也可以是「发了不管」的 REQUEST_NO_RETURN。
- Event 和 Field 的通知都是单向的，接收方不应回复 RESPONSE。
- 常见 Method ID 划分是：方法用 `0x0000–0x7FFF`，事件用 `0x8000–0xFFFE`，`0xFFFF` 保留；最终以接口定义和标准版本为准。
- Service ID 标识服务类型；同一个服务可以有多个实例，实例信息主要由 SD 的 Instance ID 和 Endpoint 区分，SOME/IP 报文头本身不带 Instance ID。

### 2.2 消息头：16 字节固定部分

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| 0 | 4 | Message ID | 高 16 位 Service ID，低 16 位 Method/Event ID |
| 4 | 4 | Length | 从 Request ID 开始到 payload 结束的字节数，等于 `8 + payload length` |
| 8 | 4 | Request ID | 高 16 位 Client ID，低 16 位 Session ID |
| 12 | 1 | Protocol Version | 常见 0x01，表示 SOME/IP 协议版本 |
| 13 | 1 | Interface Version | 服务接口主版本，由接口定义决定 |
| 14 | 1 | Message Type | 请求、响应、通知、错误等 |
| 15 | 1 | Return Code | 响应/错误里的结果码；请求里通常为 0x00 |
| 16 | N | Payload | 按接口定义序列化后的参数 |

```text
Message ID (4)
├─ Service ID (2)
└─ Method / Event ID (2)
Length (4) = 8 + payload length
Request ID (4)
├─ Client ID (2)
└─ Session ID (2)
Protocol Version (1) | Interface Version (1)
Message Type (1)     | Return Code (1)
Payload (N)
```

- 多字节字段按网络字节序（大端）传输；解析时不要按主机小端直接强转。
- `Length` 不包含 Message ID 和 Length 自身，最小值为 8（空 payload）。
- Request ID 用于把响应和请求配对：RESPONSE/ERROR 必须回显请求的 Request ID。
- Client ID 区分客户端，Session ID 由客户端递增；回绕和并发行为按实现/项目约定。
- Protocol Version 与 Interface Version 不是一个东西：前者是 SOME/IP 协议版本，后者是服务接口版本。
- 同一个 Service ID 下，Method ID 和 Event ID 共用 16 位编号空间，靠接口定义区分语义。

### 2.3 Message Type 与 Return Code

| 值 | 名称 | 含义 | 是否期望响应 |
|---:|---|---|---|
| 0x00 | REQUEST | 方法调用，等待响应 | 是，回 RESPONSE 或 ERROR |
| 0x01 | REQUEST_NO_RETURN | 方法调用，不等待响应 | 否 |
| 0x02 | NOTIFICATION | 事件/字段变化通知 | 否 |
| 0x80 | RESPONSE | 方法响应 | 否，它本身就是响应 |
| 0x81 | ERROR | 方法错误响应 | 否 |

- `0x20` 是 SOME/IP-TP 标志位，不是独立的基础消息类型。带 TP 的请求可能是 `0x20`，带 TP 的响应可能是 `0xA0`。
- 判断基础类型时先看 TP 位：`base = type & ~0x20`，再按 0x00/0x01/0x02/0x80/0x81 解释。
- REQUEST_NO_RETURN 和 NOTIFICATION 不应收到 RESPONSE；收到就属于异常。
- SOME/IP-TP 用于把较大的 payload 分段传输，TP 头里带偏移和「还有后续段」标志；重组失败要能报错。
- TCP 自己的分段和 SOME/IP-TP 不是一回事：前者是字节流传输，后者是应用消息分片。

| Return Code | 名称 | 常见含义 |
|---:|---|---|
| 0x00 | E_OK | 成功 |
| 0x01 | E_NOT_OK | 一般失败 |
| 0x02 | E_UNKNOWN_SERVICE | 服务 ID 未知 |
| 0x03 | E_UNKNOWN_METHOD | 方法/事件 ID 未知 |
| 0x04 | E_NOT_READY | 服务暂未就绪 |
| 0x05 | E_NOT_REACHABLE | 服务不可达 |
| 0x06 | E_TIMEOUT | 处理超时 |
| 0x07 | E_WRONG_PROTOCOL_VERSION | 协议版本不匹配 |
| 0x08 | E_WRONG_INTERFACE_VERSION | 接口版本不匹配 |
| 0x09 | E_MALFORMED_MESSAGE | 反序列化失败/报文格式错误 |
| 0x0A | E_WRONG_MESSAGE_TYPE | 消息类型不符合接口定义 |

上表是常用基础返回码；后续版本或厂商扩展以 SOME/IP 规范和项目接口定义为准。REQUEST、REQUEST_NO_RETURN、NOTIFICATION 的 Return Code 通常填 0x00，只有 RESPONSE/ERROR 才承载有意义的错误码。

### 2.4 SOME/IP-SD：服务发现

SOME/IP-SD 解决「客户端怎么知道服务在哪个 IP、哪个端口、哪个实例上」。它默认使用 30490 端口，常见方式是 UDP 组播；是否使用 TCP 承载以标准版本和项目配置为准。

SD 消息的简化结构：

| 字段 | 长度 | 说明 |
|---|---:|---|
| Flags | 1 | 包含 Reboot、Unicast 等标志 |
| Reserved | 3 | 保留 |
| Entries Array Length | 4 | 后面 entries 的字节数 |
| Entries | N × 16 | 查找、提供、订阅等条目 |
| Options Array Length | 4 | 后面 options 的字节数 |
| Options | 可变 | Endpoint、组播、配置等附加信息 |

| Entry | 常用 type | 方向 | 作用 |
|---|---:|---|---|
| FindService | 0x00 | 客户端 → 网络 | 查找某个服务/实例 |
| OfferService | 0x01 | 服务端 → 网络 | 公告服务、实例、Endpoint 和 TTL |
| SubscribeEventgroup | 0x06 | 客户端 → 服务端 | 订阅一个事件组 |
| SubscribeEventgroupAck | 0x07 | 服务端 → 客户端 | 接受订阅，返回 TTL 等 |

- StopOfferService 和 StopSubscribeEventgroup 常用「同一 entry、TTL=0」表达，不一定是新的 entry type。
- Entry 里通常通过 index/count 引用 Options，不是把 IP、端口直接写在 entry 里。
- 常见 Option：Configuration（0x01）、Load Balancing（0x02）、IPv4 Endpoint（0x04）、IPv6 Endpoint（0x06）、IPv4 Multicast（0x14）、IPv6 Multicast（0x16）、IPv4 SD Endpoint（0x24）、IPv6 SD Endpoint（0x26）。
- TTL 是租约：Offer 和 Subscribe 都有有效期，过期前要刷新；TTL=0 表示停止。
- 服务端重启后通常要重新 Offer；客户端也要重新订阅，不能假设旧订阅永久有效。

```text
服务端                                      客户端
   │── OfferService（组播，带 TTL）──────────▶│
   │                                          │
   │◀─ FindService（可选，错过 Offer 时）─────│
   │── OfferService（响应）──────────────────▶│
   │◀─ SubscribeEventgroup ───────────────────│
   │── SubscribeEventgroupAck ───────────────▶│
   │── NOTIFICATION（事件/字段变化）─────────▶│
```

实际流程可能是「先收到 Offer 再订阅」，也可能是「先 Find 再等 Offer」；测试要覆盖两种启动顺序，以及服务重启后的恢复。

### 2.5 序列化与接口版本

- 头部和 payload 都按网络字节序（大端）解释。
- payload 的字段顺序、类型、数组长度、字符串编码由接口定义决定，不能按发送端的内存布局直接 `memcpy`。
- 结构体是否插入对齐填充、按几字节对齐，取决于序列化规则和接口配置；常见按 1/2/4/8 字节边界处理，但不要把它当成所有项目都一样。
- 变长数组、字符串、结构体、联合体都需要长度或类型信息；长度字段与实际 payload 不一致时，接收方应报格式错误。
- Interface Version 是服务接口主版本，调用方和服务端必须匹配；不匹配时常见返回 `E_WRONG_INTERFACE_VERSION`。
- Protocol Version 常见为 0x01；不要把它和 Interface Version 混为一个字段。
- 测试时不能只看「收到了字节」，还要按接口定义解码，确认字段值、数组长度和字节序都正确。

### 2.6 SOME/IP 与 DoIP 的区别

| 维度 | DoIP | SOME/IP |
|---|---|---|
| 定位 | 车外诊断仪到车辆的诊断传输通道 | 车内 ECU 之间的面向服务通信 |
| 承载内容 | UDS 诊断请求/响应 | 方法参数、事件数据、字段值等序列化 payload |
| 寻址 | IP + 13400 + DoIP 逻辑地址（SA/TA） | IP + 端口 + Service ID / Method ID；Instance 由 SD 的 Instance ID/Endpoint 区分 |
| 发现与连接 | UDP 车辆发现、TCP 连接、路由激活 | SOME/IP-SD 的 Offer/Find/Subscribe |
| 典型方向 | 诊断仪 ↔ 网关/ECU | ECU ↔ ECU，或测试工具 ↔ ECU |
| 标准来源 | ISO 13400-2 | AUTOSAR/COVESA 的 SOME/IP 规范 |

两者都跑在车载以太网上，但互不替代。一个 ECU 可以同时支持 DoIP 和 SOME/IP，协议栈、端口和诊断/服务权限通常分开配置。

## 3. 测试视角

| 测试项 | 方法 | 判据 | 证据 |
|---|---|---|---|
| SD Offer | 监听 30490，等待服务端启动 | 收到 Offer，Service/Instance/Endpoint/TTL 可解析 | pcap、SD 解码 |
| SD Find | 客户端主动 FindService | 服务端回 Offer，实例和 Endpoint 正确 | pcap、请求/响应时间 |
| 订阅 | 发 SubscribeEventgroup | 收到 Ack；TTL 合理；拒绝时有明确原因 | pcap、订阅状态 |
| Method 调用 | 发 REQUEST，等待 RESPONSE | Request ID 回显，Return Code 和 payload 正确 | pcap、接口解码 |
| 无返回调用 | 发 REQUEST_NO_RETURN | 不出现 RESPONSE；服务端仍执行动作 | pcap、服务端状态 |
| Event 通知 | 订阅后触发状态变化 | 收到 NOTIFICATION，字段值和周期符合定义 | pcap、时间戳 |
| Field 读写 | getter/setter/notifier 分别验证 | 读回值一致，写入生效，变化能通知 | pcap、读写记录 |
| 错误码 | 发未知方法、错版本、错 payload | 返回对应错误码，不崩溃、不串服务 | pcap、错误码统计 |
| 超时/重连 | 丢包、延迟、断链、服务端重启 | 客户端能超时、重试、重新订阅 | pcap、恢复时间 |
| TP 分段 | 发超过单包容量的 payload | 正确分段/重组，长度和偏移无误 | pcap、重组结果 |
| 版本不匹配 | 改 Interface Version 或 Protocol Version | 明确拒绝或错误码，不误解析 | pcap、负向配置 |

抓包建议使用 TEST-NET 地址段，例如客户端 `192.0.2.30/24`、服务端 `192.0.2.40/24`，端口按项目配置替换。

```bash
# SD 常用 30490；服务数据端口按项目配置替换
sudo tcpdump -i eth0 -nn -s 0 -w someip-sd.pcap 'udp port 30490'
sudo tcpdump -i eth0 -nn -s 0 -w someip.pcap 'port 30490'
```

服务数据端口通常由 SD 的 Endpoint Option 给出；如果不在 30490，需要在过滤器里追加 `or port <服务端口>`。

Wireshark 显示过滤常用：

```text
someip
someip.serviceid == 0x1234
someip.methodid == 0x0001
someip.messagetype == 0x02
someip.returncode != 0x00
someip.tp
udp.port == 30490
```

- 先看 SD，确认服务 ID、实例、Endpoint 和 TTL，再看单播的 SOME/IP 消息。
- 用 Request ID 把请求和响应配对，避免只看「有一来一回」就判通过。
- Event 必须先订阅成功；没有 Ack 就等 NOTIFICATION，通常只会等来超时。
- 版本、序列化和长度错误要单独做负向用例，不要只测正常 payload。
- 故障注入至少覆盖：SD 丢包、订阅过期、服务端重启、TCP 断开、错误 Interface Version、错误 payload 长度。
- 证据要包含 pcap、接口定义版本、服务/实例映射、时间源和测试配置。

## 4. 常见误区

- 把 SOME/IP 当成 DoIP。两者都以太网为载体，但一个面向车内服务，一个面向车外诊断。
- 忽略 SOME/IP-SD，直接抓单播报文。没有 Offer/Find 和订阅，很多通信根本不会发生。
- 把 Event 当 Method，发完通知还等 RESPONSE。NOTIFICATION 是单向的，不应有响应。
- 忽略 Interface Version 和序列化规则，只比较字节长度，导致字段错位却「看起来有响应」。
- 认为 TCP 连接成功就等于服务可用。服务发现、订阅和接口版本都可能独立失败。
- 把 SOME/IP-TP 和 TCP 分段混为一谈。前者是应用消息分片，后者是传输层字节流。
- 忽略 TTL 和续约，服务端已经 StopOffer 或订阅已过期，测试工具还在等通知。
- 用 Wireshark 的 `someip` 显示过滤去做 tcpdump 过滤；BPF 不认识这个协议名。

## 5. 自检题

1. Method、Event、Field 的区别是什么？Field 的 get/set/subscribe 分别对应什么消息？
   提示：Field 是接口建模，getter/setter 用 Method，变化通知用 Event。

2. Message Type 0x00、0x01、0x02、0x80、0x81 分别是什么？TP 位怎么判断？
   提示：先看 0x20 标志，再取基础类型；0x01 和 0x02 不应有响应。

3. SOME/IP-SD 的 OfferService、FindService、SubscribeEventgroup、Ack 各做什么？TTL 有什么用？
   提示：公告、查找、订阅、确认；TTL 是租约，过期要刷新或停止。

4. 为什么 SOME/IP 抓包通常要先看 SD？
   提示：先拿到服务 ID、实例、Endpoint 和订阅关系，才能正确过滤单播消息。

5. DoIP 和 SOME/IP 都跑在以太网上，为什么不能互相替代？
   提示：一个承载 UDS 诊断，一个承载车内服务；寻址、发现和语义都不同。

## 6. 参考

- AUTOSAR SOME/IP Protocol Specification（PRS，公开 PDF）：<https://www.autosar.org/fileadmin/standards/R23-11/FO/AUTOSAR_FO_PRS_SOMEIPProtocol.pdf>
- AUTOSAR SOME/IP Service Discovery Protocol Specification（PRS，公开 PDF）：<https://www.autosar.org/fileadmin/standards/R21-11/FO/AUTOSAR_PRS_SOMEIPServiceDiscoveryProtocol.pdf>
- Wireshark SOME/IP 显示过滤字段：<https://www.wireshark.org/docs/dfref/s/someip.html>
- tcpdump/libpcap 过滤器语法：<https://www.tcpdump.org/manpages/pcap-filter.7.html>
- RFC 5737（TEST-NET 文档地址段）：<https://www.rfc-editor.org/rfc/rfc5737>
