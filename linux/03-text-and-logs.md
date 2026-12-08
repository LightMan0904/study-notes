# 文本处理与日志分析

> 更新：2026-12-08 ｜ 标签：Linux, 文本处理, 日志, grep, sed, awk, 排错 ｜ 适用：AArch64 嵌入式 Linux（5.10）

## 1. 这一篇讲什么

- 读者：在 AArch64 嵌入式 Linux（5.10）上测试记录仪 / 中控类设备，命令集可能是 BusyBox，根文件系统可能只读，日志可能含二进制、可能被轮转。
- 目标：把「翻日志」变成可复现的证据链：找文件 → 抓关键字 → 截时间窗口 → 统计次数 → 比对改动后归档。
- 约定：日志内容统一用 `<timestamp> <level> <message>` 占位；示例路径用 `/var/log/app.log`、`/data/log/app.log`；网络地址用文档保留段 `192.0.2.x`；不记录真实设备名、序列号、单号。
- 命令差异：GNU 与 BusyBox 的选项名和行为常不同，标注「以 `cmd --help` 为准」的选项，先确认再写进测试步骤。

## 2. 核心内容

### 2.1 cat：整篇输出与不可见字符

- **作用**：短文件整篇输出；`-n` 编号用于拿行号，`-A` 显示制表符、行尾 `$` 和 `\r`。
- **常用选项**：

| 选项 | 作用 | 说明 |
|---|---|---|
| `-n` / `-b` | 全部行 / 非空行编号 | 空行是否编号的区别 |
| `-A` | 显示不可见字符 | BusyBox 需编译了 CATV；不支持就 `od -c` |
| `-s` | 连续空行压成一行 | 读配置更清爽 |

- **示例**：`cat -n /etc/os-release`；`cat -A /data/app.conf | head` 确认行尾是否带 `^M`。

- **测试场景**：确认内核/版本信息；核对配置是否被 Windows 换行（`^M`）污染，脚本报 `bad interpreter` 时先查这个。
- **注意/坑**：大日志别 `cat`，串口终端会刷屏卡住；只读 FS 上 `cat` 只读不写，安全。

### 2.2 less：分页查看与搜索

- **作用**：分页翻大文件，可搜索、可跟随，是把 vi 当 pager 之外最稳的日志查看方式。
- **常用按键**（比选项更关键）：

| 按键 | 作用 | 按键 | 作用 |
|---|---|---|---|
| `空格` / `b` | 下一页 / 上一页 | `/pat` | 向下搜索 |
| `g` / `G` | 文件头 / 文件尾 | `?pat` | 向上搜索 |
| `n` / `N` | 下一个 / 上一个匹配 | `q` | 退出 |
| `F` | 跟随（类似 `tail -f`） | `Ctrl+C` | 停止跟随 |

- **示例**：`less /var/log/app.log`，进去后 `/timeout` 搜索、`G` 看尾部、`q` 退出；`less +F /var/log/app.log` 直接进入跟随模式。
- **测试场景**：SSH 里翻几十万行日志；用 `/` 搜索请求 ID 定位上下文。
- **注意/坑**：日志被追加时 `less` 不自动刷新（按 `F`）；BusyBox 可能把 `less` 链接到 `more`，没有搜索/回翻能力，先 `less --help`；窄终端会折行，`-S` 横向滚动（若支持）。

### 2.3 head：看开头

- **作用**：输出前 N 行/字节；拿日志先看头部，确认是不是本次上电后的记录。
- **常用选项**：`-n N`（默认 10 行）、`-c N`（字节）、`-q`（多文件不打印文件名）。
- **示例**：`head -n 30 /var/log/messages`；`head -c 16 /data/fw.bin | od -An -tx1`。
- **测试场景**：确认日志时间基准和启动版本；看固件包头判断文件类型。
- **注意/坑**：没有 `head -n +N` 这种写法（从第 N 行到末尾用 `tail -n +N`）；对设备节点用 `head -c` 可能阻塞。

### 2.4 tail：看结尾、跟随、应对轮转

- **作用**：看文件末尾；`-f` 持续输出新增内容，是复现问题时最常用的命令。
- **常用选项**：

