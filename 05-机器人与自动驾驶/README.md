# 机器人与自动驾驶

> 5 类岗位：感知、SLAM／定位、预测／规划、控制、具身智能。

## 目录

- [方向说明](#方向说明)
- [岗位文档](#岗位文档)
- [共同学习资源](#共同学习资源)

## 方向说明

除深度学习外，还需要几何、状态估计、运动学、动力学和控制基础。岗位之间分工明显，不要求入门阶段同时掌握所有模块。

## 岗位文档

| 岗位 | 核心工作 | 详细文档 |
| --- | --- | --- |
| 感知算法工程师 | 相机、雷达和点云感知 | [进入文档](感知算法工程师.md) |
| SLAM／定位算法工程师 | 位姿估计、定位与建图 | [进入文档](SLAM与定位算法工程师.md) |
| 预测／规划算法工程师 | 目标行为预测与路径规划 | [进入文档](预测与规划算法工程师.md) |
| 控制算法工程师 | 将轨迹和动作转化为稳定控制输入 | [进入文档](控制算法工程师.md) |
| 具身智能算法工程师 | 机器人策略学习与动作生成 | [进入文档](具身智能算法工程师.md) |

## 共同学习资源

- [Modern Robotics](https://hades.mech.northwestern.edu/index.php/Modern_Robotics)：机器人学教材与代码，按运动学、动力学、控制顺序学习。
- [PythonRobotics](https://atsushisakai.github.io/PythonRobotics/)：Python 算法示例库，覆盖定位、规划与控制。
- [Hugging Face Robotics Course](https://huggingface.co/learn/robotics-course/en/unit0/1)：机器人学习课程，包含数据和 LeRobot 实践。
- [LeRobot](https://github.com/huggingface/lerobot)：机器人学习工具库，提供数据格式、策略训练、评估和机器人接入能力。

先补数学、坐标变换和机器人学基础，再选择一个岗位方向。优先在公开数据集和仿真环境中建立可复现基线，再考虑实机。
