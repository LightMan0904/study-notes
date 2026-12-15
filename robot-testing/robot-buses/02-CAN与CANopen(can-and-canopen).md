# CAN 与 CANopen：机器人底盘、电机与传感器

> 更新：2026-12-15 ｜ 标签：机器人、CAN、CANopen、CAN FD、NMT、PDO、SDO、CiA 402、测试 ｜ 适用：机器人测试 / 部署 / 调试

一句话：**CAN 是物理层/数据链路层，CANopen 是跑在 CAN 上的应用层；机器人现场看到“CAN 报文”不等于看懂“CANopen 数据”。**

## 1. 先区分 CAN、CAN FD、CANopen

| 概念 | 所在层 | 说明 | 测试时看什么 |
|---|---|---|---|
| CAN | 物理层 + 数据链路层 | 多主、广播、仲裁、错误帧、Bus-Off | 终端电阻、电平、波特率、错误计数、总线负载 |
| CAN FD | CAN 的帧格式增强 | 数据段更长、速率更高；经典 CAN 与 CAN FD 可混跑但需配置 | 仲裁段/数据段速率、DLC、CRC、采样点 |
| CANopen | CAN 上的应用层/行规 | 对象字典、EDS/DCF、NMT、PDO、SDO、EMCY、心跳、CiA 402 | Node ID、NMT 状态、PDO 映射/周期、SDO 读写、心跳/EMCY |

CAN 基础（帧结构、仲裁、位时序、错误处理、CAN FD、CAN 错误计数）见 [bus-protocols](../../bus-protocols/README.md) 的 01/02/03/05；本篇只补 **CANopen 和机器人现场差异**。

> CANopen 通常运行在经典 CAN 上；设备也可能提供 CANopen FD 或 CAN FD 传输，具体以设备 EDS/手册为准。不要默认“CAN FD 一定支持 CANopen”。

## 2. 机器人里的典型位置

```text
AGV/AMR 控制器（ROS2 主机）
  │  CAN 接口（can0）
  ├── 底盘电机/驱动器（CANopen，CiA 402）
  ├── BMS / 电池（CAN 或 CANopen，厂商定义）
  ├── IO 模块 / 传感器（CANopen 或厂商协议）
  └── 其他节点（Node ID 不能重复）
```

- **AGV/AMR 底盘**：轮电机、转向电机、轮速/编码器、BMS、IO。
- **工业/协作机器人**：部分关节/夹爪/传感器走 CANopen；主运动控制可能走 EtherCAT。
- **服务机器人**：底盘、电池、传感器、充电相关设备。
- **CANopen 驱动行规 CiA 402**：常见控制字/状态字、目标位置/速度/转矩、模式切换、回零、急停/故障字；测试时要看“控制字—状态字—模式—反馈”是否闭环。

## 3. CANopen 核心对象

### 3.1 对象字典、EDS/DCF

- **对象字典（Object Dictionary）**：设备所有参数的索引表，按 Index（16 位）+ Sub-index（8 位）寻址；常见范围：0x1000–0x1FFF 通信参数，0x6000–0x9FFF 设备行规参数，厂商自定义区看 EDS。
- **EDS**：Electronic Data Sheet，设备描述文件；描述对象字典、PDO 映射、默认值等。
- **DCF**：Device Configuration File，带具体配置值的设备配置文件；EDS/DCF 以设备厂商提供为准。
- 测试关注：**EDS 与设备固件版本是否匹配**；PDO 映射、COB-ID、Node ID、波特率是否改过。

### 3.2 NMT 状态机

```text
初始化（Boot-up）
   │
   ▼
Pre-operational ──(Start)──▶ Operational
   │                             │
   │◀────────(Stop)──────────────┘
   │
   └──(Stop)──▶ Stopped
```

| 状态/命令 | 含义 | 测试关注 |
|---|---|---|
| Boot-up | 节点上电后发启动报文 | 心跳/Boot-up 是否上报，节点是否上线 |
| Pre-operational | 可做 SDO/参数配置，不直接跑 PDO 控制 | 上电默认状态、配置流程 |
| Operational | PDO 正常交换，控制/反馈可用 | 进 OP 的条件、进入时间、失败原因 |
| Stopped | 停止通信/输出，仍可响应部分 NMT | 停止/恢复行为、输出安全状态 |
| Reset Node / Reset Communication | 复位节点或通信 | 配置是否丢失、重连时间、PDO 恢复 |

NMT 报文由主站发；机器人里常由 ROS2 主机/网关作为 CANopen 主站或由厂商控制器管理。测试要明确**谁发 NMT、谁配置 PDO、谁恢复故障**。

### 3.3 PDO、SDO、EMCY、心跳、SYNC

