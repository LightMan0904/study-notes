# 存储与挂载：df/du、块设备、mount 与只读根文件系统

> 更新：2026-12-08 ｜ 标签：Linux, 存储, 挂载, df, du, mount, fstab, overlay ｜ 适用：AArch64 嵌入式 Linux（5.10）

## 1. 这一篇讲什么

记录仪/中控上的存储问题，现象往往只有一句「写不进去」。排查主线固定为四步：**先看空间（df/du）→ 再看设备是否识别（lsblk/blkid）→ 再看挂载关系（mount/findmnt）→ 最后才动手改**。顺序反过来，很容易在没搞清楚设备时就 remount 或格式化，把小问题变成不可逆事故。

本篇覆盖：`df -h`/`df -i`（inode 满）、`du -sh`/`du -x`/找大文件；`lsblk`、`blkid`、`fdisk -l`、`mount`、`findmnt`；ext4/vfat/exfat/squashfs/tmpfs/overlay 与 `-o ro,rw,sync,noatime,uid,gid,umask`、loop 挂载；`/etc/fstab` 字段、UUID、`mount -a`、`nofail`；只读根判断、`remount,rw` 风险与还原、squashfs/overlay 限制；USB/SD 排查、`sync`、`dd`/`mkfs` 高危边界。

**约定**：设备名用 `/dev/sdX`、`/dev/mmcblkXpY`；示例输出为合成数据；UUID 用 `<uuid>` 占位。命令集可能是 BusyBox，GNU 专属选项会标注，**不确定的以设备 `cmd --help` 为准**。任何写设备的操作（remount rw、dd、mkfs、改 fstab）先确认「设备、挂载点、备份」。

## 2. 核心内容

### 2.1 df 与 du：容量、inode 与占用

**作用**：`df` 按文件系统统计块和 inode，回答「满没满」；`du` 按目录累计占用、`du -x` 不跨文件系统，回答「谁占的」；找单文件用 `find -size`。

**常用选项**

| 命令 | 选项 | 作用 |
| --- | --- | --- |
| `df` | `-h` / `-i` / `-T` / `-k` | 人类可读 / inode 用量 / 文件系统类型 / 1K 块；BusyBox 对 `-i`、`-T` 支持视版本 |
| `du` | `-s` / `-h` / `-x` / `-d N` / `-a` | 汇总 / 可读 / 不跨挂载点 / 深度 / 含普通文件；GNU 还有 `--max-depth`、`--exclude` |

**示例**

```bash
df -h; df -i /data                     # 先块后 inode；df -i 看 IUse%
du -sh /data/log                       # 单目录总量
du -xhd1 /data | sort -n               # 逐层找最大子目录（sort -h 不支持就用 -n）
du -xa /data | sort -n | tail -n 20    # 最大的文件/目录
find /data -xdev -type f -size +50M 2>/dev/null
```

**测试场景**：应用报 `No space left on device` 时先 `df -h`；Use% 不高再 `df -i`——日志/状态文件多而小时 inode 先耗尽，块空间再多也写不进。df 显示满、du 合计很小，常见是进程占着已删除文件（看 `/proc/<pid>/fd`，或 `lsof +L1` 若支持）。

**注意 / 坑**：`df` 只统计已挂载文件系统；overlay 根的 `df` 是上层可写层，需与 `findmnt` 对照；ext4 默认给 root 保留约 5%，Use% 接近 100% 时普通用户已写失败；`du` 不加 `-x` 会把 `/proc`、已挂载 SD 卡算进来，且全盘扫会拖慢录像。

### 2.2 lsblk、blkid、fdisk -l、findmnt：先只读看清

**作用**：`lsblk` 看设备/分区/挂载点树，`blkid` 看文件系统类型与 UUID/LABEL，`fdisk -l` 看分区表与容量，`findmnt` 从挂载点反查来源与选项。四个都是查看类命令，**先看清再动手**。

**常用选项**

| 命令 | 关键选项 | 用途与备注 |
| --- | --- | --- |
| `lsblk` | `-f`（FSTYPE/UUID）、`-o`、`-p` | BusyBox 通常没有；替代 `cat /proc/partitions` |
| `blkid` | 直接跟设备：`blkid /dev/sdX1` | BusyBox 有简化版 |
| `fdisk -l` | 只读查看分区表 | 不带 `-l` 会进交互；BusyBox 对 GPT 支持视版本 |
| `findmnt` | `-T /data`、`-t ext4`、`-n -o 列` | 通常没有；替代 `cat /proc/mounts`、`mount` |

