# 泊车系统术语速查

> 配合 [README](README.md) 使用；索引/术语表为体例例外，不套正文模板。

| 术语 | 全称 / 中文 | 一句话解释 | 测试关注点 |
|---|---|---|---|
| HAP | 高级泊车（项目术语） | 项目/材料里的高级泊车总称，功能组合因项目而异 | 先确认包含哪些功能 |
| APA | Automated Parking Assist | 自动泊车辅助，车辆自动搜索并泊入/泊出 | 状态机、成功率、精度 |
| RPA | Remote Parking Assist | 遥控泊车，车外用手机/钥匙控制 | 连接、deadman、急停 |
| HPA | Home/记忆泊车 | 学习固定路线/车位后自动泊入 | 建图、定位、路线复现 |
| AVP | Automated Valet Parking | 指定区域无人代客泊入/取出，通常 L4 | 场端、云、geofence、fallback |
| 车位到车位 | Parking-to-Parking | 从入口/下车点到目标车位的连续辅助驾驶 | 路线、闸机、坡道、接管 |
| SAE L2 | 部分驾驶自动化 | 系统控制转向/加减速，驾驶员监督 | 接管、驾驶员监控 |
| SAE L4 | 高度驾驶自动化 | 限定 ODD 内系统完成驾驶，无需驾驶员 | ODD、fallback、远程协助 |
| ODD | Operational Design Domain | 设计运行域 | 边界/退出 |
| USS | Ultrasonic Sensor | 超声波雷达 | 近距、地面反射、盲区 |
| 环视 | Surround View | 4/5 路鱼眼拼接 | 标定、拼接、畸变 |
| LiDAR | 激光雷达 | 高精度测距/点云 | 点云质量、雨雾、脏污 |
| 4D 毫米波 | 4D Imaging Radar | 距离/速度/水平/垂直 | 分辨率、遮挡、金属反射 |
| BEV | Bird's Eye View | 鸟瞰图感知表示 | 遮挡、远距、真值 |
| Occupancy | 占用栅格/网络 | 描述空间是否被占用 | 边界、动态障碍 |
| 车位检测 | Parking Slot Detection | 识别线/空间车位及朝向/尺寸 | 检出率、误检、边界精度 |
| 线车位 | Lined Slot | 有标线的车位 | 标线磨损、反光 |
| 空间车位 | Free Space Slot | 无标线、按空间判断 | 邻车压线、柱/墙 |
| 语义地图 | Semantic Map | 带车道/车位/设施语义的地图 | 更新、漂移 |
| SLAM | Simultaneous Localization and Mapping | 同时定位与建图 | 漂移、重定位 |
| 定位 | Localization | 确定车辆在地图/场端中的位姿 | 精度、丢失、重定位 |
| 路径规划 | Path Planning | 生成泊入/泊出轨迹 | 可达性、碰撞、揉库 |
| 揉库 | Shunting | 多次前后调整完成泊入 | 次数、平顺性 |
| Pure Pursuit | 纯跟踪 | 基于预瞄点的路径跟踪 | 低速稳定性 |
| MPC | Model Predictive Control | 模型预测控制 | 约束、延迟、求解 |
| EPS | Electric Power Steering | 电动助力转向 | 转角/扭矩、延迟 |
| ESP | Electronic Stability Program | 车身稳定/制动执行 | 建压、减速度、ABS |
| EPB | Electric Parking Brake | 电子驻车 | 拉起/释放、坡道 |
| MEB | Maneuver Emergency Braking | 低速挪车紧急制动 | 误触发/漏触发、TTC |
| AEB | Autonomous Emergency Braking | 自动紧急制动 | 中高速前向 |
| TTC | Time To Collision | 碰撞时间 | 阈值、车速 |
| HMI | Human-Machine Interface | 人机界面 | 车位框、提示、接管 |
| 接管 | Takeover | 驾驶员/远程操作员接管车辆 | 请求时序、响应时间 |
| Deadman | 持续操作确认 | 遥控必须持续按住/确认 | 松手停车、断连 |
| UWB | Ultra-Wideband | 超宽带手机钥匙/定位 | 距离、方向、安全 |
| 场端 | Parking Facility Infrastructure | 停车场侧的感知/通信/管理 | 覆盖、时延、故障 |
| V2I | Vehicle-to-Infrastructure | 车与场端通信 | 丢包、切换、安全 |
| Drop-off / Pick-up | 下客/取车点 | AVP 的交接区域 | 交接、排队、失败取回 |
| Geofence | 地理围栏 | AVP/记忆泊车的允许区域 | 越界、退出 |
| Fallback | 后援响应 | 系统无法继续时由后援方（驾驶员/远程/系统）接管，进入最小风险状态 | 后援是否及时、是否可达 MRC |
| MRC / MRM | 最小风险状态/机动 | 系统在失效或退出 ODD 后达到的安全状态/动作 | 停车、靠边、保持 |
| SOTIF | Safety of the Intended Functionality | 预期功能安全 | 感知局限、误用 |
| 真值 | Ground Truth | 用于对比的参考数据 | 标定、同步、精度 |
| XIL | X-in-the-Loop | MIL/SIL/HIL/实车等分层验证 | 覆盖/置信度 |
| HIL | Hardware-in-the-Loop | 硬件在环 | 执行器/传感器注入 |
| 场景库 | Scenario Library | 可复现的测试场景集合 | 覆盖、优先级、版本 |
| 成功率 | Success Rate | 成功次数/总次数 | 分母、场景分档 |
| 入位精度 | Parking Accuracy | 角度/横向/纵向偏差 | 测量基准、真值 |
| 揉库次数 | Shunting Count | 泊入过程中的调整次数 | 均值/极值、车位大小 |
| 接管率 | Takeover Rate | 需要接管的次数/总次数 | 场景、严重度 |
| 误检/漏检 | False Positive/Negative | 误报/漏报 | 真值、置信度 |
| ODD 退出 | ODD Exit | 超出设计运行域 | 提示、降级、接管 |
| 影子模式 | Shadow Mode | 不控制车辆、只记录算法输出 | 数据闭环、对比 |
