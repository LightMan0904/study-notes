# AI 辅助测试术语速查

> 配合 [README](README.md) 使用；索引/术语表为体例例外，不套正文模板。
> 中文解释面向测试工程师；不涉及具体商业产品排名。

| 术语 | 中文/解释 | 测试关注点 |
|---|---|---|
| AI-assisted testing | AI 辅助测试：AI 当工具，结论由人负责 | 别和“测试 AI 系统”混用 |
| Testing AI | 测试 AI 系统/模型本身 | 本目录不展开 |
| Prompt | 给模型的指令/上下文 | 目标、样例、格式、约束、验收 |
| System prompt | 系统级角色/规则 | 是否与任务冲突、是否泄漏 |
| Context | 模型可见的上下文 | 长度、相关性、是否含敏感数据 |
| Context window | 上下文窗口/最大 token | 截断、丢失、成本 |
| Token | 模型处理文本的基本单位 | 长度估算、成本、截断 |
| Zero-shot | 不给样例直接做 | 适合简单任务，复杂任务易跑偏 |
| Few-shot | 给少量样例 | 样例质量决定输出质量 |
| Structured output | 结构化输出（表格/JSON） | 字段、类型、可解析、空值 |
| JSON Schema | JSON 结构约束 | 校验、必填、枚举 |
| Hallucination | 幻觉：自信编造 | 事实/API/符号/引用逐条核 |
| Grounding | 让输出有依据（引用/数据） | 依据是否可追溯 |
| RAG | 检索增强生成 | 检索质量、引用、权限 |
| Agent | 能规划/调用工具的智能体 | 权限、边界、可回滚 |
| Tool calling | 模型调用外部工具 | 参数校验、失败处理、权限 |
| AI 编码助手 | 辅助写代码/文档的 AI 工具（IDE/办公） | 建议需审查，不自动提交 |
| HITL | Human-in-the-loop，人在环内 | 谁审核、谁签字、何时停 |
| Human-on-the-loop | 人在环上监督，异常时介入 | 监督频率、介入条件 |
| Human oversight | 人工监督 | 高风险任务必须 |
| Oracle | 测试预言/预期结果来源 | 不能交给 AI 单独决定 |
| Test oracle problem | 预期结果难确定 | AI 只能起草，人要确认 |
| Test case | 测试用例 | 需求追溯、前置、步骤、预期 |
| Traceability | 需求/用例/缺陷追溯 | AI 生成物也要能追溯 |
| Coverage | 覆盖率 | 需求/风险/场景/异常，不只看行数 |
| Pairwise | 两两组合覆盖 | AI 可生成组合，人定风险 |
| Boundary value | 边界值 | AI 易漏“刚好/越界/无效” |
| Negative testing | 异常/负向测试 | AI 可补分支，人要判预期 |
| Golden set | 黄金样例集 | 验证 AI 输出的固定对照 |
| Eval | 评测 | 指标、样例、基线、复现 |
| Benchmark | 基准测试 | 口径、数据集、版本 |
| Regression | 回归 | Prompt/模型/代码变更后复测 |
| Reproducibility | 可复现性 | Prompt/模型/参数/输入/日期 |
| Temperature | 采样温度 | 越高越发散，测试要固定 |
| Top-p | 核采样 | 与温度一起影响稳定性 |
| Model drift | 模型漂移：部署后数据/环境变化导致效果下降 | 监控、回归、数据分布 |
| Model/version change | 模型/版本变更导致输出变化 | 固定 golden set，变更后复测 |
| Prompt injection | 提示注入 | 把外部文本当指令，需隔离 |
| Jailbreak | 越狱/绕过限制 | 安全测试关注，不用于绕过政策 |
| Data leakage | 数据泄漏 | 输入/输出/日志/缓存都可能 |
| PII | 个人可识别信息 | 不输入公共 AI |
| Anonymization | 匿名化：达到不可重识别的更严格目标 | 去标识化≠匿名化，哈希/截图/元数据仍可能重识别 |
| Synthetic data | 合成数据 | 分布偏差、标注质量 |
| Data classification | 数据分级 | 公开/内部/客户/个人/敏感 |
| Red line | 红线 | 不贴内部 DBC/日志/代码/客户数据 |
| Local model | 本地模型 | 数据不出域，但能力/维护成本不同 |
| On-prem | 本地/私有部署 | 权限、审计、更新 |
| API | 模型接口 | 密钥、配额、日志、数据留存 |
| IDE assistant | IDE 编码助手 | 建议审查、依赖/版本 |
| Code review | 代码审查 | AI 代码也要 review |
| Static analysis | 静态检查 | lint/类型/安全扫描 |
| Unit test | 单元测试 | AI 生成代码的最小验证 |
| Dirty data | 脏数据/畸形输入 | 空值、超长、乱码、越界 |
| Fuzzing | 模糊测试 | 自动生成异常输入 |
| Trace | 总线/日志 Trace | CAPL/车载场景的直接证据 |
| HIL | 硬件在环 | 台架验证，不是仿真替代 |
| Evidence package | 证据包 | Prompt/输出/修改/验证/结果 |
| Audit trail | 审计轨迹 | 谁在何时用什么模型做了什么 |
| Attribution | 归属/引用 | 来源、许可证、作者 |
| License | 许可证 | AI 生成代码/文档的使用限制 |
| Copyright | 版权 | 不复制受保护内容 |
| Guardrail | 护栏 | 输入/输出限制、敏感词、权限 |
| Red teaming | 红队测试 | 主动找 AI 使用的失败模式 |
| Human accountability | 人的责任 | AI 不背锅，签字人负责 |
| Over-reliance | 过度依赖 | 不验证就采用 |
| Automation bias | 自动化偏见 | 人倾向于相信机器输出 |
| Verification | 验证 | 做的东西对不对 |
| Validation | 确认 | 做的东西是不是用户要的 |
| Confidence | 置信度 | 统计/证据支撑，不是模型语气 |
| Residual risk | 残余风险 | 验证后仍存在的风险 |
| Fail-safe | 失效安全 | AI 失败时系统如何降级 |
| Kill switch | 急停/停用开关 | 发现异常能立即停 |
