# CAPL 事件模型与语法：没有 main 的脚本怎么跑起来

> 更新：2026-12-08 ｜ 标签：CAPL, CANoe, 事件驱动, 变量作用域, 控制流 ｜ 适用：CAPL / CANoe（语法示意，需 CANoe 编译验证）

## 1. 这一篇讲什么

- 读者画像与目标：CAPL 主要靠 AI 生成，能读懂、能改、能在 CANoe 台架/车架上验证；本篇要求看到一段 CAPL 能认出事件块、变量声明位置和混入的 Python/C 语法，并知道怎么验证。
- 核心结论：CAPL 没有主函数，整份脚本是一组「等事件来才执行」的回调，正好对应整车节点「等报文、等定时器、等按键」的行为。
- 覆盖：事件表、程序结构、数据类型与数组、作用域、`write()`、控制流、CAPL 与 C 差异；报文/信号/定时器细节见 02 篇。所有代码都是语法示意，必须在 CANoe 里编译，再用 Trace / Write 窗口验证。

## 2. 核心内容

### 2.1 核心：CAPL 没有 main，代码块「等事件来才执行」

C 程序从 `main()` 顺序执行；CAPL 编译单元没有入口点，CANoe 在测量期间按事件调度一个个 `on ...` 块。CAPL 里没有 main 入口，不要按 C 习惯写 `main()`，写了也不会被调用。
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { int gMsgCount = 0; }        // 全局：跨事件块保活
on start          { write("measurement start"); gMsgCount = 0; }
on message 0x123  { gMsgCount++; }      // 每收到一帧就进这里一次
```

- 事件块只能被动等待：没有对应事件就不执行；「先跑哪段」由事件顺序决定，不由代码位置决定。
- 全局变量是事件之间唯一的黏合剂（计数器、上电状态、超时时间戳都放 `variables { }`）；同一事件块会被反复调用，只跑一次的初始化放 `on start`。
- 事件处理是单线程的：一个块里长时间忙等会卡住整个仿真，延时一律用定时器。
- 仿真节点与被测 ECU 的行为模型一致：都是「收到输入 → 计算 → 输出」，CAPL 写的是节点行为，不是测试步骤。

### 2.2 事件表：六个最常用的事件块

| 事件块 | 触发时机与作用 | 典型用途 | 注意 |
| --- | --- | --- | --- |
| `on start` | 测量启动后执行一次：初始化 | 初始化变量、启动第一个定时器、打印基线 | 只跑一次，初始化都放这里 |
| `on message` | 收到匹配的 CAN 报文 | 监听/响应被测节点、统计、触发状态迁移 | 过滤条件写 ID 还是符号名要明确 |
| `on timer` | 定时器到期 | 周期发送、超时判定、状态机节拍 | 一次性；周期发送要在块内重设 |
| `on key` | 交互层按键被按下 | 手动激励、单步调试、触发发送 | `<ESC>`、`<F7>`~`<F9>` 不支持 |
| `on sysvar` | 系统变量值发生变化 | Panel/系统变量驱动仿真模式切换 | 用全限定名「命名空间::变量」 |
| `on signal` | 信号值发生变化 | 只关心有效变化时做记录/校验 | 同值重复接收不触发，见 `on signal_update` |

上表六个事件块，各给一条最小示例：
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { msTimer tTick; int gRun = 0; message 0x123 vehMsg; }

on start                { setTimer(tTick, 100); }                    // 启动节拍
on message 0x123        { gRun = 1; }                                 // 收到状态帧才开始动作
on timer tTick          { if (gRun) write("tick"); setTimer(tTick, 100); }
on key 'a'              { output(vehMsg); }                           // 按 a 手动发一帧
on sysvar Panel::Enable { gRun = @Panel::Enable; }                   // 面板开关驱动仿真
on signal VehSpeed      { write("speed changed: %f", this); }         // 只在值变化时回调
```

- `on preStart` 在测量真正开始前执行、`on stopMeasurement` 用来收尾（都不是必需）；`on signal_update` 每次收到都回调（哪怕值没变），`on signal` 只在值变化时回调。
- 通配事件 `on message *` 只接「没有被更具体处理块接走」的报文（02 篇细讲），不要拿它当「监听全部」。

