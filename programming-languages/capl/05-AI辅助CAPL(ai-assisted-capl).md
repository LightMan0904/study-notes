# AI 辅助 CAPL：编译通过只是第一关

> 更新：2026-12-08 ｜ 标签：AI 协作, 代码审查, Python/CAPL ｜ 适用：借助 AI 生成测试脚本的工程师
> AI 总目录：[ai-assisted-testing](../../ai-assisted-testing/README.md)

## 1. 这一篇讲什么

- 读者画像：车载测试工程师，用 CAPL 在 CANoe 里做信号仿真、周期发送、超时判断和 Panel 联动；脚本主要让 AI 生成，自己能读懂、能改、能验证，但不以从零手写为目标。
- 本篇目标：认清 CAPL 比 Python 更容易被 AI 写错的地方，用一套固定流程把错误挡在车架之前。
- 一句话原则：**场景与公式人定，骨架 AI 打底，逐行审 + 车架验证；看不懂的代码不用。**
- 示例约定：信号用 `VehSpeed`，报文 ID 用 `0x123`，sysvar 用 `ManualSpeed`；所有 CAPL 代码均为语法示意，需在 CANoe 编译验证；不出现公司 DBC、真实信号名、真实报文 ID 和真实日志。

## 2. 核心内容

### 2.1 为什么 CAPL 的 AI 风险更高

- **语料少**：公开的 CAPL 代码远少于 Python/C，AI 学到的经常是「看起来像 C 的 CAPL」。
- **语法专有**：事件驱动、无 main 函数、`$信号`/`@sysvar`、`message`/`output`、定时器类型，都是 Python/C 里没有的东西。
- **编译通过 ≠ 逻辑正确**：单位、Factor/Offset、字节序、信号是否真的在发，编译器都不会替你验证。
- **AI 不知道你的 DBC**：它只能猜信号名和报文 ID，而这个「猜」就是幻觉的源头。

| 风险来源 | 典型表现 | 应对 |
|---|---|---|
| 语料少、专有语法多 | 混进 C/Python 写法，或调用不存在的函数 | 一次只生成一个事件块，给可编译的参考片段 |
| 与 DBC 强绑定 | 信号名/报文 ID 编造，编译或加载时报未知符号 | 提示词里直接给脱敏信号清单，禁止自创 |
| 编译检查宽松 | 编译 0 error，运行时单位、符号、字节序全错 | 编译只是第 1 步，必须看 Trace 原始字节 |
| 生成的是片段不是工程 | 事件块之间状态不共享、定时器没人清理 | 人设计事件与状态，AI 只补局部实现 |

### 2.2 五类高频 AI 错误

| 错误类型 | 现象 | 如何发现 | 如何修 |
|---|---|---|---|
| `msTimer` 单位 | 周期慢/快 1000 倍，想 500 ms 实际 500 s 或 0.5 ms | 在定时器回调里打时间戳，连续看 3 次实际间隔 | `timer` 以**秒**为单位、`msTimer` 以**毫秒**为单位；500 ms 用 `msTimer` 写 500，用 `timer` 写 0.5 |
| Offset 符号 | 物理值和期望差一个偏移，零点/负值明显不对 | 手算 0、中间值、最大值三组 raw↔物理值，与 Trace 解码值对照 | 公式写成 `phys = raw * factor + offset` 贴在代码上方；反向 `raw = (phys - offset) / factor`，不让 AI 推 |
| 混入 Python 语法 | 编译报 syntax error；`print`、`def`、`range`、`True` 不认识 | 先看第一处报错是不是 Python/C 写法，再看函数是否存在 | 给 AI 一段能编译的 CAPL 参考片段，要求「模仿这个写法」 |
| 数组初始化 | 编译报错；长度和 DLC 不一致；只填一半字节；下标越界 | 编译错误；打印 `elcount()` 和首尾元素；Trace 看未赋值字节 | 声明后循环赋值，长度与 DLC 对齐，下标从 0 起、最后一位是 `dlc-1` |
| 信号名幻觉 | `$VehSpeed` 在 DBC 里不存在；编译/加载报未知符号，或静默取到 0 | 把每个 `$信号` 在 DBC 里逐个搜；Trace 看目标报文 | 提示词给「信号名/报文 ID/DLC/单位/范围」清单，明确禁止编造 |

- **单位类错误先实测再信记忆**：`timer` 和 `msTimer` 的时间基准不同，写错一比就是 1000 倍误差；用 `write` 打时间戳测 3 次，比背文档可靠。

### 2.3 验证流程：五步，一步都不能省

