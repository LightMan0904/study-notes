# Python 文件、JSON、CSV 与 Excel 处理

> 更新：2026-12-08 ｜ 标签：Python, 文件读写, JSON, CSV, Excel, 十六进制, 异常处理, AI 审查 ｜ 适用：Python 3.10+（测试脚本，AI 协作向）

## 1. 这一篇讲什么

- 读者：日常 Python 主要靠 AI 生成，能读懂、能改基础脚本，但不以从零手写为目标。
- 目标：审查 AI 写的「读日志 → 清洗 → 统计 → 出报告」脚本时，能盯住编码、路径、表头、空值、覆盖写这些真会出事故的点。
- 约定：数据均为合成示例；路径统一 `/data/log/app.log`、`app.log`、`config.json`，十六进制统一 `0x123`；不含公司、项目、内部型号和真实日志。

## 2. 核心内容

### 2.1 open + with、编码与读写模式

- **作用**：`open(path, mode, encoding=...)` 打开文件；`with` 在退出（含异常）时自动关闭。模式 `r` 只读、`w` 只写且**存在即清空**、`a` 追加；带 `b` 为二进制，不接受 `encoding`。
- **示例**（逐行读大文件 + 覆盖写 + 追加）：

```python
with open("/data/log/app.log", "r", encoding="utf-8") as f:
    for lineno, line in enumerate(f, start=1):   # 逐行读，别用 read()
        if " ERROR " in line:
            print(lineno, line.rstrip("\n"))
with open("report.txt", "w", encoding="utf-8") as f:   # w：清空后重写
    f.write("total=3\n")
with open("report.txt", "a", encoding="utf-8") as f:   # a：追加
    f.write("errors=0\n")
```

- **测试场景**：统计结论落成文本报告；几十万行日志按行扫描，内存只留当前行。
- **坑**：不写 `encoding` 用系统默认编码（Windows 常为 GBK），读 UTF-8 日志抛 `UnicodeDecodeError`；`w` 没有二次确认，路径写错就清空原文件；`line` 自带换行，比较前先 `rstrip()`。

### 2.2 JSON：配置文件读写（load/loads/dump/dumps）

- **作用**：文件用 `load`/`dump`，字符串用 `loads`/`dumps`；`ensure_ascii=False` 保留中文，`indent=2` 方便 diff；读配置用 `.get(key, 默认值)`。
- **示例**：

```python
import json
config = {"log_path": "/data/log/app.log", "retry": 3}
with open("config.json", "w", encoding="utf-8") as f:
    json.dump(config, f, ensure_ascii=False, indent=2)

with open("config.json", "r", encoding="utf-8") as f:
    cfg = json.load(f)
print(cfg.get("retry", 1), json.loads('{"msg": "完成"}'))  # 后者解析字符串
```

- **测试场景**：脚本启动读 `config.json` 取日志路径/阈值/设备列表，审查 AI 是否把路径写死在代码里。
- **坑**：空文件、多余逗号、`//` 注释都会抛 `JSONDecodeError`；JSON 的 key 必须是字符串；写一半中断会留下坏配置，重要配置先写临时文件再 `os.replace`。

### 2.3 CSV：表格数据与日志转储

- **作用**：`csv.reader` 按行返回列表（如 `for cols in csv.reader(f): ...`）；`DictReader` 把首行当表头返回字典，字段名比列序号稳；`DictWriter` 写回。
- **示例**：

```python
import csv
with open("/data/log/can_frames.csv", "r", encoding="utf-8-sig", newline="") as f:
    rows = [r for r in csv.DictReader(f) if r["frame_id"] == "0x123"]

with open("frames_0x123.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["frame_id", "timestamp", "data"])
    writer.writeheader()
    writer.writerows(rows)
```

- **测试场景**：CAN 日志按帧 ID 过滤；多份日志汇总成一个 CSV 再统计。
- **坑**：Excel 另存的 CSV 带 BOM，用 `utf-8-sig` 读，否则表头变 `\ufeffframe_id`；不写 `newline=""` 在 Windows 上会多空行；CSV 全是字符串，统计前转 `int()`，但帧 ID 这类前导零字段保留字符串。

### 2.4 Excel：openpyxl 读写（可选依赖）

- **安装与作用**：`pip install openpyxl`（只支持 `.xlsx`）；`load_workbook` 读、`Workbook()` 新建、`ws.append()` 写行、`wb.save()` 保存。没有该库时先降级导出 CSV（Excel 可直接打开），别在无外网的测试机上临时装包。
- **示例**：

