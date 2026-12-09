# CANoe 诊断、CAPL、Panel 与 DBC：从手点到可复现的验证链

> 更新：2026-12-09 ｜ 标签：CANoe, UDS 诊断, CAPL, Panel, DBC, AI 辅助 ｜ 适用：车载测试工具 / 复习与能力自查

## 1. 这一篇讲什么

- 同目录 03 篇讲 CANoe 的数据面（录制、回放、Trace、仿真）；这一篇讲控制面：诊断、脚本、面板、数据库。
- 四条主线：**诊断**（CDD/ODX、Console、会话/安全、DTC、0x31、刷写）、**CAPL + AI**（工程位置、编译、Test Module、审查）、**Panel + AI**（控件、Symbol Filter、绑定、加载）、**DBC + AI**（CANdb++、六要素、一致性检查）。
- 协议理论只做工具所需的最小回顾：UDS 服务、传输层与 NRC 细节看 [CAN 传输层与 UDS](<../bus-protocols/04-CAN传输层与UDS(can-tp-and-uds).md>)；CAPL 语法看 [CAPL 目录](../programming-languages/capl/README.md)。
- CANoe 的 Diagnostic Console、Test Module、Panel Designer、DBC 编辑等通常依赖对应 edition/option；先确认 license，再怀疑工程配置。
- 目标：拿到一条诊断/脚本/面板/数据库问题，能说清“证据在哪一层、下一步查什么”。
- 约定：ECU、ID、信号、DID、RID 均为占位；菜单/选项**以当前版本为准**；不出现真实 DBC、日志、报文、截图和 license。

## 2. 核心功能与关键参数

### 2.1 诊断链路：窗口、描述文件与 Trace

诊断不是“点一下 Send”，而是描述文件、诊断通道、ECU 三者对齐。

| 组件 | 作用 | 关键输入 | 常见误用 |
| --- | --- | --- | --- |
| Diagnostic Console | 单条请求/响应、原始报文 | CDD/ODX 或手工 raw | 以为 CAPL 能看到 Console 发出的请求 |
| Session Control | 交互切会话、做安全访问 | 描述文件中的会话/安全服务 | 手工切完，脚本忘记切 |
| Fault Memory | 读/清 DTC、看状态位 | 0x19/0x14 定义 | 把历史 DTC 当当前故障 |
| CAPL 诊断对象 | 自动化发请求、处理响应 | `diagRequest`/`diagResponse` | 绕过描述直接拼字节 |
| Test Module | 回归与判定 | `testcase`、`MainTest` | 只发一条，不验序列与恢复 |
| Trace | 证据与解码 | 诊断/TP 解码、原始字节 | 只看 Console 绿勾，不看 raw |

- 描述文件在 Diagnostics/ISO TP 配置里添加/导入（CDD、ODX/PDX 等），菜单名以当前版本为准；CAPL 里访问结构参数时 CDD 常用 `.`、ODX 常用 `/`，限定符和参数名以加载后的描述为准，支持格式随版本/license 变化。
- Console 与 CAPL 的响应分开投递：Console 发的请求 CAPL 看不到，CAPL 发的响应也不回显在 Console；要联动就用 CAPL/Test Module。

### 2.2 诊断时序参数：P2、P2*、S3 与 TP

| 参数 | 含义 | 典型值（以规范为准） | 出问题时的现象 |
| --- | --- | --- | --- |
| P2 | 收到请求到开始响应 | 50 ms 量级 | 正常请求被工具判超时 |
| P2* | 回 0x78 后允许的延长 | 5000 ms 量级 | 长例程、擦除被误判失败 |
| S3 | 会话保持时间 | 5000 ms 量级 | 切会话后过一会又回默认 |
| STmin/BS | 多帧流控的间隔与块大小 | 由 ECU/规范定义 | 多帧刷写慢或超时 |
| 填充/寻址 | padding、物理/功能寻址 | 描述文件定义 | 请求发出但 ECU 不认 |

- P2 是“开始响应”，P2* 是“0x78 之后还能等多久”；把 P2 当 P2* 会把擦除、自检类长例程判死。
- 会话靠 0x3E（Tester Present）保活；长步骤忘发 0x3E，S3 超时后 ECU 回默认会话。物理寻址发单个 ECU，功能寻址广播一组 ECU，多帧请求通常不做功能寻址。

### 2.3 常用服务与执行顺序

