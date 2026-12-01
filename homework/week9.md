# week9

## 习题 3.5-7 (正态总体中若干可估函数的一致最小方差无偏估计)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,\sigma^{2}\right)$ 的样本, 其中 $\mu\in\mathbb{R}$, $\sigma>0$ 都是未知参数.

(1) 分别求 $\mu+\sigma^{2}$ 和 $\mu^{2}/\sigma^{2}$ 的一致最小方差无偏估计;

(2) 证明 $\bar{X}^{2}-\frac{S^{2}}{n}$ 是 $\mu^{2}$ 的一致最小方差无偏估计.

## 习题 3.6-1 (Fisher 信息量的二阶导数表示)

设总体 $X$ 的密度函数或分布列为 $f\left(x,\theta\right)$, 且 Fisher 信息量 $I\left(\theta\right)$ 存在, 如果二阶导数 $\partial^{2}f\left(x,\theta\right)/\partial\theta^{2}$ 对一切 $\theta\in\Theta$ 存在, 证明

$$
I\left(\theta\right)=-E\left[\frac{\partial^{2}\ln{}f\left(X,\theta\right)}{\partial\theta^{2}}\right].
$$

## 习题 3.6-2 (负二项型分布列的 Fisher 信息量)

设总体 $X$ 的分布列为

$$
P\left\{X=x\right\}=\left(x-1\right)\theta^{2}\left(1-\theta\right)^{x-2},\quad{}x=2,3,\ldots,
$$

其中 $0<\theta<1$, 求 Fisher 信息量 $I\left(\theta\right)$.

## 习题 3.6-4 (指数分布尺度参数的有效估计)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 且 $X$ 的密度函数为 $f\left(x,\theta\right)=\frac{1}{\theta}\mathrm{e}^{-x/\theta}$ ($x>0$), $f=0$ ($x\le0$), 其中 $\theta>0$ 为未知参数, 求 $\theta$ 的一致最小方差无偏估计, 并证明其方差等于 C-R 下界, 即它是有效估计.

## 习题 3.6-6 ($\mu^{2}$ 的一致最小方差无偏估计及其效率)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,1\right)$ 的样本, $\mu\in\mathbb{R}$ 未知, 证明:

(1) $\bar{X}^{2}-\frac{1}{n}$ 是 $\mu^{2}$ 的一致最小方差无偏估计;

(2) $\bar{X}^{2}-\frac{1}{n}$ 的方差大于 C-R 下界, 即它不是有效估计.

## 习题 4.1-4 (由置信区间反求置信水平)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,\sigma^{2}\right)$ 的样本, $\mu\in\mathbb{R}$ 未知, $\sigma>0$ 已知, 记 $\bar{X}=\frac{1}{n}\sum_{i=1}^{n}X_i$. 当 $\mu$ 的置信区间为

$$
\left[\bar{X}-\frac{\sigma}{\sqrt{n}}u_{0.05},\bar{X}+\frac{\sigma}{\sqrt{n}}u_{0.05}\right]
$$

时, 求置信水平 ($u_{\alpha}$ 为标准正态分布的上 $\alpha$ 分位数).

## 习题 4.1-5 (由单侧置信上限反求置信水平)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,\sigma^{2}\right)$ 的样本, $\mu\in\mathbb{R}$, $\sigma>0$ 均未知, 记 $\bar{X}=\frac{1}{n}\sum_{i=1}^{n}X_i$, $S^{2}=\frac{1}{n-1}\sum_{i=1}^{n}\left(X_i-\bar{X}\right)^{2}$. 当 $\mu$ 的置信上限为

$$
\bar{X}+\frac{S}{\sqrt{n}}t_{0.05}\left(n-1\right)
$$

时, 求置信水平 ($t_{\alpha}\left(m\right)$ 为 $t\left(m\right)$ 分布的上 $\alpha$ 分位数).

## 习题 4.2-3 (正态总体均值的置信区间)

设总体 $X\sim{}N\left(\mu,\sigma^{2}\right)$, 由样本算得 $\bar{x}=32.295$, 求 $\mu$ 的置信水平为 $0.95$ 与 $0.99$ 的置信区间.

注: 教材 p138 原书缺页, 该页第 1 至 10 题的题面不可见, 上式据参考答案页 (p330) 所载结果 $\left[32.1390,32.4510\right]$ 与 $\left[32.0817,32.5083\right]$ 回填, 反解得的区间半宽为 $0.1560$ 与 $0.2083$.
