---
title: Exercise-2 第5题 · 全维状态观测器
aliases: [第5题 全维状态观测器设计]
tags: [现代控制理论, 线性系统理论, 例题]
---
# Exercise-2 第5题 · 全维状态观测器

## 第5题

Consider a system described by

$$
\dot x=\begin{bmatrix}1&2&0\\3&-1&1\\0&2&0\end{bmatrix}x
+\begin{bmatrix}0\\0\\1\end{bmatrix}u,\qquad
y=\begin{bmatrix}-1&1&1\end{bmatrix}x.
$$

Design a full dimensional state observer with the eigenvalues $-4,-3\pm j$.

## 同类题怎么做

沿用[《现代控制速成课》第 11 集「状态观测器」](https://www.bilibili.com/video/BV1ojjxzsEp9/?p=11)板书的 $G$ 和系数比较法。下文用 $s$ 表示板书中的 $\lambda$。第 5 题来自题图，[[#视频两例复算|视频中的两道二阶例题]]附在文末。

1. 验证[[能观性与能观分解#秩判据|能观性]]。$Q_o$ 满列秩才能任意配置极点。若秩不足，先检查指定极点是否包含不能观的固定极点。
2. 单输出系统取 $G=[g_1,\ldots,g_n]^T$，写出目标多项式 $f_*(s)=\prod_i(s-p_i)$。
3. 由[[全维状态观测器#为什么配置 A−GC|误差方程]]求 $f(s)=\det(sI-A+GC)$，逐项比较系数求 $G$。
4. 写出 $\dot{\hat x}=(A-GC)\hat x+Bu+Gy$，代回检查极点。

## 中文推导

### 1　判能观

把 $C$ 依次右乘 $A$，每次用行向量与 $A$ 的三列做内积。

$$
\begin{aligned}
CA&=[-1+3,\ -2-1+2,\ 1]=[2,-1,1],\\
CA^2&=(CA)A=[2-3,\ 4+1+2,\ -1]=[-1,7,-1].
\end{aligned}
$$

$$
Q_o=\begin{bmatrix}C\\CA\\CA^2\end{bmatrix}
=\begin{bmatrix}-1&1&1\\2&-1&1\\-1&7&-1\end{bmatrix},
\qquad \det Q_o=6+1+13=20\ne0.
$$

故 $\operatorname{rank}Q_o=3$，三个误差极点都能配置。

### 2　设增益，写目标多项式

只有一个输出，$y-C\hat x$ 是标量。要同时修正三个状态，取 $G=[g_1,g_2,g_3]^T$。因为 $j^2=-1$，共轭因子相乘有

$$
\begin{aligned}
f_*(s)&=(s+4)(s+3-j)(s+3+j)\\
&=(s+4)\big[(s+3)^2+1\big]\\
&=(s+4)(s^2+6s+10)=s^3+10s^2+34s+40.
\end{aligned}
$$

### 3　展开实际特征多项式

$C$ 的第一项为 $-1$，所以 $GC$ 的第一列是 $-G$。从 $A$ 减去这一列时要加上 $G$。

$$
GC=\begin{bmatrix}-g_1&g_1&g_1\\-g_2&g_2&g_2\\-g_3&g_3&g_3\end{bmatrix},\quad
A-GC=\begin{bmatrix}
1+g_1&2-g_1&-g_1\\
3+g_2&-1-g_2&1-g_2\\
g_3&2-g_3&-g_3
\end{bmatrix}.
$$

$$
f(s)=\begin{vmatrix}
s-1-g_1&-2+g_1&g_1\\
-3-g_2&s+1+g_2&-1+g_2\\
-g_3&-2+g_3&s+g_3
\end{vmatrix}.
$$

用[[全维状态观测器#单输出系数比较法|行列式对每一行的线性性]]，先算不含 $G$ 的部分，再分别把第 1、2、3 行换成 $C$。每个行列式都沿第一行展开。

$$
\begin{aligned}
D_0&=\begin{vmatrix}s-1&-2&0\\-3&s+1&-1\\0&-2&s\end{vmatrix}\\
&=(s-1)[s(s+1)-2]-6s=s^3-9s+2,\\[4pt]
D_1&=\begin{vmatrix}-1&1&1\\-3&s+1&-1\\0&-2&s\end{vmatrix}\\
&=-[s(s+1)-2]+3s+6=-s^2+2s+8,\\[4pt]
D_2&=\begin{vmatrix}s-1&-2&0\\-1&1&1\\0&-2&s\end{vmatrix}\\
&=(s-1)(s+2)-2s=s^2-s-2,\\[4pt]
D_3&=\begin{vmatrix}s-1&-2&0\\-3&s+1&-1\\-1&1&1\end{vmatrix}\\
&=(s-1)(s+2)-8=s^2+s-10.
\end{aligned}
$$

按同次幂合并得

$$
\begin{aligned}
f(s)&=D_0+g_1D_1+g_2D_2+g_3D_3\\
&=s^3+(-g_1+g_2+g_3)s^2\\
&\quad +(2g_1-g_2+g_3-9)s+8g_1-2g_2-10g_3+2.
\end{aligned}
$$

### 4　比较系数

依次比较 $s^2,s,1$，把常数移到右边。

$$
\begin{cases}
-g_1+g_2+g_3=10 &(1)\\
2g_1-g_2+g_3=43 &(2)\\
8g_1-2g_2-10g_3=38 &(3)
\end{cases}
$$

$(1)+(2)$ 得 $g_1+2g_3=53$。$(3)+2(1)$ 得 $6g_1-8g_3=58$。将 $g_1=53-2g_3$ 代入后式，得 $318-20g_3=58$，故

$$
g_3=13,\quad g_1=27,\quad g_2=10+27-13=24.
$$

### 5　写出观测器并验算

$$
\boxed{\dot{\hat x}=
\begin{bmatrix}28&-25&-27\\27&-25&-23\\13&-11&-13\end{bmatrix}\hat x
+\begin{bmatrix}0\\0\\1\end{bmatrix}u
+\begin{bmatrix}27\\24\\13\end{bmatrix}y}
$$

代回数值矩阵独立验算。对三阶矩阵 $F=A-GC$，$s^2$ 项是负迹，$s$ 项是三个二阶主子式之和，常数项是负行列式。

$$
-\operatorname{tr}F=10,\qquad -25-13+72=34,\qquad -\det F=40.
$$

所以特征多项式确为 $(s+4)[(s+3)^2+1]$，误差随时间趋于零。

## 考试推荐写法

**Answer**

**1. Observability**

$$
Q_o=\begin{bmatrix}C\\CA\\CA^2\end{bmatrix}
=\begin{bmatrix}-1&1&1\\2&-1&1\\-1&7&-1\end{bmatrix},
\quad\det Q_o=20\ne0.
$$

The system is completely observable.

**2. Observer pole placement**

Let $\dot{\hat x}=A\hat x+Bu+G(y-C\hat x)$, where $G=[g_1,g_2,g_3]^T$.
Then $e=x-\hat x$ satisfies $\dot e=(A-GC)e$.

$$
f_*(s)=(s+4)[(s+3)^2+1]=s^3+10s^2+34s+40.
$$

$$
\begin{aligned}
\det(sI-A+GC)
&=\begin{vmatrix}s-1-g_1&-2+g_1&g_1\\-3-g_2&s+1+g_2&-1+g_2\\-g_3&-2+g_3&s+g_3\end{vmatrix}\\
&=s^3+(-g_1+g_2+g_3)s^2\\
&\quad +(2g_1-g_2+g_3-9)s\\
&\quad +8g_1-2g_2-10g_3+2.
\end{aligned}
$$

Equating coefficients gives

$$
\begin{cases}
-g_1+g_2+g_3=10\\
2g_1-g_2+g_3=43\\
8g_1-2g_2-10g_3=38
\end{cases}
\quad\Longrightarrow\quad G=\begin{bmatrix}27\\24\\13\end{bmatrix}.
$$

**3. Full-order observer**

$$
\begin{aligned}
\dot{\hat x}&=(A-GC)\hat x+Bu+Gy\\
&=\begin{bmatrix}28&-25&-27\\27&-25&-23\\13&-11&-13\end{bmatrix}\hat x
+\begin{bmatrix}0\\0\\1\end{bmatrix}u
+\begin{bmatrix}27\\24\\13\end{bmatrix}y.
\end{aligned}
$$

The eigenvalues of $A-GC$ are $-4$ and $-3\pm j$, as required.

## 视频两例复算

根据第 11 集公开预览板书复算。两例都取 $G=[g_1,g_2]^T$，用 $\dot{\hat x}=(A-GC)\hat x+Bu+Gy$。

**二重极点 $-10,-10$**　$A=\begin{bmatrix}1&0\\0&0\end{bmatrix}$，$B=[1,1]^T$，$C=[2,-1]$。

$$
Q_o=\begin{bmatrix}2&-1\\2&0\end{bmatrix},\quad \det Q_o=2,\quad
f_*(s)=(s+10)^2=s^2+20s+100.
$$

$$
f(s)=s^2+(2g_1-g_2-1)s+g_2
\quad\Longrightarrow\quad g_2=100,\quad g_1=\frac{121}{2}.
$$

**相异实极点 $-3,-4$**　$A=\begin{bmatrix}1&-3\\2&-4\end{bmatrix}$，$B=[3,2]^T$，$C=[1,-2]$。

$$
Q_o=\begin{bmatrix}1&-2\\-3&5\end{bmatrix},\quad \det Q_o=-1,\quad
f_*(s)=(s+3)(s+4)=s^2+7s+12.
$$

$$
f(s)=s^2+(3+g_1-2g_2)s+2-g_2
\quad\Longrightarrow\quad g_2=-10,\quad g_1=-16.
$$

从二阶到三阶，多出一个待定增益和一个系数方程。三阶只核对迹与行列式会漏掉 $s$ 项。

---
[[全维状态观测器|知识点]]　·　[[全维状态观测器.canvas|章节白板]]　·　[[现代控制理论.canvas|学科总览]]
