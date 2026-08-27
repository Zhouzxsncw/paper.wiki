# 具身智能论文精读知识库

> 主仓库：[Zhouzxsncw/paper](https://github.com/Zhouzxsncw/paper) ｜ 更新：2026-08-27

本 wiki 是主仓库论文阅读笔记的**可视化速查层**：每篇论文按两层解读组织——**S3 入门层**（"问题 → 方法 → 实验 → 迁移"四层次框架，配自绘 mermaid 流程图）与 **S4 进阶层**（原图逐图解读、技术细节深入、扩展信息）。全文解读与术语口径以主仓库 md 为准。

## 论文清单

| 模型名 / 常用名 | 论文名称 | 主题 | 四字核心词 | 官方项目页 | 官方源码 | 深入解读 |
|---|---|---|---|---|---|---|
| [BeyondMimic](BeyondMimic%20-%20通用动作追踪与规划) | [BeyondMimic: From Motion Tracking to Versatile Humanoid Control via Guided Diffusion](https://arxiv.org/abs/2508.08241)（2025） | 全身运动控制 | 少即是多 | [beyondmimic.github.io](https://beyondmimic.github.io/) | [HybridRobotics/whole_body_tracking](https://github.com/HybridRobotics/whole_body_tracking) | [S4 原图解读](BeyondMimic%20-%20深入解读与原图) |
| [OmniXtreme](OmniXtreme%20-%20高动态人形机器人控制) | [OmniXtreme: Breaking the Generality Barrier in High-Dynamic Humanoid Control](https://arxiv.org/abs/2602.23843) | 全身运动控制 | 先学后落 | [extreme-humanoid.github.io](https://extreme-humanoid.github.io/) | [Perkins729/OmniXtreme](https://github.com/Perkins729/OmniXtreme) | [S4 原图解读](OmniXtreme%20-%20深入解读与原图) |
| [Animatronic Face](IROS24%20Face%20-%20语音驱动机器人表情系统) | [Driving Animatronic Robot Facial Expression From Speech](https://arxiv.org/abs/2403.12670)（IROS 2024） | 人机交互 | 舍肌取肤 | [animatronic-face-iros24](https://library87.github.io/animatronic-face-iros24/) | — | [S4 原图解读](IROS24%20Face%20-%20深入解读与原图) |
| [ACT](ACT%20-%20精细双臂操作) | [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://arxiv.org/abs/2304.13705)（RSS 2023） | 模仿学习 / 双臂精细操作 | 舍步取块 | [ALOHA / ACT 项目页](https://tonyzhaozh.github.io/aloha) | [tonyzhaozh/act](https://github.com/tonyzhaozh/act) | [S4 原图解读](ACT%20-%20深入解读与原图) |
| [Diffusion Policy](Diffusion%20Policy%20-%20视觉动作扩散策略) | [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137)（RSS 2023） | 模仿学习 / 视觉-动作策略 | 化噪为动 | [diffusion-policy.cs.columbia.edu](https://diffusion-policy.cs.columbia.edu/) | [real-stanford/diffusion_policy](https://github.com/real-stanford/diffusion_policy) | [S4 原图解读](Diffusion%20Policy%20-%20深入解读与原图) |
| [π0.5](pi0.5%20-%20开放世界泛化VLA) | [π0.5: a Vision-Language-Action Model with Open-World Generalization](https://arxiv.org/abs/2504.16054)（2025） | VLA / 开放世界泛化 | 借石攻玉 | [pi.website/blog/pi05](https://www.pi.website/blog/pi05) | [Physical-Intelligence/openpi](https://github.com/Physical-Intelligence/openpi) | [S4 原图解读](pi0.5%20-%20深入解读与原图) |
| [LingBot-VLA 1.0](LingBot-VLA%201.0%20-%20实用型大规模真机VLA) | [A Pragmatic VLA Foundation Model](https://arxiv.org/abs/2601.18692)（2026） | VLA / 大规模真机预训练 | 聚量铸效 | [technology.robbyant.com/lingbot-vla](https://technology.robbyant.com/lingbot-vla) | [robbyant/lingbot-vla](https://github.com/robbyant/lingbot-vla) | [S4 原图解读](LingBot-VLA%201.0%20-%20深入解读与原图) |
| [LingBot-VLA 2.0](LingBot-VLA%202.0%20-%20从基座到应用的实用VLA) | [From Foundation to Application: Improving VLA Models in Practice](https://arxiv.org/abs/2607.06403)（2026） | VLA / 全身控制与预测式动力学 | 推演御变 | [technology.robbyant.com/lingbot-vla-v2](https://technology.robbyant.com/lingbot-vla-v2) | [robbyant/lingbot-vla-v2](https://github.com/robbyant/lingbot-vla-v2) | [S4 原图解读](LingBot-VLA%202.0%20-%20深入解读与原图) |
| [LingBot-VA 1.0](LingBot-VA%201.0%20-%20自回归视频动作世界模型) | [Causal World Modeling for Robot Control](https://arxiv.org/abs/2601.21998)（2026） | 世界模型 / 视频-动作统一建模 | 先想后动 | [technology.robbyant.com/lingbot-va](https://technology.robbyant.com/lingbot-va) | [robbyant/lingbot-va](https://github.com/robbyant/lingbot-va) | [S4 原图解读](LingBot-VA%201.0%20-%20深入解读与原图) |
| [LingBot-VA 2.0](LingBot-VA%202.0%20-%20原生视频动作基座模型) | [Native Video-Action Pretraining for Generalizable Robot Control](https://arxiv.org/abs/2607.08639)（2026） | 世界模型 / 原生视频-动作预训练 | 舍借自铸 | [technology.robbyant.com/lingbot-va-v2](https://technology.robbyant.com/lingbot-va-v2) | [robbyant/lingbot-va](https://github.com/robbyant/lingbot-va) | [S4 原图解读](LingBot-VA%202.0%20-%20深入解读与原图) |

> 说明："—" 表示该论文无独立公开源码仓库（IROS24 Face 的项目页包含成果展示）；待解读论文完成后同样按此表格式补充。

## 通用页面

- [[项目概览|项目概览]]
- [[术语表：关键词与专业术语解读|术语表]]（跨论文术语白话解释，单一信息源）
- [[技术对比与综合分析|技术对比与综合分析]]
- [[工程实现指南|工程实现指南]]
