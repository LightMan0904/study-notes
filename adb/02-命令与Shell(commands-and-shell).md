# ADB 常用命令与 shell 实战

> 更新：2026-12-08 ｜ 标签：ADB, adb shell, exec-out, 退出码, 嵌入式 Linux, TBOX, 命令速查 ｜ 适用：Windows + platform-tools；设备为嵌入式 Linux（Android 专属处单独标注）

## 1. 这一篇讲什么

- 读者背景：PC 自动化测试平台用 ADB 推送设备端 helper、保持 shell、做端口转发、拉回结果；日常也在 TBOX、记录仪类设备上手动敲命令排查。
- 目标：会选命令；在 Windows 上把引号、重定向、退出码处理对；分清「仅 Android」和「嵌入式 Linux」两套命令；能把 TBOX 巡检固化成可复用的命令模板。
- 约定：`<serial>`、`192.0.2.10`、`/data/local/tmp`、`helper` 都是占位；本机 shell 区分 PowerShell 与 CMD，设备端可能是 BusyBox 或 toybox。
- 配套：[01-ADB架构与配置(adb-architecture-and-setup).md](<01-ADB架构与配置(adb-architecture-and-setup).md>) 讲连接；03 讲文件、日志与证据；04 讲端口转发与自动化；05 讲排障；06 讲脚本封装。

## 2. 核心内容

### 2.1 选设备与等待就绪

```powershell
adb devices -l
adb -s <serial> get-state
adb -s <serial> wait-for-device
adb -s <serial> shell "echo ready"
```

- `adb devices -l`：先确认 serial 和状态，多设备台架上这是所有命令的前置动作。
- `adb -s <serial>`：脚本里一律显式指定；没有 `-s` 且只有一台设备时 adb 会自动选，但台架上不可依赖。
- `adb -s <serial> get-state`：只回 `device` / `offline` / `unknown`，适合做脚本里的快速判断。
- `adb -s <serial> wait-for-device`：阻塞到状态变为 `device` 才返回；设备不在线时会一直等，自动化必须自己加超时（见 06）。
- `wait-for-device` 不等于系统启动完成：仅 Android 可以再等 `getprop sys.boot_completed`；嵌入式设备用业务探针（`ps | grep helper`、`ss -lntp`、某个文件出现）判断就绪，别只看 adb 状态。

### 2.2 交互 shell 与单条命令

`adb -s <serial> shell` 进入交互会话，适合手工排障；自动化用「单条命令」更稳，状态、缓冲和超时都可控。

```powershell
adb -s <serial> shell                                          # 交互，exit 或 Ctrl+D 退出
adb -s <serial> shell "ls -l /data/local/tmp"                  # 单条命令
adb -s <serial> shell "ps -ef | grep helper"                   # 管道要在引号里
adb -s <serial> shell "df -h > /data/local/tmp/df.txt"         # 重定向到设备端文件
adb -s <serial> shell "df -h" > .\df.txt                       # 重定向到本机文件
```

- 引号要过三层：本机 shell → adb → 设备端 shell。PowerShell 推荐用单引号包整条远程命令（内部再用双引号），这样 `$?`、`$PATH` 不会被本机展开；CMD 里用双引号，注意 `%VAR%` 会被本机展开。
- 需要嵌套时用 `adb -s <serial> shell "sh -c 'echo hello'"` 这种形式；嵌套超过两层就把命令写进设备端脚本，push 上去执行（见 03）。
- 本地重定向和远程重定向别混：`shell "cmd > /data/local/tmp/x"` 是设备端写文件，`shell "cmd" > x` 才是本机写文件。

### 2.3 exec-out：拿原始二进制

- `adb -s <serial> exec-out <cmd>` 不分配 PTY、按原始字节输出，适合截图、压缩包、二进制读取；`adb shell` 以文本/交互为主，二进制容易在换行处理时被改坏。
- Windows PowerShell 的 `>` 会按文本重新编码（5.1 默认 UTF-16LE，7 默认 UTF-8），二进制会被写坏；要用 `cmd /c` 让 cmd 做原生重定向，或者让设备先写文件再 `adb pull`（见 03）。

