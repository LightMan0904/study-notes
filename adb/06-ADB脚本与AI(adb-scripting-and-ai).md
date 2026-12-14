# ADB 脚本化与 AI 辅助：把命令变成可靠、可清理的 Python 自动化

> 更新：2026-12-08 ｜ 标签：ADB, Python, 自动化, AI 协作, 超时与清理 ｜ 适用：Windows + platform-tools；设备为嵌入式 Linux（Android 专属处单独标注）
> AI 总目录：[ai-assisted-testing](../ai-assisted-testing/README.md)

## 1. 这一篇讲什么

屏类自动化平台本质是一条 ADB 链路：push helper → 常驻 shell 启动 → forward → 发请求/收日志 → pull 结果 → 清理。链路里任何一步缺超时、缺清理、错误分类不清，平台就会表现为卡死、连错设备、端口被占。本篇面向「Python 主要靠 AI 生成、能读懂能改能验证」的测试工程师，讲什么样的 ADB 脚本算可靠，以及怎么审查 AI 生成的版本。
三条底线：**显式设备**（每条设备命令带 serial，不靠「当前只有一台」猜）、**显式超时**（每次子进程调用都有 timeout）、**显式清理**（forward、常驻进程、临时文件在异常路径也收尾）。示例只用标准库，按 Python 3.9+ 写；不依赖第三方 adb 封装库，也不代表已在真实设备上跑过；`logcat`/`pm`/`am`/`input`/`tcpip` 等命令仅 Android 提供，涉及处会标注「仅 Android」，嵌入式 Linux 设备先确认命令是否存在。

## 2. 核心内容

### 2.1 最小封装：`run_adb` 是所有调用的入口

用参数列表而不是拼接字符串，天然避开空格、引号和注入；`capture_output=True` 同时拿 stdout/stderr；`text=True` 只给文本命令用；`check=False` 让调用方分类错误。超时要显式捕获：它只结束本机 adb client，不保证设备端命令停下。Windows GUI 服务的 PATH 可能和终端不同，`ADB` 用绝对路径或环境变量更稳。

```python
import subprocess

ADB = "adb"  # 生产环境建议写成 platform-tools 绝对路径

def run_adb(serial: str, *args: str, timeout: float = 20.0) -> subprocess.CompletedProcess:
    cmd = [ADB, "-s", serial, *args]
    return subprocess.run(cmd, capture_output=True, text=True,
                          encoding="utf-8", errors="replace", timeout=timeout, check=False)
```

调用方拿到非 0 返回码时先看 stderr（`device not found`、`more than one device`、`unauthorized` 最常见），不要只打印异常栈；需要隐藏控制台窗口时加 `creationflags=subprocess.CREATE_NO_WINDOW`（仅 Windows）。

### 2.2 枚举设备：跳过表头，只认状态字段

`adb devices` 是 server 级命令，没有 `-s`；解析时跳过表头和空行，多设备不自动选第一台，而是报错让调用方显式指定。

```python
def list_devices(timeout: float = 10.0) -> dict[str, str]:
    result = subprocess.run([ADB, "devices"], capture_output=True, text=True,
                            encoding="utf-8", errors="replace",
                            timeout=timeout, check=False)
    devices: dict[str, str] = {}
    for line in result.stdout.splitlines():
        parts = line.split()
        if len(parts) >= 2 and not line.startswith("List of devices"):
            devices[parts[0]] = parts[1]
    return devices
```

只看单台设备状态时用 `adb -s <serial> get-state` 更稳：输出 `device`/`offline`/`unauthorized`，失败就说明设备不在或状态不对。`-l` 多出的 `product:`/`transport_id:` 只用于展示，transport_id 重启会变，不要写死；判断成败优先看返回码和结构化状态，不要解析设备侧本地化文本。

### 2.3 forward 生命周期：用上下文管理器保证删除

forward 是 server 上的会话级资源，脚本异常退出最容易留残留，下一次运行就报端口被占。把它封进 contextmanager，`finally` 保证异常路径也删除；只删自己那条，不要 `--remove-all`。

```python
from contextlib import contextmanager
@contextmanager
def adb_forward(serial: str, local_port: int, remote_port: int):
    result = run_adb(serial, "forward", f"tcp:{local_port}", f"tcp:{remote_port}")
    if result.returncode != 0:
        raise RuntimeError(f"forward 失败: {result.stderr.strip()[-200:]}")
    try:
        yield local_port
    finally:
        run_adb(serial, "forward", "--remove", f"tcp:{local_port}")
```

