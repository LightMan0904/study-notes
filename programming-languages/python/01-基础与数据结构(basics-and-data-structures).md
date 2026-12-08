# Python 基础与数据结构

> 更新：2026-12-08 ｜ 标签：Python, 基础语法, 数据结构, 可变类型, 内置函数, AI 协作 ｜ 适用：Python 3.10+（测试脚本，AI 协作向）

## 1. 这一篇讲什么

- 读者定位：车载测试工程师，日常 Python 主要靠 AI 生成，能读懂、能改基础脚本，但不以从零手写为目标；本篇重「判断 AI 代码对不对」，不重语法背诵。
- 覆盖：变量与类型、可变/不可变、`list`/`dict`/`tuple`/`set`、控制流、函数、推导式与 f-string、高频坑与 AI 审查清单，以及 4 个测试场景和 5 道自测题。
- 约定：日志写成 `<timestamp> <level> <module> <message>`；路径用 `/data/log/app.log`；CAN ID 用 `0x123`；信号名用 `VehSpeed`；示例只用标准库，可在 Python 3.10+ 直接运行。

## 2. 核心内容

### 2.1 变量、类型与可变性

- **五种常用类型**：`int`（`0x123`、`60`）、`float`（`25.5`）、`str`（`"VehSpeed"`）、`bool`（`True`）、`None`（字段缺失、函数无返回）；`type()` 给精确类型，`isinstance()` 兼容子类（`bool` 是 `int` 的子类）。不可变类型 `int/float/str/bool/None/tuple`，可变类型 `list/dict/set`；`b = a` 只多一个引用，不会复制；浮点不能直接 `==`，用 `abs(a - b) < 1e-9`。

```python
sig = "VehSpeed"
print(sig.upper(), sig)     # VEHSPEED VehSpeed，原字符串不变
ids = ["0x123"]
alias = ids                 # 不是复制，是同一块内存
alias.append("0x45A")
print(ids)                  # ['0x123', '0x45A']，一起变了
```

### 2.2 list：有序、可变、可重复

- **增删查/切片/排序**：`append`/`extend`/`insert`/`remove`（按值删，没有则 `ValueError`）/`pop`（按下标删并返回）/`del lst[i]`；`lst[1:3]` 左闭右开、`lst[::-1]` 反转、`lst[-1]` 最后一个；`sorted()` 返回新列表，`lst.sort()` 原地改且返回 `None`（AI 常写 `x = x.sort()`）；保序去重 `list(dict.fromkeys(lst))`。

```python
frames = ["0x123", "0x45A", "0x1F0", "0x123"]
print(frames[1:3], frames.count("0x123"))    # ['0x45A', '0x1F0'] 2
print(sorted({int(x, 16) for x in frames}))  # [291, 496, 1114]
print(list(dict.fromkeys(frames)))           # 保序去重
```

- **审查点**：边遍历边 `remove` 会漏元素；空列表 `pop()` 抛 `IndexError`；`remove` 按值不按下标；嵌套用 `list[dict]`，取值 `records[0]["level"]`，需要下标遍历用 `enumerate(frames, start=1)`。

### 2.3 dict：按名字取字段

- **取值安全**：`d["k"]` 缺键抛 `KeyError`，`d.get("k")` 返回 `None`，`d.get("k", 默认值)` 给默认；`in` 查的是键。增改删用 `d["k"] = v`、`update({...})`、`setdefault(k, v)`、`pop(k, 默认)`；遍历用 `for k, v in d.items()`，按值排序 `sorted(d.items(), key=lambda kv: kv[1], reverse=True)`。

```python
rec = {"level": "ERROR", "module": "can_rx"}
print(rec.get("msg"), rec.get("msg", ""))   # None ''
rec["msg"] = "timeout"
print(rec.pop("msg"))                       # timeout，删除并返回
print(list(rec.items()))                    # 键值对，遍历用 d.items()
```

- **审查点**：`for k, v in rec:` 拿不到值（遍历 dict 只给键，会把每个键解包成两个字符）；`get` 返回 `None` 后继续 `.method()` 会崩；`list` 不可哈希不能做键；多层 `[]` 直取缺一层就报错（见 3.4）。

### 2.4 tuple 与 set

- **tuple**：定长不可变，用于「一条记录」和函数多返回值；单元素必须带逗号 `(1,)`；解包 `ts, level, module, msg = parts`、`a, *rest = nums`；不可变只到第一层，`t = (1, [2])` 时 `t[1].append(3)` 仍生效。**set**：无序唯一，`add`、`discard`（缺元素不报错）/`remove`（报错）、`&` 交、`|` 并、`-` 差；但无序、不可索引、不可切片。

```python
seen, new = {"0x123", "0x45A"}, {"0x45A", "0x1F0"}
print(seen & new, seen - new)    # {'0x45A'} {'0x123'}
t = (1, [2]); t[1].append(3)
print(t)                         # (1, [2, 3])
```

### 2.5 控制流：if / for / while

