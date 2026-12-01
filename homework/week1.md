# week1

## 习题 1-1 (总体与样本)

什么是总体? 什么是样本?

## 习题 1-2 (简单随机样本的条件)

简单随机样本应满足什么条件?

## 习题 1-4 (三种总体的样本分布)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 在下列三种情况下, 分别写出样本 $X_1,X_2,\ldots,X_n$ 的联合分布列或联合密度函数.

(1) 总体 $X$ 服从几何分布, 其分布列为 $P\left\{X=x\right\}=\left(1-p\right)^{x-1}p$, $0<{}p<1$, $x=1,2,\ldots$;

(2) 总体 $X$ 服从指数分布, 其密度函数为 $f\left(x\right)=\lambda\mathrm{e}^{-\lambda{}x}$ ($x>0$), $f\left(x\right)=0$ (其他), 其中 $\lambda>0$;

(3) 总体 $X$ 的密度函数为 $f\left(x\right)=\frac{\lambda}{2}\mathrm{e}^{-\lambda\left|x\right|}$, $-\infty<{}x<+\infty$, 其中 $\lambda>0$.

## 习题 1-6 (七个总体的样本分布族)

设 $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 写出两点分布, 二项分布, Poisson 分布, 几何分布, 均匀分布, 指数分布, 正态分布的样本分布族.

## 习题 1-7 (零件的统计模型)

某机床加工出的零件的直径服从正态分布 $N\left(\mu,\sigma^{2}\right)$, 其中 $\mu,\sigma^{2}$ 均未知. 为对 $\mu,\sigma^{2}$ 做出估计, 随机选取加工出来的 $n$ 个零件进行测量, 得到 $n$ 个数据 $x_1,x_2,\ldots,x_n$. 试写出该问题的统计模型 (即参数空间和样本分布族).

## 习题 1-8 (统计量的判定)

设 $X_1,X_2,\ldots,X_n$ 是来自正态总体 $N\left(\mu,\sigma^{2}\right)$ 的样本, 其中 $\mu$ 已知, $\sigma^{2}$ 未知, 判断下列量哪些是统计量哪些不是统计量, 为什么?

$$
\frac{1}{n}\sum_{i=1}^{n}X_i,\quad\frac{1}{n-1}\sum_{i=1}^{n}\left(X_i-\bar{X}\right)^{2},\quad\frac{1}{\sigma^{2}}\sum_{i=1}^{n}X_i^{2},\quad\frac{1}{n}\sum_{i=1}^{n}\left(X_i-\mu\right)^{2},
$$

$$
\frac{1}{\sigma^{2}}\sum_{i=1}^{n}\left(X_i-\mu\right)^{2},\quad{}X_1+2\mu,\quad\max\left\{X_1,\ldots,X_n\right\},\quad\min\left\{X_1,\ldots,X_n\right\}.
$$

## 习题 1-9 (经验分布函数)

对三年级的 $10$ 个孩子做阅读能力测试, 分数如下: $95,86,78,90,62,73,89,92,84,76$. 求相应的经验分布函数, 并绘出经验分布函数的图形.