需要动态端口时用 `adb -s <serial> forward tcp:0 tcp:<dev_port>`，adb 会输出实际分配的本地端口，避免和平台其他组件抢固定端口；删除前可 `forward --list` 确认条目归属。

### 2.4 常驻 helper：`Popen` 启动、读日志、可靠停止

首选形态是「设备端 helper 常驻，PC 只用 adb shell 维持控制通道」。启动后必须持续读 stdout，否则管道缓冲区满会把 helper 阻塞；停止按 terminate → wait → kill 递进。

```python
import threading
def start_helper(serial: str, remote: str = "/data/local/tmp/helper") -> subprocess.Popen:
    proc = subprocess.Popen([ADB, "-s", serial, "shell", remote],
                            stdin=subprocess.DEVNULL, stdout=subprocess.PIPE,
                            stderr=subprocess.STDOUT, text=True,
                            encoding="utf-8", errors="replace")
    def drain() -> None:
        assert proc.stdout is not None
        for line in proc.stdout:
            print("[helper]", line.rstrip())  # 实际项目写日志并脱敏
    threading.Thread(target=drain, daemon=True).start()
    return proc

def stop_process(proc: subprocess.Popen, timeout: float = 5.0) -> None:
    proc.terminate()
    try:
        proc.wait(timeout=timeout)
    except subprocess.TimeoutExpired:
        proc.kill()
        proc.wait(timeout=timeout)
```

启动前 push 并 `chmod +x`；结束 adb client 不等于设备端进程一定退出，需要时用设备端 pid/pkill 精确结束（命令是否存在以设备为准）。helper 若必须脱离 shell 运行，要靠设备端守护/重定向（是否支持 `nohup`/`setsid` 以设备为准），平台首选不脱离控制通道的形态。

### 2.5 `exec-out` 与二进制：bytes 进、bytes 出

截图、压缩包、pcap 必须用 `exec-out` 且不做文本解码，也不要依赖 Windows 的 `>` 重定向（PowerShell 可能改写字节）。大文件先设备端落盘再 pull，并校验大小/哈希。

```python
from pathlib import Path

def exec_out_bytes(serial: str, args: list[str], timeout: float = 60.0) -> bytes:
    result = subprocess.run([ADB, "-s", serial, "exec-out", *args],
                            capture_output=True, timeout=timeout, check=False)
    if result.returncode != 0:
        raise RuntimeError(result.stderr.decode("utf-8", "replace")[-300:])
    return result.stdout
```

不要给字节调用加 `text=True`；stderr 可局部解码，stdout 保持 bytes；`Path.write_bytes(exec_out_bytes(...))` 落盘。需要结构化结果时让 helper 输出 JSON Lines 到设备文件再 pull，不要从人类日志里用正则抠结果。

### 2.6 错误分类：先判断，再给人话

| 类别 | 典型输出/异常 | 脚本动作 |
|---|---|---|
| 无设备 | `no devices/emulators found`、`device not found` | 提示接线/上电/授权，退出码 2 |
| 多设备 | `more than one device/emulator` | 列出序列号，要求显式 `--serial`，退出码 2 |
| 未授权 | `unauthorized` | 提示设备端确认授权，退出码 3 |
| 离线/协议 | `offline`、`protocol fault`、`error: closed` | 重连一次再试，仍失败退出码 3 |
| 超时 | `subprocess.TimeoutExpired` | 记录步骤、执行清理，退出码 4 |
| 远端权限 | `Permission denied`、`Read-only file system` | 提示目标路径/权限，退出码 5 |
| 端口占用 | `cannot bind listener` | 换端口或清理残留 forward，退出码 5 |

文本匹配只用于生成人话，成败依据 `returncode`；`adb shell` 的远端返回码在旧设备上可能恒为 0，此时让远端命令写标记文件/回显哨兵，再检查标记。分类逻辑集中在一个函数里，不要散落到业务代码里到处 `if "xxx" in stderr`。

### 2.7 没有设备也能测：mock 与解析用例

解析、错误分支和清理顺序都能用 `unittest.mock` 在无设备环境覆盖，真机只做最后冒烟；mock 数据一律用占位符，不提交真实日志。

