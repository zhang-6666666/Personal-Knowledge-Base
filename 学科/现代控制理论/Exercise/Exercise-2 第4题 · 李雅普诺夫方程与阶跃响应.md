# Exercise-2 第4题 · 李雅普诺夫方程与阶跃响应

用李雅普诺夫第二法判稳，并画零初值下的单位阶跃响应。$\dot x=Ax+Bu,\ y=Cx$。

$$
A=\begin{bmatrix}0&1&0\\0&0&1\\-10&-15&-10\end{bmatrix},
\quad B=\begin{bmatrix}0\\0\\10\end{bmatrix},\quad C=[1\ 1\ 0].
$$

## 各种方法

判稳时令 $u=0$。三种方法均用[[李雅普诺夫直接法]]证明原点全局渐近稳定，前两种取 $V=x^TPx$。求阶跃响应时取 $x(0)=0$、$u(t)=1\ (t\ge0)$。

### 方法一 · 解李雅普诺夫方程 + 拉普拉斯反变换

**判稳**　取 $Q=I$，解 $A^TP+PA=-I$，其中 $P=P^T$。由下方[[#考试推荐做法|六个方程]]得

$$
P=\frac1{280}\begin{bmatrix}510&310&14\\310&541&30\\14&30&17\end{bmatrix}\succ0,
\qquad \dot V=-x^Tx<0\quad(x\ne0).
$$

**阶跃响应**　由[[传递函数]]求 $Y(s)$，再作部分分式展开并反变换。

$$
Y(s)=\frac{C(sI-A)^{-1}B}{s}
=\frac{10(s+1)}{s(s^3+10s^2+15s+10)}.
$$

### 方法二 · 选整数简化方程 + 状态转移矩阵

**判稳**　让 $Q=-(A^TP+PA)$ 为正定对角阵，对角元可自选。令非对角元为零，取 $p_{13}=p_{33}=1$，得

$$
p_{12}=20,\quad p_{11}=15+10p_{23},\quad p_{22}=14+10p_{23}.
$$

由 $Q=\operatorname{diag}(20,30p_{23}-40,20-2p_{23})\succ0$，取最小可行整数 $p_{23}=2$。

$$
P=\begin{bmatrix}35&20&1\\20&34&2\\1&2&1\end{bmatrix},
\quad (\Delta_1,\Delta_2,\Delta_3)=(35,790,696),
\quad Q=\operatorname{diag}(20,20,16).
$$

**阶跃响应**　先求稳态 $Ax_\infty+B=0$，再令 $x-x_\infty$ 作自由响应。

$$
x_\infty=(1,0,0)^T,\qquad
y(t)=C(I-e^{At})x_\infty.
$$

### 方法三 · 凑平方消交叉项 + 用关键点手绘

**判稳**　第三式中 $x_1,x_3$ 的系数均为 $-10$，令 $z=x_1+x_3$，则

$$
\dot x_1=x_2,\qquad \dot x_2=z-x_1,\qquad \dot z=-10z-14x_2.
$$

取系数 $14$ 消去 $x_2z$ 项。

$$
\begin{aligned}
V&=14(x_1^2+x_2^2)+z^2,\\
\dot V&=28x_2z+2z(-10z-14x_2)=-20z^2\le0.
\end{aligned}
$$

若 $\dot V\equiv0$，则 $z\equiv0\Rightarrow x_2\equiv0\Rightarrow x_1\equiv x_3\equiv0$。$V$ 正定且径向无界，由 [[LaSalle 不变性原理]]，原点全局渐近稳定。

**阶跃响应**　由原方程确定起点、初始斜率和终值。

$$
y(0)=0,\quad \dot y(0^+)=CB=0,\quad
\ddot y(0^+)=CAB=10,\quad y(\infty)=Cx_\infty=1.
$$

曲线从原点水平起步，向上弯曲。由方法一或二数值求 $\dot y(t)=0$ 的首个正根，得峰值点约为 $(2.65\,\mathrm{s},1.091)$，随后衰减振荡至 $1$。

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
