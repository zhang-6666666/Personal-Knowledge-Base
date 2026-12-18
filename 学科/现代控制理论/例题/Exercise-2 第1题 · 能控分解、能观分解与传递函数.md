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

## 通用方法 · 先确定子空间，再换坐标

题目要求 **find the subsystems**，要写出各部分的方程。秩只决定各部分有几维，具体方向由列空间或零空间决定。

[[#逐步计算|跟着例题计算]]　·　[[#考试推荐写法|查看英文答卷]]　·　[[#最后再看 · 本题为什么可以直接重排坐标|对照简便方法]]

### 1 · 分清两种选基方法

设 $\dot x=Ax+Bu,\ y=Cx+Du$ 为 $n$ 阶线性定常系统。本题 $n=3$，$D=0$。

| 要求 | 计算 | 用哪些向量组成变换矩阵 |
| --- | --- | --- |
| [[能控性与能控分解\|能控分解]] | $Q_c=[B\ AB\ \cdots\ A^{n-1}B]$ | 取原 $Q_c$ 的主元列，放在前面，再向右补基 |
| [[能观性与能观分解\|能观分解]] | 将 $C,CA,\ldots,CA^{n-1}$ 自上而下叠成 $Q_o$ | 解 $Q_ov=0$，将解空间的基放在后面，向左补基 |

**为什么选法不同？**

- $\operatorname{Im}Q_c$ 是 $Q_c$ 的列空间，即各列的所有线性组合。它给出从零初态出发，输入能够到达的方向。若秩为 $r_c$，就要找 $r_c$ 个独立方向。
- $\ker Q_o$ 是使 $Q_ov=0$ 的所有向量 $v$ 组成的零空间。初态相差这样的 $v$ 时，同一输入产生相同输出。若秩为 $r_o$，就有 $n-r_o$ 个独立的**不能观**方向。

**怎样补基？** 基是一组能张成目标空间的线性无关向量。先保留已求出的基，依次尝试标准基向量 $e_1,\ldots,e_n$（$e_i$ 仅第 $i$ 个分量为 1，其余为 0）。加入后秩增加就保留，否则跳过，直至共 $n$ 列。此时变换矩阵可逆。若秩为 $n$，则系统完全能控或完全能观。若秩为 0，则相应的能控或能观部分为零维。

### 2 · 换坐标并检查零块

取常数可逆矩阵 $T$，令 $x=Tz$，则 $z=T^{-1}x$。把 $x=Tz$ 代入原方程得

$$
T\dot z=ATz+Bu,\qquad y=CTz+Du.
$$

状态方程两边左乘 $T^{-1}$，得到

$$
\boxed{\bar A=T^{-1}AT,\quad \bar B=T^{-1}B,\quad
\bar C=CT,\quad \bar D=D.}
$$

(a)、(b) 分别从原系统出发，独立计算。用前 $r$ 个新坐标作第一组，其余作第二组。检查下面的零块，星号表示允许非零。

$$
\begin{array}{c|ccc}
&\bar A&\bar B&\bar C\\ \hline
\text{能控在前}&
\begin{bmatrix} *&*\\0&*\end{bmatrix}&
\begin{bmatrix} *\\0\end{bmatrix}&
\begin{bmatrix} *&*\end{bmatrix}\\[6pt]
\text{能观在前}&
\begin{bmatrix} *&0\\ *&*\end{bmatrix}&
\begin{bmatrix} *\\ *\end{bmatrix}&
\begin{bmatrix} *&0\end{bmatrix}
\end{array}
$$

- 能控分解中，输入和前一组状态均不能驱动后一组。因此 $\bar B$ 下块与 $\bar A$ 左下块为零。
- 能观分解中，后一组状态既不能影响前一组，也不能影响输出。因此 $\bar A$ 右上块与 $\bar C$ 右块为零。

### 3 · 由状态方程求传递函数

在零初值下，[[传递函数]]为 $G(s)=C(sI-A)^{-1}B+D$。计算时可先解线性方程组 $(sI-A)W=B$，再求 $CW+D$。这与计算逆矩阵后乘 $B$ 等价，适用于一般的 $A$。

## 逐步计算

### (a) 能控分解 · 原矩阵的哪些列可以作基

**第一步　逐列求能控矩阵。** 从 $B$ 开始，每次左乘一次 $A$。

$$
B=\begin{bmatrix}1\\0\\1\end{bmatrix},\quad
AB=\begin{bmatrix}-1\\0\\2\end{bmatrix},\quad
A^2B=A(AB)=\begin{bmatrix}1\\0\\4\end{bmatrix}.
$$

对 $Q_c$ 作行消元。先用第 3 行减去第 1 行，再交换第 2、3 行。

$$
Q_c=\begin{bmatrix}1&-1&1\\0&0&0\\1&2&4\end{bmatrix}
\ \sim\
\begin{bmatrix}1&-1&1\\0&3&3\\0&0&0\end{bmatrix}.
$$

每个非零行的首个非零元称为主元。主元在第 1、2 列，故 $r_c=2$。按列号回到**原矩阵**取基

$$
v_1=B,\qquad v_2=AB,\qquad
\operatorname{Im}Q_c=\operatorname{span}\{v_1,v_2\}.
$$

$\operatorname{span}\{v_1,v_2\}$ 表示所有 $av_1+bv_2$。第 3 列 $A^2B=2v_1+v_2$，没有增加新方向。行消元能定位主元列，但直接用消元后的列可能改变原来的状态方向。

**第二步　补基并求逆。** 已有两列，还差一列。试加 $e_1$ 时，$e_1=(2v_1-v_2)/3$，秩不增加。试加 $e_2$ 时，前两列的第二个分量均为 0，而 $e_2$ 的第二个分量为 1，故保留 $e_2$。

$$
T_c=[B\ AB\ e_2]
=\begin{bmatrix}1&-1&0\\0&0&1\\1&2&0\end{bmatrix},
\qquad \det T_c=-3\ne0.
$$

由 $x=T_cz$ 反解各分量，就能读出 $T_c^{-1}$。一般也可对增广矩阵 $[T_c\ I]$ 行消元至 $[I\ T_c^{-1}]$。

$$
\begin{cases}
x_1=z_1-z_2,\\
x_2=z_3,\\
x_3=z_1+2z_2
\end{cases}
\Longrightarrow
\begin{cases}
z_1=(2x_1+x_3)/3,\\
z_2=(x_3-x_1)/3,\\
z_3=x_2.
\end{cases}
$$

$$
T_c^{-1}=\frac13
\begin{bmatrix}2&0&1\\-1&0&1\\0&3&0\end{bmatrix}.
$$

**第三步　计算三个变换后的矩阵。**

$$
\begin{aligned}
AT_c&=[AB\ A^2B\ Ae_2]
=\begin{bmatrix}-1&1&1\\0&0&-1\\2&4&0\end{bmatrix},\\
\bar A_c&=T_c^{-1}(AT_c)
=\begin{bmatrix}0&2&2/3\\1&1&-1/3\\0&0&-1\end{bmatrix},\\
\bar B_c&=T_c^{-1}B=\begin{bmatrix}1\\0\\0\end{bmatrix},
\qquad \bar C_c=CT_c=\begin{bmatrix}1&2&1\end{bmatrix}.
\end{aligned}
$$

**第四步　按 $2+1$ 分块。** 前两行写 $\dot z_1,\dot z_2$，最后一行写 $\dot z_3$。令 $z_c=(z_1,z_2)^{\mathsf T}$，$z_{\bar c}=z_3$。

$$
\begin{aligned}
\dot z_c&=\begin{bmatrix}0&2\\1&1\end{bmatrix}z_c
+\begin{bmatrix}2/3\\-1/3\end{bmatrix}z_{\bar c}
+\begin{bmatrix}1\\0\end{bmatrix}u,\\
\dot z_{\bar c}&=-z_{\bar c},\\
y&=\begin{bmatrix}1&2\end{bmatrix}z_c+z_{\bar c}.
\end{aligned}
$$

不能控部分满足 $\dot z_{\bar c}=-z_{\bar c}$，与输入无关。单独取能控子系统时令 $z_{\bar c}(0)=0$，此后 $z_{\bar c}(t)\equiv0$，第一式和输出式中含 $z_{\bar c}$ 的项才可删除。

**验算**　取左上角的 $2\times2$ 块为 $A_c$、输入向量的前两行为 $B_c$，得到 $[B_c\ A_cB_c]=\begin{bmatrix}1&0\\0&1\end{bmatrix}$，秩为 2。

### (b) 能观分解 · 从齐次方程找不能观方向

**第一步　逐行求能观矩阵。** 从 $C$ 开始，每次右乘一次 $A$。

$$
C=[0\ 1\ 1],\qquad CA=[0\ {-1}\ 2],\qquad CA^2=[0\ 1\ 4].
$$

对 $Q_o$ 依次作 $R_2\leftarrow R_2+R_1$、$R_3\leftarrow R_3-R_1$、$R_3\leftarrow R_3-R_2$，其中 $R_i$ 表示第 $i$ 行。

$$
Q_o=\begin{bmatrix}0&1&1\\0&-1&2\\0&1&4\end{bmatrix}
\ \sim\
\begin{bmatrix}0&1&1\\0&0&3\\0&0&0\end{bmatrix}.
$$

**第二步　解 $Q_ov=0$。** 由阶梯形矩阵得

$$
\begin{cases}v_2+v_3=0,\\3v_3=0\end{cases}
\Longrightarrow v_2=v_3=0,\quad v_1\text{ 自由}.
$$

因此 $r_o=2$，不能观方向有 $3-2=1$ 个。令自由变量 $v_1=1$，得到 $\ker Q_o=\operatorname{span}\{e_1\}$。若有多个自由变量，每次取其中一个为 1，其余为 0，分别解出基向量。

**第三步　把不能观基放在最后，向左补基。** 已有 $e_1$，再选 $e_2,e_3$ 即可补足三列。令 $x=T_ow$，用 $w$ 表示这一次的新坐标，避免与 (a) 混淆。

$$
T_o=[e_2\ e_3\ e_1]=
\begin{bmatrix}0&0&1\\1&0&0\\0&1&0\end{bmatrix},
\qquad \det T_o=1.
$$

由 $x_1=w_3,\ x_2=w_1,\ x_3=w_2$ 得

$$
T_o^{-1}=\begin{bmatrix}0&1&0\\0&0&1\\1&0&0\end{bmatrix}.
$$

**第四步　变换并分块。**

$$
\begin{aligned}
AT_o&=[Ae_2\ Ae_3\ Ae_1]
=\begin{bmatrix}1&0&-1\\-1&0&0\\0&2&0\end{bmatrix},\\
\bar A_o&=T_o^{-1}(AT_o)
=\begin{bmatrix}-1&0&0\\0&2&0\\1&0&-1\end{bmatrix},\\
\bar B_o&=T_o^{-1}B=\begin{bmatrix}0\\1\\1\end{bmatrix},
\qquad \bar C_o=CT_o=\begin{bmatrix}1&1&0\end{bmatrix}.
\end{aligned}
$$

令 $w_o=(w_1,w_2)^{\mathsf T}$，$w_{\bar o}=w_3$。前两行和输出式构成能观子系统，最后一行描述不能观部分。

$$
\begin{aligned}
\dot w_o&=\begin{bmatrix}-1&0\\0&2\end{bmatrix}w_o
+\begin{bmatrix}0\\1\end{bmatrix}u,\qquad
y=\begin{bmatrix}1&1\end{bmatrix}w_o,\\
\dot w_{\bar o}&=\begin{bmatrix}1&0\end{bmatrix}w_o-w_{\bar o}+u.
\end{aligned}
$$

**验算**　右上块和输出矩阵的最后一列均为零。能观子系统的能观矩阵为 $\begin{bmatrix}1&1\\-1&2\end{bmatrix}$，行列式为 $3\ne0$。不能观部分仍可受 $u$ 驱动。

### (c) 传递函数 · 解线性方程组

取 $x(0)=0$。令 $W=(sI-A)^{-1}B=(W_1,W_2,W_3)^{\mathsf T}$，则

$$
\begin{bmatrix}
s+1&-1&0\\0&s+1&0\\0&0&s-2
\end{bmatrix}
\begin{bmatrix}W_1\\W_2\\W_3\end{bmatrix}
=\begin{bmatrix}1\\0\\1\end{bmatrix}.
$$

逐行求解，先用第二行求 $W_2$，再回代第一行。

$$
\begin{aligned}
(s+1)W_2&=0 &&\Rightarrow W_2=0,\\
(s+1)W_1-W_2&=1 &&\Rightarrow W_1=\frac1{s+1},\\
(s-2)W_3&=1 &&\Rightarrow W_3=\frac1{s-2}.
\end{aligned}
$$

$$
G(s)=CW+D=0\cdot W_1+W_2+W_3=\boxed{\frac1{s-2}}.
$$

## 考试推荐写法

**Answer**

Let $e_i$ be the $i$-th standard basis vector. Use $x=Tz$ with $\bar A=T^{-1}AT,\ \bar B=T^{-1}B,\ \bar C=CT$.

### (a) Controllability decomposition

$$
Q_c=[B\ AB\ A^2B]=
\begin{bmatrix}1&-1&1\\0&0&0\\1&2&4\end{bmatrix}
\sim\begin{bmatrix}1&-1&1\\0&3&3\\0&0&0\end{bmatrix}.
$$

$\operatorname{rank}Q_c=2$, $\operatorname{Im}Q_c=\operatorname{span}\{B,AB\}$. Choose

$$
T_c=[B\ AB\ e_2]=\begin{bmatrix}1&-1&0\\0&0&1\\1&2&0\end{bmatrix},\quad
T_c^{-1}=\frac13\begin{bmatrix}2&0&1\\-1&0&1\\0&3&0\end{bmatrix}.
$$

$$
T_c^{-1}AT_c=\begin{bmatrix}0&2&2/3\\1&1&-1/3\\0&0&-1\end{bmatrix},
\quad T_c^{-1}B=\begin{bmatrix}1\\0\\0\end{bmatrix},
\quad CT_c=[1\ 2\ 1].
$$

Let $z_c=(z_1,z_2)^{\mathsf T}$ and $z_{\bar c}=z_3$.

**Controllable subsystem** ($z_{\bar c}=0$)

$$
\dot z_c=\begin{bmatrix}0&2\\1&1\end{bmatrix}z_c+
\begin{bmatrix}1\\0\end{bmatrix}u,\qquad y_c=[1\ 2]z_c.
$$

**Uncontrollable part** $\dot z_{\bar c}=-z_{\bar c}$.

In the full system, add $(2/3,-1/3)^{\mathsf T}z_{\bar c}$ to $\dot z_c$ and $z_{\bar c}$ to $y_c$.

### (b) Observability decomposition

$$
Q_o=\begin{bmatrix}C\\CA\\CA^2\end{bmatrix}
=\begin{bmatrix}0&1&1\\0&-1&2\\0&1&4\end{bmatrix}
\sim\begin{bmatrix}0&1&1\\0&0&3\\0&0&0\end{bmatrix}.
$$

$\operatorname{rank}Q_o=2$. Solving $Q_ov=0$ gives $v_2=v_3=0$, so $\ker Q_o=\operatorname{span}\{e_1\}$.

$$
T_o=[e_2\ e_3\ e_1]=\begin{bmatrix}0&0&1\\1&0&0\\0&1&0\end{bmatrix},
\qquad T_o^{-1}=T_o^{\mathsf T}.
$$

$$
T_o^{-1}AT_o=\begin{bmatrix}-1&0&0\\0&2&0\\1&0&-1\end{bmatrix},
\quad T_o^{-1}B=\begin{bmatrix}0\\1\\1\end{bmatrix},
\quad CT_o=[1\ 1\ 0].
$$

Let $w=T_o^{-1}x$, $w_o=(w_1,w_2)^{\mathsf T}$ and $w_{\bar o}=w_3$.

**Observable subsystem**

$$
\dot w_o=\begin{bmatrix}-1&0\\0&2\end{bmatrix}w_o+
\begin{bmatrix}0\\1\end{bmatrix}u,\quad y=[1\ 1]w_o.
$$

**Unobservable part** $\dot w_{\bar o}=[1\ 0]w_o-w_{\bar o}+u$.

### (c) Transfer function

For $x(0)=0$, solve $(sI-A)W=B$.

$$
W=\begin{bmatrix}1/(s+1)\\0\\1/(s-2)\end{bmatrix},\qquad
G(s)=C(sI-A)^{-1}B=CW=\boxed{\frac1{s-2}}.
$$

## 最后再看 · 本题为什么可以直接重排坐标

能控分解中选基不唯一。由 (a) 的两列 $B,AB$ 可直接构造

$$
e_1=\frac{2B-AB}{3},\quad e_3=\frac{B+AB}{3}.
$$

两者线性无关，且能控子空间恰为二维。因此

$$
\operatorname{span}\{B,AB\}
=\operatorname{span}\{e_1,e_3\}
=\{(a,0,b)^{\mathsf T}:a,b\in\mathbb R\}.
$$

改用 $T'_c=[e_1\ e_3\ e_2]$，新坐标就变成 $(x_1,x_3,x_2)^{\mathsf T}$。这与上文选取的 $T_c$ 描述同一个能控子空间，只是基不同。

| 原坐标 | 能控性 | 能观性 | 零初态下对输出的影响 |
| --- | --- | --- | --- |
| $x_1$ | 能控 | 不能观 | 输入能驱动它，但它不影响输出 |
| $x_2$ | 不能控 | 能观 | $x_2(t)=e^{-t}x_2(0)$，零初态下恒为零 |
| $x_3$ | 能控 | 能观 | $\dot x_3=2x_3+u$，故传递函数只有一阶 |

> [!warning] 直接按坐标分组的条件
> $Q_c$ 的非零行数等于秩时，才可按这些行对应的坐标直接取能控基。对 $Q_o$ 则检查非零列数是否等于秩。仅看非零位置可能把相互依赖的方向当成独立方向。
>
> 例如 $A=I_2,\ B=(1,1)^{\mathsf T}$ 时，$Q_c=[B\ AB]=\begin{bmatrix}1&1\\1&1\end{bmatrix}$。两行均非零，秩却只有 1。从零初态只能到达 $(a,a)^{\mathsf T}$。此时可取 $T=[B\ e_1]$ 完成分解，交换坐标无法分离两个部分。

[[第1题 · 能控分解与能观分解思维导图.canvas|解题思维导图]]　·　[[能控性、能观性与传递函数.canvas|章节白板]]　·　[[现代控制理论.canvas|学科总览]]
