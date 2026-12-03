# week7

## 习题 2.6-6 (指数总体样本均值的完备性)

设 $X_1,X_2,\ldots,X_n$ 是来自指数分布 $E(\lambda)$ 的样本, 其密度函数为 $f(x)=\lambda\mathrm{e}^{-\lambda{}x}$ ($x>0$), $f(x)=0$ ($x\le0$). 证明 $\bar{X}$ 为完备统计量.

## 习题 2.6-7 (正态总体按已知参数分情况的完备统计量)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N(\mu,\sigma^{2})$ 的样本.

(1) 在 $\mu$ 已知时, 给出 $\sigma^{2}$ 的一个完备统计量;

(2) 在 $\sigma^{2}$ 已知时, 给出 $\mu$ 的一个完备统计量.

## 习题 2.6-10 (均匀总体的充分但不完备统计量)

设 $X_1,X_2,\ldots,X_n$ 是来自均匀分布总体 $U[\theta,2\theta]$, $\theta>0$ 的样本, 证明 $(X_{(1)},X_{(n)})$ 是充分统计量但不是完备统计量.

## 习题 3.2-3 (六种总体的矩估计)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 且 $X$ 的密度函数 $f(x)$ 如下所示, 求其中未知参数的矩估计.

(1) $f(x,\theta)=(\theta+1)x^{\theta}$ ($0<{}x<1$), $f=0$ (其他), $\theta>-1$;

(2) $f(x,\theta)=\theta\exp\{-\theta{}x\}$ ($x>0$), $f=0$ ($x\le0$), $\theta>0$;

(3) $f(x,\theta)=\frac{1}{2\theta}\exp\{-\frac{\lvert{}x\rvert}{\theta}\}$, $-\infty<{}x<+\infty$, $\theta>0$;

(4) $f(x,\theta)=1$ ($\theta-0.5\le{}x\le\theta+0.5$), $f=0$ (其他), $\theta\in\mathbb{R}$;

(5) $f(x,\mu,\sigma^{2})=\frac{1}{\sqrt{2\pi}\sigma{}x}\exp\{-\frac{(\ln{}x-\mu)^{2}}{2\sigma^{2}}\}$ ($x>0$), $f=0$ ($x\le0$), $\mu\in\mathbb{R}$, $\sigma>0$;

(6) $f(x,\mu,\lambda)=\lambda\exp\{-\lambda(x-\mu)\}$ ($x>\mu$), $f=0$ (其他), $\mu\in\mathbb{R}$, $\lambda>0$.

## 习题 3.2-5 (正态总体下事件概率的矩估计)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N(\mu,\sigma^{2})$ 的样本, 求 $P\{X>1\}$ 的矩估计.

## 习题 3.2-7 (用分布函数族参数的矩估计)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 且 $X$ 的分布函数为 $F(x,\theta)=1-x^{-\theta}$ ($x\ge1$), $F=0$ ($x<1$), 其中 $\theta>1$ 为未知参数, 求 $\theta$ 的矩估计.

## 习题 3.3-3 (五种总体的极大似然估计)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 且 $X$ 的密度函数 $f(x)$ 如下所示, 求其中未知参数的极大似然估计.

(1) $f(x,\theta)=(\theta+1)x^{\theta}$ ($0<{}x<1$), $f=0$ (其他), $\theta>-1$;

(2) $f(x,\theta)=\theta\exp\{-\theta{}x\}$ ($x>0$), $f=0$ ($x\le0$), $\theta>0$;

(3) $f(x,\theta)=\frac{1}{2\theta}\exp\{-\frac{\lvert{}x\rvert}{\theta}\}$, $-\infty<{}x<+\infty$, $\theta>0$;

(4) $f(x,\theta)=1$ ($\theta-0.5\le{}x\le\theta+0.5$), $f=0$ (其他), $\theta\in\mathbb{R}$;

(5) $f(x,\mu,\sigma^{2})=\frac{1}{\sqrt{2\pi}\sigma{}x}\exp\{-\frac{(\ln{}x-\mu)^{2}}{2\sigma^{2}}\}$ ($x>0$), $f=0$ ($x\le0$), $\mu\in\mathbb{R}$, $\sigma>0$.

## 习题 3.3-4 (正态总体分情形的极大似然估计)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N(\mu,\sigma^{2})$ 的样本, 其中 $\mu\in\mathbb{R}$, $\sigma>0$,

(1) 若 $\mu$ 未知, $\sigma$ 已知, 求 $\mu$ 的极大似然估计;

(2) 若 $\mu$ 已知, $\sigma$ 未知, 求 $\sigma^{2}$ 的极大似然估计.
