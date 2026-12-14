# AI 辅助测试与工程：总目录

> 范围：用 AI 辅助测试设计、脚本/代码、仿真资产、数据/日志分析、验证审查、安全合规和工作流。
> 不覆盖：AI 系统/模型本身的评测（模型精度、数据闭环、端到端模型测试）——那是另一条线，本目录只在边界处说明。
> 只写通用方法、公开信息和匿名化示例；不写公司、客户、项目、真实日志/数据/截图/DBC。

## 1. 为什么叫 `ai-assisted-testing`

- **AI 辅助测试**：AI 是工具，帮人拆测试点、写脚本、造资产、分析日志、做草稿；结论由人负责。
- **测试 AI 系统**：把模型/算法当被测对象，评精度、鲁棒性、数据闭环、端到端安全。
- 这两件事经常被混叫成“AI 测试”。本目录选 `ai-assisted-testing/`，就是为了把前者说清楚。

不叫 `ai/`：太宽，无法说明是“用 AI”还是“测 AI”。
不叫 `ai-testing/`：容易被理解成“测试 AI 系统”。

## 2. 现有 AI 内容在哪

之前没有单独 AI 目录，内容分散在四类笔记里。本目录是总入口，**不搬家、不复制大段原文**：

| 现有文档 | 内容 | 本目录对应 |
|---|---|---|
| [Python AI 辅助](<../programming-languages/python/05-AI辅助Python(ai-assisted-python).md>) | 用 AI 写/改 Python 测试脚本 | 04、06 |
| [CAPL AI 辅助](<../programming-languages/capl/05-AI辅助CAPL(ai-assisted-capl).md>) | 用 AI 写 CAPL、DBC 绑定、Trace 验证 | 04、06 |
| [ADB 脚本与 AI](<../adb/06-ADB脚本与AI(adb-scripting-and-ai).md>) | 用 AI 把 ADB 命令变成 Python 自动化 | 04 |
| [CANoe 诊断与 AI 分工](<../tools/04-CANoe诊断CAPL-Panel与DBC(canoe-diagnostics-capl-panel-dbc).md#L147>) | AI 能生成什么、必须人工验什么 | 05、06 |
| [AI 辅助生成仿真资产](<../tools/07-AI辅助生成仿真资产(ai-assisted-simulation-assets).md>) | 矩阵 → DBC/CAPL/Panel、生成链路六类坑、校验器 | 05 |
| [AI 辅助 Vibe Coding 方法论](<../tools/08-AI辅助VibeCoding方法论(ai-vibe-coding-methodology).md>) | 从 0 落地测试工具、证据驱动协作 | 01、06、08 |
| [用例设计：AI 辅助](<../test-foundations/03-用例设计方法(test-design-methods).md#L199>) | 拆测试点、补异常、查漏的边界 | 03 |
| [编程语言共同 AI 协作流程](<../programming-languages/README.md#L45>) | 输入输出、样例、分步、解释、验证、记录 | 02、06 |
| [tools README 的 AI 安全红线](<../tools/README.md#L100>) | 不贴内部数据；生成物必须审查/编译/Trace | 07 |

## 3. 四层能力模型

| 层级 | 能做到 | 说明 |
|---|---|---|
| C1 会用工具 | 让 AI 解释、改写、总结、生成样例 | 不把输出直接当结论 |
| C2 会写 Prompt | 给目标、输入样例、输出格式、约束、验收 | 输出可复用、可检查 |
| C3 会验证 | 编译/运行/单测/脏数据/Trace/人工评审 | 能证明“它真的对” |
| C4 会定边界 | 知道什么能给 AI、什么不能；知道何时不用 | 安全、隐私、责任、合规 |

大多数人停在 C1–C2；测试工程师的差异化在 C3–C4。

## 4. 阅读路径

**第一次用 AI 做测试**：

`README` → `01` 全景 → `02` Prompt → `06` 验证

**写脚本/代码**：

`01` → `04` 代码/脚本 → `06` 验证

**做测试设计**：

`01` → `03` 测试设计 → `06` 验证

**做仿真资产/数据分析**：

`01` → `05` 仿真资产/数据 → `06` 验证

**关心安全/合规**：

`01` → `07` 安全隐私 → `08` 工作流

**想系统落地**：

`01` → `02` → `06` → `08`

## 5. 文件索引

| 文件 | 内容 |
|---|---|
| [01-AI辅助测试全景与边界(ai-testing-landscape).md](<01-AI辅助测试全景与边界(ai-testing-landscape).md>) | AI 在测试全生命周期的用法、强弱项、风险分级、人在环、使用指标 |
| [02-Prompt与上下文工程(prompt-and-context-engineering).md](<02-Prompt与上下文工程(prompt-and-context-engineering).md>) | 角色/目标/样例/格式/约束、迭代、模板、Prompt 版本化 |
| [03-AI辅助测试设计与用例(ai-assisted-test-design).md](<03-AI辅助测试设计与用例(ai-assisted-test-design).md>) | 拆测试点、补异常、pairwise、用例 schema、审查、覆盖 |
| [04-AI辅助代码与脚本(ai-assisted-code-and-scripts).md](<04-AI辅助代码与脚本(ai-assisted-code-and-scripts).md>) | Python/CAPL/ADB、DBC 绑定、幻觉、编译/运行/脏数据验证 |
| [05-AI辅助仿真资产与数据分析(ai-assisted-assets-and-data).md](<05-AI辅助仿真资产与数据分析(ai-assisted-assets-and-data).md>) | 矩阵→DBC/CAPL/Panel、校验手段、日志/数据分析 |
| [06-验证审查与证据链(verification-review-and-evidence).md](<06-验证审查与证据链(verification-review-and-evidence).md>) | 验证阶梯、证据包、复现、审查清单、失败模式 |
| [07-安全隐私与合规(safety-privacy-and-compliance).md](<07-安全隐私与合规(safety-privacy-and-compliance).md>) | 数据分级、红线、脱敏、版权、模型/工具政策、责任 |
| [08-工具选型与工作流(tools-and-workflow).md](<08-工具选型与工作流(tools-and-workflow).md>) | 工具类型、选型维度、工作流、何时不用、学习路径 |
| [99-术语表(glossary).md](<99-术语表(glossary).md>) | Prompt、幻觉、RAG、Agent、HITL、Golden Set 等速查 |

## 6. 五条使用原则

1. **AI 输出默认是草稿**：入库、发报告、下结论前必须人工确认。
2. **不让 AI 当 oracle**：预期结果、业务规则、风险取舍由人负责。
3. **不贴内部数据**：公司 DBC/Panel/日志/代码/客户数据/未公开项目不进公共 AI。
4. **每条输出都要能验证**：编译、运行、单测、脏数据、Trace、台架/车架，至少过一层。
5. **保留证据**：Prompt、模型/版本、输入样例、输出、人工修改、验证命令、结果、日期。

## 7. 和现有目录的关系

- 测试基础与方法：[test-foundations](../test-foundations/README.md)。
- 工具链：[tools](../tools/README.md)。
- 编程语言/CAPL：[programming-languages](../programming-languages/README.md)。
- ADB：[adb](../adb/README.md)。
- 智驾/机器人业务域：[adas-parking](../adas-parking/README.md)、[robot-testing](../robot-testing/README.md)、[adas-vs-robotics](../adas-vs-robotics/README.md)。

本目录只做 AI 辅助测试的“总入口 + 跨篇方法”，具体语言/工具操作仍以原目录为准。

## 8. 隐私与写作约定

- 不写公司、客户、项目、车型、内部工具/型号；示例用 `<需求>`、`<信号>`、`<日志片段>` 等占位。
- 不写真实日志、数据、截图、DBC、Panel、代码；需要示例时用合成/抽象数据。
- 不排名 AI 产品、不写“包会/替代测试工程师”；只写方法、验证和边界。
- 不冒充法律/合规意见；具体数据分类和工具使用按公司/客户/法规要求。
- 不配图片；用表格、检查单、模板。

## 9. 更新记录

- 2026-12-14：新增 `ai-assisted-testing/` 总目录，收拢此前分散在 Python/CAPL/ADB/tools/test-foundations 的 AI 辅助内容，补 Prompt、验证、安全、工作流。
