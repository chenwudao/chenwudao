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

**Hongbo Yao†, Chuhang Lin†**, **Junxi Chen**, Siyuan Li, Shaofeng Tan, Jane You, Qiwei Xiong, Haoqiang Hua, Lin Shu

**† 共同第一作者 · Co-first authors**　Hongbo Yao & Chuhang Lin

*Array* 32, 101462 (2026) · [论文 · Paper](https://doi.org/10.1016/j.array.2026.101462) · [复现代码 · Code](https://github.com/chenwudao/Electrotactility) · [中文笔记](https://chenwudao.github.io/blog/electrotactile-thresholds/) · [English notes](https://chenwudao.github.io/en/blog/electrotactile-thresholds/)

<p align="center">
  <a href="https://chenwudao.github.io/blog/electrotactile-thresholds/#demo"><img src="https://raw.githubusercontent.com/chenwudao/chenwudao.github.io/main/src/assets/fingertip.png" width="270" alt="指尖电触觉阈值交互演示 · Explore fingertip stimulation thresholds" /></a>
</p>

[交互演示 · Interactive demo](https://chenwudao.github.io/en/blog/electrotactile-thresholds/#demo)

怎样预测一个新受试者对电刺激的敏感度？我参与设计并实现了结合身体成分、指尖形态和皮肤阻抗的预测模型。为检验模型能否适应新人，我把同一人的四条手指记录放在同一折。在 32 人的 128 条记录上，随机森林区分高低阈值的五折平均准确率为 72.86%。  
Can we predict how sensitive a new participant is to electrical stimulation? I helped build a model combining body composition, fingertip shape and skin impedance. I kept each person’s four fingers in the same fold to test generalization to new people. Across 128 records from 32 participants, the random forest averaged 72.86% accuracy over five folds.

### [CROA: Cross-Representation Optimal Alignment for Fine-Grained Targeted Transfer Attacks on MLLMs](https://github.com/chenwudao/CROAttack)

**共同第一作者 · Co-first Author** · 公开稿件 · Public manuscript

**Junxi Chen**†, Max He†, Jiahao Zhang, Xiaoli Zhao, Jinyi Pang, Zuyi Li, Yilin Wu · † 同等贡献 / Equal contribution

不同模型可能把同一张图描述成目标场景，却漏掉关键细节。我参与设计了 CROA，把整图语义与局部特征对齐结合起来，并分别评估整句含义和目标关键词。在 100 对图像上，三款商业模型的平均定向攻击成功率为 51.0%，三款开源模型为 92.0%，最强基线分别为 47.7% 和 85.0%。  

A caption can match a target scene yet miss its defining details. I helped design CROA to align both whole images and local features, then evaluated caption meaning and target keywords separately. On 100 image pairs, mean targeted success reached 51.0% across three commercial models and 92.0% across three open models. The strongest baseline scored 47.7% and 85.0%, respectively.

<p align="center">
  <a href="https://chenwudao.github.io/blog/croa-evaluation/#demo"><img src="https://chenwudao.github.io/media/croa.png" width="500" alt="CROA 与四种基线在六个模型上的表现 · Six-model comparison" /></a>
</p>

[交互图表 · Interactive chart](https://chenwudao.github.io/en/blog/croa-evaluation/#demo) · [论文 · Paper](https://github.com/chenwudao/CROAttack/blob/main/paper_icassp/CROA_ICASSP2027.pdf) · [代码 · Code](https://github.com/chenwudao/CROAttack) · [中文笔记](https://chenwudao.github.io/blog/croa-evaluation/) · [English notes](https://chenwudao.github.io/en/blog/croa-evaluation/)

## 研究经历 · Research experience

### TacBound: Uncertainty-Aware Visuotactile Supervision for Fragile Manipulation with Frozen VLAs

**第一作者 · 研究论文** / **First Author · Research Manuscript**

机器人抓鸡蛋时，握力太小容易滑落，太大又会压破蛋壳。我在冻结的视觉语言动作策略上加入握力调节模块，先用视觉估计握力和形变参考值，再用指尖触觉修正握力。在 Franka Research 3 的标准工作区测试中，40 次抓放有 39 次无损完成。  

A robot can drop an egg if it grips too loosely or crack it if it squeezes too hard. I added a grip supervisor to a frozen vision-language-action policy. It estimates grip force and a deformation reference from vision, then adjusts force using fingertip feedback. In the standard Franka Research 3 workspace, 39 of 40 pick-and-place trials succeeded without damage.

<p align="center">
  <a href="https://chenwudao.github.io/blog/tacbound/#demo"><img src="https://chenwudao.github.io/media/egg.jpg" width="680" alt="点击观看机械臂抓放生鸡蛋 · Watch the real-robot egg placement demo" /></a>
</p>

[▶ 播放真机演示 · Play demo](https://chenwudao.github.io/blog/tacbound/#demo) · [Project Page](https://chenwudao.github.io/en/blog/tacbound/) · [代码 · Code](https://github.com/chenwudao/Tacbound) · [真机演示 · Demo](https://github.com/chenwudao/Tacbound/blob/main/demos/README.md) · [生鸡蛋抓放 · Egg placement](https://github.com/chenwudao/Tacbound/blob/main/demos/videos/04_novel_object_egg/egg_03_tacbound_intact.mp4)

### IS-Attack: Residual Inversion for Gray-Box Attacks on LVLM Vision Encoders

**第一作者 · 研究论文** / **First Author · Research Manuscript**

模型是漏看了图中的细节，还是凭空描述了一个物体？我提出 IS-Attack，用残差反转研究视觉编码器受扰后模型如何出错。我在三种开源模型、六种编码器配置下分别评估描述、问答和物体幻觉。图中展示了一个具体失误：模型把进站的列车描述成了船。  

Did the model miss a detail or invent an object? I developed IS-Attack using residual inversion to study how changes in a vision encoder affect downstream answers. I evaluated captioning, visual question answering and object hallucination separately across three open models and six encoder configurations. In the example shown, a model described a train arriving at a station as a boat.

<p align="center">
  <a href="https://chenwudao.github.io/blog/vision-encoder-evaluation/#demo"><img src="https://chenwudao.github.io/media/is-attack.png" width="740" alt="IS-Attack 方法框架与独立图像描述示例 · Framework and captioning example" /></a>
</p>

公开版本包含特征目标、两阶段图像优化器和合成输入的 CPU 示例。论文暂未公开。  
The public release includes the feature objective, two-stage image optimizer and synthetic CPU demos. The manuscript remains private.

[代码 · Code](https://github.com/chenwudao/IS-Attack) · [CPU 示例 · Demos](https://github.com/chenwudao/IS-Attack#quick-start) · [协议与消融 · Protocol](https://github.com/chenwudao/IS-Attack/blob/main/docs/protocol.md) · [验证 · Checks](https://github.com/chenwudao/IS-Attack#verification)

[图解](https://chenwudao.github.io/blog/vision-encoder-evaluation/) · [Illustrated guide](https://chenwudao.github.io/en/blog/vision-encoder-evaluation/)

## 机器人与交互 · Robotics and interaction

| 项目 · Project | 问题、方法与结果 · Approach and results |
| --- | --- |
| [WholeDex · Unitree G1](https://github.com/chenwudao/WholeDex)<br>[真机与框架](https://chenwudao.github.io/blog/wholedex/) · [Demo & architecture](https://chenwudao.github.io/en/blog/wholedex/) | G1 转腕前伸时，过早松手会让物体撞上盒沿。我们让视觉语言动作策略一次预测 30 步动作，由全身和手指控制器同步执行。真机演示中，G1 抓起茄子，转腕越过盒沿后才松手。<br>Releasing too early can catch the object on the rim of a box. We synchronized G1’s whole-body and finger controllers around a 30-step action sequence predicted by a vision-language-action policy. In the hardware demo, G1 held an eggplant through the wrist turn and released it after clearing the rim. |
| [FlowRUA](https://github.com/chenwudao/FlowRUA)<br>[Interruptible manipulation demo](https://chenwudao.github.io/en/#flowrua) | 机械臂已经拿起蓝色积木，操作者却改口说“先放绿色”。我们让 PiPER 在运动中持续监听，听到人声就暂停，等指令说完再更新计划。演示中，它放回蓝块，按新顺序完成了摆放。<br>What if the operator says “green first” after the arm has picked up the blue block? We kept PiPER listening during motion so it pauses when speech starts and replans after the instruction ends. In the demo, it puts the blue block back and finishes in the new order. |
| [ForeDex](https://github.com/chenwudao/ForeDex)<br>[真机与框架](https://chenwudao.github.io/blog/foredex/) · [Demo & architecture](https://chenwudao.github.io/en/blog/foredex/) | 换人操作灵巧手，能否省去手套和个人标定？我们用腕部追踪控制机械臂，从八通道前臂肌电重建手势。在 11 项任务中，8 名新操作者的指尖捏取和整手抓握成功率分别为 67.5% 和 65.2%。<br>Can a new operator control a dexterous hand without a glove or personal calibration? We paired wrist tracking for the arm with hand poses decoded from eight channels of forearm muscle activity. Across 11 tasks, eight new operators achieved 67.5% success on precision pinches and 65.2% on power grasps. |
| [RunAhead G1 · 课程项目 / Course project](https://github.com/chenwudao/RunAhead-G1)<br>[仿真回放](https://chenwudao.github.io/blog/runahead-g1/) · [Simulation demo](https://chenwudao.github.io/en/blog/runahead-g1/) | G1 受侧推后如何稳住脚步？我结合短时预测、MPC 与强化学习调整落脚。500 条仿真赛道上完赛 249 条，基线为 227 条。<br>I combined prediction, MPC and learned corrections to recover from lateral pushes. G1 finished 249 of 500 simulated courses versus 227 for the baseline. |
| [Embodied Adapters](https://github.com/chenwudao/Embodied-Adapters) | 形状相同的动作向量，可能一个表示角度、另一个表示速度。我把动作含义、相机位置和时间戳纳入离线检查，识别出全部 15 个模拟错配，3 个匹配样例均通过。<br>Identical tensor shapes can hide a position–velocity mismatch. I checked action semantics, camera placement and timing offline. All 15 synthetic mismatches were caught and all three valid cases passed. |
| [AutoGlass](https://github.com/chenwudao/AutoGlass) | 三维手势示教需要知道佩戴者看向多远。我设计了用眯眼程度估计目标距离的算法，项目产出一项发明专利。公开原型用模拟数据展示眼部特征如何影响回归预测，实际测距精度仍需单独验证。<br>Mixed-reality gesture instruction needs an estimate of how far away the wearer is looking. I designed an estimator based on squinting. The project led to an invention patent. The public prototype shows how simulated eye features influence regression predictions. Field accuracy requires separate validation. |
| [DoubleROI-OpenMV](https://github.com/chenwudao/DoubleROI-OpenMV) | 小车识别通道时，检测框容易抖动。我用大框限定搜索范围，再用小框定位通道。仓库提供双层 ROI 设计笔记和 STM32 控制固件。<br>To stabilize passage detection, I used a wide search region and a smaller window to locate the passage. The repository pairs the nested ROI design notes with STM32 firmware. |

## 工程项目 · Software

| 项目 · Project | 问题、方法与结果 · Approach and results |
| --- | --- |
| [Weave](https://github.com/chenwudao/Weave) | 实验结束后，怎样查清一条结论用了哪份数据？我在 Weave 中把研究假设、Bot 任务和逐样本结果关联起来。内置示例可以直接核对七天预测误差，发现用昨天的需求量预测，比用前三天均值更准。<br>Which data supports an experimental claim? I built Weave to connect hypotheses, delegated tasks and individual predictions. In the built-in demo, tracing seven days of errors shows why yesterday’s demand beat the three-day average. |
| [ImageNexus](https://github.com/chenwudao/ImageNexus) | 处理大图时，一个进程崩溃就得整张重算吗？我们把图像分块并行处理，逐块保存结果。进程退出后，系统只重派缺失图块，还能回放每次重试并逐像素核对成品。<br>A failed worker can waste minutes of image processing. We split images into tiles and saved each completed tile independently. The system retries only missing tiles, replays each attempt and checks the final image pixel by pixel. |
| [NEFT](https://github.com/chenwudao/NEFT-System) | 订单不同，调度策略很难公平比较。我让各策略回放同一批配送任务，记录时效和得分。现有 52 次仿真可对比 13 种策略在两种车队规模下的表现。<br>Different orders can skew dispatch comparisons. I built workload replay so policies face the same deliveries. The 52 recorded runs compare 13 strategies across two fleet sizes. |
| [Battery Digital Twin](https://github.com/chenwudao/Battery-Digital-Twin) | 只看电压、电流和表面温度，还能跑多久？我用等效电路和卡尔曼滤波估计电池状态。在两小时仿真中，续航预测的平均绝对百分比误差为 4.23%。<br>How much runtime remains given voltage, current and surface temperature? I combined a circuit model with Kalman filtering. Runtime predictions had a mean absolute percentage error of 4.23% in a two-hour simulation. |
| [MetaUniverse-GZIC](https://github.com/chenwudao/MetaUniverse-GZIC)<br>[development notes](https://chenwudao.github.io/blog/scut-metauniverse/) | 怎样让人在线走进校园、体验课堂？我们用 Luma AI 重建场景，在 UE 5.2 中接入传送和角色交互。访客可以进入教学楼、参与点名并与虚拟师生对话。<br>To make a campus tour interactive, we connected Luma AI scenes with portals and NPCs in Unreal Engine 5.2. Visitors can enter classrooms, answer roll call and talk to virtual teachers and students. |
| [SmartChatBot](https://github.com/chenwudao/SmartChatBot-SecurityGateway) | 聊天消息里夹着个人信息，哪些内容能发给模型？我们把识别规则接入消息处理流程，用户能预览脱敏结果，管理员能回查放行、脱敏或拦截记录。<br>Which parts of a chat message can reach the model? We integrated personal data checks into message routing. Users can preview masked text, and administrators can review routing decisions. |
| [FTP Server](https://github.com/chenwudao/FTP-Server) | FTP 如何同时处理命令与文件传输？我用 ACE Reactor 分发控制请求，另用被动连接传输数据，实现了目录浏览、上传和下载。<br>FTP uses separate connections for commands and data. I used ACE Reactor to dispatch commands and a passive channel to support directory listings, uploads and downloads. |

[教育、实习与荣誉](https://chenwudao.github.io/#experience) · [Experience and honors](https://chenwudao.github.io/en/#experience)
