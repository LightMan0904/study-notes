# 测试术语速查

> 配合 [README](README.md) 使用；索引/术语表为体例例外，不套正文模板。

| 术语 | 全称 / 中文 | 一句话解释 | 测试关注点 |
|---|---|---|---|
| Verification | 验证 | 是否按设计正确实现 | 需求/设计对照 |
| Validation | 确认 | 是否满足用户真实需求 | 场景/验收 |
| Error | 错误 | 人为产生的缺陷原因 | 需求/设计/编码 |
| Defect | 缺陷 | 存在于工件中的问题 | 评审/测试发现 |
| Failure | 失效 | 运行时表现出的错误行为 | 现象/影响 |
| Test oracle | 测试预言 | 判断实际结果对错的依据 | 预期可判定 |
| Testability | 可测性 | 被测对象是否容易被观察和控制 | 接口/日志/注入 |
| Requirement traceability | 需求追溯 | 需求→测试点→用例→缺陷→报告 | 覆盖/遗漏 |
| RTM | Requirement Traceability Matrix | 需求追溯矩阵 | 正/反向追溯 |
| DUT | Device Under Test | 被测设备 | 版本/配置/状态 |
| SIL / HIL | Software/Hardware-in-the-Loop | 软件/硬件在环 | 仿真/台架覆盖 |
| Test strategy | 测试策略 | 测什么、怎么测、测多深 | 范围/风险/层级 |
| Test plan | 测试计划 | 范围、排期、资源、环境、风险、准入准出 | 可执行/可跟踪 |
| Entry criteria | 准入条件 | 开始测试前必须满足的条件 | 版本/环境/冒烟 |
| Exit criteria | 准出条件 | 结束测试前必须满足的条件 | 通过率/缺陷/风险 |
| Smoke test | 冒烟测试 | 新版本核心主流程快速验证 | 可测性 |
| Regression test | 回归测试 | 变更后验证旧功能未被破坏 | 影响分析/回归集 |
| Equivalence partitioning | 等价类划分 | 把输入分成等价组，每组选代表 | 有效/无效类 |
| Boundary value | 边界值 | 边界及其两侧最容易出错 | 上点/离点/内点 |
| Decision table | 判定表 | 多条件组合与动作的表格 | 组合/遗漏 |
| State transition | 状态迁移 | 状态、事件、动作、迁移 | 合法/非法/回退/超时 |
| Pairwise | 成对组合 | 用少量组合覆盖两两交互 | 组合爆炸 |
| Orthogonal array | 正交表 | 用正交性选组合 | 多因素 |
| Scenario testing | 场景法 | 按用户/业务场景串流程 | 主流程/分支 |
| Exploratory testing | 探索式测试 | 同时学习、设计、执行 | charter/时间盒/记录 |
| Charter | 探索式测试章程 | 一次探索的目标、范围、时间盒 | 记录/复盘 |
| Error guessing | 错误推测 | 凭经验猜易错点 | 边界/异常/历史缺陷 |
| Test case | 用例 | 前置、步骤、数据、预期、优先级 | 可判定/可重复 |
| Test suite | 用例集 | 按目标组织的一组用例 | 冒烟/回归/专项 |
| Test data | 测试数据 | 输入、配置、文件、账号等 | 有效/无效/边界/脱敏 |
| Test environment | 测试环境 | 硬件、软件、网络、工具、外设 | 基线/隔离/可复现 |
| Configuration baseline | 配置基线 | 版本、接线、参数、工具版本的快照 | 变更/复现 |
| Reproducibility | 可复现性 | 同条件能重复出现同一结果 | 版本/数据/步骤/时间 |
| Flaky test | 不稳定用例 | 同条件有时过有时不过 | 环境/时序/数据/并发 |
| Severity | 严重程度 | 缺陷影响多大 | 崩溃/数据/主功能 |
| Priority | 优先级 | 修复/处理的紧急度 | 发布/风险/资源 |
| Defect life cycle | 缺陷生命周期 | 新建→修复→验证→关闭及分支 | 状态留痕 |
| Reopen | 重新打开 | 修复未通过/问题复现 | 证据/回归 |
| Rejected | 拒绝 | 开发认为不是缺陷 | 需求/标准/评审 |
| Deferred | 延期 | 暂不修复 | 风险/版本 |
| Root cause | 根因 | 问题产生的根本机制 | 测试定界/开发定因 |
| 5 Whys | 五问法 | 连续追问为什么 | 机制/证据 |
| Fault tree | 故障树 | 从顶事件向下拆原因 | 组合/排除 |
| Minimal reproduction | 最小复现 | 去掉无关步骤保留问题 | 稳定性/交接 |
| Reproduction rate | 复现率 | N 次中出现 M 次 | 偶发/竞态 |
| P95 | 95th percentile | 95% 样本不超过该值 | 需要足够样本量 |
| Evidence | 证据 | 日志、抓包、Trace、视频、截图 | 原始/时间戳/可复核 |
| Time alignment | 时间对齐 | 多源时间统一到同一时间轴 | 偏移/事件标记 |
| Layered triage | 分层定界 | 物理→传输→协议→业务→平台逐层排除 | 哪层没问题 |
| Differential diagnosis | 差分/对照 | 成功与失败逐项比较 | 唯一差异 |
| Coverage | 覆盖率 | 已覆盖/应覆盖 | 需求/风险/接口/状态 |
| Requirement coverage | 需求覆盖率 | 有用例的需求/总需求 | 追溯矩阵 |
| Risk coverage | 风险覆盖率 | 已覆盖风险/识别风险 | 风险清单 |
| Pass rate | 通过率 | 通过用例/执行用例 | 分母/未执行 |
| Defect density | 缺陷密度 | 缺陷数/规模 | 模块/版本 |
| Defect leakage | 缺陷泄漏率 | 漏到下游/线上的缺陷占比 | 逃逸分析 |
| Reopen rate | 重开率 | 重开缺陷/修复缺陷 | 修复质量 |
| MTTR | 平均修复时间 | 修复耗时均值 | 流程/阻塞 |
| Test report | 测试报告 | 范围、结果、缺陷、风险、结论 | 可决策 |
| Residual risk | 遗留风险 | 未覆盖/未修复的风险 | 透明/签字 |
| Retrospective | 复盘 | 漏测/流程/行动项 | 回归库/改进 |
| Performance testing | 性能测试 | 启动、响应、吞吐、资源 | 基线/趋势 |
| Stability testing | 稳定性测试 | 长跑、循环、随机、异常 | 泄漏/崩溃 |
| Compatibility testing | 兼容性测试 | 设备/介质/网络/版本组合 | 矩阵/优先级 |
| Reliability testing | 可靠性测试 | 电压/温度/振动/寿命 | 环境/判据 |
| Soak testing | 浸泡测试 | 长时间连续运行 | 内存/FD/性能漂移 |
| Monkey testing | 猴子测试 | 随机操作/事件 | 崩溃/卡死 |
| Leak | 泄漏 | 内存/FD/句柄持续增长 | 趋势/复现 |
| Baseline | 基线 | 用于对比的已知正常状态 | 版本/环境/指标 |
| P0/P1/P2 | 优先级/深度分级 | 用例/缺陷优先级或问题分析深度，按篇首语境区分 | 不跨语境直接比较 |