```python
from openpyxl import Workbook, load_workbook
wb = Workbook()
ws = wb.active
ws.append(["case_id", "result"])
ws.append(["TC-001", "PASS"])
wb.save("/data/report.xlsx")

wb = load_workbook("/data/report.xlsx", read_only=True, data_only=True)
for row in wb.active.iter_rows(values_only=True):
    print(row)
wb.close()
```

- **测试场景**：把统计结果导出为报告；读回他人发来的用例表做核对。
- **坑**：`data_only=True` 读公式单元格可能是 `None`（需 Excel 保存过计算结果）；`read_only` 不能写回；文件被 Excel 占用时保存抛 `PermissionError`。

### 2.5 二进制与十六进制（只求读懂）

- **作用**：`int("0x123", 16)` 十六进制文本转整数；`bytes.fromhex("23 01 7F")` 转字节；`struct.unpack(">H", b"\x01\x23")` 按端序解析定长字段。
- **示例**：

```python
print(int("0x123", 16))                     # 291
frame = bytes.fromhex("23 01 7F 00")
print(frame, len(frame))                    # b'#\x01\x7f\x00' 4
import struct
can_id, dlc = struct.unpack(">HB", b"\x01\x23\x04")
print(hex(can_id), dlc)                     # 0x123 4
```

- **测试场景**：从文本日志里挑 `0x123` 这类帧 ID 统计；按协议解析二进制帧头。
- **坑**：`int("12 3", 16)` 抛 `ValueError`，先 `strip()` 校验；字节数与格式长度不符抛 `struct.error`；`>`/`<` 写反结果完全不同。

### 2.6 异常：读 AI 脚本时最先看的地方

- **作用**：`try/except/else/finally` 分开「可能失败的操作」和「失败后的处理」；`else` 无异常时执行，`finally` 无论成败都执行。
- **示例**：

```python
import json

try:
    with open("config.json", "r", encoding="utf-8") as f:
        cfg = json.load(f)
except (OSError, json.JSONDecodeError) as e:  # 具体异常类型，不用裸 except
    raise RuntimeError(f"配置读取失败: {e}") from e
else:
    print("读取成功:", cfg.get("retry"))       # 无异常才执行
finally:
    print("流程结束")                         # 无论成败都执行
```

- **测试场景**：配置缺失/损坏时给可读报错；批量处理中单行坏数据只跳过并计数。
- **坑**：`except Exception: pass` 是审查第一红灯；捕获后只打印不退出会变成「假成功」；`raise ... from e` 保留原始异常链，别丢。

### 2.7 pandas 最小用法（可选，只作为审查对象）

- **安装与作用**：`pip install pandas`（导出 xlsx 还需 `openpyxl`）；`read_csv` 读表、布尔表达式筛选、`groupby` 分组统计、`to_excel` 导出。没有该库时用 `csv` + `dict` 手动累加，小数据反而更透明。
- **示例**：

```python
import pandas as pd
df = pd.read_csv("/data/log/can_frames.csv", dtype=str)  # 全按字符串读，保留前导零
print(len(df[df["level"] == "ERROR"]))
stat = df.groupby("frame_id").size().sort_values(ascending=False)
stat.to_csv("/data/stat.csv", encoding="utf-8-sig")
# stat.to_excel("/data/stat.xlsx", header=["count"])     # 需 openpyxl
```

- **测试场景**：审查 AI 的多表汇总脚本；把 `groupby` 结果与行数、`grep` 抽查结果交叉核对。
- **坑**：不指定 `dtype` 时 `0x123` 可能被推断成数字、前导零丢失；空值变 `NaN` 导致漏统计；`to_excel` 忘 `index=False` 多一列索引；大日志全量载入内存。

## 3. 测试场景

### 3.1 解析 JSON 配置并校验

```python
import json
def load_config(path):
    with open(path, "r", encoding="utf-8") as f:
        cfg = json.load(f)
    for key in ("log_path", "retry"):
        if key not in cfg:
            raise ValueError(f"配置缺少字段: {key}")
    if not isinstance(cfg["retry"], int) or cfg["retry"] < 0:
        raise ValueError("retry 必须是非负整数")
    return cfg
```

- 验收：正常配置能读出；缺字段、类型不对、坏 JSON 三种输入都抛带字段名的可读错误，而不是 `KeyError` 裸奔。

### 3.2 从 CSV 汇总出 Excel 报告

- 思路：`csv.DictReader` 逐行过滤/计数 → `Workbook` 写表头和数据行 → `wb.save`；没有 openpyxl 就输出 CSV。
- 验收：表格行数 = 去重帧 ID 数；`0x123` 计数与 `grep -c` 一致；空文件、缺列要有明确报错或跳过记录。