> 下面是 CANoe 操作所需的最小回顾；服务定义、NRC 全集与传输层细节见 [CAN 传输层与 UDS](<../bus-protocols/04-CAN传输层与UDS(can-tp-and-uds).md>)。

| 服务 | 用途 | 前置 | 正响应 | 验证点 |
| --- | --- | --- | --- | --- |
| 0x10 | 会话切换 | 默认会话 | 0x50 | 会话类型、P2/P2* 回显 |
| 0x27 | 安全访问 | 通常扩展会话 | 0x67 | seed/key、错误计数、延时 |
| 0x22 | 读 DID | 按规范 | 0x62 | DID 长度、数据长度、越界 |
| 0x2E | 写 DID | 扩展 + 解锁 | 0x6E | 写入后回读一致 |
| 0x19 | 读 DTC | 按规范 | 0x59 | 状态位、快照、扩展数据 |
| 0x14 | 清 DTC | 扩展 + 解锁 | 0x54 | 清后回读、是否立即复现 |
| 0x31 | 例程控制 01/02/03 | 会话/安全 | 0x71 | 启动、停止、取结果 |
| 0x34/0x36/0x37 | 请求下载/传数据/退出 | 编程会话 + 解锁 | 0x74/0x76/0x77 | 地址、块序号、校验 |

```text
常规：10 01 → 10 03 → 27 解锁 → 22/2E/31 → 11 01 → 回读
刷写：10 02 → 27 → 2E 指纹 → 31 擦除 → 34 → 36… → 37 → 31 校验 → 11 01
```

- 顺序不是固定模板：编程会话是否要重新解锁、擦除与下载谁先谁后，以诊断规范为准；0x85（关 DTC 记录）、0x28（关通信）可选，关了必须能恢复。
- 0x7F 是**负响应标识**，格式为 `7F + 原服务 SID + NRC`；NRC 0x7F 才是“当前会话不支持该服务”，两个 0x7F 不要混。

### 2.4 CAPL 的位置、编译与 Test Module

| 放置位置 | 适合做什么 | 注意 |
| --- | --- | --- |
| 仿真节点（Simulation Setup） | 周期/事件报文、信号仿真 | 与 DBC 发送节点、通道映射一致 |
| CAPL Test Module（Test Setup） | 诊断序列、回归、判定 | 入口是 `MainTest`，用例用 `testcase` |
| 诊断 Tester 节点 | 模拟诊断仪 | 需要描述文件生成服务限定符 |

- 编译在 CAPL Browser 或整个工程编译里做；**0 error 只代表语法和符号能过**，单位、字节序、时序仍要靠 Trace；诊断请求/响应还要在 Trace 里逐字节对照。
- `testcase` 不能被另一个 `testcase` 直接调用，流程放 `MainTest`；每个用例只做一件事：切会话、解锁、发请求、等响应、判 NRC/数据、恢复现场。

```c
// CAPL 语法示意，需在 CANoe 编译验证；ECU/服务/DID 均为占位
variables
{
  diagRequest DemoEcu.ReadDataByIdentifier reqRead;
}
on start
{
  DiagSetParameter(reqRead, "DataIdentifier", 0xF200); // 参数名以描述为准
  DiagSendRequest(reqRead);
}
on diagResponse DemoEcu.ReadDataByIdentifier
{
  write("byte0=0x%02X", DiagGetPrimitiveByte(this, 0)); // 对照 Trace raw
}
```

- `diagRequest`/`diagResponse` 依赖描述文件里的 ECU 限定符；编译报未知符号，先查描述是否加载、服务名是否一致。
- 更完整的语法、事件模型和 AI 审查清单见 [AI 辅助 CAPL](<../programming-languages/capl/05-AI辅助CAPL(ai-assisted-capl).md>)。

### 2.5 Panel：控件、Symbol Filter 与绑定

> 这里只讲 CANoe 里的操作链；控件属性、绑定步骤和 sysvar 细节见 [Panel 系统变量与 CAN 基础](<../programming-languages/capl/03-Panel系统变量与CAN基础(panel-sysvars-and-can-basics).md>)。

