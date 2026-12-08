# 第 5 章 常用工具：launch、RViz、RQT、rosbag 与 Gazebo（学习笔记）

> 更新：2026-12-08 ｜ 标签：ROS2, launch, rosbag, RViz, RQT, Gazebo ｜ 来源：鱼香ROS《动手学ROS2》第 5 章（Humble）

## 1. 本章要解决什么

前 4 章是“一个节点、一条命令”的手工验证；真实机器人是一组节点 + 一组配置 + 一段时间的数据，本章把验证提升到系统级。学习方法仍是“三问”：**怎么启动 → 怎么观测 → 怎么造故障**。

- 三件事：**launch 管启动**（文件描述节点集合与初始配置）；**CLI / RQT / RViz2 管观测**（拓扑、数值、日志、图像、坐标）；**rosbag2 / Gazebo 管复现**（录话题回放、仿真造场景）。
- 本章只到“会用 + 能定位问题”；RViz 的深入依赖坐标系与 URDF，原文明确留到后续章节；导读页只有推广尾注、无正文（原文未展开）。

对照测试工程师的既有习惯（仅思维迁移，不涉及具体产品）：

| 熟悉的动作 | ROS2 对应物 | 差异要点 |
|---|---|---|
| 总线报文录制 / 回放 | `ros2 bag record` / `play` | 按话题存结构化消息、带时间戳，可倍速、可选话题 |
| 实时看信号 | `ros2 topic echo` / `hz`、`rqt_plot` | 先看消息类型再看字段；频率本身就是判据 |
| 拓扑与连接关系 | `ros2 node list`、`rqt_graph` | 无主节点，靠 DDS 自动发现，域不一致就互相不可见 |

## 2. 核心概念

| 工具 | 定位 | 输入 | 你能看到什么 |
|---|---|---|---|
| launch | 多节点启停与配置编排器 | launch 文件（Python/XML/YAML） | 一组按配置运行的节点 |
| ROS2 CLI | 统一命令行入口 | 子命令 + 参数 | 列表、类型、频率、参数值等文本结论 |
| RViz2 | 订阅话题的 2D/3D 可视化 | TF、图像、点云、地图、模型话题 | 空间上“对不对” |
| RQT | 插件式 GUI 宿主 | 节点 / 话题 / 日志 | 拓扑图、数值曲线、日志流 |
| rosbag2 | 话题数据录制与回放 | 话题 + 存储插件 | `.db3` 数据文件 |
| Gazebo | 物理仿真，生产数据 | 世界文件、模型、传感器配置、插件 | 仿真出的传感器与执行器话题 |

- launch 三种格式：Python、XML、YAML；官方推荐 Python——可编程、能用 `launch_ros` 全部特性，代价是比 YAML 啰嗦。三件套：`generate_launch_description()` 是固定入口函数名（`ros2 launch` 扫描它）；`LaunchDescription` 是动作容器；`Node` 等动作描述“启动什么、怎么配”，常用参数有 `package`/`executable`（定位程序）、`name`、`namespace`、`parameters`、`remappings`、`output`。
- 参数与命名空间只记结论：**参数 = 启动即生效的初始配置**（重启回到 launch 里的值，与运行时 `param set` 不同）；**命名空间 = 同名节点隔离手段**（两套算法各起一个 namespace 即可并行）。
- 数据来源只有两种：实机驱动给真实数据，Gazebo 给仿真数据；RViz 只消费话题、不生产数据。
- 插件化贯穿全章：RQT 是“插座”、插件是“电器”；rosbag2 存储也是插件式（Humble 默认 `sqlite3`，产物是目录，内有 `*_0.db3` 与 `metadata.yaml`，原文对产物的描述与实际略有出入，以实际输出为准）；Gazebo 与 ROS2 靠 `gazebo_ros_pkgs` 桥接——`gazebo_msgs`（接口）、`gazebo_ros`（节点/工具）、`gazebo_plugins`（传感器/执行器接成话题）、`gazebo_dev`（插件 API），入门记 `world` 与 `plugin` 两个词。

## 3. 关键命令与最小示例

