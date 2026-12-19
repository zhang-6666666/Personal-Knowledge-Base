# Exercise-2 第6题 · 状态反馈与阶跃响应对比

给定 $\dot x=Ax+Bu,\ y=Cx$，配置闭环极点为 $-2\pm2j$，在零初值下画出反馈前后的单位阶跃响应。

$$
A=\begin{bmatrix}-2&0\\1&0\end{bmatrix},\quad B=\begin{bmatrix}1\\0\end{bmatrix},\quad C=[0\ 1].
$$

## 题目分析

[[状态反馈与极点配置|状态反馈]]先验能控性，取 $u=r-Kx$，比较 $\det(sI-A+BK)$ 与目标多项式。反馈前对 $u$ 加单位阶跃，反馈后对 $r$ 加单位阶跃。题目未指定跟踪增益，保留参考输入系数为 1。

## 考试推荐做法

**Answer**

**(a) Pole placement**

$$
Q_c=[B\ AB]=\begin{bmatrix}1&-2\\0&1\end{bmatrix},\quad \det Q_c=1\ne0.
$$

Let $u=r-Kx$, $K=[k_1\ k_2]$. Then

$$
A-BK=\begin{bmatrix}-2-k_1&-k_2\\1&0\end{bmatrix},
\quad \det(sI-A+BK)=s^2+(2+k_1)s+k_2.
$$

The desired polynomial is $(s+2)^2+2^2=s^2+4s+8$.
Hence $2+k_1=4,\ k_2=8$, giving $\boxed{K=[2\ 8]}$ and $u=r-2x_1-8x_2$.

**(b) Unit step responses**

Since $y=x_2$ and $\dot y=x_1$, the equations are $\ddot y+2\dot y=u$ before feedback and $\ddot y+4\dot y+8y=r$ after feedback.

$$
\begin{aligned}
Y_0(s)&=\frac1{s^2(s+2)}=\frac1{2s^2}-\frac1{4s}+\frac1{4(s+2)},\\
y_0(t)&=\frac t2-\frac14+\frac14e^{-2t},\\
Y_K(s)&=\frac1{s(s^2+4s+8)}=\frac18\left[\frac1s-\frac{s+4}{(s+2)^2+4}\right],\\
y_K(t)&=\frac18[1-e^{-2t}(\cos 2t+\sin 2t)].
\end{aligned}
$$

**Before feedback**　输出持续上升，渐近线为 $y=t/2-1/4$。


~~~mermaid
xychart-beta
    x-axis "t (s)" [0, 0.25, 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2, 2.25, 2.5, 2.75, 3, 3.25, 3.5, 3.75, 4]
    y-axis "y(t)" 0 --> 1.8
    line [0.0000, 0.0266, 0.0920, 0.1808, 0.2838, 0.3955, 0.5124, 0.6325, 0.7546, 0.8778, 1.0017, 1.1260, 1.2506, 1.3754, 1.5002, 1.6251, 1.7501]
~~~

**After feedback**　峰值在 $t=\pi/2$，约为 $0.1304$，终值为 $1/8$。


~~~mermaid
xychart-beta
    x-axis "t (s)" [0, 0.25, 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2, 2.25, 2.5, 2.75, 3, 3.25, 3.5, 3.75, 4]
    y-axis "y(t)" 0 --> 0.15
    line [0.0000, 0.0221, 0.0615, 0.0952, 0.1167, 0.1271, 0.1303, 0.1299, 0.1282, 0.1267, 0.1256, 0.1250, 0.1248, 0.1248, 0.1248, 0.1249, 0.1250]
~~~



**验算**　闭环矩阵的迹为 $-4$，行列式为 $8$。若另加前置增益 8，终值才会变为 1。
