# 残差后训练阶段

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
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本章节聚焦于OmniXtreme的“残差后训练阶段”，解释其如何通过“微调师”式的残差策略在不重新学习基础动作的前提下，将预训练的流匹配基策略适配到真实硬件约束。重点涵盖：
- 残差动作修正模型的设计与训练目标
- 三类关键约束建模：功率安全正则化、扭矩-速度约束、非线性摩擦
- 激进的域随机化策略（初始姿态噪声、力扰动、地形变化等）
- 具体约束公式、参数设置与消融实验结果

该阶段的核心思想是：冻结已具备高保真跟踪能力的基策略，仅训练一个轻量级残差策略对基策略输出进行小幅修正，从而在保持行为一致性的同时满足真实执行器的物理与安全边界。

## 项目结构
本仓库为论文文档集合，本文档基于OmniXtreme论文内容提炼并结构化呈现残差后训练阶段的完整技术细节。

```mermaid
graph TB
A["预训练阶段<br/>流匹配基策略"] --> B["后训练阶段<br/>残差策略(PPO)"]
B --> C["执行器约束建模<br/>扭矩-速度/摩擦/功率安全"]
B --> D["激进域随机化<br/>姿态/扰动/地形/终止阈值放宽"]
C --> E["部署推理<br/>TensorRT加速"]
D --> E
```

图表来源
- [OmniXtreme_2087802769954332672.md:147-218](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L218)

章节来源
- [OmniXtreme_2087802769954332672.md:147-218](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L218)

## 核心组件
- 残差策略建模：以轻量MLP实现，输入包含本体感知、运动指令、基策略当前动作等；输出为对基策略动作的小幅修正，最终动作 a = a_flow + a_res。
- 训练目标：使用PPO优化累积奖励，奖励项包含跟踪精度、平滑性、关节限位、期望接触惩罚以及功率安全正则化等。
- 约束建模：
  - 功率安全正则化：抑制过大的负机械功率，避免再生制动导致的过流或热应力。
  - 扭矩-速度约束：根据瞬时速度与扭矩方向动态限制最大可用扭矩，并按速度单调递减。
  - 非线性摩擦：在扭矩限幅后施加含静态/粘性摩擦的损耗模型。
- 域随机化：显著扩大初始姿态噪声、力扰动幅度、角速度范围，加入表面噪声与随机台阶，放宽终止阈值以允许更大偏差但可恢复的状态探索。

章节来源
- [OmniXtreme_2087802769954332672.md:147-218](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L218)
- [OmniXtreme_2087802769954332672.md:828-846](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L846)

## 架构总览
下图展示从基策略到残差策略再到执行器约束的端到端流程，体现“微调师”式适配过程。

```mermaid
sequenceDiagram
participant Env as "仿真环境"
participant Base as "流匹配基策略(冻结)"
participant Res as "残差策略(PPO)"
participant Act as "执行器约束建模"
participant RL as "PPO更新"
Env->>Base : 观测 o_t
Base-->>Res : 动作 a_flow
Res->>Act : 修正 a_res
Act-->>Env : 最终动作 a = a_flow + a_res
Env-->>RL : 奖励 r_t, 下一状态 s_{t+1}
RL->>Res : 梯度更新残差策略
```

图表来源
- [OmniXtreme_2087802769954332672.md:147-218](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L218)
- [OmniXtreme_2087802769954332672.md:828-846](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L846)

## 详细组件分析

### 残差策略建模与训练目标
- 模型结构：轻量MLP，隐藏层维度[1024, 512, 256, 128, 64]。
- 观察空间：本体感知、相对躯干朝向、运动指令（目标关节位置/速度）、上一步总动作、基策略输出动作；引入与基策略一致的均匀噪声以提升鲁棒性。
- 训练算法：PPO，采用非对称Actor-Critic，Critic可使用特权信息（全局位姿、精确基线速度等）。
- 奖励函数：包含跟踪误差、平滑性、关节限位、期望接触惩罚以及功率安全正则化等。

```mermaid
flowchart TD
Start(["进入残差训练"]) --> Obs["构建观测向量<br/>本体感知/指令/基策略动作"]
Obs --> Policy["残差策略前向<br/>输出 a_res"]
Policy --> Combine["组合动作 a = a_flow + a_res"]
Combine --> Exec["应用执行器约束"]
Exec --> Step["环境步进"]
Step --> Reward["计算奖励<br/>跟踪/平滑/限位/接触/功率安全"]
Reward --> Update["PPO更新残差策略"]
Update --> End(["完成一轮更新"])
```

图表来源
- [OmniXtreme_2087802769954332672.md:828-846](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L846)

章节来源
- [OmniXtreme_2087802769954332672.md:147-152](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L152)
- [OmniXtreme_2087802769954332672.md:828-846](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L846)

