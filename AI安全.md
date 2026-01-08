对抗攻击/可解释性

#### 对抗攻击与防御

**对抗样本 (Adversarial Examples)**:

**发现 (2013)**:

- **论文**: _Intriguing properties of neural networks_
    - 作者：Christian Szegedy et al. (Google)
- **发现**: 微小扰动导致模型错误

**FGSM (2015)**:

- **论文**: _Explaining and Harnessing Adversarial Examples_
    - 作者：Ian Goodfellow et al.
- **方法**: 梯度符号攻击
- **公式**: x' = x + ε · sign(∇_x J(θ, x, y))

**PGD (2018)**:

- 论文：_Towards Deep Learning Models Resistant to Adversarial Attacks_
- 方法：投影梯度下降，多步迭代攻击

**物理世界攻击**:

- **对抗补丁**: 可打印的贴纸欺骗模型
- **对抗眼镜**: 戴上可躲避人脸识别

**防御方法**:

- **对抗训练**: 用对抗样本训练
- **认证防御**: 保证鲁棒性
- **输入变换**: 去噪、压缩

#### 模型可解释性

**特征重要性**:

**LIME (2016)**:

- 论文：_"Why Should I Trust You?" Explaining Predictions_
- 作者：Marco Ribeiro et al. (华盛顿大学)
- 方法：局部线性近似
- 应用：图像、文本、表格数据

**SHAP (2017)**:

- 论文：_A Unified Approach to Interpreting Model Predictions_
- 作者：Scott Lundberg, Su-In Lee
- 理论：Shapley值（博弈论）
- 优势：理论保证、一致性

**注意力可视化**:

- **Attention Heatmap**: Transformer注意力权重
- **GradCAM** (2017): 类激活映射
    - 论文：_Grad-CAM: Visual Explanations from Deep Networks_
    - 应用：CNN可视化

**概念激活向量 (TCAV)**:

- 论文：_Interpretability Beyond Feature Attribution_ (2018)
- 方法：用人类概念解释模型

#### AI偏见与公平性

**偏见来源**:

- 数据偏见：训练数据不平衡
- 历史偏见：反映社会歧视
- 算法偏见：模型放大偏见

**著名案例**:

- **COMPAS**: 犯罪再犯预测系统，种族偏见
- **Amazon招聘AI**: 歧视女性（2018年废弃）
- **人脸识别**: 深色皮肤识别准确率低

**公平性指标**:

- **人口统计平等** (Demographic Parity): P(Ŷ=1|A=0) = P(Ŷ=1|A=1)
- **机会均等** (Equal Opportunity): TPR相等
- **预测率平等** (Predictive Parity): PPV相等

**去偏方法**:

- **预处理**: 重采样、重权重
- **训练中**: 公平性约束

- **后处理**: 调整阈值

**论文**:

- _Fairness Through Awareness_ (2012)
- _Fairness Definitions Explained_ (2018)

#### 隐私保护

**联邦学习 (Federated Learning)**:

- **论文**: _Communication-Efficient Learning of Deep Networks_ (2017)
    - 作者：Google
- **原理**: 数据不离开本地，只传输模型更新
- **应用**: 手机键盘输入预测（Gboard）

**差分隐私 (Differential Privacy)**:

- **定义**: 增删一条数据，输出分布变化有界
- **方法**: 添加精心设计的噪声
- **应用**: 人口普查、医疗数据分析

**同态加密 (Homomorphic Encryption)**:

- 加密数据上直接计算
- 成本高，研究中

**安全多方计算 (MPC)**:

- 多方联合计算，不泄露各自数据

#### AI对齐问题

**目标**：让AI符合人类价值观

**挑战**:

- **规范问题**: 价值观难以精确定义
- **外部对齐**: AI目标与人类目标一致
- **内部对齐**: AI真实目标与表面目标一致

**方法**:

- **RLHF**: 人类反馈强化学习
- **Constitutional AI**: 用规则约束AI
- **红队测试**: 主动寻找漏洞

**组织**:

- **Anthropic**: 专注AI安全
- **OpenAI Alignment Team**
- **DeepMind Safety Team**
- **AI Safety Center** (UK政府, 2023)

#### 鲁棒性研究

**分布外泛化 (Out-of-Distribution)**:

- 测试数据与训练数据分布不同
- 模型性能下降

**数据漂移检测**:

- 监控输入分布变化
- 及时重训练