| 控件 | 适合绑定 | 运行时行为 | 检查点 |
| --- | --- | --- | --- |
| Switch / Indicator | sysvar 或布尔/枚举信号 | 写状态 / 显示状态 | 是否同一符号被两边写 |
| Button | sysvar 或 CAPL 事件 | 按一下写一次 | 是否需要保持 |
| Input / Output | sysvar / 信号 | 输入物理值 / 显示物理值 | 范围、单位、小数位 |
| ComboBox | 带值表的信号 | 选枚举 | 值表顺序与 DBC 一致 |
| Gauge / ProgressBar | 数值信号 | 只读显示 | Min/Max 与量程一致 |

1. 先准备 DBC 或 sysvar，确认符号存在、命名空间/类型正确。
2. Panel Designer 新建 Panel，拖控件，改属性里的 Symbol Filter（Signal / SysVar 等）。
3. 选目标符号，设范围、单位、小数位；保存为 Panel 文件（`.xvp`）到工程内。
4. 回 CANoe 的 Panel 菜单加载并 Start 测量；改完要重新保存、重新加载，只保存不重载仍是旧界面。
5. 输入典型值，按“控件值 → 信号 raw → Trace 字节”验证；60.0 km/h、factor 0.1 应得到 raw 600（0x0258）。

- Panel 绑信号时写**物理值**，换算由 CANoe 做；CAPL 写 `$信号` 也是物理值，别重复乘 factor。一个符号只留一个写者，Panel 和 CAPL 同时写会“值跳变/改不动”。
- 控件变红、显示 `?` 或找不到符号，查 sysvar 改名、DBC 未加载、信号重命名。详见 [Panel 系统变量与 CAN 基础](<../programming-languages/capl/03-Panel系统变量与CAN基础(panel-sysvars-and-can-basics).md>)。

### 2.6 DBC：信号六要素与一致性检查

> 这里只讲 CANoe/CANdb++ 的操作链；DBC 语法、Intel/Motorola 与完整八步见 [CANoe DBC 与场景](<../programming-languages/capl/04-CANoe-DBC与场景(canoe-dbc-and-scenarios).md>)。

| 要素 | 含义 | 错后的典型现象 | 核对方法 |
| --- | --- | --- | --- |
| 起始位 | 信号在帧中的起点 | 值整体移位 | 位布局视图 + 已知字节反算 |
| 长度 | 位宽 | 越界、截断、高位丢失 | raw 范围 × factor + offset 覆盖物理范围 |
| 字节序 | Intel / Motorola | 0x3412 读成 0x1234 | 两种字节序各算一次 |
| 因子/偏移 | `phys = raw × factor + offset` | 差 10 倍、零点偏 | 手算 0/中间/最大三组 |
| 范围/单位 | Min/Max、Unit | 越界回绕、判据不一致 | 与规范和 Panel 标签对齐 |
| 周期/发送类型 | `GenMsgCycleTime` 等 | 周期不对、仿真不发 | Trace 统计 SOF 间隔 |

1. 在 CANdb++ 或 CANoe 的 Database 编辑器里新建库与节点，先定信号含义、长度、字节序、factor/offset、范围、值表，再排位布局。
2. 建报文，填 ID、DLC、发送节点，把信号放进去，确认不重叠、不超出 DLC。
3. 在 Attribute Definitions 里先定义 `GenMsgCycleTime` 等属性，再赋值；没定义就赋值等于没配。
4. 填接收节点，核对“谁发、谁收”；报文发送节点与仿真节点保持一致。
5. `File → Consistency Check` 查重叠、越界、属性缺失，再重新加载；检查通过不等于 ECU 侧一致，必须用 Trace raw 反算。

```text
BO_ 291 DemoMsg: 8 Tester
 SG_ DemoSpeed : 0|16@1+ (0.1,0) [0|300] "km/h" NodeA
```

- `BO_ 291` 是十进制，等于 `0x123`；`@1` 是 Intel，`@0` 是 Motorola，`+`/`-` 是有无符号。
- Motorola 的起始位指 MSB，不是 LSB；跨字节信号必须用已知字节反算。DBC 只定义解释规则，版本、字节序、发送关系要与被测件对齐。更多见 [CANoe DBC 与场景](<../programming-languages/capl/04-CANoe-DBC与场景(canoe-dbc-and-scenarios).md>) 和 [CAN 测试](<../bus-protocols/05-CAN测试(can-testing).md>)。

### 2.7 AI 分工：能生成什么，必须人工验什么

