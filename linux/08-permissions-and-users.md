# 权限与用户：ls -l、chmod/chown、umask 与特殊位

> 更新：2026-12-08 ｜ 标签：Linux, 权限, chmod, chown, umask, setuid, sudo ｜ 适用：AArch64 嵌入式 Linux（5.10）

## 1. 这一篇讲什么

设备上「文件明明在，就是跑不起来/写不进去」，一半以上是权限问题。嵌入式现场比通用 Linux 多两层干扰：**命令集可能是 BusyBox**（选项少、报错短）、**根文件系统可能是只读的**（`chmod` 直接报 `Read-only file system`，不是配错权限）。本篇先教「读权限」（`ls -l`、`id`），再教「改权限」（`chmod`/`chown`/`umask`），最后讲特殊位、ACL 与脚本执行条件。

覆盖：`ls -l` 逐段读法；`chmod` 符号法/八进制、递归与软链接行为；`chown`/`chgrp`；`umask`；`id`/`whoami`/`groups`、`/etc/passwd`、`/etc/group`、`su`、`sudo -l`；setuid/setgid/sticky、ACL（若存在）；shebang、`chmod +x`、`noexec` 挂载。**约定**：用户/组示例用 `appuser:appgroup`，路径用 `/opt/app`、`/data/log`，不出现真实用户名与公司信息；**先 `id` + `ls -l` 确认，再动手**，`chmod -R`、`chown -R` 一律按危险命令对待。

## 2. 核心内容

### 2.1 ls -l：逐段读权限

**作用**：权限排查的起点，一行同时给出类型、权限模式、属主属组、链接数、大小、时间。

**示例（合成输出）**
```bash
-rwxr-x--- 1 appuser appgroup 10240 Dec  8 10:00 app.bin
drwxr-xr-x 2 root    root      4096 Dec  8 09:30 conf.d
lrwxrwxrwx 1 root    root         7 Dec  8 09:00 current -> release
```

**逐段解释**

| 段 | 示例 | 含义 |
| --- | --- | --- |
| 第 1 字符 | `- d l c b s p` | 普通文件 / 目录 / 软链接 / 字符设备 / 块设备 / socket / 管道 |
| 第 2–10 字符 | `rwx` `r-x` `---` | 属主 / 属组 / 其他人的权限，三组各三位 |
| 第 11 字符（若有） | `+` / `.` | `+` 有 ACL；`.` 为 SELinux 标记（视系统） |
| 链接数 | `1` / `2` | 硬链接数；目录通常 ≥2（`.` + `..`），不是文件打开次数 |
| 属主 / 属组 | `appuser appgroup` | 显示数字 uid/gid 说明名字解析失败（数据库缺条目） |
| 大小 | `10240` | 文件字节数；目录是目录项占用；设备是主/次设备号 |
| 时间 / 名字 | `Dec  8 10:00` | 默认 mtime；软链接显示为 `名字 -> 目标` |

**常用选项**：`ls -ld` 看目录本身；`ls -ln` 数字 uid/gid；`ls -lR` 递归；BusyBox 选项较少，`--time-style` 等未必支持，以 `ls --help` 为准。

**测试场景**：`-rw-r----- 1 root appgroup ... app.log` 表示 root 可读写、appgroup 组可读、其他人无权限；`appuser` 在该组则可读、不可写——这是「服务写日志失败」的第一判断。

**注意 / 坑**：权限位不等于能写，还要看挂载只读、ACL、`noexec`；目录的 `r` 是能列文件名，`x` 是能进入/访问目录内文件，两者独立。

### 2.2 chmod：符号法与八进制

**作用**：改权限模式。符号法表达「对谁加减什么」，八进制表达目标状态（读 4 / 写 2 / 执行 1，三位依次对应属主/属组/其他人）。

**常用选项（符号法）**

| 对象 | 操作 | 权限 |
| --- | --- | --- |
| `u`/`g`/`o`/`a`（属主/属组/其他人/全部） | `+`/`-`/`=`（加/减/设） | `r`/`w`/`x`；`s`/`t` 特殊位；`X` 仅目录或已有执行位时加 x |

