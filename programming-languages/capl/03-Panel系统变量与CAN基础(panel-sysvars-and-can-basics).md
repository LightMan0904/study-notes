# Panel 与系统变量：把台架控件、CAPL 和 DBC 信号接成闭环

> 更新：2026-12-08 ｜ 标签：CAPL, CANoe, Panel, DBC ｜ 适用：CAPL / CANoe（语法示意，需 CANoe 编译验证）

## 1. 这一篇讲什么

- 台架脚本最典型的一条链路是：Panel 上点/输入 → CAPL 里算 → 报文发到总线 → 信号回显到 Panel。
- 这一篇把链路拆成四段：Panel 控件、系统变量（sysvar）、CAPL 逻辑、DBC 信号/报文，每段都回答：干什么、怎么接、哪里容易错。
- 再补齐 Panel 以外的 CAN 基础：通道映射、波特率、采样点、120 Ω 终端电阻、DBC 是什么。
- 目标不是背控件属性，而是拿到 AI 生成的 Panel/sysvar/信号代码，能说清“值从哪来、到哪去、凭什么信”。
- CAN 物理层和位时序细节见 [CAN 总线基础](<../../bus-protocols/01-CAN基础(can-basics).md>)，这里只讲调试时要核对什么。

## 2. 核心内容

### 2.1 Panel 控件：每种控件只做一类事

Panel 是 CANoe 运行期的人机界面。控件本身不写逻辑，只做两件事：把用户动作变成一个“符号”的值，或把一个“符号”的值显示出来。这个符号要么是 DBC 信号，要么是系统变量；控件选错或绑错，是 Panel 类问题最常见的来源。

| 控件 | 典型用途 | 绑定对象 | 写 / 读 | 容易踩的点 |
| --- | --- | --- | --- | --- |
| Switch / Indicator | 开关量、状态灯：使能、点火、指示灯 | sysvar（int）或 Signal（布尔/枚举） | Switch 写，Indicator 读 | Switch 绑到被 CAPL 同时写的信号，值来回打架 |
| Button | 一次性触发：启动场景、清故障、单帧发送 | sysvar 或由 CAPL 监听 | 按下写一次 | 用 Button 保持状态；按钮值何时回弹没确认 |
| Input / Output | 数值输入或显示：目标车速、踏板开度 | Signal 或 sysvar | Input 写，Output 读 | 显示的是物理值不是 raw；没设范围能输入越界值 |
| Analog Gauge | 指针仪表：车速、转速 | Signal 或数值 sysvar | 只读显示 | Range 与 DBC Min/Max、单位不一致，指针比例错 |
| ComboBox / Cycle | 枚举选择：挡位、转向灯 | 带 Value Table 的 Signal 或 int sysvar | 写 | 值表顺序与 DBC 不一致，选 D 发出 2 |
| ProgressBar | 百分比条：踏板、电量 | Signal 或数值 sysvar | 只读显示 | 没设 Min/Max，100% 只画到中间 |

- 判断读写方向看控件属性里的输入/输出配置；一个符号同时被 Panel 和 CAPL 写，最终值取决于写入时序，必须只留一个写者。
- 显示类控件优先绑 DBC 信号：报文一更新 Panel 自动跟随，不用写 CAPL；输入类控件优先绑 sysvar：把“人输入”和“总线信号”隔开，由 CAPL 决定何时、以什么条件写进报文。
- Switch 和 Indicator 是两种控件；显示实际生效值用 Indicator 绑信号，不要用 Switch 反推。Button 的“按下写一次”和 Switch 的“保持”是两种语义，AI 常把该用 Switch 的地方写成 Button。

### 2.2 绑定路径：从拖控件到运行生效

绑定横跨 DBC、sysvar 和 CANoe 工程三个地方，按顺序走一遍，哪一步漏了都能用现象定位。

1. 准备好 DBC 并分配给目标 CAN 网络；要绑 sysvar 的话，先在 Environment → System Variables 建好命名空间和变量（类型、初值、范围、读写权限）。
2. 打开 Panel Designer（CANoe 的 Tools → Panel Designer），File → New Panel，从工具箱拖控件到画布，先摆位置再改属性。
3. 右键控件 → Properties → 符号选择区，勾选 Symbol Filter（Signal / SysVar / EnvVar 等），列表只保留对应类型。
4. 在过滤后的列表里选目标：DBC 的“报文.信号”或 sysvar 的“命名空间.变量”；数值控件同时设置范围、小数位和单位。
5. 保存为 `.xvp` 到工程的 Panel 目录（与 `.cfg` 同工程），控件命名带用途和单位，方便审查。
6. 回 CANoe，在 Panel 菜单加载该 Panel；切到运行模式（Start）后 Panel 才真正刷新和接收输入。
7. 改完 Panel 要重新保存并重新加载；只保存不重新加载，运行中的界面还是旧版。