> 这里是工具工作流里的人工审查清单；CAPL 的完整 AI 错误表与提示词模板见 [AI 辅助 CAPL](<../programming-languages/capl/05-AI辅助CAPL(ai-assisted-capl).md>)。

- AI 可打底 CAPL 骨架、测试逻辑草稿、Panel 控件选型/布局/XML、从矩阵草拟 DBC 和诊断序列；但 DBC 的 Intel/Motorola、起始位、factor/offset、ID/DLC、发送节点，以及场景、信号清单、判据、符号绑定与安全边界，必须人定并验证。
- 提示词至少给：信号名、报文 ID、DLC、单位、factor/offset、范围、周期、触发事件、会话/安全前提、禁止自创符号、输出格式和“需要 Trace 核对的点”。
- 真实 DBC、CDD/ODX、矩阵、日志、Panel 文件不要贴公共 AI；要问就给脱敏后的字段和结构。

| AI 常见错误 | 现象 | 快速发现 | 修法 |
| --- | --- | --- | --- |
| 信号/服务/API 幻觉 | 编译报未知符号，或静默取 0 | 在 DBC/CDD/帮助里逐个搜 | 只给脱敏清单，禁止自创 |
| `msTimer` 单位 | 100 ms 变 100 s 或 0.1 ms | 打时间戳连测 3 次 | 毫秒用 `msTimer`，秒用 `timer` |
| Offset 符号 | 零点/负值不对 | 手算 0、中间、最大 | 公式贴代码上方，不让 AI 推 |
| 混入 Python/C 语法 | `print`/`def`/`range`/`True` 报错 | 看第一条 error | 给可编译片段，要求模仿 |
| 数组长度/下标 | 越界、只填一半字节 | 编译 + 打印长度/首尾 | 长度对齐 DLC，从 0 开始 |
| 字节序/起始位 | 值整体移位 | 已知字节两种算法对照 | 回 DBC 位布局核对 |

## 3. 操作步骤与实战

### 3.1 一条最小诊断闭环

| 步骤 | 动作 | 通过判据 |
| --- | --- | --- |
| 1 | 加载与 ECU 软件匹配的描述文件，确认 ECU 出现在诊断窗口 | 服务、DID、DTC 能展开 |
| 2 | Trace 打开诊断/TP 解码，记下通道、波特率、描述版本 | 请求与响应都能看到 |
| 3 | 默认会话读一个允许的 DID（0x22） | 正响应 0x62，长度与描述一致 |
| 4 | 切扩展会话（0x10 03）并做安全访问（0x27），长步骤发 0x3E | 0x50/0x67，写服务不再回 0x33 |
| 5 | 写 DID（0x2E）或跑例程（0x31），再回读 | 回读一致，例程结果符合预期 |
| 6 | 读 DTC（0x19 02），必要时清（0x14） | 状态位变化可解释，清后能复现 |
| 7 | 保存 Trace、诊断日志和版本信息 | 别的机器能重放同一序列 |

- 每一步只改一个变量；失败时保留“最后成功的一步 + 第一条负响应”，比整段日志更有用。

### 3.2 刷写流程骨架

- 预检：0x22 读版本、0x19 读 DTC、读电压；确认包与 ECU 版本匹配、电源稳定，记录回滚方案。
- 进编程会话并解锁：0x10 02 → 0x27；按规范决定是否先 0x85/0x28，关了必须能恢复。
- 写指纹与擦除：0x2E 写自定义 DID → 0x31 01 擦除；记录时长，擦除中掉电是最危险分支。
- 下载与校验：0x34 → 0x36…（块序号/STmin）→ 0x37 → 0x31 校验；记录最后成功的块号。
- 复位与回读：0x11 01 → 0x22 读版本、0x19 读 DTC；确认能再次进编程会话，再谈重刷。

### 3.3 诊断请求完全无响应

- 现象：Console 超时，Trace 里只有请求没有响应，或连请求都没有。
- 失败分层，按五层走：**描述 → 通道/硬件 → 传输层 → 会话/安全与 NRC → ECU 状态**：
  1. **描述**：ECU、服务、变体、物理/功能寻址是否选对；描述版本与 ECU 软件是否匹配。
  2. **通道/硬件**：是否 online、通道映射与波特率、终端电阻；Trace 里请求帧到底有没有发出去。
  3. **传输层**：多帧看 FF/FC/CF、STmin/BS、填充和扩展寻址；单帧看长度与 PCI。
  4. **会话/安全与 NRC**：当前会话是否允许该服务，是否需要 0x27，0x3E 是否保住会话；有负响应就先读全 `7F SID NRC`。
  5. **ECU 状态**：是否上电/唤醒、是否在刷写或故障模式、总线负载是否把响应挤掉。
