---
title: Krasovskii 法
aliases: [克拉索夫斯基法, 克拉索夫斯基定理, Krasovskii 判据]
tags: [现代控制理论, 稳定性]
---
# Krasovskii 法

**克拉索夫斯基法**是[[李雅普诺夫直接法]]中构造候选函数的一种方法。对自治系统 $\dot x=f(x)$，取各状态变化率的平方和

$$
V(x)=f^T(x)f(x)=\sum_{i=1}^{n} f_i^2(x).
$$

## 判稳步骤

设 $f$ 在原点的邻域 $D$ 内连续可微，$f(0)=0$。

1. **查平衡点。** 若 $f(x)=0$ 在 $D$ 中只有解 $x=0$，则 $V(0)=0$，且 $x\ne0$ 时 $V(x)>0$。
2. **求雅可比矩阵。** 记 $F(x)=\partial f/\partial x$，计算对称矩阵 $\hat F(x)=F^T(x)+F(x)$。
3. **判断负定性。** 若对 $D$ 内所有非零状态均有 $\hat F(x)\prec0$，则原点渐近稳定。若上述条件在全空间成立，且 $V$ [[正定性与径向无界性|径向无界]]，则原点全局渐近稳定。

## 为什么检查对称矩阵

沿系统轨迹有 $\dot f=F(x)\dot x=F(x)f(x)$，因此

$$
\begin{aligned}
\dot V
&=\dot f^Tf+f^T\dot f\\
&=f^T\big(F^T+F\big)f
=f^T\hat F f.
\end{aligned}
$$

$\hat F\prec0$ 表示对任意非零向量 $v$ 都有 $v^T\hat Fv<0$。取 $v=f(x)$，即可推出非平衡点处 $\dot V<0$。

## 二阶矩阵怎样判负定

设 $\hat F=\begin{bmatrix}a&b\\ b&c\end{bmatrix}$。按顺序主子式判据，

$$
\hat F\prec0
\quad\Longleftrightarrow\quad
\Delta_1=a<0,\qquad \Delta_2=ac-b^2>0.
$$

一般实对称矩阵负定时，各阶顺序主子式依次为负、正、负、正，且均不为零。

## 判据未通过时

**上述负定条件只给出充分条件。** 它不成立时，不能据此判系统不稳定。

- 对连续线性定常系统，$f(x)=Ax$，故 $F=A$。可直接检查 $A$ 的[[连续线性定常系统的特征值判据|特征值实部]]。见[[Krasovskii 法例题 · 判据不满足时如何判稳#考试步骤|课件反例]]。
- 对非线性系统，可直接检查 $\dot V=f^T\hat Ff$ 的符号。若 $\dot V\le0$，还可在满足条件时使用 [[LaSalle 不变性原理]]。见[[Exercise-2 第3题 · Krasovskii 法求参数范围#考试步骤|参数题中的边界检验]]。

---
[[05 · 稳定性理论.canvas|05 · 稳定性理论]]　·　[[现代控制理论.canvas|学科总览]]
