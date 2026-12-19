# Exercise-2 第4题 · 李雅普诺夫方程与阶跃响应

用李雅普诺夫第二法判稳，并画零初值下的单位阶跃响应。$\dot x=Ax+Bu,\ y=Cx$。

$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-10&-15&-10\end{bmatrix},
\quad B=\begin{bmatrix}0\\0\\10\end{bmatrix},\quad C=[1\ 1\ 0].
$$

## 题目分析

判内部稳定时令 $u=0$，选 $Q=I$，解 $A^TP+PA=-Q$，用顺序主子式验证 $P\succ0$。作图时恢复输入，算 $Y(s)=G(s)/s$，反变换后标出起点、峰值和终值。

## 考试推荐做法

**Answer**

**(a) Lyapunov’s second method**

Let $V=x^TPx$, $P=P^T=(p_{ij})$. From $A^TP+PA=-I$,

$$
\begin{aligned}
20p_{13}&=1,& 2(p_{12}-15p_{23})&=-1,\\
2(p_{23}-10p_{33})&=-1,&p_{11}&=15p_{13}+10p_{23},\\
p_{12}&=10p_{13}+10p_{33},&p_{22}&=10p_{23}+15p_{33}-p_{13}.
\end{aligned}
$$

$$
P=\frac1{280}\begin{bmatrix}510&310&14\\310&541&30\\14&30&17\end{bmatrix},
\quad (\Delta_1,\Delta_2,\Delta_3)=
\left(\frac{510}{280},\frac{179810}{280^2},\frac{2752134}{280^3}\right).
$$

All leading principal minors are positive. Thus $P\succ0$ and $\dot V=-x^Tx<0$ for $x\ne0$. The origin is globally asymptotically stable.

**(b) Unit step response**

$X_2=sX_1,\ X_3=s^2X_1$, so $(s^3+10s^2+15s+10)X_1=10U$.

$$
G(s)=C(sI-A)^{-1}B=\frac{10(s+1)}{s^3+10s^2+15s+10},\qquad Y(s)=G(s)/s.
$$

Using the poles $0,-8.34636,-0.82682\pm0.71728j$ and residues $r_k=\lim_{s\to p_k}(s-p_k)Y(s)$,

$$
\begin{aligned}
y(t)\approx{}&1+0.15426e^{-8.34636t}\\
&+e^{-0.82682t}(-1.15426\cos 0.71728t+0.46447\sin 0.71728t).
\end{aligned}
$$


~~~mermaid
xychart-beta
    x-axis "t (s)" [0, 0.25, 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2, 2.25, 2.5, 2.75, 3, 3.25, 3.5, 3.75, 4, 4.25, 4.5, 4.75, 5, 5.25, 5.5, 5.75, 6, 6.25, 6.5, 6.75, 7, 7.25, 7.5, 7.75, 8]
    y-axis "y(t)" 0 --> 1.2
    line [0.0000, 0.1629, 0.3954, 0.5951, 0.7531, 0.8727, 0.9597, 1.0196, 1.0581, 1.0799, 1.0896, 1.0905, 1.0855, 1.0771, 1.0668, 1.0559, 1.0453, 1.0355, 1.0269, 1.0195, 1.0135, 1.0087, 1.0049, 1.0022, 1.0002, 0.9989, 0.9981, 0.9977, 0.9976, 0.9976, 0.9978, 0.9981, 0.9984]
~~~

**手绘检查**　从 $(0,0)$ 水平起步，略超过 1 后回落，最终趋于 $G(0)=1$。
