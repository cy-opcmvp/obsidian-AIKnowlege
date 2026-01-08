分类/翻译/QA

#### 文本分类

**经典模型**：

- **TextCNN** (2014): _Convolutional Neural Networks for Sentence Classification_
- **LSTM分类器** (2015-2017)
- **BERT-based** (2018-): 微调BERT做分类

**应用**：

- 情感分析（商品评论）
- 垃圾邮件过滤
- 新闻分类
- 意图识别

#### 命名实体识别 (NER)

**方法演进**：

- **CRF** (2001): 传统方法
- **BiLSTM-CRF** (2015): 深度学习方法
- **BERT-CRF** (2019): 预训练+CRF

**应用**：

- 人名、地名、机构名提取
- 医疗实体识别（疾病、药物）
- 金融实体识别

#### 机器翻译

**演进历史**：

- **统计机器翻译 (SMT)** (1990s-2010s): Google Translate早期
- **Seq2Seq** (2014): _Sequence to Sequence Learning with Neural Networks_
- **Attention机制** (2015): Bahdanau Attention
- **Transformer** (2017): 彻底革新
- **预训练时代** (2019-): mBART、mT5

**现代方案**：

- **GPT-4、Claude**: 零样本翻译，质量接近人类
- **Google Translate**: 基于Transformer
- **DeepL**: 高质量翻译，欧洲语言优秀

#### 问答系统

**类型**：

- **抽取式QA**: SQuAD数据集，从文本中抽取答案
    - 模型：BERT、RoBERTa、ALBERT
- **生成式QA**: 自由生成答案
    - 模型：GPT系列、T5
- **开放域QA**: 从大规模文档检索+生成
    - 方案：RAG (Retrieval-Augmented Generation)

**应用**：

- 智能客服
- 搜索引擎（Google Snippets）
- 医疗问答
- 法律咨询

#### 文本摘要

**方法**：

- **抽取式**: 选择重要句子
    - TextRank、BERTSum
- **生成式**: 重新生成摘要
    - BART、T5、Pegasus

**应用**：

- 新闻摘要
- 会议纪要
- 论文摘要