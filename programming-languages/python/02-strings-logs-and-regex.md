# Python 字符串、日志解析与正则

> 更新：2026-12-08 ｜ 标签：Python, 字符串, 日志解析, 正则, datetime, AI 协作 ｜ 适用：Python 3.10+（测试脚本，AI 协作向）

## 1. 这一篇讲什么

- 读者定位：车载测试工程师，日常用 Python 处理日志、报文、报告，代码多由 AI 生成。本篇目标：判断 AI 写的解析代码是「只对样例有效」还是「真能上脏数据」。
- 覆盖：字符串清洗与切分、固定分隔符 vs 正则解析、`re` 常用 API 与分组、`datetime` 解析/格式化/时区对齐、四个测试场景、坑与 AI 审查清单。
- 约定：日志均为合成示例；固定分隔符示例用 ISO `T`（`2026-01-01T00:00:01.250`），正则示例用带空格时间戳（`2026-01-01 00:00:01.250`）。路径 `/data/log/app.log`；报文 `[0x123] 12 34 56 78`。不含任何真实日志、真实地址。

## 2. 核心内容

### 2.1 字符串清洗：strip / split / join / replace

- **`strip(chars)` / `lstrip` / `rstrip`**：去掉两端空白（含 `\r\n\t`）；参数是「字符集合」不是前缀字符串，`strip("0x")` 不可靠，去前缀用 `removeprefix`（3.9+）。
- **`split(sep, maxsplit)` / `rsplit`**：`split()` 无参按任意空白切并丢空串；`split(",", 1)` 只切一次；`rsplit(":", 1)` 从右切，适合 `host:port`、`module:message`。
- **`join` / `replace`**：`sep.join(iterable)` 要求元素都是 `str`，拼十六进制字节用 `" ".join(...)`；`replace(old, new, count)` 不写 `count` 全替换。
- **`startswith/endswith` 与大小写**：`startswith(("ERROR", "FATAL"))` 可传元组；`lower()/upper()` 做归一，中文不受影响，`casefold()` 更彻底。

```python
raw = "  ERROR can_rx  send timeout \r\n"
print(raw.strip())                     # 两端空白去掉，中间不动
print("a,b,c".split(",", 1))           # ['a', 'b,c']
print("a:b:c".rsplit(":", 1))          # ['a:b', 'c']
print(" ".join(["12", "34", "56"]))    # 12 34 56
print("ERROR  can_rx".replace("  ", " "))   # ERROR can_rx，双空格压成单空格
print(raw.strip().lower().startswith(("error", "fatal")))   # True
```

- **坑**：`strip` 只去两端，行内多余空格要 `split()` + `join` 或 `re.sub(r"\s+", " ", line)`；`"0x100x".strip("0x")` 会得到 `"1"`（结尾的 `0`、`x` 也被删）；`join` 遇数字抛 `TypeError`。

### 2.2 日志行解析：固定分隔符 vs 正则

- **固定格式**（字段顺序稳定、无嵌套引号）用 `split(maxsplit=N)` 最稳；**`maxsplit` 必须给够**，否则消息里的空格会把字段拆碎。
- **正则**（字段位置会漂、有可选字段、要校验时间戳/ID 格式）用命名分组一次拿全；两者都要能「拒收脏行」而不是抛异常。

```python
def parse_line(line):
    parts = line.split(maxsplit=3)      # 只切 3 次，message 保持完整
    if len(parts) != 4:
        return None                    # 空行/半行拒收，不抛异常
    ts, level, module, msg = parts
    return {"ts": ts, "level": level.upper(), "module": module, "msg": msg}

print(parse_line("2026-01-01T00:00:01.250 ERROR can_tx send failed"), parse_line(""))   # 字典与 None
```

- **审查点**：`split()` 不设 `maxsplit`、`parts[1]` 不判长度、直接把 `parts` 解包成 4 个变量——脏数据一来整批中断；级别没 `.upper()` 时 `error` 和 `ERROR` 会分成两组。**时间戳本身带空格时**（如 `2026-01-01 00:00:01.250`），`maxsplit=3` 会把日期和时间拆成两段、第 2 段变成时间而不是级别——这种格式别用 `split`，换 2.3 的正则。

