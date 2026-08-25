# 保守随机化与噪声策略

<cite>
**本文引用的文件**
- [OmniXtreme_2087802769954332672.md](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md)
- [beyondmimic_2089973493758451712.md](https://github.com/Zhouzxsncw/paper/blob/main/notes/beyondmimic.md)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本技术文档聚焦于OmniXtreme在教师训练与预训练阶段采用的“保守随机化与噪声策略”，系统阐述中等噪声水平与域随机化配置如何平衡运动表现力与物理稳定性，避免过度随机化导致的性能崩溃。我们将详细说明关节位置/速度噪声、角速度扰动、躯干旋转噪声等关键参数设置，解释终止阈值的设定原则及其对仿真-真实迁移的影响，并提供配置表、参数敏感性分析与调试建议。通过“安全网”比喻说明：保守随机化在保证稳定性的同时提供足够的探索能力，使策略既能学习高动态动作，又能在真实硬件上稳健执行。

## 项目结构
本仓库包含OmniXtreme论文解读及相关背景材料，其中关于保守随机化与噪声策略的核心内容集中在OmniXtreme主文档中，辅以BeyondMimic的域随机化实践作为对比与参考。

```mermaid
graph TB
A["OmniXtreme 主文档"] --> B["教师训练与预训练阶段<br/>中等噪声与域随机化"]
A --> C["后训练阶段<br/>激进的域随机化与终止阈值放宽"]
D["BeyondMimic 文档"] --> E["域随机化最佳实践<br/>摩擦/恢复系数/质心偏移/速度扰动"]
B --> F["终止阈值与安全网设计"]
C --> G["仿真-真实迁移影响"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:145-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L145-L162)
- [beyondmimic_2089973493758451712.md:183-186](https://github.com/Zhouzxsncw/paper/blob/main/notes/beyondmimic.md#L183-L186)

章节来源
- [OmniXtreme_2087802769954332672.md:145-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L145-L162)
- [beyondmimic_2089973493758451712.md:183-186](https://github.com/Zhouzxsncw/paper/blob/main/notes/beyondmimic.md#L183-L186)

## 核心组件
- 保守随机化与噪声（教师训练与预训练）：采用中等噪声水平与紧凑的域随机化集合，确保在高动态动作下保持物理稳定性并避免性能崩溃。
- 激进域随机化与终止阈值放宽（后训练）：在后训练阶段扩大随机化范围并放宽终止阈值，以允许策略探索并修正大偏差但可恢复的状态。
- 执行器感知建模：包括扭矩-速度包络、功率安全正则化与非线性摩擦建模，缩小仿真-真实差距。
- 终止阈值设计：定义躯干位置/姿态误差与末端执行器Z误差的安全边界，构成“安全网”。

章节来源
- [OmniXtreme_2087802769954332672.md:145-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L145-L162)
- [OmniXtreme_2087802769954332672.md:159-214](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L159-L214)
- [OmniXtreme_2087802769954332672.md:806-809](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L806-L809)

## 架构总览
下图展示了从教师训练到预训练再到后训练的完整流程，以及保守随机化与噪声在各阶段的作用点。

```mermaid
sequenceDiagram
participant T as "教师策略"
participant P as "流匹配基策略"
participant R as "残差策略"
participant S as "仿真环境"
participant N as "噪声/域随机化"
Note over T,P : 教师训练与预训练阶段
T->>S : 生成专家轨迹
S-->>P : 观测+命令
P->>N : 注入中等噪声与域随机化
N-->>P : 带扰动的状态
P->>T : 蒸馏/对齐专家动作
Note over R,S : 后训练阶段
R->>S : 基于冻结基策略的残差校正
S-->>R : 观测+基策略输出
R->>N : 激进的域随机化与放宽的终止阈值
N-->>R : 大偏差但可恢复的状态
R-->>S : 最终控制指令
```

图表来源
- [OmniXtreme_2087802769954332672.md:145-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L145-L162)
- [OmniXtreme_2087802769954332672.md:159-214](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L159-L214)

## 详细组件分析

### 保守随机化与噪声（教师训练与预训练）
- 目标：在保持高表达力的同时确保物理稳定性，防止过度随机化导致的学习瓶颈与性能崩溃。
- 关键配置（中等噪声与域随机化）：
  - 关节位置噪声：±0.01 rad
  - 关节速度噪声：±0.5 rad/s
  - 角速度噪声：±0.2 rad/s
  - 躯干6D旋转噪声：±0.05 rad
  - 基座质心偏移：x: ±0.025 m, y,z: ±0.05 m
  - 静/动摩擦：[0.3, 1.6]/[0.3, 1.2]
  - 动作延迟：[0, 15] ms
  - 恢复系数：None（此阶段不引入）
  - 默认校准误差：±0.01 rad
  - 初始位姿/线速度/角速度扰动：见下表
  - 推搡频率与幅度：1.0-3.0 s间隔；线速度xy: ±0.5, z: ±0.2 m/s；角速度RP: ±0.52, Y: ±0.78 rad/s
  - 地形表面/台阶：None（此阶段不引入）

- 设计原则：
  - 使用紧凑且通用的随机化项（摩擦、恢复系数、默认关节位置、躯干质心），避免过度随机化导致行为过于保守或训练困难。
  - 通过适度噪声提升鲁棒性，同时保留动作的自然性与流畅性。

章节来源
- [OmniXtreme_2087802769954332672.md:154-157](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L154-L157)
- [beyondmimic_2089973493758451712.md:183-186](https://github.com/Zhouzxsncw/paper/blob/main/notes/beyondmimic.md#L183-L186)

### 激进域随机化与终止阈值放宽（后训练）
- 目标：增强策略对大扰动与大偏差状态的恢复能力，促进仿真-真实迁移。
- 关键变化：
  - 随机化范围较基础值提升最多约50%（初始位姿、力扰动、角速度等）。
  - 地形随机化：加入表面噪声与垂直台阶。
  - 终止阈值放宽至基础值的1.5倍（例如姿态误差从0.8 rad放宽至1.2 rad），允许策略探索并纠正大偏差但可恢复的状态。

章节来源
- [OmniXtreme_2087802769954332672.md:159-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L159-L162)

### 执行器感知建模（后训练）
- 扭矩-速度包络：根据瞬时扭矩与角速度方向动态推导最大可用扭矩，并按关节速度大小单调递减限制，确保仿真中的扭矩命令在真实执行器可达范围内。
- 非线性摩擦：在扭矩裁剪后施加平滑库仑摩擦与粘性阻尼，模拟内部损耗与速度相关耗散。
- 功率安全正则化：对负机械功率（制动负载）进行惩罚，抑制可能导致过流保护或热应力的再生制动事件，尤其针对膝关节等高冲击场景。

章节来源
- [OmniXtreme_2087802769954332672.md:192-214](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L192-L214)

### 终止阈值与安全网设计
- 基础阈值（教师训练/预训练）：
  - 躯干位置Z误差：0.25 m
  - 躯干姿态误差：0.8 rad
  - 末端执行器Z误差：0.25 m
- 放宽阈值（后训练）：
  - 躯干位置Z误差：0.375 m
  - 躯干姿态误差：1.2 rad
  - 末端执行器Z误差：0.375 m
- “安全网”比喻：
  - 基础阈值构成第一道安全网，保证基本稳定性与可恢复性。
  - 放宽阈值构成第二道安全网，允许策略在大偏差状态下继续探索与修正，避免过早终止导致的学习受限。
  - 两层安全网协同工作，既保障稳定，又提供足够探索空间。

章节来源
- [OmniXtreme_2087802769954332672.md:154-157](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L154-L157)
- [OmniXtreme_2087802769954332672.md:806-809](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L806-L809)

### 配置表汇总
以下为保守随机化与噪声在不同阶段的配置对比（节选关键项）：

- 噪声与域随机化
  - 关节位置：±0.01 rad（两阶段一致）
  - 关节速度：±0.5 rad/s（两阶段一致）
  - 角速度：±0.2 rad/s（两阶段一致）
  - 躯干6D旋转：±0.05 rad（两阶段一致）
  - 基座质心偏移：x: ±0.025 m, y,z: ±0.05 m（两阶段一致）
  - 静/动摩擦：[0.3, 1.6]/[0.3, 1.2]（两阶段一致）
  - 动作延迟：[0, 15] ms（教师/预训练）；[5, 10] ms（后训练）
  - 恢复系数：None（教师/预训练）；[0.0, 0.5]（后训练）
  - 默认校准误差：±0.01 rad（两阶段一致）
  - 初始位姿：±0.1 rad（教师/预训练）；±0.15 rad（后训练）
  - 初始线速度：xy: ±0.5, z: ±0.2 m/s（教师/预训练）；xy: ±0.75, z: ±0.3 m/s（后训练）
  - 初始角速度：RP: ±0.52, Y: ±0.78 rad/s（教师/预训练）；RP: ±0.78, Y: ±1.17 rad/s（后训练）
  - 推搡频率：1.0-3.0 s（两阶段一致）
  - 推搡线速度：xy: ±0.5, z: ±0.2 m/s（两阶段一致）
  - 推搡角速度：RP: ±0.52, Y: ±0.78 rad/s（两阶段一致）
  - 地形表面/台阶：None（教师/预训练）；[0, 0.01]/0.01 m（后训练）

- 终止阈值
  - 躯干位置Z/姿态误差：0.25 m / 0.8 rad（教师/预训练）；0.375 m / 1.2 rad（后训练）
  - 末端执行器Z误差：0.25 m（教师/预训练）；0.375 m（后训练）

章节来源
- [OmniXtreme_2087802769954332672.md:154-157](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L154-L157)

### 参数敏感性分析与调试建议
- 关节位置/速度噪声
  - 敏感性：过高会导致动作抖动与跟踪精度下降；过低则难以覆盖传感器噪声与标定误差。
  - 建议：以±0.01 rad与±0.5 rad/s为起点，逐步增加并观察MPJPE与成功率的变化；若出现不稳定，优先降低速度噪声。
- 角速度与躯干旋转噪声
  - 敏感性：直接影响姿态稳定性与接触切换时机；过大易引发过早终止。
  - 建议：以±0.2 rad/s与±0.05 rad为基准，结合终止阈值放宽进行联合调参；关注躯干姿态误差曲线。
- 质心偏移与摩擦/恢复系数
  - 敏感性：质心偏移改变动力学响应；摩擦与恢复系数影响接触稳定性。
  - 建议：先固定质心偏移，再调节摩擦范围；恢复系数仅在需要时启用（后训练）。
- 动作延迟
  - 敏感性：延迟过大会导致相位失配与控制滞后。
  - 建议：后训练阶段将延迟范围收紧至[5, 10] ms，评估高频动作的稳定性。
- 终止阈值
  - 敏感性：阈值过严会限制探索；过宽可能掩盖不稳定模式。
  - 建议：教师/预训练使用基础阈值；后训练放宽至1.5倍，并结合失败案例回溯调整。

章节来源
- [OmniXtreme_2087802769954332672.md:154-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L154-L162)
- [OmniXtreme_2087802769954332672.md:806-809](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L806-L809)

### 仿真-真实迁移影响
- 保守随机化在教师训练与预训练阶段提供基础鲁棒性，确保策略能捕捉底层物理动态，具备部署所需的预测确定性。
- 后训练的激进随机化与执行器感知建模进一步缩小仿真-真实差距，提升高动态动作的真实执行成功率。
- 终止阈值放宽有助于策略学习大偏差恢复，减少过早终止带来的学习偏差。

章节来源
- [OmniXtreme_2087802769954332672.md:145-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L145-L162)
- [OmniXtreme_2087802769954332672.md:159-214](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L159-L214)

## 依赖关系分析
- 教师策略与流匹配基策略：通过DAgger蒸馏对齐专家动作，依赖中等噪声与域随机化以提升鲁棒性。
- 残差策略与仿真环境：依赖激进随机化与放宽的终止阈值，以探索并修正大偏差状态。
- 执行器感知建模：与仿真环境耦合，确保扭矩命令在真实执行器可达范围内，并抑制不安全制动。

```mermaid
graph LR
T["教师策略"] --> FM["流匹配基策略"]
FM --> RS["残差策略"]
FM --> ENV["仿真环境"]
RS --> ENV
ENV --> DR["域随机化/噪声"]
ENV --> ACT["执行器感知建模"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:145-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L145-L162)
- [OmniXtreme_2087802769954332672.md:159-214](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L159-L214)

章节来源
- [OmniXtreme_2087802769954332672.md:145-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L145-L162)
- [OmniXtreme_2087802769954332672.md:159-214](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L159-L214)

## 性能考量
- 保守随机化避免过度随机化导致的性能崩溃，维持高动态动作的跟踪精度与稳定性。
- 后训练的激进随机化与执行器感知建模提升真实执行成功率，尤其在接触丰富与高冲击场景中。
- 终止阈值放宽有助于策略学习恢复能力，减少学习受限与过早终止。

## 故障排查指南
- 症状：策略在预训练阶段频繁触发终止
  - 检查终止阈值是否过严；必要时逐步放宽并观察成功率变化。
  - 核查关节速度噪声与角速度噪声是否过大。
- 症状：真实执行中出现过流保护或热应力
  - 启用功率安全正则化，重点针对膝关节等高冲击场景。
  - 检查扭矩-速度包络是否正确约束命令。
- 症状：高动态动作不稳定
  - 在后训练阶段启用恢复系数与地形随机化，逐步扩大随机化范围。
  - 调整动作延迟范围，确保高频动作的相位一致性。

章节来源
- [OmniXtreme_2087802769954332672.md:154-162](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L154-L162)
- [OmniXtreme_2087802769954332672.md:192-214](https://github.com/Zhouzxsncw/paper/blob/main/notes/OmniXtreme.md#L192-L214)

## 结论
OmniXtreme通过保守随机化与噪声策略在教师训练与预训练阶段建立稳定的学习基础，并在后训练阶段通过激进随机化与执行器感知建模进一步提升真实执行能力。终止阈值的分层设计构成“安全网”，在保证稳定性的同时提供足够的探索空间，有效平衡了运动表现力与物理稳定性，成功应对高动态人形机器人控制的挑战。

## 附录
- BeyondMimic域随机化实践：强调紧凑随机化集合（摩擦、恢复系数、默认关节位置、躯干质心）与周期性速度扰动，适用于多技能泛化与零样本迁移。
- 执行器建模细节：臂惯量、刚度与阻尼设置对动态响应与稳定性有显著影响，需准确建模以避免数值不稳定与物理失真。

章节来源
- [beyondmimic_2089973493758451712.md:183-186](https://github.com/Zhouzxsncw/paper/blob/main/notes/beyondmimic.md#L183-L186)
- [beyondmimic_2089973493758451712.md:291-300](https://github.com/Zhouzxsncw/paper/blob/main/notes/beyondmimic.md#L291-L300)
- [beyondmimic_2089973493758451712.md:918-940](https://github.com/Zhouzxsncw/paper/blob/main/notes/beyondmimic.md#L918-L940)