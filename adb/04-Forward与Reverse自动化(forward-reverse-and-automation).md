# ADB 端口转发、网络调试与自动化链路

> 更新：2026-12-08 ｜ 标签：ADB, forward, reverse, 网络 ADB, 自动化, shell v2 ｜ 适用：Windows + platform-tools；设备为嵌入式 Linux（Android 专属处单独标注）

## 1. 这一篇讲什么

- 读者：TBOX / 记录仪日常调试偶尔要转发端口的人；以及屏类产品 PC 自动化测试平台的开发者/维护者——平台通过 ADB 推 helper、起常驻进程、建端口、收结果。
- 目标：搞清 forward 与 reverse 的方向、网络 ADB 的风险与边界、平台链路每一步为什么这么做，以及失败时先查哪里。
- 边界：讲通用链路和命令，不复制任何具体平台文档、不出现项目名；端口用 `<port>`、IP 用 `192.0.2.10` 占位；`shell,v2,pty` 只讲用途、不展开协议字节。
- 前置：连接、授权、`adb shell` 见 01/02；文件传输与日志见 03。

## 2. 核心内容

### 2.1 adb forward：PC 本地端口 → 设备端口

- **作用**：在 PC 上开一个端口，把字节转发到设备上的端口；PC 应用连 `127.0.0.1:<port>`，就像设备服务在本地。
- **方向**：`PC 应用 → 127.0.0.1:<port> → adb server →（USB/TCP）→ 设备 127.0.0.1:<port>`
- **建立 / 查看 / 删除**：

```powershell
adb -s <serial> forward tcp:<port> tcp:<port>   # 建立
adb -s <serial> forward --list                  # 查看（server 全局列表）
adb -s <serial> forward --remove tcp:<port>     # 删除一条
adb -s <serial> forward --remove-all            # 删除全部（慎用）
```

- **要点**：目标端口是**设备侧**的端口，设备服务必须真的在监听，否则 PC 侧连接被拒；一条转发可承载多条并发 TCP 连接，但不是通用代理；**生命周期跟当前设备连接绑定**——设备断开、adbd 重启、adb server 重启后转发会消失，自动化每次连接后都要重建并验证。
- **端口冲突**：本地端口被占时建立失败，报 `cannot bind listener: Address already in use`。先查是别的程序占了，还是上次运行残留的 forward：`Get-NetTCPConnection -LocalPort <port> -ErrorAction SilentlyContinue` 或 `netstat -ano | findstr :<port>`。
- **测试场景与坑**：见 3.1/3.3；`forward --list` 是 server 全局视角，多人共用一台 PC 时能看到别人的转发，别随手 `--remove-all`。

### 2.2 adb reverse：设备端口 → PC 端口

- **作用**：反过来——设备上的应用连本机 `127.0.0.1:<port>`，字节转到 PC 的端口，适合「设备主动回连 PC」。
- **方向**：`设备应用 → 设备 127.0.0.1:<port> → adbd → PC 127.0.0.1:<port>`
- **命令**：

```powershell
adb -s <serial> reverse tcp:<port> tcp:<port>   # 建立
adb -s <serial> reverse --list
adb -s <serial> reverse --remove tcp:<port>
adb -s <serial> reverse --remove-all
```

- **适用**：设备端 helper 主动上报事件/心跳/结果；PC 在 NAT/防火墙后面、设备无法直接访问 PC；只想走 USB、不想给设备配网。
- **前提**：需要设备 adbd 支持 reverse（Android 5.0+ 较常见，部分嵌入式 adbd 未编译该能力）；命令报错就退回「设备监听 + forward」，或让设备连 PC 的局域网地址。
- **生命周期**：同样随连接消失，设备重启后要重建。
- **怎么选**：PC 主动连设备上的 helper 用 forward（PC 连 `127.0.0.1:<port>`）；设备 helper 主动连 PC 用 reverse（设备连它自己的 `127.0.0.1:<port>`）；双向都要就两个都建，端口号两侧可以相同。

### 2.3 网络 ADB：USB 之外的调试通道

