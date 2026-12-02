# week8

## 习题 3.3-6 (双参数指数分布的极大似然估计)

设 $X_1,X_2,\ldots,X_n$ 是来自双参数指数分布总体的样本, 密度函数为 $f\left(x,\mu,\lambda\right)=\lambda\exp\left\{-\lambda\left(x-\mu\right)\right\}$ ($x>\mu$), $f=0$ (其他), 其中 $-\infty<\mu<+\infty$, $\lambda>0$ 未知, 分别求 $\mu$, $\lambda$ 和 $\alpha=P\left\{X_1\ge{}t\right\}$ ($t>\mu$) 的极大似然估计.

## 习题 3.4-1 (相邻差平方和的无偏化系数)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,\sigma^{2}\right)$ 的样本, 求 $c$ 使得 $c\sum_{i=1}^{n-1}\left(X_{i+1}-X_i\right)^{2}$ 是 $\sigma^{2}$ 的无偏估计.

## 习题 3.4-5 (平移指数总体的矩估计与极大似然估计的无偏性)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 且 $X$ 的密度函数为 $f\left(x,\theta\right)=\exp\left\{-\left(x-\theta\right)\right\}$ ($x>\theta$), $f=0$ (其他).

(1) 求参数 $\theta$ 的矩估计 $\hat{\theta}_1$, 并判断 $\hat{\theta}_1$ 是否是 $\theta$ 的无偏估计;

(2) 求参数 $\theta$ 的极大似然估计 $\hat{\theta}_2$, 并判断 $\hat{\theta}_2$ 是否是 $\theta$ 的无偏估计.

## 习题 3.4-7 (Pareto 型总体两个无偏估计的有效性比较)

设 $X_1,X_2$ 是来自总体 $X$ 的样本, 且 $X$ 的密度函数为 $f\left(x,\theta\right)=k\theta^{k}x^{-\left(k+1\right)}$ ($x>\theta$), $f=0$ (其他), $k>2$, $\theta>0$ 为未知参数.

(1) 证明 $T_1=\frac{k-1}{2k}\left(X_1+X_2\right)$ 和 $T_2=\frac{2k-1}{2k}\min\left\{X_1,X_2\right\}$ 都是 $\theta$ 的无偏估计;

(2) 指出 $T_1$ 和 $T_2$ 哪一个有效.

## 习题 3.4-10 (期望与方差趋于极限时估计的相合性)

设 $\hat{\theta}_n$ 是 $\theta$ 的估计量, 证明: 若 $n\to+\infty$ 时 $E\left(\hat{\theta}_n\right)\to\theta$, $D\left(\hat{\theta}_n\right)\to0$, 则 $\hat{\theta}_n$ 是 $\theta$ 的相合估计.

## 习题 3.4-12 (均匀总体样本几何平均的相合性)

设 $X_1,X_2,\ldots,X_n$ 是来自均匀分布 $U\left[0,\theta\right]$, $\theta>0$ 的样本, 证明 $\sqrt[n]{X_1X_2\cdots{}X_n}$ 为 $\theta/\mathrm{e}$ 的相合估计.

## 习题 3.5-4 (两点分布中 $p^{m}$ 与 $p\left(1-p\right)$ 的一致最小方差无偏估计)

设 $X_1,X_2,\ldots,X_n$ 是来自两点分布总体 $B\left(1,p\right)$ 的样本, $0<{}p<1$ 为未知参数.

(1) 求 $p^{m}$ 的一致最小方差无偏估计, 其中 $m>0$ 为自然数;

(2) 求 $p\left(1-p\right)$ 的一致最小方差无偏估计.

## 习题 3.5-6 (正态零均值总体中 $\sigma$ 与 $\sigma^{4}$ 的一致最小方差无偏估计)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(0,\sigma^{2}\right)$ 的样本, $\sigma>0$ 为未知参数, 分别求 $\sigma$ 和 $\sigma^{4}$ 的一致最小方差无偏估计.