```powershell
cmd /c "adb -s <serial> exec-out cat /data/local/tmp/blob.bin > blob.bin"
adb -s <serial> shell "cat /data/local/tmp/blob.bin > /data/local/tmp/out.bin"
```

- 校验结果：看文件大小是否非 0、开头字节是否符合格式（例如 PNG 以 `89 50 4E 47` 开头）；空文件或明显偏小先查命令是否真的执行了。
- 旧版本 adb 没有 `exec-out` 时，用「设备端写文件 + `adb pull`」或 `base64` 转文本，不要用 `adb shell` 直接重定向二进制。
- 二进制流里不要混 `echo RC=$?`，否则标记会写进数据；需要退出码就另外执行一条探测命令。

### 2.4 退出码与结果判定

**不要只看 adb 进程的返回码。** 不同 platform-tools、adbd、设备组合下，远程命令失败时本地 adb 仍可能返回 0；反过来，本机 adb 报错（设备离线、无设备）和远程命令失败也是两回事。

```powershell
adb -s <serial> shell 'test -x /data/local/tmp/helper && echo HELPER_OK || echo HELPER_MISSING'
adb -s <serial> shell 'ls /data/local/tmp/helper >/dev/null 2>&1; echo RC=$?'
```

- PowerShell 的 `$LASTEXITCODE` 只代表 adb 进程；`$?` 是上一条命令成功与否，不是远程退出码。在单引号里把 `$?` 交给设备 shell 展开，读输出里的 `RC=` 才可靠。
- CMD 里同理，`%ERRORLEVEL%` 是 adb 的退出码；远程状态用输出标记判断。
- 常见本机错误：`adb: no devices/emulators found`、`adb: device offline`；常见远程失败：`sh: <cmd>: not found`（通常 127）、权限拒绝。两类错误分开记，别都写成「adb 报错」。
- 管道会改变 `$?`：`cmd | grep xxx` 的退出码是最后一个命令的，判断原命令结果时拆开执行或加显式标记。
- 自动化里优先解析输出中的 `RC=0` / `HELPER_OK` 这类标记，再结合超时；这是跨版本最稳的写法。

### 2.5 root、unroot、remount、reboot（仅测试设备）

- `adb -s <serial> root`：让 adbd 以 root 重启。仅 Android 的 userdebug/eng 版本或厂商开放时可用；正式版会报 `adbd cannot run as root in production builds`。嵌入式 Linux 的 adbd 往往本来就是 root（`adb -s <serial> shell id` 验证），`adb root` 可能不支持，不必强求。
- `adb -s <serial> unroot`：恢复非 root 的 adbd，仅 Android/支持时可用；做完 root 操作应还原。
- `adb -s <serial> remount`：仅 Android 调试版，在已 root 前提下把 `/system` 等分区重挂为可写；会改动系统分区，可能导致校验失败或 OTA 异常。测试后重启通常恢复只读，不要长期保持 rw。
- 嵌入式 Linux：`remount` 不是标准操作，根是否只读看 `/proc/mounts`；确需临时可写时按设备文档操作，测试后重启或重挂回 `ro`，不要把 remount 当常规步骤。
- `adb -s <serial> reboot`、`adb reboot bootloader`、`adb reboot recovery`：后两个仅 Android；重启前确认有串口/人工恢复手段，设备可能起不来，日志也会丢。
- 还原清单：删除推送的临时文件（如 `/data/local/tmp/helper`）、`adb -s <serial> unroot`、重启恢复只读、记录改过什么。生产或客户设备不做 root、remount、reboot。

### 2.6 Android 与嵌入式 Linux 命令对照