- **作用**：设备装在壳里、线不好插，或台架多台设备时，用网络代替 USB；本质是把 adbd 从 USB 传输切到 TCP 传输。
- **典型步骤**：

```powershell
# 1) 先 USB 连上，确认设备有可路由 IP（BusyBox 可能没有 ip，用 ifconfig）
adb -s <serial> shell "ip addr 2>/dev/null || ifconfig"

# 2) 让设备 adbd 监听 TCP 端口（设备端重启 adbd，USB 可能短暂断开）
adb -s <serial> tcpip 5555

# 3) PC 连接，之后用网络 serial 固定设备
adb connect 192.0.2.10:5555
adb devices -l
adb -s 192.0.2.10:5555 shell uname -a
```

- **两条 transport 是正常的**：USB 和网络可能同时在线，`adb devices -l` 里会用 `<serial>` 和 `192.0.2.10:5555` 各显示一条；拔掉 USB 后只剩网络那条，脚本要明确用哪条 serial。
- **断开/恢复**：`adb disconnect 192.0.2.10:5555`；切回 USB 用 `adb -s 192.0.2.10:5555 usb`（设备仍可达时）；网络 ADB 下 `adb devices` 的 serial 是 `IP:端口`，和其他命令的 `-s` 要一致。
- **安全边界（重点）**：网络 ADB 打开的是**调试权**——能执行 shell、读写文件、装包、拉日志，几乎等于控制设备。谁能连上这个端口谁就有能力（首次连接需要已授权的 RSA key，但共享台架/共享密钥时这层保护很弱）。只在**隔离实验室网络**用，不接办公网/生产网/客户现场；用完 `adb usb` 或关闭 TCP adbd，不要把开着端口的设备带到现场；改端口只减少扫描噪声，不是安全加固。
- **测试场景与坑**：见 3.5；设备 IP 由 DHCP 分配会变，用固定租约或每次先查；PC 防火墙可能拦入站。

### 2.4 自动化平台的通用链路（重点）

屏类产品的 PC 自动化平台大多离不开这条链路：**一条 ADB 通道同时解决「送文件、起进程、开端口、取结果」**。下面只描述通用架构，不绑定任何具体项目。

```text
┌────────────── PC ──────────────┐              ┌──────────── 设备 ────────────┐
│ 用例调度 / GUI                  │              │                              │
│  1 adb push helper ─────────────┼─────────────►│ /data/local/tmp/helper       │
│  2 adb shell 常驻启动 helper ───┼─────────────►│ helper 运行，日志写设备文件  │
│  3 adb forward tcp:<port> ─────┼──┐           │ 监听 127.0.0.1:<port>        │
│  4 RPC/JSONL/HTTP ─────────────┼──┴─127.0.0.1:<port>──────────────────────►│
│  5 adb pull 结果目录 ◄─────────┼──────────────┤ /data/local/tmp/result       │
│  6 清理：停进程、删转发、删临时文件           │                              │
└────────────────────────────────┘              └──────────────────────────────┘
```

七步拆解：

1. **选在线设备**：`adb devices -l` 只挑 `state=device` 的，固定 `-s <serial>`；处理 `unauthorized`（设备上确认授权）与 `offline`（重插/重启 adbd）；脚本用 `adb -s <serial> wait-for-device` 配超时，不要固定 `sleep`。
2. **推 helper 与配置**：先看架构 `adb -s <serial> shell uname -m` 和依赖，再选目录——要跨重启保留用 `/data/local/tmp`，只在本次用 `/tmp`；推完 `chmod +x` 并做 SHA256 对比。
3. **常驻 shell 启动 helper**：PC 持有 `adb shell` 子进程，helper 放前台运行，stdout/stderr 重定向到设备日志，需要动态库时带 `LD_LIBRARY_PATH`；另一种是设备上 `nohup ... &` 守护化，抗断线但容易留孤儿进程、更难清理。

   ```powershell
   adb -s <serial> shell "cd /data/local/tmp && LD_LIBRARY_PATH=/data/local/tmp/lib ./helper --listen 127.0.0.1:<port> > ./helper.log 2>&1"
   ```

   - 不要用固定 sleep 等 ready：轮询日志里的 ready 标记，或反复尝试连端口。
   - 用 `subprocess.Popen` 持有时要**持续读输出或重定向到文件**；只写不读，管道缓冲满会让 helper 卡死。
