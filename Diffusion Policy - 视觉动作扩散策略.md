# Diffusion Policy - 视觉动作扩散策略

> 论文：Diffusion Policy: Visuomotor Policy Learning via Action Diffusion（RSS 2023，扩展版 IJRR）｜ 作者：Cheng Chi、Shuran Song 等（Columbia / MIT / Toyota Research Institute）｜ 四字核心词：**化噪为动**
> 全文解读：[notes/(DP)Diffusion Policy: Visuomotor Policy.md](https://github.com/Zhouzxsncw/paper/blob/main/notes/(DP)Diffusion%20Policy:%20Visuomotor%20Policy.md) ｜ 进阶：[[S4 原图解读|Diffusion Policy - 深入解读与原图]]

## ① 解决了什么问题

模仿学习的表层做法是"看人类演示，学观察→动作的映射"，但机器人动作有三块硬骨头，普通监督回归啃不动：

- **多模态**：同一局面下人类演示可能"左绕也行、右绕也行"。回归式策略会把两种正确做法**平均**成一个错误做法——比喻：导航有时喊左转有时喊右转，学徒取平均直直开进两路之间的沟里。
- **时序一致性**：逐步预测单步动作会抖动；演示里的"停顿"（如舀酱时等酱流满）会让单步策略过拟合卡死。
- **训练稳定性**：能表达多模态的隐式策略（IBC，能量模型）要靠负采样估计配分函数，训练曲线剧烈震荡，选 checkpoint 像抽奖。

## ② 用了什么方法

一句话本质：**把策略做成"条件去噪"过程**——从一团高斯噪声出发，看着视觉观察，迭代 K 次把噪声"雕"成一段完整动作序列，就像 AI 画画从噪声画出图。

```mermaid
flowchart TD
    O["最新 T₀=2 步观察 O_t<br/>（图像+本体感知）"] --> V["视觉编码器 ResNet-18<br/>spatial softmax + GroupNorm"]
    V --> C["条件注入<br/>CNN 用 FiLM / Transformer 用 cross-attention"]
    N["采样高斯噪声 A^K"] --> D["K 次去噪迭代<br/>ε_θ 预测噪声=score 梯度"]
    C --> D
    D --> A0["去噪动作序列 A⁰（预测 T_p=16 步）"]
    A0 --> E["只执行前 T_a=8 步<br/>然后带最新观察重新规划"]
    E --> O
```

图表来源：[notes/(DP)Diffusion Policy: Visuomotor Policy.md#L116-L134](https://github.com/Zhouzxsncw/paper/blob/main/notes/(DP)Diffusion%20Policy:%20Visuomotor%20Policy.md#L116-L134)

三个把扩散模型"解锁"到真机上的关键设计：

1. **闭环动作序列（滚动时域）**：一次预测 16 步、只执行 8 步再重规划——既"往远想"（时序一致、不怕停顿）又"反应快"；与 [[ACT|ACT - 精细双臂操作]] 的 action chunking 同族。
2. **视觉条件化**：观察只当"条件"、不当联合分布的一部分——视觉特征只提取一次，不随去噪步重复计算，实时推理才成立（DDIM 把推理步数 100→16，3080 上 0.1s）。
3. **两种去噪骨干**：1D 时序 CNN（FiLM 注入条件，开箱即用、超参稳）vs 时间序列扩散 Transformer（cross-attention + 因果掩码，高频动作任务更强但超参敏感）。

```mermaid
graph LR
    A["显式策略<br/>观察直接回归单个动作<br/>多模态下平均崩溃"]
    B["隐式策略 IBC<br/>能量函数+负采样<br/>能多模态但训练震荡"]
    C["Diffusion Policy<br/>学 score 梯度场<br/>噪声雕成动作序列"]
    A -.->|"表达不了分布"| B
    B -.->|"绕开配分函数 Z<br/>训练变稳"| C
```

图表来源：[notes/(DP)Diffusion Policy: Visuomotor Policy.md#L37-L61](https://github.com/Zhouzxsncw/paper/blob/main/notes/(DP)Diffusion%20Policy:%20Visuomotor%20Policy.md#L37-L61)

## ③ 实验如何证明有效

15 个任务、4 大基准（Robomimic / Push-T / Block Push / Kitchen + 真机），平均成功率提升 **46.9%**：

| 场景 | Diffusion Policy | 最强基线 | 说明 |
|---|---|---|---|
| 真机 Push-T | 95%（IoU 0.80） | LSTM-GMM 20% / IBC 0% | 人类 100%（IoU 0.84） |
| 真机 倒酱 / 抹酱 | 79% / 100% | LSTM-GMM 0% / 0% | 非刚性物体+周期动作+停顿 |
| 仿真 Kitchen p4 | 0.96~0.99 | BET 0.44 | 长时程多模态 |
| 仿真 Block Push p2 | 0.94 | BET 0.71 | 顺序任意的多模态 |
| 真机双臂（打蛋器/铺垫/叠衣） | 55% / 75% / 75% | — | 超参零调，开箱即用 |

关键消融（详见 S4 的 Fig 5）：动作执行时域 Ta=8 最优（一致性 vs 响应速度权衡）；位置控制对 ≤4 步延迟保持满性能；**位置控制 > 速度控制**——与当时所有主流工作的默认选择相反。

## ④ 能学到什么并迁移

- **"策略 = 分布生成器"是通用范式**：后续 3D Diffusion Policy、Flow Matching 策略（[[OmniXtreme|OmniXtreme - 高动态人形机器人控制]]）、π0 都沿这条线走。
- **动作序列预测 + 滚动执行**就是扩散世界的"chunking"，与 ACT 互相印证：序列压复合误差、天然容纳停顿。
- **位置控制优于速度控制**这一结论改变了领域默认配置；多模态+高维输出+训练稳定三者第一次兼得。
- 可直接抄的工程细节：动作 min-max 归一到 [-1,1]、GroupNorm 替代 BatchNorm（兼容 EMA）、spatial softmax 保留空间信息、DDIM 加速推理。

## 与库内其他论文的关系

- [[ACT|ACT - 精细双臂操作]]：同届 RSS 2023，都"预测一段、执行一段"；ACT 用确定性 Transformer+CVAE 吸收多模态，DP 用扩散直接建模分布；ACT 的时间集成 ≈ DP 的滚动热启动。
- [[OmniXtreme|OmniXtreme - 高动态人形机器人控制]]：其 Flow Matching 预训练是扩散的"近亲"（同族生成模型、ODE 视角更快）。
- [[BeyondMimic|BeyondMimic - 通用动作追踪与规划]]：同样用潜空间扩散建模动作轨迹，但面向人形全身运动而非操作动作。