**示例**

```bash
lsblk -f
blkid /dev/mmcblkXpY
fdisk -l /dev/mmcblkX
findmnt -T /data
findmnt -n -o TARGET,SOURCE,FSTYPE,OPTIONS /
cat /proc/mounts | grep ' /data '      # findmnt 缺失时
```

**测试场景**：SD 卡插上不识别：`dmesg | tail` 看枚举 → `lsblk` 看节点 → `blkid` 看 FS → `findmnt` 看挂载。升级前存下 `fdisk -l`、`findmnt` 基线，升级后对比分区与挂载是否变化。

**注意 / 坑**：`fdisk` 不带 `-l` 是交互式分区编辑，误按 `w` 就写分区表；只查看用 `fdisk -l`，进交互后立刻 `q`。设备名会漂移（USB 插拔顺序、SD 枚举），fstab/脚本别硬编码 `/dev/sdX`，用 UUID/PARTUUID。`mmcblkXboot0/1` 是 eMMC 引导分区，不是数据分区，任何写操作前先确认。

### 2.3 mount / umount：挂载与卸载

**作用**：`mount` 把设备/镜像/虚拟文件系统挂到目录；`umount` 撤销挂载并让缓存有机会落盘。

**常用选项**

| 选项 | 作用 | 备注 |
| --- | --- | --- |
| `-t TYPE` | ext4/vfat/exfat/squashfs/tmpfs/overlay | 嵌入式建议显式指定 |
| `-o ro` / `-o rw` | 只读 / 读写 | 排查、看升级包先用 `ro` |
| `-o sync` / `-o noatime` | 同步落盘 / 不更新 atime | `sync` 很慢；`noatime` 减少写放大 |
| `-o uid=,gid=,umask=` | 指定属主/属组/权限掩码 | 仅 vfat/exfat 等无 Unix 属性的 FS 有效 |
| `-o loop` | 普通文件当块设备 | 看 rootfs.img/升级包 |
| `-o remount` | 重新挂载改选项 | **高危**，见 2.5 |

**示例**

```bash
mkdir -p /mnt/sd
mount -t ext4 -o ro,noatime /dev/mmcblkXpY /mnt/sd
mount -t vfat -o ro,uid=1000,gid=1000,umask=0022 /dev/sdX1 /mnt/usb
mount -t exfat -o ro /dev/sdX1 /mnt/usb       # 无 exfat 驱动会报 unknown filesystem type
mount -t squashfs -o ro,loop /opt/update/rootfs.img /mnt/img
mount -t tmpfs -o size=32m,mode=0755 tmpfs /run/work
umount /mnt/sd
```

**测试场景**：U 盘/SD 只读挂载拷日志；loop 只读挂载升级镜像核对版本文件；tmpfs 承接运行时临时文件，避免写只读根。卸载前 `sync`。

**注意 / 坑**：卸载前先 `sync`；`umount` 返回成功不代表 SD 卡内部缓存写完，拔卡前再等 1–2 秒并确认 `dmesg` 无 I/O 错误。报 `target is busy` 时先 `findmnt -T`、`lsof`/`fuser -m`（若支持）找进程，或检查 shell 是否 `cd` 在挂载点内；**`umount -l` 只是掩盖问题**，不要当常规手段。挂载到非空目录会遮盖原内容，挂载前 `ls -A` 确认。只读根下挂载点要选 `/run/media`、`/tmp` 等可写位置。overlay 的 upper/workdir 必须同一文件系统且 workdir 为空。

### 2.4 /etc/fstab：开机自动挂载

**作用**：描述开机和 `mount -a` 要挂什么、挂到哪、用什么选项；写错会直接影响启动，是最不能随手改的文件之一。

**字段**

| 字段 | 含义 | 示例 | 备注 |
| --- | --- | --- | --- |
| 1 设备 | 挂载源 | `UUID=<uuid>` | 用 UUID/PARTUUID，别写 `/dev/sdX` |
| 2 挂载点 | 已存在目录 | `/data` | 目录不存在会失败 |
| 3 类型 | 文件系统 | `ext4` | vfat/exfat 要写对 |
| 4 选项 | 挂载选项 | `defaults,noatime,nofail` | 逗号分隔；`nofail` 支持见下 |
| 5 dump | 备份标记 | `0` | 恒为 0 |
| 6 fsck | 开机检查顺序 | `0`/`2` | ext4 数据分区常用 2，vfat/exfat 用 0 |

