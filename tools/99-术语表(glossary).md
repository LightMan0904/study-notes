# 测试工具术语速查

> 配合 [README](README.md) 使用；收 tcpdump/Wireshark、SecureCRT、CANoe、ZCANPRO 的常用术语。
> 索引/术语表为体例例外，不套“6 个二级标题”的正文模板。

| 术语 | 全称 / 中文 | 一句话解释 | 测试关注点 |
|---|---|---|---|
| pcap | Packet Capture | 经典抓包文件格式 | 抓包点、时间戳、截断 |
| pcapng | PCAP Next Generation | 支持多接口/注释/更多元数据的抓包格式 | 多接口、VLAN、时间精度 |
| BPF | Berkeley Packet Filter | tcpdump 使用的抓包过滤语法 | 过滤写错会漏包 |
| 抓包点 | Capture point | 在哪个接口/交换机镜像/网关上抓 | 不同点看到的流量不同 |
| SPAN / 镜像口 | Switched Port Analyzer | 交换机把某端口流量复制到监控口 | 镜像可能丢包/改 Tag |
| promiscuous | 混杂模式 | 网卡接收所有经过的帧 | 交换机环境下未必能看到全部 |
| 显示过滤 | Display filter | Wireshark 只显示匹配的包 | 与 BPF 语法不同 |
| Follow Stream | 跟踪流 | 把一条 TCP/UDP 会话拼起来看 | 应用层请求/响应 |
| Expert Information | 专家信息 | Wireshark 对异常包的提示 | 重传、乱序、零窗口、RST |
| retransmission | 重传 | TCP 认为丢包后重发 | 网络质量/对端处理慢 |
| zero window | 零窗口 | 接收方缓冲区满，暂停发送 | 应用读得慢/阻塞 |
| RST | Reset | TCP 连接被强制复位 | 端口未开、对端拒绝、代理 |
| SNI | Server Name Indication | TLS 握手里的目标域名 | 代理/证书/域名分流 |
| TLS | Transport Layer Security | 加密传输层 | 没有密钥看不到应用内容 |
| NTP / PTP | 时间同步协议 | 统一设备/PC/仪器的时钟 | 多源时间对齐 |
| COM 口 | Serial Port | Windows 下的串口设备名 | 驱动、占用、COM 号变化 |
| 8N1 | 8 data bits, no parity, 1 stop bit | 最常见的串口参数 | 数据位/校验/停止位 |
| DTR / RTS | Data Terminal Ready / Request To Send | 串口控制线，可能控制复位/方向 | 误拉可能复位设备 |
| 流控 | Flow control | RTS/CTS 或 XON/XOFF | 开错会“卡死” |
| 编码 | Encoding | 串口文本的字符集 | 乱码不一定是设备死机 |
| ZMODEM | 串口文件传输协议 | SecureCRT 里 `sz/rz` 传文件 | 传输大文件/日志 |
| 日志轮转 | Log rotation | 按大小/时间切分日志 | 防止日志写满存储 |
| BLF | Binary Logging Format | Vector 的二进制日志格式 | CANoe 常用、体积小 |
| ASC | ASCII Log Format | 文本格式的 CAN 日志 | 可读、体积大、易 diff |
| MDF4 | Measurement Data Format 4 | 测量数据格式，支持多信号/多通道 | 测量/标定数据交换 |
| DBC | Database CAN | CAN 报文/信号数据库 | 起始位、字节序、因子/偏移 |
| CDD | CANdela Diagnostic Description | 诊断描述文件 | 服务、DID、NRC、会话 |
| ODX | Open Diagnostic Data Exchange | 开放式诊断数据格式 | 诊断描述交换 |
| UDS | Unified Diagnostic Services | 统一诊断服务 | 会话、安全、DID、DTC |
| NRC | Negative Response Code | 否定响应码 | 0x78、0x7F、0x22 等 |
| IG | Interactive Generator | CANoe 交互式报文/信号发送 | 周期/事件、DBC 符号 |
| Simulation Setup | 仿真设置 | CANoe 里配置仿真节点/报文 | 多节点、总线负载 |
| Panel | 面板 | CANoe 图形化控件界面 | 控件绑定信号/系统变量 |
| CAPL | CAN Access Programming Language | CANoe 内置脚本语言 | 事件驱动、报文/信号/定时器 |
| Test Module | 测试模块 | CANoe 里组织自动化测试 | 测试步骤、报告 |
| 触发记录 | Trigger logging | 满足条件才开始/停止记录 | 偶发问题、pre/post |
| 环形缓冲 | Ring buffer | 固定大小循环覆盖的录制缓冲 | 长时抓包、保留最近数据 |
| pre/post trigger | 触发前/后记录 | 触发点之前/之后各留一段 | 保留故障前后上下文 |
| 采样点 | Sample point | 位时间内读取总线电平的位置 | 全网一致、CAN FD |
| CAN FD | Flexible Data-rate CAN | 载荷更大、数据段可变速率 | DLC/CRC/BRS、工具支持 |
| 时间戳 | Timestamp | 每帧/每包的记录时间 | 时间源、精度、对齐 |
| 证据包 | Evidence package | 工具版本+配置+原始数据+对照 | 可复现、可交接 |