| 对象 | 作用 | 测试关注 |
|---|---|---|
| **PDO** | 过程数据对象，周期/事件驱动，实时传输控制/反馈 | 映射对象、COB-ID、周期、超时、丢帧、字节序 |
| **SDO** | 服务数据对象，读写对象字典，有应答 | 读写权限、超时、abort code、分段/快速传输 |
| **EMCY** | 紧急报文，设备上报错误 | 错误码/错误寄存器、出现/清除、与心跳的关系 |
| **Heartbeat** | 节点周期上报心跳 | 周期、丢失阈值、恢复；与 Node Guarding 二选一 |
| **Node Guarding** | 主站轮询节点状态 | 响应时间、超时；与 Heartbeat 不要混用 |
| **SYNC** | 同步报文，协调周期数据 | 周期、抖动、同步丢失时 PDO 行为 |

常见默认连接集（**示例，实际可能重映射，以 EDS 为准**）：

| 报文 | 默认 COB-ID（Node ID = N） |
|---|---|
| NMT | 0x000 |
| EMCY | 0x080 + N |
| TPDO1 / RPDO1 | 0x180 + N / 0x200 + N |
| SDO（server → client） | 0x580 + N |
| SDO（client → server） | 0x600 + N |
| Heartbeat | 0x700 + N |

### 3.4 CiA 402 驱动行规（简要）

- 常见对象：控制字 0x6040、状态字 0x6041、模式 0x6060/0x6061、位置/速度/转矩相关对象。
- 常见模式：周期同步位置/速度/转矩、轮廓位置/速度、回零等。
- 测试关注：控制字序列、状态字故障位、模式切换确认、目标值与编码器/速度反馈一致性、急停/故障复位、通信丢失时驱动安全状态；**具体控制字位义和状态机以 CiA 402 与设备手册为准**。

## 4. 部署与物理层

| 项 | 检查 | 说明 |
|---|---|---|
| 终端 | 两端 120 Ω，断电测总阻值 | 多节点网络典型约 60 Ω；以拓扑/规范为准，不要随意加终端 |
| 接线 | CAN_H/CAN_L、地、屏蔽 | 屏蔽单端/多点接地按规范；避免与动力线并行 |
| 波特率 | 所有节点一致 | 经典 CAN 常见 125 k/250 k/500 k/1 Mbps；长线/节点数影响 |
| Node ID | 1–127 范围内且唯一 | Node ID 冲突会导致总线/节点异常；以设备规范为准 |
| 电源/隔离 | 供电、参考地、隔离收发器 | 电机/电池/充电设备共地/地电位差常见问题 |
| 总线负载 | 周期 PDO 数量 × 频率 | 高负载导致延迟/丢帧；不要只看“单帧正常” |
| 断电/上电 | 上电顺序、启动时间、复位 | 驱动/电池/主站启动顺序会影响 NMT/PDO 建立 |

CAN 物理层、错误帧、Bus-Off、错误计数器细节见 [bus-protocols/02-CAN错误处理](<../../bus-protocols/02-CAN错误处理(can-error-handling).md>) 和 [05-CAN测试](<../../bus-protocols/05-CAN测试(can-testing).md>)。

## 5. 与车载 CAN 的差异

| 维度 | 车载 CAN 常见做法 | 机器人 CANopen 常见做法 |
|---|---|---|
| 数据描述 | DBC：报文 ID + 信号 + 字节位 | EDS/对象字典：Index/Sub-index + PDO 映射 |
| 诊断 | UDS/DoCAN：会话、DID、DTC、刷写 | SDO 读写对象字典；EMCY/心跳/错误寄存器 |
| 状态管理 | 网络管理（NM）、唤醒/睡眠 | NMT 状态机、Heartbeat/Node Guarding |
| 实时数据 | 周期报文 + 信号超时 | PDO 周期/事件 + 超时/心跳 |
| 测试工具 | CANoe、周立功、UDS 诊断 | CANopen 主站/EDS 工具 + CAN 工具抓原始帧 |

**不要用 DBC 去理解 CANopen 的场景语义**：CANopen 的“数据”是对象字典里的对象，PDO 只是把对象映射成若干字节；对象含义要看 EDS/设备手册/行规。

## 6. 测试与调试

### 6.1 测试矩阵

| 场景 | 预置 | 步骤/注入 | 预期 | 证据 |
|---|---|---|---|---|
| 上电/NMT | Node ID、波特率正确 | 上电、发 Start/Stop/Reset | Boot-up/状态符合流程，控制/反馈按预期 | CAN 原始帧、主站日志、NMT 状态 |
| PDO 周期/超时 | PDO 已映射并启用 | 观察周期、停发/延迟、断线 | 数据周期稳定；超时有告警/安全动作 | 带时间戳的 trace、周期统计 |
| SDO 读写 | 对象可读/可写 | 读对象、写合法/非法值 | 正确响应；非法值 abort；超时可恢复 | SDO 请求/响应、错误码 |
| 心跳/EMCY | Heartbeat 启用 | 断电/停心跳/注入错误 | 主站检测丢失；EMCY 上报并可清除 | 心跳/EMCY 帧、应用日志 |
| 节点 ID 冲突 | 两个节点同 ID | 同时上电 | 冲突可被发现；无错误控制 | 原始帧、节点状态 |
| 终端/错误帧 | 缺终端/错线 | 断开终端、引入干扰 | 错误帧/Bus-Off 行为符合设计；恢复可控 | 错误计数器、错误帧 trace |
| 断电/重连 | 正常运行 | 断主站/断从站/掉电恢复 | 重连后 PDO/NMT/配置恢复 | 前后 trace、恢复时间 |
| 总线负载/优先级 | 多节点、高周期 | 增加 PDO 频率/节点数 | 延迟/丢帧在可接受范围 | 负载统计、时间戳 |

