# 第 2 章 第一个节点：工作空间、功能包与构建（学习笔记）

> 更新：2026-12-08 ｜ 标签：ROS2, 节点, colcon, 工作空间, 多机通信 ｜ 来源：鱼香ROS《动手学ROS2》第 2 章（Humble）

## 1. 本章要解决什么

- 把「一行命令跑起来节点」拆成三层看懂：单包编译（gcc → make → CMake）、打包（功能包/工作空间）、构建调度（colcon）。
- 搞清楚 ROS2 在运行期如何找到包、可执行文件、头文件、动态库和 Python 模块。
- 用 `rclcpp` / `rclpy` 各写一个最小节点，走通 `colcon build` → `source` → `ros2 run` → `ros2 node list`。
- 理解 DDS 自动发现与 `ROS_DOMAIN_ID`，能解释「同一网段却互相看不到」。
- 目标不是背 API，而是遇到 `No such file or directory`、`undefined reference`、`Package not found` 时知道卡在哪一层。

## 2. 核心概念

### 2.1 节点：一个进程，一个职责

- 节点是 ROS2 程序的基本运行单元（通常一个进程内一个节点），应只负责一个模块化功能。
- 节点之间通过四种通信方式交互，按通信语义选择：

| 通信 | 语义 | 典型用途 | 测试关注点 |
| --- | --- | --- | --- |
| 话题 topic | 发布/订阅，持续数据流 | 传感器数据、状态广播 | 频率、丢帧、QoS 是否匹配 |
| 服务 service | 请求/应答，一次性 | 开关、标定、查询 | 超时、并发请求、服务端是否在线 |
| 参数 parameter | 运行时键值配置 | 阈值、模式、标定值 | 越界值、参数是否真正生效 |
| 动作 action | 长任务 + 反馈 + 可取消 | 导航、机械臂运动 | 中途取消、反馈连续性、失败码 |

- 节点的身份是「命名空间 + 节点名」，与可执行文件名不是一回事；源码里写死的节点名可用启动参数重映射。

### 2.2 工作空间与功能包

- 工作空间就是「装若干功能包的目录」，约定顶层有 `src/`；一个工作空间可含多个功能包，一个功能包可含多个可执行文件（多个节点）。

| 目录 | 作用 | 测试含义 |
| --- | --- | --- |
| `src/` | 源码（功能包放这里） | 唯一需要人维护的部分 |
| `build/` | 中间产物、CMake 缓存 | 编译诡异时报错常要删它重来 |
| `install/` | 安装产物 + 环境脚本 | `ros2 run` 实际找的是这里 |
| `log/` | 每次 colcon 调用的日志 | 构建失败先看最近一次的日志 |

- 功能包 = 源码 + 清单 + 构建脚本；`package.xml` 记录包名、版本、依赖、构建类型，决定构建顺序与依赖解析。
- 常见构建类型：`ament_cmake`（C++，CMake 的 ROS2 增强）、`ament_python`（纯 Python）、`cmake`（普通 CMake 包）。
- 两者差异落在「构建系统 + 入口声明」：`ament_cmake` 用 `CMakeLists.txt`（`add_executable` + `ament_target_dependencies` + `install`），`ament_python` 用 `setup.py` 的 `console_scripts` 注册可执行入口，没有 CMakeLists 那套编译流程。

### 2.3 构建系统 vs 构建工具

- 构建系统管「单个包」：`CMake`/`ament_cmake`、`Python setuptools`。
- 构建工具管「多个包的顺序与环境」：`colcon`。它按依赖顺序调用各包的构建系统，并生成 `install/` 下的环境脚本。
- 所以 ROS2 不是「用 colcon 替代 CMake」，而是 colcon 在外、CMake/setuptools 在内；`ament_cmake` 可理解为「CMake + ROS2 约定的函数与安装布局」。
- 为什么不直接用 gcc/make：依赖与链接参数要手写且易漏；CMake 用 `find_package` 自动生成；colcon 再解决多包顺序、并行、隔离安装与 `source`。

### 2.4 依赖查找：C++ 与 Python 两条路

- C++：`find_package(rclcpp REQUIRED)` 按 `<package>_DIR`、`CMAKE_PREFIX_PATH` 等查找 `<prefix>/share/<pkg>/cmake/<pkg>Config.cmake`（或 `Find<pkg>.cmake`），执行后得到导入目标 `rclcpp::rclcpp`，再 `target_link_libraries` 链接。
- 找得到 `Config.cmake` 的一个常见原因是 `PATH` 里有 `/opt/ros/humble/bin`：`bin`/`sbin` 结尾的路径会回退到上一级前缀，再去 `share/...` 里找。
- Python：`import rclpy` 走 `PYTHONPATH`（Humble 下含 `site-packages`、`local/lib/python3.10/dist-packages` 一类路径）；包内可执行入口由 `setup.py` 的 `entry_points` / `console_scripts` 声明。
- `ament_target_dependencies(<target> rclcpp)` 是把头文件、库、依赖信息一次挂到目标上的 ROS2 便捷函数，对应手写 include 目录 + `target_link_libraries`。

