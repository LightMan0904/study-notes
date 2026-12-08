# CAPL 报文、信号与定时器：怎么发、怎么读、怎么等

> 更新：2026-12-08 ｜ 标签：CAPL, CANoe, 报文发送, 信号换算, 定时器 ｜ 适用：CAPL / CANoe（语法示意，需 CANoe 编译验证）

## 1. 这一篇讲什么

- 读者画像与核心结论：总线仿真脚本主要靠 AI 生成，重点是能读懂「发哪帧、发多快、信号是什么值、丢了怎么判」——报文、信号、定时器就是 CAPL 仿真的最小闭环：`on start` 起定时器，`on timer` 填信号并 `output()`，`on message` 收帧，再用一个定时器判超时。
- 覆盖：`message` 声明与 ID/DLC/`output()`、`on message` 过滤、`$Signal` 物理值与 `msg.Signal` 原始值、Factor/Offset、定时器与 `timeNow()`、周期发送、超时检测、计数器、简单状态机；不覆盖 DBC 编辑/工程配置、Panel/系统变量、诊断脚本（见后续篇），基本语法见 01 篇。
- 约定：下文假设 DBC 里报文 `VehStatus` 的 ID 是 `0x123`（占位），含 `VehSpeed`、`AccPedal`、`GearPos` 三个信号（换算示例另用 `Temp` 占位）；`0x124` 是告警帧占位。代码都是语法示意，须在 CANoe 编译验证。

## 2. 核心内容

### 2.1 报文对象：声明、ID/DLC 与 `output()`

| 声明写法 | 含义 | 审查点 |
| --- | --- | --- |
| `message 0x123 vehMsg;` | 按数字 ID 声明标准帧 | 数字 ID 不与 DBC 对照，写错也能编译 |
| `message VehStatus vehMsg;` | 按 DBC 符号名声明 | 符号名区分大小写，且必须是本节点发送的帧 |
| `message 0x123x vehMsg;` | 扩展帧（ID 后加 `x`） | 标准帧/扩展帧、通道都要写对，否则 Trace 里没有帧 |

以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { message 0x123 vehMsg; }

on start
{
  vehMsg.dlc = 2;  vehMsg.byte(0) = 0x01;  vehMsg.byte(1) = 0x02;
  output(vehMsg);                 // 显式发送：把这帧放到总线上
}
```

- 常用选择器：`msg.id`、`msg.dlc`（DLC 编码）、`msg.DataLength`（字节数，CAN FD 更直观）、`msg.can`（通道）、`msg.dir`（Rx/Tx/TXREQUEST）；`byte(x)`/`word(x)`/`dword(x)` 从第 x 个字节起读写，**x 从 0 开始**。
- `output(msg)` 发送本程序块里的 message 对象；按名字/按 ID 只是声明方式不同、`output()` 用法一致，区别是符号名会被编译器对照 DBC、数字 ID 不会。在 `on message` 里写 `output(this)` 是原样转发（网关写法），仿真节点里滥用会变成「自己发、自己收」的递归。
- **发送路径必须二选一**：DBC 里配了 `GenMsgCycleTime` 等发送属性、由交互层（IL）自动周期发送时，CAPL 只改 `$Signal` 的值；纯 CAPL 节点没有 IL 兜底，必须自己用定时器 + `output(msg)`。两条路径混用，常见结果是「编译通过，但 Trace 里周期帧还是旧值，或凭空多出一帧」。

`on message` 的过滤写法：

| 写法 | 匹配范围 |
| --- | --- |
| `on message 0x123` / `on message 123` | ID 291 的标准帧（十六进制/十进制两种写法） |
| `on message 0x123x` | 扩展帧 |
| `on message VehStatus` | DBC 符号名对应的帧 |
| `on message CAN1.0x123` | 指定通道上的帧 |
| `on message 0,1,10-20` | 多个 ID / ID 段；`on message *` 则只接没被更具体块接走的帧 |

- 具体 ID 的 `on message` 优先于 `on message *`：收到 0x123 时只进具体块，通配块不会再兜一次。
- 网关/转发代码先判断方向：`if (this.dir != Rx) return;`，否则自己发的帧会再触发回调。

### 2.2 信号访问：`$` 物理值、`msg.Signal` 原始值、`byte()` 原始字节

| 写法 | 含义 | 说明 |
| --- | --- | --- |
| `$VehSpeed` | 物理值 | 默认就是物理值，等价 `$VehSpeed.phys` |
| `$VehSpeed.raw` | 原始值 | 查 DBC 编码/反算时用 |
| `msg.VehSpeed` | 原始值 | message 选择器默认按原始值解释，**最容易误当物理值** |
| `msg.VehSpeed.phys` | 物理值 | 显式要求按 Factor/Offset 换算 |
| `msg.byte(1)` | 原始字节 | `byte(1)` 指从第 1 个字节开始取，字节下标从 0 计 |

- 换算公式（Factor/Offset 来自 DBC）：`physical = raw × factor + offset`，反算 `raw = (physical − offset) / factor`。

| 信号 | factor | offset | 物理值 | 对应 raw |
| --- | --- | --- | --- | --- |
| `VehSpeed` | 0.1 | 0 | 60.00 km/h | 600 |
| `Temp` | 0.1 | −40 | 25 °C | 650 |

以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
on message 0x123
{
  float phys = this.VehSpeed.phys;     // 物理值，按 DBC 换算
  float raw  = this.VehSpeed;          // 默认原始值；byte(0) 是原始首字节
  write("phys=%f raw=%f b0=0x%02x", phys, raw, this.byte(0));
}
```

