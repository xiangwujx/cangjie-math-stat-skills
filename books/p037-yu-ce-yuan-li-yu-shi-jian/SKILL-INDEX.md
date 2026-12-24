# 海因德曼、阿萨纳索普洛斯《预测：原理与实践》 · Skill 索引

- 源稿：`海因德曼、阿萨纳索普洛斯《预测：原理与实践》.md`
- 卡片数：10

| # | Skill | 名称 | 何时用 |
|---|---|---|---|
| 1 | `cangjie-process-before-method` | 方法只有在流程里才有意义 | 同一套模型，horizon 错、层级错、口径错，全白做。 |
| 2 | `cangjie-plot-before-model` | 先看图：时序图暴露模型看不见的东西 | 跳过画图直接建模，等于闭眼开车。 |
| 3 | `cangjie-baseline-not-optional` | 基准不可省：打不过季节朴素，就别上 | 任何复杂模型若不能显著优于季节朴素法，不值得部署。 |
| 4 | `cangjie-decomposition-is-diagnosis` | 分解是诊断工具，不是预测方案 | 机械地「分别预测再相加」，常不如整体建模。 |
| 5 | `cangjie-backtest-over-fit` | 回测优先于拟合：拟合优度会骗人 | 在历史上拟合得越好，越可能在明天错得离谱。 |
| 6 | `cangjie-interval-by-default` | 只给点预测是不负责任的 | 区间一出来，决策者才会问「最坏怎么办」。 |
| 7 | `cangjie-mase-scale-free` | MASE：跨序列比较要用尺度无关指标 | 不同量纲的序列，误差不能直接比。 |
| 8 | `cangjie-hierarchical-reconciliation` | 分层预测要调和：否则上下对不上 | 各层各自最优，加总起来就打架。 |
| 9 | `cangjie-structure-stability-assumption` | 默示假设：历史模式在未来仍然成立 | 政策一变、链条一断，再精细的模型也只是外推一个旧世界。 |
| 10 | `cangjie-reproducible-conclusion` | 不能被复现的结论，不算结论 | 代码公开、数据公开、结论可重跑——这是一种学术态度。 |