### 功率安全正则化（防止过电流与再生制动）
- 动机：高动态动作可能产生瞬态制动力矩，导致电机再生制动过大，触发过流保护或热应力。
- 指标：瞬时机械功率 P = τ·ω，针对特定关节（如膝关节）施加惩罚。
- 损失形式：对超出死区的负功率进行平方惩罚，并进行归一化。
- 实践：在高动态动作（如后空翻）中，选择性应用于易受冲击与恢复阶段高制动负载的关节。

```mermaid
flowchart TD
PStart["计算瞬时功率 P_j = τ_j · ω_j"] --> Deadband{"是否超过死区阈值?"}
Deadband -- 否 --> Skip["跳过惩罚"]
Deadband -- 是 --> Penalty["计算惩罚 c_knee = Σ (max(0, -P_j - P_db)/K)^2"]
Penalty --> AddReward["加入奖励项(权重为负)"]
AddReward --> Next["继续训练"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:184-190](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L184-L190)
- [OmniXtreme_2087802769954332672.md:972-986](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L972-L986)

章节来源
- [OmniXtreme_2087802769954332672.md:184-190](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L184-L190)
- [OmniXtreme_2087802769954332672.md:972-986](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L972-L986)

### 扭矩-速度约束建模（考虑反电动势与物理功率限制）
- 动机：标准扭矩限幅忽略反电动势与功率限制带来的速度相关约束，导致仿真与真实执行器能力不匹配。
- 方法：
  - 动态最大扭矩：依据瞬时速度与输入扭矩方向决定不同区间上限。
  - 速度相关限幅：随速度大小单调递减至零，确保命令扭矩始终处于可达范围内。
- 效果：使仿真不再采样现实中不可达的扭矩命令，缩小Sim-to-Real差距。

```mermaid
flowchart TD
TStart["获取瞬时速度 v 与输入扭矩 τ_in"] --> DirCheck{"v·τ_in > 0 ?"}
DirCheck -- 是 --> TauMax1["τ_max0 = τ_y1"]
DirCheck -- 否 --> TauMax2["τ_max0 = τ_y2"]
TauMax1 --> Clip["按速度单调递减限幅 τ_clipped(v)"]
TauMax2 --> Clip
Clip --> Apply["将命令扭矩裁剪到可达范围"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:192-204](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L192-L204)

章节来源
- [OmniXtreme_2087802769954332672.md:192-204](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L192-L204)

### 非线性摩擦建模
- 动机：模拟执行器内部损耗，提升仿真与真实动力学一致性。
- 方法：在扭矩限幅后施加非线性摩擦项，包含平滑库仑摩擦与粘性阻尼。
- 作用：提供额外阻尼与耗散，改善高动态接触与缓冲过程的稳定性。