**示例**

```bash
blkid /dev/mmcblkXpY             # 取 UUID，不要照抄示例
# UUID=<uuid>  /data  ext4  defaults,noatime,nofail  0  2
mount -a                         # 改完立即验证，别等重启
findmnt -T /data
```

**测试场景**：数据分区开机自动挂载；升级后分区 UUID 变化要同步 fstab；样机常缺 SD 卡，用 `nofail` 避免开不了机。把 fstab 改动纳入升级/换机检查项。

**注意 / 坑**：改前备份（`cp /etc/fstab /etc/fstab.bak`），改后 `mount -a` 验证。fstab 写错（设备/挂载点不存在、类型错、选项非法）在启动阶段可能卡住或进 emergency shell，串口上只看到停住不动。`nofail` 是 util-linux/systemd 的约定，BusyBox 的 `mount -a` 可能报 unknown option，**必须在目标设备上验证**。只读根上 fstab 改不动，见 2.5。

### 2.5 只读根文件系统、squashfs 与 overlay

**先判断**

```bash
findmnt -T /                          # 看 FSTYPE/OPTIONS；没有就用下一行
cat /proc/mounts | grep ' / '         # OPTIONS 含 ro 即只读挂载
touch /probe_write && rm -f /probe_write   # 写探针；成功务必删掉
```

只读根常见来源：根是 squashfs/erofs 等只读文件系统；ext4 根被启动参数 `ro` 挂载；分区/设备被设为只读；overlay 没有可写上层。

**`mount -o remount,rw /` 的风险与还原**

- 只对**可写的块设备文件系统**（如 ext4）有意义；squashfs/erofs/iso9660 本身不可写，remount rw 必然失败，重试也不会成功。
- 对 ext4 根 remount rw 后系统真的会写根分区：掉电、写满、进程误写都可能损坏文件系统，且通常无法原地回滚。
- 动手前：`findmnt -T /` 记录 FSTYPE/OPTIONS，`df -h /` 看余量，确认没有正在写卡的进程，重要配置先备份到 `/data` 或 PC。
- 还原：`sync` 后 `mount -o remount,ro /`，带上记录的原选项（部分实现 remount 会覆盖选项），再 `findmnt -T /` 确认回到 ro。
- 临时改配置优先写 `/data`、`/run` 或 overlay 上层，不要为了改一行配置把根长期改成可写。

**squashfs / overlay 限制**：squashfs 是压缩只读镜像，任何修改都失败，「升级」是换整个分区/镜像；overlay = 只读下层 lowerdir（如 squashfs）+ 可写上层 upperdir + workdir（须与 upper 同一文件系统且为空），修改写上层、删除靠 whiteout，`df` 看到的多是上层容量；upper 在 tmpfs 时重启即丢，只适合临时测试。示意：

```bash
mount -t overlay overlay \
  -o lowerdir=/ro,upperdir=/data/overlay/upper,workdir=/data/overlay/work /mnt/newroot
```

内核需支持 overlay（`cat /proc/filesystems | grep overlay`）；BusyBox 的 mount 对长 `-o` 组合支持如何，以 `mount --help` 为准。

**测试场景**：应用写日志报 `Read-only file system`——先判断是权限不足还是挂载只读，再确认日志本应写到哪个分区；确需改根时按上面步骤记录、备份、remount rw、改完 `sync` 并 remount ro 还原。

### 2.6 USB / SD 热插拔排查

```bash
dmesg | tail -n 50                    # 插拔前后各看一次
lsblk -f                              # 设备/分区/FS 是否出现
cat /proc/filesystems | grep -i exfat # 内核是否支持 exfat
mkdir -p /run/media/sd                # 只读根下用 /run 等可写位置
mount -t exfat -o ro,uid=1000,gid=1000,umask=0022 /dev/sdX1 /run/media/sd
sync; umount /run/media/sd
```

