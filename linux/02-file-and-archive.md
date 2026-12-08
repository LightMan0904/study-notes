# Linux 文件操作与打包

> 更新：2026-12-08 ｜ 标签：Linux, 文件操作, find, tar, 校验和 ｜ 适用：AArch64 嵌入式 Linux（5.10）

## 1. 这一篇讲什么

- 背景：在 AArch64 车载设备上要拷升级包、翻日志、改脚本、打包回传；命令可能是 BusyBox，根文件系统可能只读。
- 目标：文件操作不误删；会用 `find` 按条件找文件；会 `tar` 打包/解包并校验；清楚 GNU 与 BusyBox 的差异。
- 约定：危险操作先 `ls`/`echo` 预演；示例用通用路径和文档保留地址；不确定的选项以 `cmd --help` 或 `busybox cmd --help` 为准。路径、挂载概念见 01。

## 2. 核心内容

### 2.1 查看、复制、移动、删除（`ls`/`cp`/`mv`/`rm`）

| 命令 | 作用 | 常用选项 |
|---|---|---|
| `ls` | 列目录，看权限、属主、大小、时间 | `-l` 长格式；`-a` 含隐藏；`-h` 人类可读（BusyBox 未必支持 `-h`） |
| `cp` | 复制文件/目录 | `-a` 归档：保留权限、时间、属主、软链接；`-r` 递归；`-f` 强制覆盖 |
| `mv` | 移动/改名 | `-f` 覆盖；`-n` 不覆盖（若支持）；`-i` 覆盖前询问 |
| `rm` | 删除 | `-r` 递归；`-f` 强制；`-i` 逐个确认 |

```sh
ls -lah /data/app                        # 隐藏文件、权限、人类可读大小
cp -a /data/app/conf /data/app/conf.bak  # 改配置前备份，保留属主/权限
mv /data/upgrade/pkg /data/upgrade/pkg.bak   # 同分区改名：瞬间完成
```

> ⚠️ **危险**：`rm -rf` 不进回收站，删错不可恢复；只读根上也删不掉。执行前先 `ls -ld`/`echo` 展开确认，不要对未校验变量用 `rm -rf "$dir"/*`（变量为空就变成 `rm -rf /*`）。

```sh
ls -ld /data/app/cache/2026-12-*    # 预演：先列出来人眼确认
OLD_CACHE=/data/app/cache/2026-12-01   # 换成确认过的具体目录
echo "$OLD_CACHE"                      # 确认路径无误
rm -rf "$OLD_CACHE"
```

测试场景：`cp -a` 改配置前备份；`mv` 升级包改名/归档；`rm -rf` 清缓存和过期日志。
坑：只读根/`noexec` 挂载上写、删都会失败；默认 `cp` 不保留执行位；跨分区 `mv` 实际是复制+删除，中途断电可能两边都有或都没有；`*` 不匹配隐藏文件；删掉被进程占用的文件空间不释放（`df` 仍满）。

### 2.2 目录、链接与路径串（`mkdir`/`touch`/`ln`/`readlink`/`basename`/`dirname`）

| 命令 | 作用 | 常用选项 |
|---|---|---|
| `mkdir` | 建目录 | `-p` 一次建多级，已存在不报错 |
| `touch` | 建空文件/更新时间戳 | 无关键选项；`-d`/`-t` 若支持 |
| `ln` | 建链接 | `-s` 软链接；`-f` 覆盖；`-n` 目标是目录链接时不钻进去（若支持） |
| `readlink` | 读软链接目标 | `-f` 规范化成绝对路径（若支持） |
| `basename`/`dirname` | 取路径末段 / 取目录部分 | 无关键选项 |

```sh
mkdir -p /data/app/logs /data/app/cache
touch /data/app/.write_test && rm -f /data/app/.write_test   # 写权限探测
ln -sf /data/app/bin/agent /data/app/agent   # 升级切版本：绝对目标更稳
readlink /data/app/agent                     # 输出 /data/app/bin/agent
basename /data/upgrade/pkg-v1.2.3.tar.gz     # pkg-v1.2.3.tar.gz
dirname  /data/upgrade/pkg-v1.2.3.tar.gz     # /data/upgrade
```