| 步骤 | 做什么 | 通过判据 |
|---|---|---|
| 1. 编译 | 编译整个 CANoe 工程，不是只看 AI 给的那一段 | 0 error；warning 逐条看完 |
| 2. Trace 原始字节 | 打开目标报文，看 raw byte，不看 Panel 显示 | 每个字节与手算一致；单位、符号、字节序都对 |
| 3. Panel 输入对照 | 输入典型值和边界值，看信号是否按设计变化 | 物理值 = raw × factor + offset；联动方向正确 |
| 4. 边界/脏数据 | 0、最大值、负值、无效值、跳变、停发 | 不崩溃、不卡死；按设计进入超时或默认策略 |
| 5. 车架复测 | 换真实节点和真实总线时序重跑同一场景 | 与台架结论一致；差异能解释清楚 |

- 每步留证据：编译截图、Trace 保存、Panel 输入记录，报告里能复现才算数。
- 台架通过不等于车架通过：真实节点的发送时序、负载、唤醒行为都可能不一样。

### 2.4 分工原则：人定规则，AI 写骨架

| 环节 | 人负责 | AI 负责 |
|---|---|---|
| 场景与判据 | 定测试场景、期望值、超时阈值 | 不参与 |
| 公式与信号 | 定 Factor/Offset、单位、字节序、信号清单 | 不参与 |
| 代码骨架 | 审事件块划分和状态设计 | 打底写实现 |
| 逐行审查 | 每行都要能解释作用 | 按意见改 |
| 验证 | 编译、Trace、Panel、车架复测 | 给验证点和测试建议 |

- 总结成一句：**场景与公式人定，骨架 AI 打底，逐行审 + 车架验证。**
- **「看不懂不用」**：任何一行解释不清作用，就不合入；让 AI 换成更笨的写法，或自己重写这一行。
- 人负责「对不对」，AI 只负责「写出来」；不要把判断权交出去。

## 3. 测试场景

四个场景都只给骨架和验证点；替换信号前先确认 DBC 里真的有这个信号。

### 3.1 车速模拟：按固定步长爬坡再清零

```c
// CAPL 语法示意，需在 CANoe 编译验证
variables {
  msTimer tRamp;
  float vehSpeed;
}
on start { vehSpeed = 0.0; setTimer(tRamp, 100); }  // msTimer：100 ms 一步
on timer tRamp {
  vehSpeed = vehSpeed + 1.0;          // 约每秒 +10 km/h
  if (vehSpeed > 120.0) vehSpeed = 0.0;
  $VehSpeed = vehSpeed;               // 需 DBC 中存在该信号
  setTimer(tRamp, 100);
}
on stop { cancelTimer(tRamp); }
```

- 验证：Trace 看周期是否 100 ms 左右、发送值是否单调爬升；Panel 输入对照目标车速；到 120 是否按设计清零。

### 3.2 周期发送：100 ms 发一帧，字节 1 滚动计数

```c
// CAPL 语法示意，需在 CANoe 编译验证
variables {
  msTimer tTx;
  message 0x123 msg;
  byte counter;
}
on start { msg.dlc = 8; counter = 0; setTimer(tTx, 100); }
on timer tTx {
  msg.byte(0) = 0x01;
  msg.byte(1) = counter;
  counter = counter + 1;
  output(msg);
  setTimer(tTx, 100);                 // 每个周期都要重新装定时器
}
on stop { cancelTimer(tTx); }
```

- 验证：Trace 统计周期均值和抖动、计数是否连续；停工程后确认没有残留发送（定时器已清理）。

### 3.3 超时检测：500 ms 内没收到 `0x123` 就判超时

```c
// CAPL 语法示意，需在 CANoe 编译验证
variables {
  msTimer tTimeout;
}
on start { setTimer(tTimeout, 500); } // 500 ms 后第一次检查
on message 0x123 {
  setTimer(tTimeout, 500);            // 每收到一帧就重新计时
}
on timer tTimeout {
  write("timeout: no 0x123 within 500 ms");
  // 这里按设计置超时标志，Panel 或下一条报文里体现
}
on stop { cancelTimer(tTimeout); }
```

- 验证：正常发送时不应报超时；人为停发目标报文，应在约 500 ms 后触发；恢复发送后状态能回到正常。

### 3.4 Panel 联动：控件写 sysvar，CAPL 同步到信号

```c
// CAPL 语法示意，需在 CANoe 编译验证
on sysvar ManualSpeed {
  $VehSpeed = @ManualSpeed;           // Panel 控件写 sysvar，这里映射到信号
  write("speed = %f", @ManualSpeed);
}
on key 's' {
  $VehSpeed = 0.0;                    // 按键复位，方便对照 Trace
}
```

- 验证：Panel 拉滑块后 Trace 里信号应跟着变；边界值（0、最大值）不越界；按键复位后 Trace 立即归零。

## 4. 提示词模板与审查清单

### 4.1 生成模板（复制后替换方括号）