4. **建立 forward**：`adb -s <serial> forward tcp:<port> tcp:<port>`，然后 `--list` 确认；连接失败先分清「转发没建」还是「helper 没监听」。
5. **RPC/事件收发**：PC 连 `127.0.0.1:<port>`，按 JSONL/HTTP/自定义协议收发；请求要有 id 和超时，长任务用心跳/进度事件，收发日志留在 PC 侧便于回溯。
6. **拉结果目录**：任务结束后 `adb -s <serial> pull /data/local/tmp/result .\runs\<run-id>\`，校验文件数、大小、哈希；**pull 失败不能当成功**，重试有上限，仍失败就报「结果不完整」，绝不解析半截文件。
7. **清理（放进 finally/异常路径）**：停 helper →（尽力）拉一次 helper 日志/结果供排障 → `forward --remove tcp:<port>` → 删设备临时文件 → 确认没有残留的 `adb shell` 进程和转发。顺序上「先停 helper 再删转发」，最后删临时文件。

- **通用生命周期伪代码**（只示意顺序）：

```text
serial = pick_online_device()
push(helper); chmod_and_verify()
shell = start_helper(serial, port)        # PC 持有进程
forward(serial, port); verify_forward()
try:
    rpc = connect("127.0.0.1", port); run_case(rpc)
finally:
    stop_helper(shell)                    # 先停写
    pull_result_and_logs()                # 尽力回传
    remove_forward(port)
    clean_remote_temp()
