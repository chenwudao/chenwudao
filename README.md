# Junxi Chen · 陈俊西

华南理工大学未来技术学院 · 数据科学与大数据技术本科生 · 预计 2028 年毕业  
BSc student in Data Science and Big Data Technology · South China University of Technology · Class of 2028 (expected)

[中文主页](https://chenwudao.github.io/) · [English](https://chenwudao.github.io/en/) · [博客](https://chenwudao.github.io/blog/) · [Research notes](https://chenwudao.github.io/en/blog/) · [Jessewudao@outlook.com](mailto:Jessewudao@outlook.com)

我研究**具身智能体的感知与决策**。我关心机器人怎样结合视觉和触觉调整动作，以及学到的技能换到另一台机械臂上还能否使用。在舒琳课题组，我负责具身智能方向的技术工作，指导同学微调 VLA 模型并在真机上部署。

I study how robots use vision and touch to decide what to do next. In Lin Shu’s group, I worked on transferring manipulation skills across platforms and helped students fine-tune and deploy vision-language-action models on physical robots.

**正在寻找远程或线下科研助理机会。** I’m open to remote or on-site research assistant roles.

## 研究成果 · Research

### [Multimodal physiological correlates and prediction of transcutaneous electrotactile perception thresholds](https://doi.org/10.1016/j.array.2026.101462)

*Array* 32, 101462 (2026) · [复现代码 · Code](https://github.com/chenwudao/Electrotactility) · [中文笔记](https://chenwudao.github.io/blog/electrotactile-thresholds/) · [English notes](https://chenwudao.github.io/en/blog/electrotactile-thresholds/)

我参与方法设计、代码实现、验证和可视化。基于 32 人的 128 条手指记录，随机森林区分高低电触觉阈值的跨受试者五折平均准确率为 **72.86%**。  
I worked on modeling, validation and visualization. The random forest averaged **72.86%** strict accuracy across five participant-wise folds covering 128 finger records from 32 people.

### [CROA: Cross-Representation Optimal Alignment for Fine-Grained Targeted Transfer Attacks on MLLMs](https://github.com/chenwudao/CROAttack)

**共同第一作者 · Co-first author** · 公开稿件，录用结果待定 · [Manuscript](https://github.com/chenwudao/CROAttack/blob/main/paper_icassp/CROA_ICASSP2027.pdf) · [中文笔记](https://chenwudao.github.io/blog/croa-evaluation/) · [English notes](https://chenwudao.github.io/en/blog/croa-evaluation/)

我们用 100 对图像评测六个多模态模型，分析相同的图像变化如何影响不同模型生成的描述。  
We measured how often six models produced captions matching a specified target and how many target details the captions retained.

<!-- Add a new entry above this line after public release. -->
> **Private · 后续研究**  
> 部分在准备或匿名评审中的项目暂不公开。待可以分享时，我会在这里补充论文与代码。  
> I keep repositories for work in preparation or anonymous review private until I can share them.

## 机器人与交互 · Robotics and interaction

| 项目 · Project | 可以查看的内容 · What to explore |
| --- | --- |
| [RunAhead G1](https://github.com/chenwudao/RunAhead-G1) | 在 500 条仿真赛道上比较受扰后的奔跑恢复。Replay joint trajectories and compare V15 with V5 on the same courses. |
| [Embodied Adapters](https://github.com/chenwudao/Embodied-Adapters) | 离线检查相机映射、动作语义和观测时序。Try synthetic examples where matching tensor shapes hide incompatible robot commands. |
| [AutoGlass](https://github.com/chenwudao/AutoGlass) | 智能眼镜项目的眼部特征模拟与回归原型。Explore the simulated eye data and modeling behind the smart-glasses project. |
| [DoubleROI-OpenMV](https://github.com/chenwudao/DoubleROI-OpenMV) | 通道识别小车的 STM32 控制代码与 OpenMV 双层 ROI 笔记。Read the car firmware and the design notes for stabilizing camera detections. |

## 工程项目 · Software

| 项目 · Project | 可以查看的内容 · What to explore |
| --- | --- |
| [Weave](https://github.com/chenwudao/Weave) | 在本地 AI 工作区分派任务，从预测误差回查证据。Follow a forecast from hypothesis to recorded results in a local-first AI workspace. |
| [ImageNexus](https://github.com/chenwudao/ImageNexus) | Linux 图块并行处理与故障恢复。Replay scheduling and see which tiles need recomputing after a worker exits. |
| [NEFT](https://github.com/chenwudao/NEFT-System) | 在相同订单流上比较新能源车队调度策略。Compare dispatch policies under battery, payload and charging constraints. |
| [Battery Digital Twin](https://github.com/chenwudao/Battery-Digital-Twin) | 模拟 48 V 电池组，估计电量、温度与续航。Inspect simulated telemetry and test how load changes affect runtime. |
| [MetaUniverse-GZIC](https://github.com/chenwudao/MetaUniverse-GZIC) | 用 UE 5.2 搭建华工广州国际校区。Explore the virtual campus and its [development notes](https://chenwudao.github.io/blog/scut-metauniverse/). |
| [SmartChatBot](https://github.com/chenwudao/SmartChatBot-SecurityGateway) | 基于 FastAPI 和 PostgreSQL 的聊天网关原型。Trace message filtering, masking and audit records. |
| [FTP Server](https://github.com/chenwudao/FTP-Server) | C++11 和 ACE Reactor 网络编程。Follow a passive file transfer from command dispatch to the data connection. |

[教育、实习与荣誉](https://chenwudao.github.io/#experience) · [Experience and honors](https://chenwudao.github.io/en/#experience)
