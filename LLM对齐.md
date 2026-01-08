RLHF

### **RLHF (人类反馈强化学习)**

#### 核心论文

- **InstructGPT** (2022)
    - 论文：_Training language models to follow instructions with human feedback_
    - 作者：OpenAI
    - 发布：2022年3月

#### 三阶段流程

1. **SFT (Supervised Fine-Tuning)**
    - 人类标注高质量示例
    - 微调预训练模型
2. **奖励模型训练**
    - 人类对多个输出排序
    - 训练Reward Model预测人类偏好
3. **PPO强化学习**
    - 用奖励模型优化策略
    - 保持与原模型KL散度约束

#### 关键发现

- 1.3B的InstructGPT > 175B的GPT-3（人类偏好）
- 对齐比规模更重要

#### 后续改进

- **Constitutional AI** (Anthropic, 2022)
    - 论文：_Constitutional AI: Harmlessness from AI Feedback_
    - 创新：用AI反馈替代部分人类反馈
    - 减少有害输出
- **DPO** (Direct Preference Optimization, 2023)

- 论文：_Direct Preference Optimization: Your Language Model is Secretly a Reward Model_
- 创新：跳过奖励模型，直接优化偏好
- 优势：更简单、更稳定

#### 应用

- ChatGPT、Claude、Bard等所有对话模型
- GitHub Copilot
- 内容审核模型