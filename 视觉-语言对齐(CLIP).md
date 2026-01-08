CLIP/BLIP

#### 核心论文

- **CLIP**
    - 论文：_Learning Transferable Visual Models From Natural Language Supervision_
    - 作者：Alec Radford et al. (OpenAI)
    - 发布：2021年1月
    - 训练数据：4亿对图像-文本对（从互联网收集）

#### 技术原理

- **对比学习**: 最大化匹配对的相似度，最小化不匹配对
- **双编码器架构**:
    - 图像编码器：ResNet或ViT
    - 文本编码器：Transformer
- **零样本迁移**: 无需训练，直接做分类

#### 突破性意义

- **语义对齐**: 打通视觉和语言两个世界
- **零样本能力**: ImageNet零样本达到76.2%（监督学习级别）
- **开放词汇**: 不局限于预定义类别

#### 后续工作

- **OpenCLIP** (2022): 开源复现
- **BLIP** (2022): Bootstrapping Language-Image Pre-training
    - 论文：_BLIP: Bootstrapping Language-Image Pre-training_
    - 创新：Caption生成 + 过滤，更好的数据
- **BLIP-2** (2023):
    - 创新：Q-Former模块，冻结视觉和语言模型
    - 效率：参数少，效果好
- **CoCa** (2022): Contrastive Captioners（Google）
- **SigLIP** (2023): Sigmoid Loss改进CLIP

#### 应用场景

- **图像搜索**: 文本搜索图像
- **图像分类**: 零样本分类任何类别
- **内容审核**: 识别不适内容
- **Stable Diffusion**: CLIP作为文本编码器