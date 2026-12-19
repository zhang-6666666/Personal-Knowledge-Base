---
title: Exercise-2 第1题 · 能控分解、能观分解与传递函数
tags: [现代控制理论, 例题, 线性系统理论]
step: 结构分解
question: 为什么系统有三个状态，传递函数却只有一阶？
---
# Exercise-2 第1题 · 能控分解、能观分解与传递函数

## 题目 · 线性定常系统

$$
\dot x=\begin{bmatrix}
-1&1&0\\0&-1&0\\0&0&2
\end{bmatrix}x+\begin{bmatrix}1\\0\\1\end{bmatrix}u,
\qquad y=\begin{bmatrix}0&1&1\end{bmatrix}x.
$$

(a) 求能控与不能控子系统。

(b) 求能观与不能观子系统。

(c) 求系统传递函数。

## 题目分析

题目要写出**子系统方程**。秩告诉你分成几维，选基决定哪些状态归在一起。

- **输入能驱动哪些方向？** 看 [[能控性与能控分解|能控矩阵]] 的列空间，能控基放前面。
- **哪些初态变化不会反映在输出里？** 解 $Q_ov=0$，找出 [[能观性与能观分解|能观矩阵]] 的零空间，不能观基放最后。

## 逐步计算

两问都从原系统出发。令 $x=Pz$，则 $\bar A=P^{-1}AP,\ \bar B=P^{-1}B,\ \bar C=CP$。下文 $e_i$ 表示单位矩阵的第 $i$ 列。

### (a) 能控分解

$$
Q_c=[B\ AB\ A^2B]=
\begin{bmatrix}1&-1&1\\0&0&0\\1&2&4\end{bmatrix}
\sim\begin{bmatrix}1&-1&1\\0&3&3\\0&0&0\end{bmatrix}.
$$

$\operatorname{rank}Q_c=2$，$\operatorname{Im}Q_c=\operatorname{span}\{B,AB\}$。

主元在第 1、2 列，回到**原矩阵**取 $B,AB$。两列的第二分量都为零，补 $e_2$ 后 $\det P_c=-3$。

$$
P_c=[B\ AB\ e_2]=\begin{bmatrix}1&-1&0\\0&0&1\\1&2&0\end{bmatrix},\quad
P_c^{-1}=\frac13\begin{bmatrix}2&0&1\\-1&0&1\\0&3&0\end{bmatrix}.
$$

$$
P_c^{-1}AP_c=\begin{bmatrix}0&2&2/3\\1&1&-1/3\\0&0&-1\end{bmatrix},
\quad P_c^{-1}B=\begin{bmatrix}1\\0\\0\end{bmatrix},
\quad CP_c=[1\ 2\ 1].
$$

令 $z=P_c^{-1}x$，前两维记作 $z_c$，最后一维记作 $z_{\bar c}$。

$$
\begin{aligned}
\dot z_c&=\begin{bmatrix}0&2\\1&1\end{bmatrix}z_c
+\begin{bmatrix}2/3\\-1/3\end{bmatrix}z_{\bar c}
+\begin{bmatrix}1\\0\end{bmatrix}u,\\
\dot z_{\bar c}&=-z_{\bar c},\\
y&=\begin{bmatrix}1&2\end{bmatrix}z_c+z_{\bar c}.
\end{aligned}
$$

**验算**　$\dot z_{\bar c}$ 不含 $u$ 和 $z_c$。取 $z_{\bar c}(0)=0$，则 $z_{\bar c}$ 恒为零，第一式和输出式就给出能控子系统。

### (b) 能观分解

$$
Q_o=\begin{bmatrix}C\\CA\\CA^2\end{bmatrix}
=\begin{bmatrix}0&1&1\\0&-1&2\\0&1&4\end{bmatrix}
\sim\begin{bmatrix}0&1&1\\0&0&3\\0&0&0\end{bmatrix}.
$$

$\operatorname{rank}Q_o=2$。解 $Q_ov=0$ 得 $3v_3=0,\ v_2+v_3=0$，只有 $v_1$ 自由。取 $v_1=1$ 得不能观基 $e_1$，放在最后。前面补 $e_2,e_3$，故 $\det P_o=1$。

$$
P_o=[e_2\ e_3\ e_1]=\begin{bmatrix}0&0&1\\1&0&0\\0&1&0\end{bmatrix},
\qquad P_o^{-1}=P_o^{\mathsf T}.
$$

$$
P_o^{-1}AP_o=\begin{bmatrix}-1&0&0\\0&2&0\\1&0&-1\end{bmatrix},
\quad P_o^{-1}B=\begin{bmatrix}0\\1\\1\end{bmatrix},
\quad CP_o=[1\ 1\ 0].
$$

令 $w=P_o^{-1}x$，则 $w_o=(x_2,x_3)^{\mathsf T}$，$w_{\bar o}=x_1$。第一行写能观子系统及输出，第二行写不能观部分。

$$
\begin{aligned}
\dot w_o&=\begin{bmatrix}-1&0\\0&2\end{bmatrix}w_o
+\begin{bmatrix}0\\1\end{bmatrix}u,\qquad
y=\begin{bmatrix}1&1\end{bmatrix}w_o,\\
\dot w_{\bar o}&=\begin{bmatrix}1&0\end{bmatrix}w_o-w_{\bar o}+u.
\end{aligned}
$$

**验算**　$w_{\bar o}$ 不出现在 $\dot w_o$ 和 $y$ 中。即使输入能驱动它，输出也看不到它。

### (c) 传递函数

零初值下，[[传递函数]]为 $G(s)=C(sI-A)^{-1}B$。令 $(sI-A)W=B$，先解第二行，再回代。

$$
\begin{aligned}
(s+1)W_2&=0 &&\Rightarrow W_2=0,\\
(s+1)W_1-W_2&=1 &&\Rightarrow W_1=\frac1{s+1},\\
(s-2)W_3&=1 &&\Rightarrow W_3=\frac1{s-2}.
\end{aligned}
$$

$$
G(s)=CW=0\cdot W_1+W_2+W_3=\boxed{\frac1{s-2}}.
$$

> [!question]- 三个状态，为什么传递函数只有一阶？
> $x_1$ 能被输入驱动，却不影响输出。$x_2$ 出现在输出中，但 $\dot x_2=-x_2$，零初值下始终为零。因此只有 $x_3$ 把输入传到输出。由 $\dot x_3=2x_3+u$ 可独立验得 $G(s)=1/(s-2)$。

[[第1题 · 能控分解与能观分解思维导图.canvas|解题思维导图]]　·　[[能控性、能观性与传递函数.canvas|章节白板]]　·　[[现代控制理论.canvas|学科总览]]