### 2.5 DDS 发现与多机通信

- ROS2 无 master，节点靠 DDS 自动发现；能否发现取决于是否在同一个「域」（domain）。
- 所有节点默认域 ID 为 0；不同域互相不可见。同一物理网络上多组机器并行时，应各给不同域 ID。
- 域 ID 会换算成 UDP 端口用于发现与通信：Linux 建议用 0–101（避开内核临时端口 32768–60999）。
- 示例：域 1 使用 7650/7651 做组播；每个 ROS2 进程创建一个 DDS participant 并占用两个端口，进程多了会溢到相邻域的端口（域 1 的第 121 个进程会碰到域 2 的 7900/7901）。
- 实践：小规模测试机用低域 ID；同机并行多套系统时，先分配域 ID 再启动进程。

## 3. 关键命令与最小示例

| 阶段 | 命令 | 说明 |
| --- | --- | --- |
| 裸 gcc | `g++ node.cpp -I<include> -L<lib> -lrclcpp -lrcutils` | 手工指定头文件/库，容易漏且难维护 |
| make | `make build` / `make clean` | 把 g++ 命令批处理，但指令仍手写 |
| CMake | `mkdir build && cd build && cmake .. && make` | 从 `CMakeLists.txt` 生成 Makefile |
| 建包 | `ros2 pkg create --build-type ament_cmake --dependencies rclcpp <pkg>` | Python 包换成 `ament_python` + `rclpy` |
| 列包 | `ros2 pkg list` / `ros2 pkg prefix <pkg>` / `ros2 pkg xml <pkg>` | 确认包是否存在、解析到哪一份 |
| 列可执行 | `ros2 pkg executables <pkg>` | 构建/安装后核对产物 |
| 构建 | `colcon build` | 生成 `build/`、`install/`、`log/` |
| 单包 | `colcon build --packages-select <pkg>` | 改一个包不用全编 |
| 符号链接 | `colcon build --symlink-install` | Python 改文件免重新 build |
| 透传 CMake 参数 | `colcon build --cmake-args -DBUILD_TESTING=0` | 参数原样传给 CMake |
| 环境 | `source install/setup.bash` | 每个新终端都要做 |
| 运行 | `ros2 run <pkg> <exe>` | 加 `--ros-args -p 参数:=值` 启动时传参 |
| 重映射 | `ros2 run <pkg> <exe> --ros-args --remap __node:=new_name` | 同机起多个同代码节点时必用 |
| 观察 | `ros2 node list` / `ros2 node info /<node>` | 看节点名、看它暴露的接口 |

最小 Python 节点（`ament_python`，可执行入口写进 `setup.py` 的 `console_scripts`）：

```python
import rclpy
from rclpy.node import Node

def main():
    rclpy.init()
    rclpy.spin(Node("demo_py_node"))   # 建节点 + 事件循环
    rclpy.shutdown()
```

最小 C++ 节点（`ament_cmake`，另需 `add_executable` 与 `install(TARGETS ... DESTINATION lib/${PROJECT_NAME})`）：

```cpp
#include "rclcpp/rclcpp.hpp"
int main(int argc, char **argv) {
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared<rclcpp::Node>("demo_cpp_node"));
    rclcpp::shutdown();
}
```

固定四步：`colcon build` → `source install/setup.bash` → `ros2 run <pkg> <exe>` → 另开终端 `ros2 node list` 验证；同时确认两个终端的 `ROS_DOMAIN_ID` 一致。

## 4. 测试视角

和 CAN/UDS 日志定界一样，先证伪环境层，再怀疑应用层。按「环境 → 包 → 可执行 → 进程」四层查：

| 现象 | 先做什么 | 判据/说明 |
| --- | --- | --- |
| `Package 'xxx' not found` | `ros2 pkg list \| grep xxx`；`ros2 pkg prefix xxx` | 包不在当前环境：没 source、没编译，或路径不对 |
| `No executable found` | `ros2 pkg executables <pkg>`；`ls install/<pkg>/lib/<pkg>` | 包在但产物缺：C++ 少 `install()`，Python 少 `console_scripts` |
| `ros2 run` 后立刻退出/崩溃 | `echo $?`；`ros2 node list` 是否为空 | 属「进程起不来」，看 stderr 与应用日志，不是查找问题 |
| 同机两个终端互不可见 | 两边 `echo $ROS_DOMAIN_ID`（未设置即 0） | 域 ID 不一致时同机也不会发现 |
| 同名节点只看到一个/行为混乱 | `ros2 node list`；`ros2 node info /<name>` | 重名覆盖或起错实例，用 `--remap __node:=` 区分 |
| 多机同网段不通 | 逐项核对域 ID → 网段/路由 → 防火墙 → 组播 | 原文只展开域 ID；防火墙/组播/网段属通用排障（原文未展开） |
| 改了代码不生效 | 是否 `--symlink-install`；是否重新 build 并 source | 默认是拷贝安装，不重编就还是旧产物 |