### 3.3 合并多份 CAN CSV 日志再统计

- 步骤：遍历 `*.csv` → 用 `reader.fieldnames` 比对表头 → 按帧 ID + 时间戳去重 → 累加计数 → 输出汇总。
- 验收：重复行是否去重、表头不一致是否报错、空文件是否跳过，三点写进验收记录；大文件逐份处理，别一次全读进内存。

### 3.4 读取十六进制日志

```python
def parse_hex_line(line):
    parts = line.split()
    if len(parts) < 2:
        raise ValueError(f"字段不足: {line!r}")
    return int(parts[0], 16), bytes.fromhex(" ".join(parts[1:]))

print(parse_hex_line("0x123 23 01 7F 00"))   # (291, b'#\x01\x7f\x00')
```

- 验收：空行、字段不足、非法字符要么抛明确异常，要么由调用方跳过并计数，不能整个文件中断。

## 4. 速查表

| 接口 | 作用 | 一句话示例 |
|---|---|---|
| `open(p, "r", encoding="utf-8")` | 按编码读文本 | 读日志必须显式指定 |
| `w` / `a` | 覆盖写 / 追加 | `w` 会清空原文件 |
| `for line in f` | 逐行流式读 | 大文件别 `read()` |
| `json.load`/`dump`/`loads`/`dumps` | 文件/字符串级 JSON 读写 | `dump(..., ensure_ascii=False, indent=2)` |
| `csv.DictReader` / `DictWriter` | 按表头读写 | 写前 `writeheader()` |
| `load_workbook` / `wb.save` | 读 xlsx / 保存 | 被 Excel 占用会 `PermissionError` |
| `int(s, 16)` / `bytes.fromhex` | hex 文本转整数/字节 | `int("0x123", 16)` |
| `pd.read_csv(dtype=str)` | 读表并保留字符串 | 防前导零丢失 |
| `df.groupby(col).size()` | 分组计数 | `to_excel(..., index=False)` |

## 5. 坑与 AI 审查点

### 5.1 高频坑

- **编码**：不写 `encoding`；Windows 默认 GBK；Excel 导出 CSV 带 BOM；日志混入 GBK 行。
- **换行**：CSV 不写 `newline=""` 会多空行；字符串比较前忘 `rstrip("\n")`；`\r\n` 与 `\n` 混用。
- **覆盖写**：`w` 指向共享数据目录；输出路径等于输入路径；追加模式重跑结果翻倍。
- **空文件/空行**：`json.load` 空文件抛异常；`DictReader.fieldnames` 为 `None`；`max()`/`[0]` 前先判空。
- **Excel 公式**：`data_only` 读到 `None`；`.xls` 打不开；文件被占用保存失败。
- **大文件内存**：`read()`/`readlines()` 全量载入；pandas 默认全量读。
- **路径**：AI 常写 `C:\data\log\app.log` 或本机绝对路径；Windows 反斜杠是转义符，用 `/` 或 `r"..."`。

### 5.2 AI 审查清单

- [ ] 输入路径是否硬编码？输出是否会覆盖源文件？
- [ ] 所有 `open` 是否指定 `encoding`？CSV 读取是否考虑 BOM？
- [ ] 表头字段名与实际文件是否一致？列顺序变化会不会静默算错？
- [ ] 空值/缺列/坏行是跳过计数还是直接失败？不能静默吞。
- [ ] 是否存在 `except Exception: pass`？异常是否带文件、行号、字段名？

## 6. 自测题

1. `open` 不写 `encoding` 在 Windows 上可能出什么问题？
2. `ensure_ascii=False` 和 `indent=2` 各解决什么？
3. 读 CSV 时 `newline=""` 与 `encoding="utf-8-sig"` 分别防什么？
4. 为什么逐行读比 `read()` 更适合大日志？
5. `except Exception: pass` 的隐患是什么，应该怎么改？

> **答案**
> 1. 使用系统默认编码（Windows 常为 GBK），读 UTF-8 文件抛 `UnicodeDecodeError`，写中文可能乱码。
> 2. `ensure_ascii=False` 让中文不转义；`indent=2` 输出缩进，方便 review 和 diff。
> 3. `newline=""` 防 CSV 在 Windows 上写出空行；`utf-8-sig` 跳过 BOM，避免表头带 `\ufeff`。
> 4. `read()` 把整个文件载入内存；逐行迭代只保留当前行，内存稳定。
> 5. 失败被吞、脚本继续跑并输出看似正常的结果；至少记录异常并计数，无法恢复时以非 0 退出。