```

- **为什么这么设计**：设备端 helper 负责「只有设备才知道的事」（UI、帧缓冲、设备服务），PC 负责调度和判定，ADB 只当运输层；换设备/换平台时协议和调度可复用。

### 2.5 为什么用 ADB，而不是 SSH / SCP

- **设备侧现实**：这类设备出厂只带 `adbd`，**没有 sshd**；要 SSH 得额外装守护进程、配密钥、管端口，还得为不同设备适配，而 ADB 是现成的、已经能连的通道。
- **一条通道解决四件事**：传文件（push/pull）、起进程拿输出（shell）、端口映射（forward/reverse）、取结果（pull）；SSH/SCP 至少要 ssh + scp/sftp 两条工具，端口转发还要额外配置。
- **不需要网络**：USB 直连就能工作，设备不必有 IP，对装在车上/壳里的设备很关键。
- **测试平台要的是可控**：ADB 有明确的设备列表、serial、退出反馈，适合脚本化；Windows 上 platform-tools 一处安装。
- **代价也要知道**：adb server 是单例（5037），多工具/多版本容易冲突；adbd 稳定性不如 sshd 成熟；传输没有断点续传；网络安全模型弱（见 2.3）。所以 ADB 适合「测试/调试通道」，不等于生产运维方案。

| 维度 | ADB | SSH + SCP | 串口 + ZMODEM |
|---|---|---|---|
| 设备前提 | 有 adbd | 有 sshd + 网络 | 串口线和终端 |
| 传文件 | push/pull | scp/sftp | sz/rz，慢 |
| 起进程/交互 | shell、PTY | ssh | 终端 |
| 端口转发 | forward/reverse | `-L`/`-R` | 无 |
| 是否需要网络 | 否（USB 可用） | 需要 | 否 |
| 适合 | 测试/调试/自动化 | 生产运维 | 无网、救砖 |

### 2.6 终端页的 5037 + `shell,v2,pty`（高级实现）

- **需求**：平台里的「终端」页要像真终端——按键即时回显、行编辑、窗口缩放后换行正确、能拿到退出码。用 `adb shell -t` 也能强制分配 PTY，但每次按键都起一个 `adb.exe` 进程开销大、延迟高。
- **做法（高级）**：GUI 直接 TCP 连本机 adb server `127.0.0.1:5037`，不额外起 `adb.exe`；先请求 `host:transport:<serial>`，再请求 `shell,v2,pty,TERM=<termlike>:`。v2 把 stdout/stderr/退出码分开成帧，PTY 负责行编辑和窗口尺寸；之后按帧收发即可。
- **收益**：没有每次按键起进程的开销，延迟低；PTY + 窗口尺寸让 `vi`、分页器、进度条这类程序表现正常；断开/重连由 GUI 自己控制。
- **边界**：**这是高级实现，普通测试不需要自己写**——日常用 `adb -s <serial> shell` 或 `shell -t` 就够，平台里也可以先用现成 adb 命令行，稳定后再考虑直连。5037 是 adb server 的固定端口，谁先起谁占，不同版本 server 混用会协议不匹配；旧 adbd 不支持 v2 时要退化为 `shell:`（无分帧、无独立 stderr）。**不展开协议字节**：这是传输细节，不需要自己实现，除非你就是要做终端组件。
- **测试场景与坑**：终端页打开长命令（如 `top`）并缩放窗口看换行，断开设备后应明确提示「连接已断开」而不是卡死；直连 socket 绕过 adb client 后，授权/离线/重连都要自己处理；多人共用 PC 时不要随便 `kill-server`。

### 2.7 失败模式速查

| 现象 | 常见原因 | 先查什么 | 处理 |
|---|---|---|---|
| `Exec format error` | helper 架构与设备不符（如 x86 推到 ARM） | PC `file helper`、设备 `uname -m` | 用正确工具链重新编译 |
| `error while loading shared libraries` | 缺库、`LD_LIBRARY_PATH` 没设 | helper 日志、设备库目录 | 推齐库、启动时设环境变量 |
| `Permission denied` | 无执行位 / 分区 noexec / SELinux（仅 Android） | `ls -l`、`mount`、`getenforce`（仅 Android） | `chmod +x`；换可执行目录；测试设备上处理 SELinux |
| forward 报 `cannot bind listener` | 本地端口被占 / 上次转发残留 | `Get-NetTCPConnection`、`forward --list` | 换端口或 `forward --remove` |
| PC 连 `127.0.0.1:<port>` 被拒 | forward 未建立 / helper 未监听 | `forward --list`、设备 `ss`/`netstat`、helper 日志 | 重建转发；等 helper ready 再连 |
| 设备突然掉线 | USB 松动、网络 ADB 掉线、adbd 重启 | `adb devices -l` | 重连后重建 forward、重启 helper，确认结果可恢复 |
| pull 不完整 | 传输中断、PC 磁盘满、权限不足 | 文件数/大小/哈希、PC 磁盘 | 清理后重拉；仍失败就报结果不完整 |
| helper 孤儿进程 | 后台化启动，PC 断开后仍在跑 | `ps`/`pidof helper` | 启动写 pid 文件；清理时显式 kill；下次先清残留 |
| `adb shell` 看起来卡死 | 输出管道没人读、缓冲满，或命令在等输入 | PC 是否在读、helper 日志 | 重定向到文件或持续读；自动化命令避免交互式 shell |

## 3. 测试场景

### 3.1 最短链路冒烟

- **做法**：`adb devices -l` 确认 `state=device` → push 最小 helper + 配置到 `/data/local/tmp` 并 `chmod +x`、两侧 SHA256 一致 → 前台启动 helper 等 ready → `adb -s <serial> forward tcp:<port> tcp:<port>` 并 `--list` 确认 → PC 连 `127.0.0.1:<port>` 发 ping/echo 收到响应 → 停 helper、pull 结果、`forward --remove`、删临时文件。
- **判据**：每一步都有明确成功输出；清理后 `forward --list` 无残留。
- **坑**：把「端口能连上」当成「helper 正常」，还要验证业务响应。

### 3.2 断线重连

- **做法**：冒烟跑通后拔 USB / `adb -s <serial> disconnect 192.0.2.10:5555` / 关设备网络；观察平台是否报「设备断开」并停止后续操作；恢复后确认 `adb devices -l` 回到 `device`，重建 forward、必要时重推/重起 helper、重新握手；再跑一轮冒烟确认无残留转发和孤儿进程。
- **判据**：断线可感知、可恢复；重连后旧端口不冲突；不会把断线前的半截结果当成功。
- **坑**：只在空闲时断开容易通过，要分别测「RPC 中途断开」「pull 中途断开」。

### 3.3 端口冲突

- **做法**：先在 PC 上占住目标端口（临时本地服务即可）→ 执行 `adb -s <serial> forward tcp:<port> tcp:<port>`，应报 `cannot bind listener` → 确认平台给出可操作提示（换端口/释放占用）、不进入半初始化状态 → 释放或换端口后重试成功；再模拟「上次运行残留 forward」，不释放转发直接重跑，观察平台是否先 `--list` 再处理。
- **判据**：失败明确、无残留、可换端口重试。
- **坑**：端口冲突和「helper 没监听」不是一回事，报错层不同。

### 3.4 结果回传失败

- **做法**：正常跑完一个用例拿到结果目录 → 制造失败：把设备结果目录权限改成 shell 不可读（需 root 的测试设备）、把 PC 目标盘写满、或 pull 过程中拔线 → 观察平台是否报错、是否保留已有文件、是否提示「结果不完整」→ 恢复条件后重试并校验文件数/哈希。
- **判据**：失败可见、可重试，partial 结果不参与判定。
- **坑**：只用「目录存在」判断成功；磁盘满时错误信息来自底层，要转成平台可读的提示。

### 3.5 网络 ADB 冒烟（隔离实验室）

- **做法**：在隔离实验网络上先 USB 连设备，`ip addr` 确认地址，`tcpip 5555` 打开；`adb connect 192.0.2.10:5555` 后用网络 serial 跑一轮冒烟；`adb disconnect`、`adb usb` 切回，确认网络连接消失或不可用。
- **判据**：能连、能跑、能关；关闭后端口不再可达。
- **坑**：实验室同网段的其他机器也能尝试连；共享台架用完务必关闭。

## 4. 速查表

| 目的 | 命令 | 说明 |
|---|---|---|
| 建转发 | `adb -s <serial> forward tcp:<port> tcp:<port>` | PC 127.0.0.1:<port> → 设备同端口 |
| 查转发 | `adb -s <serial> forward --list` | server 全局列表，含 serial |
| 删一条转发 | `adb -s <serial> forward --remove tcp:<port>` | 清理必做 |
| 删全部转发 | `adb -s <serial> forward --remove-all` | 慎用，影响其他会话 |
| 建反向 | `adb -s <serial> reverse tcp:<port> tcp:<port>` | 设备 → PC |
| 查/删反向 | `adb -s <serial> reverse --list` / `reverse --remove tcp:<port>` | 同上 |
| 切 TCP 模式 | `adb -s <serial> tcpip 5555` | 设备 adbd 需支持 |
| 连接网络设备 | `adb connect 192.0.2.10:5555` | 仅隔离实验室 |
| 断开网络设备 | `adb disconnect 192.0.2.10:5555` | 或 `adb -s <serial> usb` 切回 |
| 看在线设备 | `adb devices -l` | 只挑 `state=device` |
| 等设备 | `adb -s <serial> wait-for-device` | 脚本里要配超时 |
| 推 helper | `adb -s <serial> push .\helper /data/local/tmp/helper` | 再 `chmod +x` |
| 启动 helper | `adb -s <serial> shell "cd /data/local/tmp && ./helper --listen 127.0.0.1:<port>"` | PC 持有进程 |
| 看设备监听 | `adb -s <serial> shell "ss -ltnp; netstat -ltnp"` | 确认端口在听 |
| 查 PC 端口占用 | `Get-NetTCPConnection -LocalPort <port>` | 或 `netstat -ano` |
| 看 helper 进程 | `adb -s <serial> shell "pidof helper"` | 无 pidof 时用 `ps` 人工确认 |
| 拉结果 | `adb -s <serial> pull /data/local/tmp/result .\runs\<run-id>\` | 校验文件数/哈希 |
| 停 helper | `adb -s <serial> shell "kill <pid>"` | 优先走 RPC 优雅退出 |
| 删临时文件 | `adb -s <serial> shell "rm -rf /data/local/tmp/result"` | 确认已拉走 |

## 5. 坑与注意

- **forward 不持久**：设备断开/adb server 重启后失效；自动化每次连接都要重建 + `--list` 验证。
- **转发残留**：上次运行没删，下一次同端口就冲突；启动时先 `--list` 看有没有自己上次留下的（按 serial + 端口识别）。
- **`--remove-all` 是全局操作**：共用 PC/台架会误删别人的转发，优先 `--remove tcp:<port>`。
- **网络 ADB = 调试权**：只在隔离实验室用；不接生产/客户网络；用完 `adb usb`；共享台架注意密钥安全。
- **设备 IP 会变**：DHCP 环境下每次先查地址，别把 IP 写死到脚本配置里（或用固定租约）。
- **helper 三连错**：架构不对（`Exec format error`）、缺库、没执行权限——按 2.7 顺序查。
- **引号地狱**：PowerShell → adb → 设备 shell 三层解析；复杂命令写到设备端脚本文件再执行，比一层层转义可靠。
- **`adb shell` 不是无脑 PTY**：交互终端用 `-t`；自动化命令不要 PTY，否则输出混入 CR/ANSI、二进制也不安全。
- **退出码不总可靠**：不同 adb/adbd 版本对 `adb shell` 退出码的传递有差异；关键步骤用输出标记（如 `echo __OK__`）或后续状态验证，不要只看退出码。
- **stdout 管道会堵**：PC 不读子进程输出，缓冲满后 helper 卡死；重定向设备日志或开线程持续读。
- **孤儿进程**：设备上后台化启动的 helper 断线后仍占端口；启动写 pid 文件、清理时显式 kill、下次启动先检查残留。
- **pull 不完整**：校验文件数/大小/哈希再解析；失败重试有上限，最终报「结果不完整」。
- **5037 共享**：同一台 PC 只有一个 adb server；多版本/多工具可能互相顶掉；直连终端实现要确认 server 已运行且版本匹配，不要随手 `kill-server`。
- **清理要幂等**：任何一步失败都不能影响后续清理；顺序是「停进程 → 拉证据 → 删转发 → 删临时文件」。

## 6. 自测题（5 题，附简短答案）

**Q1：PC 要主动连设备上某个端口的 helper，用 forward 还是 reverse？写出命令和 PC 应连的地址。**
A：用 forward。`adb -s <serial> forward tcp:<port> tcp:<port>`，PC 连 `127.0.0.1:<port>`（`<port>` 换成实际端口）。

**Q2：设备上的 helper 需要通过 USB 主动向 PC 上报事件，应该用哪条命令？为什么？**
A：用 `adb -s <serial> reverse tcp:<port> tcp:<port>`。设备连它自己的 `127.0.0.1:<port>`，adbd 把连接转到 PC 的对应端口，不需要设备知道 PC 的局域网地址。

**Q3：平台跑完一轮后要清理哪些东西？顺序是什么？**
A：停 helper（优先 RPC 优雅退出）→ 尽力 pull 结果和日志 → `forward --remove tcp:<port>` → 删设备临时文件 → 确认无残留进程/转发。清理放 finally，保证异常路径也执行。

**Q4：`adb forward` 报 `cannot bind listener: Address already in use`，可能的原因和排查步骤？**
A：本地端口被别的程序占用，或上次运行的 forward 残留。先 `Get-NetTCPConnection -LocalPort <port>`/`netstat` 查占用，再 `adb -s <serial> forward --list` 看残留；换端口或 `forward --remove` 后重试。

**Q5：为什么测试平台用 ADB 而不是 SSH/SCP？**
A：设备只带 adbd、通常没有 sshd；一条 ADB 通道同时解决传文件、起进程、端口映射、取结果，USB 直连不需要网络，已授权即可用。代价是 server 单例/5037 冲突、无断点续传、网络安全模型弱，所以定位是测试调试通道。
