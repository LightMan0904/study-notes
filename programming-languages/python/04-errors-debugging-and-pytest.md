# Python 调试排错与 pytest 入门

> 更新：2026-12-08 ｜ 标签：Python, traceback, logging, assert, pdb, pytest, venv, argparse, AI 审查 ｜ 适用：Python 3.10+（测试脚本，AI 协作向）

## 1. 这一篇讲什么

- 读者与目标：Python 脚本主要靠 AI 生成的测试工程师，能读懂、能改但不以从零手写为目标；本篇要能按 traceback 定位报错，会用 `logging`/`assert`/`breakpoint()`，能把 AI 脚本拆出可测试函数并跑 pytest，会建 venv、锁依赖、加 argparse 入口和退出码。
- pytest 定位：属于「下一步/计划学习」——先做到能读懂、能运行 AI 写的测试并补用例，不要求从零设计测试框架。
- 约定：报错与日志均为合成示例，路径统一 `/data/log/app.log`；不含公司、项目、内部型号、真实日志和个人信息。

## 2. 核心内容

### 2.1 读 traceback：从最后一行往前看

- **读法**：结构是 `Traceback (most recent call last):` → 若干层「文件、行号、源码」→ 最后一行「异常类型: 消息」。先看最后一行确定类型，再往上找**自己项目文件**那一帧（跳过 `site-packages`），最后核对输入值。
- **示例**（合成 `log_stats.py`）：

```text
Traceback (most recent call last):
  File "log_stats.py", line 7, in load_config
    return cfg["log_path"]
KeyError: 'log_path'
```

- **解读与常见异常**：`KeyError: 'log_path'` 表示配置里没这个 key，问题在 `cfg["log_path"]` 而不是 `open`，改用 `.get()` 或先校验；其余常见：`IndexError` 越界、`TypeError` 类型混用（如 `None` 参与运算）、`FileNotFoundError` 路径不对、`UnicodeDecodeError` 编码不对、`JSONDecodeError` 坏 JSON。
- **坑**：只看第一行就改；忽略 `During handling of the above exception` 后的链式异常；AI 脚本吞异常后只剩自定义消息，要回看原始异常。

### 2.2 print vs logging

- **print vs logging**：`print` 无级别、无时间、难统一关闭；`logging` 有级别/时间/模块名，可写文件，调级别不用改代码。级别：DEBUG 细节、INFO 主流程、WARNING 可继续、ERROR 本次失败、CRITICAL 中断。
- **示例**：

```python
import logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
    handlers=[logging.FileHandler("/data/log/run.log", encoding="utf-8")],
)
log = logging.getLogger(__name__)
log.info("开始解析: %s", "/data/log/app.log")
try:
    1 / 0
except ZeroDivisionError:
    log.exception("计算失败")   # 带堆栈写日志，排查时最有价值
```

- **场景与坑**：偶发问题加 `--verbose` 降到 DEBUG，日志落文件按时间窗口查；日志不要写 token、完整序列号、手机号、内网来源，贴 issue 前先脱敏；重复调用 `basicConfig` 不生效；`log.exception` 只在 `except` 块里才有堆栈。

### 2.3 assert 与 breakpoint()/pdb 最小用法

- **assert**：开发期不变量检查，失败抛 `AssertionError`；`python -O` 会移除，不能拿它做业务校验。
- **breakpoint()**：Python 3.7+ 内建进入 pdb，`PYTHONBREAKPOINT=0` 可禁用；常用命令 `p` 打印变量、`n` 下一行、`s` 进入函数、`l` 看源码、`c` 继续、`q` 退出。
- **示例**：

```python
def parse_line(line):
    parts = line.split(",")
    assert len(parts) == 3, f"字段数不对: {line!r}"
    return parts
```

- **测试场景**：批量解析前用 assert 拦住字段数不符的行；不确定变量值时用 `breakpoint()` 现场看，比反复加 print 快。
- **坑**：`-O`/`-OO` 下 assert 被移除；提交前忘删 `breakpoint()`，CI 卡在等待输入；assert 表达式别带副作用。

### 2.4 异常捕获的边界

- **原则**：只捕获能处理的异常；能跳过/重试/提示才捕获；捕获后保留上下文，并决定是继续还是非 0 退出。
- **示例**（脏行跳过并计数）：

```python
def parse_lines(lines):
    ok, bad = [], []
    for line in lines:
        try:
            ok.append(int(line.split(",")[0], 16))
        except (ValueError, IndexError) as e:
            bad.append((line, str(e)))   # 记录原因，别 pass
    return ok, bad
print(parse_lines(["0x123,a,1", "bad-line"]))
```

