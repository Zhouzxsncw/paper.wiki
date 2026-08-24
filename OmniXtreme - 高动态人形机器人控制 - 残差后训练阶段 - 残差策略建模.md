# 残差策略建模

<cite>
**本文引用的文件**
- [OmniXtreme_2087802769954332672.md](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与训练配置](#性能与训练配置)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件聚焦于 OmniXtreme 的“残差策略建模”，系统阐述其设计原理与实现细节：在冻结的预训练流匹配基础策略之上，学习一个轻量级 MLP 残差网络，以修正动作并提升真实执行鲁棒性。文档将解释残差动作计算公式 a = a_flow + a_res 的实现机制、观察空间设计（机器人本体感知、运动命令、当前基础动作）、状态表示差异（残差策略观察“先前修正动作”，而流匹配基础策略条件化“先前流式动作”），以及 PPO 优化过程如何通过累积奖励监督残差策略的学习。同时给出网络架构、参数设置与训练配置的要点。

## 项目结构
本项目为论文解读材料，围绕 OmniXtreme 的两阶段训练框架展开：第一阶段基于流匹配的生成式预训练构建统一的基础策略；第二阶段采用残差强化学习进行执行层面的微调，以对齐真实执行约束。本文档仅针对第二阶段“残差策略建模”进行深入说明。

```mermaid
graph TB
A["观测输入<br/>本体感知/运动命令/历史"] --> B["流匹配基础策略(冻结)<br/>输出 a_flow"]
B --> C["残差策略(MLP)<br/>输出 a_res"]
C --> D["最终动作 a = a_flow + a_res"]
D --> E["环境交互/奖励计算"]
E --> F["PPO 更新残差策略"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

章节来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

## 核心组件
- 冻结的流匹配基础策略：提供稳定的基线动作 a_flow，避免在残差阶段重新学习跟踪行为。
- 轻量级残差策略：MLP 结构，输出修正动作 a_res，与 a_flow 相加得到最终动作 a。
- 观察空间设计：包含机器人本体感知、运动命令、当前基础动作 a_flow；残差策略在 proprioception 中观察“先前修正动作”，而基础策略条件化“先前流式动作”。
- PPO 优化：使用累积奖励对残差策略进行监督，结合执行相关的惩罚项（如功率安全正则）提升真实执行稳定性。

章节来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

## 架构总览
残差策略建模的整体流程如下：
- 输入：观测 o（本体感知 p、运动命令 c、历史 h），其中残差策略额外接收当前基础动作 a_flow 与“先前修正动作”。
- 基础策略：冻结的流匹配模型输出 a_flow。
- 残差策略：MLP 输出 a_res。
- 合成动作：a = a_flow + a_res。
- 训练：PPO 通过累积奖励优化残差策略，同时引入执行相关的安全与约束惩罚。

```mermaid
sequenceDiagram
participant Env as "环境"
participant Base as "流匹配基础策略(冻结)"
participant Res as "残差策略(MLP)"
participant PPO as "PPO 优化器"
Env->>Res : 观测 o (含 p, c, h, a_flow, 先前修正动作)
Base-->>Res : a_flow
Res->>Res : 前向推理得到 a_res
Res-->>Env : a = a_flow + a_res
Env-->>PPO : 奖励 r, 终止信号
PPO->>Res : 梯度更新(累积奖励+惩罚)
```

图表来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

## 详细组件分析

### 残差动作计算与数据流
- 公式：a = a_flow + a_res
- 作用：在保持基础策略跟踪能力的前提下，由残差策略对动作进行微调，以适配真实执行约束与扰动。
- 数据流：基础策略输出 a_flow → 残差策略输出 a_res → 合成动作 a → 环境交互 → 奖励反馈 → PPO 更新。

```mermaid
flowchart TD
Start(["开始"]) --> GetFlow["获取 a_flow"]
GetFlow --> Observe["构造残差观测<br/>p, c, h, a_flow, 先前修正动作"]
Observe --> ResForward["残差策略前向推理"]
ResForward --> GetRes["得到 a_res"]
GetRes --> SumAction["a = a_flow + a_res"]
SumAction --> StepEnv["与环境交互"]
StepEnv --> Reward["收集奖励与终止信号"]
Reward --> Update["PPO 更新残差策略"]
Update --> End(["结束"])
```

图表来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

章节来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

### 观察空间设计与状态表示差异
- 残差策略观察：
  - 机器人本体感知 p（关节位置、速度、基座角速度等）
  - 运动命令 c（躯干 6D 方向差、目标关节位置与速度）
  - 历史 h（过去本体状态序列）
  - 当前基础动作 a_flow
  - 先前修正动作（残差策略特有的时序信息）
- 基础策略条件化：
  - 基础策略条件化为“先前流式动作”，而非“先前修正动作”
- 目的：使残差策略专注于“修正”而非“重学跟踪”，提高学习与部署稳定性。

章节来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)

### 残差策略网络架构
- 结构：MLP，隐藏层维度 [1024, 512, 256, 128, 64]
- 角色：轻量级修正网络，快速响应环境与执行约束变化
- 不对称 Actor-Critic：
  - Actor：仅使用可观测输入（本体感知、命令、历史、a_flow、先前修正动作），注入均匀噪声增强鲁棒性
  - Critic：使用特权信息（无噪状态、全局位姿、基座线速度、精确躯干位置等），用于稳定价值估计

```mermaid
classDiagram
class ResidualActor {
+输入 : 本体感知/命令/历史/a_flow/先前修正动作
+隐藏层 : [1024, 512, 256, 128, 64]
+输出 : a_res
}
class ResidualCritic {
+输入 : 特权状态(无噪本体/全局位姿/基座速度/躯干位置)
+隐藏层 : 同 Actor 或更大
+输出 : 价值函数 V(s)
}
ResidualActor --> ResidualCritic : "共享训练上下文"
```

图表来源
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

章节来源
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

### PPO 优化过程与奖励设计
- 优化目标：通过累积奖励监督残差策略，使其在真实执行约束下产生更稳健的修正动作
- 奖励项（示例）：
  - 跟踪相关：躯干位置/方向误差、相对位姿误差、速度与角速度误差
  - 平滑与限制：动作变化率、关节限位、非期望接触
  - 功率安全正则：抑制过大的负机械功率（制动负载），防止过流/热应力
- 训练环境：
  - 激进的域随机化（初始姿态、力扰动、角速度、地形表面/台阶、终止阈值放宽）
  - 执行相关建模：扭矩-速度包络、非线性摩擦、功率安全惩罚

```mermaid
flowchart TD
RStart(["开始"]) --> Collect["收集轨迹与奖励"]
Collect --> ComputeAdv["计算优势函数与GAE"]
ComputeAdv --> ClipLoss["PPO 裁剪损失"]
ClipLoss --> PowerPenalty["功率安全惩罚(可选)"]
PowerPenalty --> UpdateParams["更新残差策略参数"]
UpdateParams --> REnd(["结束"])
```

图表来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

章节来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

### 执行约束与安全机制
- 扭矩-速度包络：根据瞬时扭矩与角速度方向动态限制最大可用扭矩，确保仿真中的指令在真实执行器能力范围内
- 非线性摩擦：在扭矩裁剪后加入摩擦项，模拟静摩擦到动摩擦的过渡与粘性耗散
- 功率安全正则：对膝关节等大制动负载关节施加负功率惩罚，降低过流与热风险

章节来源
- [OmniXtreme_2087802769954332672.md:159-214](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L159-L214)
- [OmniXtreme_2087802769954332672.md:972-986](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L972-L986)

## 依赖关系分析
- 残差策略依赖冻结的基础策略输出 a_flow，形成“基线+修正”的耦合关系
- 观察空间依赖历史与命令，保证时序一致性与任务导向
- 训练依赖 PPO 与奖励设计，尤其是执行相关惩罚项，确保真实执行稳定性
- 部署依赖 TensorRT 加速与 ONNX 图，保证低延迟闭环控制

```mermaid
graph LR
Base["流匹配基础策略(冻结)"] --> Res["残差策略(MLP)"]
Obs["观测(o)"] --> Res
Reward["奖励(含功率安全)"] --> PPO["PPO 优化"]
PPO --> Res
Res --> Action["a = a_flow + a_res"]
Action --> Env["环境/硬件"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

章节来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)

## 性能与训练配置
- 残差策略网络：MLP，隐藏层 [1024, 512, 256, 128, 64]
- 观察空间：本体感知、运动命令、历史、当前基础动作、先前修正动作；Actor 注入均匀噪声，Critic 使用特权信息
- 奖励项：跟踪误差、动作平滑、关节限位、非期望接触、功率安全正则（权重与表达式见参考）
- 域随机化：激进模式（初始姿态、扰动、角速度、地形、终止阈值放宽）
- 执行约束：扭矩-速度包络、非线性摩擦、功率安全惩罚
- 部署：ONNX + TensorRT，端到端推理延迟约 10ms，控制频率 50Hz

章节来源
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)
- [OmniXtreme_2087802769954332672.md:154-157](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L154-L157)
- [OmniXtreme_2087802769954332672.md:837-846](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L837-L846)
- [OmniXtreme_2087802769954332672.md:988-994](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L988-L994)