### 2.3 re：search/match/findall/finditer/sub

- **`re.match` 只从开头匹配**（不是整行），`re.search` 任意位置，`re.fullmatch` 必须整串；**最常见 bug 是把 `match` 当 `search` 用**。
- **`findall`** 返回字符串列表，**有分组时返回分组元组列表**；**`finditer`** 返回 match 对象，可 `.group()`、`.start()`、`.groupdict()`，要多字段时用它。
- **`sub`** 替换（脱敏、统一空白、删控制字符）；**分组** `()` 捕获、`(?:...)` 不捕获、`(?P<name>...)` 命名；正则一律写**原始字符串 `r"..."`**，避免 `\d` 被当转义。
- **贪婪/非贪婪**：`.*` 吞到最后一个可能位置，`.*?` 吞到第一个；多字段行优先用排除型字符类 `[^"]*`。

```python
import re
text = "2026-01-01 00:00:01.250 ERROR can_rx 0x123 timeout"
PAT = re.compile(r"(?P<ts>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\.\d{3})\s+(?P<level>[A-Z]+)\s+(?P<module>\w+)\s+(?P<msg>.*)")
m = PAT.search(text)
print(m.group("level"), m.group("module"), m.group("msg"))   # ERROR can_rx 0x123 timeout
print(re.findall(r"0x[0-9A-Fa-f]+", "[0x123] 12 34 56 78 [0x45A]"))   # ['0x123', '0x45A']
for mm in re.finditer(r"0x[0-9A-Fa-f]+", "[0x123] [0x45A]"):
    print(mm.group(), mm.start())                                      # 0x123 1 / 0x45A 9
print(re.findall(r"(\w+)=(\w+)", "id=0x123 retry=3"))                 # [('id','0x123'), ('retry','3')]
print(re.sub(r"\s+", " ", "a   b\tc"))                                # a b c
```

- **审查点**：分组名拼错只在运行时 `IndexError`；`m` 可能为 `None`；`findall` 多分组返回元组而非字符串；`\w+` 会把中文/连字符截断，按实际格式写 `[A-Za-z0-9_-]+`。

### 2.4 datetime：解析、格式化、时区

- **解析**：`datetime.strptime(s, fmt)`；`%f` 是 1–6 位微秒；`fromisoformat` 可直接吃 `2026-01-01T00:00:01+08:00`（含时区）。
- **格式化**：`strftime(fmt)`；文件名用 `%Y%m%d_%H%M%S`；`%H` 是 24 小时制、`%I` 是 12 小时制，`%Y` 和 `%y` 别混。
- **时区**：`datetime.now()` 是本机 naive 时间，`utcnow()` 是 UTC naive；带 `timezone.utc` 或 `+08:00` 的是 aware。**naive 和 aware 相减/比较直接 `TypeError`**，跑通了也可能语义错。
- **对齐**：设备日志常是设备本地时间且无时区，PC 是另一时区；比对前统一 `astimezone` 到同一时区，并拿一条已知事件在各日志里定位、算出偏移量。

```python
from datetime import datetime, timedelta, timezone

dt = datetime.strptime("2026-01-01 00:00:01.250", "%Y-%m-%d %H:%M:%S.%f")
print(dt.strftime("%Y%m%d_%H%M%S"))          # 20260101_000001
print(dt.replace(microsecond=0))             # 2026-01-01 00:00:01
utc = dt.replace(tzinfo=timezone.utc)        # 声明为 UTC（不是换算！）
print(utc.astimezone(timezone(timedelta(hours=8))))   # 2026-01-01 08:00:01.250000+08:00
```

- **坑**：`dt.timestamp()` 对 naive 时间按本机时区解释，同一脚本在不同机器结果不同；时间字符串直接比大小只在定宽同格式时成立；跨天窗口必须带日期，不能只比 `HH:MM:SS`。

## 3. 测试场景

### 3.1 提取所有 ERROR 行（带行号）

- 目标与判读：拿到可回查的原文行号；用 `\bERROR\b` 加词边界避免匹配 `ERRORS`/`NOTERROR`，AI 若先过滤再用过滤后的下标，行号会错位。