- 绑定失效的典型提示是符号缺失、控件变红或显示 `?`；原因基本是 sysvar 被改名/删除、DBC 未加载、信号被重命名，或绑到了另一个同名符号。
- `.xvp` 要随 `.cfg`、DBC 一起提交版本管理；只存在某台电脑上的手工 Panel，是最常见的“换台机器就消失”。
- 控件与 sysvar 统一命名（如 `in_AccPedal_pct`、`out_VehSpeed_kmh`），比事后翻 Designer 猜绑定关系省时间。

### 2.3 系统变量：Panel 和 CAPL 之间的公共变量

sysvar 是 CANoe 工程内的全局变量，不属于任何 DBC，可以被 Panel、CAPL、IG 等工具读写。它解决两个问题：DBC 里没有“人机输入”这类信号；想不改 DBC 就给测试脚本加开关和参数。

- 创建：Environment → System Variables，先建命名空间再建变量；类型（int / float / string / byte array）、初值、范围、读写权限都要设；类型被 Panel 绑定后再改会让绑定失效。
- CAPL 访问用 `@sysvar::命名空间::变量`；`on sysvar` 每次写入都触发，`on sysvar_update` 只在值变化时触发，选错会出现重复触发或漏触发。
- 需要按名字动态访问时，CANoe 还提供 `sysGetVariableInt` / `sysSetVariableFloat` 一类函数；不同版本签名略有差异，以本机帮助为准，静态场景优先用 `@sysvar::`（编译期能查错）。
- sysvar 是工程级共享的，几个 Panel 可以同时读写；跨 Panel 联动省事，但“谁在改这个值”更难追，按用途拆命名空间。

以下为 CAPL 语法示意，需在 CANoe 中编译验证。

```c
// accPedal、gearPos 是全局变量，声明见 2.5
on sysvar sysvar::HmiPanel::AccPedalReq
{
  accPedal = @sysvar::HmiPanel::AccPedalReq;   // 读回同一个 sysvar
  if (accPedal < 0.0)   { accPedal = 0.0; }    // 防御越界输入
  if (accPedal > 100.0) { accPedal = 100.0; }
}

// 只在值变化时处理，避免 Panel 反复写同值造成重复触发
on sysvar_update sysvar::HmiPanel::GearReq
{
  gearPos = (int)@sysvar::HmiPanel::GearReq;
}
```

- 测试场景：Panel 的 Input 连续输入同一个 60，若 `on sysvar` 每次回车都触发、`on sysvar_update` 只触发一次，说明事件类型选对了；sysvar 只负责显示与逻辑，不参与总线收发，总线上的值只认 `output()` 的那一帧。

### 2.4 双向数据流：四条链路各走各的

Panel 和总线之间不是一条线，而是几条并行路径叠加。读懂 AI 代码的关键是判断当前值走的是哪条路径。

```text
路径 A（人 → 总线）：Panel Input → sysvar → on sysvar → CAPL → output 报文 → 总线
路径 B（总线 → 人）：总线报文 → DBC 信号 → Panel 控件直接显示
路径 C（总线 → 人，带计算）：on message → CAPL 换算 → sysvar → Panel 显示
路径 D（自证）：200 ms 定时器同时写 sysvar 和报文信号，Panel 与 Trace 对照
```

- 路径 B 不需要 CAPL，报文更新后控件跟着变；路径 C 需要 CAPL，适合显示派生的物理量。
- 路径 D 是最好的自证手段：同一个物理量在两处各显示一次，不一致就说明某一层绑定或换算有问题。
- 刷新节奏不同：信号随报文输出更新，sysvar 随写入更新，Panel 自身还有刷新周期；看到 Panel 比 Trace 慢半拍，先怀疑刷新节奏。
- 单向写者原则：同一个信号或 sysvar 只允许一个写者，否则会出现 Panel 和 CAPL 互相覆盖的“值跳变”；Panel 直接绑信号时 CAPL 读到的是物理值，不要再做一次 Factor/Offset 换算。

### 2.5 车速联动：200 ms 周期、踏板积分与 GPS 递增

用一个最小可跑场景把上面的链路串起来。所有信号名、ID、数值都是通用占位，不对应任何真实 DBC。

