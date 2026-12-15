# 机器人总线地图：CANopen、EtherCAT、Modbus 怎么分工

> 更新：2026-12-15 ｜ 标签：机器人、CANopen、EtherCAT、Modbus、总线、ROS2、DDS、测试 ｜ 适用：机器人测试 / 部署 / 调试

一句话：**机器人现场总线负责“实时、确定、接设备”，ROS2/DDS 负责“节点之间传语义数据”；两者通过驱动/网关连接，不要把总线问题当成 ROS2 问题。**

## 1. 先看机器人通信分层

```text
传感器/执行器
  IO-Link、RS-485、CANopen、模拟量
        │
        ▼
运动控制/伺服/IO
  EtherCAT、CANopen、PROFINET、EtherNet/IP
        │
        ▼
计算单元/传感器
  Ethernet、PTP/gPTP、GMSL2、USB3、GigE Vision
        │
        ▼
上层软件
  ROS2/DDS、应用/调度、遥操作、云端
```

- **CANopen**：CAN 上的应用层，偏“设备/电机/电池/传感器”。
- **EtherCAT**：实时工业以太网，偏“关节伺服、实时 IO、运动控制”。
- **Modbus RTU/TCP**：主从轮询，偏“充电桩、电源、温控、传感器、PLC”等外围设备。
- **Ethernet/PTP、ROS2/DDS**：不是现场总线，但测试时必须一起看，否则无法判断“总线有数据、上层没有”。

## 2. 三条总线速查

| 维度 | CANopen / CAN FD | EtherCAT | Modbus RTU / TCP |
|---|---|---|---|
| 物理层 | CAN 双绞线（CAN_H/CAN_L） | 以太网物理层（100BASE-TX 等） | RS-485 串口 / 以太网 |
| 拓扑 | 线性多主，两端终端电阻 | 主站 + 从站，常见线型/菊花链，可分支/冗余 | 主站轮询多个从站；RTU 为总线，TCP 为星型/交换 |
| 速率 | 经典 CAN 常见 125 k–1 Mbps；CAN FD 数据段更高 | 100 Mbps 级，周期常见 100 µs–ms 级 | RTU 常见 9.6–115.2 kbps；TCP 跑以太网 |
| 访问方式 | CAN 多主仲裁；CANopen 用 NMT/PDO/SDO | 主站周期发帧，从站“边处理边转发” | 主站请求、从站响应；无请求不主动发 |
| 数据单位 | PDO（过程数据）、SDO（对象字典读写） | PDO、CoE（SDO/PDO）、过程数据 | 线圈、离散输入、输入/保持寄存器 |
| 时间同步 | SYNC 同步报文，精度有限 | 分布式时钟 DC，适合多轴同步 | 无统一时间同步，靠主站轮询/时间戳 |
| 机器人用途 | 底盘、BMS、电机驱动、传感器、IO | 关节伺服、实时 IO、运动控制 | 充电、电源、温控、传感器、PLC |
| 测试第一入口 | 终端/波特率 → NMT → PDO/SDO | 拓扑/端口 → 状态机 → WKC/DC | 串口参数 → 从站地址 → 功能码/寄存器 |

> 速率、周期、距离是常见值；CAN 线长/终端、EtherCAT 周期、Modbus 轮询间隔均以项目规格和设备手册为准。

## 3. 什么机器人用哪条

| 机器人类型 | 常见组合 | 测试重点 |
|---|---|---|
| 移动机器人 / AGV / AMR | CANopen/CAN FD + RS-485/Modbus + Ethernet + ROS2 | 底盘节点/电池/电机 PDO、终端与错误帧；充电/传感器寄存器；多设备轮询 |
| 工业机械臂 / 协作机器人 | EtherCAT + CANopen + 工业以太网（按客户） | 从站拓扑/顺序、状态机、WKC、DC、周期/抖动；安全回路 |
| 人形 / 双足 | EtherCAT/CAN FD + Ethernet/PTP + 相机链路 | 多轴同步、DC 漂移、关节丢帧/重连；传感器时间对齐 |
| 服务机器人 | CANopen/Modbus + Ethernet + ROS2 | 外设轮询/超时、RS-485 噪声、ROS2 网关数据 |
| 工业产线集成 | EtherCAT/PROFINET/EtherNet/IP（按 PLC 侧） | 设备名/IP、GSD/EDS、RT/IRT/CIP、报警/看门狗 |

