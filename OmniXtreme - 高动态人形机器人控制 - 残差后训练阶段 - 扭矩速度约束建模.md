# 扭矩速度约束建模

<cite>
**本文引用的文件**
- [OmniXtreme_2087802769954332672.md](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md)
- [beyondmimic_2089973493758451712.md](https://github.com/Zhouzxsncw/paper/blob/main/beyondmimic_2089973493758451712.md)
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
本文件聚焦于OmniXtreme框架中的“扭矩-速度约束建模”，系统阐述反电动势与物理功率限制对电机性能的影响，解释传统扭矩裁剪技术的不足，并给出动态推导的扭矩包线机制：方向相关的最大扭矩 τ_max,0 计算，以及基于关节速度大小的单调递减函数 τ_clipped(v)。同时，详细说明非线性摩擦建模（平滑库仑分量与粘性项）及其参数 μ_s、v_act、μ_d 的物理意义与调优方法。最后，结合不同运动场景下的约束效果与仿真/实机对比结果进行分析。

## 项目结构
本主题涉及的实现细节主要来源于OmniXtreme论文文档中的执行器感知后训练阶段与附录中的执行器建模部分，包括扭矩-速度包线、非线性摩擦、功率安全正则化、PD控制映射与参数表等。

```mermaid
graph TB
A["策略输出<br/>动作a"] --> B["PD控制律<br/>q_tar = q^0 + α⊙a"]
B --> C["预剪截扭矩<br/>τ_pre = k_p(q_tar - q) - k_d·q̇"]
C --> D["扭矩-速度包线<br/>τ_max,0 → τ_clipped(v)"]
D --> E["非线性摩擦<br/>τ_applied = τ_clipped - (μ_s·tanh(v/v_act) + μ_d·v)"]
E --> F["关节实际施加扭矩"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:192-212](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L192-L212)
- [OmniXtreme_2087802769954332672.md:858-892](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L858-L892)

章节来源
- [OmniXtreme_2087802769954332672.md:147-214](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L214)
- [OmniXtreme_2087802769954332672.md:848-892](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L848-L892)

## 核心组件
- 扭矩-速度包线：根据瞬时扭矩与角速度的方向一致性，选择方向相关的最大扭矩 τ_max,0；随后按关节速度大小构造单调递减的允许扭矩 τ_clipped(v)，确保仿真中不会请求超出真实执行器能力的扭矩。
- 非线性摩擦：在扭矩剪截之后，减去一个包含平滑库仑分量和粘性项的摩擦力矩，以模拟静摩擦到动摩擦的过渡与速度相关耗散。
- 功率安全正则化：在高动态运动中抑制过大的负机械功率（制动负载），避免触发过流或热应力保护。
- PD控制映射：将策略输出的动作转换为目标位置，再通过PD控制律得到预剪截扭矩，作为后续执行器约束的输入。

章节来源
- [OmniXtreme_2087802769954332672.md:192-212](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L192-L212)
- [OmniXtreme_2087802769954332672.md:858-892](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L858-L892)

## 架构总览
下图展示了从策略输出到最终施加扭矩的完整链路，突出执行器约束与非线性摩擦的作用点。

```mermaid
sequenceDiagram
participant Policy as "策略(Flow Matching)"
participant PD as "PD控制器"
participant Env as "执行器模型"
participant Friction as "非线性摩擦"
participant Joint as "关节"
Policy->>PD : 动作 a
PD->>PD : 计算目标位置 q_tar = q^0 + α⊙a
PD->>Env : 计算预剪截扭矩 τ_pre = k_p(q_tar - q) - k_d·q̇
Env->>Env : 计算方向相关 τ_max,0
Env->>Env : 计算 τ_clipped(v)
Env->>Friction : 减去摩擦项
Friction-->>Joint : 施加 τ_applied
```

图表来源
- [OmniXtreme_2087802769954332672.md:192-212](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L192-L212)
- [OmniXtreme_2087802769954332672.md:858-892](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L858-L892)

## 详细组件分析

### 扭矩-速度包线的动态推导
- 方向相关的最大扭矩 τ_max,0：根据瞬时扭矩与角速度的方向一致性选择两个不同的上限值，分别对应驱动与制动工况，体现反电动势与功率限制带来的不对称能力边界。
- 单调递减的允许扭矩 τ_clipped(v)：以关节速度大小为自变量，在低速区保持最大允许扭矩，在中速区线性衰减，在高速区归零，从而保证高动态下不超出现实执行器的能力包线。

```mermaid
flowchart TD
Start(["进入每步"]) --> CheckDir["判断 v·τ_in 的方向"]
CheckDir --> |>0| TauY1["取 τ_max,0 = τ_y1"]
CheckDir --> |≤0| TauY2["取 τ_max,0 = τ_y2"]
TauY1 --> Clip["按 |v| 计算 τ_clipped(v)"]
TauY2 --> Clip
Clip --> End(["输出允许扭矩"])
```

图表来源
- [OmniXtreme_2087802769954332672.md:192-204](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L192-L204)

章节来源
- [OmniXtreme_2087802769954332672.md:192-204](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L192-L204)

### 非线性摩擦建模
- 平滑库仑分量：使用 tanh(v/v_act) 近似静摩擦到动摩擦的过渡，避免阶跃不连续，提升数值稳定性与可学习性。
- 粘性项：μ_d·v 表示速度相关耗散，提供额外阻尼，有助于抑制高频振荡与能量发散。
- 参数含义与调优建议：
  - μ_s：表征静/动摩擦强度，影响低速区域的阻力大小。可通过低速回拉/推动实验拟合。
  - v_act：平滑开关速度尺度，决定从静摩擦到动摩擦的过渡宽度。通常设为较小值以贴近真实摩擦曲线。
  - μ_d：粘性阻尼系数，主导高速区域耗散。可通过高速段扭矩-速度曲线拟合。
  - 调优流程建议：先标定低速段获得 μ_s 与 v_act，再依据高速段斜率估计 μ_d；在不同负载与温度条件下微调以获得鲁棒性。

```mermaid
flowchart TD
S(["输入 v"]) --> Coulomb["μ_s·tanh(v/v_act)"]
S --> Viscous["μ_d·v"]
Coulomb --> Sum["摩擦项 = Coulomb + Viscous"]
Viscous --> Sum
Sum --> Apply["τ_applied = τ_clipped - 摩擦项"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:206-212](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L206-L212)

章节来源
- [OmniXtreme_2087802769954332672.md:206-212](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L206-L212)

### 功率安全正则化（与扭矩-速度约束协同）
- 动机：高动态运动易产生瞬时大制动负载，导致过流或热应力保护。通过惩罚超过死区的负机械功率，降低风险。
- 作用范围：实践中常针对特定关节（如膝关节）应用，因其冲击与恢复阶段更易承受高制动负载。
- 与包线关系：包线防止不可达扭矩，功率正则进一步抑制危险的能量回流模式，二者互补。

章节来源
- [OmniXtreme_2087802769954332672.md:184-190](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L184-L190)
- [OmniXtreme_2087802769954332672.md:972-986](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L972-L986)

### PD控制与动作映射
- 动作到目标位置：q_tar = q^0 + α⊙a，其中 α 由最大允许扭矩与PD刚度比例确定。
- 预剪截扭矩：τ_pre = k_p(q_tar - q) - k_d·q̇，随后进入执行器约束与摩擦处理。
- 参数设置：自然频率与阻尼比用于计算 k_p、k_d；动作缩放因子参考既有工作并适配具体硬件。

章节来源
- [OmniXtreme_2087802769954332672.md:858-892](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L858-L892)
- [beyondmimic_2089973493758451712.md:938-942](https://github.com/Zhouzxsncw/paper/blob/main/beyondmimic_2089973493758451712.md#L938-L942)

## 依赖关系分析
- 策略层：Flow Matching 基础策略输出动作 a。
- 控制层：PD控制器将动作映射为期望位置，并生成预剪截扭矩。
- 执行器层：扭矩-速度包线根据瞬时状态动态限制扭矩；非线性摩擦进一步修正。
- 安全层：功率安全正则化在训练中引导策略避免危险工况。

```mermaid
graph LR
P["策略(Flow Matching)"] --> C["PD控制"]
C --> T["扭矩-速度包线"]
T --> F["非线性摩擦"]
F --> J["关节"]
R["功率安全正则"] -.-> C
```

图表来源
- [OmniXtreme_2087802769954332672.md:192-212](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L192-L212)
- [OmniXtreme_2087802769954332672.md:858-892](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L858-L892)

## 性能考量
- 包线设计使高动态运动不再请求不可达扭矩，显著缩小仿真-实机差距。
- 非线性摩擦提升了低速启动与高速运行的稳定性，减少抖动与能量发散。
- 功率安全正则有效降低过流/热保护触发概率，提高任务成功率。
- 参数敏感性：μ_s、v_act、μ_d 的变化会改变低速阻力与高速阻尼，需结合实际负载与温度进行校准。

[本节为一般性讨论，无需特定文件引用]

## 故障排查指南
- 现象：落地冲击时频繁触发过流或功率保护。
  - 检查是否启用了功率安全正则，并确认死区阈值与归一化常数合理。
  - 核查扭矩-速度包线参数是否与当前电机型号匹配。
- 现象：低速抖动或粘滑。
  - 调整 μ_s 与 v_act，使静/动摩擦过渡更平滑。
- 现象：高速阶段跟踪误差增大。
  - 增加 μ_d 以提升粘性阻尼；复核包线高速区衰减斜率。
- 现象：不同负载下表现不一致。
  - 重新标定摩擦参数，考虑温度漂移与磨损影响。

章节来源
- [OmniXtreme_2087802769954332672.md:184-190](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L184-L190)
- [OmniXtreme_2087802769954332672.md:996-1001](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L996-L1001)

## 结论
OmniXtreme在执行器感知后训练阶段引入了真实的扭矩-速度包线与非线性摩擦模型，弥补了传统简单扭矩裁剪忽略反电动势与功率限制的缺陷。通过方向相关的 τ_max,0 与速度单调递减的 τ_clipped(v)，并结合平滑库仑与粘性摩擦，系统在仿真与实机上均展现出更强的鲁棒性与可执行性。配合功率安全正则，进一步降低了高动态运动中的硬件保护触发风险。

[本节为总结性内容，无需特定文件引用]

## 附录

### 执行器建模参数表（节选）
- 不同电机型号的 τ_y1、τ_y2、v_x1、v_x2、μ_s、v_act、μ_d 与惯量 I 已在论文附录中汇总，可用于复现与调参。

章节来源
- [OmniXtreme_2087802769954332672.md:848-856](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L848-L856)

### 不同运动场景下的约束效果与仿真对比
- 翻腾类高冲击动作：扭矩-速度包线防止瞬时不可达扭矩，功率安全正则抑制过大制动负载，显著提升成功率。
- 接触密集技能（如街舞、体操）：包线+域随机化增强对时序扰动与接触切换的鲁棒性。
- 高速缓冲着陆：功率安全正则尤为关键，避免瞬态能量吸收导致的保护触发。

章节来源
- [OmniXtreme_2087802769954332672.md:287-309](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L287-L309)