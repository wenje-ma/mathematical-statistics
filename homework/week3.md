# week3

## 习题 2.2-1 (三个由正态样本构造的分布)

设 $X_1,X_2,X_3,X_4,X_5$ 是来自总体 $X$ 的样本, 且 $X\sim{}N(0,1)$.

(1) 确定 $a,b$ 使得 $a(X_1-2X_2+3X_3)^{2}+b(4X_4-5X_5)^{2}$ 服从 $\chi^{2}$ 分布, 并指出自由度;

(2) 确定 $c$ 使得 $c\sum_{i=1}^{3}X_i\left/\sqrt{\sum_{i=4}^{5}X_i^{2}}\right.$ 服从 $t$ 分布, 并指出自由度;

(3) 确定 $d$ 使得 $d\sum_{i=1}^{3}X_i^{2}\left/\sum_{i=4}^{5}X_i^{2}\right.$ 服从 $F$ 分布, 并指出自由度.

## 习题 2.2-2 ($\chi^{2}$ 分布的各阶原点矩)

设随机变量 $X$ 服从自由度为 $n$ 的 $\chi^{2}$ 分布, 证明:

$$
E(X^{k})=\frac{2^{k}\Gamma(n/2+k)}{\Gamma(n/2)},\quad{}k=1,2,\ldots
$$

特别地, 有 $E(X)=n$, $D(X)=2n$.

## 习题 2.2-3 (概率积分变换与 $\chi^{2}$ 和)

设某连续型总体 $X$ 的分布函数 $F(x)$ 是连续的严格单调递增函数, $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 证明:

(1) $Y=F(X)\sim{}U(0,1)$;

(2) $U=-2\sum_{i=1}^{n}\ln{}Y_i\sim\chi^{2}(2n)$.

## 习题 2.2-6 ($\Gamma$ 分布的性质)

设随机变量 $X$ 服从参数为 $\alpha$, $\lambda$ 的 $\Gamma$ 分布 $Ga(\alpha,\lambda)$, $\alpha>0$, $\lambda>0$. 证明:

(1) $X$ 的特征函数为 $\varphi(t)=(1-\frac{\mathrm{i}t}{\lambda})^{-\alpha}$;

(2) $E(X^{k})=\frac{\Gamma(\alpha+k)}{\Gamma(\alpha)}\frac{1}{\lambda^{k}}$, 特别地, $E(X)=\frac{\alpha}{\lambda}$, $D(X)=\frac{\alpha}{\lambda^{2}}$;

(3) 如果 $X_i\sim{}Ga(\alpha_i,\lambda)$, $i=1,2,\ldots,n$ 且 $X_1,\ldots,X_n$ 相互独立, 则 $\sum_{i=1}^{n}X_i\sim{}Ga(\alpha_1+\alpha_2+\cdots+\alpha_n,\lambda)$;

(4) 若取 $\alpha=n/2$, $\lambda=1/2$, 则 $Ga(n/2,1/2)$ 是 $\chi^{2}(n)$ 分布;

(5) 若取 $\alpha=1$, 则 $Ga(1,\lambda)$ 是指数分布.

## 习题 2.2-7 ($\chi^{2}$ 之比与 $\chi^{2}$ 之和的独立性)

设随机变量 $X\sim\chi^{2}(m)$, $Y\sim\chi^{2}(n)$, 且 $X$ 与 $Y$ 相互独立, 证明 $U=X/Y$ 与 $V=X+Y$ 相互独立.

## 习题 2.2-8 (t 分布密度趋于标准正态密度)

以 $f_n(x)$ 表示自由度为 $n$ 的 $t$ 变量的密度函数, 证明:

$$
\lim_{n\to+\infty}f_n(x)=\frac{1}{\sqrt{2\pi}}\mathrm{e}^{-\frac{x^{2}}{2}}.
$$

## 习题 2.2-10 (自由度 1,1 的 F 变量的中位点)

设随机变量 $X\sim{}F(1,1)$, 求 $P\{X<1\}$.