| 选项 | 作用 | 说明 |
|---|---|---|
| `-n N` | 最后 N 行 | `-n +N` 表示从第 N 行到末尾 |
| `-f` | 跟随文件描述符增长 | 轮转后仍盯着旧 inode |
| `-F` | 跟随文件名，轮转后重新打开 | 部分 BusyBox 不支持，先 `tail --help` |
| `-c N` | 最后 N 字节 | 不按行看大文件尾部时用 |
| `-q` / `-v` | 多文件不显示 / 强制显示文件名 | 同时跟多个日志有用 |

- **示例**：`tail -n 100 /var/log/app.log` 抓末尾；`tail -F /var/log/app.log` 等复现、轮转后仍能跟上；`tail -n +200 /data/log/app.log | head` 取第 200 行起的片段。

- **测试场景**：复现失败瞬间抓末尾 100 行；挂 `tail -F` 等偶发错误。
- **注意/坑**：`tail -f` 遇 `logrotate` 轮转后看不到新文件（见第 5 节）；日志被 `cat /dev/null > app.log` 清空后 `-f` 停在旧偏移；`-f` 会占住终端，`Ctrl+C` 退出。

### 2.5 wc：行数即证据

- **作用**：统计行数/字数/字节；`-l` 常用于判断日志规模、是否被截断。
- **常用选项**：`-l` 行数、`-c` 字节、`-w` 单词数、`-m` 字符数（按字符算）。
- **示例**：`wc -l /var/log/app.log`；`grep -c "ERROR" /var/log/app.log`（按匹配行计数，与 `wc -l` 不是一回事）。
- **测试场景**：证明「日志被清空」（行数归零或只剩几十行）；统计总请求数作分母。
- **注意/坑**：`wc -l` 数换行符，末行无换行会少 1，`grep -c` 同样；大文件计数慢；BusyBox `wc` 选项少，别指望 `--files0-from`。

### 2.6 grep：日志里最值钱的命令

- **作用**：按行过滤，支持正则、递归、上下文；找错误、找请求 ID、排除噪声全靠它。
- **常用选项**：

| 选项 | 作用 | 典型用法 |
|---|---|---|
| `-n` | 显示行号 | 拿到行号后配 `sed -n` 截片段 |
| `-i` | 忽略大小写 | `error/Error/ERROR` 一网打尽 |
| `-v` | 反向匹配（排除） | 过滤已知噪声，如心跳 |
| `-r` / `-R` | 递归目录 / 跟随符号链接 | 多日志目录联查 |
| `-E` | 扩展正则 | `-E "error\|fail\|timeout"` |
| `-A N` / `-B N` / `-C N` | 后 N 行 / 前 N 行 / 前后各 N 行 | 看崩溃上下文 |
| `--include` / `--exclude` | 只查 / 跳过指定文件名 | 只查 `*.log`，部分 BusyBox 不支持 |
| `-a` | 把二进制当文本处理 | 含 `\0` 的日志 |
| `-c` | 只输出匹配行数 | 统计频次 |
| `-l` / `-o` / `-q` | 只列文件名 / 只打印匹配部分 / 静默判存在 | 脚本里判断用 |

- **示例**：

```sh
grep -n -i "fail" /var/log/app.log
grep -rn --include="*.log" -E "timeout|denied" /data/log/
grep -a -n "req_id=abc123" /data/log/app.log | head  # 二进制日志，ID 换成实际值
grep -c "ERROR" /var/log/app.log                    # 次数
grep -B 5 -A 20 "Segmentation" /data/log/app.log    # 崩溃上下文
```

- **多关键字**：`grep -E "A|B"`（或 `grep -e A -e B`）；同一行必须同时命中用管道 `grep A f | grep B`。
- **测试场景**：统计偶发错误出现次数；用请求 ID 把一次业务从入口串到出口；用 `-v` 排除心跳后看真正的异常。
- **注意/坑**：二进制文件（含 `\0`）默认只回 `Binary file ... matches`，用 `-a`；压缩日志先 `zcat`/`zgrep`（可能没有）；`grep -r` 默认不跟符号链接，要 `-R`；模式以 `-` 开头时用 `--` 隔开；BusyBox `grep` 通常没有 `-P`，`<` `>` 字面量先确认。

### 2.7 sed：按行打印、删除、替换

- **作用**：流式编辑，不打开交互界面就能取片段、删行、批量替换。
- **常用写法**：

