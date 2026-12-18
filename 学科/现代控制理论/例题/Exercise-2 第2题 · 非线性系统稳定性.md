---
title: Exercise-2 第2题 · 非线性系统稳定性
aliases:
  - 李雅普诺夫直接法与 LaSalle 不变性原理
tags:
  - 现代控制理论
  - 例题
  - 稳定性
step: 判稳
question: 为什么速度为零时，系统仍可能离开当前状态？
---
# Exercise-2 第2题 · 非线性系统稳定性

## 题目 · 判断系统的稳定性

$$
\begin{cases}
\dot x_1=x_2,\\
\dot x_2=-x_1^3-x_2.
\end{cases}
$$

## 考试推荐写法

**Answer**

**Equilibrium**

$$
\dot x_1=\dot x_2=0
\ \Rightarrow\ x_2=0,\quad x_1^3=0
\ \Rightarrow\ x_e=(0,0)^{\mathsf T}.
$$

**Lyapunov function**

$$
V(x)=\int_0^{x_1}s^3\,\mathrm ds+\tfrac12x_2^2
=\tfrac14x_1^4+\tfrac12x_2^2.
$$

$V$ is positive definite and radially unbounded.

$$
\begin{aligned}
\dot V &=x_1^3\dot x_1+x_2\dot x_2\\
&=x_1^3x_2+x_2(-x_1^3-x_2)=-x_2^2\le 0.
\end{aligned}
$$

Thus the origin is stable and all trajectories are bounded.

**LaSalle’s invariance principle**

$$
E=\{x:\dot V=0\}=\{x:x_2=0\}.
$$

For a trajectory to remain in $E$,

$$
x_2(t)\equiv 0
\ \Rightarrow\ \dot x_2=-x_1^3=0
\ \Rightarrow\ x_1=0.
$$

The largest invariant subset of $E$ is $\{0\}$. By LaSalle’s invariance principle, the origin is **globally asymptotically stable**.

> [!tip] 考前速记
> 1. [[李雅普诺夫直接法#二阶系统的能量法|能量法]]：对 $x_1^3$ 积分，再加 $\tfrac12x_2^2$。检查 $V$ 是否[[正定性与径向无界性|正定且径向无界]]。
> 2. [[LaSalle 不变性原理]]：$\dot V=0$ 只说明此刻 $x_2=0$。要一直保持 $x_2=0$，还须 $\dot x_2=0$。代回原方程，确认[[最大不变集]]只有[[平衡点与稳定性|原点]]。

## 考后复盘

> [!question]- 为什么速度为零时，系统仍可能离开当前状态？
> 在 $(1,0)$ 处，速度 $x_2=0$，但加速度 $\dot x_2=-1$。瞬时静止不能保证一直静止。

> [!note]- 若题目要求线性化，怎样直接写出矩阵？
> 本题在原点展开，直接保留一次项，得 $\dot x_1=x_2$、$\dot x_2=-x_2$。按 $x_1,x_2$ 的顺序读出系数即可。
>
> $$
> A=\begin{pmatrix}0&1\\0&-1\end{pmatrix},
> \qquad \det(\lambda I-A)=\lambda(\lambda+1).
> $$
>
> 上三角矩阵的[[特征值]]可从对角线直接读出，为 $0,-1$。存在零根，间接法无法判稳。沿 $x_2=0$，线性模型给出 $\dot x_2=0$，原系统却有 $\dot x_2=-x_1^3$。详见[[线性化判稳的边界]]。

[[第2题 · 稳定性判定思维导图.canvas|打开解题思维导图]]　·　[[非线性系统稳定性.canvas|非线性系统稳定性]]　·　[[学科知识地图.canvas|学科知识地图]]