| 目的 | 仅 Android | 嵌入式 Linux |
|---|---|---|
| 系统版本 | `getprop ro.build.version.release` | `uname -a`；`cat /etc/os-release` |
| 进程 | `ps -A`；`dumpsys` | `ps` / `ps -ef`（BusyBox）；`top -b -n 1`；`pgrep`（若有） |
| 应用/包 | `pm list packages`；`pm path <pkg>` | 无统一包管理：查 `/usr/bin`、`/opt`、启动脚本 |
| 启动界面 | `am start -n <pkg>/<activity>` | 无统一命令：服务、启动脚本或厂商工具 |
| 模拟输入 | `input tap` / `input text` / `input keyevent` | 一般没有；屏类设备用厂商 helper 或串口 |
| 日志 | `logcat` | `dmesg`；`/var/log/`；`journalctl -u <svc>`（systemd） |
| 设置 | `settings get` / `settings put` | 改配置文件（先备份），再重载服务 |
| 截图 | `screencap -p` | 无统一命令，依赖厂商方案 |
| 存储/挂载 | `df`；`mount` | `df -h`；`mount`；`/proc/mounts` |

- 表中「仅 Android」的命令在嵌入式设备上通常不存在，脚本里不要写死；上设备先用 `command -v getprop` 之类确认真假。
- Android 用 toybox，嵌入式多是 BusyBox，同名命令的参数可能不同；不确定时看 `cmd --help` 或 `busybox cmd --help`。
- 有些设备用 Android 的 adbd 但系统不是 Android：`shell` 可用，Android 服务不可用；反过来，Android 上也有 `/data/local/tmp`，不要仅凭路径判断系统类型。

### 2.7 shell 非交互环境：PATH、变量与目录

- `adb shell "cmd"` 是非登录、非交互 shell：不读 `.bashrc` / `.profile`，PATH 可能比串口登录环境短，`LD_LIBRARY_PATH`、`HOME`、`TERM` 等变量也可能没有。
- 每次 `adb shell` 都是独立会话：上一条命令里的 `cd`、`export` 不会保留到下一条。
- 先诊断环境，再改命令：

```powershell
adb -s <serial> shell 'echo shell=$0; pwd; echo PATH=$PATH'
adb -s <serial> shell 'command -v helper; ls -l /data/local/tmp/helper'
```

- 处理方式：用绝对路径 `/data/local/tmp/helper`；要在某目录执行就写成 `cd /data/app && ./run.sh`；需要环境变量就显式 `export PATH=/data/local/tmp:$PATH; helper`，或用设备端脚本统一设置后执行。
- `/data/local/tmp` 在 Android 上通常可执行；嵌入式设备可能把可写分区挂成 `noexec`，执行前看 `mount`，必要时用解释器运行（`sh /data/local/tmp/run.sh`）或按设备文档换目录。
- 长驻进程：`nohup /data/local/tmp/helper >/data/local/tmp/helper.log 2>&1 &` 之后 adb shell 会退出，进程能否活着取决于设备和 adbd 行为；启动后必须 `ps` 确认，不要假设 `&` 一定常驻。常驻 shell 与服务化方案见 04。

### 2.8 TBOX 场景：巡检命令组合

```powershell
adb -s <serial> shell 'uname -a; cat /etc/os-release 2>/dev/null'
adb -s <serial> shell 'ps -ef | grep -i helper | grep -v grep'
adb -s <serial> shell 'df -h; du -sh /data/* 2>/dev/null'
adb -s <serial> shell 'grep " / " /proc/mounts'
adb -s <serial> shell 'ss -lntp 2>/dev/null || netstat -lntp 2>/dev/null'
```

- 版本：`uname -a` 看内核与架构，`/etc/os-release` 看发行版；应用版本另查程序文件或版本文件。
- 进程：`ps -ef | grep` 注意排除 grep 自己；BusyBox 可能没有 `pgrep`，用 `ps` 过滤。
- 存储：`df -h` 看容量，`du -sh /data/*` 找大目录；根只读看 `/proc/mounts` 里 ` / ` 的 `ro`/`rw`。
- 服务：systemd 环境用 `systemctl status <svc> --no-pager`、`journalctl -u <svc> -n 50 --no-pager`；BusyBox 环境查 `/etc/init.d/` 和进程。
- 保存输出：本机 `> .\out.txt`，或设备端写 `/data/local/tmp/out.txt` 再 pull（见 03）；同时加 `echo RC=$?` 记录结果。

## 3. 测试场景

**场景 1：TBOX 一次巡检（版本 / 进程 / 存储 / 只读根 / 端口）**

