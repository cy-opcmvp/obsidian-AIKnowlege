Large Language Models
[[🔬 前沿研究层]]

GPT-4/LLaMA/Claude

#### 技术演进时间线

**预训练时代前夜（2013-2017）**

**2013年 - 词嵌入**

- **Word2Vec**
    - 论文：_Efficient Estimation of Word Representations in Vector Space_
    - 作者：Tomas Mikolov et al. (Google)
    - 突破：将词映射到连续向量空间
    - 方法：CBOW、Skip-gram
    - 影响：开启词嵌入时代

**2014年 - 上下文无关嵌入**

- **GloVe**
    - 论文：_GloVe: Global Vectors for Word Representation_
    - 作者：Jeffrey Pennington et al. (Stanford)
    - 方法：基于全局词共现统计

**Transformer时代（2017-2018）**

**2017年 - 注意力革命**

- **Transformer**
    - 论文：_Attention Is All You Need_
    - 作者：Ashish Vaswani et al. (Google Brain)
    - 会议：NIPS 2017
    - 引用：超过12万次（AI历史上引用最多的论文之一）
    - 突破：完全基于注意力机制，抛弃RNN/CNN
    - 创新：Multi-Head Attention、Positional Encoding
    - 影响：改变整个AI领域，不仅是NLP

**预训练语言模型时代（2018-2019）**

**2018年 - 双向理解**

- **BERT**
    - 论文：_BERT: Pre-training of Deep Bidirectional Transformers_
    - 作者：Jacob Devlin et al. (Google AI)
    - 发布：2018年10月
    - 突破：双向预训练，Masked Language Model
    - 规模：BERT-Base (110M参数)、BERT-Large (340M参数)
    - 影响：刷新11项NLP任务SOTA
    - 训练数据：BooksCorpus + 英文维基百科（33亿词）

**2018年 - 生成式预训练**

- **GPT (GPT-1)**
    - 论文：_Improving Language Understanding by Generative Pre-Training_
    - 作者：Alec Radford et al. (OpenAI)
    - 参数：117M
    - 方法：单向自回归语言模型
    - 训练数据：BooksCorpus（7000本书）

**2019年 - 规模提升**

- **GPT-2**
    - 论文：_Language Models are Unsupervised Multitask Learners_
    - 作者：Alec Radford et al. (OpenAI)
    - 发布：2019年2月
    - 参数：1.5B（最大版本）
    - 训练数据：WebText（800万网页，40GB文本）
    - 争议：最初因"过于危险"拒绝开源
    - 能力：零样本迁移学习
- **RoBERTa**
    - 论文：_RoBERTa: A Robustly Optimized BERT_
    - 作者：Yinhan Liu et al. (Facebook AI)
    - 改进：更多数据、更长训练、动态Mask
- **ALBERT**
    - 论文：_ALBERT: A Lite BERT_
    - 作者：Zhenzhong Lan et al. (Google)
    - 创新：参数共享，减少参数量
- **XLNet**
    - 论文：_XLNet: Generalized Autoregressive Pretraining_
    - 作者：Zhilin Yang et al. (CMU + Google)
    - 创新：排列语言模型，结合双向和自回归

**大模型时代（2020-至今）**

**2020年 - GPT-3震撼**

- **GPT-3**
    - 论文：_Language Models are Few-Shot Learners_
    - 作者：Tom Brown et al. (OpenAI)
    - 发布：2020年5月
    - 参数：175B（1750亿）
    - 训练数据：570GB文本（Common Crawl、WebText2、Books等）
    - 训练成本：约460万美元
    - 突破：In-Context Learning（上下文学习），Few-Shot能力
    - 影响：证明"规模定律"，大力出奇迹
- **T5**
    - 论文：_Exploring the Limits of Transfer Learning with T5_
    - 作者：Colin Raffel et al. (Google)
    - 创新：统一Text-to-Text框架
    - 规模：最大11B参数
    - 数据集：C4 (Colossal Clean Crawled Corpus)

**2021年 - 多语言与代码**

- **DALL-E (文生图LLM)**
    - 论文：_Zero-Shot Text-to-Image Generation_
    - 作者：OpenAI
    - 参数：12B
    - 能力：文本生成图像
- **Codex**
    - 论文：_Evaluating Large Language Models Trained on Code_
    - 作者：OpenAI
    - 基于：GPT-3微调
    - 应用：GitHub Copilot
    - 训练数据：GitHub公开代码
- **Megatron-Turing NLG**
    - 机构：Microsoft + NVIDIA
    - 参数：530B
    - 当时最大的模型

**2022年 - 对话与对齐**

- **ChatGPT (GPT-3.5)**
    - 发布：2022年11月30日
    - 基础模型：GPT-3.5-turbo
    - 技术：SFT (Supervised Fine-Tuning) + RLHF
    - 影响：5天用户破100万，2个月破1亿（史上最快）
    - 历史意义：将AI带入大众视野