### 6.2 调试顺序

1. **物理**：电源、CAN_H/CAN_L、终端、屏蔽/地、是否接错线。
2. **链路**：波特率是否一致；错误帧/错误计数器是否增长；能否 `candump` 到任何帧。
3. **节点**：Node ID 是否重复；节点是否发 Boot-up/Heartbeat；NMT 状态是否到 Operational。
4. **对象/映射**：EDS/DCF 是否匹配；PDO 映射、COB-ID、传输类型、周期是否配置。
5. **应用/行规**：CiA 402 控制字/状态字、模式、目标值、反馈；对象值是否符合设备手册。
6. **主机/ROS2**：驱动进程、网关配置、ROS2 话题/参数；区分总线原始数据与应用数据。

### 6.3 工具与示例

- 总线工具：CANoe、PCAN、周立功、CANopen 主站/EDS 配置工具；Linux 可用 `can-utils` 看原始 CAN 帧。
- CANopen 的 PDO/SDO 语义需要主站/EDS 解析；`candump` 只能看原始帧，不能替代 CANopen 解析。

```bash
# 示例：Linux can-utils，接口名/波特率按现场修改
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 1000000
sudo ip link set can0 up

# 看原始帧（绝对时间戳；看周期抖动可用 -td）
candump -ta can0

# 看 CAN 控制器错误计数/状态
ip -details -statistics link show can0

# 示例：发送一帧原始 CAN（CANopen 主站测试不建议裸发，仅用于链路/工具验证）
cansend can0 123#1122334455667788
```

> `can-utils` 命令是 Linux 示例，不代表任何机器人主站的实际配置；CANopen 主站/主站状态机以项目使用的工具为准。

## 7. 常见故障

| 现象 | 先查 | 常见原因 |
|---|---|---|
| 完全收不到任何 CAN 帧 | 电源/接线/终端/波特率/接口状态 | 未起 CAN 接口、终端缺失、CAN_H/L 接反、波特率不一致 |
| 能收到帧但节点不响应 | Node ID、NMT 状态、EDS/DCF | Node ID 冲突、未进 Operational、配置未下发 |
| PDO 数据不更新 | PDO 映射/COB-ID/周期、心跳 | 映射错误、传输类型不对、从站未 OP、周期/超时配置 |
| SDO 读写失败/超时 | SDO 通道、对象索引/权限、超时 | 对象不存在/只读、SDO 被占用、超时过短、设备未预处理 |
| 节点偶发掉线 | 错误帧、总线负载、供电/EMI、终端 | 地电位差、屏蔽/接地、总线负载高、连接器松动 |
| 重启后配置丢失 | 配置保存/DCF/主站启动流程 | 配置未持久化、主站未重新下发、上电顺序 |
| 数据值不对 | 对象字典、字节序/有符号、行规单位 | PDO 映射错位、字节序/长度错误、缩放/单位未换算 |

## 8. 相关链接

- [本模块 README](README.md)
- [01 机器人总线地图](<01-机器人总线地图(robot-bus-map).md>)
- [03 EtherCAT](<03-EtherCAT(ethercat).md>)
- [04 Modbus](<04-Modbus(modbus).md>)
- [05 总线测试与排查清单](<05-总线测试与排查清单(bus-test-checklist).md>)
- [99 术语表](<99-术语表(glossary).md>)
- [98 待补充资料清单](<98-待补充资料清单(backlog-checklist).md>)
- [bus-protocols/01-CAN基础](<../../bus-protocols/01-CAN基础(can-basics).md>)
- [bus-protocols/02-CAN错误处理](<../../bus-protocols/02-CAN错误处理(can-error-handling).md>)
- [bus-protocols/03-CAN-FD](<../../bus-protocols/03-CAN-FD(can-fd).md>)
- [bus-protocols/05-CAN测试](<../../bus-protocols/05-CAN测试(can-testing).md>)
- [adas-vs-robotics/05：中间件、时间与数据](<../../adas-vs-robotics/05-中间件时间与数据(middleware-time-and-data).md>)
- [robot-testing/10-测试手册](<../10-测试手册(test-playbook).md>)