```python
import re

LINES = ["2026-01-01 00:00:01.250 INFO  can_rx start",
         "2026-01-01 00:00:02.100 ERROR can_tx 0x123 timeout", "", "2026-01-01 00:00:03.900 ERROR net retry 3/5"]
hits = [(i, ln) for i, ln in enumerate(LINES, start=1) if re.search(r"\bERROR\b", ln)]
print([i for i, _ in hits])      # [2, 4]
```

### 3.2 按模块计数

- 目标与判读：看错误集中在哪个模块；预编译正则 + 命名分组 + `Counter`。`if m` 不能省，否则 `AttributeError: 'NoneType' object has no attribute 'group'`；模块名 `\w+` 会把连字符/中文截断。

```python
import re
from collections import Counter

LINES = ["2026-01-01 00:00:02.100 ERROR can_tx 0x123 timeout", "2026-01-01 00:00:03.900 ERROR net retry 3/5"]
PAT = re.compile(r"\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\.\d{3}\s+(?P<level>[A-Z]+)\s+(?P<module>[\w-]+)")
cnt = Counter()
for line in LINES:
    m = PAT.search(line)
    if m and m.group("level") == "ERROR":   # 不能省 if m
        cnt[m.group("module")] += 1
print(cnt.most_common())                     # [('can_tx', 1), ('net', 1)]
```

### 3.3 解析十六进制报文

- 目标与判读：把 `[0x123] 12 34 56 78` 拆成 ID + 字节数组；ID 归一成 `int`，`bytes.fromhex` 要求每字节两位十六进制，奇数位或混入 `0x` 直接抛 `ValueError`，长度还要按 CAN/CAN FD 校验。

```python
import re
FRAME = re.compile(r"\[(?P<id>0x[0-9A-Fa-f]+)\]\s+(?P<data>(?:[0-9A-Fa-f]{2}\s*)+)")
m = FRAME.search("[0x123] 12 34 56 78")
data = bytes.fromhex(m.group("data"))
print(int(m.group("id"), 16), len(data), data[0])   # 291 4 18
```

### 3.4 截取时间窗口

- 目标与判读：只看某时间段内的日志，排除复现前后的干扰；解析时间戳再比较，端点含/不含写清楚，无法解析的行单独计数；设备时间有偏移时窗口整体错位，先对齐再截。

```python
import re
from datetime import datetime

TS = re.compile(r"\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\.\d{3}")

def in_window(line, start, end):
    m = TS.search(line)
    if not m:
        return False
    ts = datetime.strptime(m.group(0), "%Y-%m-%d %H:%M:%S.%f")
    return start <= ts <= end

start, end = datetime(2026, 1, 1, 0, 0, 2), datetime(2026, 1, 1, 0, 0, 3)
rows = ["2026-01-01 00:00:02.100 ERROR can_tx timeout", "2026-01-01 00:00:03.900 ERROR net retry"]
print(sum(1 for ln in rows if in_window(ln, start, end)))   # 1
```

## 4. 速查表

| 需求 | 写法 | 说明 |
|---|---|---|
| 两端去空白 | `s.strip()` | 只去两端，中间不动 |
| 去指定前缀 | `s.removeprefix("0x")` | 3.9+；别用 `strip("0x")` |
| 切分 | `s.split(sep, maxsplit)` | `split()` 按任意空白切并丢空串 |
| 从右切 | `s.rsplit(":", 1)` | 取最后一段最稳 |
| 拼接 | `",".join(parts)` | 元素必须都是 `str` |
| 开头匹配 | `re.match(p, s)` | 只从开头，不是整行 |
| 任意位置 | `re.search(p, s)` | 最常用 |
| 全部匹配 | `re.findall(p, s)` | 有分组时返回元组列表 |
| 遍历匹配对象 | `re.finditer(p, s)` | 可 `group()`、`groupdict()` |
| 替换/脱敏 | `re.sub(p, repl, s, count=0)` | 统一空白、遮蔽数值 |
| 原始字符串 | `r"\d+"` | 写正则默认加 `r` |
| 词边界 | `\bERROR\b` | 防 `ERRORS`/`NOTERROR` |
| 解析时间 | `datetime.strptime(s, fmt)` | `%f` 是 1–6 位微秒 |
| 格式化时间 | `dt.strftime(fmt)` | `%Y%m%d_%H%M%S` 适合文件名 |

