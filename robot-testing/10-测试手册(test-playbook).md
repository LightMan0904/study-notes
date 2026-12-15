# 机器人测试手册：分层定界与复现

> 面向有车载电子 / 智驾功能测试背景、正在转机器人测试的读者。
> 内容是从 ROS2 入门篇提炼出的**通用测试方法**，不含任何公司、项目或真实数据。

## 1. 先定界，再定因

机器人系统出问题时，先回答“哪一层坏了”，再谈“哪一行代码”。沿用做车载时的习惯：测试负责定界和证据，开发负责定因。

```
功能/应用层    业务逻辑、状态机、参数配置、行为不符合预期
   ↓
节点/通信层    节点是否在、话题/服务/Action 是否通、消息内容与频率
   ↓
中间件层       DDS 实现、QoS、域 ID、发现、多机
   ↓
网络/系统层    网卡、组播、防火墙、端口、时钟、CPU/内存、驱动
```

定界顺序建议：**先应用配置，再节点通信，再中间件，最后系统/网络**。每往下一层，都要能拿出该层的证据（命令输出、bag、日志）。

## 2. 验证矩阵

| 被测对象 | 正常检查 | 异常注入 | 证据留存 |
|---|---|---|---|
| 节点 | `ros2 node list`、`ros2 node info` 与预期一致 | 杀掉节点、重名启动、换命名空间 | 命令输出、启动日志 |
| 话题 | `list -t`、`info -v`、`echo`、`hz`、`bw` | 停发布、改类型、QoS 不匹配、限频 | `ros2 bag record`、`hz` 输出 |
| 服务 | `service list -t`、`service type`、手动 `call` | 停服务端、超时、重复服务端 | 调用返回、服务端日志 |
| 参数 | `param list/get/describe` | 越界值、错误类型、运行时改、重启 | `param dump`、修改前后 `get` |
| Action | `action list -t`、`info`、`send_goal --feedback` | 拒绝 goal、中途取消、反馈中断 | goal/feedback 日志、结果码 |
| 功能包 | `ros2 pkg list`、`pkg executables` | 漏装包、依赖缺失、环境未 source | 包列表、编译日志 |
| launch | `ros2 launch` 能起全套 | 缺参数、命名空间冲突、文件没安装 | launch 输出、`ros2 node list` |
| 数据回放 | `bag info` 完整、`bag play` 可复现 | 倍速、丢话题、时钟不一致 | bag 文件、回放记录 |
| 仿真 | 模型/插件加载、话题与实机一致 | 传感器噪声、延迟、物理参数变化 | 仿真配置、对比记录 |

## 3. 环境自检 10 项

拿到一台新机器 / 新环境，先跑完这 10 条再开始测试：

```bash
# 1. 发行版与版本
echo $ROS_DISTRO                     # 期望 humble
ls /opt/ros/                         # 确认安装目录

# 2. 域 ID 与网络隔离
echo $ROS_DOMAIN_ID                  # 空 = 0；多组测试要分组
ip addr                              # 确认网段/网卡

# 3. 安装与配置体检
ros2 doctor --report                 # 环境、网络、RMW 等检查

# 4. 节点与话题
ros2 node list
ros2 topic list -t

# 5. 通信质量
ros2 topic hz /chatter               # 频率是否符合预期
ros2 topic info -v /chatter          # 端点数量 + QoS

# 6. 服务与 Action
ros2 service list -t
ros2 action list -t

# 7. 参数快照
ros2 param dump /turtlesim           # 测试前后对比用

# 8. 数据录制能力
ros2 bag record -a -o smoke_test     # 录 10 秒后 Ctrl+C
ros2 bag info smoke_test             # 确认话题与时长

# 9. 拓扑
rqt_graph                            # 节点/话题连接是否符合预期

# 10. 日志位置
echo $ROS_LOG_DIR                    # 为空时在 ~/.ros/log
```

> 小技巧：CLI 结果“卡住/不刷新”时，先 `ros2 daemon stop` 再重试，排除守护进程缓存。

## 4. “收不到数据”排障流程

按顺序走，每一步都记录输出：

1. **域对不对**：两端 `echo $ROS_DOMAIN_ID` 是否一致；多机是否同网段。
2. **发现通不通**：`ros2 node list` 能否看到对方；看不到先查组播/防火墙，可用 `ros2 multicast send` / `ros2 multicast receive` 验证。
3. **话题在不在**：`ros2 topic list -t` 是否有该话题；类型是否一致。
4. **端点连没连**：`ros2 topic info -v` 的 publisher/subscriber 数量与 QoS。
5. **有没有数据**：`ros2 topic echo`；发布端若是 BEST_EFFORT，加 `--qos-reliability best_effort` 再试。
6. **频率对不对**：`ros2 topic hz`、`ros2 topic bw`；与设计值对比。
7. **内容是啥**：字段值、时间戳、坐标系、单位；必要时录包。
8. **上层业务**：话题有数据但功能不动，转查应用逻辑、参数、状态机、生命周期状态。
9. **环境/系统**：时钟（`use_sim_time`）、CPU 负载、驱动、串口/USB、网卡丢包。

