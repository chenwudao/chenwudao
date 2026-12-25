# 复旋无人机的视觉感知与飞行控制

**项目联合负责人 · 2025 年 10 月至今**  
**Compound-rotor UAV · Project co-lead · Oct 2025 – present**

如果两架飞行器消耗相同的功率，改变旋翼构型后，能否在同样时间内完成更多工作？这是我们设计新构型时想验证的问题。

我参与复旋构型设计，开发配套的视觉感知与周期控制算法。项目获得国家级创新创业竞赛奖项和广东省大学生创新创业训练计划立项。

## 怎样比较两种构型

单看飞行时间，很容易把电池容量、任务负载或环境差异算成构型带来的收益。我会先把需要比较的量分开。

| 问题 | 需要对齐的条件 | 比较量 |
| --- | --- | --- |
| 同样的功率能做多少工作？ | 平均输入功率、任务定义、观察时长 | 完成的有效作业量 |
| 同样的任务消耗多少能量？ | 路线、载荷、起止条件和完成标准 | 输入功率对时间的积分 |
| 更快是否意味着更好？ | 相同的作业精度要求 | 同时报告用时、完成率和误差 |

## 一个可复算的例子

假设两次测试均持续 120 秒，平均输入功率均为 150 W。它们都消耗 5 Wh。若 A 完成 8 个合格单元、B 完成 10 个，单位能量的作业量分别为 1.6 和 2.0 个/Wh。只有当两个单元遵循同一验收标准，这个比较才有意义。

这些数值是为说明计算方法而构造的示例。项目的飞控源码、结构图和飞行数据未在此公开。

## English overview

I helped design the rotor configuration and developed the vision and periodic control algorithms. Our goal is to improve useful work at a given input power. One way to compare designs is to hold the workload, time window and acceptance criteria fixed, then record energy consumption and completed work together. A faster run can still deliver fewer acceptable results.

The example above uses synthetic values. This page documents my role and an evaluation approach. Flight software, hardware drawings and measured flight logs remain unpublished.

[返回项目列表 · More projects](https://github.com/chenwudao) · [个人主页 · Homepage](https://chenwudao.github.io/#projects)