- 关键分叉：**请求未发出**查工具与通道；**已发出但无响应**查 ECU 会话、寻址、传输层；**有响应但 Console 不显示**查响应 ID 与描述匹配。

### 3.4 NRC 0x7F：先分清是标识还是错误码

- `7F 22 7F`：0x22 的负响应，NRC = 0x7F，含义是“当前会话不支持该服务”；`7F 22 31` 则是参数越界。
- 通用步骤：
  1. 读全三字节：负响应标识、原服务 SID、NRC，不要只截一个 `7F`。
  2. 查当前会话与该服务的支持矩阵，确认是否需要用 0x10 切会话。
  3. 查描述文件与 ECU 软件版本；描述支持、ECU 不支持也会回 0x7F。
  4. 区分 0x11（服务不支持）、0x7E（子功能在当前会话不支持；0x12 才是子功能不支持）、0x7F（当前会话不支持该服务）。
  5. 功能寻址时确认响应来自目标 ECU，别把别的 ECU 的 NRC 当成目标 ECU 的。
- 结论要写“在什么会话、发什么服务、收到哪个 NRC”，不要写“诊断不通”。

### 3.5 安全访问失败

- 先看 NRC：0x35 密钥错、0x36 次数超限、0x37 延时未到、0x33 未解锁、0x24 序列错。
- 通用步骤：
  1. 确认会话与安全等级：0x10 03 后再 0x27，等级与规范一致。
  2. 确认 seed 是否每次变化；固定 seed 查 ECU 状态/变体，key 算法核对字节序、长度、填充。
  3. 核对尝试计数与延时；锁定后不要连续硬试，按规范等待或下电恢复。
  4. 长序列保持 0x3E；复位后会话与安全状态都会丢。
- 安全访问不要靠暴力尝试；错误次数可能写进 NVM，台架“多试几次”会变成实车锁定。

### 3.6 Panel 改了没生效

- 通用步骤：
  1. 确认 `.xvp` 已保存并重新加载，当前测量加载的是这份 Panel。
  2. 确认控件绑定的符号存在：DBC 已加载、sysvar 未改名、Symbol Filter 没过滤掉。
  3. 确认写者唯一：Panel 和 CAPL/IG 是否同时写同一个信号或 sysvar。
  4. 确认输入的是物理值、范围/单位与 DBC 一致；再看 Trace 的 raw 是否变化。
  5. raw 变了但显示不对，查显示换算与刷新；raw 没变，查绑定、写者、测量状态。
- 判据链固定为“控件值 → 信号 raw → Trace 字节”，哪一段断了，问题就在哪一段。

### 3.7 DBC 解码错位

- 先保存原始字节和 DBC 版本，再手算，不要先改库。
- 通用步骤：
  1. 用已知字节按 Intel/Motorola 各算一次 raw，和 Trace 对照。
  2. 查起始位是否把 MSB 当成 LSB，尤其是跨字节信号；查 factor/offset 的方向与符号。
  3. 查有符号/无符号、DLC、多路复用和变体选择。
  4. 在副本上改字节序/起始位验证，不要直接改生产库；确认后同步所有使用方。
- 现象对应：整体移位查字节序/起始位；差 10 倍查 factor；零点偏查 offset；负值变巨大查 signed；偶发错查多路复用、版本和更新时序。

### 3.8 AI 生成的 CAPL 编译不过

- 只看第一条 error，修一条编译一次；错误成片时不要逐条打补丁。
- 通用步骤：
  1. 查 Python/C 混入：`print`、`def`、`range`、`True`、`None`、`#` 注释、缩进块。
  2. 查符号：信号、报文、ECU、服务名是否在 DBC/CDD 里，大小写是否一致。
  3. 查结构：`variables`、事件块、函数体、分号、花括号是否完整。
  4. 查类型与 API：message 是否初始化、数组长度、diag 对象声明、函数是否存在于当前版本。
  5. 让 AI 基于一个可编译的最小片段重写，而不是在坏代码上继续补。
- 编译过了也别急着上车：回到 Trace 看周期、raw、边界值，再跑 Test Module 的失败分支。