测试场景：`mkdir -p` 建日志目录；`touch` 探测分区能否写；`ln -sf` 升级后切软链接；脚本里用 `basename`/`dirname` 拆路径。
坑：相对目标的软链接按「链接所在目录」解析，链接一移动就断；`readlink -f` 在 BusyBox 精简版可能没有；`basename` 不解析软链接；用 `find -L`/`cp -L` 跟随链接时遇到循环会报 `Too many levels of symbolic links`。

### 2.3 按条件找文件：`find`

| 选项 | 作用 |
|---|---|
| `-name "*.log"` | 按名字匹配（必须加引号） |
| `-type f`/`d`/`l` | 只要普通文件/目录/软链接 |
| `-size +100M`/`-size -1k` | 大于 100M / 小于 1k（`c`=字节、`k`/`M`/`G`） |
| `-mtime +7`/`-mmin -60` | 修改时间早于 7 天 / 最近 60 分钟 |
| `-perm -u+x`/`-perm 755` | 带属主执行位 / 精确权限 |
| `-exec <cmd> {} \;` | 对每个结果执行命令（也可 `-exec ... +`，若支持） |

```sh
find /var/log -name "*.log" -type f -mtime +7            # 7 天前的日志
find /data -type f -size +100M 2>/dev/null               # 大于 100M 的文件
find /data/app/bin -type f -perm -u+x                    # 可执行文件（带属主执行位）
find /data/log -name "*.log" -mtime +7 -exec gzip {} \;  # 批量压缩（先列出来确认）
```

测试场景：找可清理的旧日志、找占空间的大文件、找可执行文件、按时间圈定故障时段的日志。
坑：`-name` 不加引号会被 shell 先展开；BusyBox `find` 常缺 `-printf`、`-newermt`、`-delete`，`-size` 单位也可能不一致；从 `/` 全盘搜很慢且刷只读/权限报错，用 `2>/dev/null` 屏蔽；`-exec` 对误匹配结果同样会动手，先只 `-print` 看一遍。

### 2.4 打包与压缩：`tar`、`zip`、`gzip`

`tar` 常用参数：

| 参数 | 作用 |
|---|---|
| `-c`/`-x`/`-t` | 创建 / 解包 / 列表 |
| `-z`/`-j`/`-J` | gzip / bzip2 / xz 压缩（BusyBox 未必全支持） |
| `-f <文件>` | 指定包名（`-f` 后必须紧跟包名） |
| `-v` | 显示处理过程 |
| `-C <目录>` | 先切换到该目录再打包/解包 |
| `--strip-components=N` | 去掉包内前 N 层目录（若支持；BusyBox 可能没有） |

```sh
tar -czf /data/logs.tar.gz -C /data/log .          # 包内是相对路径，不含 /data/log 前缀
tar -tzf /data/logs.tar.gz | head                  # 先列表确认再解包
mkdir -p /data/upgrade && tar -xzf /data/pkg.tar.gz -C /data/upgrade
tar -xzf /data/pkg.tar.gz -C /data/upgrade --strip-components=1   # 版本目录嵌套时（若支持）
```

> ⚠️ **危险**：`tar -xzf` 会覆盖目标目录同名文件。不要用绝对路径打包（解包会写回原位置，覆盖系统文件）；解包前先 `df -h` 看空间、`tar -tzf` 看内容，必要时先备份目标目录。

测试场景：升级包解到独立目录、日志打包回传、用 `tar -tzf` 验证包完整性。
坑：包内绝对路径在 GNU tar 解包时默认去掉前导 `/`，BusyBox 行为可能不同；解包保留包内权限/属主，跨设备可能属主错乱（必要时 `chown`）；`-C` 只对它后面的路径参数生效，位置放错会打包/解到错误目录，先小样本试。

`zip`/`unzip`：`zip -r /data/logs.zip /data/log` 打包，`unzip -l logs.zip` 先列表，`unzip logs.zip -d /data/out` 解到目录。设备上常没装，能用 `tar` 就别依赖；和 Windows 交换时注意中文文件名编码。
`gzip`：只压单文件；`gzip -k` 保留原文件（若支持），`gzip -dc file.gz > file` 还原，`gzip -t file.gz` 测完整性（若支持）。

### 2.5 校验与容量：`md5sum`、`sha256sum`、`du`、`sort`