```python
import unittest
from unittest import mock
class ListDevicesTest(unittest.TestCase):
    def test_skip_header_and_blank(self) -> None:
        fake = mock.Mock(returncode=0, stdout="List of devices attached\n<serial>\tdevice\n\n", stderr="")
        with mock.patch("subprocess.run", return_value=fake):
            from adb_session import list_devices  # 换成你的模块名
            self.assertEqual(list_devices(), {"<serial>": "device"})
```

至少覆盖空列表、单设备、多设备、`unauthorized`、超时异常、forward 失败后仍执行 remove；mock 不能证明命令在真机有效，发布前仍要在授权设备上跑一次完整链路。

### 2.8 让 AI 写 ADB 脚本：提示词与审查清单

提示词里把「必须」和「禁止」写死，AI 会少犯很多错：

```text
用 Python 标准库写一个 ADB 操作模块：
1) 每个设备命令都显式传 serial（参数化，不硬编码），并设置 subprocess.run(timeout=...)；
2) 禁止 shell=True、禁止字符串拼接命令，参数用 list；
3) 提供 forward 上下文管理器，异常路径也要 remove；
4) exec-out 返回 bytes，不做文本解码；
5) 错误分类：无设备、多设备、未授权、超时、远端权限、端口占用；
6) 不假设设备有 logcat/pm/am，先检测再调用；
7) 不硬编码序列号、IP、端口、内部路径，示例用 <serial>、192.0.2.10、/data/local/tmp、tcp:<port>；
8) 日志对序列号等敏感信息脱敏；只用标准库，代码可编译并附最小用法。
```

拿到代码后按清单审查，任何一条不满足都先改再跑：

- [ ] 每条设备命令都有 `-s <serial>`，没有「只有一台就默认」的假设；
- [ ] 每次 `subprocess.run` 都有 `timeout`，超时有处理；
- [ ] 没有 `shell=True`，没有 `f"adb shell {cmd}"` 这类拼接；没有硬编码序列号、IP、端口、内部路径；
- [ ] `forward`、常驻进程、临时文件在异常路径也清理；
- [ ] 不假设 `logcat`/`pm`/`am`/`input`/`tcpip` 存在（仅 Android 才有），先探测；成败看返回码/`get-state`，不依赖本地化文本；
- [ ] 无设备/多设备/未授权时给出可操作错误，而非笼统 `RuntimeError`；
- [ ] 二进制走 bytes、大文件用 push/pull 并校验；
- [ ] Windows 下路径/编码/窗口有考虑，日志中序列号已脱敏。

AI 最常犯的五类错：把命令拼成一个大字符串、忘记超时和清理、`Popen` 起完不读管道也不停进程、把 `exec-out` 当文本、固定写死端口和路径。

### 2.9 安全：脚本和日志都要能公开

- 示例一律用 `<serial>`、`192.0.2.10`、`tcp:<port>`、`/data/local/tmp`、`helper`；真实序列号、IP/MAC、内部路径、客户信息不写入代码和仓库。
- 运行日志落盘前脱敏：序列号替换为占位或只留可区分片段，IP 用占位；原始日志不进 git；不提交 `~/.android/adbkey`、真实设备截图；共享台架用完清理 forward、临时文件和 helper；网络 ADB 只在隔离实验室用，脚本默认走 USB。

## 3. 测试场景

- **场景 1｜启动时枚举并选择设备**：`list_devices()` 0 台报「未发现设备，检查 USB/授权」并退出；1 台自动选用并打印脱敏标识；多台报错列出可选设备，要求传 `--serial` 或设 `ANDROID_SERIAL`。判据：三种情况都不进入业务步骤，错误信息可直接行动。
- **场景 2｜push/pull 往返与完整性**：push 小文本到 `/data/local/tmp` → `ls -l` 确认 → pull 到本地临时目录 → 比对大小与内容 → 删临时文件。判据：检查返回码；拉回不完整能重试或报错；不残留临时文件。
- **场景 3｜forward 生命周期（含异常与并发）**：`with adb_forward(...)` 建立转发并访问端口 → `with` 内主动抛异常 → 检查 `adb forward --list` 无该条目 → 两个测试用不同本地端口并发，确认互不干扰。判据：异常退出无残留；只删自己的条目。
- **场景 4｜启动 helper、收集日志、停止并拉结果**：push → chmod → `Popen` 启动并读日志 → 带超时等 helper 就绪（日志关键字/端口探测）→ 发请求、等结果写完 → 停止并确认退出 → pull 结果 → 清理设备端临时文件和 forward。判据：未就绪时超时失败；无孤儿进程；结果完整可重复。
- **场景 5｜无设备 CI 跑单元测试**：mock `subprocess.run` 覆盖空列表/单设备/多设备/未授权/超时/forward 失败 → `python -m unittest`。判据：全过；数据无真实序列号/IP/日志；CI 不依赖 platform-tools 存在。

