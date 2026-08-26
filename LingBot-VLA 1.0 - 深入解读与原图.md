# LingBot-VLA 1.0 - 深入解读与原图

> 本页为 S4 进阶层：原图逐图解读 + 技术细节深入 + 扩展信息。入门层见 [[LingBot-VLA 1.0 主页面|LingBot-VLA 1.0 - 实用型大规模真机VLA]]，全文解读见 [notes/Lingbot-VLA 1.0.md](https://github.com/Zhouzxsncw/paper/blob/main/notes/Lingbot-VLA%201.0.md)。

## 一、原图逐图解读

### Figure 1：模型总览

![Figure 1 Overview](images/LingBot-VLA/fig1-overview.jpg)

- **图展示什么**：LingBot-VLA 的整体范式——左侧为 9 种双臂构型的真机数据采集，中间为统一预训练（多视角图像 + 指令 → VLM 编码 → 动作专家生成动作块），右侧为下游迁移与多平台评测
- **怎么看**：注意"一个模型、多种身体"的流向——9 种本体的数据汇入同一个预训练模型，再分发到不同平台做少量后训练
- **支撑结论**：真机数据规模化 + 跨本体迁移是全文两大支柱，此图即论文主张的浓缩
- **易忽略细节**：指令标注管线（人工切片段 + Qwen3-VL 标指令）也画在此图中，说明作者把"数据标注质量"视为贡献的一部分

### Figure 2：预训练数据集可视化

![Figure 2 Dataset](images/LingBot-VLA/fig2-dataset.jpg)

- **图展示什么**：9 种双臂构型的实物与数据规模分布（AgiBot G1、AgileX、Galaxea R1Lite/R1Pro、Realman Rs-02、Leju KUAVO 4 Pro、Qinglong、ARX Lift2、Bimanual Franka）
- **怎么看**：各构型的臂自由度（6/7-DoF）、相机数量与安装位置（头部/腕部/第三视角）各不相同，这正是"跨本体"难度的来源
- **支撑结论**：20,000 小时数据的本体多样性是泛化能力的物质基础
- **易忽略细节**：构型涵盖轮式底盘与双足人形（KUAVO、Qinglong），但评测时底盘/腰部固定——即论文聚焦桌面双臂操作，移动能力不在本版范围内

### Figure 3：原子动作词云

![Figure 3a 训练集词云](images/LingBot-VLA/fig3a-wordcloud.jpg)

![Figure 3b 基准词云](images/LingBot-VLA/fig3b-wordcloud.jpg)

- **图展示什么**：(a) 预训练数据集、(b) GM-100 测试集中出现频率最高的原子动作（如 pick、place、pour 等）
- **怎么看**：对比两张图的头部词汇分布差异
- **支撑结论**：**测试集约 50% 的原子动作不在训练集 top-100 高频动作之列**——这不是"背题式"评测，而是真考泛化
- **易忽略细节**：这个词云本身就是评测可信度的证据，审稿人最关心的"训练/测试分布泄漏"问题被显式量化了

### Figure 4：训练吞吐量对比

![Figure 4a Qwen2.5-VL-3B-π](images/LingBot-VLA/fig4a-throughput.jpg)

![Figure 4b PaliGemma-3B-pt-224-π](images/LingBot-VLA/fig4b-throughput.jpg)

- **图展示什么**：在 Libero 数据、π 式架构、batch=32 的统一条件下，本代码库 vs OpenPI / StarVLA / Dexbotic 的 samples/s，覆盖 8/16/32/128/256 GPU，并画出理论线性扩展线
- **怎么看**：纵轴吞吐越高越好；曲线贴近虚线（理论上限）说明扩展效率高
- **支撑结论**：两种 VLM backbone 设置下均全面最快，8 GPU 达 261 samples/s，领先 1.5~2.8×；且随 GPU 数增加近线性扩展
- **易忽略细节**：为公平对比，作者在**自己的代码库里复现了两种 backbone**（因各库 VLM 实现不同）；StarVLA/Dexbotic 用 ZeRO、OpenPI 用 DDP、本文用 FSDP2，均为可比策略

### Figure 5：数据 Scaling 曲线

![Figure 5a Progress Rate](images/LingBot-VLA/fig5a-scaling-time.jpg)

![Figure 5b Success Rate](images/LingBot-VLA/fig5b-scaling-embodiment.jpg)

- **图展示什么**：预训练数据从 3,000 小时扩到 20,000 小时，25 个代表任务上的 (a) PS 与 (b) SR 变化，含三平台（AgiBot G1、AgileX、Galaxea R1Pro）分平台曲线与总体曲线
- **怎么看**：横轴数据时长、纵轴指标；看曲线斜率是否衰减
- **支撑结论**：SR/PS **持续稳定上升、20,000 小时处仍无饱和迹象**——这是首个真机 VLA 数据 scaling 的实证证据；三条分平台曲线与总体趋势一致，说明规律非单一平台特有
- **易忽略细节**：scaling 实验在 25 任务子集上做（成本权衡），不是全量 100 任务；曲线外推暗示"继续堆数据还有效"，但论文未承诺 20,000 小时之外的验证

### Figure 6：后训练数据效率

![Figure 6 Data Efficiency](images/LingBot-VLA/fig6-data-efficiency.jpg)

- **图展示什么**：AgiBot G1 上 8 个代表任务，随每任务后训练演示数（0→130 条）变化的 PS/SR 曲线，LingBot-VLA vs π0.5
- **怎么看**：找两条曲线的相对位置与间距变化
- **支撑结论**：**LingBot-VLA 用 80 条/任务即超过 π0.5 用满 130 条**；且数据越多差距越大——预训练规模优势在下游持续兑现
- **易忽略细节**：这说明大规模预训练不只抬上限，还**降低下游适配成本**（pragmatic 的题中之义）

## 二、技术细节深入

### Flow Matching 目标（公式 1-4）

联合序列 \([O_t, A_t]\)，其中观测 \(O_t=[I_t^1,I_t^2,I_t^3,T_t,s_t]\)（三视图 token + 指令 + 状态），动作块 \(A_t=[a_t,\dots,a_{t+49}]\)。对 flow 时间步 \(s\in[0,1]\)，在噪声 \(\epsilon\) 与真值间线性插值 \(A_{t,s}=sA_t+(1-s)\epsilon\)，动作专家 \(v_\theta\) 回归理想向量场：

\[\mathcal{L}_{FM}=\mathbb{E}\,\|v_\theta(A_{t,s},O_t,s)-(A_t-\epsilon)\|^2\]

与扩散模型的 ε/score 预测相比，flow matching 的概率路径是直线，采样步数可更少、轨迹更平滑，适合实时连续控制。

### 块状因果注意力

序列切成三块：[三视图+指令]、[状态]、[动作块]。块间因果（后块可见前块）、块内双向。作用：动作专家拿到全部观测上下文，同时防止未来动作 token 泄漏进观测表征。该设计直接沿用 π0。

### 深度蒸馏（公式 5）

三视角各配一组 learnable queries \(Q_t^i\)，过 VLM 后经投影层（cross-attention 做维度对齐）与 LingBot-Depth 的深度 token \(D_t\) 对齐：

\[\mathcal{L}_{distill}=\mathbb{E}_{Q_t}\,|\mathrm{Proj}(Q_t)-D_t|\]

要点：**推理时不需要深度相机/深度模型**——几何知识在训练期被"压"进 VLM 表征。消融显示 w/ depth 平均 SR 16.87% vs w/o 16.20%，RoboTwin 随机化场景增益更大（+1.34%）。

### 训练效率三板斧

1. **FSDP + action expert 专属 shard groups**：动作专家参数量小、更新频繁，单独分组避免与 VLM 一起过度分片造成通信浪费（借鉴 VeOmni HSDP）
2. **FlexAttention**：块状因果掩码本质是稀疏注意力，FlexAttention 以编译方式跳过无效计算
3. **混合精度策略**：归约 fp32（数值稳定）+ 存储/通信 bf16（带宽减半）

### 评测协议要点（可复用清单）

- 每任务 150 条原始遥操作轨迹 → 按质量排序留 **130 条**（完成度/平滑度/协议遵守）
- **machine-task pairing**：所有模型在采数所用的同一台物理机器人上依次测试，随机顺序，消除硬件个体差异
- 统一后训练超参：batch size 256、epochs 20
- 终止条件：连续 3 个子任务失败或发生安全事件（碰撞）；全程 rosbag 录像开源可复核
- 双指标：SR（3 分钟限时全流程）+ PS（子任务检查点部分计分）

## 三、扩展信息

### 定位与差异

- **vs π0.5**：同属 VLA 基座路线但哲学不同——π0.5 靠异构数据（97.6% 非目标机器人）+ 高层子任务推理换泛化；LingBot-VLA 靠**纯真机数据规模**（20,000 小时）+ 训练工程效率。LingBot-VLA 的块状注意力直接沿用 π0 设计
- **vs GR00T N1.6**：GR00T 在 Galaxea R1Pro 上逼近 π0.5，因其预训练含大量 R1Pro 数据——印证"预训练数据与下游本体重合度"直接决定表现，也反衬 LingBot-VLA 在四个平台**全面**领先的含金量
- **"Pragmatic" 的含义**：不追求最花哨的架构，而是把数据规模、评测严谨性、训练成本这三件工程实事做到位

### 局限

- 绝对成功率仍低（最佳 16.87%）：GM-100 任务难度高 + 泛化性评测刻意让 50% 测试动作脱离训练高频区，但这提醒"离好用还很远"
- 仅覆盖双臂桌面操作（底盘固定）；作者明确说未来要纳入单臂与移动机器人数据
- Scaling 实验限于 25 任务子集；1.5~2.8× 吞吐加速依赖"π 式架构 + Libero"的特定对比设置

### 连接点

- [[π0.5|pi0.5 - 开放世界泛化VLA]]：对照阅读的最佳搭档——一个回答"数据从哪来、怎么用"，一个回答"数据堆多大规模、怎么高效训练"
- [[Diffusion Policy|Diffusion Policy - 视觉动作扩散策略]]：生成式动作建模的起点；本文 Flow Matching 是其后继路线
- [[术语表|术语表]]：MoT、GM-100、PS 等术语释义
- **GM-100 与全部评测录像开源**：对想自建真机基准的团队是现成模板（任务规格 + 物料清单 + 数据质控流程）
