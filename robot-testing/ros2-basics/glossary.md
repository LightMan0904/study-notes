# ROS2 术语速查（入门篇）

> 配合 [第 1–5 章笔记](README.md) 使用；只收「入门篇」出现或直接相关的术语。
> 命令默认在 ROS2 **Humble** 环境执行。

| 术语 | 中文 | 一句话解释 | 常用命令 / 位置 | 测试关注点 |
|---|---|---|---|---|
| ROS2 | 机器人操作系统 2 | 面向机器人的分布式软件框架 + 工具链，不是传统意义的操作系统 | — | 发行版（Humble）与 Ubuntu 版本必须匹配 |
| DDS | 数据分发服务 | OMG 标准的发布/订阅中间件，ROS2 的通信底座 | — | 自动发现、QoS、组播/端口是排障重点 |
| RTPS | 实时发布订阅协议 | DDS 的线上协议，可在 UDP/TCP/共享内存上跑 | — | 跨厂商 DDS 互通的基础 |
| RMW | ROS 中间件接口 | 对各家 DDS 的统一抽象层 | `ros2 doctor --report` | 换 DDS 实现后行为可能变化 |
| RCL | ROS 客户端库公共层 | 对话题/服务/参数/Action 的通用 C 接口，向上支撑 rclcpp/rclpy | — | 不同语言客户端行为应一致 |
| rclcpp | C++ 客户端库 | 用 C++ 写 ROS2 节点用的库 | `#include <rclcpp/rclcpp.hpp>` | 编译依赖、生命周期管理 |
| rclpy | Python 客户端库 | 用 Python 写 ROS2 节点用的库 | `import rclpy` | 环境/解释器版本、`PYTHONPATH` |
| Node | 节点 | 只负责一个模块化功能的进程（如雷达驱动、定位） | `ros2 run`、`ros2 node list/info` | 是否启动、是否重名、是否在预期域 |
| Topic | 话题 | 发布/订阅式单向通信通道，适合传感器数据流 | `ros2 topic list/echo/pub/hz` | 有没有数据、频率、类型、QoS |
| Message | 消息 | 话题上传输的结构化数据类型（`.msg`） | `ros2 interface show` | 发布/订阅两端类型必须一致 |
| Publisher / Subscriber | 发布者 / 订阅者 | 向话题写数据 / 从话题读数据的端点 | `ros2 topic info -v` | 端点数量、QoS 是否兼容 |
| Service | 服务 | 一问一答的请求/响应通信，同步语义 | `ros2 service list/call/type/find` | 服务端唯一、超时、返回码 |
| Interface | 接口 | 对 msg / srv / action 数据结构的统称 | `ros2 interface list/show` | 自定义接口要重新编译、版本要一致 |
| Action | 动作 | 面向长任务的通信：目标 + 反馈 + 结果，可取消 | `ros2 action list/info/send_goal` | 目标是否接受、反馈是否连续、能否取消 |
| Goal / Feedback / Result | 目标 / 反馈 / 结果 | Action 的三段式数据 | `ros2 action send_goal ... --feedback` | 结果码、耗时、反馈频率 |
| Parameter | 参数 | 节点的配置键值对，运行时可通过服务读写 | `ros2 param list/get/set/describe/dump/load` | 类型/范围、是否持久、是否所有实例都改到 |
| QoS | 通信质量 | DDS 的可靠性、历史、持久性等策略集合 | 代码中配置；`ros2 topic info -v` 可看 | 两端 QoS 不兼容会“收不到数据” |
| Domain ID | 域 ID | DDS 的逻辑网络编号，同域才能互相发现 | `export ROS_DOMAIN_ID=<0-101>` | 默认 0；多机/多组测试要隔离 |
| Participant | 参与者 | 每个 ROS2 进程对应一个 DDS participant，占用端口 | `ros2 node list` | 进程过多会占用相邻域端口 |
| Discovery | 发现 | DDS 自动找到同域节点的机制，ROS2 因此不需要 Master | `ros2 node list`、`ros2 daemon stop` | 组播、防火墙、网段会阻断发现 |
| Workspace | 工作空间 | 存放源码、构建产物和安装产物的目录 | `src/ build/ install/ log/` | 是否 source 对、是否多工作空间串环境 |
| Package | 功能包 | ROS2 的构建/分发单元，含 `package.xml` | `ros2 pkg create/list/executables` | 包名、依赖、可执行文件是否装上 |
| ament_cmake | CMake 构建类型 | C/C++ 功能包常用；接口包、launch 安装也用它 | `ros2 pkg create --build-type ament_cmake` | `CMakeLists.txt` 依赖与安装规则 |
| ament_python | Python 构建类型 | 纯 Python 功能包常用 | `ros2 pkg create --build-type ament_python` | `setup.py` 的 `entry_points` |
| colcon | 构建工具 | 一次构建工作空间内多个包 | `colcon build`、`--packages-select`、`--symlink-install` | 编译顺序、增量构建、环境覆盖 |
| launch | 启动文件 | 用一个文件描述多节点启动与配置 | `ros2 launch <pkg> <file>` | 参数/命名空间、找不到包或文件 |
| rosbag2 | 数据录播工具 | 把话题数据录成 `.db3`，可离线回放 | `ros2 bag record/info/play` | 录了哪些话题、时间戳、回放倍速 |
| RViz2 | 可视化工具 | 订阅话题做 3D 可视化，不做物理仿真 | `rviz2` | Fixed Frame、Display 配置是否正确 |
| RQT | 图形化调试工具集 | 插件式 GUI，常用 `rqt_graph` 看拓扑 | `rqt_graph`、`rqt_plot`、`rqt_console` | 图与预期拓扑是否一致、日志级别 |
| Gazebo | 物理仿真器 | 带物理引擎的机器人仿真环境 | `gazebo` / `ros2 launch` | 仿真与实机的传感器/延迟/摩擦差异 |
| Lifecycle node | 生命周期节点 | 用状态机管理节点启动/暂停/销毁 | `ros2 lifecycle list/get/set` | 状态迁移是否符合预期、是否“在但不干活” |
| Namespace | 命名空间 | 给节点/话题/服务名加前缀，隔离同名资源 | `--ros-args -r __ns:=/test` | 多套系统同机运行时的隔离手段 |
| Remap | 重映射 | 运行时把话题/服务/节点名换掉 | `--ros-args -r from:=to` | 接不同话题名、复用同一节点 |
| use_sim_time | 使用仿真时间 | 让节点用 `/clock` 而不是系统时间 | `-p use_sim_time:=true` | 仿真/回放时时间不同步会导致误判 |