| 信号 | 方向 | 位宽 / 类型 | Factor / Offset | 单位 | 在本场景里的角色 |
| --- | --- | --- | --- | --- | --- |
| VehSpeed | 发 | 16 bit 无符号 | 0.1 / 0 | km/h | 积分结果，Panel 仪表 + 总线主量 |
| AccPedal | 发 | 8 bit 无符号 | 1 / 0 | % | Panel 踏板输入，参与积分 |
| BrkPedal | 发 | 8 bit 无符号 | 1 / 0 | % | 制动减速度 |
| GearPos | 发 | 4 bit 无符号 | 1 / 0 | - | 挡位，值表 P/R/N/D = 0/1/2/3 |
| TurnSig | 发 | 4 bit 无符号 | 1 / 0 | - | 转向，值表 Off/Left/Right = 0/1/2 |
| GPS_Lat / GPS_Lon | 发 | 32 bit 有符号 | 0.000001 / 0 | ° | 随车速递增的纬度 / 经度 |

换算统一用 `physical = raw * factor + offset`；反算 `raw = (physical - offset) / factor` 后取整到信号位宽内。下面用 200 ms 定时器积分踏板、按车速推进 GPS，并把同一物理量同时写进 sysvar 和报文。

以下为 CAPL 语法示意，需在 CANoe 中编译验证。

```c
variables
{
  msTimer t200;                 // 单次定时器，靠重装实现 200 ms 周期
  message VehStatus msgVeh;     // DBC 报文名，示意占位
  double vehSpeed = 0.0;        // km/h
  double accPedal = 0.0;        // %
  double brkPedal = 0.0;        // %
  int    gearPos  = 2;          // 2 = N，占位
  double latDeg   = 39.904200;  // 纬度初值（占位）
  double lonDeg   = 116.407400; // 经度初值（占位）
}
on start
{
  setTimer(t200, 200);
}

on timer t200
{
  // 踏板积分：满踏板 1.0 m/s²、满制动 2.0 m/s²
  // Δv[km/h] = a[m/s²] × 3.6 × 0.2[s] = a × 0.72；踏板 1% 对应 0.0072 km/h
  vehSpeed = vehSpeed + accPedal * 0.0072 - brkPedal * 0.0144;
  if (vehSpeed < 0.0)   { vehSpeed = 0.0; }
  if (vehSpeed > 150.0) { vehSpeed = 150.0; }   // 占位上限
  // GPS 随车速递增：200 ms 位移 = v/18000 km；纬度 1° ≈ 111.32 km
  latDeg = latDeg + vehSpeed * 4.99e-7;
  lonDeg = lonDeg + vehSpeed * 4.99e-7;   // 示意：经度未乘 cos(lat)
  // 同一物理量分别写 sysvar（Panel）和报文信号（总线），其余信号同理
  @sysvar::HmiPanel::VehSpeedDisp = vehSpeed;
  msgVeh.VehSpeed.phys = vehSpeed;
  msgVeh.GPS_Lat.phys  = latDeg;
  msgVeh.GPS_Lon.phys  = lonDeg;
  output(msgVeh);
  setTimer(t200, 200);   // 不重装就只发一帧
}
```

- `accPedal` / `brkPedal` / `gearPos` 由 2.3 的 sysvar 事件更新，不要在定时器里再赋初值；其余信号同理赋值。
- 积分系数必须能对上量纲：AI 给出的“魔数”要能写出 `Δv = a × 3.6 × Δt` 的推导，否则大概率是拍的。
- `setTimer` 是单次触发，`on timer` 里忘记重装是“只发一帧”的头号原因；报文周期由这个定时器决定，和 DBC 的 `GenMsgCycleTime` 是两回事——属性只是给工具和 DUT 的约定，CAPL 仿真节点仍要自己 `output()`（详见 [DBC 与 CANoe 配置](<04-CANoe-DBC与场景(canoe-dbc-and-scenarios).md>)）。
- GPS 的 4.99e-7 是赤道附近的近似，高纬度、长距离要乘 `cos(lat)` 并考虑地球曲率，不能直接套。

### 2.6 Panel 布局分区与 CAN 基础

布局的目标是运行中一眼判断：当前值是多少、我该点哪、异常在哪。建议四个区，而不是按信号顺序堆控件。

| 区域 | 放什么 | 为什么 |
| --- | --- | --- |
| 仪表显示区 | VehSpeed 指针仪表、关键数值、AccPedal/BrkPedal 进度条 | 只读、随时可见，运行中最常看的数据放一起 |
| 踏板控制区 | AccPedal、BrkPedal 的 Input | 高频操作区，远离只读区防误触 |
| 挡位转向区 | GearPos 的 ComboBox、TurnSig 的 Switch/Indicator | 枚举类操作，旁边配指示确认实际生效值 |
| GNSS 定位区 | 经纬度 Output、raw 与物理值双显示 | 换算类问题在这里一眼看出来 |