```mermaid
flowchart TD
FStart["获得 τ_clipped(v)"] --> Friction["计算摩擦项 μ_s·tanh(v/v_act) + μ_d·v"]
Friction --> Apply["τ_applied = τ_clipped - 摩擦项"]
Apply --> Next["应用到关节"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:206-212](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L206-L212)

章节来源
- [OmniXtreme_2087802769954332672.md:206-212](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L206-L212)

### 激进的域随机化策略
- 初始姿态噪声：增大初始姿态、线/角速度范围，覆盖更多起始条件。
- 力扰动：提高推力频率与速度范围，增强抗扰能力。
- 地形变化：加入表面噪声与随机垂直台阶，提升接触切换鲁棒性。
- 终止阈值放宽：将基准阈值放大1.5×，允许更大偏差但可恢复状态的探索与纠正。

```mermaid
flowchart TD
DRStart["启动域随机化"] --> Pose["初始姿态/速度噪声"]
Pose --> Disturb["力扰动(频率/幅度)"]
Disturb --> Terrain["地形噪声/随机台阶"]
Terrain --> Thresholds["放宽终止阈值(1.5×)"]
Thresholds --> DRNext["训练残差策略"]
```

图表来源
- [OmniXtreme_2087802769954332672.md:159-162](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L159-L162)

章节来源
- [OmniXtreme_2087802769954332672.md:159-162](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L159-L162)

### “微调师”比喻：如何在不重新学习的情况下适配真实硬件约束
- 角色分工：基策略扮演“主舞者”，已掌握动作骨架与节奏；残差策略扮演“微调师”，仅在必要时做细微调整，确保动作符合真实执行器边界。
- 优势：避免大规模重学带来的不稳定与灾难性遗忘；通过小步修正快速对齐硬件能力包络。
- 机制：通过PPO优化残差策略，结合功率安全、扭矩-速度、摩擦等约束，使整体系统更贴近真实物理。

```mermaid
classDiagram
class BasePolicy {
+输出 a_flow
+冻结参数
}
class ResidualPolicy {
+输出 a_res
+PPO更新
}
class ActuatorConstraints {
+扭矩-速度限幅
+非线性摩擦
+功率安全正则化
}
BasePolicy --> ResidualPolicy : "提供基动作"
ResidualPolicy --> ActuatorConstraints : "修正后应用约束"
```

图表来源
- [OmniXtreme_2087802769954332672.md:147-218](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L147-L218)

## 依赖关系分析
- 残差策略依赖基策略输出作为上下文，二者共同作用于执行器约束模块。
- 约束模块依赖执行器参数（扭矩-速度特性、摩擦系数、惯量等），这些参数来自执行器建模表。
- 训练过程依赖奖励函数配置与域随机化配置，确保稳健性与安全性。

```mermaid
graph LR
Base["基策略(冻结)"] --> Res["残差策略(PPO)"]
Res --> Constraints["执行器约束建模"]
Params["执行器参数表"] --> Constraints
Rewards["奖励函数配置"] --> Res
DR["域随机化配置"] --> Res
```

图表来源
- [OmniXtreme_2087802769954332672.md:848-856](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L848-L856)
- [OmniXtreme_2087802769954332672.md:828-846](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L846)

章节来源
- [OmniXtreme_2087802769954332672.md:828-856](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L828-L856)

## 性能考量
- 推理延迟：部署时采用ONNX Runtime与TensorRT加速，端到端推理约10ms/步，满足50Hz闭环控制需求。
- 集成优化：包括FK状态估计、基策略与残差策略均在机载Orin NX上实时运行。
- 训练效率：早期终止策略在跟踪误差过大时提前结束，减少无效步数。

章节来源
- [OmniXtreme_2087802769954332672.md:216-218](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L216-L218)
- [OmniXtreme_2087802769954332672.md:988-994](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L988-L994)

## 故障排查指南
- 常见失败模式：
  - 高冲击着陆阶段出现瞬时制动力矩过大，触发过流、功率限制或电池欠压。
  - 即使仿真表现良好，真实硬件能力包络差异仍可能导致失败。
- 建议措施：
  - 检查功率安全正则化权重与死区阈值是否合适。
  - 校验扭矩-速度限幅参数是否与真实执行器匹配。
  - 评估域随机化强度是否足够覆盖极端工况。
  - 关注膝关节等易受冲击关节的负功率惩罚。

章节来源
- [OmniXtreme_2087802769954332672.md:996-1001](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L996-L1001)

## 结论
残差后训练阶段通过“微调师”式的小步修正，将预训练的高保真跟踪策略适配到真实执行器约束下，显著提升Sim-to-Real的可执行性与鲁棒性。三类约束建模与激进域随机化协同作用，针对不同动态场景提供互补保障。消融实验表明，各机制在不同技能类别中发挥关键作用，联合启用可实现稳定可靠的真实世界执行。

## 附录

### 约束公式与参数设置
- 功率安全正则化：
  - 瞬时功率 P_j = τ_j · ω_j
  - 死区阈值 P_db（例如150 W）
  - 惩罚项 c_knee = Σ (max(0, -P_j - P_db)/K)^2，K为归一化常数（例如500）
  - 奖励权重 w = -10
- 扭矩-速度约束：
  - 动态最大扭矩 τ_max0 依据 v·τ_in 符号选择 τ_y1 或 τ_y2
  - 速度相关限幅 τ_clipped(v) 随 |v| 单调递减至0
- 非线性摩擦：
  - 摩擦项 = μ_s·tanh(v/v_act) + μ_d·v
  - 应用 τ_applied = τ_clipped - 摩擦项
- 执行器参数示例（部分）：
  - 型号5020-16：τ_y1=24.8, τ_y2=31.9, v_x1=30.86, v_x2=40.13, μ_s=0.6, v_act=0.01, μ_d=0.06, I=3.610e-03
  - 型号7520-22.5：τ_y1=111.0, τ_y2=131.0, v_x1=14.5, v_x2=22.7, μ_s=2.4, v_act=0.01, μ_d=0.24, I=2.510e-02

章节来源
- [OmniXtreme_2087802769954332672.md:184-212](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L184-L212)
- [OmniXtreme_2087802769954332672.md:848-856](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L848-L856)
- [OmniXtreme_2087802769954332672.md:972-986](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L972-L986)

### 消融实验结果（真实世界可执行性）
- 技能类别与机制贡献：
  - 翻转类：仅需执行器扭矩-速度约束即可稳定执行。
  - 街舞/体操类：仅约束不足，需激进域随机化提升接触时序鲁棒性。
  - 高冲击缓冲类：仍需功率安全正则化以避免过流/再生制动失败。
- 表格摘要（节选）：
  - 翻转：None→△，+MC→√，+MC+ADR→√，Full→√
  - 街舞：None→△，+MC→△，+MC+ADR→√，Full→√
  - 体操：None→×，+MC→△，+MC+ADR→⊖，Full→√

章节来源
- [OmniXtreme_2087802769954332672.md:289-309](https://github.com/Zhouzxsncw/paper/blob/main/OmniXtreme_2087802769954332672.md#L289-L309)