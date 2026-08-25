# π0.5：深入解读与原图（S4）

> S3 主页面：[[π0.5 主页面|pi0.5 - 开放世界泛化VLA]] ｜ 全文解读：[notes/pi05.md](https://github.com/Zhouzxsncw/paper/blob/main/notes/pi05.md)
> 本页内容：论文原图逐图解读 → 技术细节深入 → 扩展信息

## 一、原图逐图解读

### Fig 1：概念总览——知识从四面八方汇入一个模型

![fig1-concept](images/pi05/fig1-concept.jpg)

图中 π0.5 处于中心，四路知识源汇入：**其他机器人**（other robots）的动作数据、**高层子任务预测**（high-level subtask prediction）、**口头指令**（verbal instructions）、**网页数据**（web data）。右侧展示成果：移动操作机器人在全新家庭清理厨房/卧室，执行 10-15 分钟的多阶段任务。

读图要点：这张图是全文论点的浓缩——泛化不是来自"更多同款数据"，而是来自**异构知识的结构化转移**。注意四路数据源恰好对应模型内部的不同能力层（低层动作 vs 高层语义），这是后文消融实验（Fig 10/13）的设计依据。

图表来源：[notes/pi05.md:33-41](https://github.com/Zhouzxsncw/paper/blob/main/notes/pi05.md#L33-L41)

### Fig 3：模型总览——两阶段训练 + 分层推理

![fig3-overview](images/pi05/fig3-overview.jpg)

左半部分是训练的两阶段：**预训练**把全部数据源（多平台机器人 + HL 子任务预测 + 网页数据）统一成离散 token（FAST tokenizer）做 next-token prediction；**后训练**加入 flow matching 动作专家，专攻移动操作。右半部分是推理：模型先输出高层子任务（文本），再以子任务为条件经动作专家输出连续动作块。

读图要点：
- 预训练用离散 token 是因为"简单、可扩展、训练快"（FAST 压缩让动作 token 数大减）；但离散动作推理要自回归逐 token 解码，实时性差——所以后训练才加 flow matching 动作专家。这是"**训练表示**与**推理表示**解耦"的典型设计
- 高低层推理共用同一套权重（高层走文本头，低层走动作专家），与"VLM 规划器 + 独立低层策略"的双模型方案形成对照（见 Fig 13 的 GPT-4 消融）

图表来源：[notes/pi05.md:53-57](https://github.com/Zhouzxsncw/paper/blob/main/notes/pi05.md#L53-L57)

### Fig 4：数据源实例——五类任务长什么样

![fig4-data-sources](images/pi05/fig4-data-sources.jpg)

逐格展示各类训练样本：MM（移动操作机器人做家务）、ME（固定臂在多家庭环境）、CE（实验室桌面跨本体）、HL（给定总指令预测下一子任务）、WD（图像描述/问答/物体定位）。底部标注预训练与后训练的数据配比差异：后训练加入 VI（口头指令），并剔除 CE，聚焦移动操作与多样环境。

读图要点：HL 那一格最有意思——输入是机器人视角图像 + 总任务"清理卧室"，输出是一句子任务文本"整理毯子"。这本质是把**规划问题降维成序列预测问题**，让高层推理也能用模仿学习获得。

图表来源：[notes/pi05.md:94-98](https://github.com/Zhouzxsncw/paper/blob/main/notes/pi05.md#L94-L98)

### Fig 8：环境数量 scaling——泛化鸿沟如何被填平

![fig8-location-scaling](images/pi05/fig8-location-scaling.jpg)

横轴是移动操作数据覆盖的地点数（3→12→22→53→82→104），纵轴是四个测试任务（dishes in sink / items in drawer / laundry basket / make bed）的平均进度。性能随地点数单调上升；**绿色虚线/柱**是"直接在测试家庭数据上训练"的 oracle 基线——104 地点模型在没见过测试家庭的情况下追平了它。两个浅色柱是不用联合训练配方的对照：即使用测试家庭数据训练（浅绿），或只用 104 地点 MM 数据（浅黄），性能都显著更差。

读图要点：这张图回答"泛化到底靠什么"——不是靠见过测试环境，而是靠**配方**（异构联合训练）× **多样性**（环境数）两者相乘。浅黄柱尤其说明问题：同样的 104 地点数据，没有预训练配方加持就发挥不出来。

图表来源：[notes/pi05.md:177-192](https://github.com/Zhouzxsncw/paper/blob/main/notes/pi05.md#L177-L192)

### Fig 10：训练配方消融——哪种数据最不能少

![fig10-recipe-ablation](images/pi05/fig10-recipe-ablation.jpg)

在模拟家庭上评测四个消融变体（no WD / no ME / no CE / no ME or CE）。结论：去掉任一跨本体数据源（ME 或 CE）都显著掉分，两者都去掉掉得更多；去掉网页数据（no WD）在这组端到端任务上差异不显著。

读图要点：必须结合 Fig 11 一起读——WD 在端到端任务上"看不见"，但在**OOD 物体的语言跟随**和**高层子任务推理**（Fig 13）上影响巨大。网页数据的作用不是"教动作"，而是"教认知"。这也是论文消融设计的精细之处：**不同数据源喂不同能力层，要看对层的评测才看得清**。

图表来源：[notes/pi05.md:204-232](https://github.com/Zhouzxsncw/paper/blob/main/notes/pi05.md#L204-L232)

### Fig 13：高层推理消融——谁最适合当"大脑"

![fig13-high-level](images/pi05/fig13-high-level.jpg)

低层全部固定为完整 π0.5，只换高层来源：完整 π0.5（最佳，甚至超过人类 oracle）、implicit HL（运行时不做高层推理但训练含子任务数据，第二好）、no VI / no WD（去掉对应数据后明显变差）、no HL（训练也没有高层数据，更差）、GPT-4 zero-shot（最差）。

读图要点：
- **π0.5 > 人类 oracle**：人类给出的子任务未必匹配低层策略的"口味"，而端到端联合训练的高层与低层互相适配
- **implicit HL 第二好**：即便不显式推理，光在训练数据里混入子任务预测样本就能带来大部分收益——子任务数据在**隐式地教模型任务结构**
- **GPT-4 垫底**：通用大模型不懂这个低层策略"听得懂、做得到"什么，高层必须用机器人数据适配——这是"大模型不能即插即用当机器人规划器"的实证

图表来源：[notes/pi05.md:245-270](https://github.com/Zhouzxsncw/paper/blob/main/notes/pi05.md#L245-L270)

## 二、技术细节深入

1. **离散 + 连续双动作表示的联合损失**：\(\mathbb{E}[H(x_{1:M}, f^\ell_\theta) + \alpha\|\omega - a - f^a_\theta(a^{\tau,\omega}, o, \ell)\|^2]\)，第一项是文本/FAST token 的交叉熵，第二项是 flow matching 向量场回归。预训练阶段 α=0（纯离散），后训练 α=10.0。注意力掩码确保两种动作表示互不可见，避免信息泄漏（见附录 E Fig 18）。
2. **架构规模**：VLM backbone 用 PaliGemma 初始化（2B，width 2048 / depth 18）；动作专家仅 300M（width 1024），类似 MoE 的专家分支，信息从 VLM 单向流向动作专家。
3. **动作块参数**：H=49（即 50 步动作块）、动作维度 d=18-19（关节+夹爪+底盘速度+升降）、50Hz 控制、推理 10 步 flow matching 积分。本体状态离散化后当文本 token 输入。
4. **时间步采样**：不用均匀采样 τ，而用偏向低时间步的 Beta 分布 \(p(\tau)=\text{Beta}(\frac{s-\tau}{s}; 1.5, 1)\)（s=0.999）——低 τ 接近干净动作，是推理末段的精度关键区。
5. **数据工程细节**：所有动作归一化到 [-1,1]（各数据集 1%/99% 分位数）；动作空间按最大数据集零填充对齐；prompt 里加 `<control mode> joint/end effector` 区分控制模式；预训练 280k 步 + 后训练 80k 步。
6. **VI 数据采集方式**：专家用户用语言"遥操作"——低层策略已训好后，人类一步步发子任务指令驱动真机器人完成任务，录下"好的高层决策序列"。仅占高层移动操作样本的 11%，却是高层性能的关键（no VI 显著掉分）。
7. **与 chain-of-thought 的关系**：形式上同为"先输出中间文本再输出答案"，但两点不同——高层推理频率低于低层动作推理；子任务空间受训练标注约束，不是自由发挥。论文将其定位为"更像 test-time compute"。

## 三、扩展信息

1. **开源情况**：模型与训练代码未完全开源，但官方 [openpi 仓库](https://github.com/Physical-Intelligence/openpi)提供了 π0/π0.5 的 checkpoint 与微调框架（含 π05_droid 等基座权重），可在自己的机器人上微调；FAST action tokenizer 单独开源（physical-intelligence/fast-action-tokenizer）。
2. **时间线定位**：π0（2024.10，flow matching VLA）→ π0-FAST（FAST tokenizer，证明离散 token 训练比纯扩散省算力）→ π0.5（2025.4，异构联合训练 + 高层推理）。库内 ACT/DP（2023）是这条动作生成路线的源头。
3. **"97.6%"的含义**：第一阶段训练中 97.6% 的样本不来自目标移动机器人。这个数字是"借石攻玉"的量化证据——也提示：目标域数据占比极低时，**数据配比与知识路由设计比单纯扩采更重要**。
4. **局限性（作者自述）**：特殊把手/难开的柜子仍会卡住；手臂遮挡导致部分可观测问题（如该擦的污渍被自己挡住）；高层推理偶尔"走神"（反复开关同一个抽屉）；上下文窗口有限，缺跨房间记忆；能处理的 prompt 复杂度受训练标注限制。
5. **与库内主线的呼应**：π0.5 的分层设计是"解耦"主线的又一例——高层/低层解耦后，各自吃最适合自己的数据；与 OmniXtreme"先学后落"的两阶段、BeyondMimic"学习与规划分离"异曲同工。