- 每个区顶部放一行只读文本，写清“控件绑的是哪个信号/sysvar”；控件命名带方向、单位和含义（`in_AccPedal_pct`、`out_VehSpeed_kmh`），只读区与输入区在视觉上要能区分，避免把显示值误当输入点进去。

Panel 之外，还要确认 CANoe 真的在正确的通道上收发。台架排查先做这五项最小检查：

| 项目 | 作用 | 最小检查 | 与 Panel / CAPL 的关系 |
| --- | --- | --- | --- |
| 通道映射 | 把 CANoe 硬件通道和网络（CAN1/CAN2）对应起来 | Hardware 配置里硬件通道 → 网络通道；DBC 分配给对应网络 | 映射错：CAPL 正常编译、Panel 正常输入，Trace 里就是没帧 |
| 波特率 | 全网一致才可能正常收发 | 如 500 kbit/s，CANoe、DUT 与其他节点一致 | 不一致：错误帧、Bus Off，`output()` 发不出去 |
| 采样点 | 决定每一位在哪个时刻被采样 | 常见目标 75%–80%（按项目规定），所有节点接近同一值 | 偏差大：高负载、长线下偶发错误帧和丢帧 |
| 120 Ω 终端电阻 | 抑制反射、稳定隐性电平 | 线性总线两端各一个；断电测等效约 60 Ω | 台架上只有 CANoe 且未端接时，先怀疑“没人 ACK” |
| DBC 定义 | 把字节解释成有名字、有换算规则的信号 | 报文 ID、信号位布局、发送节点与 DUT 一致 | Panel 绑信号依赖 DBC；DBC 错则显示对、总线值错 |

- 单节点台架要注意 ACK：CAN 发送端需要至少一个其他节点应答，否则会持续重发并进入错误状态；只有 CANoe 一个节点时，先接入 DUT 或第二个节点，再判断“报文发不出去”。波特率、采样点改完要重启测量或重新初始化通道，保存配置文件不等于当前测量已生效。

## 3. 测试场景

### 3.1 Panel 输入 60 km/h → Trace raw 600

- 目的与步骤：验证“Panel 输入 → sysvar → CAPL → 报文信号”整条链的绑定和换算（VehSpeed 的 Factor = 0.1）；Input 绑 sysvar `HmiPanel::VehSpeedReq`（float），CAPL 在 `on sysvar` 里写入 `msgVeh.VehSpeed.phys` 并周期 `output`，运行模式输入 60。
- 判据与坑：Trace raw 应为 600、物理值 60.0；若 raw 也是 60，说明写的是 raw 或因子没生效；若值来回跳，先查是否还有第二个写者。

### 3.2 经纬度 raw 与 Factor 0.000001 对照

- 目的与步骤：验证 32 位有符号信号 + 小因子的精度和符号处理；用占位地址 39.904200 / 116.407400，raw 应约为 39904200 / 116407400，Panel 输入物理值，Trace 看字节段 raw。
- 判据与坑：raw × 0.000001 与输入一致（保留 6 位小数）；南纬/西经为负 raw，Trace 里必须按有符号解释；Factor 写反成 1e6 会得到 3.99e13 量级，一眼可辨。

### 3.3 挡位与转向灯联动

- 目的与步骤：验证枚举映射（Value Table、sysvar 类型、Panel 显示一致性）；ComboBox 绑 sysvar `GearReq`，CAPL 写入 `msgVeh.GearPos`，旁边 Indicator 直接绑 GearPos 信号显示，Switch 同理控制 `TurnSig`。
- 判据与坑：选 D 时 raw = 3、选 Left 时 raw = 1，面板指示与 Trace 一致；值表照抄文字顺序而不是 DBC 值（DBC 里 1=R、2=N 很常见）会导致显示 D 实际发 2。

### 3.4 200 ms 周期与积分方向

- 目的与步骤：验证定时器重装、积分方向和边界钳位；踏板 0 → 50% 保持 1 s → 0，再踩制动，观察 VehSpeed 每 200 ms 的变化。
- 判据与坑：50% 踏板时约 +0.36 km/h/200 ms（1 s 约 +1.8 km/h）；松踏板后保持；制动下降斜率约为上升的 2 倍。忘记重装定时器只发一帧；积分用了物理值却按 raw 推系数，结果差 10 倍。

