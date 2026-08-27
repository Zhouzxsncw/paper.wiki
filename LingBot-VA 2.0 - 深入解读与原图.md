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

## 技术细节深入

**视频-动作统一目标（Eq.5-8）**：沿用 1.0 的两阶段分解，但写成分离的双流 flow matching 损失 \(\mathcal{L}_{\mathrm{VA}} = \mathcal{L}_{\mathrm{vid}} + \lambda_{\mathrm{act}}\mathcal{L}_{\mathrm{act}}\)（Eq.6-7）：视频专家预测下一潜变量、动作专家对预测转移做逆动力学（Eq.8）。动作 chunk 定义为两个相邻视觉潜变量之间的原始动作块（\(a_t = u_{tf_t:(t+1)f_t-1}\)）。

**MoE 路由（Eq.15-19）**：sigmoid 门控打分 → 组限 top-k（先选组再组内选专家，带仅用于选择的校正偏置 \(b\)）→ 归一化权重乘缩放因子 \(\gamma\) → 共享专家 + 路由专家加权求和。负载均衡不用辅助损失，走 Loss-Free Balancing：每步按专家实际负载 \(c_i\) 更新偏置 \(b_i\)（Eq.19），不向扩散目标注入平衡梯度。主配置 \(N_e=128, k=8\)。

**架构参数**：30 层因果 DiT；潜空间 96 通道、视频 patch 1×2×2；视频隐维 2048，联合注意力在 3072 维空间（24 头×128）；动作流隐维 768、30 维统一动作空间（分位数归一化、缺维零填+掩码）；文本走 UMT encoder（4096 维×512 token）cross-attention；两模态独立时间步条件。参数量：视频主干 ≈13.0B/激活 1.9B，动作 ≈0.6B，MCP ≈1.7B，合计 ≈15.3B/激活 ≈2.5B。

**训练配方**：全程 rectified flow；时间步偏移分模态（图像 2、网络视频 2、机器人视频-动作 5、MCP 分支 10、动作 1）；文本 10% drop 供 CFG；**Muon**（2×10⁻³，块内 2D 矩阵）+ **AdamW**（1×10⁻⁴，其余）混合优化；2000 步线性预热后恒定；chunk 大小训练时 1-4 随机重采样、注意力窗口 1-64 随机（评测用 chunk=2、窗口 64）；p=0.5 的扩散 forcing 式上下文加噪抗暴露偏差；FSDP 全参分片 + bf16。

**数据配方**：通用图/视频复用 LingBot-Video 语料；机器人数据在 1.0 六源（AgiBot/RoboMind/InternData-A1/OXE+DROID/UMI/RoboCOIN）基础上加数千小时内部演示，并用 Qwen3.5-397B 统一重标注；第一视角人类语料数千小时、65.4k episodes、600+ 操作员、3.0k+ 场景-任务组合，手部标注为双手 6-DoF 根位姿 + 每手 22 关节角，人手按虚拟平行夹爪（拇指一侧、四指一侧）折算成功能性开度。

**一致性蒸馏（Eq.31-32）**：冻结后训练模型为师，离散化 \(s\) 网格，师走一步 Euler、生（带 EMA 目标网络）在相邻两点预测须一致（平方 ℓ₂）；视频与动作专家各从 5/10 步蒸到 **2 步**。

**FDM 接地损失（Eq.30）vs 视频损失（Eq.6）的差别**：前者条件含已执行动作 \(a_{\le t}\)、后者只含 \(a_{<t}\)——一字之差把视频专家从"预测下一帧"变成"当前转移的真正前向动力学"，与异步推理时式（Eq.29）的条件精确匹配。

## 扩展信息

**定位**：与 DVA（Rhoda AI）同属"原生因果视频-动作预训练"阵营，共同反对改造双向视频生成器；2.0 的差异点在语义视觉-动作 tokenizer（状态与动作同空间）与稀疏 MoE 视频流（动作流保 dense 稳控制）。与 Motus、DreamZero 的分别：前者靠统一潜动作世界模型、后者靠联合流预测，2.0 靠"原生栈 + 分层规划 + 系统级加速"打通真机实时部署。

**与 1.0 的演进线**：借来的主干（Wan2.2-5B）→ 自铸因果栈；重建型 VAE → 语义 tokenizer；同步/朴素异步 → Foresight Reasoning 接地异步；5/10 步采样 → 2 步蒸馏；单任务评测 → 分层规划长时程评测。思想骨架（两阶段分解、teacher forcing、FDM 接地）保持不变。

**局限（作者自陈）**：规划器与策略分离训练、接口固定；潜动作空间来自被动视频，缺交互/强化信号打磨；预训练语料与稀疏主干仍待扩大；具身覆盖限于双臂操作。

**连接点**：术语表新增"语义视觉-动作 tokenizer""潜动作（Latent Action）""多块预测 MCP""Foresight Reasoning"四词；"异步推理与 FDM 接地"词条的演进可对照本页 Eq.29-30。