- 写入物理值后保存的是最接近的离散 raw 值，比较浮点值要带容差；Offset 可以为负（如 −40），`raw = (phys − offset) / factor` 的符号别算反，审查公式时代入边界值手算。
- 字节序（Intel/Motorola）由 DBC 处理，`byte()` 只是原始字节顺序；不要用 `byte()` 自己拼信号，除非专门验证编码。信号名不存在或大小写错会编译报 unknown symbol，所以 AI 幻觉信号名通常在编译阶段暴露，而幻觉的数字报文 ID 不会。

### 2.3 定时器：`msTimer`、`setTimer`/`cancelTimer`、`on timer`、`timeNow()`

| 项 | 单位/说明 |
| --- | --- |
| `msTimer t;` / `timer t;` | 毫秒级 / 秒级定时器变量（不是一回事） |
| `setTimer(t, 100)` | `msTimer` 传毫秒；`timer` 版本传秒，另有秒+纳秒写法（版本相关） |
| `cancelTimer(t)` | 取消尚未触发的定时器 |
| `on timer t` | 到期回调；块内 `this` 指该定时器 |
| `timeNow()` | 当前仿真时间，**单位 10 µs**（不是 ms），dword，约 11h55m 回绕 |
| `timeNowNS()` / `timeNowInt64()` | 纳秒级时间；长时间测量用它们 |

以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { msTimer tSend; long gBase = 0; }
on start { gBase = timeNow(); setTimer(tSend, 100); }
on timer tSend
{
  write("elapsed=%ld ms", (timeNow() - gBase) / 100);   // timeNow 单位 10 µs
  setTimer(tSend, 100);              // 周期发送必须重设
}
```

- 定时器是一次性的：周期发送必须在 `on timer` 里重新 `setTimer`；只设一次就只触发一次。
- 同一时刻到期的多个定时器都会执行，但顺序未定义；触发前再次 `setTimer` 会重新计时（原来那次不再单独到达），不要在多个事件块里对同一个定时器反复设，会永远等不到预期时刻。
- `timeNow()` 不是毫秒，差值是 10 µs 单位，换算 ms 要 `/100`；dword 会在约 11h55m 后回绕，长稳测试改用 `timeNowInt64()`/`timeNowNS()`。
- 定时精度取决于硬件和工程配置，不要写「绝对 1 ms 准确」这类断言，周期抖动用 Trace 统计验证；CAPL 没有 sleep，延时/等待都要拆成定时器步骤。

### 2.4 常用模式：计数、超时、简单状态机

- 计数器用 `long`/`dword` 保存累计次数（`int` 只有 16 位，几千次就溢出），测量启动时在 `on start` 清零；简单状态机用一个 `int` 全局状态 + `switch`，状态迁移只放在少数事件块里（收帧/定时器），别到处改状态。
- 超时检测两条路：① 看门狗定时器——收到帧就 `setTimer` 喂狗，到期没再收到就判超时；② 时间戳比较——收帧时记 `timeNow()`，定时检查差值是否超过阈值（见场景 3、4）。

以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { int gState = 0; int gTimeout = 0; msTimer tCheck; }   // 0=Init 1=Run 2=Fault
on start { gState = 1; setTimer(tCheck, 100); }
on timer tCheck
{
  switch (gState)
  { case 1: if (gTimeout) gState = 2; break;    // 运行中超时进故障
    case 2: if (!gTimeout) gState = 1; break; } // 恢复后回运行
}
```

