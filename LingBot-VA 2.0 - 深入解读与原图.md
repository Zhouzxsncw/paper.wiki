# LingBot-VA 2.0 - 深入解读与原图

> 返回主页面：[[LingBot-VA 2.0 - 原生视频动作基座模型|LingBot-VA 2.0 - 原生视频动作基座模型]] ｜ 全文：[notes/LingBot-VA 2.0.md](https://github.com/Zhouzxsncw/paper/blob/main/notes/LingBot-VA%202.0.md)
> 图片来源：MinerU 提取的论文原图（arXiv 2607.08639），存于 `images/LingBot-VA-2.0/`

## 逐图解读

### Fig 1 系统总览（fig1-overview.jpg）

![Fig 1 总览](images/LingBot-VA-2.0/fig1-overview.jpg)

全栈一图：Planner 把长时程目标拆成结构化子任务上下文；语义视觉-动作 tokenizer 把图像观测与人类视频提示编码为视觉潜变量；MoE 视频模型与动作模型自回归预测未来潜变量与动作；MCP 增加未来 chunk 监督；自回归 rollout 接入异步执行实现实时控制。**看点**：与 VA 1.0 总览图的最大差别是左侧多了 tokenizer 铸造环节——2.0 的"原生"首先原生在表征上。

### Fig 2 语义视觉-动作 tokenizer（fig2-semantic-tokenizer.jpg）

![Fig 2 tokenizer](images/LingBot-VA-2.0/fig2-semantic-tokenizer.jpg)

左半：视觉 tokenizer 在重建目标之上，用可学习投影把潜变量拉向冻结 Perception Encoder 的特征（时间平均池化后做 L2 对齐，Eq.10）——保留逐帧重建信息的同时获得片段级语义。右半：潜动作 tokenizer 冻结视觉部分，IDM 从相邻潜变量对压出紧凑 \(\ell_t\)（\(d_\ell \ll \dim(z_t)\)），FDM 解出传输映射 \(K_t\) 与残差 \(\delta_t\) 重建下一潜变量，再加反向一致性约束（Eq.14）。**易忽略细节**：\(\ell_t\) 的瓶颈设计是关键——没有它，潜动作会退化成"复制完整视觉状态"。

### Fig 3 双系统分层策略（fig3-hierarchical-planner.jpg）

![Fig 3 分层策略](images/LingBot-VA-2.0/fig3-hierarchical-planner.jpg)

高层 VLM 规划器吃任务目标与稀疏近期观测，产出结构化子任务上下文；低层视频-动作策略以此为条件闭环出动作。**看点**：规划器 ~2 Hz 后台跑、策略按动作块边界读缓冲——两频率通过异步共享缓冲解耦；输出是四字段 JSON（done/instruction/generation_instruction/local_scene_description），格式必须与训练时条件字段严格一致，否则策略会遇到分布外条件。

### Fig 4 MoE vs Dense 训练损失（fig4-moe-vs-dense-loss.jpg）

![Fig 4 损失对比](images/LingBot-VA-2.0/fig4-moe-vs-dense-loss.jpg)

左：按优化步数对齐，MoE-13B-A1.9B 与 Dense-5B 损失轨迹接近（dense 略低）；右：按墙钟训练时间对齐，最终损失几乎重合。**结论**：稀疏视频流扩容量不引入优化惩罚——同等训练预算下"更大的模型、相同的墙钟成本"成立。

### Fig 5 多块预测 MCP（fig5-mcp.jpg）

![Fig 5 MCP](images/LingBot-VA-2.0/fig5-mcp.jpg)

主 DiT 旁挂 3 个轻量 MCP 模块，分别预测 next1/next2/next3 三个未来 chunk；模块构成因果链——第一层消费主干多层融合特征，更深模块还以前一层为条件，让近未来预测辅助远未来预测。**看点**：每个模块的去噪目标时间步偏移更大，无法从自身噪声输入"作弊"，只能依赖主干表征——梯度因此成为对主干的密集时域监督。部署时两种模式：丢弃（零开销）或保留（与当前块并行预测下一块、降延迟）。

### Fig 6 Foresight Reasoning（fig6-foresight-reasoning.jpg）

![Fig 6 Foresight](images/LingBot-VA-2.0/fig6-foresight-reasoning.jpg)

异步推理全流程：冷启动初始化 KV cache 并预计算首个动作块；循环中执行器跑当前块、真观测进 OBSQUEUE；推理分支先用真观测重新接地 KV cache，再追加正在执行的动作，用策略自身 FDM "想象"其视觉结果插入缓存，据此提前解出下一动作块。**看点**：每轮"覆写幻觉→追加动作→FDM 想象→解动作"的顺序就是闭环所在；与 DVA Leapfrog 的区别是异步流携带的状态是 FDM 接地的缓存更新而非纯外推。

### Fig 7 ICL 人机数据构造流水线（fig7-icl-data-pipeline.jpg）

![Fig 7 ICL 数据](images/LingBot-VA-2.0/fig7-icl-data-pipeline.jpg)

按任务语义从 10+ 机器人数据集采样视频 → VLM 做任务分析并生成图像编辑提示，把机器人首帧改成人操作初始画面 → 再由 VLM 生成视频提示驱动 WAN-2.6/Kling-V3 合成人类演示视频 → VLM 按"任务语义保持 + 物理合理性"打分过滤 → 合格者与原机器人轨迹配对成 ICL 样本。**规模**：5000+ 任务、50000+ 样本。看点：人类视频不需要与机器人视频共享物体实例/视角/场景，只需任务语义一致。

### Fig 8 真机部署结果（fig8a-f）

![fig8a](images/LingBot-VA-2.0/fig8a-task-fruit-sorting.jpg)
![fig8b](images/LingBot-VA-2.0/fig8b-task-pen-collection.jpg)
![fig8c](images/LingBot-VA-2.0/fig8c-task-drawer-tidying.jpg)
![fig8d](images/LingBot-VA-2.0/fig8d-task-plate-handover.jpg)

四个任务场景：水果分拣（苹果梨橘子入篮）、收笔入杯（三支笔依次入杯）、抽屉整理（开抽屉收纳桌面物）、餐盘递交（推盘+铺垫纸+放物，最长时程）。

![fig8e 成功率](images/LingBot-VA-2.0/fig8e-realworld-success-rate.jpg)
![fig8f 进度分](images/LingBot-VA-2.0/fig8f-realworld-progress.jpg)

每任务仅 20 条遥操作演示、多任务 SFT 单一通才策略跨任务部署：VA 2.0 在成功率与任务进度分上全面超 π0.5 与 VA 1.0。**看点**：对 π0.5 的优势集中在需要长时程视觉接地的连续操作任务——显式预测未来视觉状态让模型跨多个交互步保持任务级上下文；对 VA 1.0 的增益则来自原生因果预训练带来的更可泛化的视频-动作对应。

### Fig 9 ICL 演示（fig9-icl-demo.jpg）

![Fig 9 ICL](images/LingBot-VA-2.0/fig9-icl-demo.jpg)

训练只见 4 个任务（各 15 条演示）；测试给 4 个**未见组合**（葫芦→绿盘、白纸杯→银盘、银咖啡杯→白盘、绿梨→白盘）：策略以人类参考视频为演示上下文 + 当前观测，不更新任何参数直接执行。看点：同一动作流程能跨任务组合、物体摆位、物体实例迁移。

### Fig 10 MCP 消融（fig10a-d）

![fig10](images/LingBot-VA-2.0/fig10a-mcp-ablation-1.jpg)
![fig10b](images/LingBot-VA-2.0/fig10b-mcp-ablation-2.jpg)
![fig10c](images/LingBot-VA-2.0/fig10c-mcp-ablation-3.jpg)
![fig10d](images/LingBot-VA-2.0/fig10d-mcp-ablation-4.jpg)

5B 基线 vs 开 MCP 的变体做相同 RoboTwin 后训练：12 与 50 fps 下 MCP 均收敛更快、终值更高。50 fps 最显著——5k 步领先 **29.7 分**，20k 步达到基线 45k 步精度（**2.3× 提速**）。**看点**：高帧率下相邻 chunk 高度相似，"抄外观"的近视监督问题最严重，MCP 的长时域监督因此收益最大。

### Fig 11 真机能力展示（fig11-realworld-demos.jpg）

![Fig 11 演示](images/LingBot-VA-2.0/fig11-realworld-demos.jpg)

四个定性演示分别压测不同能力：Desk Tidying（长时程规划与物体状态跟踪）、Conveyor Belt（动态物体的时间接地与预测同步）、Chip Picking（无触觉传感器的视觉引导柔性抓取）、Air Hockey（快速推理与反应式闭环——正是 225 Hz 异步的用武之地）。

## 全文逐节精读

**§2.1 预备——全篇共同语言**：视频生成模型 = 重建 VAE（Eq.1）+ 双向 flow-matching DiT（Eq.2）。改造为控制的两步：因果掩码替换双向注意力（Eq.4）；动作注入把分解扩展为“视频生成 × 逆动力学”乘积（Eq.5）。参数化两阵营：联合预测（DreamZero 把视频/动作 token 拼接单流去噪）vs MoT 双流（LingBot-VA，Eq.8）。本节是理解全篇“改造派 vs 原生派”之争的钥匙。

**§2.2 语义视觉-动作 tokenizer**：ViT 自编码器——首帧编为 16×16 空间 patch、后续帧编为 4×16×16 时空 tubelet，帧内全注意力、帧间因果注意力；重建损失 = L1 + 感知 + GAN（Eq.9）。语义对齐以冻结 **Perception Encoder** 为师，可学习投影 \(W_{\mathrm{align}}\) 后按时间平均池化做 L2 对齐（Eq.10-11）——保逐帧重建、得片段级语义。潜动作 tokenizer 冻结视觉部分：IDM 压出 \(\ell_t = q_\phi(z_t, z_{t+1})\)（\(d_\ell \ll \dim z\)，Eq.12）；FDM 解出传输映射 \(K_t\) 与残差 \(\delta_t\) 重建 \(\hat z_{t+1} = K_t z_t + \delta_t\)（Eq.13），另有反向传输一致性（Eq.14）。瓶颈防 \(\ell_t\) 复制完整视觉状态。输出配对 \((z_{0:N}, \ell_{0:N-1})\)，二阶段记 \(a_t \equiv \ell_t\)。

**§2.3.1 分层规划**：预训练 VLM 做规划器，LoRA 微调、冻结视觉塔——保留开箱即用的视觉-语言接地。~2 Hz 后台运行，经**异步共享缓冲**与策略解耦，策略在每个动作块边界读最新上下文。输出四字段 JSON：done（仅高层调度用）/ instruction（策略主条件）/ generation_instruction（更细执行提示）/ local_scene_description（局部场景描述）——**schema 必须与训练条件字段精确一致**，否则推理即分布外。数据构造用 **boundary-crossing 采样**：段内时刻产 done=false 样本（回显当前段），刚跨边界产 done=true 样本（预测下一段）；输入为 t\*-2s/-1s/t\* 三关键帧 + episode 目标 + 已完成段全文历史（+ 当前段描述仅 false 样本）；任务均衡防高频任务主导。

**§2.3.2 MoE 视频流**：MoT 结构不变，视频流 FFN 换稀疏 MoE（DeepSeekMoE/DeepSeek-V3 式）。路由：sigmoid 门控打分（Eq.15）→ **组限 top-k**（先按组最强分选组、组内再选 k 个，带仅用于选择的校正偏置 \(b\)，Eq.16）→ 权重归一化乘缩放因子 \(\gamma\)（Eq.17）→ 共享专家 + 路由 SwiGLU 专家加权和（Eq.18）。负载均衡走 **Loss-Free Balancing**（DeepSeek-V3/Moonlight 式）：每步按专家实际负载更新偏置 \(b_i\)（Eq.19），不向扩散目标注入平衡梯度。主配置 \(N_e=128, k=8\)。Fig 4 验证：同墙钟时间 MoE-13B-A1.9B 与 Dense-5B 最终损失几乎重合。

**§2.3.3 多块预测 MCP**：问题——teacher forcing 只监督下一块，高帧率下相邻块太像，模型靠“抄外观”降损（近视监督）。MCP 改为同时监督未来 K=3 块（Eq.21-23）：主干层 {3,11,19,29} 隐状态经两层 SiLU MLP 融合，喂给 3 组各 3 个额外 transformer 块；每深度额外接收第 (d+1) 块噪声潜变量、且**时间步偏移更大**（不能从自身噪声作弊，只能依赖主干表征）；模块成因果链，近未来辅助远未来。权重 (0.5, 0.2, 0.1)。只作用于视觉流，但经共享注意力与逆动力学通路连带提升动作解码。部署可丢弃（零开销）或保留（并行预测下一块降延迟）。

**§2.3.4 In-context learning**：语言对稀有物体/复杂多物体/长时程任务描述不充分。人类演示视频经同一 tokenizer 编为 \(z_{\mathrm{icl}}\)，作为外部任务提示条件所有机器人块（Eq.24）；因 \(z_{\mathrm{icl}}\) 来自独立演示而非机器人轨迹未来，全注意不违反机器人侧因果性。数据流水线见 Fig 7（Zero-WAM 式）。

**§2.3.5 人机共训**：两缺口——动作空间失配（人手 vs 夹爪）与运动 gap。解法：重定向映射 \(\Phi\) 把手送进统一跨具身动作布局的双臂末端切片 \(\mathcal{A}\)（每手 6-DoF 根位姿 + 标量夹爪开度，Eq.25）；**功能性开度**取代 prior work 的 no-op 占位：手当虚拟平行夹爪（拇指一颚、四指另一颚），正运动学求指尖、沿闭合方向取两侧距离，按数据集分位数归一化——对整个手指包络测量而非单指对，抗追踪抖动。共享世界模型（视频专家/动作专家/因果注意力全共享），仅分域动作编码/解码头 \(E_d, P_d\) 隔离底层参数化（Eq.26-27）；人头从机器人头初始化；部署只用机器人分支，零额外成本。共训而非“先预训练后适配”：共享模型在整个训练中持续从人类数据获益。

**§2.3.6 训练配方**：为何从零——双向注意力与闭环因果冲突 + 自建 tokenizer 潜空间与任何现成生成器都不同。五任务 T2I/T2V/TI2VA/ICL/HCT **全程联合优化**，只调混合分布 \(\pi(\tau)\)（Eq.28）：早期重 T2I 立外观语义 → 中期转 T2V 固时域动力学 → 后期集中视频-动作任务；早强调目标后期仍留小而非零权重，作正则防**灾难性遗忘**（严格分段课程的反例）。

**§2.3.7 Foresight Reasoning**：双流视角（受 Multi-Stream LLMs 启发但流携带的是预测的世界状态）。执行 \(a_t\) 时：预测流把 \(a_t\) 追加到接地缓存 \(C_t\) 得 \(C_{\mathrm{tmp}}\)，策略自身视频专家做前向动力学想象 \(\hat z_{t+1} = v_\theta^{\mathrm{vid}}(z_{\le t}, a_{\le t})\)（Eq.29，注意条件含 \(a_{\le t}\)），动作专家从 \(C_{\mathrm{tmp}} \cup \{\hat z_{t+1}\}\) 解出 \(a_{t+1}\)——延迟藏进运动。防漂移：真观测到达即编码为 \(z_{t+1}\) **覆写**缓存中的 \(\hat z_{t+1}\)，下一步从接地缓存出发（predict-then-correct）。后训练加 FDM 损失（Eq.30）使视频专家胜任此角色；与 \(\mathcal{L}_{\mathrm{vid}}\)（条件仅 \(a_{<t}\)）的一字之差 = 真正前向动力学。与 DVA Leapfrog 之别：异步流携带的是 FDM 接地缓存更新、以执行动作为条件、每块闭环，而非纯外推 rollout。与 MCP 独立可分别启用。

**§2.4 后训练与加速**：一致性蒸馏（Eq.31-32）——冻结师、离散 \(s\) 网格、师走一步 Euler、生与 EMA 目标网络在相邻两点预测一致（平方 ℓ₂）；视频/动作各 5/10 步 → **2 步**。三级加速：① 模型级——ONNX→TensorRT 编译，KV cache 作显式引擎输入输出，Model Optimizer 插 FP8（首尾层保 BF16、块内线性层 FP8）；② 序列级——paged/ragged KV cache（容量由滑窗定）+ FlashInfer 注意力插件，不物化填充稠密张量；③ 系统级——缓存 TensorRT bindings/形状、复用运行时张量、预计算 cross-attention KV、缓存帧 id 与调度元数据、移除冗余 CPU-GPU 同步。合计 927→142 ms/chunk、35→225 Hz。

**§3 数据配方**：通用图/视频复用 LingBot-Video 语料。机器人 = 1.0 六源（AgiBot/RoboMind/InternData-A1/OXE 含 DROID/UMI 系/RoboCOIN）+ 数千小时内部演示；统一重标注：长轨迹切成原子动作片段，**Qwen3.5-397B** 给每片段语言提示 + 全局任务指令（修复旧版缺失/过泛提示）。第一视角人类 = 数千小时、65.4k episodes、五类桌面环境（厨房/餐桌/梳妆台/办公桌/工具台）、600+ 操作员、3.0k+ 场景-任务组合；逐帧双手 6-DoF 根位姿 + 每手 22 指关节角，经 \(\Phi\) 转换后并入统一标注过滤管线。ICL 数据 = Zero-WAM 管线：Gemini-3.1-Pro 做任务分析并生成首帧编辑提示 → WAN-2.6/Kling-V3 合成人类视频 → VLM 按语义保持 + 物理合理性打分过滤；10+ 机器人数据集、5000+ 任务、50000+ 样本。

**§4.1 实现细节**：30 层因果 DiT，潜空间 96 通道，patch 1×2×2；视频隐维 2048，联合自注意力在 3072 维空间（24 头×128），视频 q/k/v 2048→3072、动作 768→3072 再投影回各自宽度；MoE 128 专家 top-8 + 1 共享、专家中间维 512；动作流 dense FFN 3072、无偏置线性嵌入 30 维统一动作 → 768；cross-attention 动作流自有 query/输出投影、与视频流共享文本 k/v 投影；文本 = 稠密 UMT encoder 4096 维×512 token，两层 MLP 后注入；正弦时间步 256 维→AdaLN，两模态独立时间步。参数量：视频 ≈13.0B/激活 1.9B，动作 ≈0.6B，MCP ≈1.7B，合计 ≈15.3B/激活 ≈2.5B。chunk 训练 1-4 随机、窗口 1-64 随机（评测 chunk=2、窗口 64）；p=0.5 上下文加噪抗暴露偏差。全程 rectified flow；时间步偏移：图像 2、网络视频 2、机器人 VA 5、MCP 10、动作 1（独立采样）；文本 10% drop 供 CFG。**Muon**（lr 2×10⁻³、动量 0.95、wd 0.1，块内所有 2D 矩阵）+ **AdamW**（lr 1×10⁻⁴、β(0.9,0.95)、wd 0.01，其余）；2000 步线性预热后恒定；梯度裁剪 1.0；FSDP 全参分片、bf16 + FP32 归约、全激活检查点、每 rank 每步一条 packed 序列；留 1% 验证。

## 既往研究与定位

**继承**：① 潜动作谱系 Genie→LAPO→LAPA→Moto/UniVLA→RepWAM/Motus——tokenizer 直接沿用 RepWAM 路线；② 因果视频生成技术 Diffusion Forcing/Self Forcing（上下文加噪抗暴露偏差）、Next Forcing（MCP 的直接来源）；③ Zero-WAM/DVA（ICL 与原生因果路线）；④ 自家 1.0 的思想骨架（MoT 双流、teacher forcing、FDM 接地）；⑤ 工程谱系：DeepSeekMoE/V3（路由与 loss-free 平衡）、Moonlight（auxfree 偏置）、Consistency Models（蒸馏）、Multi-Stream LLMs（双流异步启发）。

**批评/区别**：改造派——DreamZero（双向主干继续训练 + 联合预测）、以及自家 1.0 的 retrofit 路线（依赖稀缺机器人数据完成双向→因果改造、可能侵蚀先验）；重建型 VAE 阵营（Wan VAE，消融表 2 直接对比）；严格分段课程（灾难性遗忘风险）。

**同营有异**：DVA（Rhoda AI）同样主张原生因果预训练，但异步方案 Leapfrog 携带纯外推 rollout、且无语义 tokenizer 与 MoE 视频流；2.0 的差异 = 语义共享潜空间 + 稀疏 MoE + 每块闭环重接地 + 系统级加速。

| 维度 | LingBot-VA 1.0 | DVA | LingBot-VA 2.0 |
|---|---|---|---|
| 主干来源 | Wan2.2-5B 双向改造 | 原生因果从零 | 原生因果从零 |
| Tokenizer | 重建型 VAE | 通用视频潜空间 | 语义视觉-动作 tokenizer（状态-动作同空间） |
| 视频流 | Dense 5B | — | 稀疏 MoE 13B-A1.9B |
| 异步方案 | 朴素异步 + FDM 接地 | Leapfrog（纯外推） | Foresight（FDM 接地 + 每块闭环） |
| 采样/频率 | 视频 3 步 / 动作 10 步 | — | 蒸馏后 2/2 步，225 Hz |

## 局限与展望

**作者自陈**：① 规划器与策略分离训练、固定接口耦合——更紧的联合训练或可提升长时程一致性；② 潜动作空间学自被动视频——交互/强化信号可使其更锐利于控制；③ 预训练语料与稀疏主干继续扩大、具身覆盖超出双臂操作是自然下一步。

**我的批判性点评**：① 真机定量评测仅 4 任务且数值在图中（无逐任务表格），trial 数与方差未交代，统计显著性不明——对比 1.0 的 6 任务×20 trials 交替协议反而更透明；② ICL 仅为定性演示，缺未见任务成功率数字；③ 未报 LIBERO（1.0 报了 98.5），跨基准可比性减弱；④ 225 Hz 是“异步等效频率”（(1000/t_chunk)×K，K=32），不等于模型每秒做 225 次前向，阅读摘要时易误读；⑤ MCP 保留模式与 Foresight 的组合效应、规划器 done 判断的错误传播，均未见消融。

**展望与连接点**：Fast-WAM（“世界-动作模型需要测试期想象吗？”）正对着 MCP/Foresight 的必要性提问，是下一篇值得对照的工作；VLA 2.0 的“预测式动力学双查询蒸馏”与本页 MCP 同属“训练期用未来监督、推理期零开销”哲学；术语表已收“语义视觉-动作 tokenizer/潜动作/MCP/Foresight Reasoning”，“异步推理与 FDM 接地”词条的演进对照本页 Eq.29-30。

## 阅读疑问 Q&A

**Q：潜动作 \(\ell_t\) 与 1.0 的动作 chunk \(a_t\) 本质区别？** A：1.0 的 \(a_t\) 是真实低层动作按 VAE 时间下采样分组（可直接执行）；2.0 的 \(\ell_t\) 是从视频前后帧自监督学出的“变化描述”，无物理动作语义，故无标注网络视频也能产出。二阶段记号 \(a_t \equiv \ell_t\) 只是记号统一，机器人分支仍经 \(P_R\) 解码出真实 30 维动作。

**Q：为何不像 1.0 那样继续训练现成视频模型？** A：两个成本——双向→因果改造要靠稀缺机器人数据完成；重建型 VAE 的潜空间本不为控制服务。表 2 消融：仅换 tokenizer 一项，hor=3 Easy 就从 67.2 升到 92.0。

**Q：总参 15.3B 只激活 2.5B，是不是宣传话术？** A：MoE 的容量在“专家池可选”，推理付费的是激活部分；Fig 4 证明同墙钟损失追平 Dense-5B，即同训练成本换更大容量。真实成本是显存（13B 权重须常驻）。

**Q：规划器为何是独立 VLM 而非端到端？** A：长时程拆解需要现成的视觉-语言接地，从零学是浪费；解耦后两频率各跑（~2 Hz vs 控制环）。代价是接口固定、无法联合训练——作者也列为局限。

**Q：人视频为何能直接共训而非“先预训练再适配”？** A：潜动作空间让人/机转移在同一空间可比；共训使共享世界模型全程持续获益；运动 gap 由分域动作头吸收（Eq.26）。

**Q：225 Hz 到底什么意思？** A：Async Hz = (1000/t_chunk)×K，K=32 为每 chunk 低层步数；142 ms/chunk ≈ 7 chunk/s × 32 ≈ 225 等效低层指令/秒。是异步等效频率，不是模型前向频率。

**Q：MCP 为何在 50 fps 增益更大？** A：帧率越高相邻 chunk 越像，“抄外观”的近视监督越严重；MCP 的长时域监督正治此病（5k 步领先 29.7 分）。

**Q：与 DVA Leapfrog 的差异一句话？** A：Leapfrog 的异步流携带纯外推 rollout；Foresight 携带 FDM 接地缓存更新、以正在执行的动作为条件、每块被真观测覆写——开环草稿 vs 闭环草稿。

> 本页 Q&A 为活文档：读论文时的新疑问可追加至此节。
