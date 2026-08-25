# ACT：低成本硬件学会精细双臂操作

> 元信息：Stanford + UC Berkeley + Meta（Tony Zhao、Sergey Levine、Chelsea Finn 等）｜ 2023 ｜ 主题：模仿学习 / 双臂精细操作 ｜ 状态：已解读 ｜ 四字核心词：**舍步取块**
> 完整解读：[notes/（ACT）Learning Fine-Grained Bimanual Manipulation with.md](https://github.com/Zhouzxsncw/paper/blob/main/notes/（ACT）Learning%20Fine-Grained%20Bimanual%20Manipulation%20with.md) ｜ 进阶：[[ACT - 深入解读与原图|S4 原图解读]]

## 解决了什么问题

两层难题叠加：

1. **硬件层**：精细操作（毫米级、接触丰富、闭环视觉反馈，如撬开调料杯盖、插电池）传统上依赖昂贵机器人和高精度传感器。能否让 <$20k 的廉价硬件做到？
2. **算法层**：模仿学习在精细域有两大天敌——**复合误差**（小错误随时间步积累，机器人漂出训练分布）和**人类数据的非平稳/多模态**（同一状态多种轨迹、演示中途停顿），单步策略学不会。

## 用了什么方法

两条腿走路，互相成就：

### ALOHA 硬件（<$20k 双臂遥操作平台）
- **主从式关节空间映射**：人拖动小臂 WidowX（leader，$3300），大臂 ViperX（follower，$5600×2）镜像关节角——不解逆运动学（IK），在奇异点附近也高带宽稳定
- 3D 打印"手柄剪刀"机构降低拖动阻力 + 橡皮筋配重；4 个普通网络摄像头（含双腕部相机）；50Hz 采集

### ACT 算法（Action Chunking with Transformers）
- **动作分块**：策略一次预测未来 k 步动作（\(\pi_\theta(a_{t:t+k}|s_t)\)），有效时域缩短 k 倍，复合误差被压制；同时天然容纳"停顿"等非马尔可夫行为
- **时间集成**：每步都查询策略，对同一时间步的重叠预测做指数加权平均（\(w_i=e^{-m i}\)），动作平滑且不引入偏差
- **CVAE 训练**：风格变量 z 吸收人类数据的多样性；测试时编码器丢弃、z=0 确定解码
- **Transformer 实现**：4 路图像经 ResNet18 展平 + 2D 位置编码，与关节角、z 一起进 transformer encoder，decoder 输出 k×14 维动作

```mermaid
flowchart TD
    A[人拖动 leader 臂<br/>50Hz 采集 50 条演示] --> B[CVAE 训练<br/>编码器: 动作序列+关节角 → z<br/>解码器: 图像+关节角+z → k 步动作]
    B --> C[推理: 编码器丢弃, z=0<br/>每步查询策略]
    C --> D[时间集成<br/>重叠 chunk 指数加权平均]
    D --> E[电机内 PID 跟踪<br/>目标关节位置]
    E -.闭环视觉反馈.-> C
```

图表来源：[notes/（ACT）...md:90-124](https://github.com/Zhouzxsncw/paper/blob/main/notes/（ACT）Learning%20Fine-Grained%20Bimanual%20Manipulation%20with.md#L90-L124)

```mermaid
graph LR
    H[人手拖动<br/>WidowX leader] -->|关节空间映射<br/>不解 IK| F[ViperX follower<br/>双臂 14 自由度]
    C4[4 个网络摄像头<br/>480×640 RGB] --> P[ACT 策略<br/>像素 → 动作]
    F -->|关节角| P
    P -->|k 步目标关节位置| F
```

图表来源：[notes/（ACT）...md:43-61](https://github.com/Zhouzxsncw/paper/blob/main/notes/（ACT）Learning%20Fine-Grained%20Bimanual%20Manipulation%20with.md#L43-L61)

## 实验如何证明有效

6 真机 + 2 仿真任务，每任务仅 50 条演示（约 10 分钟）：

| 任务 | ACT 成功率 | 最强基线（BeT） |
|---|---|---|
| Slide Ziploc（拉开密封袋） | 88% | 0% |
| Slot Battery（插电池） | 96% | 0% |
| Open Cup（撬杯盖） | 84% | 0% |
| Put On Shoe（穿鞋） | 92% | 0% |
| Thread Velcro（穿魔术贴） | 20% | 0% |

消融三连击：k=1（无分块）成功率 1% → k=100 达 44%；去掉 CVAE 在人类数据上 35.3% → 2%；50Hz 遥操作比 5Hz 快 62%（p<0.001）。

## 我能学到什么并迁移

- **舍步取块**：高频控制任务里"一次规划一段、边执行边修正"优于"想一步走一步"；action chunking 是通用插件（加装到 BC/VINN 上也大幅提升）
- **数据多模态就要用生成模型**：用 CVAE/扩散建模分布，而不是用回归学平均（平均动作 = 两头不靠）
- **廉价硬件 + 闭环学习可以赢昂贵硬件**：精度不够，反馈来凑
- **高频控制是被低估的变量**：5Hz→50Hz 让人类操作者都快 62%，何况策略

## 与其他论文的关系

- **Diffusion Policy**（待解读）：把 ACT 的 CVAE 换成扩散模型，同一条"生成式模仿"路线的下一代
- [[OmniXtreme - 高动态人形机器人控制|OmniXtreme]]：用"私教专家 + 蒸馏"解决多模态，与 ACT 的"生成模型直接学人"是两种思路
- [[BeyondMimic - 通用动作追踪与规划|BeyondMimic]]：潜空间扩散模型（LDM）同属"生成模型 = 动作生成器"谱系
- ALOHA 硬件本身孕育了 Mobile ALOHA / ALOHA 2 / π0 等后续工作