```text
角色：你是写 CANoe CAPL 的工程师，代码要能在 CANoe 编译并能在 Trace 里验证。
任务：[一句话，例如「每 100 ms 发送一帧 0x123，字节 0 固定 0x01，字节 1 滚动计数」]
信号/报文清单（只用这些，禁止自己起名）：
- 报文 0x123，DLC 8，周期 100 ms
- 信号 VehSpeed（报文 0x456）：factor 0.1，offset 0，单位 km/h，范围 0–200
联动逻辑：
1. [on start / on message / on timer 分别做什么，状态怎么变]
2. [超时、停止、复位时怎么处理，定时器谁清理]
语法约束：
- 只用 CAPL 内置类型和函数，不要混 C/Python 写法（不要 print/def/range/True）
- 定时器用 msTimer，setTimer/cancelTimer 成对，on stop 里清理
- 数组声明后用循环赋值，长度与 DLC 对齐，下标从 0 开始
输出格式：
- 先给 5 行设计说明（事件块、变量、定时器），再给代码
- 每个事件块和关键行加注释；最后列出「需要在 Trace 中核对的点」
- 不确定的 API 标注「需在 CANoe 帮助中确认」，不要编造
```

- 给信号清单时只给脱敏导出：名称、报文 ID、DLC、factor、offset、单位、范围；**不要贴整个 DBC 文件**。
- 一次只让 AI 写一个场景或一个事件块，拿到能编译的版本后再让它扩。

### 4.2 审查清单（每项打勾再上 Trace）

| 检查项 | 查什么 | 常见错误 |
|---|---|---|
| 事件块 | `on start`/`on message`/`on timer`/`on sysvar` 是否齐全，有没有漏清理入口 | 定时器启动了但没人停 |
| 变量声明 | 是否在 `variables` 里声明、类型和初值合理、命名不冲突 | 用了没声明；局部/全局搞混 |
| 定时器单位 | `timer`（秒）还是 `msTimer`（毫秒）；周期回调里是否重新 `setTimer` | 500 ms 在 `timer` 下要写 0.5；写成 500 会变 500 s |
| Factor/Offset | 物理值↔raw 换算符号；`$信号` 赋值到底是物理值还是 raw | 正负号、乘除反了 |
| 字节序 | Intel/Motorola、start bit 与 DBC 一致；多字节信号有没有拼反 | 手拼字节时高低位颠倒 |
| 信号是否存在 | 每个 `$信号` 都能在 DBC 中搜到；没有自创缩写 | AI 编造信号名 |
| 报文 ID/DLC | ID 与 DBC 一致；DLC 与信号长度一致；byte 下标不越界 | DLC 写错，只填一半字节 |
| output | 发送前 dlc 和数据都赋好；周期发送有没有重复/丢帧 | 先 `output` 后赋值 |
| 清理定时器 | `on stop`、状态切换、退出时 `cancelTimer` | 定时器叠加，退出后还在发 |

## 5. 坑与反模式

| 反模式 | 后果 | 正确做法 |
|---|---|---|
| 把真实 DBC、项目工程贴进公共 AI | 泄密；AI 还会补出不存在的信号 | 只给脱敏信号清单和结构 |
| 让 AI 一次生成整个仿真工程 | 事件块互相打架，没人能逐行审 | 一次一个场景/事件块 |
| 只看编译通过就交付 | 单位、符号、字节序全错也能编译过 | 必须过 Trace 原始字节和车架 |
| AI 编的信号名直接用 | 编译报未知符号，或静默取 0 | 逐个在 DBC 搜，对不上就改 |
| 定时器不用 `msTimer`、结束不 `cancelTimer` | 周期漂移、重复发送、退出后还在跑 | 统一 `msTimer` + 成对 set/cancel |
| 在 `on message` 里做耗时循环 | 阻塞其他事件，Trace 丢帧或卡顿 | 回调只做轻量处理，重活用定时器分步 |
| 「看不懂但能编译」就合入 | 逻辑错误带进车架，返工成本高 | 看不懂不用，换笨写法或重写 |

## 6. 自测题（先答，再看答案）

1. 为什么 CAPL 的 AI 生成风险比 Python 更高？—— 语料少、语法专有，而且编译通过不代表逻辑正确。
2. 想定时 500 ms，`timer` 和 `msTimer` 分别怎么写？—— `timer` 写 0.5（单位秒），`msTimer` 写 500（单位毫秒）；不确定用时间戳实测。
3. AI 把 Offset 符号写反，怎么最快发现？—— 手算 0、中间值、最大值的物理值，和 Trace 解码值对照。
4. 编译通过后的验证顺序是什么？—— Trace 原始字节 → Panel 输入对照 → 边界/脏数据 → 车架复测。
5. 什么情况下应直接拒绝 AI 生成的 CAPL？—— 有一行解释不清作用、信号在 DBC 里找不到、定时器没有清理。
