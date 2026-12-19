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

## 逐步计算

**Answer**

### (a) Controllability decomposition

$$
Q_c=[B\ AB\ A^2B]=
\begin{bmatrix}1&-1&1\\0&0&0\\1&2&4\end{bmatrix},
\quad \operatorname{rank}Q_c=2.
$$

$$
\operatorname{Im}Q_c=\operatorname{span}\{B,AB\}
=\operatorname{span}\{e_1,e_3\}.
$$

Let $P_c=[e_1\ e_3\ e_2]$, $z=P_c^Tx=(x_1,x_3,x_2)^T$.

$$
\begin{aligned}
\dot z_c&=\begin{bmatrix}-1&0\\0&2\end{bmatrix}z_c
+\begin{bmatrix}1\\0\end{bmatrix}z_{\bar c}
+\begin{bmatrix}1\\1\end{bmatrix}u,\\
\dot z_{\bar c}&=-z_{\bar c},\qquad
y=[0\ 1]z_c+z_{\bar c}.
\end{aligned}
$$

Here $z_c=(x_1,x_3)^T$ is controllable and $z_{\bar c}=x_2$ is uncontrollable.

### (b) Observability decomposition

$$
Q_o=\begin{bmatrix}C\\CA\\CA^2\end{bmatrix}
=\begin{bmatrix}0&1&1\\0&-1&2\\0&1&4\end{bmatrix},
\quad\operatorname{rank}Q_o=2.
$$

$$
Q_ov=0\Rightarrow v_2=v_3=0
\Rightarrow\ker Q_o=\operatorname{span}\{e_1\}.
$$

Let $P_o=[e_2\ e_3\ e_1]$, $w=P_o^Tx=(x_2,x_3,x_1)^T$.

$$
\begin{aligned}
\dot w_o&=\begin{bmatrix}-1&0\\0&2\end{bmatrix}w_o
+\begin{bmatrix}0\\1\end{bmatrix}u,\quad y=[1\ 1]w_o,\\
\dot w_{\bar o}&=[1\ 0]w_o-w_{\bar o}+u.
\end{aligned}
$$

Here $w_o=(x_2,x_3)^T$ is observable and $w_{\bar o}=x_1$ is unobservable.

### (c) Transfer function

For $x(0)=0$, let $(sI-A)W=B$. Then

$$
(s+1)W_2=0,\quad(s-2)W_3=1.
$$

$$
G(s)=C(sI-A)^{-1}B=CW=W_2+W_3
=\boxed{\frac1{s-2}}.
$$

[[第1题 · 能控分解与能观分解思维导图.canvas|解题思维导图]]　·　[[能控性、能观性与传递函数.canvas|章节白板]]　·　[[现代控制理论.canvas|学科总览]]
