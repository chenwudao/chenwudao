# 机器人学习与真机部署

**华南理工大学未来技术学院 · 舒琳课题组 · 2026 年 2 月至 12 月**  
**Robotics and deployment · Undergraduate technical lead for embodied AI**

我在课题组负责具身智能方向的技术工作，研究机器人如何结合视觉和触觉做决策，并指导研究生和本科生微调、部署视觉语言动作模型（VLA）。

## 不同平台上做了什么

| 平台 | 工作范围 |
| --- | --- |
| Franka Research 3、Kinova Gen3、UF6 | VLA 模型适配、微调及真机部署 |
| G2、Reachy 2 | 人形机器人真机实验 |
| 绝影 X30 | 参与 SLAM 和自主导航测试 |
| RealSense D455、PaXini、AgileTact | 相机和触觉传感器的实验使用 |

我常用 Python、C++、PyTorch、openpi、LeRobot、ROS 2、libfranka 和 OpenCV。各平台的实验任务与软件栈有所不同。

## 从一帧图像到一次动作

复查真机实验时，一个常见的困难是录像与执行日志各自都合理，却无法判断机器人做决定时到底看到了哪一帧。我把这个问题拆成三个时间点。

1. **观测**。相机何时采到这一帧？设备时钟和主机时钟能否直接比较？
2. **推理**。策略接收的是哪一个观测编号？推理花了多久？
3. **执行**。控制器何时接收动作，又在何时记录执行反馈？

[空白记录表](episode-log.csv)给出了一个通用样例。每行记录一次策略调用与其对应动作。时间戳单位为毫秒，只有在转换到同一单调时钟后才能相减。如果没有执行反馈，就将该列留空。

例如，观测时间为 100 ms，推理从 112 ms 到 142 ms，执行反馈在 160 ms 到达。推理耗时为 30 ms，但反馈距离观测已过去 60 ms。剩余 30 ms 分布在输入等待和下游处理环节。该示例仅用于解释字段。

## English overview

I mentored students in VLA fine-tuning and deployment on three robot arms. I also worked with G2 and Reachy 2 humanoids and helped test SLAM and autonomous navigation on the Jueying X30.

The [blank log](episode-log.csv) connects an observation, a policy call, a command and its feedback. Use one clock domain and leave missing feedback blank. In the example above, inference takes 30 ms while the interval from observation to feedback is 60 ms. Keeping both times helps distinguish a slow model from delays elsewhere in the system.

**Private** · 此处仅分享通用记录方法。处于匿名评审阶段的研究仓库保持私有。  
Research repositories under anonymous review remain private. No submission files or experiment logs are included here.

[返回项目列表 · More projects](https://github.com/chenwudao) · [个人主页 · Homepage](https://chenwudao.github.io/#experience)