| 命令 | 作用 | 常用选项 |
|---|---|---|
| `md5sum` | MD5 校验（兼容老流程） | `-c` 按清单文件校验（若支持） |
| `sha256sum` | SHA256 校验（更推荐） | `-c` 按清单文件校验（若支持） |
| `du` | 目录/文件占用 | `-s` 只显示汇总；`-h` 人类可读 |
| `sort` | 排序 | `-h` 按 K/M/G 排序（GNU 支持，BusyBox 可能没有）；`-n` 数字排序 |

```sh
sha256sum /mnt/usb/pkg.tar.gz                     # 与发布清单逐字比对
sha256sum -c /mnt/usb/pkg.sha256 2>/dev/null || echo "手工核对清单内容"
du -sh /data/* | sort -h | tail -5                # 占用最大的几项（sort -h 若支持）
du -sh /var/log; df -h /var/log                   # 目录大小 vs 分区余量
```

测试场景：升级包完整性与篡改检查、定位磁盘被谁占满、对比解压前后大小判断解包是否完整。
坑：校验和必须对**同一份**文件计算（U 盘拷完要重算）；`du` 与 `df` 口径不同（文件大小 vs 文件系统块，删未释放会不一致）；`sort -h` 在 BusyBox 下可能不支持，用 `du -sk` 配 `sort -n` 替代。

### 2.6 类型、权限与编码：`file`、`stat`、CRLF

- `file`：按内容判断文本/ELF/脚本与架构；BusyBox 版可能只认基本格式。
- `stat`：看权限、大小、精确时间；GNU 用 `-c '%A %U:%G %s %y'`，BusyBox 选项少，不可用就退回 `ls -l`。
- **CRLF 脚本**：Windows 编辑过的脚本带到 Linux，常报 `bad interpreter: No such file or directory`，实际是行尾 `\r` 引起的。先用 `file` 确认 `CRLF line terminators`，再转换（设备上通常没有 `dos2unix`）：

```sh
file /data/app/run.sh          # 看到 CRLF line terminators 就是 Windows 换行
tr -d '\r' < /data/app/run.sh > /data/app/run.sh.new && mv /data/app/run.sh.new /data/app/run.sh
sed -i 's/\r$//' /data/app/run.sh    # sed 支持 \r 时可用；先备份
chmod 755 /data/app/run.sh           # 只读根上无效，脚本应放可写分区
```

测试场景：升级后脚本执行失败、配置行尾异常、脚本丢了执行位。
坑：`sed -i` 的 `\r` 在 BusyBox sed 上未必识别，改前备份；`chmod` 在只读根或 `noexec` 挂载下不生效；执行前再 `file` 看一遍架构与行尾。

## 3. 测试场景

**场景 1：升级包解压与校验**

```sh
df -h /data                                   # 空间够不够
sha256sum /mnt/usb/pkg-v1.2.3.tar.gz          # 与发布值逐字比对
tar -tzf /mnt/usb/pkg-v1.2.3.tar.gz | head    # 先看包内路径是否带绝对路径
mkdir -p /data/upgrade/pkg-v1.2.3
tar -xzf /mnt/usb/pkg-v1.2.3.tar.gz -C /data/upgrade/pkg-v1.2.3
find /data/upgrade/pkg-v1.2.3 -type f -perm -u+x   # 检查执行位是否保留
```

判断：校验值不一致 → 包损坏或传输出错，不要解压；包内出现绝对路径 → 换打包方式或先确认内容。

**场景 2：日志打包回传**

```sh
find /data/log -name "*.log" -mtime -7 -type f    # 圈定要回传的日志
tar -czf /mnt/usb/logs.tar.gz -C /data/log .      # 相对路径打包
ls -lh /mnt/usb/logs.tar.gz; sha256sum /mnt/usb/logs.tar.gz   # 记大小与校验值
sync                                              # 拔 U 盘前同步
```

判断：包明显偏小 → 可能没匹配到文件；回传前记大小和校验值，接收方复核。

**场景 3：文件损坏排查**

```sh
file /data/app/agent                 # 类型与架构对不对
ls -l /data/app/agent                # 大小为 0 或异常小？
gzip -t /mnt/usb/pkg.tar.gz 2>/dev/null || echo "压缩包可能损坏（若 gzip -t 支持）"
tar -tzf /data/pkg.tar.gz >/dev/null 2>&1 || echo "tar 包结构损坏"
```

判断：`file` 显示 `data`/`empty` → 传输截断或写失败；`gzip -t`/`tar -tzf` 报错 → 包损坏；先怀疑存储满、掉电、FAT32 单文件 4G 限制。

