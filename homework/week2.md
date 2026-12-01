# week2

## 习题 1-10 (经验分布函数的两条数字特征)

设 $F\left(x\right)$ 为总体 $X$ 的分布函数, $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, $F_n\left(x\right)$ 为其经验分布函数, 证明对任意给定实数 $x$, 有:

(1) $E\left(F_n\left(x\right)\right)=F\left(x\right)$;

(2) $D\left(F_n\left(x\right)\right)=\frac{1}{n}F\left(x\right)\left(1-F\left(x\right)\right)$.

## 习题 2.1-1 (Poisson 样本和的抽样分布)

设 $X_1,X_2,\ldots,X_n$ 是来自 Poisson 分布总体 $P\left(\lambda\right)$ 的样本, 其分布列为

$$
P\left\{X=x\right\}=\frac{\lambda^{x}}{x!}\mathrm{e}^{-\lambda},\quad{}x=0,1,2,\ldots,
$$

其中 $\lambda>0$. 求 $T=\sum_{i=1}^{n}X_i$ 的抽样分布.

## 习题 2.1-2 (正态样本和的抽样分布)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,\sigma^{2}\right)$, $\mu\in\mathbb{R}$, $\sigma^{2}>0$ 的样本, 求 $T=\sum_{i=1}^{n}X_i$ 的抽样分布.

## 习题 2.1-3 (二项尾和的分式恒等式)

设 $X\sim{}B\left(n,p\right)$, $0<{}p<1$, 对 $k\ge1$, 证明:

$$
P\left\{X\ge{}r\right\}=\sum_{k=r}^{n}\binom{n}{k}p^{k}\left(1-p\right)^{n-k}=\frac{n!}{\left(r-1\right)!\left(n-r\right)!}\int_{0}^{p}t^{r-1}\left(1-t\right)^{n-r}\,\mathrm{d}t.
$$

## 习题 2.1-5 (指数样本最小顺序统计量的分布与矩)

设 $X_1,X_2,\ldots,X_n$ 是来自指数分布总体 $E\left(\lambda\right)$ 的样本, 其密度函数为 $f\left(x\right)=\lambda\mathrm{e}^{-\lambda{}x}$ ($x>0$), $f\left(x\right)=0$ ($x\le0$), 其中 $\lambda>0$. 求:

(1) $X_{\left(1\right)}$ 的密度函数;

(2) $E\left(X_{\left(1\right)}\right)$, $D\left(X_{\left(1\right)}\right)$.

## 习题 2.1-6 (正态样本的两端概率)

设 $X_1,X_2,\ldots,X_9$ 是来自正态总体 $N\left(1,9\right)$ 的样本, 求:

(1) $P\left\{X_{\left(1\right)}>4\right\}$;

(2) $P\left\{X_{\left(9\right)}<4\right\}$.

## 习题 2.1-7 (均匀样本两端顺序统计量的密度)

设 $X_1,X_2,\ldots,X_n$ 是来自均匀分布总体 $U\left[\theta_1,\theta_2\right]$, $\theta_1<\theta_2$ 的样本, 分别求顺序统计量 $X_{\left(1\right)}$, $X_{\left(n\right)}$ 的密度函数.
