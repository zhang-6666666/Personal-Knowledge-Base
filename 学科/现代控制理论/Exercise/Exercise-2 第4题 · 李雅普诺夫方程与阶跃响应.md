# 题目

4\. Consider a system described by<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（考虑下列系统。）</span>

$$
\dot x=
\begin{bmatrix}0&1&0\\0&0&1\\-10&-15&-10\end{bmatrix}x
+\begin{bmatrix}0\\0\\10\end{bmatrix}u
\qquad y=\begin{bmatrix}1&1&0\end{bmatrix}x
$$

(a) Determine whether the system is stable by the Lyapunov second method.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（用李雅普诺夫第二法判断系统是否稳定。）</span>

(b) Obtain the response plot of $y(t)$ for a unit step input $u(t)$, with zero initial conditions.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（在零初始条件下，画出输入 u(t) 为单位阶跃时输出 y(t) 的响应曲线。）</span>

# 考试步骤

**Answer**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（解答）</span>

**(a) 1. Set $u=0$ and form the Lyapunov equation.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（令输入为零，列出李雅普诺夫方程。）</span>

$$
V=x^TPx,\qquad P=P^T=(p_{ij}),\qquad Q=\operatorname{diag}(20,20,16)\succ0.
$$

$$
A^TP+PA=-Q.
$$

**2. Equate the six independent entries and solve for $P$.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（比较六个独立元素，解出对称矩阵 P。）</span>

$$
\begin{aligned}
20p_{13}&=20, &p_{11}&=15p_{13}+10p_{23},\\
2p_{12}-30p_{23}&=-20, &p_{12}&=10p_{13}+10p_{33},\\
2p_{23}-20p_{33}&=-16, &p_{22}&=10p_{23}+15p_{33}-p_{13}.
\end{aligned}
$$

$$
p_{13}=1,\quad p_{33}=1,\quad p_{23}=2
\quad\Longrightarrow\quad
P=\begin{bmatrix}35&20&1\\20&34&2\\1&2&1\end{bmatrix}.
$$

**3. Check positive definiteness and evaluate $\dot V$.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（检验 P 的正定性并计算 V 的导数。）</span>

$$
\Delta_1=35,\qquad \Delta_2=35\cdot34-20^2=790,\qquad
\Delta_3=\det P=696.
$$

All leading principal minors are positive, so $P\succ0$.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（各阶顺序主子式均为正，故 P 正定。）</span>

$$
\dot V=x^T(A^TP+PA)x=-20x_1^2-20x_2^2-16x_3^2<0
\quad(x\ne0).
$$

Since $V$ is positive definite and radially unbounded, the origin is **globally asymptotically stable**.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（V 正定且径向无界，沿轨迹的导数负定，故原点全局渐近稳定。）</span>

**(b) 1. Find the zero-state output for a unit step.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求单位阶跃输入下的零状态输出。）</span>

$$
x(0)=0,\quad U(s)=\frac1s,\qquad
X_2=sX_1,\quad X_3=s^2X_1.
$$

$$
\begin{aligned}
(s^3+10s^2+15s+10)X_1&=10U,\\
Y(s)&=(s+1)X_1.
\end{aligned}
$$

$$
G(s)=\frac{10(s+1)}{s^3+10s^2+15s+10},\qquad
Y(s)=\frac{10(s+1)}{s(s^3+10s^2+15s+10)}.
$$

**2. Invert the Laplace transform.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（作部分分式展开并求拉普拉斯反变换。）</span>

$$
p_0=0,\quad p_1\approx-8.34636,\quad
p_{2,3}\approx-0.82682\pm0.71728j.
$$

$$
r_k=\lim_{s\to p_k}(s-p_k)Y(s),\qquad
y(t)=\sum_{k=0}^{3}r_k e^{p_kt}.
$$

$$
\begin{aligned}
y(t)\approx{}&1+0.15426e^{-8.34636t}\\
&+e^{-0.82682t}\big[-1.15426\cos(0.71728t)\\
&\hspace{6.5em}+0.46447\sin(0.71728t)\big],\quad t\ge0.
\end{aligned}
$$

**3. Plot the response and mark the first peak.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（画出单位阶跃响应曲线，标明首个峰值。）</span>

$$
y(0)=0,\qquad \dot y(0^+)=CB=0,\qquad
y(\infty)=\lim_{s\to0}sY(s)=1.
$$

$$
\dot y(t_p)=0,\quad t_p\approx2.653\,\mathrm{s},\quad
y(t_p)\approx1.09094,\quad M_p\approx9.09\%.
$$

![[Exercise-2-Q4-step.png|700]]