**示例**
```bash
chmod u+x /opt/app/run.sh
chmod 644 /data/config.ini; chmod 600 /data/private.key
chmod -R u+rwX /data/app        # 递归；X 只给目录或已有执行位的文件加 x
```

**测试场景**：解压/拷贝后脚本丢了执行位用 `chmod +x`；日志需要组可读用 `640`；目录需要组可进入用 `750`。

**注意 / 坑**：`chmod -R` 会改目录、文件和所有子项，可能把 600 私钥变成公开可读、把无执行位脚本变成可执行；先 `ls -lR`/`find` 看清范围，按类型分开设（如 `find <目录> -type d -exec chmod 755 {} +`、`find <目录> -type f -exec chmod 644 {} +`）。软链接自身权限无意义（固定 `lrwxrwxrwx`），GNU `chmod` 默认跟随软链接改目标，改前 `readlink -f` 确认；只读根下报 `Read-only file system`。八进制保留特殊位必须写四位（`4755`）。

### 2.3 chown / chgrp：改属主属组

**作用**：权限问题的根因常常是「属主/属组不对」，而不是模式不够。

**常用选项**

| 选项 | 作用 | 备注 |
| --- | --- | --- |
| `-R` | 递归 | 范围最大，先 `find` 确认 |
| `-h` | 改软链接本身而非目标 | GNU 有；BusyBox 视版本 |
| `--reference=<文件>` | 以另一文件为模板 | GNU；BusyBox 未必 |

**示例**
```bash
chown appuser:appgroup /data/log/app.log
chgrp appgroup /data/log/app.log
chown -R appuser:appgroup /data/app    # 危险：先确认目录范围
```

**测试场景**：root 手工创建日志、服务以 appuser 运行导致写失败；共享目录用 `chgrp` + 组权限（如 2770）解决，不要给所有人 777。

**注意 / 坑**：**`chown` 默认作用于软链接指向的目标**（除非用 `-h`）；`chown -R` 路径写错（多一个 `/`、指到 `/`）会改坏大量系统文件，执行前把整条命令读一遍；普通用户不能把文件 chown 给别人；只读挂载下失败原因同 chmod。BusyBox 支持 `-R`、`-h`、`-L/-H/-P` 的一部分，以 `chown --help` 为准。

### 2.4 umask：默认权限从哪来

**作用**：`umask` 是进程属性，表示创建文件/目录时屏蔽掉的权限位；默认权限 = 程序基线 `& ~umask`。

| 对象 | 基线 | umask 022 | umask 077 | umask 002 |
| --- | --- | --- | --- | --- |
| 普通文件 | `666` | `644` | `600` | `664` |
| 目录 | `777` | `755` | `700` | `775` |

**示例**
```bash
umask          # 查看（常见 022）
umask 022      # 仅当前 shell 及其子进程有效
```

**测试场景**：服务生成的日志只有 600、PC 工具读不到；同一个程序串口手工启动和服务启动权限不同。先查启动脚本/服务配置的 umask，再决定改 umask 还是改用组权限 640。

**注意 / 坑**：umask 只影响新建文件，不改已存在文件；程序 `open()` 显式传 mode 也仍被削减；root 同样受 umask 影响（但能绕过读写检查）。全局改登录 shell 的 `/etc/profile`，服务在 init 脚本显式 `umask 022`（或 systemd 服务 `UMask=`）更可控。

### 2.5 id、whoami、groups 与用户数据库

**作用**：排查第一步是确认「当前是谁、在哪些组、目标文件属于谁」。

**常用选项**

| 命令 | 选项 | 作用 |
| --- | --- | --- |
| `id` | `-u` / `-g` / `-G` / `-n` | uid / 主组 / 所有组 / 显示组名（`-n` 视版本） |
| `whoami` | 无 | 当前用户名，等价 `id -un` |
| `groups` | 无 | 当前用户所属组；BusyBox 通常有 |

**示例**
```bash
id; id -u         # uid=0 即 root
id -nG            # 组名形式
ps -o user,pid,cmd -p 1234    # 服务实际运行用户，1234 换成实际 PID
```