- `source` 串环境/多工作空间覆盖：后 source 的排在前面，同名包会解析到新的一份；`ros2 pkg prefix <pkg>` 是确认「当前 shell 实际用哪个」的最快手段。测某一版时开干净终端，只 source 该工作空间。
- 每次 build 后固定核对三件事：`ros2 pkg executables <pkg>` 有产物、`ros2 pkg prefix` 指向预期路径、进程稳定存活若干秒。
- 节点名与命名空间也是「测试配置项」：同一功能包起两份做对比时必须 remap，否则后起的实例会干扰观察。

## 5. 易错点

1. `colcon build` 成功不等于能跑：漏 `source install/setup.bash`，或 CMake 里没有 `install(...)`、`setup.py` 没写 `console_scripts`，`ros2 run` 就找不到可执行文件。
2. 新终端忘记 source：ROS2 环境按 shell 生效，不是全局的；多开终端时最容易出现「这台能跑那台不行」。
3. 多个工作空间乱 source：同名包后被覆盖，测的是旧版还是新版全看 shell 顺序，用 `ros2 pkg prefix` 落到实锤。
4. 改了 Python 代码不重新 build：默认是拷贝到 `install/`，除非 `--symlink-install`；`python3 脚本.py` 能跑，不代表 `ros2 run` 能跑。
5. 把 gcc 报错和 CMake 报错当成一回事：`No such file or directory` 是找头文件（`-I`/`find_package`），`undefined reference to` 是找库（`-L/-l`/`target_link_libraries`），修的方向不同。
6. 域 ID 或进程数量配错：同机不同 shell 域 ID 不一致就互相看不见；单机进程太多会溢出到相邻域端口，多套系统并行要预留域。
7. 多机不通先怀疑代码：先查域 ID、网段/路由、防火墙和组播，再查 DDS 配置；这几项原文只覆盖域 ID，其余属通用排障。

## 6. 自测题

1. 工作空间下 `src/`、`build/`、`install/`、`log/` 各存什么？想彻底重编应删哪个？`ros2 run` 实际找的是哪个？
2. 既然有 gcc 和 CMake，为什么 ROS2 还要 colcon？`ament_cmake` 与裸 CMake 项目的主要差别是什么？
3. C++ 侧 `find_package(rclcpp REQUIRED)` 大致沿哪些环境变量/目录找 `Config.cmake`？Python 侧 `import rclpy` 依赖哪个环境变量、可执行入口写在哪？
4. 功能包能被 `ros2 pkg list` 列出，但 `ros2 run` 报 `No executable found`，按什么顺序查？用哪几条命令确认？
5. 两台机器同网段、同域 ID 却互相看不到，给出至少四项排查顺序；`ROS_DOMAIN_ID` 不设置时是多少？

## 7. 原文与版本

- 原文入口：https://fishros.com/d2lros2/#/humble/chapt2/章节导读
- 版本基线：Humble Hawksbill（Ubuntu 22.04、Python 3.10、CMake 3.22）。命令、路径、依赖名以 Humble 为准，换发行版需重新核对。
- 覆盖小节（按原文顺序）：

| 原文小节 | 本笔记对应 |
| --- | --- |
| 章节导读 / 食用方法 | §1 |
| 使用 gcc、make、CMakeLists.txt 编译节点 | §2.3、§3 |
| CMake 依赖查找流程、Python 依赖查找流程、Python 打包 setup | §2.4、§5 |
| 节点介绍、功能包与工作空间、Colcon 使用、Colcon 进阶 | §2.1、§2.2、§3 |
| RCLCPP/RCLPY 编写节点、面向对象思想、OOP 写节点 | §2.1、§3 骨架 |
| 节点发现与多机通信（域 ID） | §2.5、§4 |

- 缺口标注：原文导读列出的「生命周期节点、同进程多节点、五种写节点方式、客户端库源码导读、包运行原理」在本次覆盖的小节中均未展开（原文未展开）；域 ID 到 UDP 端口计算器为外部链接，未搬运（原文未展开）；多机的防火墙/组播/网段排障为通用补充（原文未展开）。
- 原文夹带的社群、推广与捐赠类内容不属于技术内容，本笔记不保留；原文引用图片一律不转存。