```powershell
adb -s <serial> shell 'uname -a; cat /etc/os-release 2>/dev/null'
adb -s <serial> shell 'ps -ef | grep -i helper | grep -v grep'
adb -s <serial> shell 'df -h | tail -n 5; grep " / " /proc/mounts'
adb -s <serial> shell 'ss -lntp 2>/dev/null || netstat -lntp 2>/dev/null'
```

判断：根是 `ro` 就只往 `/data`、`/tmp` 写；`df` 接近满会导致升级/日志失败；进程不在再看日志和启动脚本；端口没监听先查配置和 service 状态。把每条输出存成一份文本，作为现场证据。

**场景 2：执行一条命令并可靠拿到输出与退出码**

```powershell
# PowerShell：单引号保住 $?，由设备 shell 展开
adb -s <serial> shell 'test -x /data/local/tmp/helper; echo RC=$?'
```

- 正确做法是远程侧 `echo RC=$?`，本机解析 `RC=0`；PowerShell 的 `$LASTEXITCODE` 只说明 adb 进程，不说明远程命令。
- 在 CMD 里 `$?` 不会被本机展开，可以写成 `adb -s <serial> shell "command -v helper; echo RC=$?"`；但要小心 `%VAR%` 会被 CMD 先展开，别把本机变量名写进远程命令。
- 输出同时保存到本机文件，便于复盘；失败时先确认是「环境不存在」「权限不足」还是「命令本身报错」。

**场景 3：推送 helper、用绝对路径启动、确认在跑**

```powershell
adb -s <serial> push .\helper /data/local/tmp/helper      # 推送细节见 03
adb -s <serial> shell 'chmod 755 /data/local/tmp/helper; ls -l /data/local/tmp/helper'
adb -s <serial> shell '/data/local/tmp/helper --version; echo RC=$?'
adb -s <serial> shell 'nohup /data/local/tmp/helper >/data/local/tmp/helper.log 2>&1 &'
adb -s <serial> shell 'ps -ef | grep helper | grep -v grep'
```

- 用绝对路径，原因见 2.7 的 PATH 差异；启动后必须用 `ps` 或日志确认，不要假设后台进程活着。
- 嵌入式设备若 `/data` 是 `noexec`，helper 会报权限错误或 `Permission denied`，先看 `mount`，再换可执行目录或改用脚本解释执行。

**场景 4：取回二进制结果（截图/压缩包）**

```powershell
cmd /c "adb -s <serial> exec-out cat /data/local/tmp/result.bin > result.bin"
cmd /c "adb -s <serial> exec-out screencap -p > screen.png"   # 仅 Android
```

- 检查文件大小和文件头；PowerShell 直接 `>` 可能把二进制变成文本编码，必须用 `cmd /c` 或设备端写文件后 `pull`。
- Android 专属截图用 `screencap -p`；嵌入式设备没有统一截图命令，按厂商方案处理，不要硬套 Android 命令。

**场景 5：root/remount 临时改一次并还原（仅测试设备）**

```powershell
adb -s <serial> shell id                                  # 看当前是否 root
adb -s <serial> root                                      # 仅 Android/支持时
adb -s <serial> remount                                   # 仅 Android 调试版，会改系统分区
adb -s <serial> shell 'mount | grep system'                # 确认挂载状态
adb -s <serial> unroot
adb -s <serial> reboot
```

- 先确认是测试设备、有恢复手段；生产设备不做。改完记录改了什么，重启后确认分区恢复只读、临时文件已清理。
- 能用 `/data/local/tmp` 解决就不要动系统分区；remount 是最后手段。

## 4. 速查表