## 4. 速查表

| 需求 | 写法 | 注意 |
|---|---|---|
| 统一调用 | `subprocess.run([ADB, "-s", serial, *args], timeout=...)` | 不拼字符串、不用 `shell=True` |
| 看状态 | `adb -s <serial> get-state` | 比解析多行文本稳 |
| 枚举 | `adb devices` + 跳过表头 | 空/多设备交给调用方决策 |
| 建立转发 | `adb -s <serial> forward tcp:<local> tcp:<remote>` | 检查返回码 |
| 动态端口 | `forward tcp:0 tcp:<remote>` | 解析 adb 输出的实际端口 |
| 删除转发 | `adb -s <serial> forward --remove tcp:<local>` | 别用 `--remove-all` |
| 常驻进程 | `Popen([ADB, "-s", serial, "shell", remote])` | 持续读管道 + 显式停止 |
| 二进制 | `capture_output=True` 且不设 `text=True` | 用 `Path.write_bytes` 落盘 |
| 拉文件 | `adb -s <serial> pull <path> <local>` | 校验大小/哈希，非 0 即失败 |
| 日志脱敏 | 序列号/IP/路径替换为占位 | 落盘前处理 |

## 5. 坑与注意

- **超时只结束本地 adb client**：设备上被拉起的命令可能还在跑；超时后要有设备端清理或重连动作。
- **`adb shell` 远端返回码不可全信**：旧设备可能恒为 0，关键结果让远端写标记文件再检查。
- **`Popen` 的管道必须有人读**：不读 stdout，缓冲区满后 helper 会卡住；用线程消费或重定向到文件。
- **`text=True` 不能用于二进制**：截图/压缩包/抓包会损坏；`exec-out` 保持 bytes。
- **forward 残留与端口写死是平台最常见故障**：异常退出、进程被杀都会留；启动时先 `forward --list` 看自己的条目，端口用 `tcp:0` 或由调用方分配。
- **Windows 环境差异**：GUI 服务 PATH 可能没有 adb、控制台窗口会闪、控制台编码不等于协议编码；全路径 + UTF-8 显式编码更稳。
- **`shell=True` 是注入与转义问题的源头**：参数拼接会让带空格路径直接坏掉，一律 list。
- **多设备是常态**：脚本第一段逻辑就该是「选设备」，不是最后报错才想起来。
- **重试要有边界**：只对 `offline`/`closed` 这类瞬时错误重连重试一次，权限/不存在/端口占用重试没意义。

## 6. 自测题（5 题，附简短答案）

1. **为什么 ADB 脚本必须传 `-s <serial>`，即使当前只有一台设备？** 因为「只有一台」是运行时假设：设备会掉线重连、同机其他测试会插设备、CI 与本地环境不同；显式 serial 让行为可预测，多设备时也能清晰报错。
2. **`subprocess.run(..., timeout=...)` 超时后，设备上的命令一定停了吗？** 不一定。超时结束的是本机 adb client，设备端进程可能继续跑；需要设备端 pid/pkill 或重连确认。
3. **`exec-out` 读截图为什么不能加 `text=True`？** 会按文本解码二进制数据导致损坏；应保持 bytes，用 `Path.write_bytes` 落盘。
4. **forward 上下文管理器的 `finally` 中，删除失败为什么不能直接抛？** 会掩盖业务异常；记录日志并继续，必要时在整体收尾阶段再校验 `forward --list`。
5. **审查 AI 生成的 ADB 脚本，优先检查哪三点？** 是否有 serial 参数、是否有 timeout、是否在异常路径清理 forward/进程/临时文件；这三点决定会不会连错设备、卡死或互相干扰。
