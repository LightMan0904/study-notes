# ADB 文件传输、日志抓取与证据采集

> 更新：2026-12-08 ｜ 标签：ADB, push/pull, 日志, 截图, 证据包, sha256 ｜ 适用：Windows + platform-tools；设备为嵌入式 Linux（Android 专属处单独标注）

## 1. 这一篇讲什么

- 读者：在 TBOX / 记录仪类嵌入式 Linux 设备上「偶尔用一下 ADB」的测试工程师；以及维护屏类产品 PC 自动化平台、需要推 helper、拉结果和证据的人。
- 目标：把文件传输、日志抓取、截图/录屏、证据打包做对——路径和权限不踩空，日志有时间范围，证据包可复核、可外发。
- 边界：只讲「从 PC 经 ADB 放东西 / 拿东西」；端口转发、常驻进程与自动化链路见 04，连接与 shell 基础见 01/02。
- 约定：命令一律写全 `adb -s <serial>`；设备路径用 `/data/local/tmp`、`/tmp`、`/var/log` 等通用目录；IP 用文档保留地址 `192.0.2.10`；不贴真实设备日志。要当证据的文件先想好校验方式再传，要外发的材料先脱敏再打包。

## 2. 核心内容

### 2.1 push / pull：文件与目录

- **作用**：在 PC 与设备之间传文件，走 ADB 自己的 sync 协议，不要求设备有 sshd/scp。屏类平台推 helper、TBOX 取日志都靠它。
- **常用写法**：

```powershell
# 推文件：远端父目录必须已存在
adb -s <serial> push .\helper /data/local/tmp/helper
# 推目录：先建远端目标目录更稳
adb -s <serial> shell "mkdir -p /data/local/tmp/cases"
adb -s <serial> push .\cases\ /data/local/tmp/cases/
# 拉文件 / 目录：本地目标用本次新建的空目录
adb -s <serial> pull /data/local/tmp/result.json .\out\
adb -s <serial> pull /var/log .\evidence\case-01\var-log\
```

