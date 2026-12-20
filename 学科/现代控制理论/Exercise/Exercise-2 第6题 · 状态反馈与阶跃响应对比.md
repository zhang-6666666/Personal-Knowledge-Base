# 6. State feedback and unit step response（状态反馈与单位阶跃响应）

6. A motion system has dynamics represented by（某运动系统的动态方程如下）

$$
\dot x=\begin{bmatrix}-2&0\\1&0\end{bmatrix}x+
\begin{bmatrix}1\\0\end{bmatrix}u
\qquad y=\begin{bmatrix}0&1\end{bmatrix}x
$$

(a) Determine the state feedback to place the closed-loop poles at $-2\pm j2$.（求状态反馈控制律，使闭环极点位于 $-2\pm j2$。）

(b) Plot the unit step-response of the system before and after state feedback.（画出系统在状态反馈前后的单位阶跃响应曲线。）

## Answer（解答）

### (a) State feedback（[[状态反馈与极点配置|状态反馈极点配置]]）

**1. Check controllability.（判断能控性）**

$$
Q_c=[B\ AB]=\begin{bmatrix}1&-2\\0&1\end{bmatrix},\quad
\det Q_c=1\ne0.
$$

$\operatorname{rank}Q_c=2$, so the system is completely controllable.（系统完全能控。）

**2. Set the feedback gain.（设反馈增益矩阵）**

$$
K=[k_1\quad k_2],\qquad u=v-Kx.
$$

**3. Write the desired characteristic polynomial.（写出期望特征多项式）**

$$
\lambda_{1,2}=-2\pm2j
\quad\Rightarrow\quad f^*(\lambda)=(\lambda+2)^2+4=\lambda^2+4\lambda+8.
$$

**4. Find the closed-loop characteristic polynomial.（求闭环特征多项式）**

$$
A_f=A-BK=\begin{bmatrix}-2-k_1&-k_2\\1&0\end{bmatrix}
$$

$$
f(\lambda)=\det(\lambda I-A_f)
=\begin{vmatrix}\lambda+2+k_1&k_2\\-1&\lambda\end{vmatrix}
=\lambda^2+(2+k_1)\lambda+k_2.
$$

**5. Equate coefficients to find $K$.（对比系数求 $K$）**

$$
f(\lambda)=f^*(\lambda)
\Rightarrow
\begin{cases}2+k_1=4\\k_2=8\end{cases}
\Rightarrow\boxed{K=[2\quad 8]}.
$$

**6. Write the control law.（写出反馈控制律）**

$$
\boxed{u=v-2x_1-8x_2}
$$

Check the poles.（验算闭环极点。）

$$
A_f=\begin{bmatrix}-4&-8\\1&0\end{bmatrix},\quad
\det(\lambda I-A_f)=(\lambda+2)^2+4=0
\Rightarrow\lambda_{1,2}=-2\pm 2j.
$$

### (b) Unit step responses（单位阶跃响应）

**1. Derive the output equations.（列出输出方程）**

Since $y=x_2$ and $\dot y=x_1$, we obtain（由 $y=x_2$ 和 $\dot y=x_1$ 得）

$$
\begin{aligned}
\text{Before feedback}\quad &\ddot y+2\dot y=u,\\
\text{After feedback}\quad &\ddot y+4\dot y+8y=v.
\end{aligned}
$$

**2. Find the zero-state responses.（求零状态响应）**

Apply a unit step to $u$ before feedback and to $v$ after feedback, with $x(0)=0$.（取零初值，反馈前对 $u$、反馈后对 $v$ 施加单位阶跃。）

$$
Y_0(s)=\frac{U(s)}{s^2+2s},\qquad
Y_K(s)=\frac{V(s)}{s^2+4s+8},\qquad U(s)=V(s)=\frac1s.
$$

Take the inverse Laplace transforms.（作拉普拉斯反变换。）

$$
\begin{aligned}
Y_0(s)&=\frac1{s^2(s+2)}=\frac1{2s^2}-\frac1{4s}+\frac1{4(s+2)},\\
y_0(t)&=\frac t2-\frac14+\frac14e^{-2t},\\
Y_K(s)&=\frac1{s(s^2+4s+8)}=\frac18\left[\frac1s-\frac{s+4}{(s+2)^2+4}\right],\\
y_K(t)&=\frac18[1-e^{-2t}(\cos 2t+\sin 2t)].
\end{aligned}
$$

**3. Before feedback（反馈前）**

The response starts at the origin with zero slope and approaches the line $y=t/2-1/4$.（曲线从原点水平起步，沿渐近线 $y=t/2-1/4$ 无限上升。）


~~~mermaid
xychart-beta
    x-axis "t (s)" [0, 0.25, 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2, 2.25, 2.5, 2.75, 3, 3.25, 3.5, 3.75, 4]
    y-axis "y(t)" 0 --> 1.8
    line [0.0000, 0.0266, 0.0920, 0.1808, 0.2838, 0.3955, 0.5124, 0.6325, 0.7546, 0.8778, 1.0017, 1.1260, 1.2506, 1.3754, 1.5002, 1.6251, 1.7501]
~~~

**4. After feedback（反馈后）**

The response starts at the origin with zero slope, peaks at $t=\pi/2$ s and settles at $1/8$.（曲线从原点水平起步，在 $\pi/2$ 秒达到峰值，最终趋于 $1/8$。）

$$
\dot y_K(t)=\tfrac12e^{-2t}\sin 2t,\quad y_K(\pi/2)=\frac{1+e^{-\pi}}8\approx0.1304.
$$


~~~mermaid
xychart-beta
    x-axis "t (s)" [0, 0.25, 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2, 2.25, 2.5, 2.75, 3, 3.25, 3.5, 3.75, 4]
    y-axis "y(t)" 0 --> 0.15
    line [0.0000, 0.0221, 0.0615, 0.0952, 0.1167, 0.1271, 0.1303, 0.1299, 0.1282, 0.1267, 0.1256, 0.1250, 0.1248, 0.1248, 0.1248, 0.1249, 0.1250]
~~~