| 目的 | 命令 | 说明 |
|---|---|---|
| 看设备 | `adb devices -l` | serial、state、transport_id |
| 选设备 | `adb -s <serial> ...` | 脚本一律显式 |
| 设备状态 | `adb -s <serial> get-state` | device / offline / unknown |
| 等就绪 | `adb -s <serial> wait-for-device` | 只等到 device 状态 |
| 交互 shell | `adb -s <serial> shell` | 手工排障 |
| 单条命令 | `adb -s <serial> shell "cmd"` | 管道/重定向加引号 |
| 原始输出 | `adb -s <serial> exec-out cmd` | 二进制/截图 |
| 远程退出码 | `adb -s <serial> shell 'cmd; echo RC=$?'` | 解析输出标记 |
| 本机保存输出 | `adb -s <serial> shell "cmd" > .\out.txt` | 文本用；二进制用 `cmd /c` |
| 看环境 | `adb -s <serial> shell 'echo $PATH; pwd'` | 非交互环境 |
| 提权 | `adb -s <serial> root` / `unroot` | 仅 Android/测试设备 |
| 改只读分区 | `adb -s <serial> remount` | 仅 Android 调试版，高风险 |
| 重启 | `adb -s <serial> reboot` | 测试设备，留恢复手段 |
| Android 信息 | `getprop`、`pm list packages`、`am start` | 仅 Android |
| Android 日志 | `logcat` | 仅 Android |
| Linux 日志 | `dmesg`、`/var/log/`、`journalctl` | 嵌入式 Linux |
| 只读根 | `grep " / " /proc/mounts` | 看 ro/rw |

## 5. 坑与注意

- 多设备不带 `-s`：命令会发到「当前唯一」的设备，台架一变就发错，重启、推送 helper 这类操作尤其危险。
- 引号被本机 shell 吃掉：PowerShell 双引号里的 `$?`、`$PATH` 会先展开，CMD 里双引号中的 `%VAR%` 会先展开；用 PowerShell 单引号，或先 `echo` 看一眼最终命令。
- 本地/远程重定向搞混：`shell "cmd > file"` 写设备端，`shell "cmd" > file` 写本机；二进制必须用 `cmd /c` 或 `exec-out` + 设备端落盘 + `pull`。
- 只看 adb 返回码：远程失败可能仍返回 0，也可能被管道/包装 shell 吞掉；用 `RC=` 标记判断。
- `adb shell` 不读 `.bashrc`：PATH、环境变量和串口登录不同，统一用绝对路径或显式 `export`。
- Windows 路径与反斜杠：本机路径可以写 `.\helper`，设备端路径必须用 `/`，别写成 `\data\local\tmp`；在 Windows 编辑的脚本 push 到设备可能带 CRLF，`sh` 会报 `not found` 或语法错误，保存成 LF 再试。
- Android 与 Linux 命令混用：`getprop`、`pm`、`am`、`input`、`logcat` 仅 Android；嵌入式设备上先 `command -v` 确认。
- root/remount 不可逆风险：只在测试设备做，先确认恢复手段；生产设备用 `/data/local/tmp` 代替改系统分区。
- 后台进程不一定常驻：`&` 之后 adb shell 退出，进程可能被回收；用 nohup/setsid 并 `ps` 验证，长期常驻见 04。
- 设备端工具可能缺失：BusyBox 未必有 `ss`、`pgrep`、`journalctl`、`findmnt`，准备好 `netstat`、`ps`、`/proc/mounts` 等替代。

## 6. 自测题（5 题）

1. `adb shell` 和 `adb exec-out` 有什么区别？答：`shell` 可分配 PTY、以文本交互为主；`exec-out` 不分配 PTY、输出原始字节，适合截图、压缩包和二进制读取。
2. 为什么不能只看 adb 进程返回码判断远程命令成败？答：不同版本/设备下远程失败可能仍返回 0，还可能被管道或包装 shell 吞掉；应在设备端输出 `RC=$?` 或成功/失败标记再解析。
3. 为什么 `adb shell "export PATH=...; helper"` 下一条命令又找不到 helper？答：每次 `adb shell` 是独立会话，`export` 只对当前进程有效；要每条命令显式设置或写进设备端脚本。
4. PowerShell 里 `adb shell 'echo $?'` 的 `$?` 由谁展开？答：单引号阻止 PowerShell 展开，字符串原样传给设备 shell，由远程 shell 展开；双引号会被 PowerShell 先展开成本机的布尔值。
5. Windows 上 `adb exec-out ... > file` 为什么可能得到坏文件？答：PowerShell 的 `>` 按文本编码重写字节；用 `cmd /c` 做原生重定向，或设备端写文件后 `adb pull`。