- **路径规则**：设备侧一律用绝对路径（`adb shell` 的默认工作目录可能是 `/` 或 `/home/root`，相对路径会落到意外位置）；PC 侧用 `.\` 开头，有空格要加引号；目录传输的落点与「本地/远端目标是否已存在」有关，不同 platform-tools 版本在尾斜杠上行为不完全一致——**不要凭记忆**，传完 `ls -l`/`find` 对数。
- **权限**：push 上去的文件通常是 `0644`、属主为 shell 用户，**可执行位不会保留**，要运行必须 `chmod +x`；pull 只保证内容，不保证本地属性符合预期。
- **覆盖**：push/pull 默认**静默覆盖**同名文件，没有 `--force`、不会询问；重要文件先备份，覆盖后用大小 + 哈希确认。
- **成败判断**：看退出码，也看输出里的 `1 file pushed` / `error: ...`；中断会留半截文件，adb 不清理、不续传（见 2.3）。
- **测试场景**：推一个小文本再 `cat` 回来确认往返；推目录后 `find /data/local/tmp/cases -type f | wc -l` 与本地文件数对比。
- **坑**：远端父目录不存在报 `No such file or directory`；不可写报 `Permission denied`；拉目录到已存在的本地同名目录，容易嵌套成 `out\result\result\...`。

### 2.2 /data/local/tmp、/tmp、/var/log 的差别

三个目录都常被当「临时目录」，但生命周期和权限不同，选错会把结果弄丢。

| 目录 | 典型用途 | 权限/属主 | 重启后 | 注意 |
|---|---|---|---|---|
| `/data/local/tmp` | 放 helper、配置、结果；屏类平台常用临时目录 | shell 用户可写 | 一般保留 | Android 上一定存在；嵌入式 Linux 多数也有；容量受 `/data` 限制 |
| `/tmp` | 临时解包、中间文件、启动脚本 | 通常全局可写 | 常见为 tmpfs，**重启即丢** | 可能被定时清理；大文件会吃内存 |
| `/var/log` | 系统/应用日志 | 多为 root 属主，普通用户可读不可写 | 视挂载方式，可能丢 | 可能被轮转、压缩、清空；写日志要 root |

- **作用**：选目录 = 选「结果能活多久」。要跨重启保留的 helper/结果放 `/data/local/tmp`；只用于本次的中间文件放 `/tmp`；日志只读，不要往里写。
- **先探测再决定**：

```powershell
adb -s <serial> shell "id; df -h /data/local/tmp /tmp /var/log 2>/dev/null"
adb -s <serial> shell "ls -ld /data/local/tmp /tmp /var/log 2>/dev/null; mount | grep -E ' /(data|tmp|var) '"
adb -s <serial> shell "touch /data/local/tmp/.probe && rm /data/local/tmp/.probe"
```

- **测试场景**：屏类平台启动前确认 `/data/local/tmp` 剩余空间够放结果；TBOX 取日志前确认 `/var/log` 是持久分区还是 tmpfs。
- **坑**：`/tmp` 重启丢数据；根文件系统只读时 `/var/log` 写不进去；`/data` 快满时 push 大文件会失败，报错不一定直观。

### 2.3 大文件、失败与「ADB 没有可靠断点续传」

- **结论**：adb 的 push/pull 不是 rsync，**没有可靠的断点续传**；中断后要么整文件重传，要么接受半截文件（通常不能用）。失败后的正确动作是「删残文件 → 重传整个文件 → 校验」。
- **传输前**：确认设备与 PC 剩余空间；USB 直连、不经过劣质 hub；避免边充电边传大包导致掉线。
- **校验两侧**：

```powershell
# PC 侧
Get-FileHash .\helper -Algorithm SHA256
# 设备侧（BusyBox 一般有 sha256sum；没有就退 md5sum / cksum）
adb -s <serial> shell "sha256sum /data/local/tmp/helper"
adb -s <serial> shell "wc -c /data/local/tmp/helper"
```

- **比对**：哈希一致才算传输成功；只比大小不够（截断文件也可能大小相近）。md5/cksum 只证明传输一致性，不能当安全校验。
- **重传流程**：`adb -s <serial> shell "rm -f /data/local/tmp/helper"` → 重新 push → 重新算哈希；反复损坏就换线/换口，排除 USB 和存储问题。
- **测试场景**：推 100 MB 以上的包时中途拔线，观察平台是否把半截文件当成功；重跑后哈希是否一致。
- **坑**：`adb push` 没有内置超时，卡住只能 Ctrl+C；网络 ADB 传大文件比 USB 慢且更易断，GB 级文件优先 USB。

### 2.4 仅 Android：install / uninstall / pm / bugreport

- **提醒**：以下命令只在 Android 上有意义。嵌入式 Linux 上大概率没有 `pm`、`logcat`、`bugreport`，先 `adb -s <serial> shell which pm logcat bugreport` 确认。
- **install**（仅 Android）：`adb -s <serial> install -r .\app.apk`；`-r` 覆盖安装、`-d` 允许降级、`-g` 授予运行时权限、`-t` 允许 testOnly 包。失败打 `INSTALL_FAILED_*` 错误码，先把错误码抄进记录。
- **uninstall**（仅 Android）：`adb -s <serial> uninstall <package>`；`-k` 保留数据。卸载会丢数据，测试前确认。
- **pm**（仅 Android）：`adb -s <serial> shell pm list packages -3`、`pm path <package>`、`dumpsys package <package>`；`pm clear <package>` 清应用数据，属破坏性操作。
- **bugreport**（仅 Android）：`adb -s <serial> bugreport .\bugreport.zip`。打包 logcat、dumpsys、系统状态等，**耗时数分钟且文件很大**，要设长超时；老设备可能只有 `adb shell bugreport`。压缩包含账号、IP、路径等敏感信息，**外发前必须脱敏**。
- **测试场景与坑**：升级失败保留安装错误码；`pm path` 确认实际安装位置；设备空间不足时 install/bugreport 会失败；Linux 上执行这些命令只会得到 `not found`，不要据此判断「ADB 坏了」。

### 2.5 抓日志：Android logcat（仅 Android）

- **作用**：logcat 是 Android 的环形缓冲日志，按 tag/level/pid 过滤，是 UI 类问题最直接的证据来源。
- **四个关键选项**：`-v time` 每行带 `MM-DD HH:MM:SS.mmm`（**没有年份、没有时区**，跨年/跨时区要额外记录）；`-d` 打印完当前缓冲就退出；`-c` 清空缓冲（**不可恢复**，复现前清、复现后抓）；`-s TAG[:LEVEL]` 只留指定 tag（`-s` 会把默认级别调到 silent，后面的 tag 要带级别，如 `MyApp:V`）。
- **示例**：

```powershell
# 复现前清缓冲，复现后整段抓取
adb -s <serial> logcat -c
adb -s <serial> logcat -v time -d > .\logcat-all.txt
# 只抓业务 tag / 崩溃缓冲
adb -s <serial> logcat -v time -s MyApp:V MyService:D -d > .\logcat-app.txt
adb -s <serial> logcat -b crash -v time -d > .\logcat-crash.txt
# 按 pid 过滤（较新系统支持 --pid；旧设备先 pidof/ps 查 pid）
adb -s <serial> shell "pidof myapp"
adb -s <serial> logcat -v time --pid=<pid> -d > .\logcat-pid.txt
```

- **保存到 PC 的编码问题**：PowerShell 5.1 的 `>` 会把原生命令输出按文本重编码（常见 UTF-16LE），别的工具打开是乱码；稳定做法是 `cmd /c "adb ... > log.txt"` 或 `... | Out-File -Encoding utf8 log.txt`，更稳的是先存设备再 pull。
- **测试场景与坑**：复现「偶发黑屏」——先 `-c`，操作 30 秒，`-b all -d` 抓全量，再按 `ActivityManager`/`DisplayManager` 过滤；应用重启后 pid 会变；logcat 重启后丢、缓冲满会覆盖最早的日志，`-c` 清掉就没了。

### 2.6 抓日志：嵌入式 Linux（dmesg / messages / journalctl / 应用日志）

- **dmesg**：内核环形缓冲，看驱动、USB、存储、watchdog、panic。默认是**内核启动以来的单调时间戳**（秒），`-T` 转人类可读时间（部分 BusyBox 不支持）；**重启后只剩本次启动的日志**；读取可能受 `kernel.dmesg_restrict` 限制，必要时用 root（仅测试设备）。
- **`/var/log/messages`、`/var/log/syslog`**：由 syslog 服务写，路径随发行版/裁剪程度变化。先 `ls -l /var/log` 找实际文件；可能被 `logrotate` 轮转成 `messages.1`、`messages-<date>.gz`，**拉整个目录**比只拉当前文件可靠。
- **journalctl / logread**：journalctl 仅 systemd 系统有（`-u <unit> --no-pager`、`--since`、`-b`、`-k`，嵌入式常没有，先 `which journalctl`）；BusyBox 设备常用 `logread` 读内存环（`logread -f` 跟随，重启丢）。
- **应用日志**：位置看应用配置，常见 `/data/log/`、`/var/log/<app>/`；先 `find /var/log /data/log -maxdepth 2 -type f -name "*.log*"` 定位，再看大小和修改时间。
- **回传**：

```powershell
adb -s <serial> shell "date; date -u; uname -a; cat /etc/os-release 2>/dev/null"
adb -s <serial> pull /var/log .\evidence\case-01\var-log\
adb -s <serial> pull /data/log .\evidence\case-01\app-log\
```

- **测试场景与坑**：TBOX 升级后拉一轮日志，对比升级前后 `uname -a` 与日志时间戳是否连续；`dmesg -c` 会清空缓冲，除非明确要「清空后再复现」，否则别用；日志被写时仍可读/拉；设备时钟可能和 PC 不同，见 2.8。

### 2.7 截图与录屏

- **仅 Android（UI 截图/录屏）**：`screencap` 截 PNG，`screenrecord` 录 MP4；**先存设备再 pull** 是最稳的二进制回传方式：

```powershell
adb -s <serial> shell screencap -p /data/local/tmp/shot-01.png
adb -s <serial> pull /data/local/tmp/shot-01.png .\evidence\case-01\

