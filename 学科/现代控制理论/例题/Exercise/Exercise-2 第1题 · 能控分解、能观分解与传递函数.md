# 题目

1\. Consider the system<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（考虑下列系统。）</span>

$$
\dot x=
\begin{bmatrix}-1&1&0\\0&-1&0\\0&0&2\end{bmatrix}x+
\begin{bmatrix}1\\0\\1\end{bmatrix}u
\qquad y=\begin{bmatrix}0&1&1\end{bmatrix}x,
$$

(a) Find the controllable subsystem and the uncontrollable subsystem.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求能控子系统和不能控子系统。）</span>

(b) Find the observable subsystem and the unobservable subsystem.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求能观子系统和不能观子系统。）</span>

(c) Determine the transfer function of the system.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求系统的传递函数。）</span>

# 考试步骤

**Answer**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（解答）</span>

**(a) 1. Find the controllable subspace.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求能控子空间。）</span>

$$
Q_c=[B\;\;AB\;\;A^2B]
=\begin{bmatrix}1&-1&1\\0&0&0\\1&2&4\end{bmatrix},
\qquad \operatorname{rank}Q_c=2.
$$

The first two columns are independent and span the plane $x_2=0$.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（前两列线性无关，张成平面 x₂＝0。）</span>

$$
\det\begin{bmatrix}1&-1\\1&2\end{bmatrix}=3,\qquad
\operatorname{Im}Q_c=\operatorname{span}\{e_1,e_3\}.
$$

**2. Complete the basis with $e_2$ and transform the system.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（用 e₂ 补全基，作坐标变换。）</span>

$$
P_c=[e_1\;\;e_3\;\;e_2],\qquad P_c^{-1}=P_c^T,\qquad
x=P_c\bar x.
$$

$$
\bar x=P_c^Tx=\begin{bmatrix}x_1\\x_3\\x_2\end{bmatrix}.
$$

$$
\bar A=P_c^TAP_c=\begin{bmatrix}-1&0&1\\0&2&0\\0&0&-1\end{bmatrix},
$$

$$
\bar B=P_c^TB=\begin{bmatrix}1\\1\\0\end{bmatrix},
\quad \bar C=CP_c=\begin{bmatrix}0&1&1\end{bmatrix}.
$$

**3. Write the two subsystems.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（写出能控与不能控子系统。）</span>

$$
\begin{aligned}
\bar x_c&=(x_1,x_3)^T,\qquad \bar x_{\bar c}=x_2,\\
\dot{\bar x}_c&=\begin{bmatrix}-1&0\\0&2\end{bmatrix}\bar x_c+
\begin{bmatrix}1\\0\end{bmatrix}\bar x_{\bar c}
+\begin{bmatrix}1\\1\end{bmatrix}u,\\
\dot{\bar x}_{\bar c}&=-\bar x_{\bar c},\qquad
y=\begin{bmatrix}0&1\end{bmatrix}\bar x_c+\bar x_{\bar c}.
\end{aligned}
$$

The pair $(\bar A_c,\bar B_c)$ has controllability rank two. The input cannot affect $\bar x_{\bar c}$.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（能控部分的能控矩阵秩为 2，输入无法影响不能控状态 x₂。）</span>

**(b) 1. Find the unobservable subspace.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求不能观子空间。）</span>

$$
Q_o=\begin{bmatrix}C\\CA\\CA^2\end{bmatrix}
=\begin{bmatrix}0&1&1\\0&-1&2\\0&1&4\end{bmatrix},
\qquad\operatorname{rank}Q_o=2.
$$

$$
Q_ov=0\ \Longrightarrow\
\begin{cases}v_2+v_3=0,\\-v_2+2v_3=0\end{cases}
\ \Longrightarrow\ v_2=v_3=0,\quad v_1\in\mathbb R.
$$

$$
\ker Q_o=\operatorname{span}\{e_1\}.
$$

