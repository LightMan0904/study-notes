# 智能语音测试（机器人为主，车载/终端经验迁移）

> 更新：2026-12-26 ｜ 标签：智能语音、机器人、声学前段、唤醒、ASR、NLU、TTS、测试设计、语音交互 ｜ 适用：机器人/车载智能语音测试、转岗学习、复习与能力自查

机器人智能语音测试不只是“对它说一句，看它答不答”。一个可交付的语音功能背后有：**声学前段 → 唤醒 → ASR → NLU/对话 → 技能/动作 → TTS 播报**，还要叠上**机器人运动自噪声、远场、多人、网络/云端、安全确认、隐私和长稳**。本目录按测试工程视角整理，不写模型训练和协议栈实现。

本目录同时吸收四类已有实践场景（只保留匿名场景，不写公司、客户、项目名或型号）：

- 乘用车泊车语音交互：提示 → 确认/取消，与泊车状态机联动；
- 商用车全双工语音对讲：网络低时延、回声抑制、噪声抑制，另有 TTS 播报；
- 第三方车机互联 SDK 语音助手：能力范围有限，只能控制其自有应用；
- 行驶记录仪：平台下发 TTS 文本播报 + 主动安全告警自动播报。

## 1. 岗位能力 → 本目录索引

| 岗位需要 | 要掌握的核心 | 先看 |
|---|---|---|
| 测试计划、用例、验收标准、交付 | 需求拆解、分层测试、风险、指标、缺陷闭环 | [01](<01-岗位能力地图与学习顺序(job-map-and-roadmap).md>)、[10](<10-测试设计与用例库(test-design-and-cases).md>) |
| 声学前段、唤醒 | 声学基础、AEC/ANS/波束成形/VAD、唤醒词、双讲、远近场 | [02](<02-语音链路与声学基础(voice-pipeline-and-acoustics).md>)、[03](<03-声学前段与唤醒测试(front-end-and-wake).md>) |
| ASR | 流式/整句、热词、噪声/口音、WER/CER、语料与标注 | [04](<04-ASR测试(asr-testing).md>) |
| NLU 与对话 | 意图、槽位、歧义澄清、多轮、纠错/取消、任务成功；LLM 的工具调用与幻觉 | [05](<05-NLU与对话测试(nlu-and-dialogue).md>) |
| TTS 与播报 | 文本规范化、多音字、长文本、流式、MOS/CMOS、打断与优先级 | [06](<06-TTS与播报测试(tts-and-playback).md>) |
| 端到端测试、根因定位 | 唤醒→理解→动作→反馈、机器人状态、问题定界与证据链 | [07](<07-端到端与机器人语音场景(e2e-and-robot-scenarios).md>)、[08](<08-岗位与经历场景测试设计(scenarios-and-test-design).md>)、[12](<12-缺陷定位与证据链(debugging-and-evidence).md>) |
| 性能/稳定/兼容/安全 | 时延分位数、弱网/重启/长稳、权限确认、急停优先、隐私 | [09](<09-性能稳定兼容与安全(quality-attributes-and-safety).md>) |
| 工具与批处理脚本 | 语料/元数据、批量音频、ASR/TTS 调用、指标统计、自动化 | [11](<11-测试环境数据与工具(environment-data-and-tools).md>) |
| 岗位与已有经历如何对上 | 泊车语音、全双工对讲、第三方 SDK、平台 TTS/告警的测试考虑与设计 | [08](<08-岗位与经历场景测试设计(scenarios-and-test-design).md>) |

## 2. 推荐阅读顺序

1. [01 岗位能力地图与学习顺序](<01-岗位能力地图与学习顺序(job-map-and-roadmap).md>)：先知道要会什么、会到什么程度。
2. [02 语音链路与声学基础](<02-语音链路与声学基础(voice-pipeline-and-acoustics).md>)：先能把语音系统画成一条链路。
3. [03 声学前段与唤醒测试](<03-声学前段与唤醒测试(front-end-and-wake).md>)。
4. [04 ASR 测试](<04-ASR测试(asr-testing).md>)。
5. [05 NLU 与对话测试](<05-NLU与对话测试(nlu-and-dialogue).md>)。
6. [06 TTS 与播报测试](<06-TTS与播报测试(tts-and-playback).md>)。
7. [07 端到端与机器人语音场景](<07-端到端与机器人语音场景(e2e-and-robot-scenarios).md>)。
8. [08 岗位与经历场景测试设计](<08-岗位与经历场景测试设计(scenarios-and-test-design).md>)：把已有实践接到岗位。
9. [10 测试设计与用例库](<10-测试设计与用例库(test-design-and-cases).md>)：方法、模板、用例样例。
10. [09 性能稳定兼容与安全](<09-性能稳定兼容与安全(quality-attributes-and-safety).md>)、[11 测试环境数据与工具](<11-测试环境数据与工具(environment-data-and-tools).md>)、[12 缺陷定位与证据链](<12-缺陷定位与证据链(debugging-and-evidence).md>)。
11. 缩写查 [99 术语表](<99-术语表(glossary).md>)；后续扩展看 [98 待补充资料清单](<98-待补充资料清单(backlog-checklist).md>)。

## 3. 文件索引

