# CAPL（CANoe 脚本向）

> 定位：用 CAPL 在 CANoe 里做报文/信号仿真、周期发送、Panel 联动和简单测试逻辑；代码可以借助 AI 生成，但要求能读懂、能改、能在车架上验证。
> CAPL 是 CANoe 内置语言，**不能脱离 CANoe 独立编译运行**；示例均为语法示意，需在工程中验证。

## 1. CAPL 是什么

- CANoe 内置的类 C 脚本语言，用来模拟总线节点、收发报文、响应事件、联动 Panel；
- **没有主函数**，代码块是事件回调：`on start`、`on message`、`on timer`、`on key`、`on sysvar`、`on signal`；
- 与 DBC 强绑定：报文/信号来自 DBC，CAPL 用符号名访问；
- 与 Panel 分工：Panel 管人机交互，CAPL 管总线逻辑，系统变量/信号做数据纽带。

## 2. 学习路径

| 阶段 | 内容 | 对应笔记 |
|---|---|---|
| 1. 事件模型 | 无 main、事件块、variables、控制流、函数 | [01-事件模型与语法(event-model-and-syntax).md](<01-事件模型与语法(event-model-and-syntax).md>) |
| 2. 报文/信号/定时器 | `message`、`output`、`$Signal`、Factor/Offset、`msTimer` | [02-报文信号与定时器(messages-signals-and-timers).md](<02-报文信号与定时器(messages-signals-and-timers).md>) |
| 3. Panel/sysvar | 控件、绑定、数据流、车速联动、CAN 基础 | [03-Panel系统变量与CAN基础(panel-sysvars-and-can-basics).md](<03-Panel系统变量与CAN基础(panel-sysvars-and-can-basics).md>) |
| 4. DBC/CANoe | DBC 八步、属性、Intel/Motorola、排查 | [04-CANoe-DBC与场景(canoe-dbc-and-scenarios).md](<04-CANoe-DBC与场景(canoe-dbc-and-scenarios).md>) |
| 5. AI 协作 | 五类错误、审查清单、Trace 验证 | [05-AI辅助CAPL(ai-assisted-capl).md](<05-AI辅助CAPL(ai-assisted-capl).md>) |

## 3. 运行前提

- CANoe 工程、可用 license；
- 目标 DBC（报文/信号定义）；
- 通道映射正确（软件通道 ↔ 物理端口）；
- 波特率、采样点、终端电阻与总线一致；
- 需要 Panel 时，Panel 文件放在工程目录并在运行时打开。

示例里的 `VehSpeed`、`AccPedal`、`GearPos`、`0x123` 都是通用占位；实际使用时替换为自己 DBC 中的名字。本目录不提供任何公司的 DBC/Panel。

## 4. 文件索引

| 文件 | 内容 |
|---|---|
| [01-事件模型与语法(event-model-and-syntax).md](<01-事件模型与语法(event-model-and-syntax).md>) | 事件驱动、六类事件、variables、数据类型、控制流、CAPL vs C |
| [02-报文信号与定时器(messages-signals-and-timers).md](<02-报文信号与定时器(messages-signals-and-timers).md>) | 报文/信号、`output`、`$Signal`、raw/physical、`msTimer`、周期/超时 |
| [03-Panel系统变量与CAN基础(panel-sysvars-and-can-basics).md](<03-Panel系统变量与CAN基础(panel-sysvars-and-can-basics).md>) | Panel 控件/绑定、sysvar、数据流、车速联动、通道/波特率/采样点 |
| [04-CANoe-DBC与场景(canoe-dbc-and-scenarios).md](<04-CANoe-DBC与场景(canoe-dbc-and-scenarios).md>) | DBC 八步、属性、Intel/Motorola、CANoe 配置、发不出排查 |
| [05-AI辅助CAPL(ai-assisted-capl).md](<05-AI辅助CAPL(ai-assisted-capl).md>) | AI 五类错误、审查清单、提示词模板、Trace 验证 |

## 5. 能力边界

| 层级 | 内容 |
|---|---|
| 能独立读/改 | 事件块、报文/信号、定时器、Panel 绑定、DBC 字段含义 |
| 借助 AI 生成 | 完整仿真脚本、复杂换算/状态机、测试模块 |
| 必须会验证 | CANoe 编译、Trace 原始字节、Panel 输入对照、车架复测 |
| 下一步 | CAPL test module、诊断/刷写脚本、复杂故障注入 |

## 6. 约定

- CAPL 代码块只作语法示意，**需在 CANoe 中编译验证**；不要声称已在某设备上运行。
- 不提交公司 DBC、Panel、真实报文/信号名/ID；示例用通用占位。
- 不把“编译通过”当“逻辑正确”：换算、单位、Offset、字节序必须在 Trace 里对原始字节。
- AI 生成的 CAPL 必须逐行审；看不懂就让 AI 换简单写法或重写。

## 7. 更新记录

- 2026-12-08：新增 CAPL 笔记（事件模型、报文/信号/定时器、Panel、DBC/CANoe、AI 协作）。