- **InstructGPT**
    - 论文：_Training language models to follow instructions with human feedback_
    - 作者：OpenAI
    - 发布：2022年3月
    - 创新：RLHF（人类反馈强化学习）对齐人类意图
    - 发现：1.3B的InstructGPT比175B的GPT-3更符合人类偏好
- **PaLM**
    - 论文：_PaLM: Scaling Language Modeling with Pathways_
    - 作者：Google
    - 参数：540B
    - 特点：多任务、多语言
- **LaMDA**
    - 论文：_LaMDA: Language Models for Dialog Applications_
    - 作者：Google
    - 专注：开放域对话

**2023年 - 开源崛起**

- **LLaMA**
    - 论文：_LLaMA: Open and Efficient Foundation Language Models_
    - 作者：Hugo Touvron et al. (Meta AI)
    - 发布：2023年2月
    - 规模：7B、13B、33B、65B
    - 突破：证明小模型也能高性能（13B超越GPT-3）
    - 训练数据：1.4T tokens（仅公开数据）
    - 影响：引发开源LLM浪潮
- **LLaMA 2**
    - 发布：2023年7月
    - 规模：7B、13B、70B
    - 改进：上下文长度4096，商用友好协议
    - 能力：接近GPT-3.5
- **GPT-4**
    - 发布：2023年3月14日
    - 技术报告：_GPT-4 Technical Report_
    - 参数：未公开（传闻1.76T，混合专家模型）
    - 突破：多模态（文本+图像输入）
    - 性能：通过律师资格考试（前10%）、SAT数学（89%）
    - 特点：更安全、更可控、幻觉更少
- **Claude (Anthropic)**
    - Claude 1: 2023年3月
    - Claude 2: 2023年7月（100K上下文）
    - Claude 3: 2024年3月（Haiku、Sonnet、Opus三个版本）
    - 特点：Constitutional AI、长上下文、安全性高
- **PaLM 2**
    - 发布：2023年5月（Google I/O）
    - 改进：更强多语言、推理、编码能力
    - 应用：Bard、Duet AI
- **开源生态爆发**：
    - **Vicuna** (基于LLaMA微调)
    - **Alpaca** (Stanford)
    - **Falcon** (阿联酋)
    - **MPT** (MosaicML)
    - **ChatGLM** (清华智谱)
    - **通义千问** (阿里)
    - **文心一言** (百度)

**2024年 - 竞争白热化**

- **Gemini** (Google)
    - 发布：2023年12月
    - 版本：Nano、Pro、Ultra
    - 特点：原生多模态，从头训练
    - Gemini 1.5: 2024年2月（100万token上下文）
- **Claude 3.5 Sonnet**
    - 发布：2024年6月
    - 特点：超越GPT-4的性能，成本更低
- **GPT-4o**
    - 发布：2024年5月
    - 突破：原生音频输入输出，实时对话
    - 特点：更快、更便宜、多模态
- **LLaMA 3**
    - 发布：2024年4月
    - 规模：8B、70B（405B训练中）
    - 性能：70B接近GPT-4
- **DeepSeek-V2**
    - 发布：2024年5月（中国）
    - 参数：236B（混合专家模型）
    - 特点：开源、性能强、成本低

#### Scaling Laws（缩放定律）

- **Kaplan论文** (2020): _Scaling Laws for Neural Language Models_
    - 发现：性能与模型大小、数据量、计算量呈幂律关系
- **Chinchilla论文** (2022): _Training Compute-Optimal LLMs_
    - 发现：多数模型训练不足，应增加数据而非只增大模型
    - Chinchilla (70B) 比 Gopher (280B) 性能更好

#### 训练技术演进

- **混合精度训练** (2017): FP16 + FP32
- **梯度累积**: 模拟大batch
- **ZeRO** (2020): 微软DeepSpeed，减少内存占用
- **FlashAttention** (2022): 加速注意力计算
- **混合专家模型 (MoE)**: GPT-4、Mixtral

#### 评估基准

- **GLUE**: 通用语言理解
- **SuperGLUE**: 更难版本
- **MMLU**: 多任务语言理解（57个任务）
- **HumanEval**: 代码生成（OpenAI）
- **BBH**: 大模型推理基准
- **MT-Bench**: 多轮对话评估

#### 应用场景

- **对话系统**: ChatGPT、Claude、Bard
- **代码助手**: GitHub Copilot、Cursor、Codeium
- **内容创作**: 写作、翻译、总结
- **教育辅导**: Khan Academy、Duolingo Max
- **客服**: 智能问答、工单处理
- **搜索增强**: Bing Chat、Perplexity
- **办公助手**: Microsoft 365 Copilot、Notion AI