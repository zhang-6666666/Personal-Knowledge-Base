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

**(a) 1. Set up the Lyapunov equation.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（列李雅普诺夫方程。）</span>

$$
u=0,\qquad \dot x=Ax,\qquad V(x)=x^TPx.
$$

$$
P=\begin{bmatrix}
p_{11}&p_{12}&p_{13}\\
p_{12}&p_{22}&p_{23}\\
p_{13}&p_{23}&p_{33}
\end{bmatrix},\qquad Q=I_3\succ0.
$$

$$
\dot V=x^T(A^TP+PA)x,\qquad A^TP+PA=-I_3.
$$

**2. Solve for $P$.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求解矩阵 P。）</span>

$$
\begin{cases}
-20p_{13}=-1,\\
p_{11}-15p_{13}-10p_{23}=0,\\
p_{12}-10p_{13}-10p_{33}=0,\\
2p_{12}-30p_{23}=-1,\\
p_{13}+p_{22}-10p_{23}-15p_{33}=0,\\
2p_{23}-20p_{33}=-1.
\end{cases}
$$

$$
\begin{aligned}
p_{13}&=\frac1{20},\qquad
p_{12}=10p_{33}+\frac12=p_{23}+1,\\
2(p_{23}+1)-30p_{23}&=-1
\quad\Longrightarrow\quad p_{23}=\frac3{28}.
\end{aligned}
$$

$$
p_{33}=\frac{17}{280},\quad p_{12}=\frac{31}{28},\quad
p_{11}=\frac{51}{28},\quad p_{22}=\frac{541}{280}.
$$

$$
\boxed{P=\frac1{280}
\begin{bmatrix}
510&310&14\\
310&541&30\\
14&30&17
\end{bmatrix}}
$$

**3. Test for stability.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（判定稳定性。）</span>

$$
\begin{aligned}
\Delta_1&=\frac{510}{280}>0,\\
\Delta_2&=\frac{510\cdot541-310^2}{280^2}
=\frac{179810}{280^2}>0,\\
\Delta_3&=\det P=\frac{2752134}{280^3}>0.
\end{aligned}
$$

$$
P\succ0\quad\Longrightarrow\quad
V(x)\ge\lambda_{\min}(P)\|x\|^2>0\quad(x\ne0).
$$

$$
\dot V(x)=-x^Tx=-(x_1^2+x_2^2+x_3^2)<0\quad(x\ne0).
$$

By Lyapunov’s second method, the origin is **globally asymptotically stable**.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（由李雅普诺夫第二法，原点全局渐近稳定。）</span>

**(b) 1. Find the transfer function.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求传递函数。）</span>

$$
x(0)=0,\qquad G(s)=\frac{Y(s)}{U(s)}=C(sI-A)^{-1}B.
$$

$$
\begin{aligned}
(sI-A)^{-1}B
&=\begin{bmatrix}
s&-1&0\\
0&s&-1\\
10&15&s+10
\end{bmatrix}^{-1}
\begin{bmatrix}0\\0\\10\end{bmatrix}\\
&=\frac{10}{s^3+10s^2+15s+10}
\begin{bmatrix}1\\s\\s^2\end{bmatrix}.
\end{aligned}
$$

$$
G(s)=\frac{10(s+1)}{s^3+10s^2+15s+10}.
$$

**2. Calculate the unit step response.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求单位阶跃响应。）</span>

$$
U(s)=\frac1s,\qquad
Y(s)=G(s)U(s)=\frac{10(s+1)}{s(s^3+10s^2+15s+10)}.
$$

$$
\begin{aligned}
Y(s)\approx{}&\frac1s+\frac{0.15426}{s+8.34636}\\
&+\frac{-1.15426(s+0.82682)+0.33316}
{(s+0.82682)^2+0.71728^2}.
\end{aligned}
$$

$$
\boxed{
\begin{aligned}
y(t)\approx{}&1+0.15426e^{-8.34636t}\\
&-1.15426e^{-0.82682t}\cos(0.71728t)\\
&+0.46447e^{-0.82682t}\sin(0.71728t),\quad t\ge0.
\end{aligned}
}
$$

**3. Plot the unit step response.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（绘制单位阶跃响应曲线。）</span>

$$
y(0^+)=0,\qquad \dot y(0^+)=CB=0,\qquad
y(\infty)=\lim_{s\to0}sY(s)=1.
$$

$$
\dot y(t_p)=0
\quad\Longrightarrow\quad
t_p\approx2.653\,\mathrm{s},\qquad y(t_p)\approx1.0909.
$$

![[Exercise-2-Q4-step.png|700]]

# 相关笔记

[[李雅普诺夫方程]]　·　[[传递函数]]　·　[[齐次状态方程与响应分解#零状态响应|零状态响应]]　·　[[05 · 稳定性理论.canvas|第 05 章]]　·　[[03 · 系统运动分析.canvas|第 03 章]]
