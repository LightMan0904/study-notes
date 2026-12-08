# 车载总线术语速查

> 配合 [README](README.md) 使用；只收 CAN / CAN FD、LIN、车载以太网、UDS/DoIP、SOME/IP 的入门术语。

| 术语 | 全称 / 中文 | 一句话解释 | 测试关注点 |
|---|---|---|---|
| CAN | Controller Area Network | 多主、差分、广播式总线，经典 CAN 最高 1 Mbps | 终端、仲裁、错误帧、采样点 |
| CAN FD | CAN with Flexible Data-rate | 载荷 0–64 B，数据段可变速率，最高 8 Mbps | BRS、DLC、CRC17/21、ISO/non-ISO |
| ID | Identifier | 帧标识符；标准 11 位、扩展 29 位；数值越小优先级越高 | 仲裁优先级、DBC 映射 |
| DLC | Data Length Code | 4 位长度码；经典 CAN 0–8，FD 9–15 映射到 12–64 | 长度与 DLC 编码是否一致 |
| RTR | Remote Transmission Request | 远程帧标志；FD 不支持远程帧 | 远程帧请求/响应 |
| SOF | Start of Frame | 帧起始，1 位显性 | 帧边界、触发/解码 |
| CRC | Cyclic Redundancy Check | 经典 15 位，FD 17/21 位 | CRC 错误、错误帧 |
| ACK | Acknowledge | 接收方在 ACK 槽拉显性表示收到 | ACK 错误、单节点收发 |
| 位填充 | Bit Stuffing | 连续 5 个相同位后插入 1 个相反位，接收端去掉 | 位填充错误、6 个相同位判错 |
| 终端电阻 | Termination Resistor | 高速 CAN 总线两端各 120Ω，断电测约 60Ω | 只接一端、漏接、阻值漂移 |
| 采样点 | Sample Point | 位时间内读取总线电平的位置，常见 75%–87.5% | 全网一致、FD 数据段采样点 |
| TEC | Transmit Error Counter | 发送错误计数器 | ≥96 警告、≥128 被动、>255 Bus-Off |
| REC | Receive Error Counter | 接收错误计数器 | 被动阈值、错误恢复 |
| Error Active | 错误主动 | TEC/REC <128，可发主动错误帧（6 位显性） | 正常节点状态 |
| Error Passive | 错误被动 | TEC 128–255 或 REC 达到 128，只能发被动错误帧（6 位隐性） | 不影响总线但通信能力下降 |
| Bus-Off | 总线关闭 | TEC>255，节点脱离总线 | 恢复条件、故障隔离 |
| ISO-TP | ISO 15765-2 Transport Protocol | CAN 上的分段传输层 | 流控、BS/STmin、序列号、超时 |
| SF | Single Frame | 单帧，短报文一帧传完 | 经典 CAN ≤7 B；FD 可更长 |
| FF | First Frame | 多帧传输的第一帧，携带总长度 | FF_DL、首帧数据 |
| CF | Consecutive Frame | 连续帧，携带序号 SN | 序号回绕、丢帧 |
| FC | Flow Control Frame | 接收端告诉发送端怎么发 | CTS/WAIT/OVFLW、BS、STmin |
| BS | Block Size | 一次流控允许连续发送的帧数 | 0=不再等待后续 FC，一次发完剩余 CF；块间等待 |
| STmin | Separation Time Minimum | 连续帧最小间隔 | 0–127 ms 或 100–900 µs 编码 |
| UDS | Unified Diagnostic Services | ISO 14229 统一诊断服务 | 会话、安全访问、NRC、刷写 |
| DID | Data Identifier | 0x22/0x2E 读写的标识符 | DID 支持性、长度、权限 |
| NRC | Negative Response Code | 7F + SID + NRC 的否定响应码 | 0x78、0x7F、0x22 等分支 |
| DTC | Diagnostic Trouble Code | 故障码 | 0x19 读取、0x14 清除、状态位 |
| DoCAN | UDS on CAN | UDS 跑在 CAN 上；ISO 14229-3 + ISO 15765-2 | 传输层、诊断 ID、NRC |
| DoIP | Diagnostics over IP | UDS 跑在 IP 上；ISO 13400-2 | 13400 端口、发现、路由激活 |
| LIN | Local Interconnect Network | 低成本单线子网，1–20 kbps，单主多从 | 调度表、PID、校验和、睡眠 |
| PID | Protected Identifier | LIN 6 位帧 ID + 2 位奇偶校验 | 奇偶错误、帧 ID 映射 |
| LDF | LIN Description File | LIN 网络描述文件 | 节点、帧、信号、调度表 |
| 调度表 | Schedule Table | 主节点按表轮询各帧的时序安排 | 时隙、抖动、主节点失效 |
| 校验和 | Checksum | LIN classic（仅数据）/ enhanced（PID+数据） | 诊断帧 0x3C/0x3D 用 classic |
| 100BASE-T1 | IEEE 802.3bw | 单对双绞线、100 Mbps、全双工、约 15m | 主从、链路、PHY、EMC |
| 1000BASE-T1 | IEEE 802.3bp | 单对双绞线、1 Gbps、约 40m | PHY、带宽、TSN、EMC |
| PHY | Physical Layer | 以太网物理层收发器 | 主从配置、链路、眼图、线缆 |
| VLAN | Virtual LAN（802.1Q） | 用标签划分虚拟局域网 | 标签、PVID、隔离、抓包 |
| TSN | Time-Sensitive Networking | 以太网确定性增强（802.1AS/Qbv/Qav 等） | 时间同步、时延/抖动、整形 |
| gPTP | generalized Precision Time Protocol | 802.1AS 时间同步 | 主从时钟、同步精度、失步 |
| SOME/IP | Scalable service-Oriented MiddlewarE over IP | 车内 ECU 的面向服务中间件 | 服务发现、方法/事件、序列化 |
| SOME/IP-SD | SOME/IP Service Discovery | 服务发现：Offer/Find/Subscribe | 服务上线、订阅、TTL |
| Method | 方法 | RPC 调用，有请求/响应 | 调用超时、错误码、接口版本 |
| Event | 事件 | 服务端主动推送/订阅通知 | 订阅、丢失、通知周期 |
| Field | 字段 | get/set/subscribe 三合一的属性 | 读写权限、通知、版本 |
| Gateway | 网关 | 总线/协议之间的转换与路由 | 转换、时延、诊断路由、唤醒 |
