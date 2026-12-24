# 乔治·博克斯、格威利姆·詹金斯《时间序列分析》 · Skill 索引

- 源稿：`乔治·博克斯、格威利姆·詹金斯《时间序列分析》.md`
- 卡片数：10

| # | Skill | 名称 | 何时用 |
|---|---|---|---|
| 1 | `cangjie-parsimony-over-fit` | 简约优先：宁可欠拟合，不要堆参数 | 模型的价值在于有用，不在于像真的。 |
| 2 | `cangjie-differencing-with-cost` | 差分有代价：每差一次，赔一个观测 | 差到平稳为止，是懒办法；差几次要检验说了算。 |
| 3 | `cangjie-residual-gatekeeper` | 残差是守门人：诊断失败就回起点 | 你无法证明模型对，只能暂时无法证明它错。 |
| 4 | `cangjie-acf-pacf-order-hints` | 定阶线索：ACF 与 PACF 各说一半 | 自相关图不是答案，是提问的方向。 |
| 5 | `cangjie-forecast-as-conditional-expectation` | 预测即条件期望：误差方差会长大 | 长期预测收敛到均值，不是收敛到真相。 |
| 6 | `cangjie-unit-root-forecast-line` | 单位根：预测会变成一条随机的斜坡 | 有单位根时，别指望回到均值。 |
| 7 | `cangjie-transfer-function-exogenous` | 传递函数：把外部冲击接进模型 | 自己会波动，也受别人推一把——两件事要分开写。 |
| 8 | `cangjie-intervention-analysis` | 干预分析：把「那件事」写成一个脉冲 | 事件不是解释，是可检验的输入形状。 |
| 9 | `cangjie-model-as-hypothesis` | 模型是待否证的假设，不是现实的画像 | 能被残差推翻的模型，才算在工作。 |
| 10 | `cangjie-diagnose-before-conclude` | 诊断先于结论：先看残差，再谈预测 | 把诊断当形式，结论就会替模型背锅。 |