- **分支**：`if/elif/else` 自上而下第一个成立的分支执行；`if not x:` 同时命中 `None`、`0`、`""`、`[]`、`{}`。**循环**：`range(3)` 是 0/1/2（右端不含）、`enumerate(x, start=1)` 同时拿下标和值、`zip(a, b)` 按最短静默截断；`break` 结束循环、`continue` 跳过本次；`for...else` 的 `else` 只在没有 `break` 时执行。

```python
lines = ["<timestamp> INFO can_rx ok", "<timestamp> ERROR can_tx timeout"]
for i, line in enumerate(lines, start=1):
    parts = line.split(maxsplit=3)
    if len(parts) < 4 or parts[1] != "ERROR":
        continue
    print(i, parts[2], parts[3])   # 2 can_tx timeout
    break
```

- **审查点**：`while` 等设备就绪必须保证条件会变，`while True: ... break` 要确认每条路径都能退出；`zip` 长度不等不报错、用例可能少跑；空列表进 `for` 什么也不发生，别把「没执行」当「通过」。

### 2.6 函数：def、参数、返回值、作用域

- **返回与参数**：没写 `return` 返回 `None`；`return a, b` 实际返回元组；位置参数、关键字参数都能传；默认值只在定义时求值一次。**作用域**：函数内赋值默认建局部变量，读取外部变量可以，改外部用 `global`（脚本里尽量不用），更推荐 `return` 出来；`*args` 收多余位置参数成元组、`**kwargs` 收多余关键字参数成字典（只求读懂）。

```python
def count_level(lines, level="ERROR"):
    return sum(1 for line in lines if level in line)

lines = ["<timestamp> INFO ok", "<timestamp> ERROR timeout"]
print(count_level(lines), count_level(lines, level="INFO"))   # 1 1
```

### 2.7 推导式、f-string 与内置判断

- **推导式**：`[表达式 for x in it if 条件]`、字典 `{k: v for ...}`、集合 `{x for ...}`，生成新容器，条件写在最后；多个 `for` 从左到右等价于嵌套循环。**f-string**：`f"{x:.2f}"` 两位小数、`f"{x:>8}"` 右对齐、`f"{x=}"` 调试打印（3.8+）。**内置判断**：`len` 长度、`type` 精确类型、`isinstance(x, (list, tuple))` 第二参可传元组。

```python
lines = ["<timestamp> ERROR can_tx timeout"]
msgs = [ln.split(maxsplit=3)[3] for ln in lines if "ERROR" in ln]
cnt, ratio = 5, 5 / 7
print(msgs, f"{cnt=} {ratio:.2f}")   # ['timeout'] cnt=5 0.71
```

- **审查点**：复杂推导式要求 AI 展开成普通循环（好打断点）；`split(maxsplit=3)[3]` 在脏行上 `IndexError`；`isinstance` 只判 `list` 会漏 `tuple`；`isinstance(True, int)` 为 `True`。

## 3. 测试场景

### 3.1 按日志级别分组

- 目标与判读：看各级别条数，`defaultdict(list)` 分组、先校验字段数、级别 `.upper()` 归一；AI 版本常省掉 `len(parts)` 校验，遇空行就 `IndexError` 中断整批，只统计条数会漏掉「级别拼错」的行。

```python
from collections import defaultdict
groups = defaultdict(list)
for line in ["<timestamp> INFO  can_rx  <message>", "", "<timestamp> ERROR can_tx  <message>"]:
    parts = line.split(maxsplit=3)
    if len(parts) == 4:                        # 空行/半行直接丢
        groups[parts[1].upper()].append(parts[3])
print({k: len(v) for k, v in groups.items()})  # {'INFO': 1, 'ERROR': 1}
```

### 3.2 统计 CAN ID 出现次数

- 目标与判读：找高频报文。先把 ID 归一成 `int`（前导零、大小写统一）再用 `Counter` 取 TopN；AI 常直接对字符串计数，`0x123`/`0x0123`/`0X123` 会被算成三个 ID，且次数要和采样时长、总帧数一起看。

```python
from collections import Counter
cnt = Counter(int(x, 16) for x in ["0x123", "0x0123", "0x45A", "0x123", "0x1F0"])
print(cnt.most_common(2))                 # [(291, 3), (1114, 1)]，并列顺序不保证
```

### 3.3 去重（保序 / 按字段）

- 目标与判读：同一告警只留一条并保留首次顺序，保序用 `dict.fromkeys`，按字段去重用 `set` 记录已见键；去重键选错会误删「同一 ID 不同内容」，`list(set(x))` 丢顺序，下游要按时间输出时就是 bug。

```python
msgs = ["timeout", "no ack", "timeout", "bus off"]
print(list(dict.fromkeys(msgs)))    # ['timeout', 'no ack', 'bus off']
seen, uniq = set(), []
for rec in [{"id": "0x123", "msg": "a"}, {"id": "0x123", "msg": "b"}]:
    if rec["id"] not in seen:
        seen.add(rec["id"]); uniq.append(rec)
print(len(uniq))                    # 1
```

### 3.4 从嵌套 JSON 取字段

- 目标与判读：接口返回或配置里取深层字段，缺字段给默认值而不是崩；AI 直写 `data["veh"]["speed"]`，接口升版就 `KeyError`，`json.loads` 失败抛 `JSONDecodeError`，读文件先 `try`。