| 写法 | 作用 |
|---|---|
| `sed -n '10,20p' f` | 打印第 10–20 行 |
| `sed -n '/START/,/END/p' f` | 打印两个标记之间的内容（时间窗口常用） |
| `sed '1,5d' f` / `sed '/DEBUG/d' f` | 删除行，默认输出到 stdout |
| `sed 's/old/new/g' f` | 每行全部替换，只输出不落盘 |
| `sed -i.bak 's/old/new/g' f` | 原地替换并备份为 `f.bak`（危险，见下） |
| `sed -n '1p;5p' f` / `-e` 多条 | 打印指定行 / 组合多条表达式 |

- **示例**：`sed -n '/<start_ts>/,/<end_ts>/p' /var/log/app.log` 截时间窗口；`sed -n '/panic/,+30p' /data/log/app.log` 取含 panic 行及后 30 行（GNU 扩展，以设备支持为准）；`sed 's/ERROR/ERR/g' /var/log/app.log > /tmp/app.err.log` 只导出不改原文件。

- **测试场景**：按时间窗口把日志截给开发；统一等级名后再统计；临时导出不污染原文件。
- **注意/坑**：**`sed -i` 直接改文件，改前必须 `cp -a` 备份**；只读根文件系统上必然报 `Read-only file system`，先 `mount | grep ' / '` 确认；GNU sed 的 `-i` 是写临时文件再改名，会改变 inode/硬链接，BusyBox 行为不同；`/pat/,+N` 是 GNU 扩展，BusyBox 可能不支持。

### 2.8 awk：按列取值、过滤、求和

- **作用**：按分隔符切列做过滤和小计；取时间、等级、耗时、字节数最顺手。
- **常用元素**：`-F','` 指定分隔符；`$1/$3/$NF` 取列；`NR` 行号、`NF` 列数；`/pat/` 过滤；`BEGIN{}`/`END{}` 前后处理；`-v k=v` 传变量。
- **示例**：

```sh
awk '{print $1, $3}' /var/log/app.log                    # 时间 + 等级
awk '$3 == "ERROR" {print NR": "$0}' /var/log/app.log    # 只留错误并带行号
awk '{sum+=$NF} END{print "count="NR, "avg="sum/NR}' /data/log/stat.log
awk -F',' '$2 ~ /fail/ {print $1, $2}' /data/log/events.csv
```

- **测试场景**：统计平均耗时/平均帧间隔；按字段筛选时间窗口；把 `key=value` 日志抽成 CSV。
- **注意/坑**：空行 `NF` 为 0，`$NF` 取到空；`-F' '` 对连续空格会切出空字段，先 `tr -s ' '` 或用 awk 默认空白切分；`-i inplace`、`gensub()`、`asort()` 是 gawk 扩展，BusyBox awk 没有；awk 脚本一律用单引号包，避免 `$1` 被 shell 展开。

### 2.9 cut / sort / uniq / tr / diff

- **作用**：cut 按列/字符切；sort 排序；uniq 相邻去重计数；tr 做字符级替换删除；diff 比对两份文件。

| 工具 | 常用选项 | 说明 |
|---|---|---|
| cut | `-d' ' -f1,3` / `-c1-20` | 只支持单字符分隔符，不会自动折叠空白 |
| sort | `-n` 数值 / `-r` 倒序 / `-k2` 指定列 / `-t,` 分隔符 / `-u` 去重 | 默认字典序，`-n` 才是数值序 |
| uniq | `-c` 计数 / `-d` 只看重复 / `-u` 只看唯一 | 只处理**相邻**重复，先 `sort` |
| tr | `-d '\r'` 删字符 / `-s ' '` 压缩 / `-c` 取补集 | 只能单字节，中文会被拆坏 |
| diff | `-u` 统一格式 / `-q` 只报是否不同 / `-w` 忽略空白 | 配置改前改后必用 |

- **示例**：`cut -d' ' -f1,3 /var/log/app.log | head` 取列；`sort /var/log/app.err.log | uniq -c | sort -rn | head -n 10` 出 TopN；`tr -d '\r' < /data/app.conf > /tmp/app.conf.lf` 去 CRLF；`diff -u /tmp/app.conf.bak /data/app.conf` 比对改动。