- **测试场景**：现场日志混入串口打印、空行、截断行；先统计坏行比例，再决定是否需要人工处理。
- **坑**：`except: pass` 让失败变「静默成功」；捕获后照常 `return 0`；`finally` 里的 `return` 会覆盖异常；`except Exception` 太宽会连逻辑错误一起吞。

### 2.5 pytest 入门（下一步/计划学习）

- **定位**：计划学习项；现阶段目标是读懂 AI 写的测试、跑起来、会补用例，不要求设计测试框架。
- **安装与规则**：`pip install pytest`（没装时用标准库 `unittest` 或临时 `assert` 脚本）；文件名 `test_*.py`、函数 `test_*`，用普通 `assert`；`pytest -q` 安静模式，`-k 关键字` 筛选，`-x` 首个失败即停。
- **最小可运行示例**（`parser.py` + 测试文件）：

```python
# parser.py
def parse_level(line):
    return line.split()[1].upper()
```

```python
# test_parser.py
import pytest
from parser import parse_level

def test_ok():
    assert parse_level("12:00:00 error boot") == "ERROR"

@pytest.mark.parametrize("line", ["ONLY_ONE", "   ", ""])
def test_malformed(line):
    with pytest.raises(IndexError):
        parse_level(line)

def test_count_error(tmp_path):          # tmp_path 是 pytest 内建 fixture
    p = tmp_path / "app.log"
    p.write_text("12:00:00 error boot\n", encoding="utf-8")
    assert p.read_text(encoding="utf-8").count(" error ") == 1
```
- **坑**：测试名不含 `test` 不会被收集；依赖真实文件/当前时间/随机数 → 不可重复；只断言「不抛异常」等于没测。

### 2.6 venv + pip + requirements.txt

- **作用**：一个项目一个独立环境，避免全局包冲突，也方便把可复现环境交给同事。
- **示例**（命令）：

```bash
python -m venv .venv
source .venv/bin/activate                     # Windows 用 .venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pip freeze > requirements.txt       # 锁定实际版本
```

- **requirements.txt 示例**：`pytest==8.3.3`、`openpyxl==3.1.5`、`pandas==2.2.3`，只写脚本真正用到的。
- **场景与坑**：交付脚本连依赖一起给；全局安装污染环境；不锁版本换机就挂；`.venv/` 不进 git；离线设备提前下 wheel 或改用标准库。

### 2.7 脚本入口与 argparse 最小 CLI

- **入口**：`if __name__ == "__main__":` 让脚本直接运行时执行主逻辑，被 import 时不执行，测试才能安全导入函数。
- **argparse**：`add_argument` 定义参数，`type`/`default`/`required`/`choices` 约束，`parse_args()` 解析，`-h` 自动生成帮助。
- **示例**（完整可运行）：

```python
import argparse, sys
def main(argv=None):
    p = argparse.ArgumentParser(description="统计日志级别行数")
    p.add_argument("log_path", help="日志路径")
    p.add_argument("--level", default="ERROR", choices=["ERROR", "WARN"])
    args = p.parse_args(argv)
    try:
        with open(args.log_path, "r", encoding="utf-8") as f:
            count = sum(args.level in line for line in f)
    except OSError as e:
        print(f"读取失败: {e}", file=sys.stderr)
        return 1
    print(f"{args.level} 行数: {count}")
    return 0
if __name__ == "__main__":
    raise SystemExit(main())
```

- **退出码**：0 成功；1 运行失败；2 参数错误（argparse 自动以 2 退出）；`raise SystemExit(main())` 把返回值变成退出码。
- **坑**：参数未校验（路径拼错照跑）；异常分支 `return 0` 造成假成功；模块顶层调 `parse_args()` 导致测试无法 import。

## 3. 测试场景

### 3.1 脏数据导致脚本崩溃：定位与修复

- **复现与定位**：取崩溃日志前后各 5 行，缩成最小输入（1 条好行 + 1 条坏行），确认报错与现场一致；看 traceback 最后一行 → 找到自己代码的帧 → 打印该行输入（脱敏），确认是空行、缺字段还是编码问题。
- **修复与验收**：按 2.4 逐行 `try/except`，坏行计数并输出示例，修复后补一条回归用例；坏行存在时脚本不中断且报告坏行数，全部坏行时以非 0 退出并提示。

### 3.2 为日志解析器补 3 条回归用例

