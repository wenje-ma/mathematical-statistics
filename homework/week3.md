# week3

## 习题 2.2-1 (三个由正态样本构造的分布)

设 $X_1,X_2,X_3,X_4,X_5$ 是来自总体 $X$ 的样本, 且 $X\sim{}N\left(0,1\right)$.

(1) 确定 $a,b$ 使得 $a\left(X_1-2X_2+3X_3\right)^{2}+b\left(4X_4-5X_5\right)^{2}$ 服从 $\chi^{2}$ 分布, 并指出自由度;

(2) 确定 $c$ 使得 $c\sum_{i=1}^{3}X_i\left/\sqrt{\sum_{i=4}^{5}X_i^{2}}\right.$ 服从 $t$ 分布, 并指出自由度;

(3) 确定 $d$ 使得 $d\sum_{i=1}^{3}X_i^{2}\left/\sum_{i=4}^{5}X_i^{2}\right.$ 服从 $F$ 分布, 并指出自由度.

## 习题 2.2-2 ($\chi^{2}$ 分布的各阶原点矩)

设随机变量 $X$ 服从自由度为 $n$ 的 $\chi^{2}$ 分布, 证明:

$$
E\left(X^{k}\right)=\frac{2^{k}\Gamma\left(n/2+k\right)}{\Gamma\left(n/2\right)},\quad{}k=1,2,\ldots
$$

特别地, 有 $E\left(X\right)=n$, $D\left(X\right)=2n$.

## 习题 2.2-3 (概率积分变换与 $\chi^{2}$ 和)

设某连续型总体 $X$ 的分布函数 $F\left(x\right)$ 是连续的严格单调递增函数, $X_1,X_2,\ldots,X_n$ 是来自总体 $X$ 的样本, 证明:

(1) $Y=F\left(X\right)\sim{}U\left(0,1\right)$;

(2) $U=-2\sum_{i=1}^{n}\ln{}Y_i\sim\chi^{2}\left(2n\right)$.

## 习题 2.2-6 ($\Gamma$ 分布的性质)

设随机变量 $X$ 服从参数为 $\alpha$, $\lambda$ 的 $\Gamma$ 分布 $Ga\left(\alpha,\lambda\right)$, $\alpha>0$, $\lambda>0$. 证明:

(1) $X$ 的特征函数为 $\varphi\left(t\right)=\left(1-\frac{\mathrm{i}t}{\lambda}\right)^{-\alpha}$;

(2) $E\left(X^{k}\right)=\frac{\Gamma\left(\alpha+k\right)}{\Gamma\left(\alpha\right)}\frac{1}{\lambda^{k}}$, 特别地, $E\left(X\right)=\frac{\alpha}{\lambda}$, $D\left(X\right)=\frac{\alpha}{\lambda^{2}}$;

(3) 如果 $X_i\sim{}Ga\left(\alpha_i,\lambda\right)$, $i=1,2,\ldots,n$ 且 $X_1,\ldots,X_n$ 相互独立, 则 $\sum_{i=1}^{n}X_i\sim{}Ga\left(\alpha_1+\alpha_2+\cdots+\alpha_n,\lambda\right)$;

(4) 若取 $\alpha=n/2$, $\lambda=1/2$, 则 $Ga\left(n/2,1/2\right)$ 是 $\chi^{2}\left(n\right)$ 分布;

(5) 若取 $\alpha=1$, 则 $Ga\left(1,\lambda\right)$ 是指数分布.

## 习题 2.2-7 ($\chi^{2}$ 之比与 $\chi^{2}$ 之和的独立性)

设随机变量 $X\sim\chi^{2}\left(m\right)$, $Y\sim\chi^{2}\left(n\right)$, 且 $X$ 与 $Y$ 相互独立, 证明 $U=X/Y$ 与 $V=X+Y$ 相互独立.

## 习题 2.2-8 (t 分布密度趋于标准正态密度)

以 $f_n\left(x\right)$ 表示自由度为 $n$ 的 $t$ 变量的密度函数, 证明:

$$
\lim_{n\to+\infty}f_n\left(x\right)=\frac{1}{\sqrt{2\pi}}\mathrm{e}^{-\frac{x^{2}}{2}}.
$$

## 习题 2.2-10 (自由度 1,1 的 F 变量的中位点)

设随机变量 $X\sim{}F\left(1,1\right)$, 求 $P\left\{X<1\right\}$.