**2. Place the unobservable basis vector last.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（用 e₂、e₃ 补基，把不能观方向 e₁ 排在最后。）</span>

$$
P_o=[e_2\;\;e_3\;\;e_1],\qquad P_o^{-1}=P_o^T,\qquad
x=P_o\bar x.
$$

$$
\bar x=P_o^Tx=\begin{bmatrix}x_2\\x_3\\x_1\end{bmatrix}.
$$

$$
\bar A=P_o^TAP_o=\begin{bmatrix}-1&0&0\\0&2&0\\1&0&-1\end{bmatrix},
$$

$$
\bar B=P_o^TB=\begin{bmatrix}0\\1\\1\end{bmatrix},
\quad \bar C=CP_o=\begin{bmatrix}1&1&0\end{bmatrix}.
$$

**3. Write the two subsystems.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（写出能观与不能观子系统。）</span>

$$
\begin{aligned}
\bar x_o&=(x_2,x_3)^T,\qquad \bar x_{\bar o}=x_1,\\
\dot{\bar x}_o&=\begin{bmatrix}-1&0\\0&2\end{bmatrix}\bar x_o
+\begin{bmatrix}0\\1\end{bmatrix}u,\qquad
y=\begin{bmatrix}1&1\end{bmatrix}\bar x_o,\\
\dot{\bar x}_{\bar o}&=\begin{bmatrix}1&0\end{bmatrix}\bar x_o-\bar x_{\bar o}+u.
\end{aligned}
$$

The observable block has observability rank two. The state $\bar x_{\bar o}$ affects neither $\bar x_o$ nor $y$.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（能观部分的能观矩阵秩为 2，不能观状态 x₁ 不影响能观状态和输出。）</span>

**(c) Find the transfer function with zero initial conditions.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（在零初始条件下求传递函数。）</span>

$$
G(s)=\frac{Y(s)}{U(s)}=C(sI-A)^{-1}B.
$$

$$
(sI-A)W=B
\ \Longrightarrow\
\begin{cases}
(s+1)W_1-W_2=1,\\
(s+1)W_2=0,\\
(s-2)W_3=1.
\end{cases}
$$

$$
G(s)=CW=W_2+W_3=\boxed{\frac{1}{s-2}}.
$$

# 复习时对照三问

## 从主元列选能控基

第 1 题的 $Q_c$ 前两列是 $B=(1,0,1)^T$ 和 $AB=(-1,0,2)^T$。它们线性无关，且 $A^2B=2B+AB$，故前两列张成能控子空间。由 $2B-AB=3e_1$、$B+AB=3e_3$，可直接选 $e_1,e_3$ 作基。再补 $e_2$，得 $P_c=[e_1\ e_3\ e_2]$。

## 从自由变量选不能观基

第 1 题中 $Cv=0$ 给出 $v_2+v_3=0$，$CAv=0$ 给出 $-v_2+2v_3=0$，所以 $v_2=v_3=0$。又有 $CA^2e_1=0$，故 $v_1$ 自由。把不能观方向 $e_1$ 放到末列，前面补 $e_2,e_3$，得到 $P_o=[e_2\ e_3\ e_1]$。

## 从输入到输出看隐藏模态

第 1 题里，$\dot x_2=-x_2$，零初值下始终有 $x_2=0$。输入能直接改变 $x_1$，但 $x_1$ 不影响其余两行，输出 $y=x_2+x_3$ 也不读它。只剩 $\dot x_3=2x_3+u$ 这一条通路，所以 $G(s)=1/(s-2)$，两个 $-1$ 模态都没有出现在传递函数中。

# 相关笔记

[[能控性与能控分解]]　·　[[能观性与能观分解]]　·　[[传递函数]]　·　[[第1题 · 能控分解与能观分解思维导图.canvas|解题导图]]　·　[[04 · 系统结构分析.canvas|第 04 章]]