| 文件 | 内容 |
|---|---|
| [README.md](README.md) | 模块入口、岗位要求索引、阅读顺序、边界 |
| [01-岗位能力地图与学习顺序(job-map-and-roadmap).md](<01-岗位能力地图与学习顺序(job-map-and-roadmap).md>) | 能力块、能力等级、学习/自查顺序 |
| [02-语音链路与声学基础(voice-pipeline-and-acoustics).md](<02-语音链路与声学基础(voice-pipeline-and-acoustics).md>) | 链路、声学术语、AEC/ANS/BF/VAD/AGC、双讲、机器人自噪声 |
| [03-声学前段与唤醒测试(front-end-and-wake).md](<03-声学前段与唤醒测试(front-end-and-wake).md>) | 前段/唤醒测试对象、指标、样本、实验与缺陷 |
| [04-ASR测试(asr-testing).md](<04-ASR测试(asr-testing).md>) | ASR 流程、WER/CER、语料、领域词、流式、排障 |
| [05-NLU与对话测试(nlu-and-dialogue).md](<05-NLU与对话测试(nlu-and-dialogue).md>) | 意图/槽位、多轮、任务成功、LLM/Agent 测试 |
| [06-TTS与播报测试(tts-and-playback).md](<06-TTS与播报测试(tts-and-playback).md>) | 文本规范化、发音、自然度、流式、打断、优先级 |
| [07-端到端与机器人语音场景(e2e-and-robot-scenarios).md](<07-端到端与机器人语音场景(e2e-and-robot-scenarios).md>) | 唤醒→动作→反馈、机器人状态、噪声/运动/网络、安全确认 |
| [08-岗位与经历场景测试设计(scenarios-and-test-design).md](<08-岗位与经历场景测试设计(scenarios-and-test-design).md>) | 四段经历的匿名场景、测试考虑、设计、指标与边界 |
| [09-性能稳定兼容与安全(quality-attributes-and-safety).md](<09-性能稳定兼容与安全(quality-attributes-and-safety).md>) | 时延分位数、长稳、弱网/重启、兼容矩阵、安全隐私 |
| [10-测试设计与用例库(test-design-and-cases).md](<10-测试设计与用例库(test-design-and-cases).md>) | 设计方法、因子、判定表、状态机、50–60 条用例库、验收指标 |
| [11-测试环境数据与工具(environment-data-and-tools).md](<11-测试环境数据与工具(environment-data-and-tools).md>) | 环境/声学条件、语料与元数据、音频工具、批处理、自动化 |
| [12-缺陷定位与证据链(debugging-and-evidence).md](<12-缺陷定位与证据链(debugging-and-evidence).md>) | 分层定界、症状首查、同步证据、缺陷单、修复验证 |
| [98-待补充资料清单(backlog-checklist).md](<98-待补充资料清单(backlog-checklist).md>) | 已完成、后续优先级、目标文件、完成标准 |
| [99-术语表(glossary).md](<99-术语表(glossary).md>) | 语音/声学/ASR/NLU/TTS/测试指标缩写 |

## 4. 与其他资料的边界

- **泊车状态机、语音与 HMI 协同**：见 [adas-parking/07-HMI接管与远程交互](<../adas-parking/07-HMI接管与远程交互(hmi-and-takeover).md>)。本模块只补语音交互的测试设计，不重写泊车功能。
- **1078 平台对讲协议、音视频通道**：见 [commercial-vehicle-standards/05](<../commercial-vehicle-standards/05-JT-T-1076-1078视频终端与通信(jt-t-1076-1078-video).md>)、[09 故障排查](<../commercial-vehicle-standards/09-故障排查与数据完整性(troubleshooting-and-integrity).md>)。本模块只讲语音链路的测试考虑。
- **音频焦点、路由、媒体与 TTS 并发**：见 [bluetooth/05-音频焦点与路由](<../bluetooth/05-音频焦点与路由(audio-focus-and-routing).md>)、[usb/03-USB音乐与音源切换](<../usb/03-USB音乐与音源切换(usb-audio-and-source-switching).md>)。
- **测试基础、缺陷与证据通用方法**：见 [test-foundations](../test-foundations/README.md)。
- **AI 辅助生成用例、工具化**：见 [ai-assisted-testing](../ai-assisted-testing/README.md)。
- **机器人系统、ROS2、总线**：见 [robot-testing](../robot-testing/README.md)；语音与机器人动作的联调看本目录 07。

本目录不展开：声学实验室搭建与校准细节、ASR/TTS 模型训练与调参、厂商 SDK 逆向、项目测试计划/排期模板。工具脚本的实战作品建议放到独立仓库，不在公开笔记目录放脚本/音频。

## 5. 测试口径

- **语音指标是统计量**：单次说话成功不代表通过；要看数据集、条件、样本量、分布和置信区间。
- **阈值来自 PRD/算法规格/场景规范**：文中出现的数字都是示例或占位，不写死成行业通用标准。
- **功能正确 ≠ 识别文本正确**：机器人动作、状态、播报内容、权限与安全都要有判据。
- **测试负责定界与证据**：区分采集/前端、唤醒、ASR、NLU/对话、TTS/播放、网络/云、机器人应用各层；根因和模型修复由研发完成。
- **合规与隐私**：公开资料不包含真实人声、真实车端/机器人日志、公司/客户/项目/供应商名称；测试数据需授权、脱敏或使用合成样本。

## 6. 更新记录

- 2026-12-26：新增 `voice-testing/`，整理机器人智能语音测试资料（链路/声学、声学前段与唤醒、ASR、NLU/对话、TTS、端到端机器人场景、经验场景测试设计、质量属性、测试设计与用例库、环境数据工具、缺陷定界、术语与待补充清单）。