- **测试场景**：错误码排行；清理从 Windows 拷来的 CRLF；改配置后 `diff` 留证据。
- **注意/坑**：`sort` 结果受 `locale` 影响，结论要固定 `LC_ALL=C`；`uniq -c` 计数带前导空格，用 `awk '{print $2, $1}'` 规整；`diff` 退出码 0/1/2 表示相同/不同/出错，写脚本时别当成故障；BusyBox 的 `sort`/`diff` 选项较少，`-h`、`--color` 通常没有。

### 2.10 日志套路：时间窗口、崩溃前、请求 ID

- **先对齐时间**：应用日志用本地时区，`dmesg` 是内核环形缓冲（`-T` 才转人类时间），串口抓包可能用抓包机时间。先记录 `date`、`date -u`、`cat /proc/uptime`，再决定怎么对齐。
- **按时间窗口截**：`grep '10:0[0-5]'` 抓某一分钟；完整窗口用 `sed -n '/<start>/,/<end>/p'`；字段固定时用 `awk '$1 >= "<start>" && $1 <= "<end>"'`。
- **错误关键字**：`grep -inE 'error|fail|panic|oops|timeout|assert|denied|reset'`，按设备实际用词调整，别漏大小写。
- **崩溃前 100 行**：先 `grep -n 'panic\|Segmentation\|BUG:'` 拿行号，再 `sed -n '<N-100>,<N>p'`；或直接 `grep -B 100`。
- **请求 ID 串联**：先 `grep -o 'req_id=[^ ]*'` 提取 ID，再 `grep '<值>' /data/log/*.log` 跨文件串起来。
- **journalctl / /var/log/messages**：journalctl 需 systemd，嵌入式 BusyBox 环境常没有；存在时 `journalctl -u app.service -S '2026-12-08 10:00' -U '2026-12-08 10:05' --no-pager`，`-b` 看本次启动、`-o short-iso` 便于比对。`/var/log/messages` 是传统 syslog 落盘文件，按 `<timestamp> <level> <message>` 读，用 `tail -F`/`grep` 抓服务名。
- **dmesg**：`dmesg | tail -n 50` 看内核最后状态；`dmesg -T` 是 util-linux 选项，BusyBox 的 `dmesg` 常常没有，只能用原生时间配合 `/proc/uptime` 换算。

## 3. 测试场景（跨命令组合）

### 3.1 重启前错误定位

- 目标：设备异常重启，要给出「重启前最后一条业务日志 + 内核报错」。
- 步骤：

```sh
tail -n 200 /var/log/app.log
grep -n -E "panic|oops|watchdog|reboot" /var/log/messages
dmesg | tail -n 80
```

- 判读：应用日志在无收尾日志处截断 → 疑似掉电/被杀；内核有 `watchdog`/`panic` → 往内核或驱动查；两者时间对不上 → 先查 RTC/时区。留证时三份结果按时间拼表，写清每份日志的时间来源。

### 3.2 偶发错误计数

- 目标：判断「偶发」到底几次、集中在哪个模块。
- 步骤：`grep -c -i "timeout" /data/log/app.log` 数次数；`grep -i "timeout" /data/log/app.log | grep -o 'module=[a-z_]*' | sort | uniq -c | sort -rn` 看模块分布。

- 判读：计数为 0 不等于没发生（日志级别没开、已被轮转）；比例要拿 `wc -l` 或请求总数当分母。

### 3.3 日志时间对齐

- 步骤：记录 `date`、`date -u`、`cat /proc/uptime`；用一条「明显事件」（如网口 down）分别在各来源定位，算出各来源的偏移量。
- 注意：不要把串口工具显示的时间当设备时间；`date -d` 在 BusyBox 上解析能力有限，复杂换算放到 PC 上做。

### 3.4 超大日志分页/截取

- 目标：几百 MB 日志既不拖死设备，也要能带回 PC 分析。
- 步骤：

```sh
tail -c 2000000 /data/log/app.log > /tmp/app.tail.log   # 截尾部，先看 /tmp 空间
grep -n "req_id=abc123" /data/log/app.log | head        # 先定位行号，ID 换成实际值
sed -n '100,120p' /data/log/app.log > /tmp/app.win.log  # 行号换成实际范围
```

- 注意：`/tmp` 可能是 tmpfs（占内存），截太大反而把系统搞崩；只读 FS 上把结果存 `/tmp` 或 `/data`；传输前 `md5sum` 留校验值。

## 4. 速查表

