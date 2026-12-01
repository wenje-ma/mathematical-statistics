# week7

## 习题 2.6-6 (指数总体样本均值的完备性)

设 $X_1,X_2,\ldots,X_n$ 是来自指数分布 $E\left(\lambda\right)$ 的样本, 其密度函数为 $f\left(x\right)=\lambda\mathrm{e}^{-\lambda{}x}$ ($x>0$), $f\left(x\right)=0$ ($x\le0$). 证明 $\bar{X}$ 为完备统计量.

## 习题 2.6-7 (正态总体按已知参数分情况的完备统计量)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,\sigma^{2}\right)$ 的样本.

(1) 在 $\mu$ 已知时, 给出 $\sigma^{2}$ 的一个完备统计量;

(2) 在 $\sigma^{2}$ 已知时, 给出 $\mu$ 的一个完备统计量.

## 习题 2.6-10 (均匀总体的充分但不完备统计量)

设 $X_1,X_2,\ldots,X_n$ 是来自均匀分布总体 $U\left[\theta,2\theta\right]$, $\theta>0$ 的样本, 证明 $\left(X_{\left(1\right)},X_{\left(n\right)}\right)$ 是充分统计量但不是完备统计量.

## 习题 3.2-3 (六种总体的矩估计)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 且 $X$ 的密度函数 $f\left(x\right)$ 如下所示, 求其中未知参数的矩估计.

(1) $f\left(x,\theta\right)=\left(\theta+1\right)x^{\theta}$ ($0<{}x<1$), $f=0$ (其他), $\theta>-1$;

(2) $f\left(x,\theta\right)=\theta\exp\left\{-\theta{}x\right\}$ ($x>0$), $f=0$ ($x\le0$), $\theta>0$;

(3) $f\left(x,\theta\right)=\frac{1}{2\theta}\exp\left\{-\frac{\left|x\right|}{\theta}\right\}$, $-\infty<{}x<+\infty$, $\theta>0$;

(4) $f\left(x,\theta\right)=1$ ($\theta-0.5\le{}x\le\theta+0.5$), $f=0$ (其他), $\theta\in\mathbb{R}$;

(5) $f\left(x,\mu,\sigma^{2}\right)=\frac{1}{\sqrt{2\pi}\sigma{}x}\exp\left\{-\frac{\left(\ln{}x-\mu\right)^{2}}{2\sigma^{2}}\right\}$ ($x>0$), $f=0$ ($x\le0$), $\mu\in\mathbb{R}$, $\sigma>0$;

(6) $f\left(x,\mu,\lambda\right)=\lambda\exp\left\{-\lambda\left(x-\mu\right)\right\}$ ($x>\mu$), $f=0$ (其他), $\mu\in\mathbb{R}$, $\lambda>0$.

## 习题 3.2-5 (正态总体下事件概率的矩估计)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,\sigma^{2}\right)$ 的样本, 求 $P\left\{X>1\right\}$ 的矩估计.

## 习题 3.2-7 (用分布函数族参数的矩估计)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 且 $X$ 的分布函数为 $F\left(x,\theta\right)=1-x^{-\theta}$ ($x\ge1$), $F=0$ ($x<1$), 其中 $\theta>1$ 为未知参数, 求 $\theta$ 的矩估计.

## 习题 3.3-3 (五种总体的极大似然估计)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 且 $X$ 的密度函数 $f\left(x\right)$ 如下所示, 求其中未知参数的极大似然估计.

(1) $f\left(x,\theta\right)=\left(\theta+1\right)x^{\theta}$ ($0<{}x<1$), $f=0$ (其他), $\theta>-1$;

(2) $f\left(x,\theta\right)=\theta\exp\left\{-\theta{}x\right\}$ ($x>0$), $f=0$ ($x\le0$), $\theta>0$;

(3) $f\left(x,\theta\right)=\frac{1}{2\theta}\exp\left\{-\frac{\left|x\right|}{\theta}\right\}$, $-\infty<{}x<+\infty$, $\theta>0$;

(4) $f\left(x,\theta\right)=1$ ($\theta-0.5\le{}x\le\theta+0.5$), $f=0$ (其他), $\theta\in\mathbb{R}$;

(5) $f\left(x,\mu,\sigma^{2}\right)=\frac{1}{\sqrt{2\pi}\sigma{}x}\exp\left\{-\frac{\left(\ln{}x-\mu\right)^{2}}{2\sigma^{2}}\right\}$ ($x>0$), $f=0$ ($x\le0$), $\mu\in\mathbb{R}$, $\sigma>0$.

## 习题 3.3-4 (正态总体分情形的极大似然估计)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,\sigma^{2}\right)$ 的样本, 其中 $\mu\in\mathbb{R}$, $\sigma>0$,

(1) 若 $\mu$ 未知, $\sigma$ 已知, 求 $\mu$ 的极大似然估计;

(2) 若 $\mu$ 已知, $\sigma$ 未知, 求 $\sigma^{2}$ 的极大似然估计.