**/etc/passwd（7 段）**：`用户名:密码占位:uid:gid:描述:家目录:登录 shell`，如 `appuser:x:1000:1000:App User:/home/appuser:/bin/sh`；`x` 表示密码在 `/etc/shadow`，`*`/`!` 通常是禁用登录；uid 0 即 root；shell 为 `/bin/false`、`/sbin/nologin` 的账号不能交互登录。**/etc/group（4 段）**：`组名:密码占位:gid:成员列表`，如 `appgroup:x:1000:appuser,testuser`。

**测试场景**：服务写日志失败：先用 `ps` 或 `/proc/<pid>/status` 的 `Uid:` 确认服务实际用户，再 `id <用户>` 看组，最后 `ls -l` 对比属主属组。

**注意 / 坑**：改用户/组优先 `adduser`/`addgroup` 或 `useradd`/`passwd`；手工编辑 `/etc/passwd`、`/etc/group` 写坏格式会导致登录失败甚至进不去系统，GNU 的 `vipw`/`vigr` 有检查，BusyBox 没有；只读根上不能改用户数据库，需改镜像或临时 remount（见存储篇）；名字显示成数字 uid 不代表权限坏了。

### 2.6 su 与 sudo

**作用**：`su` 切换用户并启动 shell；`sudo` 按授权以他人身份执行单条命令。

**示例**
```bash
su -                    # 切到 root 并加载 root 环境（要密码）
su - appuser            # 切到指定用户
su -c 'id' appuser      # 以该用户执行一条命令
sudo -l                 # 当前用户能执行哪些命令（排查第一步）
sudo -u appuser id      # 以指定用户执行
```

**测试场景**：「普通用户手工能跑、服务跑失败」时，分别用 `su - <用户>` 与 `sudo -u <用户>` 执行同一命令，区分环境差异和权限差异。

**注意 / 坑**：`su` 不带 `-` 会保留当前 PATH，容易「切换后找不到命令」，排查优先 `su -`；BusyBox 的 `su` 选项更少，以 `su --help` 为准。嵌入式系统常常**没有 sudo**（BusyBox 默认不带）；`sudo -l` 需要用户本身有 sudo 权限；改 `/etc/sudoers` 必须用 `visudo`，写错会让所有 sudo 失效且很难修回；`sudo` 默认清理环境（env_reset），与 su 表现可能不同。

### 2.7 特殊位：setuid / setgid / sticky

**作用**：三个特殊位改变执行身份或删除行为，`ls -l` 中显示为 `s`/`t`。

| 位 | 八进制 | 作用在文件 | 作用在目录 |
| --- | --- | --- | --- |
| setuid | `4000`（u+s） | 以文件属主身份运行 | Linux 忽略 |
| setgid | `2000`（g+s） | 以文件属组身份运行 | 新建文件/子目录继承目录的组 |
| sticky | `1000`（o+t） | 无意义 | 目录内文件只有属主/root 能删（`/tmp` 1777） |

**示例**
```bash
ls -ld /tmp                    # drwxrwxrwt
chmod g+s /data/shared
chmod +t /data/uploads
chmod 4755 /opt/app/tool       # setuid；谨慎，先确认属主和必要性
```

**安全检查（测试常用）**：`find / -xdev -perm -4000 -type f`（setuid）、`find / -xdev -perm -2000 -type f`（setgid），末尾加 `2>/dev/null` 过滤权限报错。

**测试场景**：升级/换版本后与基线比对 setuid/setgid 列表；自研工具需要访问串口时用组的读写权限（如 tty 组），不要加 setuid。

**注意 / 坑**：setuid 只对**二进制可执行文件**有效，**Linux 忽略脚本 shebang 上的 setuid**；setuid root 程序有漏洞即提权通道；挂载选项 `nosuid` 会让该分区 setuid 失效（U 盘、数据分区常带）；sticky 只防互相删除、不防读取，敏感数据别放 `/tmp`；只读根下这些位改不了。

### 2.8 ACL（若文件系统与工具支持）

**作用**：不改属主/属组，给单个用户或组追加权限；`ls -l` 权限末尾出现 `+` 即表示有 ACL。