| 目标 | 命令 |
|---|---|
| 看带行号短文件 | `cat -n file` |
| 分页搜索 | `less file`，`/pat`、`n`、`F`、`q` |
| 前 N 行 / 后 N 行 | `head -n N file` / `tail -n N file` |
| 实时跟日志 | `tail -f file`（轮转场景用 `-F`） |
| 行数 | `wc -l file` |
| 带行号搜关键字 | `grep -n -i "pat" file` |
| 递归查日志目录 | `grep -rn --include="*.log" "pat" /data/log` |
| 崩溃上下文 | `grep -B 50 -A 50 "pat" file` |
| 二进制日志 | `grep -a -n "pat" file` |
| 统计次数 | `grep -c "pat" file` |
| 时间窗口 | `sed -n '/<start>/,/<end>/p' file` |
| 取列 | `awk '{print $1, $3}' file` |
| 统计总和/平均 | `awk '{s+=$NF} END{print s, s/NR}' file` |
| TopN | `sort f \| uniq -c \| sort -rn \| head` |
| 去 CRLF | `tr -d '\r' < f > f.lf` |
| 比对文件 | `diff -u old new` |
| 有 systemd 时查服务日志 | `journalctl -u app.service -S '<start>' -U '<end>' --no-pager` |
| 内核最后状态 | `dmesg \| tail -n 80` |

## 5. 坑与注意

- **tail -f 遇轮转**：`-f` 跟的是 inode，日志改名/新建后仍盯旧文件，新内容看不到。用 `tail -F`（若支持）或重新执行；先 `ls -l /proc/<pid>/fd` 看进程还开着哪个日志。
- **grep 二进制**：含 `\0` 的文件默认只提示「Binary file matches」，加 `-a`；若匹配不到又确认有内容，先 `grep -c ''`/`od -c` 看编码。
- **时区与 locale**：设备可能没有时区数据库，`date` 显示 UTC；`LC_ALL=C` 只影响排序/大小写，别拿来「修」时间。
- **sed -i 与只读 FS**：只读根文件系统上 `sed -i` 必然失败；系统分区即使可写也先备份。**警告：不要对 `/etc` 全域跑 `sed -i`，也不要把 `-i` 和复杂正则一起直接上生产设备。**
- **日志被清空**：日志被重定向成 0 字节或被轮转后只剩新文件，`-f` 跟着的偏移会失效；先 `ls -l /var/log/` 看存量，别在现网日志上做清空验证。
- **CRLF/编码**：Windows 编辑过的配置带 `^M`，shell 报 `bad interpreter`；UTF-8 日志被 `iconv` 或工具按 GBK 解码会出现乱码，先在 PC 上确认编码再统计。
- **性能与空间**：对上百 MB 日志反复 `grep -r` 很慢，先缩小目录和 `--include`；`/tmp` 是内存盘，截图/截日志注意上限。
- **危险动作清单**：`sed -i` 改系统文件、`>` 覆盖日志/配置、`rm` 清理日志、`kill -9` 杀进程——执行前确认目标绝对路径并先备份。

## 6. 自测题（5 题）

1. 日志每秒都在写，如何只看「当前文件」新增的最后 100 行，并且日志轮转后仍能继续看？
   答：`tail -n 100 -F /var/log/app.log`；不支持 `-F` 时循环执行 `tail`，或先确认轮转策略。
2. `grep "error" app.log` 只回了一句 `Binary file app.log matches`，怎么拿到匹配行？
   答：加 `-a` 按文本处理：`grep -a -n "error" app.log`。
3. 要在日志里截取 `T1` 到 `T2` 之间的内容，写出命令并说明前提。
   答：`sed -n '/T1/,/T2/p' app.log`；前提是两条标记都出现且顺序正确，大数据量可先用 `grep -n` 定位行号再用行号范围。
4. 一条业务链路的 `req_id` 分散在 `/data/log/*.log`，怎样拿到它的所有日志？
   答：先 `grep -o 'req_id=[^ ]*'` 找到 ID，再 `grep -rn '<id>' /data/log/`；避免用正则把无关 ID 带进来。
5. 为什么 `sort -u` 前要先确认 `LC_ALL`，它可能影响什么测试结论？ 答：locale 决定字符排序规则，不同环境下 TopN 顺序可能不同；统计口径要固定 `LC_ALL=C`，并在报告里写清。
