# Python（测试脚本向）

> 定位：用 Python 处理日志、CSV/Excel、JSON、报文数据和批处理；代码可以借助 AI 生成，但要求能读懂、能改、能验证。
> 不写成 Web/后端/Python 全栈教程；示例统一用通用路径和合成数据。

## 1. Python 在测试里做什么

- 解析设备日志、串口日志、平台返回数据；
- 统计 CAN 报文 CSV、消息 ID、周期/跳帧；
- 读写 JSON 配置、CSV/Excel 测试报告；
- 批量重命名/归档/校验文件；
- 调用命令行工具、拼装测试数据、生成报告。

这些场景的共同点：**输入输出明确、规则可验证**，适合“AI 生成初稿 + 人工审查 + 小样本验证”。

## 2. 学习路径

| 阶段 | 内容 | 对应笔记 |
|---|---|---|
| 1. 读懂基础 | 类型/可变性、list/dict、控制流、函数、推导式 | [01-基础与数据结构(basics-and-data-structures).md](<01-基础与数据结构(basics-and-data-structures).md>) |
| 2. 处理文本 | strip/split/join、正则、datetime、日志解析 | [02-字符串日志与正则(strings-logs-and-regex).md](<02-字符串日志与正则(strings-logs-and-regex).md>) |
| 3. 读写数据 | 文件编码、JSON/CSV/Excel、异常、二进制/hex | [03-文件与JSON-CSV-Excel(files-json-csv-excel).md](<03-文件与JSON-CSV-Excel(files-json-csv-excel).md>) |
| 4. 调试与验证 | traceback、logging、assert/pdb、pytest 入门、venv | [04-错误调试与pytest(errors-debugging-and-pytest).md](<04-错误调试与pytest(errors-debugging-and-pytest).md>) |
| 5. AI 协作 | 提示词、分步生成、代码审查、脏数据验证 | [05-AI辅助Python(ai-assisted-python).md](<05-AI辅助Python(ai-assisted-python).md>) |

如果只做一件事：先把 `01` 的 list/dict 和 `02` 的字符串/正则练熟，这两块覆盖大多数日志和报文处理。

## 3. 环境与依赖

- Python 3.10+；
- 标准库优先：`re`、`json`、`csv`、`datetime`、`argparse`、`logging`、`pathlib`、`subprocess`；
- 可选第三方库：
  - `openpyxl`：读写 `.xlsx`；
  - `pandas`：表格统计（数据量大时）；
  - `pytest`：单元测试/回归测试（下一阶段重点）。
- 建议每个工具用独立虚拟环境：

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

## 4. 文件索引

| 文件 | 内容 |
|---|---|
| [01-基础与数据结构(basics-and-data-structures).md](<01-基础与数据结构(basics-and-data-structures).md>) | 变量/类型、list/dict/tuple/set、控制流、函数、推导式、常见坑 |
| [02-字符串日志与正则(strings-logs-and-regex).md](<02-字符串日志与正则(strings-logs-and-regex).md>) | 字符串、日志行解析、正则、时间处理、脏数据 |
| [03-文件与JSON-CSV-Excel(files-json-csv-excel).md](<03-文件与JSON-CSV-Excel(files-json-csv-excel).md>) | `with open`、编码、JSON/CSV/Excel、二进制/hex、异常 |
| [04-错误调试与pytest(errors-debugging-and-pytest).md](<04-错误调试与pytest(errors-debugging-and-pytest).md>) | traceback、logging、pdb、pytest 入门、venv、argparse |
| [05-AI辅助Python(ai-assisted-python).md](<05-AI辅助Python(ai-assisted-python).md>) | AI 协作流程、提示词模板、审查清单、看不懂的语法 |

## 5. 能力边界

| 层级 | 内容 |
|---|---|
| 能独立读/改 | 基础语法、list/dict、字符串、文件读写、异常处理、简单函数 |
| 借助 AI 生成 | 复杂正则、pandas 统计、批量工具、报告生成、并发/装饰器代码 |
| 必须会验证 | 小样本对照、脏数据、`py_compile`、pytest、输出 diff |
| 下一步 | pytest 系统化、OOP/装饰器/并发（先能读懂）、正式工具结构 |

## 6. 约定

- 示例尽量独立可运行；不能直接运行的片段会标明“片段/伪代码”。
- 需要第三方库时给出安装命令；没有该库时给标准库替代方案。
- 不把公司数据、真实日志、客户路径贴进示例；日志内容用占位格式，路径用 `/data/log`。
- AI 生成代码必须逐行读懂；看不懂就让 AI 换朴素写法或重写。

## 7. 更新记录

- 2026-12-08：新增 Python 测试脚本笔记（基础、文本、数据、调试、AI 协作）。