## 故障排查指南
- 高动态落地失败：可能因瞬时制动负载触发硬件保护（过流、功率限制、欠压）。检查功率安全正则是否启用，确认扭矩-速度包络与摩擦建模是否合理
- 跟踪精度下降：检查残差策略观察是否包含“先前修正动作”，基础策略是否仍条件化“先前流式动作”
- 部署延迟过高：确认 ONNX + TensorRT 加速路径正确，ODE 积分步数与推理开销平衡
- 训练不稳定：调整 PPO 超参（裁剪、熵系数、GAE λ），检查奖励权重与终止阈值

章节来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)
- [OmniXtreme_2087802769954332672.md:988-994](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L988-L994)

## 结论
残差策略建模通过“冻结基础策略 + 轻量修正网络”的设计，在不破坏流匹配基础策略的跟踪能力的同时，显著提升了真实执行的鲁棒性与安全性。结合激进的域随机化、执行约束建模与功率安全正则，残差策略能够在高动态、强接触切换的运动中保持稳定执行。该方案有效弥合了仿真与真实之间的差距，为大规模多运动的高保真跟踪提供了可扩展的训练范式。

## 附录
- 流匹配基础策略（预训练）：DAgger 蒸馏专家行为，生成统一基础策略，避免多运动 RL 的梯度干扰
- 残差策略训练：MLP 架构、不对称 Actor-Critic、奖励项与惩罚项、域随机化与执行约束
- 部署优化：ONNX + TensorRT，端到端低延迟闭环控制

章节来源
- [OmniXtreme_2087802769954332672.md:125-145](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L125-L145)
- [OmniXtreme_2087802769954332672.md:822-827](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L822-L827)
- [OmniXtreme_2087802769954332672.md:828-835](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L835)
- [OmniXtreme_2087802769954332672.md:988-994](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L988-L994)