```bash
getfacl /data/log/app.log              # 查看（若命令存在）
setfacl -m u:testuser:r /data/log/app.log
setfacl -b /data/log/app.log           # 清空 ACL
```

**测试场景**：多人共用目录、不能改属主又需要给特定账号权限时。

**注意 / 坑**：BusyBox 一般不带 `getfacl`/`setfacl`，嵌入式镜像常裁剪；vfat/exfat 不支持 ACL；`chmod` 会调整 ACL mask，可能改变 ACL 实际生效权限；权限看起来够却访问不了时，看 `+` 并 `getfacl`。

### 2.9 执行脚本：shebang、chmod +x 与 noexec

**作用**：脚本能跑需同时满足：有执行位（或显式解释器）、shebang 指向的解释器存在、挂载点没有 `noexec`。

```bash
head -n 1 /opt/app/run.sh     # 看 shebang，例如 #!/bin/sh
chmod +x /opt/app/run.sh      # 否则 Permission denied
/opt/app/run.sh               # 依赖 shebang
bash /opt/app/run.sh          # 显式解释器：不需要执行位，能读即可
. /opt/app/run.sh             # source：当前 shell 中执行，影响当前环境
```

**失败对照**

| 报错 | 常见原因 |
| --- | --- |
| `Permission denied` | 缺执行位；`noexec`；文件系统权限；ACL/SELinux |
| `bad interpreter: No such file or directory` | shebang 解释器不存在（如 `/bin/bash` 但只有 ash）；CRLF 行尾 |
| `command not found` | 没写 `./`；PATH 不对；名字拼错 |
| `Read-only file system` | 落盘路径只读，不是执行权限问题 |

**测试场景**：升级脚本不可执行、服务启动脚本权限不对时按报错对照判断；`noexec` 用 `findmnt -T /data` 看 OPTIONS。

**注意 / 坑**：shebang 必须写绝对路径且在文件第一行，通用脚本写 `#!/bin/sh` 最稳（设备可能只有 BusyBox ash）；Windows 编辑的 CRLF 会让 shebang 报错但路径没错，保存为 LF；数据分区/U 盘默认 `noexec` 是安全设计，需要时用 `sh /data/x.sh` 显式执行，不要把整个分区 remount 成 exec；只读根上脚本可能没有执行位也无法 chmod，用 `sh <脚本>` 运行。

## 3. 测试场景

1. **Permission denied 定位**：`id` 确认用户/组 → `ls -l` 看文件与目录 → **逐级检查路径上每级目录的 `x` 位** → `findmnt -T` 排除只读/`noexec` → `getfacl` 看 ACL（若支持）；结论要落到「缺哪一位/哪个组」，而不是直接 777。
2. **服务运行用户与文件属主**：`ps -o user,pid,cmd` 或 `/proc/<pid>/status` 确认服务实际用户 → `id` 看组 → 对比数据/日志/配置的属主属组。常见问题是服务以 appuser 跑、日志却被 root 创建成 644。
3. **日志属主修复**：日志 `root:root 644`、服务 `appuser` 写失败。正确修复：`chown appuser:appgroup` 日志与所在目录，文件 640、目录 750；同时检查轮转后新文件的创建者与 umask，否则过一段时间又坏。
4. **U 盘权限（uid/gid）**：vfat/exfat 没有 Unix 属主，普通用户能否读写取决于挂载选项。`umount` 后用 `uid=`（普通用户）、`gid=`、`umask=0022` 重新挂载，只读场景加 `ro`；不要对整卡 `chmod -R 777`（vfat 上本来也不生效）。
5. **SUID/SGID 检查**：升级或换版本后跑 `find / -xdev -perm -4000 -type f` 与 `-2000`，和基线比对；发现异常 setuid 文件先记录路径/属主/模式，再按流程上报；只读根上无法清除，需在镜像/升级包层面处理。
6. **chmod -R 误操作恢复**：立即停止写入并记录现状（`ls -lR > /tmp/perm.list`）；恢复思路：目录 755、文件按类型 644/640/600、脚本 755、私钥 600；优先从版本库/升级包恢复，没有基线则按功能逐项验证。

