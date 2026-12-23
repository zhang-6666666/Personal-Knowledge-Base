---
title: 例5-4、5-5 · 李雅普诺夫直接法与 LaSalle 判稳
aliases: [例5-4 · 李雅普诺夫直接法, 例5-5 · LaSalle 不变性原理]
tags: [现代控制理论, 例题, 稳定性]
---
# 例5-4、5-5 · 李雅普诺夫直接法与 LaSalle 判稳

## 题目

**例5-4**　试确定用如下状态方程描述的系统的平衡态稳定性。

$$
\begin{cases}
x_1'=x_2,\\
x_2'=-x_1-x_2.
\end{cases}
$$

**例5-5**　试确定例5-4的系统的平衡态稳定性。

## 考试步骤

**Answer（解答）**

**1. Find the equilibrium.（求平衡点。）**

$$
\dot x=0
\ \Longrightarrow\
\begin{cases}
x_2=0,\\
-x_1-x_2=0
\end{cases}
\ \Longrightarrow\
x_e=(0,0)^T.
$$

The origin is the unique equilibrium.（原点是唯一的平衡点。）

**2. Choose a Lyapunov function.（选取李雅普诺夫函数。）**

$$
V(x)=x_1^2+x_2^2=\|x\|^2.
$$

$$
V(0)=0,\qquad V(x)>0\quad(x\ne0),\qquad
\lim_{\|x\|\to\infty}V(x)=\infty.
$$

Thus $V$ is positive definite and radially unbounded.（因此，$V$ 正定且径向无界。）

**3. Differentiate along trajectories.（沿系统轨迹求导。）**

$$
\begin{aligned}
\dot V(x)
&=2x_1\dot x_1+2x_2\dot x_2\\
&=2x_1x_2+2x_2(-x_1-x_2)\\
&=-2x_2^2\le 0.
\end{aligned}
$$

Since $\dot V$ is negative semidefinite, the origin is Lyapunov stable.（由于 $\dot V$ 负半定，原点是李雅普诺夫稳定的。）

**4. Apply LaSalle’s invariance principle.（应用 LaSalle 不变性原理。）**

$$
E=\{x:\dot V(x)=0\}=\{(x_1,x_2)^T:x_2=0\}.
$$

For a trajectory to remain in $E$, it must satisfy（若轨迹始终留在 $E$ 中，则必须满足）

$$
x_2(t)\equiv0
\ \Longrightarrow\
\dot x_2(t)\equiv0
\ \Longrightarrow\
-x_1(t)-x_2(t)\equiv0
\ \Longrightarrow\
x_1(t)\equiv0.
$$

The largest invariant set in $E$ is $M=\{0\}$.（$E$ 中的最大不变集只含原点。）

Every sublevel set $\{x:V(x)\le c\}$ with $c>0$ is compact and positively invariant.（对任意 $c>0$，该子水平集都是紧的正不变集。）

By LaSalle’s invariance principle, every trajectory converges to the origin. Hence the origin is **globally asymptotically stable**.（由 LaSalle 不变性原理，所有轨迹都趋于原点。结合第 3 步，原点**全局渐近稳定**。）

---
[[李雅普诺夫直接法]]　·　[[正定性与径向无界性]]　·　[[最大不变集]]　·　[[LaSalle 不变性原理]]　·　[[05 · 稳定性理论.canvas|05 · 稳定性理论]]
