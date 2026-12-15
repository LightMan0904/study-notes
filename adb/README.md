# ADB 调试与自动化（TBOX / 车机向）

> ADB 不只是 Android 工具：只要设备有 `adbd`，就可以用它做 shell、文件传输、端口转发和日志抓取。
> 本目录按测试工程师的两种真实用法整理：**TBOX/记录仪类设备的日常调试**，以及**屏类产品 PC 自动化测试平台的 ADB 链路**。
> 示例统一用 `<serial>`、`192.0.2.10`、`/data/local/tmp`、`helper` 等占位；不含公司、客户、项目、内部型号、真实序列号/IP/日志。

## 1. 一句话理解 ADB

```
PC 上的 adb client  ──►  adb server（127.0.0.1:5037）  ──►  设备 adbd
                         （本机常驻进程）                    （USB 或 TCP/IP）
```

- client 不直接连设备，所有命令先到本机 **adb server**，再由 server 通过 USB/TCP 和设备的 `adbd` 通信。
- 所以「设备能识别但命令失败」往往是 server、授权、transport 的问题，不一定是线坏了。
- `adb devices` 看到的是 **transport 列表**，不是「Android 设备列表」；嵌入式 Linux 设备同样会出现。

## 2. 两种典型用法

| 场景 | 主要动作 | 重点 |
|---|---|---|
| TBOX / 记录仪 | `adb shell`、`push/pull`、`ps`、`df`、`dmesg`、拉 `/var/log` | 把 ADB 当调试通道；先确认设备是 Linux 还是 Android |
| 屏类自动化平台 | `adb push helper` → 常驻 `adb shell` 启动 → `adb forward` → PC 连端口 → `adb pull` 结果 | 一条 ADB 链路同时解决传文件、起进程、端口、取结果 |

屏类平台的通用链路（与具体项目无关）：

```text
PC GUI ──adb push──► 设备 /data/local/tmp/helper
       ──adb shell──► 常驻启动 helper（日志重定向）
       ──adb forward tcp:<port> tcp:<port>──► PC 127.0.0.1:<port>
       ──RPC/HTTP/JSONL──► 设备 helper
       ──adb pull──► 结果目录
       ──cleanup──► 停 helper、forward --remove、删临时文件
```

## 3. 先分清设备类型

| 判断 | Android | 嵌入式 Linux（TBOX/车机常见） |
|---|---|---|
| 版本 | `adb shell getprop ro.build.version.release`（仅 Android） | `adb shell uname -a`、`cat /etc/os-release` |
| 包管理 | `pm list packages`（仅 Android） | 无 `pm`；应用可能是 ELF/自研服务 |
| 日志 | `logcat`（仅 Android） | `dmesg`、`/var/log`、`journalctl`（若 systemd） |
| UI 注入 | `input tap/text`（仅 Android） | 可能要靠设备端 helper/evdev，ADB 只做传输 |
| 文件目录 | `/sdcard`、`/data/local/tmp` | `/tmp`、`/data`、`/var/log`、`/data/local/tmp` |

**不要假设 `logcat`、`pm`、`am`、`input` 一定存在**；先 `adb shell which logcat` / `adb shell uname -a` 确认。

## 4. 目录

| 文件 | 内容 |
|---|---|
| [01-ADB架构与配置(adb-architecture-and-setup).md](<01-ADB架构与配置(adb-architecture-and-setup).md>) | client/server/adbd、5037、USB/TCP、安装、版本、设备状态、授权、驱动 |
| [02-命令与Shell(commands-and-shell).md](<02-命令与Shell(commands-and-shell).md>) | devices/shell/exec-out、root/remount/reboot、Android vs Linux 命令、TBOX 场景 |
| [03-文件日志与证据(files-logs-and-evidence).md](<03-文件日志与证据(files-logs-and-evidence).md>) | push/pull、logcat/dmesg/系统日志、截图、证据包、校验 |
| [04-Forward与Reverse自动化(forward-reverse-and-automation).md](<04-Forward与Reverse自动化(forward-reverse-and-automation).md>) | forward/reverse、网络 ADB、平台链路、5037 shell v2、失败模式 |
| [05-ADB排障(troubleshooting).md](<05-ADB排障(troubleshooting).md>) | 设备不在/unauthorized/offline/5037/版本/权限/端口/Windows |
| [06-ADB脚本与AI(adb-scripting-and-ai).md](<06-ADB脚本与AI(adb-scripting-and-ai).md>) | Python 封装、超时/清理、AI 生成 ADB 脚本审查 |

