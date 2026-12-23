# 题目

6\. A motion system has dynamics represented by<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（某运动系统的动态方程如下。）</span>

$$
\dot x=\begin{bmatrix}-2&0\\1&0\end{bmatrix}x+
\begin{bmatrix}1\\0\end{bmatrix}u
\qquad y=\begin{bmatrix}0&1\end{bmatrix}x
$$

(a) Determine the state feedback to place the closed-loop poles at $-2\pm j2$.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求状态反馈控制律，使闭环极点位于 −2 ± j2。）</span>

(b) Plot the unit step-response of the system before and after state feedback.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（画出系统在状态反馈前后的单位阶跃响应曲线。）</span>

# 考试步骤

**Answer**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（解答）</span>

**(a) 1. Check controllability.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（判断系统的能控性。）</span>

$$
Q_c=[B\;\;AB]=\begin{bmatrix}1&-2\\0&1\end{bmatrix},
\qquad\det Q_c=1\ne0.
$$

The system is completely controllable.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（系统完全能控。）</span>

**2. Set the state feedback law.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（设状态反馈控制律。）</span>

$$
u=v-Kx,\qquad K=\begin{bmatrix}k_1&k_2\end{bmatrix}.
$$

**3. Form the desired characteristic polynomial.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（由期望闭环极点写出特征多项式。）</span>

$$
p_d(s)=(s+2-2j)(s+2+2j)=(s+2)^2+4=s^2+4s+8.
$$

**4. Compute the closed-loop characteristic polynomial.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求闭环系统的实际特征多项式。）</span>

$$
A_f=A-BK=\begin{bmatrix}-2-k_1&-k_2\\1&0\end{bmatrix}.
$$

$$
p_f(s)=\det(sI-A_f)
=\begin{vmatrix}s+2+k_1&k_2\\-1&s\end{vmatrix}
=s^2+(2+k_1)s+k_2.
$$

**5. Match coefficients to determine $K$.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（比较系数，求反馈增益 K。）</span>

$$
\begin{cases}2+k_1=4,\\k_2=8\end{cases}
\quad\Longrightarrow\quad
\boxed{K=\begin{bmatrix}2&8\end{bmatrix}}.
$$

**6. Write the control law and verify the poles.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（写出反馈控制律并验算闭环极点。）</span>

$$
\boxed{u=v-2x_1-8x_2},\qquad
A_f=\begin{bmatrix}-4&-8\\1&0\end{bmatrix},\quad
\lambda_{1,2}=-2\pm2j.
$$

**(b) 1. Specify the input and initial conditions.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（明确输入和初始条件。）</span>

Let $x(0)=0$. Apply a unit step to $u$ before feedback and to $v$ after feedback.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（取零初值。反馈前给 u 施加单位阶跃，反馈后给参考输入 v 施加单位阶跃。）</span>

$$
y=x_2,\quad \dot y=x_1,\quad
y(0)=\dot y(0)=0.
$$

**2. Find the response before feedback.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求反馈前的单位阶跃响应。）</span>

$$
\begin{aligned}
\ddot y+2\dot y&=u,\qquad U(s)=\frac1s,\\
Y(s)&=\frac1{s^2(s+2)}
=\frac1{2s^2}-\frac1{4s}+\frac1{4(s+2)}.
\end{aligned}
$$

$$
\boxed{y(t)=\frac t2-\frac14+\frac14e^{-2t}},\qquad t\ge0.
$$

The output grows without bound along the asymptote $y=t/2-1/4$.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（输出沿斜渐近线 y＝t/2 − 1/4 无限上升。）</span>

**3. Find the response after feedback.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求反馈后的单位阶跃响应。）</span>

$$
\begin{aligned}
\ddot y_f+4\dot y_f+8y_f&=v,\qquad V(s)=\frac1s,\\
Y_f(s)&=\frac1{s(s^2+4s+8)}\\
&=\frac18\left[\frac1s-\frac{s+4}{(s+2)^2+4}\right].
\end{aligned}
$$

$$
\boxed{y_f(t)=\frac18\big[1-e^{-2t}(\cos 2t+\sin 2t)\big]},\qquad t\ge0.
$$

**4. Mark the first peak and plot both responses.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（标出闭环首个峰值，画出反馈前后的响应曲线。）</span>

$$
\dot y_f(t)=\frac12e^{-2t}\sin 2t,\qquad
t_p=\frac{\pi}{2}\,\mathrm{s}.
$$

$$
y_f(t_p)=\frac{1+e^{-\pi}}8\approx0.13040,
\qquad y_f(\infty)=\frac18=0.125.
$$

Both curves start with zero slope. The upper plot shows the original system and the lower plot shows the closed-loop system.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（两条曲线均从原点水平起步。上图为反馈前的响应，下图为反馈后的响应。）</span>

![[Exercise-2-Q6-step.png|700]]

# 复习时再看一步

## 极点与终值分开算

第 6 题的系统为 $\dot x_1=-2x_1+u,\ \dot x_2=x_1,\ y=x_2$，$Q_c$ 满秩。给定极点 $-2\pm2j$，设 $K=[k_1\ k_2]$，比较

$$
s^2+(2+k_1)s+k_2=(s+2)^2+4
$$

得 $K=[2\ 8]$，所以 $u=v-2x_1-8x_2$。闭环稳定，令 $v=1$，稳态时 $x_1=0$、$0=-4x_1-8x_2+1$，故 $y(\infty)=1/8$。极点决定自然响应怎样衰减，终值还取决于输入到输出的稳态增益。

# 相关笔记

[[能控性与能控分解#秩判据|能控性]]　·　[[状态反馈与极点配置]]　·　[[齐次状态方程与响应分解#零状态响应|零状态响应]]　·　[[06 · 控制系统综合.canvas|第 06 章]]
