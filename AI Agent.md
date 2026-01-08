AutoGPT/ReAct

#### 核心概念

AI Agent = LLM + 规划 + 工具使用 + 记忆

#### 代表性框架

**AutoGPT**

- **发布**: 2023年3月
- **作者**: Significant Gravitas
- **突破**: 第一个自主完成任务的GPT应用
- **机制**:
    1. 接收目标
    2. 生成任务列表
    3. 执行任务（调用GPT-4）
    4. 自我反思和调整
- **限制**: 容易陷入循环，成本高

**BabyAGI**

- **发布**: 2023年4月
- **作者**: Yohei Nakajima
- **架构**:
    - 任务创建Agent
    - 任务优先级Agent
    - 任务执行Agent
- **特点**: 更简洁，任务管理清晰

**LangChain**

- **发布**: 2022年10月
- **创始人**: Harrison Chase
- **定位**: Agent开发框架
- **组件**:
    - Models: LLM接口
    - Prompts: 提示模板
    - Chains: 组合多个调用
    - Agents: 决策和工具使用
    - Memory: 对话历史
- **影响**: 成为Agent开发标准工具

**LlamaIndex** (原GPT Index)

- **特点**: 专注数据连接和检索
- **应用**: RAG系统

#### 核心论文

**ReAct**

- **论文**: _ReAct: Synergizing Reasoning and Acting in LLMs_ (2022)
    - 作者：Shunyu Yao et al. (Princeton + Google)
    - 会议：ICLR 2023
- **核心思想**: Reason(推理) + Act(行动)交替
- **流程**:

```
  Thought: 我需要搜索Python教程
  Action: search("Python tutorial")
  Observation: [搜索结果]
  Thought: 我找到了答案...
```

- **效果**: HotpotQA准确率从27%提升到60%

**Reflexion**

- **论文**: _Reflexion: Language Agents with Verbal Reinforcement Learning_ (2023)
    - 作者：Noah Shinn et al. (Northeastern)
- **创新**: 自我反思和改进
- **流程**: 行动 → 评估 → 反思 → 改进行动

**Toolformer**

- **论文**: _Toolformer: Language Models Can Teach Themselves to Use Tools_ (2023)
    - 作者：Meta AI
- **突破**: LLM自学工具使用
- **方法**: 通过Few-Shot学习API调用

**Gorilla**

- **论文**: _Gorilla: Large Language Model Connected with Massive APIs_ (2023)
    - 作者：UC Berkeley
- **能力**: 调用1600+ API
- **数据集**: APIBench

#### 工具使用 (Tool Use)

**常用工具**:

- **搜索**: Google、Bing、DuckDuckGo
- **计算**: WolframAlpha、Python REPL
- **数据库**: SQL、Vector DB
- **API**: RESTful API、GraphQL
- **代码执行**: Jupyter、Docker

**OpenAI Function Calling**

- **发布**: 2023年6月
- **能力**: GPT-4直接调用函数
- **格式**: JSON Schema定义

#### 多Agent系统

**MetaGPT**

- **论文**: _MetaGPT: Meta Programming for Multi-Agent Collaborative Framework_ (2023)
    - 作者：香港大学
- **概念**: 模拟软件公司
    - 产品经理Agent
    - 架构师Agent
    - 工程师Agent
    - QA测试Agent
- **应用**: 自动生成完整软件项目

**CAMEL**

- **论文**: _CAMEL: Communicative Agents for "Mind" Exploration_ (2023)
- **特点**: Agent间对话协作

**AutoGen**

- **开发**: Microsoft
- **特点**:
    - 多Agent对话框架
    - 支持代码执行
    - 人类参与

#### 实际应用

**代码生成Agent**:

- **Devin** (2024): Cognition AI，第一个AI软件工程师
- **SWE-agent** (2024): 自动修复GitHub Issues

**数据分析Agent**:

- **ChatGPT Code Interpreter**: 数据分析和可视化
- **Pandas AI**: 自然语言查询数据

**个人助理Agent**:

- **Adept ACT-1**: 操作软件界面
- **Rabbit R1**: 硬件+AI助理

#### 挑战

- **成本**: GPT-4调用昂贵
- **可靠性**: 容易出错、幻觉
- **安全性**: 恶意工具调用
- **评估**: 缺乏标准benchmark