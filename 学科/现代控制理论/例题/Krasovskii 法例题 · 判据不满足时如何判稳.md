---
title: Krasovskii 法例题 · 判据不满足时如何判稳
aliases: [克拉索夫斯基定理的反例, Krasovskii 法的充分性与非必要性]
tags: [现代控制理论, 例题, 稳定性]
---
# Krasovskii 法例题 · 判据不满足时如何判稳

## 题目

课件给出的渐近稳定的线性定常连续系统为

$$
\begin{bmatrix}\dot x_1\\\dot x_2\end{bmatrix}
=\begin{bmatrix}0&1\\-2&-7\end{bmatrix}
\begin{bmatrix}x_1\\x_2\end{bmatrix}.
$$

**求解目标**　检验课件中的 Krasovskii 负定条件，再用特征值验证原点的稳定性，说明该条件为何不具有必要性。

## 考试步骤

**Answer（解答）**

**1. Find the equilibrium and choose a candidate function.（求平衡点，选取候选函数。）**

$$
f(x)=Ax=\begin{bmatrix}x_2\\-2x_1-7x_2\end{bmatrix},
\qquad
f(x)=0\ \Longrightarrow\ x_e=(0,0)^T.
$$

$$
V(x)=f^T(x)f(x)=x_2^2+(2x_1+7x_2)^2.
$$

The origin is the unique equilibrium, so $V$ is positive definite.（原点是唯一平衡点，故 $V$ 正定。）

**2. Compute the Jacobian and its symmetric sum.（求雅可比矩阵及其与转置之和。）**

$$
F(x)=\frac{\partial f}{\partial x}=A
=\begin{bmatrix}0&1\\-2&-7\end{bmatrix},
\qquad
\dot V=f^T\hat F f.
$$

$$
\begin{aligned}
\hat F&=F^T+F\\
&=\begin{bmatrix}0&-2\\1&-7\end{bmatrix}
+\begin{bmatrix}0&1\\-2&-7\end{bmatrix}\\
&=\begin{bmatrix}0&-1\\-1&-14\end{bmatrix}.
\end{aligned}
$$

**3. Test for negative definiteness.（检验负定性。）**

$$
\hat F\prec0\ \Longleftrightarrow\
\Delta_1<0,\quad\Delta_2>0.
$$

$$
\Delta_1=0,\qquad
\Delta_2=\det(\hat F)=0\cdot(-14)-(-1)^2=-1<0.
$$

The matrix $\hat F$ is indefinite. This test is inconclusive.（$\hat F$ 为不定矩阵。此判据无法给出稳定性结论。）

**4. Verify stability using the eigenvalues of $A$.（用系统矩阵的特征值验证稳定性。）**

$$
\begin{aligned}
d(\lambda)&=\det(\lambda I-A)\\
&=\begin{vmatrix}\lambda&-1\\2&\lambda+7\end{vmatrix}\\
&=\lambda^2+7\lambda+2.
\end{aligned}
$$

$$
\lambda_{1,2}=\frac{-7\pm\sqrt{41}}{2}<0.
$$

Both eigenvalues are negative, so the origin is globally asymptotically stable.（两个特征值均为负，故原点全局渐近稳定。）

The condition $A^T+A\prec0$ is sufficient but not necessary for asymptotic stability.（因此，该负定条件是渐近稳定的充分条件，但不是必要条件。）

## 判据未通过，原点仍渐近稳定

### 从状态方程算到顺序主子式

课件给出的系统为

$$
\begin{bmatrix}\dot x_1\\\dot x_2\end{bmatrix}
=\begin{bmatrix}0&1\\-2&-7\end{bmatrix}
\begin{bmatrix}x_1\\x_2\end{bmatrix}.
$$

**第一步　求雅可比矩阵。** 先把矩阵乘开，就能读出 $f_1$ 和 $f_2$。

$$
\begin{cases}
\dot x_1=x_2,\\
\dot x_2=-2x_1-7x_2.
\end{cases}
$$

令两行都为零，得到唯一平衡点 $x_e=(0,0)^T$。按整行平方相加，取 $V=x_2^2+(-2x_1-7x_2)^2$。

对第一行分别求偏导，得到 $0,1$。对第二行分别求偏导，得到 $-2,-7$。

$$
F(x)=
\begin{bmatrix}
\dfrac{\partial x_2}{\partial x_1}&
\dfrac{\partial x_2}{\partial x_2}\\[6pt]
\dfrac{\partial(-2x_1-7x_2)}{\partial x_1}&
\dfrac{\partial(-2x_1-7x_2)}{\partial x_2}
\end{bmatrix}
=\begin{bmatrix}0&1\\-2&-7\end{bmatrix}=A.
$$

**手算技巧**　只要是 $\dot x=Ax$ 形式的线性定常系统，就可以直接写 $F=A$。

**第二步　求对称矩阵。** 转置时交换行和列，再把相同位置的元素相加。

$$
\begin{aligned}
\hat F
&=F^T+F\\
&=\begin{bmatrix}0&-2\\1&-7\end{bmatrix}
+\begin{bmatrix}0&1\\-2&-7\end{bmatrix}\\
&=\begin{bmatrix}0&-1\\-1&-14\end{bmatrix}.
\end{aligned}
$$

**第三步　判断是否负定。** 二阶负定要求 $\Delta_1<0$ 且 $\Delta_2>0$。本题算得

$$
\Delta_1=0,\qquad
\Delta_2=\begin{vmatrix}0&-1\\-1&-14\end{vmatrix}
=0\cdot(-14)-(-1)^2=-1.
$$

两个条件都未满足。$\hat F$ 是不定矩阵，**这套负定判据无法判断原点是否渐近稳定。**

### 用系统矩阵的特征值验证

回到原方程 $\dot x=Ax$。这次对系统矩阵 $A$ 求特征值，不能把刚算出的 $\hat F$ 代进去。

$$
\begin{aligned}
d(\lambda)
&=\det(\lambda I-A)\\
&=\begin{vmatrix}\lambda&-1\\2&\lambda+7\end{vmatrix}\\
&=\lambda(\lambda+7)+2\\
&=\lambda^2+7\lambda+2.
\end{aligned}
$$

令 $d(\lambda)=0$，由求根公式得

$$
\lambda_{1,2}=\frac{-7\pm\sqrt{49-8}}{2}
=\frac{-7\pm\sqrt{41}}{2}.
$$

$$
\lambda_1\approx-0.298,\qquad \lambda_2\approx-6.702.
$$

两个特征值均为负。由[[连续线性定常系统的特征值判据]]可知，**原点全局渐近稳定**。这就给出了一个满足渐近稳定性、却不满足 $A^T+A\prec0$ 的例子。

## 相关笔记

[[Krasovskii 法|完整中文讲解与考试模板]]　·　[[05 · 稳定性理论.canvas|05 · 稳定性理论]]　·　[[Exercise-2 第3题 · Krasovskii 法求参数范围#考试步骤|同类参数题]]