- `dmesg` 出现 `new high-speed USB device` / `mmc0: new ... SD card` 说明硬件层识别；`error -110`、`timeout`、`I/O error` 多为卡、卡槽、供电或接触问题。
- 设备在但分区不出现：分区表/文件系统问题，用 `fdisk -l`、`blkid` 只读确认，不要一上来就 mkfs。
- 挂载报 `unknown filesystem type 'exfat'`：内核没编 exfat 或模块没加载（`lsmod | grep exfat`）。5.10 内核通常自带 exfat 驱动，但嵌入式配置可能裁掉；没有内核驱动时只能看是否提供用户态 exfat-fuse（更慢）。
- vfat/exfat 没有 Unix 权限概念，属主/权限由 `uid`/`gid`/`umask` 决定；ext4 卡按实际文件权限。
- 未卸载拔卡后常见 `Volume was not properly unmounted`：先只读挂载拷出数据，在 PC 上修复，别在设备上对未卸载文件系统跑 fsck。

### 2.7 sync、dd、mkfs：落盘与高危命令

**sync**：把页缓存刷到存储，拔卡、断电、`umount` 前执行；BusyBox 一般不支持 `-f <路径>`（GNU 才有），只能全局刷；`sync` 返回不代表 SD 卡内部缓存已写完。

**dd（高危）**：用途只有三类——只读采样/校验（如 `dd if=/dev/sdX of=/tmp/head.bin bs=512 count=1`，读设备、写可写分区）、把镜像写到确认过的测试设备、在专用测试分区做顺序写测速。`dd` 没有任何确认步骤，`if=`/`of=` 写错就是不可逆的数据损坏。**本文不提供可直接复制的写设备命令**；真要写时必须：`lsblk`/`blkid` 核对设备、`umount` 目标、确认容量、备份原数据、双人复核，且 `of=` 绝不能是根分区、eMMC 引导分区或升级分区。`status=progress` 是 GNU 特性，BusyBox 通常没有。

**mkfs（高危）**：把 U 盘/SD 或测试分区格式化为 vfat/exfat/ext4，用于外场数据交换测试；会**清空目标分区**且不可撤销。执行前必须 `umount`、`blkid` 核对、确认不是根/数据/升级分区、记录原分区表与文件系统；具体命令因设备而异（`mkfs.<类型> <确认过的设备>`），本文不给可直接复制的整条命令。BusyBox 是否带 `mkfs.vfat`/`mkfs.ext4` 取决于编译配置，以 `which` 和 `--help` 为准。

## 3. 测试场景

1. **存储满（录像/日志写不进去）**：应用报 `No space left on device`。`df -h` 定位 → `df -i` 排除 inode → `du -xhd1` 逐层缩小 → `find -size` 找单文件 → 确认来源（日志轮转、录像未清理、升级包残留）。清理前先把要保留的日志拷到 PC。判据：`df -h` 恢复、应用能继续写。
2. **inode 满**：`df -h` 有空间仍写失败。`df -i` 看 IUse% → `find <分区> -xdev -type f | wc -l` 看量级 → 定位小文件目录（心跳、缓存、状态文件）→ 清理或调整程序策略。`df -h` 与 `df -i` 结论相反时，以 inode 为准。
3. **SD 卡不识别**：`dmesg | tail` 无枚举 → 硬件/卡槽/供电/卡本身；有枚举但无分区节点 → 分区表/文件系统；有节点但挂载失败 → 类型不支持或文件系统不干净。全程只读，不要先 mkfs。
4. **升级分区与升级包**：升级前 `findmnt`、`fdisk -l` 记录基线 → 升级包镜像 `mount -o ro,loop` 核对版本文件 → 升级后确认新分区是否自动挂载、mount 选项、只读性。风险：对升级分区 remount rw 或误 mkfs 会毁掉回滚能力。
5. **只读根导致写日志失败**：应用报 `Read-only file system`。`findmnt -T /` 判断根类型/选项 → 确认日志应写到哪个分区 → 把日志路径指到可写分区或交给日志服务 → 确需改根时按 2.5 记录、备份、remount rw、改完还原。判据：应用能写、根回到只读、串口无新报错。
6. **U 盘挂载后普通用户读不了**：vfat/exfat 默认 root 属主，权限由挂载选项决定。`umount` 后用 `uid=`/`gid=`/`umask=` 重新只读挂载；**不要 `chmod -R 777` 整卡**。

## 4. 速查表

**排查顺序**

| 现象 | 先看 | 再看 | 结论/动作 |
| --- | --- | --- | --- |
| 写不进去 | `df -h` | `df -i` | 块满 or inode 满 |
| 设备不出现 | `dmesg \| tail` | `lsblk` | `blkid` / `fdisk -l` |
| 挂载不对 | `findmnt -T <目录>` | `cat /proc/mounts` | 对照 fstab 对应行 |
| 只读异常 | `findmnt -T /` | FSTYPE + OPTIONS | 确认是否必须 remount |