## 5. 坑与 AI 审查点

### 5.1 re.match 只匹配开头、findall 分组返回元组

- `re.match(r"\d+", "abc 123")` 返回 `None`，`re.search` 才拿到 `123`。AI 常把两个混用，表现为「明明日志里有却匹配不到」；`findall` 有分组时返回元组列表，不是字符串列表；`m = re.search(...)` 后直接 `m.group()` 在无匹配时崩。

### 5.2 正则过拟合与「没有边界」

- **只对样例有效**是最常见问题：样例恰好一个空格、恰好 3 位毫秒，换格式全崩。审查时要求 AI **用脏数据验证**：空行、截断行、多空格、中文、极长行、CRLF、时间乱序、完全无匹配。
- **不要接受没有边界的正则**：`ERROR` 会命中 `ERRORS`/`NOTERROR`；`0x123` 会命中 `0x1234` 的前缀。加词边界 `\b` 或前后限定（空格、行尾 `$`）。

```python
import re
print(re.search(r"\[(.*)\]", "[0x123] 12 34 [0x45A]").group(1))    # 贪婪：0x123] 12 34 [0x45A
print(re.search(r"\[(.*?)\]", "[0x123] 12 34 [0x45A]").group(1))   # 非贪婪：0x123
```

### 5.3 灾难性回溯与编码

- **灾难性回溯**：嵌套量词（`(a+)+`、`(\w+\s?)*$`）在长不匹配串上指数级回溯，脚本 CPU 跑满、长时间无输出。缓解：用具体字符类代替 `.*`、加锚点、限制单行长度、别把多个语义叠进一个模式；`re` 没有超时参数，超大日志分块处理。
- **编码**：读日志显式 `open(path, encoding="utf-8", errors="replace")`，带 BOM 用 `utf-8-sig`，GBK 日志按 UTF-8 读会乱码或抛 `UnicodeDecodeError`；写报告也显式 `encoding="utf-8"`（Windows 默认编码不是 UTF-8），换行统一 `\n`。

### 5.4 AI 审查清单

- **边界**：起止锚点、词边界、长度限制有没有，还是靠 `.*` 一把梭？
- **样例之外**：让 AI 用 5.2 的脏数据清单跑一遍并贴输出，而不是只说「已验证」。
- **空匹配**：`m` 判空没有；`findall` 结果直接 `[0]` 取第一项没有。
- **时间同源**：字符串直接比大小、naive/aware 混用、设备与 PC 时区未对齐。
- **用错工具**：JSON 该用 `json.loads`、键值配置该用 `configparser`，正则只做兜底。

## 6. 自测题（5 题）

1. 行里明明有 `ERROR`，为什么 `re.match(r"ERROR", line)` 返回 `None`？
   答：`match` 只从字符串开头匹配。改用 `re.search`，或让模式匹配到该位置。
2. 为什么 `"0x100x".strip("0x")` 不能当「去 0x 前缀」用？
   答：`strip(chars)` 的参数是字符集合，会删掉两端所有 `0` 和 `x`，结果是 `"1"`。去前缀用 `removeprefix("0x")`，或直接 `int(s, 16)`。
3. `re.findall(r"(\w+)=(\w+)", "id=0x123 retry=3")` 返回什么？
   答：`[('id', '0x123'), ('retry', '3')]`，有分组返回元组列表；只想拿值就减少分组。
4. 设备日志时间比 PC 慢 2 小时，直接按字符串截 10:00–10:30 的窗口会怎样？
   答：窗口整体错 2 小时，可能漏掉目标时段、混入无关数据。先确认两边时区/偏移，换算成同一时区再比，或把窗口按偏移平移。
5. 什么样的正则会让脚本卡死？怎么确认是它？
   答：嵌套量词/重叠可选的模式（如 `(\w+\s?)*$`）在长不匹配串上灾难性回溯。表现为处理某行 CPU 跑满、无输出；缩小到单行计时验证，再把 `.*` 换成具体字符类、加锚点。