```python
import json
data = json.loads('{"veh": {"speed": 25.5}, "can": [{"id": 291}]}')
print(data["veh"]["speed"])                # 25.5，直接取；缺一层就 KeyError
print(data.get("veh", {}).get("rpm", 0))  # 0，逐层 get 给默认值
print(data.get("can", [{}])[0].get("id")) # 291，列表要套下标
```

## 4. 速查表

| 需求 | 写法 | 说明 |
|---|---|---|
| 判类型 | `isinstance(x, int)` | 兼容子类 |
| 判空 | `x is None` / `if not x` | 前者只判 `None` |
| 排序 | `sorted(lst)` / `lst.sort()` | 后者原地改且返回 `None` |
| 保序去重 | `list(dict.fromkeys(x))` | 顺序按首次出现 |
| 集合运算 | `a & b`、`a \| b`、`a - b` | 交、并、差 |
| 字典取值 | `d.get(k, default)` | 不抛 `KeyError` |
| 字典遍历 | `for k, v in d.items()` | 只写 `in d` 拿不到值 |
| 下标加值 | `for i, v in enumerate(x, 1)` | `start` 控制起点 |
| 计数与分组 | `Counter(x)` / `defaultdict(list)` | 都在 `collections` 里 |

## 5. 坑与 AI 审查点

### 5.1 可变默认参数

- `def f(item, buf=[])` 的 `buf` 只在定义时创建一次，多次调用共享同一个列表；默认值写 `None`，函数内新建。

```python
def bad(item, buf=[]):
    buf.append(item)
    return buf

def good(item, buf=None):
    buf = [] if buf is None else buf
    buf.append(item)
    return buf

print(bad(1), bad(2), good(1), good(2))   # [1, 2] [1, 2] [1] [2]
```

- **审查动作**：全局搜 `=[], ={}` 形式的默认参数，一律要求改 `None`。

### 5.2 浅拷贝、`==`/`is`、空值、整数除法

- `b = a` 不复制；`a.copy()`/`a[:]` 只复制第一层；嵌套要 `copy.deepcopy`；`[[0] * 3] * 3` 的三行是同一个列表，改一行三行全变，正确写法 `[[0] * 3 for _ in range(3)]`。
- `==` 比值，`is` 比是不是同一个对象；判 `None` 用 `is None`。`if not count:` 把 `0`、`0.0`、`""`、空容器都当空，车速 `0`、计数 `0` 是合法值时必须用 `is None`；`d.get(k) or default` 在值为 `0`/`""` 时错误回退，改成 `d.get(k, default)`。
- `/` 永远返回 float（`4 / 2 == 2.0`），`//` 向下取整（`-7 // 2 == -4`），`%` 符号跟除数走；日志里取出的数字默认是字符串，`"30" > 9` 抛 `TypeError`，先 `int()`；`isinstance(True, int)` 为真，布尔混进数值统计要确认口径。

### 5.3 AI 生成代码审查清单

- **变量名**：`a`、`data`、`tmp` 是否一名多用；「原始行」和「解析后字段」是否混用一个变量。
- **边界**：空列表、空字典、空文件、单元素、全不匹配，五种情况分别返回什么、会不会崩？
- **类型假设**：参数写的是 `list`，调用方可能传 `None` 或字符串；`isinstance` 守卫有没有。
- **取值下标**：`split()[3]`、`[0]`、`[-1]` 在脏数据上是否 `IndexError`，先判长度。
- **返回值**：每条分支是否都有 `return`；「没找到」返回 `None` 还是空列表，调用方是否处理。
- **可测性**：能否用 3–5 条假数据在 REPL 跑通？跑不通就要求 AI 给最小可运行示例，而不是硬改。

## 6. 自测题（5 题）

1. `def f(x, buf=[])` 连续调用 `f(1)`、`f(2)` 返回什么？
   答：两次都返回 `[1, 2]`（同一个列表）；默认参数只在定义时求值一次，改成默认 `None`、函数内新建。
2. `a = [1, 2]; b = a; b.append(3)` 之后 `a` 是什么？怎样让 `a` 不变？
   答：`a` 也变成 `[1, 2, 3]`，`b = a` 只是多一个引用；用 `b = a.copy()` 或 `a[:]` 才隔离。
3. 日志行 `"<timestamp> ERROR can_tx timeout"`，`line.split()[1]` 取级别有什么风险？
   答：不设 `maxsplit` 会把消息一起拆开；空行/半行元素不足，后面取 `[1]` 或解包会报错。改 `split(maxsplit=3)` 并先判长度。
4. `[[0] * 3] * 3` 构造的三行有什么问题？正确写法是什么？
   答：三行是同一个列表对象，改一个元素三行都变；正确写法 `[[0] * 3 for _ in range(3)]`。
5. 统计车速为 0 的条数时，为什么不能用 `if not speed:` 过滤？
   答：`not speed` 对 `0`、`0.0` 也为真，会把合法的 0 当成缺失丢掉；用 `if speed is None` 判缺失。