### 3.1 launch：一条命令起一整套节点

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    talker = Node(package="demo_nodes_cpp", executable="talker",
                  namespace="a", parameters=[{"use_sim_time": True}])
    listener = Node(package="demo_nodes_py", executable="listener",
                    remappings=[("chatter", "/a/chatter")], output="screen")
    return LaunchDescription([talker, listener])
```

- 安装：ament_cmake 包在 `CMakeLists.txt` 里加 `install(DIRECTORY launch DESTINATION share/${PROJECT_NAME})`，ament_python 包改 `setup.py` 的 `data_files`（`launch/*.launch.py` → `share/<pkg>/launch`）；改完必须重新 `colcon build` 并 `source install/setup.bash`。

```bash
ros2 pkg create --build-type ament_cmake robot_bringup
colcon build --packages-select robot_bringup && source install/setup.bash
ros2 launch robot_bringup demo.launch.py
ros2 launch robot_bringup demo.launch.py --show-args   # 列出可传参数名与默认值
ros2 launch robot_bringup demo.launch.py mode:=fault   # 传参，参数需已在文件中声明
```

### 3.2 CLI：先 `-h`，再谈记命令

- 忘命令的标准动作是 `ros2 <子命令> -h`，总表用 `ros2 -h`；原文的意思是：不必背全表，用到哪个查哪个。`ros2 -h` 列出的子命令如下（Humble 一致）：

| 子命令 | 用途 | 测试里常用场景 |
|---|---|---|
| `action` | Action 相关 | 发 goal、看 feedback、取消任务 |
| `bag` | rosbag2 录制回放 | 现场留证、离线复现 |
| `component` / `lifecycle` | 组件容器 / 生命周期节点 | 加载组件、手动切换节点状态 |
| `daemon` | 后台守护进程 | `node list` 异常时重启 daemon |
| `doctor` / `wtf` | 体检 ROS 环境（`wtf` 是别名） | 环境/配置类问题先跑它 |
| `interface` | 消息/服务接口信息 | 查字段名与类型 |
| `launch` | 运行 launch 文件 | 启动整套系统 |
| `multicast` | 组播收发测试 | 多机发现失败时验证组播 |
| `node` | 节点相关 | `node list` / `node info` |
| `param` | 参数相关 | 读写参数、`param dump` |
| `pkg` | 功能包相关 | `pkg list` / `pkg executables` / `pkg prefix` |
| `run` | 运行包内可执行文件 | 单节点冒烟验证 |
| `security` | 安全（SROS2） | 加密通信权限调试 |
| `service` | 服务相关 | `service list` / `service call` |
| `topic` | 话题相关 | `list` / `echo` / `hz` / `bw` / `pub` |

### 3.3 RViz2：把话题画到空间里

- 定位：订阅已有话题做可视化，本身不产生数据；启动命令 `rviz2`。全局配置中 `Fixed Frame` 是所有显示项的参考坐标系（常设 `map` 或 `odom`），`Frame Rate` 限制 3D 视图刷新频率；常用 Display 按话题类型 Add：

| Display | 订阅什么 | 看什么 |
|---|---|---|
| RobotModel | 机器人描述（话题或文件） | 模型是否按预期加载、摆放 |
| TF | `/tf`、`/tf_static` | 坐标系树上有没有断链 |
| LaserScan | 激光雷达话题 | 扫描是否随位姿正确移动 |
| PointCloud2 | 点云话题 | 外参、帧变换是否正确 |
| Image | 相机图像话题 | 图像内容与时序 |

- 入门顺序：先设 `Fixed Frame` → 加 TF 看坐标系 → 再加传感器话题和模型。与 Gazebo 的分工：RViz 消费数据（只把已有数据画出来），Gazebo 生产数据（造虚拟环境、传感器、执行器）；常同时开，一个看、一个跑。

### 3.4 RQT：一次看拓扑、曲线、日志

- `rqt` 打开是空白窗口，不是坏了，是还没选插件；从 Plugins 菜单挂载。原文展开的插件：Node Graph（即 `rqt_graph`，节点/话题拓扑）、Process Monitor（相关进程）、Message Publisher（图形化发话题）、Service Caller（图形化调服务）、Image View（看图话题）、MatPlot（曲线，原文作者用它调 PID）、Parameter Reconfigure（在线改参数）。
- **常用补充**（原文未展开）：`rqt_plot` 看数值曲线（等价于 MatPlot 面板的命令行入口，如 `rqt_plot /odom/twist/twist/linear/x`）；`rqt_console` 聚合 `/rosout` 日志并按级别过滤，定位节点报错先看它。

### 3.5 rosbag2：录制、核对、回放

```bash
ros2 bag record /chatter                # 单话题
ros2 bag record -a -o full              # 全部话题 + 自定义输出名
ros2 bag record -s sqlite3 -o run01 /scan /odom /tf   # 指定存储格式与话题
ros2 bag info run01                     # 时长、大小、消息数、话题清单
ros2 bag play run01                     # 原速回放
ros2 bag play run01 -r 2 -l             # 倍速 + 循环
ros2 bag play run01 --topics /scan      # 只回放指定话题
```

- 停止录制用 `Ctrl+C` 正常中断，别 `kill -9`（元数据还没写盘）；`ros2 bag info` 是“录制是否完整”的第一道检查。原文用途：现场录一段，之后不启实机也能反复回放，也能把数据交给他人验证算法；测试引申：bag 就是回归用例的输入。

### 3.6 Gazebo：造一个虚拟的传感器世界

- 安装：`sudo apt install gazebo` 与 `sudo apt install ros-humble-gazebo-*`；跑原文的两轮差速 demo，并用话题驱动它：

```bash
gazebo /opt/ros/humble/share/gazebo_plugins/worlds/gazebo_ros_diff_drive_demo.world
ros2 topic pub /demo/cmd_demo geometry_msgs/msg/Twist "{linear: {x: 0.2}}"
```

- 现象与入门：`ros2 topic list -t` 能看到 `/demo/cmd_demo`（`Twist` 速度指令）、`/demo/odom_demo`（里程计反馈）、`/clock`（仿真时间），pub 之后小车在界面里动起来；模型/传感器由 `.world` 与插件描述，插件把 Gazebo 内部量翻译成 ROS2 话题（如两轮差速插件订阅速度指令、发布里程计）。不展开建模与插件开发，原文同样只到 demo 级。

## 4. 测试视角

| 测试动作 | 命令 | 期望现象 / 判据 |
|---|---|---|
| 固化测试环境 | `ros2 launch robot_bringup demo.launch.py mode:=fault` | 每次启动节点集合、参数一致，差异只来自输入 |
| 确认可调参数 | `ros2 launch <pkg> <file> --show-args` | 输出参数名/默认值，用例按名字传值 |
| launch 找不到包/文件 | 复现报错后跑 `ros2 pkg prefix robot_bringup` | 无输出=没装或没 source；有输出再查 `share/<pkg>/launch` |
| 找话题与频率 | `ros2 topic list -t`、`ros2 topic hz /scan`、`ros2 topic bw /scan` | 频率/带宽与设计值一致；为 0 说明发布侧没起或 QoS 不匹配 |
| 录包选话题 | `ros2 bag record -s sqlite3 -o run01 /scan /odom /tf` | 只录判据需要的话题，磁盘和时长可控 |
| 核对完整性 | `ros2 bag info run01` | 时长、消息数、话题类型与现场一致；缺话题=没发布或没订上 |
| 回放复现 | `ros2 bag play run01` + `ros2 topic hz` | 回放频率与录制一致，问题可重复出现 |
| 仿真 vs 实机 | 同一用例分别在 Gazebo 与实机跑 | 噪声、延迟、物理接触不同，仿真过 ≠ 实机过 |

- 磁盘、时长与时序（补充）：先 `ros2 topic bw /scan` 看带宽，按 `带宽 × 时长 × 安全系数` 预留空间，长稳测试前先试录 1 分钟；原速回放才是现场时序，`-r` 倍速只用于吞吐/压力验证（要按仿真时间跑需节点 `use_sim_time=true` 且回放侧发布 `/clock`，选项以 `ros2 bag play -h` 为准），两种时间混用时序结论必错。
- 分层定界：现象层（RViz 不显示、`rqt_plot` 曲线不动）→ 通信层（`topic hz`、`echo`、QoS、`rqt_graph`）→ 中间件/系统层（`ros2 doctor`、`ROS_DOMAIN_ID`、`ros2 multicast send` / `receive`）→ 硬件；层没定死前，不讨论是哪段代码的问题。

## 5. 易错点

1. **launch 文件没被 install**：`colcon build` 成功但 `ros2 launch` 报找不到文件——ament_cmake 补 `install(DIRECTORY launch ...)`，ament_python 补 `data_files`；`ros2 run` 能起不代表 launch 能找到。
2. **只 source 了 `/opt/ros/humble/setup.bash`**：自建包全部“不存在”，`ros2 pkg list` 里查不到；必须 source 工作空间的 `install/setup.bash`。
3. **入口函数名写错**：入口必须是固定名 `generate_launch_description`，且不能给它加参数；否则 `ros2 launch` 不识别，直接报生成失败。
4. **`ros2 bag record -a` 一把梭**：图像、点云一起录，几分钟几个 GB；录前先 `ros2 topic list -t` 与 `ros2 topic bw`，明确判据需要哪几个话题。
5. **用 `kill -9` 结束录制**：元数据没写完，`ros2 bag info` 报错或话题缺失；用 `Ctrl+C`。
6. **拿倍速回放或仿真时间做时序结论**：`-r 10`、`/clock` 与 `use_sim_time` 混用，会让“延迟/超时”结论失真。
7. **RViz 没设对 `Fixed Frame`**：显示项全灰或提示找不到坐标系，容易误判成“没数据”；先设 `map`/`odom` 再加 TF。

## 6. 自测题

1. launch 解决什么问题？Python launch 必须出现的入口函数名和返回值类型是什么？——参考：多节点启停与配置编排；`generate_launch_description()`，返回 `LaunchDescription`。
2. launch 里给节点加 `namespace="a"` 和 `parameters=[{"use_sim_time": True}]`，各在什么测试场景有用？——参考：同包起两套同名节点做 A/B 对比；让节点用仿真时间，避免与实机时间混用。
3. 写出“录 /scan 与 /odom、2 倍速、只回放 /scan”的三条命令。——参考：`ros2 bag record -o run01 /scan /odom`；`ros2 bag play run01 -r 2`；`ros2 bag play run01 --topics /scan`。
4. `ros2 launch` 报 `Package 'x' not found`，按顺序列出 3 个排查动作。——参考：`ros2 pkg prefix x` 是否有输出 → 是否 source 工作空间 → launch 是否被 install 到 `share/x/launch`。
5. RViz 与 Gazebo 的分工是什么？各举一个测试用途。——参考：RViz 消费话题做可视化，看数据对不对；Gazebo 产生仿真数据，在无实机时造场景、做回归。

## 7. 原文与版本

- 原文（Humble 版）：[第 5 章 章节导读](https://fishros.com/d2lros2/#/humble/chapt5/章节导读)；原文截图来自较早版本，本篇命令统一以 **ROS2 Humble** 为准——`ros2 bag` 默认存储 `sqlite3`，RViz 对应 `rviz2`，Gazebo 用 Humble 配套版本（classic）。

| 原文小节 | 本笔记覆盖情况 |
|---|---|
| 章节导读 | 只有标题与推广尾注，无正文（原文未展开） |
| 启动管理工具-Launch | 第 2、3.1 节；高级用法原文只给外链，未展开 |
| 命令行工具-ROS2CLI | 3.2 子命令总表与“忘命令就 `-h`” |
| 数据可视化工具-RVIZ | 3.3 入门配置，插件开发未展开 |
| 常用调试小工具-RQT | 3.4；`rqt_plot` / `rqt_console` 为常用补充 |
| 数据录播工具-rosbag | 3.5 record / info / play 及选项 |
| 兼容仿真工具-Gazebo | 3.6 与 RViz 区别、`gazebo_ros_pkgs`、demo；建模与插件开发未展开 |

明确缺口：

- 「基础篇-相关概念（QT / 仿真 / 配置文件）」在原文侧边栏被注释掉，对应页面只有“内容还在更新中”的占位，**未发布**，本篇不编造。
- launch 的 `IncludeLaunchDescription`、事件/定时动作等进阶用法原文未展开；RViz 插件开发与 URDF / TF 细节原文留到后续章节；Gazebo 模型创建与传感器插件参数未展开；原文图片与推广尾注未转载。