**常用 mount 选项**：`ro`/`rw` 只读与读写；`noatime` 减少写；`sync` 同步写（慢但掉电安全）；`uid=`/`gid=`/`umask=` 仅对 vfat/exfat；`loop` 镜像当块设备；`nofail` 缺设备不阻塞启动（非所有实现支持）；`noexec`/`nosuid`/`nodev` 是 U 盘、数据分区常用安全选项。

**BusyBox 与 GNU 差异（以设备 `cmd --help` 为准）**

| 功能 | GNU/util-linux | BusyBox 常见 | 替代 |
| --- | --- | --- | --- |
| `lsblk`/`findmnt` | 有 | 通常没有 | `/proc/partitions`、`/proc/mounts`、`mount` |
| `df -T` / `df -i` | 支持 | 视版本 | `df --help` 确认 |
| `du --exclude` | 支持 | 未必 | `find` 过滤 |
| `sort -h` | 支持 | 未必 | `sort -n` |
| `remount` 保留原选项 | 较新版本会合并 | 可能整体覆盖 | 记录原 OPTIONS 显式带上 |
| `sync -f` | 支持 | 通常不支持 | 直接 `sync` |
| `dd status=progress` | 支持 | 通常不支持 | 无 |

## 5. 坑与注意

1. **没卸载就拔卡**：FAT/exFAT 报 `not properly unmounted`，轻则只读挂载，重则丢数据。先 `sync`、`umount`，确认无 I/O 错误再拔。
2. **umount busy 硬拔或直接用 `-l`**：先找占用进程/当前目录；`umount -l` 掩盖问题，只作临时手段。
3. **fstab 写错**：启动卡住或进 emergency shell。改前备份、改后 `mount -a` 验证；`nofail` 先在目标系统确认支持。
4. **挂载覆盖非空目录**：原内容被遮盖，误以为数据丢了；挂载前 `ls -A` 确认挂载点为空。
5. **dd 写错设备**：不可逆。`of=` 永远先 `lsblk`/`blkid` 核对、确认容量、备份；不要从网上整条复制。
6. **remount rw 后忘记还原**：根长期可写，掉电损坏风险上升。操作完毕 `sync` + remount ro + 复查。
7. **对 squashfs/erofs 反复尝试写**：只读文件系统不会因 remount 变可写，应改 overlay 上层或重烧镜像。
8. **`df` 满但 `du` 不大**：已删除但仍被进程占用的文件、overlay 上层、ext4 保留块都会造成差异，按原因处理。
9. **在设备上 fsck 未卸载分区**：可能二次损坏；只读挂载拷出数据，在 PC 或按平台流程修复。
10. **硬编码 `/dev/sdX`**：设备名会变，fstab 用 UUID/PARTUUID，脚本先 `blkid` 再操作。

## 6. 自测题

1. **Q：`df -h` 显示 `/data` 还有 20% 可用，应用却报 `No space left on device`，下一步查什么？** 答：`df -i` 看 inode；小文件多时 inode 先耗尽。
2. **Q：如何判断根文件系统是否只读？依据是什么？** 答：`findmnt -T /` 或 `cat /proc/mounts | grep ' / '`，看 OPTIONS 是否含 `ro`、FSTYPE 是否 squashfs/erofs；必要时用写探针（成功后删掉）。
3. **Q：fstab 里写 `/dev/sdX1 /data ext4 defaults 0 2` 有什么隐患？** 答：设备名会漂移，可能挂错或挂不上；应用 UUID/PARTUUID，缺设备场景再评估 `nofail` 支持。
4. **Q：只读根设备上临时改一个配置文件做验证，稳妥做法？** 答：优先写到 `/data`、`/run` 或 overlay 上层；必须改根时先记录原选项、确认是 ext4 等可写 FS，再 remount rw、备份、改、`sync`、remount ro。squashfs/erofs 直接放弃 remount。
5. **Q：`umount /mnt/sd` 报 `target is busy` 怎么定位？** 答：`findmnt -T /mnt/sd`；`lsof`/`fuser -m`（若有）找进程；检查 shell 是否 `cd` 在挂载点内；先退出/结束进程再卸载，不要第一时间用 `-l`。