> AI 总目录：[ai-assisted-testing](../ai-assisted-testing/README.md)，包含代码/脚本、验证证据和安全边界。

## 5. 常用命令速查

| 目的 | 命令 | 说明 |
|---|---|---|
| 看设备 | `adb devices -l` | 看 serial、state、product、transport_id |
| 指定设备 | `adb -s <serial> shell` | 多设备必须带 `-s` |
| 一条命令 | `adb -s <serial> shell "uname -a"` | 注意本机 shell 的引号/`$` 展开 |
| 二进制输出 | `adb -s <serial> exec-out screencap -p > file` | **仅 Android**；Windows PowerShell 下二进制可能被改写，优先存设备再 pull |
| 推文件 | `adb -s <serial> push local /data/local/tmp/` | 目标目录要可写 |
| 拉文件 | `adb -s <serial> pull /var/log/app.log ./` | 先确认路径存在/权限 |
| 装 APK | `adb -s <serial> install -r app.apk` | **仅 Android** |
| 看日志 | `adb -s <serial> logcat -v time` | **仅 Android**；Linux 用 dmesg/`/var/log` |
| 端口转发 | `adb -s <serial> forward tcp:8765 tcp:8765` | PC `127.0.0.1:8765` → 设备 8765 |
| 查/清转发 | `adb forward --list` / `--remove tcp:8765` | 残留转发会导致端口冲突 |
| 设备反连 PC | `adb -s <serial> reverse tcp:<port> tcp:<port>` | 设备主动连 PC 时用 |
| 重启 | `adb -s <serial> reboot` | 测试设备；先确认无写入 |
| root/remount | `adb root` / `adb remount` | 仅测试设备，风险高，见各篇 |
| 启停 server | `adb start-server` / `kill-server` | 影响本机所有 adb 会话，慎用 |
| 等设备 | `adb wait-for-device` | 脚本里配合超时使用 |
| 网络 ADB | `adb connect 192.0.2.10:5555` | 仅隔离实验室；先 `tcpip 5555` |

## 6. 安全与适用边界

- 只连接**自己负责、已授权**的设备；不要连生产/客户设备。
- `adb root`、`adb remount`、删除系统文件、改分区仅限测试机；操作前记录原状态并确认可回滚。
- 网络 ADB（`tcpip 5555`）等于把调试权暴露到网络，只在隔离实验室使用，用完 `adb usb`/关闭。
- 不把真实序列号、IP/MAC、设备日志、客户路径贴进公共仓库或外部群；对外材料先脱敏。
- `adb forward --remove-all` 会影响同机其他 adb 会话，团队共用台架时先 `--list` 再删。
- 本目录命令以 platform-tools 通用行为为准；设备侧 `adbd` 的版本/权限/命令集差异，以实际 `adb shell` 和 `adb help` 为准。
- TBOX 产品/集成/测试：见 [tbox-telematics](../tbox-telematics/README.md)；ADB 只作为调试通道。
- USB 枚举/存储/媒体/升级：见 [usb](../usb/README.md)；ADB 是 USB 上的一种调试用途，不等同于全部 USB 测试。

## 7. 更新记录

- 2026-12-08：新增 ADB 调试与自动化资料（架构、命令、文件/日志、forward/自动化、排障、脚本化）。