**场景 4：脚本权限与 CRLF**

```sh
file /data/app/run.sh                # 是否 CRLF、是否 shell script
ls -l /data/app/run.sh               # 有没有执行位
sh /data/app/run.sh                  # 没执行位时先用 sh 跑，确认逻辑
chmod 755 /data/app/run.sh           # 可写分区上补执行位；只读根上无效
```

判断：`bad interpreter` → CRLF 或解释器路径不对；`Permission denied` → 权限位、只读 FS、`noexec` 三选一排查。

## 4. 速查表

| 命令 | 用途 | 示例 |
|---|---|---|
| `ls -lah` | 含隐藏、权限、人类可读大小 | `ls -lah /data/app` |
| `cp -a` | 保留属性递归复制 | `cp -a /data/app /data/app.bak` |
| `mv` | 移动/改名 | `mv /data/upgrade/pkg /data/upgrade/pkg.bak` |
| `rm -rf` | 递归删除（高危） | 先 `ls -ld` 预演，只删确认路径 |
| `mkdir -p` | 建多级目录 | `mkdir -p /data/upgrade/pkg` |
| `ln -sf` | 覆盖建软链接 | `ln -sf /data/app/bin/agent /data/app/agent` |
| `readlink` | 读链接目标 | `readlink /data/app/agent` |
| `basename`/`dirname` | 取文件名 / 目录 | `basename /data/a.tar.gz` |
| `find` | 按条件查找/处理 | `find /data -name "*.log" -mtime +7` |
| `tar -czf` | 打包压缩 | `tar -czf /data/l.tgz -C /data/log .` |
| `tar -tzf` / `-xzf` | 看包 / 解包 | `tar -tzf l.tgz`；`tar -xzf l.tgz -C /data/out` |
| `sha256sum` / `md5sum` | 校验 | `sha256sum pkg.tgz` |
| `du -sh` + `sort -h` | 占用与排序 | `du -sh /data/* \| sort -h` |
| `file` / `stat` | 类型 / 权限 / 时间 | `file run.sh`；`stat run.sh` |
| `tr -d '\r'` | 去 CRLF | `tr -d '\r' < in.sh > out.sh` |

## 5. 坑与注意

- `rm -rf` 前必须预演；变量用 `"$dir"` 并检查非空，别直接对通配符递归删除。
- `tar` 解包会覆盖同名文件：先 `-tzf` 看内容、先备份、再解到独立目录。
- 绝对路径打包会埋雷：统一 `-C` 进目录后用 `.` 打包。
- 权限/属主在 FAT32 U 盘、只读根、`noexec` 挂载上会丢或失效，`chmod` 不是万能的。
- BusyBox 与 GNU 差异大：`find -printf/-newermt`、`sort -h`、`sed -i` 的 `\r`、`tar --strip-components` 都可能不支持，先 `--help` 或小样本验证。
- 只读 FS 写失败报 `Read-only file system`，要和空间满（`No space left on device`）、权限不足（`Permission denied`）区分开。
- 跨设备拷来的脚本先 `file` 看 CRLF 与架构，再执行；执行位可能在拷贝中丢失。
- `dd`/`mkfs`/`fdisk` 写错设备会直接毁数据，本笔记不给完整写盘示例；测试前确认设备名并备份。
- 拔 U 盘/SD 前先 `sync`、`umount`，否则可能丢包或损坏文件系统。

## 6. 自测题（5 题）

1. `cp -a` 和 `cp -r` 有什么区别？答：`-a` 递归并保留权限、时间、属主、软链接；`-r` 只递归复制，属性可能丢。
2. 找出 7 天前的 `.log` 并打包，命令怎么写？答：`find /data/log -name "*.log" -mtime +7 -type f`，再 `tar -czf /mnt/usb/logs.tar.gz -C /data/log .`。
3. 解包前应先做哪两件事？答：`df -h` 看空间、`tar -tzf` 看包内路径和内容；覆盖前先备份。
4. 脚本报 `bad interpreter: No such file or directory` 怎么排查？答：`file` 看是否 CRLF，用 `tr -d '\r'` 去掉；再确认 `#!` 解释器路径存在且有执行位。
5. 为什么 `df` 显示满但 `du` 加起来不大？答：文件被删但进程仍打开、空间没释放，或文件系统预留/快照导致；可查 `/proc/<pid>/fd` 对应进程。
