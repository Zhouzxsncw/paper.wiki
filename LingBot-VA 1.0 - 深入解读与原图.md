# LingBot-VA 1.0 - 深入解读与原图

> S4 进阶层：原图逐图解读 + 技术细节深入 + 扩展信息。入门层见 [[LingBot-VA 1.0 - 自回归视频动作世界模型|LingBot-VA 1.0 - 自回归视频动作世界模型]]，全文见 [notes/Lingbot-VA 1.0.md](https://github.com/Zhouzxsncw/paper/blob/main/notes/Lingbot-VA%201.0.md)。

## 一、原图逐图解读

### Figure 1 总览：自回归世界模型四能力

![fig1-teaser](images/LingBot-VA/fig1-teaser.jpg)

一图浓缩论文四大卖点：(1) **预训练**——在 in-the-wild 视频与机器人动作数据上联合预训练，获得场景/物体泛化；(2) **全面评测**——真机（长时程/柔性物体/精细操作）+ 仿真双线超过 π0.5 等 SOTA；(3) **多用途**——除策略外还支持视觉动力学预测与逆动力学推断；(4) **涌现属性**——长时域时间记忆与强少样本适配。怎么看：这是全库少见的"世界模型路线" VLA 替代方案总纲，注意第 (3) 点暗示模型可当"视频→动作"的通用推断器用。

### Figure 2 框架图：双流 MoT 交错序列

![fig2-framework](images/LingBot-VA/fig2-framework.jpg)

方法核心图：视频流（Wan2.2-5B 初始化）与动作流以 **MoT 双流共享注意力**处理交错 token 序列。每个自回归步：视频流先用 flow matching 预测未来潜视觉状态，动作流再以逆动力学方式基于预测的视觉转移解码动作。易忽略细节：动作流宽度只有视频流的 1/4（768 vs 3072），这是"动作分布比视觉简单"假设的直接体现；两流各持 QKV 投影，只在注意力处耦合。

### Figure 3 Teacher Forcing 因果掩码

![fig3-teacher-forcing-mask](images/LingBot-VA/fig3-teacher-forcing-mask.jpg)

统一视频-动作预训练的因果注意力掩码可视化：每个 token 只能注意时间上在它之前的 token。这张图的意义在于说明训练就是标准的 next-token prediction——视频与动作共用一个目标函数，且块内（chunk 内视频帧间）双向、块间因果的结构使 episode 可并行处理。注意：机器人部署时每步都取回真实观测，因此 teacher forcing 不产生通常的 train-test mismatch。

### Figure 4 异步流水线：A 同步 → B-1 朴素异步 → B-2 FDM 接地

![fig4-async-pipeline](images/LingBot-VA/fig4-async-pipeline.jpg)

论文最"工程味"的一张图，三段递进：
- **(A) 同步**：计算阻塞执行，延迟全暴露
- **(B-1) 朴素异步**：执行与预测并行，但预测依赖的是过期的幻觉帧 \(\hat z_t\)——视频生成模型的时序平滑偏好让它"续写幻觉"、无视真实反馈 \(z_{t-1}\)，导致开环退化与轨迹漂移
- **(B-2) FDM 接地**：先用最新真观测 + 当前动作跑一次前向动力学（Forward Dynamics Model）"重新想象"，缓存接地后的预测再外推——强制模型在预测 \(z_{t+1}\) 前与环境反馈重新对齐

消融数据（Tab. 3）：朴素异步 Easy 总分 74.3（Horizon=3 仅 32.9），FDM 接地 90.4——**接地这一步值 16 个百分点**。

### Figure 5/6 真机六任务结果与任务分解

![fig5-realworld-results](images/LingBot-VA/fig5-realworld-results.jpg)

![fig5b-realworld-results2](images/LingBot-VA/fig5b-realworld-results2.jpg)

六任务三类（长时程：Make Breakfast、Pick Screws；精细：Insert Tubes、Unpack Delivery；柔性：Fold Clothes、Fold Pants）的 SR/PS 双指标对比，除 Fold Clothes 的 PS 外全面领先 π0.5。每任务仅用 **50 条真机演示**后训练（500 步、lr 1e-4）。

![fig6-task-progressions](images/LingBot-VA/fig6-task-progressions.jpg)

六任务的详细步骤分解（Make Breakfast 10 步、Pick Screws 5 步、Fold Clothes 6 步、Unpack Delivery 5 步、Insert Tubes 2 类 6 分、Fold Pants 3 步），是附录逐 trial 评分表（Table S2-S7）的依据：每步首成记 1、重试成记 0.5、失败记 0，全步完成才算 SR 成功。注意评测用**交替协议**（π0.5 一次、本方法一次轮换），控制环境漂移。

### Figure 7 动作网络初始化消融

![fig7a-init-loss](images/LingBot-VA/fig7a-init-loss.jpg)
![fig7b-init-grad](images/LingBot-VA/fig7b-init-grad.jpg)
![fig7c-init-val](images/LingBot-VA/fig7c-init-val.jpg)

三种初始化对比（训练损失/梯度范数/验证误差）：随机初始化梯度剧烈震荡、收敛慢——因为动作 token 输出分布与视频 token 差异过大，破坏联合注意力；直接复用视频权重虽稳但性能非最优；**插值视频权重 + 缩放 α=√(d_v/d_a)** 既稳又好。这是"新模态分支接入预训练主干"的通用稳定化技巧。

### Figure 8 样本效率：视频先验=隐式正则

![fig8a-sample-eff-robotwin](images/LingBot-VA/fig8a-sample-eff-robotwin.jpg)
![fig8b-sample-eff-realworld](images/LingBot-VA/fig8b-sample-eff-realworld.jpg)

不同演示量下与 π0.5 的对比曲线（RoboTwin Easy 与真机 Make Breakfast）：全数据区间 VA 均在上方，低数据端（10 条演示）领先最大（+10.3 / +15.6 进度分）。解读：联合预训练的视频骨干提供物理动力学先验，后训练时充当隐式正则，压低样本复杂度——这正是"先想后动"两阶段分解的直接回报。

### Figure 9 时域记忆任务

![fig9a-memory-bars](images/LingBot-VA/fig9a-memory-bars.jpg)
![fig9b-memory-env](images/LingBot-VA/fig9b-memory-env.jpg)

两个专门考"记性"的任务：**Wipe Plate**（必须恰好擦 6 次，要求记数）与 **Search Box**（两个盒子只有一个有方块，训练时左右等概率、测试时方块恒在左盒——无记忆模型开完右空盒后有 50% 概率回头重开右盒）。VA 显著超 π0.5。归因：训练时 teacher forcing 全程以完整历史为条件，推理时 KV cache 持久保存全部交错轨迹——自回归结构天然带记忆，而反应式 VLA 只看当前窗口。

### Figure 10 泛化：新物体与 OOD 位置

![fig10-generalization](images/LingBot-VA/fig10-generalization.jpg)

两轴泛化定性展示：单物体 pick-and-place 训练 → 不同形状/纹理物体测试（novel object）；固定区域训练 → 随机位置尤其 OOD 区域测试（spatial）。视频预测学到的"与物体无关的物理先验"可迁移到新场景。

## 二、技术细节深入

**两阶段形式化（Eq. 6）**：

\[
\text{Stage 1: } o_{t+1} \sim p_\theta(\cdot|o_{\le t}), \qquad \text{Stage 2: } a_t \sim g_\psi(\cdot|o_t, o_{t+1})
\]

**潜空间 chunk 自回归（Eq. 8，条件含动作历史）**：\(z_{t+1:t+K} \sim p_\theta(\cdot|z_{\le t}, a_{<t})\)——动作历史编码本体构型轨迹，使预测落地于真实交互。**逆动力学（Eq. 9）**：\(a_{t:t+K-1} \sim g_\psi(\cdot|\hat z_{t+1:t+K}, z_{\le t}, a_{<t})\)。

**联合目标**：\(\mathcal L = \mathcal L_{dyn} + \lambda \mathcal L_{inv}\)（λ=1），两项均为 flow matching 速度场回归（Eq. 11/12）；异步部署时后训练追加前向动力学损失 \(\mathcal L_{fdm}\)（Eq. 13）。

**Noisy History Augmentation（Eq. 10）**：以 p=0.5 概率把视频历史替换为 \(\tilde z_{\le t}=(1-s_{aug})\epsilon+s_{aug}z_{\le t}\)，\(s_{aug}\sim U[0.5,1]\)。效果：动作解码器被训练成能从半噪表征取信息，推理时视频 flow 只积分到 s=0.5（实际部署积分到 0.6、3 步 Euler），动作积分到 1.0（10 步）——视频生成开销减半而动作质量不掉。

**关键超参逻辑**：
- τ=4 视频时间下采样：操纵场景视觉缓变而动作高频，1 帧配 4 动作，预测 K 帧=生成 4K 动作
- 变长 chunk K∈[1,4] 训练、K=4 部署：大 chunk 省自回归步数、小 chunk 勤闭环修正，训练时全见过则部署可自由权衡
- VAE 压缩 4×16×16 + patchify 再降 2×，每帧 192 空间 token；多视角沿宽度拼接
- 文本走冻结 T5 cross-attention；动作 30 维（每臂 7 EEF + 7 关节 + 1 夹爪）分位数量化归一化
- 预训练 1.4T tokens、AdamW lr 1e-4、bfloat16、CFG 文本 dropout 0.1、episode 打包至 10K token 长序列

**推理算法骨架（Algorithm 1/2 提炼）**：冷启动一次 PREDICT → 循环中 Branch A 异步执行动作块并把真观测入队，Branch B 出队真观测编码入 KV cache → FDM 接地想象 → 预测下一块。缓存里永远存的是"接地后的想象"而非裸外推。

## 三、扩展信息

- **路线定位**：与库内 [[LingBot-VLA 1.0|LingBot-VLA 1.0 - 实用型大规模真机VLA]] 同属 Robbyant，是"视频生成做基座"对"VLM 做基座"的平行实验。注意 VA 预训练数据仅 16K 小时（VLA 1.0 为 20,000h），但靠视频预训练主干的物理先验，50 条演示即可适配——**数据效率换数据规模**
- **与同类世界模型的差异**：UVA/UWM、Motus、Vidar 多为 chunk 内双向扩散或开环子目标合成；VA 的三个主张（反应性 AR 闭环、KV cache 持久记忆、因果一致性）都针对它们的短板。Motus 是 RoboTwin 上次强对手（88.66/87.02）
- **局限（作者自陈+本文补注）**：视频压缩与生成的算力开销仍高（靠部分去噪+异步缓解）；缺触觉/力等多模态感知，接触密集任务受限；Fold Clothes PS 落后 π0.5 说明柔性物体上"想象的未来"未必可靠；真机基准仅与 π0.5 单一基线对比、每任务 20 trials，统计效力有限
- **连接点**：动作专家的 flow matching 解码与 π0/[[π0.5|pi0.5 - 开放世界泛化VLA]] 同源；MoT 双模态共享注意力与 LingBot-VLA 1.0（仿 BAGEL）同构；"预测未来作为辅助任务"与 [[LingBot-VLA 2.0|LingBot-VLA 2.0 - 从基座到应用的实用VLA]] 的双查询蒸馏殊途同归——后者把"想"压缩成两个 query，VA 则把"想"做成完整视频流，代价与收益成正比