```python
import pytest
from parser import parse_level
def test_normal():
    assert parse_level("12:00:00 error boot") == "ERROR"

@pytest.mark.parametrize("line", ["", "ONLY_ONE", "   "])
def test_bad_line(line):
    with pytest.raises(IndexError):
        parse_level(line)
```

- 三条分别覆盖正常、空、畸形输入，断言具体结果/异常；验收 `pytest -q` 全绿，改坏解析逻辑后应变红。

### 3.3 CLI 参数错误

- 手工冒烟三项：无参数 → argparse 打印 usage、退出码 2；`--level XXX` → choices 失败、退出码 2；文件不存在 → 捕获 `OSError`、退出码 1 且 stderr 可读。也可写成测试：`subprocess.run([sys.executable, "log_scan.py"], capture_output=True)` 断言 `returncode` 分别为 2 和 1。

### 3.4 让脚本和测试可重复：时间、随机、文件依赖

- 把「当前时间」「随机种子」「输入路径」变成参数（`parse(line, now=None)`、`random.seed(0)`、用 `tmp_path`）；验收：同一输入连跑 3 次结果一致，换目录换机器仍通过，测试之间不共享写死的 `/data/log/app.log`。

## 4. 速查表

| 场景 | 做法 | 备注 |
|---|---|---|
| 看报错 | 先读 traceback 最后一行 | 异常类型 + 消息 |
| 打日志 | `logging.getLogger(__name__)` | `log.exception` 带堆栈 |
| 开发期断言 | `assert 条件, 消息` | `-O` 会移除 |
| 交互调试 | `breakpoint()` → `p/n/s/l/c/q` | 提交前删掉 |
| 跑测试 | `pytest -q` | 文件名 `test_*.py` |
| 筛选/快停 | `pytest -k 关键字 -x` | `-x` 首个失败即停 |
| 临时目录 | `tmp_path` fixture | 替代写死路径 |
| 建环境 | `python -m venv .venv` | 激活后再装包 |
| 入口 | `if __name__ == "__main__":` | 被 import 时不执行 |
| 退出码 | `raise SystemExit(main())` | 0 成功 / 1 失败 / 2 参数错 |

## 5. 坑与 AI 审查点

### 5.1 高频坑

- **只断言「不报错」**：没有具体断言等于没测，逻辑改坏也照样通过。
- **不可重复**：依赖当前时间、`random`、真实文件、网络；要注入参数、固定种子、用 `tmp_path`。
- **路径写死**：`/data/log/app.log`、`C:\...` 换机器就挂；从参数或 `__file__` 推导。
- **吞异常**：`except: pass`、捕获后照常返回 0，出现「假成功」。
- **日志与调试残留**：重复 handler、忘 `encoding`、敏感信息打进日志、DEBUG 级别忘关；`breakpoint()`、`print("here")`、临时调试端口没删。
- **依赖问题**：requirements 不锁版本、`.venv` 进仓库、离线设备装不上包。

### 5.2 AI 审查清单

- [ ] 异常是否具体？有没有 `except Exception: pass` 或捕获后不退出？
- [ ] 日志/报错是否带足够上下文（文件、行号、字段名），又不含敏感信息？
- [ ] 测试是否覆盖空输入、畸形输入、边界值？断言是否具体？
- [ ] 测试是否可重复运行（不依赖时间、随机、真实文件、网络）？
- [ ] 失败路径是否给出可读提示并用退出码表达？

## 6. 自测题

1. 读 traceback 时先看哪一行？为什么要从下往上看？
2. 用 `print` 调试和用 `logging` 的差别是什么？
3. `breakpoint()` 在 CI 里为什么危险？
4. pytest 的文件/函数命名规则是什么？`-k` 和 `-x` 各做什么？
5. `if __name__ == "__main__"` 和退出码分别解决什么问题？

> **答案**
> 1. 先看最后一行（异常类型 + 消息），再往上找自己代码的帧；最后一行说明「什么错了」，往上才能看到「哪一行、传了什么」。
> 2. `print` 无级别、无时间、难统一关闭；`logging` 有级别/时间/模块名，可写文件，调级别不用改代码。
> 3. 没人值守时会停在 pdb 等待输入，CI 卡死或超时；调试完必须删除。
> 4. 文件 `test_*.py`、函数 `test_*`；`-k` 按关键字筛选用例，`-x` 第一个失败就停止。
> 5. 前者让模块被 import 时不执行主逻辑，函数可被测试；后者把运行结果变成 shell 可见的退出码，供 CI/批处理判断成败。