adb -s <serial> shell screenrecord --time-limit 20 --bit-rate 4000000 /data/local/tmp/case-01.mp4
adb -s <serial> pull /data/local/tmp/case-01.mp4 .\evidence\case-01\
```

- **`exec-out` 直出（仅 Android）**：`adb -s <serial> exec-out screencap -p > shot.png` 省一步，但 **Windows PowerShell 会把二进制输出按文本处理，PNG 经常被破坏**（体积/校验对不上、打不开）。PowerShell 5.1 必坏，新版未必坏，但团队环境版本不统一，**不要赌**；替代：`cmd /c "adb -s <serial> exec-out screencap -p > shot.png"`（cmd 重定向是字节级），或按上面「存设备再 pull」。
- **screenrecord**（仅 Android）：默认无音频，单次时长有上限（常见 180 秒，用 `--time-limit` 控制）；**不要直接杀进程**，否则 MP4 可能没写完索引（moov）打不开，让它到时限自然结束；`--size`、`--bit-rate` 按需降。
- **嵌入式 Linux 屏**：没有 `screencap`。UI 截图要靠设备端 helper 自己抓 framebuffer/合成器输出，或用 HDMI 采集卡；ADB 只负责把 PNG 传回，不要写「ADB 直接截 Linux 屏」这种步骤。
- **测试场景与坑**：失败瞬间截图 + 录 20 秒现场，文件名带用例号和时间便于对齐日志；截图目录不可写、`screenrecord` 未正常结束都会导致文件不可用。

### 2.8 证据包与校验

- **目标**：换一个人、换一台机器也能复核「当时是什么版本、什么时间、什么状态、看到了什么」，不是简单拷走日志目录。
- **建议结构**（`<case-id>` 占位）：

```text
evidence/<case-id>/
  00-meta.txt        # 用例、操作者占位、PC 时间、设备时间、序列号占位
  10-version.txt     # uname -a、/etc/os-release（Android 用 getprop，仅 Android）
  20-resource.txt    # df -h、free、ps、mount
  30-kernel.txt      # dmesg
  40-app/  50-ui/    # 应用日志；截图、录屏（Android 专属）
  manifest.sha256    # 全部文件哈希
