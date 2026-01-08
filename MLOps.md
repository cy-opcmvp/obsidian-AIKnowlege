Machine Learning Operations

MLflow/Docker/K8s

#### 核心组件

**实验管理**

- **MLflow**
    - 开源：Databricks
    - 功能：实验跟踪、模型注册、部署
    - 特点：语言无关，易集成
- **Weights & Biases (W&B)**
    - 商业化：2019年创立
    - 功能：
        - 实验可视化
        - 超参数扫描
        - 模型比较
    - 优势：界面友好，协作便捷
- **TensorBoard**
    - 来源：TensorFlow
    - 功能：训练曲线、模型图、分布可视化
- **Neptune.ai**
    - 特点：元数据管理、实验组织

**数据版本控制**

- **DVC (Data Version Control)**
    - 类似Git，但针对数据
    - 功能：数据版本、Pipeline管理
    - 集成：与Git配合使用
- **Pachyderm**
    - 数据血缘追踪
    - 数据管道编排

**特征存储**

- **Feast**
    - 开源：Gojek → Linux Foundation
    - 功能：在线/离线特征服务
    - 架构：特征注册、存储、服务
- **Tecton**
    - 商业化：Feast原创团队
    - 特点：实时特征

**模型监控**

- **Evidently AI**
    - 功能：数据漂移检测、模型性能监控
- **Fiddler AI**
    - 功能：可解释性、公平性、性能监控
- **Grafana + Prometheus**
    - 传统监控工具应用到ML
    - 指标：延迟、吞吐、GPU利用率

**CI/CD for ML**

- **GitHub Actions + DVC**
    - 自动化训练、测试、部署
- **GitLab CI/CD**
    - 集成MLOps流程
- **Jenkins**
    - 传统CI/CD工具适配ML

#### 容器化与编排

**Docker**

- 环境一致性
- 依赖隔离
- 示例Dockerfile：

```
  FROM pytorch/pytorch:2.0.0-cuda11.8-cudnn8-runtime
  COPY requirements.txt .
  RUN pip install -r requirements.txt
  COPY model/ /app/model/
  CMD ["python", "serve.py"]
```

**Kubernetes (K8s)**

- **Kubeflow**
    - Google推出
    - ML专用K8s发行版
    - 组件：Jupyter、Training、Serving、Pipelines
- **KServe** (原KFServing)
    - K8s上的模型服务
    - 支持多框架
- **Seldon Core**
    - 复杂ML部署（A/B测试、金丝雀发布）

#### 完整MLOps流程

1. **数据阶段**
    - 数据收集 → DVC版本控制
    - 数据标注 → Label Studio
    - 数据验证 → Great Expectations
2. **开发阶段**
    - 实验跟踪 → W&B
    - 代码版本 → Git
    - 环境管理 → Docker
3. **训练阶段**
    - 分布式训练 → Horovod、DeepSpeed
    - 超参数调优 → Optuna、Ray Tune
    - 资源编排 → Kubernetes
4. **部署阶段**
    - 模型注册 → MLflow Registry
    - 模型服务 → Triton、TorchServe
    - 灰度发布 → K8s
5. **监控阶段**
    - 性能监控 → Prometheus + Grafana
    - 数据漂移 → Evidently
    - 告警 → PagerDuty

#### 最佳实践

- **模型版本化**: 每个模型打tag（v1.0.0）
- **特征工程分离**: 训练和推理一致
- **监控指标**: 精度、延迟、资源占用
- **回滚机制**: 快速切换模型版本
- **自动化测试**: 单元测试、集成测试

#### 案例研究

- **Netflix**: 自研Metaflow
- **Uber**: Michelangelo平台
- **Airbnb**: Bighead平台
- **Spotify**: 基于Kubeflow