## 3. 测试场景

**场景 1：周期发送车速——每秒 10 帧，信号写物理值**
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { message VehStatus vehMsg; msTimer tSend; }
on start { setTimer(tSend, 100); }
on timer tSend
{
  vehMsg.VehSpeed.phys = 60.0;    // 物理值 60 km/h
  vehMsg.AccPedal.phys = 20.0;    // 物理值 20 %
  vehMsg.GearPos       = 3;       // 原始值 3（factor=1）
  output(vehMsg);
  setTimer(tSend, 100);
}
```
验证：Trace 里看 0x123 周期是否约 100 ms、DLC/DataLength 是否合理；Graphics 解出的物理值应是 60/20/3；再与 Trace 原始字节手算对照。常见失败：`on timer` 里没重设定时器；`output` 写成 `$VehSpeed = 60` 却没有发送路径。

**场景 2：模拟挡位与踏板——按键切挡、系统变量给踏板**
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { message VehStatus vehMsg; int gGear = 0; }
on key 'd'
{
  gGear = (gGear + 1) % 4;            // 0..3 循环
  vehMsg.GearPos = gGear;             // 原始值
  output(vehMsg);
}
on sysvar Panel::AccPedal
{
  vehMsg.AccPedal.phys = @Panel::AccPedal;   // 0..100 %
  output(vehMsg);
}
```
验证：按键一次挡位 Trace 里变一档；面板拖到 50 % 时 Trace 原始字节约为 125（factor 0.4）。常见失败：`on key` 键名写错/窗口不在前台；把系统变量当全局变量直接赋值（必须用 `@`）；周期帧被这个「立即发一帧」打乱节奏，需要时改用全局变量 + 周期帧携带。

**场景 3：检测丢失报文——看门狗定时器**
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { msTimer tWdg; int gTimeout = 0; long gRxCount = 0; }
on message 0x123
{
  gRxCount++;
  gTimeout = 0;
  setTimer(tWdg, 500);                // 每收到一帧重新喂狗
}
on timer tWdg
{
  gTimeout = 1;
  write("0x123 lost, rx=%ld", gRxCount);
}
```
验证：正常时 Write 窗口安静、`gRxCount` 递增；停发 0x123 后 500 ms 出现 lost。常见失败：忘记在 `on message` 里重设定时器（一启动就报丢失）；阈值小于正常周期（误报）；首帧从没来过时看门狗根本没启动，需要判「首次丢失」就在 `on start` 里也设一次。

**场景 4：超时告警与恢复——超时发告警帧、恢复后回正常**
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { message 0x124 alarmMsg; msTimer tWdg; int gTimeout = 0; long gFaultCnt = 0; }
on message 0x123
{
  if (gTimeout) write("recovered");
  gTimeout = 0;
  setTimer(tWdg, 500);
}
on timer tWdg
{
  gTimeout = 1;
  gFaultCnt++;
  alarmMsg.dlc = 1;  alarmMsg.byte(0) = 1;   // 1=超时告警（占位）
  output(alarmMsg);
  write("timeout #%ld", gFaultCnt);
}
```
验证：停发 0x123 后出现 0x124 告警帧且计数递增；恢复发 0x123 后出现 recovered、告警停止。常见失败：恢复分支没清 `gTimeout`（一直报）；告警帧每周期重发还是只发一次没想清楚（按需求确认为准）。

## 4. 速查表