## 4. 和 ROS2/DDS 怎么接

典型数据路径：

```text
电机/传感器/充电桩
  → CANopen/EtherCAT/Modbus 主站或驱动
  → 驱动节点/网关（C++/Python/厂商 SDK）
  → ROS2 topic / service / parameter
  → 规划/控制/诊断节点
```

测试时要分段看：

| 现象 | 先看 | 再看 |
|---|---|---|
| 总线完全没有数据 | 电源/终端/线缆/波特率/IP、主站状态 | 从站是否上电/在线 |
| 总线有数据，但 ROS2 没话题 | 驱动进程/主站进程、启动日志、配置 | ROS2 节点列表、`ros2 topic list`、`rqt_graph` |
| ROS2 有话题但值不对 | 驱动映射/字节序/数据类型/单位 | 总线原始数据与寄存器/对象字典 |
| 数据偶发跳变/丢帧 | 总线错误计数、周期/抖动、负载/EMI | ROS2 时间戳、QoS、录制/回放 |
| 重启后配置丢失 | 设备配置持久化/主站配置 | 驱动参数加载与默认值 |

驱动/网关的具体启动方式因厂家而异；但“总线原始数据 → 驱动 → ROS2”这条链路不变。

## 5. 常见误解

- **“CANopen 是新的 CAN 总线”**：不是。CANopen 是 CAN 上的应用层协议，物理层仍是 CAN；EDS/对象字典才是它的“设备描述”。
- **“EtherCAT 就是以太网/TCP”**：不是。EtherCAT 用 Ethernet 帧，但按 EtherCAT 协议实时处理，不走普通 TCP/IP 路由；主站/从站的状态机和 DC 才是排查重点。
- **“Modbus 就是 RTU”**：不全是。Modbus RTU/ASCII 走串口，Modbus TCP 走以太网；两者的寻址、报文头、超时表现不同。
- **“ROS2/DDS 是总线”**：不是。DDS 是中间件，跑在 Ethernet 上；下层 CANopen/EtherCAT/Modbus 通过驱动接入。
- **“EtherCAT 一定比 CANopen 好”**：不是。CANopen 简单、成本低、适合分布式设备；EtherCAT 强在实时性、同步和带宽。按机器人架构和成本选。
- **“EtherCAT 里也有 CANopen，所以是同一个东西”**：EtherCAT 的 CoE 复用了 CANopen 的对象字典/PDO/SDO 概念，但传输介质和实时机制完全不同。

## 6. 现场先查什么

1. **看拓扑/接线**：设备手册、总线拓扑、终端电阻、电源、地、屏蔽；先确认物理层。
2. **看配置**：CANopen 的 Node ID/波特率/EDS；EtherCAT 的 ESI/别名/端口顺序/DC/周期；Modbus 的串口参数/从站地址/寄存器表。
3. **看主站/从站状态**：CANopen NMT、EtherCAT 状态机、Modbus 响应/异常码。
4. **看数据映射**：PDO/对象字典、寄存器地址/类型/字节序；不要只看“有没有数字”。
5. **看应用/ROS2**：驱动进程、话题、QoS、时间戳；把总线证据和 ROS2 证据放在同一时间轴上。

具体测试矩阵见 [05 测试与排查清单](<05-总线测试与排查清单(bus-test-checklist).md>)；后续扩展见 [98 待补充资料清单](<98-待补充资料清单(backlog-checklist).md>)。

## 7. 相关链接

- [本模块 README](README.md)
- [02 CAN 与 CANopen](<02-CAN与CANopen(can-and-canopen).md>)
- [03 EtherCAT](<03-EtherCAT(ethercat).md>)
- [04 Modbus](<04-Modbus(modbus).md>)
- [05 总线测试与排查清单](<05-总线测试与排查清单(bus-test-checklist).md>)
- [99 术语表](<99-术语表(glossary).md>)
- [bus-protocols：CAN/CAN FD/LIN/车载以太网](../../bus-protocols/README.md)
- [adas-vs-robotics/05：中间件、时间与数据](<../../adas-vs-robotics/05-中间件时间与数据(middleware-time-and-data).md>)
- [robot-testing/ros2-basics/05：ROS2 常用工具](<../ros2-basics/05-常用工具(tools).md>)