## 4. 速查表

**常用模式**

| 模式 | 权限 | 典型用途 |
| --- | --- | --- |
| `644` | `rw-r--r--` | 配置文件、只读数据 |
| `640` | `rw-r-----` | 日志（属主写、组可读） |
| `600` | `rw-------` | 私钥、口令、单用户数据 |
| `755` | `rwxr-xr-x` | 目录、可执行程序 |
| `700` | `rwx------` | 仅属主可访问的目录 |
| `1777` | `rwxrwxrwt` | 公共可写目录（sticky，如 `/tmp`） |

**umask 对照**：`022` → 文件 `644`/目录 `755`；`027` → `640`/`750`；`077` → `600`/`700`；`002` → `664`/`775`。

**BusyBox 与 GNU 差异（以设备 `cmd --help` 为准）**

| 功能 | GNU | BusyBox 常见 | 替代/备注 |
| --- | --- | --- | --- |
| `chmod`/`chown` 的 `--reference`/`--from` | 支持 | 未必 | 手工八进制或 `find -exec` |
| `chmod`/`chown` 的 `-h` | 支持 | 视版本 | 先 `readlink -f` 确认目标 |
| `umask -S` | 支持 | 未必 | 直接看数字 |
| `getfacl`/`setfacl` | 需 acl 包 | 通常没有 | 用组权限替代 |
| `sudo` | 需安装 | 通常没有 | `su` 或直接 root |
| `vipw`/`vigr` | 需 util-linux | 没有 | 改前备份，优先 `adduser` |

## 5. 坑与注意

1. **`chmod -R 777` 不是修复权限的方法**：它把「权限不够」变成「谁都能改」，是安全漏洞，也掩盖真正的属主/组问题。先 `id` + `ls -l` 定位缺哪一位，再做最小修改。
2. **`chown` 跟随软链接**：`chown appuser /opt/app/current` 改的是链接目标；批量操作前 `find -type l` 看清关系。
3. **root 创建的文件普通用户改不了**：日志/状态文件被 root 手工创建后，服务以普通用户运行就写失败；属主/组/umask 要在部署脚本里设计好，而不是事后救火。
4. **umask 默认差异**：串口登录、cron、服务启动的 umask 可能不同，出现「手工能跑、开机不行」；查服务启动脚本的 umask/UMask。
5. **noexec 挂载**：U 盘/数据分区常带 `noexec`，脚本直接执行会 Permission denied；用解释器显式执行，不要 remount exec。
6. **只读根下 chmod/chown 失败**：报错是 `Read-only file system`，不是权限不够；先 `findmnt -T` 判断，而不是反复改权限。

## 6. 自测题

1. **Q：一行 `-rw-r----- 1 root appgroup 1024 ... app.log`，`appuser` 属于 `appgroup`，能读/能写吗？** 答：能读（组权限 `r`），不能写（组无 `w`，其他人无权限）；要写需 root 或调整属主/模式。
2. **Q：`umask` 为 `022` 时，新建文件和新建目录的默认权限分别是多少？** 答：文件 `644`（666 & ~022），目录 `755`（777 & ~022）。
3. **Q：脚本 shebang 是 `#!/bin/bash`，设备只有 BusyBox 的 `/bin/sh`，`chmod +x` 后运行会怎样？怎么处理？** 答：报 `bad interpreter: No such file or directory`；改为 `#!/bin/sh`（或设备存在的解释器），或显式 `sh 脚本` 执行；从 Windows 拷入的还要先排除 CRLF。
4. **Q：为什么 `/tmp` 是 `1777`？sticky 位解决什么问题？** 答：让所有人可写、但文件只有属主/root 能删除或改名，避免公共目录互相删文件；它不提供读隔离。
5. **Q：服务写日志报 `Permission denied`，按什么顺序排查？** 答：`ps`/`/proc/<pid>/status` 确认运行用户 → `id` 看组 → `ls -l` 看日志与目录属主/模式 → 逐级目录 `x` 位 → `findmnt -T` 排除只读/noexec → `getfacl` 看 ACL；最后做最小改动，而不是 777。