## 5. 常见故障对照

| 现象 | 优先怀疑 | 快速验证 |
|---|---|---|
| 同机两个终端互相看不到 | `ROS_DOMAIN_ID` 不一致 | 两端 `echo $ROS_DOMAIN_ID` |
| 多机互相看不到 | 组播/防火墙/网段 | `ros2 multicast send/receive`、`ping` |
| `ros2 run` 找不到包 | 没 source、包没装、包名错 | `ros2 pkg executables <pkg>`、`echo $AMENT_PREFIX_PATH` |
| 话题有发布但 `echo` 没数据 | QoS 不兼容、类型不同、域不同 | `ros2 topic info -v`、`ros2 interface show` |
| 服务调用一直等 | 服务端没起、服务名不对、超时 | `ros2 service list`、`ros2 service type` |
| Action 没有反馈 | 服务端未实现 feedback、QoS/连接问题 | `action info`、`send_goal --feedback` |
| 参数改了没效果 | 改错节点、未声明、重启丢失、只改了实例 | `param get`、`param dump`、重启复测 |
| 回放时行为与现场不同 | 倍速、丢话题、时钟源、环境依赖 | `bag info`、`--clock`、`use_sim_time` |
| launch 起不来 | 文件没 install、参数缺失、命名冲突 | 看 launch 报错、`ros2 pkg prefix` |

## 6. 录包与复现规范

- **录什么**：优先录与该用例相关的话题；长时测试用 `-a` 要评估磁盘，避免把整机所有话题录爆。
- **怎么命名**：`<用例号>_<场景>_<日期>`，例如 `TC-001_lost_topic_20261208`；别用“新建文件夹”。
- **录完先看**：`ros2 bag info` 核对话题、消息数、时长、大小，再决定是否作为证据。
- **回放要控变量**：能固定倍速就固定；需要时序一致时用 `--clock`（以 `ros2 bag play -h` 为准）并让被测节点 `use_sim_time:=true`。
- **证据链**：bag + 关键命令输出 + 被测版本（`echo $ROS_DISTRO`、包版本）+ 环境（域 ID、网络）+ 时间。
- **不要只留截图**：截图不能回放；能录包就录包，不能录包再退化为日志 + 命令输出。

## 7. 可复现的异常注入

| 注入 | 做法 | 观察点 |
|---|---|---|
| 节点崩溃 | `kill -9 <pid>` 或停 launch 中的某个节点 | 依赖它的节点是否报错、是否自动恢复 |
| 通信隔离 | 两端设不同 `ROS_DOMAIN_ID` | 是否“看不见”，上层是否给出合理提示 |
| 消息类型不一致 | 用另一种消息类型 `topic pub` 同一话题 | 是否有类型冲突告警、是否静默丢弃 |
| QoS 不匹配 | 发布 BEST_EFFORT，订阅 RELIABLE | 是否收不到；日志/QoS 事件是否可见 |
| 频率漂移 | 降低发布频率或加延时 | `topic hz` 是否报警、业务是否超时 |
| 时钟异常 | 回放不开 `--clock`，节点开 `use_sim_time` | 超时、TF、时间戳相关逻辑是否异常 |
| 参数越界 | `param set` 写超范围/错误类型 | 是否拒绝、是否回退、是否有日志 |

## 8. 面试可以怎么讲（基于学习项目，不虚构经历）

1. **“我怎么把偶发问题变成可复现用例”**：用 `ros2 bag record` 录下现场话题，`bag info` 确认完整性，回放时固定倍速和时钟，把“偶发”变成“可重复”。
2. **“我怎么定界‘收不到数据’”**：按域 ID → 发现 → 话题/类型 → QoS → 频率 → 上层业务逐层排查，每层留命令输出；不直接猜代码。
3. **“我怎么保证测试环境可控”**：用 launch 参数化启动、用命名空间/域 ID 隔离多套系统、用 `param dump` 做配置快照，保证每次测试起点一致。

## 9. 本手册的边界

- 只覆盖 ROS2 入门篇涉及的概念与工具；**不覆盖** Nav2 导航、MoveIt2 机械臂、MicroROS、真机安全（急停/限速/功能安全）。
- 不涉及具体公司的测试流程、缺陷系统、报告模板；这些按所在团队要求执行。
- 命令以 ROS2 Humble 为准；不同版本参数可能变化，执行前先 `ros2 <cmd> -h`。
- 座舱/智驾/机器人专项测试横向对比（性能、兼容、稳定、可靠、安全隐私）：见 [test-foundations/cross-domain](../test-foundations/cross-domain/README.md)。