### 3.5 Panel 未运行时的现象对照

- 目的与步骤：把“UI 层没显示”和“总线层没数据”分开；只跑 CAPL、不加载 Panel，观察 Trace；再加载 Panel 但不进运行模式；最后正常启动 Panel。
- 判据与坑：Panel 未加载时总线数据仍正常，只是看不到界面；加载但未进运行模式时控件不刷新、不接收输入。把“Panel 没显示”直接当成“CAPL 没执行”是典型误判，先用 Trace 证明总线层。

## 4. 速查表

| 要做的事 | 位置 / 语法（示意） | 验证方法 |
| --- | --- | --- |
| 建 sysvar | Environment → System Variables → 新建命名空间/变量 | Symbol Filter 里能选到该变量 |
| Panel 绑定符号 | 控件 Properties → Symbol Filter → 选 Signal / SysVar | 运行模式改变量，看控件是否跟随 |
| CAPL 读写/监听 sysvar | `@sysvar::命名空间::变量`；`on sysvar` / `on sysvar_update` | Write 输出对照与触发次数 |
| 监听信号/报文 | `on signal VehSpeed` / `on message VehStatus` | Trace + Write 对照 |
| 周期任务 | `msTimer` + `on start` + 每周期重装 `setTimer` | 看周期和是否只发一帧 |
| 发送报文 | `msg.X = ...; output(msg);` | Trace 看 raw 与物理值 |
| 换算核对 | `physical = raw * factor + offset` | 手算反算 raw，与 Trace 字节对照 |

## 5. 坑与 AI 审查点

- **Panel 没加载或没进运行模式**：控件不刷新、输入无效，但 CAPL 和 Trace 完全正常；先看 Panel 是否加载、是否 Start，再怀疑脚本。
- **绑错 sysvar**：同名不同命名空间、变量改名后绑定失效、绑到另一个变量的旧名字；对照 Symbol Filter 里的完整路径审查。
- **单位与换算**：Panel 显示的是物理值，Input 输 60 要靠 Factor 0.1 变成 raw 600；把 raw 当物理值直接输，结果差 10 倍甚至 1e6 倍。
- **UI 与 CAPL 刷新节奏不同、同一个符号多个写者**：信号随报文更新、sysvar 随写入更新、Panel 自身有刷新周期，Panel Input 和 CAPL 定时器同时写一个符号时值还会跳变；时序证据用 Trace 时间戳而不是 Panel 截图，写者清单只留一个。
- **`on sysvar` 与 `on sysvar_update` 选错**：前者每次赋值都触发，后者只在值变化时触发；用于计数、发报文前先想清楚要哪种。
- **类型不匹配与截断**：int 型 sysvar 存 2.5 会截断，float 型存大整数会丢精度，控件小数位为 0 会遮住小数部分。
- **想当然访问 raw**：CAPL 里 `$信号名` 是物理值；取 raw 用 `$信号名.raw`（`msg.信号名` 默认也是 raw，物理值要 `.phys`）。别把 `$信号` 当 raw 比较；换算结果用 Trace raw 列反算复核。
- **AI 编造不存在的控件/事件 API**：例如凭空写 `panel.SetValue()`、`on panel_change` 之类；Panel 与 CAPL 的接口以控件 Symbol 绑定、`@sysvar::` 和 `on sysvar` 为主，编译不过通常就是编造。

## 6. 自测题（附简短答案）

1. Panel Input 输入 60 km/h，Trace 里 raw 却是 60，最可能是什么问题？答：把物理值直接写成了 raw，或 Factor 没生效/绑错控件；按 `raw = (60 - 0) / 0.1 = 600` 手算即可判定。
2. Panel 绑了 `HmiPanel::GearReq`，CAPL 监听 `HmiPanel2::GearReq`，会发生什么？答：Panel 写的是另一个变量，CAPL 不触发；界面有动作、逻辑不动，先核对命名空间全路径。
3. 显示类控件和输入类控件，分别优先绑 DBC 信号还是 sysvar？答：显示优先绑信号（报文更新自动刷新）；输入优先绑 sysvar（人机与总线解耦，CAPL 控制写入时机）。
4. `on sysvar` 和 `on sysvar_update` 的区别是什么？答：前者每次写入触发，后者仅值变化触发；Panel 重复写同值时用错会重复发报文或重复计数。
5. 50% 踏板、满量程 1 m/s²、200 ms 周期，车速每周期增加多少？答：a = 0.5 m/s²，Δv = 0.5 × 3.6 × 0.2 = 0.36 km/h；算错通常是漏了 Δt 或没乘踏板比例。
