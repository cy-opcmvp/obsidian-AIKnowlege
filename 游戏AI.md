DQN/A3C

#### DQN (Deep Q-Network)

- **论文**: _Playing Atari with Deep Reinforcement Learning_ (2013)
    - 作者：Volodymyr Mnih et al. (DeepMind)
    - 会议：NIPS 2013 Workshop
- **完整版论文**: _Human-level control through deep RL_ (2015, Nature)
- **突破**: 用CNN近似Q函数，玩Atari游戏
- **创新**:
    - Experience Replay（经验回放）
    - Target Network（目标网络）
- **影响**: 开启深度强化学习时代

#### AlphaGo系列

- **AlphaGo Fan** (2015年10月): 击败樊麾二段
- **AlphaGo Lee** (2016年3月): 4:1击败李世石九段
    - 论文：_Mastering the game of Go with deep neural networks_
    - 会议：Nature 2016
- **AlphaGo Master** (2016年12月-2017年1月): 网络60连胜
- **AlphaGo Zero** (2017年10月)
    - 论文：_Mastering the game of Go without human knowledge_
    - 突破：完全自我对弈，100:0击败AlphaGo Lee
    - 训练时间：3天
- **AlphaZero** (2017年12月)
    - 论文：_A general RL algorithm that masters chess, shogi, and Go_
    - 扩展：象棋、日本将棋、围棋通用

#### A3C (Asynchronous Advantage Actor-Critic)

- **论文**: _Asynchronous Methods for Deep RL_ (2016)
    - 作者：Volodymyr Mnih et al. (DeepMind)
    - 会议：ICML 2016
- **创新**: 异步并行训练，多个agent同时探索
