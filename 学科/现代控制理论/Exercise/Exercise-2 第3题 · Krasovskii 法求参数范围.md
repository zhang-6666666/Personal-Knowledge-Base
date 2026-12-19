# Exercise-2 第3题 · Krasovskii 法求参数范围

已知 $\dot x_1=ax_1+x_2,\ \dot x_2=x_1-x_2-x_2^3$。用 Krasovskii 法求原点全局渐近稳定的参数范围。

## 题目分析

记 $f=\dot x$，求雅可比矩阵 $J$。取 $V=f^Tf$，检查零点、径向无界及 $J+J^T$ 的负定性。二阶对称矩阵负定要求左上角为负、行列式为正。严格判据遗漏的等号单独检验。

## 考试推荐做法

**Answer**

**1. Strict Krasovskii condition**

$$
J=\frac{\partial f}{\partial x}=
\begin{bmatrix}a&1\\1&-1-3x_2^2\end{bmatrix},
\qquad \dot V=f^T(J+J^T)f=2f^TJf.
$$

$$
a<0,\qquad \det J=-a(1+3x_2^2)-1\ge -a-1.
$$

The minimum occurs at $x_2=0$. Hence $J\prec0$ everywhere iff $\boxed{a<-1}$.

**2. Global condition and boundary**

For $a\le-1$, $f=0$ implies $x_1=x_2+x_2^3$ and $x_2[(a+1)+ax_2^2]=0$, hence $x=0$.
If $f$ stays bounded, so does $f_1-af_2=(1+a)x_2+ax_2^3$, hence both $x_2$ and $x_1$ stay bounded. Thus $V$ is positive definite and radially unbounded.

At $a=-1$,

$$
\dot V=-2(f_1-f_2)^2-6x_2^2f_2^2.
$$

Equality requires $f_1=f_2$ and $x_2f_2=0$. If $x_2=0$, then $-x_1=x_1$. Otherwise $f=0$. Both imply $x=0$.

For $a>-1$, $\det J(0)=-a-1<0$, so the origin is a saddle.
The exact global asymptotic stability range is $\boxed{a\le-1}$.