### 2.3 程序结构：variables 块、includes、事件块、用户函数

- `includes { #include "x.cin" }`：放文件最顶部，每行一个文件；`.cin` 本身必须是合法 CAPL 程序，也可以再 include；相对路径按 CANoe 搜索顺序查找。
- `variables { }`：全局变量、报文对象、定时器都在这声明，全局只声明一次；初始化只能用常量表达式。
- 用户函数：可省略返回类型（等价 `void`）；支持重载；数组按形式参数传递；参数有类型检查，类型不匹配编译报错。
- 事件块：`on <事件> [条件] { }`，不能嵌套事件块，也不能写进 `variables` 块。
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
includes { #include "VehCommon.cin" }       // include 块必须在文件顶部
variables { int gLimit = 0; message 0x123 vehMsg; }
int Clamp(int v, int lo, int hi)            // 用户函数：省略返回类型即 void
{ if (v < lo) return lo; if (v > hi) return hi; return v; }
```

- 审查顺序跟编译器报错顺序一致：先看 `includes`/`variables` 有没有漏声明，再看函数签名，最后看事件块逻辑；用户函数里的局部变量默认静态（见 2.4），别按 C 习惯假设每次调用清零。

### 2.4 数据类型、数组、作用域与 `write()` 输出

| 类型 | 位宽 | 说明 |
| --- | --- | --- |
| `byte` | 无符号 8 位 | 原始字节、小计数 |
| `char` | 8 位 | 字符/字符串元素；字符串就是 char 数组 |
| `word` | 无符号 16 位 | 短计数、端口号 |
| `int` | 有符号 16 位 | **不是 32 位**：超过 32767 会溢出 |
| `dword` | 无符号 32 位 | 时间戳、大计数 |
| `long` | 有符号 32 位 | 需要负数的累计值 |
| `int64`/`qword` | 8 字节 | 纳秒时间、64 位信号 |
| `float`/`double` | 8 字节 | 两者是同一类型（IEEE 双精度） |

- 字符串与数组：CAPL 没有独立的 `string` 类型，字符串用 `char` 数组、处理用 CAPL 内建字符串函数；数组下标从 0 开始，长度用 `elCount()`，支持多维。
- 作用域与变量寿命：`variables { }` 里的变量对所有事件块和函数可见；函数/事件块内声明的变量只在该块内可见，且局部变量默认静态——初始化只在程序启动时执行一次，函数返回后值仍保留；新版本可用 `stack` 关键字改为每次调用重新初始化（版本相关，以车架 CANoe 版本为准）。
- `write()` 是 printf 风格：`%d`/`%x`/`%f`/`%s`/`%ld`/`%lld` 按类型选；编译器不检查格式字符串，写错不报错、只显示乱值。
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables
{
  int  gTable[3] = {10, 20, 30};          // 数组：0 起下标
  char gName[16] = "vehSim";              // char 数组可用字符串初始化
}

on start
{
  int i;
  for (i = 0; i < elCount(gTable); i++) write("table[%d]=%03d", i, gTable[i]);
  write("name=%s", gName);
}
```

- 数组越界会被检查：下标小于 0 或超出元素个数会触发运行错误；全局初始化只能是常量表达式，需要计算出来的初值放到 `on start` 里做。

### 2.5 控制流：if / else if / else、for / while / switch

以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
on message 0x123
{
  int i;
  float v = this.VehSpeed.phys;               // 物理值，02 篇细讲
  if (v > 120.0)     write("overspeed");
  else if (v > 80.0) write("high speed");     // 没有 elif，必须写 else if
  else               write("normal");

  for (i = 0; i < 3; i++) if (i == 1) continue;
  while (v > 0.0) { v = v - 10.0; if (v < 1.0) break; }   // 仅示意，事件块里不要忙等

  switch (this.GearPos)
  { case 0: write("gear N"); break;  case 1: write("gear D"); break;  default: write("gear other"); break; }
}
```

- 没有 `elif`：CAPL 只认 `else if`，`elif` 会编译报语法错误——AI 生成代码最常见的错；花括号和分号同样不能省，CAPL 不靠缩进划分语句块。
- `for`/`while`/`switch`/`break`/`continue` 语义与 C 接近；`do...while` 不建议用，统一写 `while`。
- 事件块里不要 `while (1)` 或长时间循环等条件：单线程会被卡住、仿真停摆；等条件成立用定时器轮询。
- `switch` 的 `case` 后跟常量，每个分支记得 `break`，否则继续往下执行。

### 2.6 CAPL 与 C 的差异表（读 AI 代码时逐条对）

| 维度 | C | CAPL |
| --- | --- | --- |
| 入口与执行 | `main()` 顺序执行 | 无 main；事件块由 CANoe 调度、反复进入 |
| `int` 宽度 | 常见 32 位 | 16 位（`long` 才是 32 位） |
| 局部变量 | 栈上、每次新值 | 默认静态、跨调用保活（`stack` 可改，版本相关） |
| 数组 | 下标 0 起 | 下标 0 起；静态初始化只能常量；`elCount()` 取长度 |
| 字符串 | `char*` + 标准库 | `char[]` + CAPL 内建字符串函数 |
| 信号/报文/系统变量 | 无 | `$Signal` 物理值；`message` + `output()`；`@命名空间::变量` |
| 定时器 | 无内建定时器 | `msTimer` 毫秒 / `timer` 秒，配 `setTimer`/`cancelTimer` |
| 头文件 | `#include "x.h"` | `includes { #include "x.cin" }` |
| 输出/延时 | `printf`、`sleep` | `write()` 到 Write 窗口；定时器代替延时 |
| 指针/异常 | 指针、try/catch | 基本不用指针；无 try/catch，运行错误直接暴露 |

## 3. 测试场景

**场景 1：启动初始化（on start）——测量开始清零、打印基线、启动第一个定时器**
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { msTimer tTick; long gCycle = 0; }
on start { gCycle = 0; write("start: cycle reset"); setTimer(tTick, 1000); }
on timer tTick
{ gCycle++; write("cycle=%ld", gCycle); setTimer(tTick, 1000); }   // 不重设只触发一次
```
验证：Write 窗口第一行应为 `start: cycle reset`，之后每秒一行递增。常见失败：初始化写进 `variables` 块却用了变量表达式（只能常量）；`on start` 里忘了启动定时器。

**场景 2：周期发送（msTimer + on timer）——以 100 ms 周期发一帧占位报文**
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { message 0x123 vehMsg; msTimer tSend; int gSeq = 0; }
on start { setTimer(tSend, 100); }
on timer tSend
{
  vehMsg.dlc     = 2;
  vehMsg.byte(0) = gSeq;
  output(vehMsg);              // 赋值不等于发送，必须 output
  gSeq++;
  setTimer(tSend, 100);
}
```
验证：Trace 里看周期是否接近 100 ms、DLC 是否为 2、序号是否连续；再看 Bus Statistics 负载。常见失败：`on timer` 里没重设定时器（只发一帧）；漏 `output()`（Trace 里没有帧）。

**场景 3：按键触发（on key）——按键发一帧/切状态，方便台架上手动激励**
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
variables { message 0x123 vehMsg; int gMode = 0; }
on key 'a'
{
  gMode = (gMode + 1) % 2;     // 0/1 切换
  vehMsg.dlc = 1;  vehMsg.byte(0) = gMode;
  output(vehMsg);
  write("mode=%d", gMode);
}
```
验证：CANoe 窗口激活时按键，Write 窗口出现 mode 变化、Trace 出现一帧；不按键就没有帧。常见失败：窗口不在前台按键收不到；把 `<ESC>`/`<F7>`~`<F9>` 设为触发键（不支持）；`on key "a"` 用了双引号（应为单引号）。

**场景 4：信号变化监听（on signal / on signal_update）——验证被测节点输出行为**
以下为 CAPL 语法示意，需在 CANoe 中编译验证。
```c
on signal VehSpeed
{
  write("changed: %f (raw=%f)", this, this.raw);
}
on signal_update AccPedal
{
  write("updated: %f", this);   // 同值重复接收也会进来
}
```
验证：值变化时 `on signal` 才打印；周期帧反复来信但值不变时只有 `on signal_update` 打印。常见失败：把「周期收到」当「值变化」，用 `on signal` 统计周期会少算；信号名大小写写错直接编译失败。

## 4. 速查表

| 项 | 写法/要点 |
| --- | --- |
| 初始化 | `on start { ... }`，只跑一次 |
| 收报文 | `on message 0x123 { ... }`；符号名则写报文名 |
| 定时 | `msTimer` + `setTimer(t, 100)`；`on timer t`；一次性，周期要重设 |
| 按键 | `on key 'a'`；功能键 `on key F1`；`on key *` 配 `switch(this)` |
| 系统变量 | `on sysvar 命名空间::变量`；读写用 `@命名空间::变量` |
| 信号 | `on signal VehSpeed`（值变化）/ `on signal_update`（每次收到）；`this` 是当前值 |
| 全局声明 | `variables { ... }`；初始化只能常量表达式 |
| 引入文件 | `includes { #include "x.cin" }`，放文件顶部 |
| 输出调试 | `write("%d", x)`，printf 风格到 Write 窗口 |
| 数组长度 | `elCount(arr)`；下标从 0 起 |
| 条件与循环 | `if / else if / else`（无 `elif`）；`for` / `while` / `switch` + `break` / `continue` |

## 5. 坑与 AI 审查点

- **Python 语法混入**：`elif`、行尾冒号+缩进、`def`、`print()`、`range()`、`len()`、`True/False/None`、`for x in list`；CAPL 用 `else if`、花括号、`write`、`elCount`。出现 `elif` 说明整段是套 Python 模板改的，必须逐行对语法、不能只改一处。
- **变量未声明**：全局变量必须在 `variables { }`、函数内变量必须先声明；AI 常在事件块里直接用 `gCount`、`speed`，编译报 unknown symbol。
- **大小写与符号名**：信号名、报文名、系统变量名区分大小写，且必须存在于 DBC/系统变量表；数字报文 ID 不与 DBC 对照——写错 ID 编译能过、Trace 里没有，别把「编译通过」当「逻辑正确」。
- **事件块写错**：`on timer(t)` 错（应为 `on timer t`）；`on key 'a'` 用单引号；`on start()` 带括号错；事件块嵌套、漏花括号都会编译失败。
- **初始化超范围**：`int` 是 16 位，计数器/时间戳用 `long`/`dword`；静态初始化只能常量表达式，别写 `int g = getTime()` 这类东西。
- **局部变量默认静态**：函数里 `int i;` 不会每次清零；需要每次归零就显式赋值，并确认车架 CANoe 版本是否支持 `stack`。
- **事件块里阻塞**：`while(1)`、长 `for`、忙等条件会卡住仿真；延时用定时器，等条件用定时器轮询。
- **数组下标/长度**：0 起下标，循环用 `elCount()`；AI 常把 `arr[1]` 当第一个元素，或写 `i <= n` 越界。
- **AI 幻觉函数**：CAPL 没有 Python 标准库；函数名拿不准就在 CAPL Function Explorer 里搜，或把光标放函数上按 F1 查帮助。

## 6. 自测题（5 题，附简短答案）

1. 为什么 CAPL 不需要 `main()`？答：CAPL 是事件驱动语言，没有主函数入口，代码块由 CANoe 在对应事件发生时调用。
2. `on timer` 里只写一次 `setTimer(t, 100)`，会周期发送吗？答：不会。定时器一次性到期，周期发送要在每次 `on timer` 里重新 `setTimer`。
3. `if (v > 1) ... elif (v > 0) ...` 会怎样？答：编译报错，CAPL 没有 `elif`，要写 `else if`。
4. CAPL 的 `int x;` 和 C 的 `int x;` 最大区别？答：位宽不同，CAPL `int` 是 16 位，超过 32767 会溢出，累计值用 `long`/`dword`。
5. 用户函数里 `int i;` 每次调用都是 0 吗？答：不是。CAPL 局部变量默认静态、保留上次值；要每次归零就显式初始化，或按版本用 `stack`。