```

- **采集一串**：

```powershell
adb -s <serial> shell "date; date -u; uname -a; cat /etc/os-release 2>/dev/null" > .\evidence\<case-id>\10-version.txt
adb -s <serial> shell "df -h; free 2>/dev/null; ps 2>/dev/null || ps -ef" > .\evidence\<case-id>\20-resource.txt
adb -s <serial> shell "dmesg" > .\evidence\<case-id>\30-kernel.txt
```

- **哈希清单**：PC 侧对每个文件算 SHA256 写进 `manifest.sha256`，交付时说明「按清单复核」；校验用 `Get-FileHash`（PowerShell）/ `sha256sum`（Linux）。设备侧也有源文件时两侧都记录，能区分「传输坏」还是「源头坏」。
- **脱敏（外发前必做）**：替换/打码序列号、IMEI、ICCID、VIN、IP、MAC、APN、账号、手机号、邮箱、人名、客户/项目路径；截图里的状态栏、通知、应用内用户信息要遮；日志 grep 一遍再交。**原始证据内部留存，外发只给脱敏副本**。
- **时间对齐**：同时记录设备 `date`、`date -u` 与 PC 时间时区；logcat 时间没有年份/时区，dmesg 是相对启动时间，事后还原绝对时间全靠这张表。
- **测试场景与坑**：见 3.5；只拉日志不拉版本/时间，事后无法复现；只记本地时间不记 UTC；脱敏容易漏截图。

## 3. 测试场景

### 3.1 TBOX / 记录仪：升级后拉日志

- **做法**：升级前记 `uname -a`、`df -h`、`date` 基线；升级重启后 `adb -s <serial> wait-for-device`（带超时）重新上线；抓 `dmesg`、`/var/log/messages` 或 `/data/log`、`ps`、`df -h`；按日志时间戳筛「升级完成到现在」的窗口，查服务启动顺序里的失败/超时；打包 + SHA256 清单。
- **判据**：关键服务在 `ps` 中存在；日志时间连续、没有与升级窗口对不上的空洞；无新增 ERROR/panic/watchdog。
- **坑**：升级可能清空日志分区，升级前的日志要么提前拉走，要么确认分区策略。

### 3.2 TBOX / 记录仪：异常重启后抓 dmesg

- **做法**：立即抓本次 `dmesg`，看 `watchdog`、`panic`、`oops`、文件系统错误、电压/温度告警；检查 `/sys/fs/pstore`——启用 pstore/ramoops 时上次崩溃的 console/dmesg 可能还在，`ls -l` 后 pull；有串口控制台就长期挂串口日志；复现前先拉一次 `dmesg` 基线，复现后立刻再拉做前后对比。
- **判据**：能指出重启前最后一条内核消息或 pstore 里的 panic 摘要，而不是只写「设备重启了」。
- **坑**：`dmesg -c` 清空后再断电就彻底没证据；pstore 依赖内核配置，不是所有设备都有。

### 3.3 屏类平台：失败用例截图 + 结果目录回传

- **做法**：设备端 helper 在失败时把截图和 JSON/日志写到 `/data/local/tmp/result/<case-id>/`（Linux 屏由 helper 抓屏，Android 可用 `screencap`，仅 Android），结束前关闭文件；PC 端 `adb -s <serial> pull /data/local/tmp/result .\runs\<run-id>\`，核对文件数与关键文件哈希；解析结果目录，失败用例关联截图并归档。
- **判据**：失败用例都有对应截图和结果文件；pull 后文件数量与设备端 `find ... | wc -l` 一致。
- **坑**：pull 到本地已有目录导致嵌套；结果目录太大时 pull 超时；helper 没关文件就 pull 到不完整 JSON。

### 3.4 大文件推送 + 校验

- **做法**：推一个较大 helper/资源包到 `/data/local/tmp` 并记录耗时；两侧算 SHA256 对比；故意在传输中拔线/停 adb server，确认平台报错且不启动半截 helper；重传后再次校验。
- **判据**：失败可见、可重试；重试成功后哈希一致。
- **坑**：传输失败但退出码为 0 的边界要实际测（不同版本行为不同），不能只信退出码。

### 3.5 证据包外发前检查

- **做法**：按 2.8 收齐文件并生成哈希清单；扫描序列号、IP/MAC、VIN、IMEI、账号、姓名、电话、邮箱、内部路径；截图逐张看一遍并模糊状态栏/应用内容；脱敏后重算哈希（脱敏会改文件）；原始件留内部，外发脱敏副本。
- **判据**：外发包里搜不到真实标识；清单可复核。
- **坑**：只扫文本漏了图片；脱敏后忘记更新哈希清单。

## 4. 速查表

| 目的 | 命令 | 说明 |
|---|---|---|
| 推文件 | `adb -s <serial> push .\helper /data/local/tmp/helper` | 远端父目录需存在 |
| 推目录 | `adb -s <serial> push .\cases\ /data/local/tmp/cases/` | 传完对数 |
| 拉文件 | `adb -s <serial> pull /data/local/tmp/result.json .\out\` | 本地目录已存在则放进去 |
| 拉目录 | `adb -s <serial> pull /var/log .\evidence\case-01\` | 目标用新建空目录 |
| 加执行权限 | `adb -s <serial> shell chmod +x /data/local/tmp/helper` | push 后必做 |
| 设备侧校验 | `adb -s <serial> shell sha256sum /data/local/tmp/helper` | 无 sha256sum 退 md5sum/cksum |
| PC 侧校验 | `Get-FileHash .\helper -Algorithm SHA256` | PowerShell |
| 看容量/进程 | `adb -s <serial> shell "df -h; ps"` | 部分设备用 `ps -ef` |
| 看版本 | `adb -s <serial> shell "uname -a; cat /etc/os-release"` | Linux 设备 |
| 内核日志 | `adb -s <serial> shell dmesg` | 重启丢；可能需 root |
| 系统日志 | `adb -s <serial> pull /var/log/messages .\out\` | 路径随发行版 |
| journal | `adb -s <serial> shell journalctl -u <unit> --no-pager` | 仅 systemd |
| logcat 抓取 | `adb -s <serial> logcat -v time -d > log.txt` | 仅 Android |
| logcat 清空 | `adb -s <serial> logcat -c` | 仅 Android，不可恢复 |
| logcat 按 tag | `adb -s <serial> logcat -v time -s MyApp:V -d` | 仅 Android |
| logcat 按 pid | `adb -s <serial> logcat -v time --pid=<pid> -d` | 仅 Android，旧系统不支持 |
| 截图 | `adb -s <serial> shell screencap -p /data/local/tmp/shot.png` | 仅 Android，再 pull |
| 录屏 | `adb -s <serial> shell screenrecord --time-limit 20 /data/local/tmp/a.mp4` | 仅 Android |
| 装 APK | `adb -s <serial> install -r .\app.apk` | 仅 Android |
| 包列表 | `adb -s <serial> shell pm list packages -3` | 仅 Android |
| bugreport | `adb -s <serial> bugreport .\bugreport.zip` | 仅 Android，慢且含隐私 |
| 设备/PC 时间 | `adb -s <serial> shell "date; date -u"` | 证据时间对齐 |

## 5. 坑与注意

- **路径不存在 / 相对路径**：先 `adb -s <serial> shell "ls -ld <远端路径>"`，永远用绝对路径；目录先建再推。
- **无权限 / 只读文件系统**：`id`、`ls -ld`、`mount` 三连确认；根文件系统只读时改用 `/data/local/tmp` 或 `/tmp`；需要 root 的操作只在测试设备上做（`adb root` 仅部分 Android 设备）。
- **`/tmp` 重启丢**：结果、helper 别放 `/tmp`；证据必须放持久目录或先拉回 PC。
- **pull 到已存在目录**：会嵌套出 `<dir>\<remote基名>\`；脚本里每次给新建的、带 run-id 的目录。
- **静默覆盖**：push/pull 覆盖同名文件不提示；覆盖前备份，覆盖后用哈希确认。
- **日志轮转 / 清空**：拉整个目录（含 `.gz`），不要只拉当前文件；发现日志突然变短先查轮转。
- **logcat 环形缓冲**：重启后丢、满了覆盖；`-c` 不可恢复；问题一出现就 `-d` 导出。
- **Windows 重定向**：二进制一定「先存设备再 pull」或 `cmd /c`；文本重定向也注意 PowerShell 5.1 的编码。
- **半截文件**：pull/push 失败会留残文件；用大小 + SHA256 判断，别把半截 JSON 拿去解析。
- **时间/时区**：设备时钟可能漂移；logcat 缺年份/时区，dmesg 是相对时间；证据包同时记 PC 时间、设备时间和 UTC。
- **`exec-out` vs `shell`**：`shell` 会经过 PTY/行尾处理，二进制数据只能用 `exec-out`，且 Windows 下按上面的重定向规则处理。
- **敏感信息**：bugreport、日志、截图里可能有账号、地址、路径、标识码；外发前统一脱敏并重算清单。

## 6. 自测题（5 题，附简短答案）

**Q1：把 PC 上 `.\cases\` 目录推到设备 `/data/local/tmp/cases/`，写出命令，并说明传完要检查什么。**
A：`adb -s <serial> shell "mkdir -p /data/local/tmp/cases"`，再 `adb -s <serial> push .\cases\ /data/local/tmp/cases/`。检查远端父目录存在、文件数量/大小与本地一致、关键脚本有可执行位，重要文件做 SHA256 对比。

**Q2：为什么 `adb exec-out screencap -p > shot.png` 在 Windows PowerShell 下可能得到打不开的图片？两种替代方案？**
A：PowerShell 5.1 把原生命令输出当文本重定向，二进制被重编码/加 BOM；新版也可能因版本差异不可靠。替代：先在设备上 `screencap -p /data/local/tmp/shot.png` 再 `adb pull`；或 `cmd /c "adb -s <serial> exec-out screencap -p > shot.png"`。

**Q3：设备异常重启后想查原因，为什么 `dmesg` 里看不到上次启动的日志？怎么提前准备？**
A：`dmesg` 只保存当前启动的内核环形缓冲，重启即丢失。准备：确认系统是否启用 pstore/ramoops（重启后看 `/sys/fs/pstore`）；用串口控制台长期记录；复现前主动导出一次 `dmesg` 基线。

**Q4：拉 `/var/log` 前要确认哪些信息？**
A：目录是否存在、属主/权限、shell 用户是否可读、是否 root-only；是持久分区还是 tmpfs；日志是否轮转/压缩、当前文件名；设备剩余空间/时间/时区；以及本次要看的绝对时间窗口。

**Q5：一份可复核的失败证据包至少包含哪几类内容？外发前做什么？**
A：版本、时间（设备/PC/UTC）、资源状态（df/ps/mount）、内核日志、应用日志、截图/录屏（Android 专属）、结果文件、SHA256 清单。外发前脱敏（序列号/IP/MAC/VIN/账号/路径/截图内容等）并重建哈希清单。