| 需求 | 写法 |
| --- | --- |
| 声明发送帧 | `message VehStatus vehMsg;` / `message 0x123 vehMsg;` |
| 发一帧 | `output(vehMsg);` |
| 收帧 | `on message 0x123 { ... }`（`this` 是收到的帧）；符号名写 `on message VehStatus` |
| 物理值/原始值 | `$VehSpeed` / `msg.VehSpeed.phys`；原始值用 `$VehSpeed.raw` / `msg.VehSpeed` |
| 原始字节 | `msg.byte(n)`，n 从 0 起 |
| 换算 | physical = raw × factor + offset |
| 定时 | `msTimer t; setTimer(t, 100);`（毫秒）；`timer t; setTimer(t, 2);`（秒） |
| 取消/到期 | `cancelTimer(t);` / `on timer t { ... }` |
| 当前时间 | `timeNow()`（10 µs 单位）；纳秒用 `timeNowNS()` |
| 周期发送 | `on timer` 里填值 + `output()` + 重新 `setTimer` |
| 超时判定 | 收帧重设看门狗，或 `timeNow()` 差值比较 |

## 5. 坑与 AI 审查点

- **单位混用**：`msTimer` 是毫秒、`timer` 是秒，`setTimer` 传错就是 1000 倍快/慢；`timeNow()` 是 10 µs 单位不是毫秒。不要写「定时器一定精确 1 ms」这类断言，周期抖动、分辨率依赖硬件与工程配置，要看 Trace 时间戳统计。
- **定时器重复设置**：定时器一次性，周期发送必须重设；在多个事件块里重复 `setTimer` 会不断把到期时间往后推，表现为「永远不触发」或周期忽快忽慢。
- **信号名幻觉**：符号名不存在/大小写错会编译报 unknown symbol；但数字报文 ID、通道号不会被 DBC 校验，写错能编译、Trace 里没有，必须靠总线验证补上。
- **`msg.Signal` 是原始值**：AI 常写 `if (msg.VehSpeed > 80)` 当物理值判断，实际比较的是 raw（例如 60 km/h 是 600），阈值全错；要物理值就写 `.phys` 或用 `$Signal`。物理→raw 是除不是乘，`raw = (phys − offset) / factor`，offset 为负时符号更容易错，审查公式时代入 0、最大值、负值各算一遍。
- **报文未更新/字段残留**：message 对象跨事件保留上次内容，DLC 和没写的字节会沿用旧值；每次发送前显式设置本次要用的字段和 DLC，否则 Trace 里会出现「上一帧的脏数据」。
- **`output()` 与信号赋值混淆**：IL 自动周期发送时只改 `$Signal`；手动 `output()` 直接发一帧但不会更新 IL 里的值，混用会出现周期帧旧值、或额外多一帧。先确认这帧由谁负责发，再决定写法。
- **字节下标/长度**：`byte(0)` 是第一个字节；DLC 是编码值、`DataLength` 才是字节数；CAN FD 长度别按 8 字节算死。
- **局部数组/状态变量初始化**：CAPL 局部变量默认静态，函数里的数组初始化只在程序启动时执行一次，别指望每次调用都是初值；状态机的 `state` 必须放 `variables { }` 全局，声明在事件块里编译能过但行为不对（见 01 篇）。
- **Python 语法混入**：`elif`、行尾冒号+缩进、`print()`、列表/字典、`range()`、`len()`、`for x in ...` 都不是 CAPL；看到缩进块和冒号就整段退回重写，别只改报错那一行。

## 6. 自测题（5 题，附简短答案）

1. `timeNow()` 返回值的单位是什么？答：10 微秒，不是毫秒；换算毫秒要除以 100，长时间测量要防 dword 回绕。
2. `$VehSpeed` 与 `msg.VehSpeed` 有什么区别？答：前者是物理值（等价 `.phys`）；后者是 message 选择器的原始值，要物理值必须写 `msg.VehSpeed.phys`。
3. factor=0.1、offset=−40，物理值 25 °C 对应的 raw 是多少？答：`(25 − (−40)) / 0.1 = 650`。
4. 周期 100 ms 发送的最小骨架是什么？答：`variables` 里声明 message 和 `msTimer`；`on start` 里 `setTimer`；`on timer` 里填值、`output()`、再 `setTimer`。
5. 收帧后 500 ms 没再来，怎么判超时？答：在 `on message` 里重设一个 500 ms 看门狗定时器，`on timer` 到期置超时标志并告警，收到帧后取消/重设即恢复。
