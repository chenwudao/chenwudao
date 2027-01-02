<p align="center">
  <img src="./avatar.jpg" alt="Junxi Chen with a dog" width="128" height="128" />
</p>

# Junxi Chen · 陈俊西

华南理工大学未来技术学院 · 数据科学与大数据技术本科生 · 预计 2028 年毕业  
BSc student in Data Science and Big Data Technology · South China University of Technology · Class of 2028 (expected)

[中文主页](https://chenwudao.github.io/) · [English](https://chenwudao.github.io/en/) · [博客](https://chenwudao.github.io/blog/) · [Research notes](https://chenwudao.github.io/en/blog/) · [Jessewudao@outlook.com](mailto:Jessewudao@outlook.com)

我研究**可信与高效的具身智能**。在舒琳课题组，我负责具身智能方向的技术工作，指导同学微调视觉语言动作模型（VLA）并在真机上部署。

My research focuses on **Trustworthy and Efficient Embodied Intelligence**. In Lin Shu’s group, I led technical work on embodied AI and mentored students in fine-tuning and deploying vision-language-action models on real robots.

- 具身智能与视觉语言动作模型 · Embodied AI and Vision-Language-Action Models
- 多模态人工智能安全与鲁棒性 · Multimodal AI Safety and Robustness
- 视触觉感知与机器人操作 · Visuotactile Perception and Robotic Manipulation
- 智能体的高效推理与推断 · Efficient Agent Reasoning and Inference

**正在寻找远程或线下科研助理机会。** I’m open to remote or on-site research assistant roles.

## 研究成果 · Research

### [Multimodal physiological correlates and prediction of transcutaneous electrotactile perception thresholds](https://doi.org/10.1016/j.array.2026.101462)

Hongbo Yao, Chuhang Lin, **Junxi Chen**, Siyuan Li, Shaofeng Tan, Jane You, Qiwei Xiong, Haoqiang Hua, Lin Shu

*Array* 32, 101462 (2026) · [论文 · Paper](https://doi.org/10.1016/j.array.2026.101462) · [复现代码 · Code](https://github.com/chenwudao/Electrotactility) · [中文笔记](https://chenwudao.github.io/blog/electrotactile-thresholds/) · [English notes](https://chenwudao.github.io/en/blog/electrotactile-thresholds/)

<p align="center">
  <a href="https://chenwudao.github.io/blog/electrotactile-thresholds/#demo"><img src="https://raw.githubusercontent.com/chenwudao/chenwudao.github.io/main/src/assets/fingertip.png" width="270" alt="指尖电触觉阈值交互演示 · Explore fingertip stimulation thresholds" /></a>
</p>

[交互演示 · Interactive demo](https://chenwudao.github.io/en/blog/electrotactile-thresholds/#demo)

我参与方法设计、代码实现、验证和可视化。基于 32 人的 128 条手指记录，随机森林区分高低电触觉阈值的跨受试者五折平均准确率为 **72.86%**。  
I worked on modeling, validation and visualization. The random forest averaged **72.86%** strict accuracy across five participant-wise folds covering 128 finger records from 32 people.

### [CROA: Cross-Representation Optimal Alignment for Fine-Grained Targeted Transfer Attacks on MLLMs](https://github.com/chenwudao/CROAttack)

**共同第一作者 · Co-first Author** · 公开稿件 · Public manuscript

**Junxi Chen**†, Max He†, Jiahao Zhang, Xiaoli Zhao, Jinyi Pang, Zuyi Li, Yilin Wu · † 同等贡献 / Equal contribution

同一处图像扰动，能否让不同模型都描述出指定目标的细节？我们在六个多模态大模型上测试了 100 对源图与目标图，分别衡量整句语义与目标关键词的匹配程度，分析细粒度定向攻击如何跨模型迁移。

Can the same image perturbation steer different models toward the details of a chosen target? We tested fine-grained targeted transfer across six multimodal language models on 100 source–target image pairs, scoring both caption meaning and target keywords.

<p align="center">
  <a href="https://chenwudao.github.io/blog/croa-evaluation/#demo"><img src="https://chenwudao.github.io/media/croa.png" width="500" alt="CROA 与四种基线在六个模型上的表现 · Six-model comparison" /></a>
</p>

[交互图表 · Interactive chart](https://chenwudao.github.io/en/blog/croa-evaluation/#demo) · [论文 · Paper](https://github.com/chenwudao/CROAttack/blob/main/paper_icassp/CROA_ICASSP2027.pdf) · [代码 · Code](https://github.com/chenwudao/CROAttack) · [中文笔记](https://chenwudao.github.io/blog/croa-evaluation/) · [English notes](https://chenwudao.github.io/en/blog/croa-evaluation/)

## 研究经历 · Research experience

### TacBound: Uncertainty-Aware Visuotactile Supervision for Fragile Manipulation with Frozen VLAs

**第一作者 · 研究论文** / **First Author · Research Manuscript**

夹起一颗生鸡蛋，握力太小会滑落，太大又会压破蛋壳。TacBound 在接触前用视觉估计所需握力和形变参考值，抓取后根据指尖触觉调整握力，保持原有 VLA 策略参数不变。我们在 Franka Research 3 上测试了这套方法，公开了代码和 50 段真机演示，包含成功和失败案例。

How can a robot pick up a raw egg without dropping or cracking it? Before contact, TacBound uses vision to estimate the grip force needed and set a deformation reference. During transport, it adjusts the grip using fingertip feedback while keeping the VLA policy frozen. We tested it on a Franka Research 3 and released the code and 50 real-robot clips, including successes and failures.

<p align="center">
  <a href="https://chenwudao.github.io/blog/tacbound/#demo"><img src="https://chenwudao.github.io/media/egg.jpg" width="680" alt="点击观看机械臂抓放生鸡蛋 · Watch the real-robot egg placement demo" /></a>
</p>

[▶ 播放真机演示 · Play demo](https://chenwudao.github.io/blog/tacbound/#demo) · [Project Page](https://chenwudao.github.io/en/blog/tacbound/) · [代码 · Code](https://github.com/chenwudao/Tacbound) · [真机演示 · Demo](https://github.com/chenwudao/Tacbound/blob/main/demos/README.md) · [生鸡蛋抓放 · Egg placement](https://github.com/chenwudao/Tacbound/blob/main/demos/videos/04_novel_object_egg/egg_03_tacbound_intact.mp4)

### IS-Attack: Residual Inversion for Gray-Box Attacks on LVLM Vision Encoders

**第一作者 · 研究论文** / **First Author · Research Manuscript**

视觉特征受到干扰时，模型会漏掉图像细节，还是会描述并不存在的物体？我在三种开源多模态大模型上比较了六种视觉编码器配置，分别评估图像描述、视觉问答和物体幻觉。

When visual features are perturbed, does a model miss details or describe objects that are absent? I compared six vision encoder configurations across three open multimodal models, evaluating image captioning, visual question answering and object hallucination separately.

<p align="center">
  <a href="https://chenwudao.github.io/blog/vision-encoder-evaluation/#demo"><img src="https://chenwudao.github.io/media/is-attack.png" width="740" alt="IS-Attack 方法框架与独立图像描述示例 · Framework and captioning example" /></a>
</p>

公开版本包含特征目标、两阶段图像优化器和合成输入的 CPU 示例。论文暂未公开。  
The public release includes the feature objective, two-stage image optimizer and synthetic CPU demos. The manuscript remains private.

[代码 · Code](https://github.com/chenwudao/IS-Attack) · [CPU 示例 · Demos](https://github.com/chenwudao/IS-Attack#quick-start) · [协议与消融 · Protocol](https://github.com/chenwudao/IS-Attack/blob/main/docs/protocol.md) · [验证 · Checks](https://github.com/chenwudao/IS-Attack#verification)

[图解](https://chenwudao.github.io/blog/vision-encoder-evaluation/) · [Illustrated guide](https://chenwudao.github.io/en/blog/vision-encoder-evaluation/)

## 机器人与交互 · Robotics and interaction

WholeDex、FlowRUA 和 ForeDex 与 Ziheng Xu 共同完成。I worked with Ziheng Xu on WholeDex, FlowRUA and ForeDex.

| 项目 · Project | 可以查看的内容 · What to explore |
| --- | --- |
| [WholeDex · Unitree G1](https://github.com/chenwudao/WholeDex) | G1 真机抓放，协调手指、手臂与躯干。[真机与框架](https://chenwudao.github.io/blog/wholedex/) · [Demo & architecture](https://chenwudao.github.io/en/blog/wholedex/) |
| [FlowRUA](https://github.com/chenwudao/FlowRUA) | 机械臂在运动中响应新的语音指令。[Interruptible manipulation demo](https://chenwudao.github.io/en/#flowrua) |
| [ForeDex](https://github.com/chenwudao/ForeDex) | 用前臂肌电信号遥操作机械臂与灵巧手。[真机与框架](https://chenwudao.github.io/blog/foredex/) · [Demo & architecture](https://chenwudao.github.io/en/blog/foredex/) |
| [RunAhead G1 · 课程项目 / Course project](https://github.com/chenwudao/RunAhead-G1) | [仿真回放](https://chenwudao.github.io/blog/runahead-g1/) · [Simulation demo](https://chenwudao.github.io/en/blog/runahead-g1/) · 对照 500 条赛道的恢复结果。Compare V15 and V5 on 500 paired MuJoCo courses. |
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