## 4. 常见问题与注意事项

| 项目 | 风险 | 做法 |
| --- | --- | --- |
| CDD/ODX 版本 | 描述与 ECU 软件/变体不匹配，服务缺失或参数错位 | 固定描述版本，随软件归档；换版本先回归诊断冒烟 |
| 会话/安全顺序 | 默认会话直接写、跳步解锁、S3 超时 | 按规范顺序执行，长步骤用 0x3E 保活，失败后恢复现场 |
| Panel 绑定 | 符号被改名/过滤、两个写者、只保存不重载 | 绑定后做“控件→raw→Trace”验证，一个符号只留一个写者 |
| DBC 字节序 | Motorola 起始位、factor/offset、版本不一致 | 已知字节反算 + 一致性检查 + Trace raw，改库走评审 |
| AI 幻觉 | 信号名、API、单位、DLC 编造 | 清单约束、逐行审查、编译、Trace 原始字节验证 |
| license/选项 | 诊断功能、Panel Designer、Test Feature Set 不可用 | 先确认版本与选项，再怀疑工程配置；以当前环境为准 |
| 诊断/刷写风险 | 误写、刷写中断、ECU 变砖、影响实车 | 授权、稳定电源、回滚方案、记录最后块号、保留恢复通道 |
| 公开仓库 | 真实 DBC/日志/截图/license/可识别路径泄露 | 只写通用用法和占位示例，发布前做脱敏检查 |

- 诊断证据至少包含：工具与版本、描述文件版本、通道/波特率、请求与响应原始字节、时间戳、成功/失败对照。
- 不要把 Console 的手工结果当成脚本回归结果；脚本要自己切会话、解锁、判 NRC，并能在失败后恢复。
- 菜单和选项随版本变化，本篇只写通用路径；具体按钮、窗口名**以当前版本为准**，不复制厂商手册。

## 5. 自检题

1. 诊断请求完全无响应，按哪五层排查？先看“请求有没有发出去”还是先怀疑 ECU？
   - 提示：描述 → 通道/传输 → 会话/安全 → NRC → ECU 状态；先用 Trace 分清“没发”还是“没回”。
2. `7F 22 7F` 和 `7F 22 31` 分别表示什么？为什么不能只记“收到 7F 就是服务不支持”？
   - 提示：第二字节是原服务 SID，第三字节才是 NRC；0x7F 既是负响应标识，也可能是 NRC。
3. 0x27 返回 0x35、0x36、0x37 时，分别先查什么？
   - 提示：密钥错、尝试次数超限、延时未到；锁定后不要连续硬试。
4. Panel 输入变了但 Trace 的 raw 没变，先查哪三处？
   - 提示：绑定是否存在、是否有第二个写者、Panel 是否重新加载且测量在运行。
5. AI 生成的 CAPL 编译通过，但 100 ms 周期变成 100 s，先查什么？
   - 提示：`timer` 是秒、`msTimer` 是毫秒；再看定时器是否在回调里重新装载。

## 6. 参考

> 以下具体主题链接基于 CANoe 19.4 帮助；新版本路径可能变化，优先从 [CANoe DE Family 在线帮助入口](https://help.vector.com/CANoeDEFamily/index.html) 检索当前版本。

- [Vector — CANoe 产品页](https://www.vector.com/int/en/products/products-a-z/software/canoe/)：功能范围、edition/option 与版本说明。
- [Vector — CANoe DE Family 在线帮助入口](https://help.vector.com/CANoeDEFamily/index.html)：按当前版本检索 Diagnostic Console、CAPL、Test Module、Panel、DBC。
- [Vector — CANoe Diagnostic Console（19.4 示例）](https://help.vector.com/CANoe/19.4/en/Help/Content/Topics/CANoeCANalyzer/Diagnostics/DiagnosticWindow/DiagnosticConsole/DiagFeatDiagnosticConsole.htm)
- [Vector — CAPL Test Module Structure（19.4 示例）](https://help.vector.com/CANoe/19.4/en/Help/Content/Topics/CANoeCANalyzer/AutomatedTesting/TestModules/CAPLTestModuleStructure.htm)
- [Vector — Create CAN Database / CANdb++（19.4 示例）](https://help.vector.com/CANoe/19.4/en/Help/Content/Topics/CANoeCANalyzer/CAN/CANcreateDatabase.htm)
