# LingBot-VLA 1.0：实用型大规模真机 VLA 基座模型

> 元信息：Robbyant（Wei Wu、Fan Lu、Yunnan Wang 等，Project Lead：Kecheng Zheng）｜ 2026 ｜ 主题：VLA / 大规模真机预训练 ｜ 状态：已解读 ｜ 四字核心词：**聚量铸效**
> 完整解读：[notes/Lingbot-VLA 1.0.md](https://github.com/Zhouzxsncw/paper/blob/main/notes/Lingbot-VLA%201.0.md) ｜ 进阶：[[S4 原图解读|LingBot-VLA 1.0 - 深入解读与原图]]
> 官方：[项目页 technology.robbyant.com/lingbot-vla](https://technology.robbyant.com/lingbot-vla) ｜ [arXiv 2601.18692](https://arxiv.org/abs/2601.18692) ｜ [源码 robbyant/lingbot-vla](https://github.com/robbyant/lingbot-vla) ｜ [HF 权重](https://huggingface.co/collections/robbyant/lingbot-vla)

## 解决了什么问题

VLA 基座模型要真正落地，必须同时回答三个问题，而此前没有一个模型把三件事都做扎实：

1. **真机数据 scaling 到底有没有用？** 社区缺少大规模实证：预训练数据从几千小时堆到上万小时，真机成功率是否持续上涨？（此前没有答案）
2. **评测可信吗？** 以往 VLA 论文大多只在少数任务/单一平台上比较，缺乏跨本体、百任务级的标准化真机基准
3. **训练得起吗？** 大规模 VLA 训练受数据 I/O 与通信开销瓶颈制约，社区缺少高度优化的开源代码库，迭代成本高昂

## 用了什么方法

核心思想：**聚量铸效**——用约 20,000 小时真机数据"聚量"，用高效代码库"铸效"。三条主线：

### 1. 大规模真机预训练数据：9 种双臂构型

- 约 **20,000 小时**遥操作真机数据，来自 **9 种主流双臂构型**（AgiBot G1、AgileX、Galaxea R1Lite/R1Pro、Realman Rs-02、Leju KUAVO 4 Pro、Qinglong、ARX Lift2、Bimanual Franka）
- 标注两步走：**人工**按原子动作切分视频片段（并去掉首尾静帧）→ **Qwen3-VL-235B-A22B** 自动标注任务/子任务指令

### 2. 架构：Qwen2.5-VL + action expert 的 MoT 融合

- VLM（Qwen2.5-VL）与随机初始化的**动作专家**走各自的 Transformer 通路，靠**共享自注意力**逐层耦合（MoT，仿 BAGEL）：语义先验全程引导，又避免跨模态干扰
- **Flow Matching** 连续动作建模：在噪声 ε 与真值动作 A_t 间线性插值，动作专家学理想向量场；动作块长度 T=50
- **块状因果注意力**（仿 π0）：[三视图+指令] / [状态] / [动作块] 三块，块间因果、块内双向——动作能用全部观测信息，又不泄露未来动作
- **深度蒸馏**：三个视角各设一组 learnable queries，经 VLM 处理后与 LingBot-Depth 的深度 token 对齐（L1 蒸馏损失），把几何信息注入语义表征

### 3. 高效训练代码库：261 samples/s @ 8 GPU

- **FSDP（ZeRO）+ action expert 专属 shard groups**（借鉴 VeOmni HSDP）：降低过度分片带来的通信开销
- **混合精度**：归约用 fp32 保数值稳定，存储/通信用 bf16
- **FlexAttention** 优化稀疏多模态注意力 + **torch.compile** 算子融合
- 结果：8 GPU 吞吐 261 samples/s，比 OpenPI / StarVLA / Dexbotic 快 **1.5~2.8×**（视 VLM backbone 而定），且 8→256 GPU 近线性扩展

```mermaid
flowchart TD
    subgraph 数据["预训练数据（约 20,000 小时真机）"]
        D1[9 种双臂构型遥操作数据] --> D2[人工切分原子动作片段]
        D2 --> D3[Qwen3-VL-235B 标注<br/>任务/子任务指令]
    end
    subgraph 模型["模型架构（MoT + Flow Matching）"]
        V[Qwen2.5-VL<br/>三视图+指令] -- 共享自注意力 --> E[动作专家<br/>预测 T=50 动作块]
        S[机器人状态] --> E
        DEP[LingBot-Depth<br/>深度蒸馏 learnable queries] -.对齐损失.-> V
    end
    subgraph 训练["高效训练（261 samples/s @ 8 GPU）"]
        T1[FSDP + 专属 shard groups]
        T2[FlexAttention + torch.compile]
        T3[bf16 存储通信 / fp32 归约]
    end
    D3 --> V
    T1 & T2 & T3 -.加速.-> 模型
    E --> OUT[后训练迁移<br/>每任务 80~130 条演示即可超越 π0.5]
```

图表来源：[notes/Lingbot-VLA 1.0.md:89-133](https://github.com/Zhouzxsncw/paper/blob/main/notes/Lingbot-VLA%201.0.md#L89-L133)

## 实验如何证明有效

**GM-100 真机基准**：4 平台（AgiBot G1 / AgileX / Galaxea R1Pro / Leju KUAVO 4 Pro，含双足）× 100 任务 × 130 条演示后训练 × 15 trials，共 22,500 trials；所有对比模型（π0.5、GR00T N1.6、WALL-OSS）同协议、同超参微调：

| 模型 | 平均 SR | 平均 PS |
|---|---|---|
| WALL-OSS | 3.85% | 10.70% |
| GR00T N1.6 | 7.31% | 16.66% |
| π0.5 | 13.00% | 27.32% |
| LingBot-VLA w/o depth | 16.20% | 34.32% |
| **LingBot-VLA w/ depth** | **16.87%** | **35.16%** |

其余关键实验：

| 实验 | 结论 |
|---|---|
| RoboTwin 2.0 仿真（50 任务） | clean 82.74%→88.56%，randomized 76.76%→86.68%（vs π0.5，深度蒸馏贡献最大增量） |
| **数据 scaling law**（3,000→20,000 小时） | SR/PS 持续稳定上升、**无饱和迹象**——首个真机 VLA scaling 实证 |
| **数据效率**（AgiBot G1，8 任务） | 仅 80 条/任务即超过 π0.5 用满 130 条的成绩，且差距随数据量增大而拉大 |
| 训练吞吐（Libero，π 式模型） | 8/16/32/128/256 GPU 全面最快，且贴近理论线性扩展上限 |

评测指标双轨：**SR**（3 分钟内全流程成功率）+ **PS**（Progress Score，按子任务检查点计部分进度，如 6 步任务完成 4 步记 0.67）。

## 我能学到什么并迁移

- **数据规模仍是第一杠杆**：3,000→20,000 小时无饱和，说明当前 VLA 远未到"数据够用了"的阶段；做数据规划时应优先扩大时长与本体多样性
- **评测要"多本体 × 多任务 × 严协议"**：同一任务在同一台机器上依次测所有模型（machine-task pairing）、统一后训练超参，才能隔离架构差异——自建基准时可直接抄这套协议
- **PS 比 SR 更抗噪声**：部分完成也计分，能暴露"差一步就成功"的失败模式，百任务级评测值得双指标并行
- **MoT 是多模态融合的好模板**：共享注意力 + 模态专属通路，比硬拼一条序列更能保住 VLM 先验；深度用"learnable queries 蒸馏"注入而非直接喂深度图，推理时零额外开销
- **工程效率是科研速度本身**：action expert 单独 shard group、FlexAttention、compile 三板斧带来 1.5~2.8× 吞吐——同等预算下等于多跑一倍实验

## 与其他论文的关系

- [[π0.5|pi0.5 - 开放世界泛化VLA]]：最直接的对照——π0.5 走"异构数据 + 高层推理"路线解决开放世界泛化；LingBot-VLA 走"纯大规模真机数据 + 工程效率"路线。LingBot-VLA 沿用其块状因果注意力，并在 GM-100 上以 16.87% vs 13.00% 胜出（注意两者评测协议不同，不可直接互比绝对值）
- [[ACT|ACT - 精细双臂操作]] / [[Diffusion Policy|Diffusion Policy - 视觉动作扩散策略]]：动作分块与生成式动作建模谱系的延续（T=50 动作块 + Flow Matching）
- **GM-100 基准**：评测依赖的 100 任务真机基准（39,000 条专家演示），本文将其与数据一并开源
- [[LingBot-VLA 2.0|LingBot-VLA 2.0 - 从基座到应用的实用VLA]]：后续版本（已解读），数据扩至 60,000 小时/20 构型，新增全身动作空间、MoE 与预测式动力学蒸馏
