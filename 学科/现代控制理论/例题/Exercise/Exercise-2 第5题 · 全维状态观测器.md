# 题目

5\. Consider a system described by<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（考虑下列系统。）</span>

$$
\dot x=
\begin{bmatrix}1&2&0\\3&-1&1\\0&2&0\end{bmatrix}x
+\begin{bmatrix}0\\0\\1\end{bmatrix}u
\qquad y=\begin{bmatrix}-1&1&1\end{bmatrix}x
$$

Design a full dimensional state observer with the eigenvalues $-4,-3\pm j$.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（设计一个特征值为 −4、−3 ± j 的全维状态观测器。）</span>

# 考试步骤

**Answer**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（解答）</span>

**1. Check observability.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（判断系统的能观性。）</span>

$$
Q_o=\begin{bmatrix}C\\CA\\CA^2\end{bmatrix}
=\begin{bmatrix}-1&1&1\\2&-1&1\\-1&7&-1\end{bmatrix},
\qquad\det Q_o=20\ne0.
$$

The system is completely observable, so all three observer poles can be assigned.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（系统完全能观，三个观测器极点均可任意配置。）</span>

**2. Set up the observer and the error equation.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（设全维状态观测器，写出估计误差方程。）</span>

$$
\dot{\hat x}=A\hat x+Bu+G(y-C\hat x),\qquad
G=\begin{bmatrix}g_1\\g_2\\g_3\end{bmatrix}.
$$

$$
e=x-\hat x,\qquad \dot e=(A-GC)e.
$$

**3. Form the desired and actual characteristic polynomials.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（写出期望特征多项式，展开误差矩阵的实际特征多项式。）</span>

$$
\begin{aligned}
p_d(s)&=(s+4)(s+3-j)(s+3+j)\\
&=(s+4)(s^2+6s+10)\\
&=s^3+10s^2+34s+40.
\end{aligned}
$$

$$
\begin{aligned}
p(s)&=\det(sI-A+GC)\\
&=\begin{vmatrix}
s-1-g_1&-2+g_1&g_1\\
-3-g_2&s+1+g_2&-1+g_2\\
-g_3&-2+g_3&s+g_3
\end{vmatrix}\\
&=s^3+(-g_1+g_2+g_3)s^2\\
&\quad +(2g_1-g_2+g_3-9)s\\
&\quad +8g_1-2g_2-10g_3+2.
\end{aligned}
$$

**4. Match coefficients and solve for the gain.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（比较同次幂的系数，解出观测器增益。）</span>

$$
\begin{cases}
-g_1+g_2+g_3=10,\\
2g_1-g_2+g_3=43,\\
8g_1-2g_2-10g_3=38
\end{cases}
\ \Longrightarrow\
\begin{cases}
g_1+2g_3=53,\\
6g_1-8g_3=58.
\end{cases}
$$

$$
g_3=13,\quad g_1=27,\quad g_2=24
\quad\Longrightarrow\quad
\boxed{G=\begin{bmatrix}27\\24\\13\end{bmatrix}}.
$$

**5. Write the observer and verify its poles.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（写出观测器的状态方程并验算极点。）</span>

$$
\boxed{
\dot{\hat x}=
\begin{bmatrix}28&-25&-27\\27&-25&-23\\13&-11&-13\end{bmatrix}\hat x
+\begin{bmatrix}0\\0\\1\end{bmatrix}u
+\begin{bmatrix}27\\24\\13\end{bmatrix}y
}
$$

$$
\det(sI-A+GC)=(s+4)\big[(s+3)^2+1\big]
\quad\Longrightarrow\quad
\lambda=-4,\ -3\pm j.
$$

# 相关笔记

[[能观性与能观分解#秩判据|能观性]]　·　[[全维状态观测器]]　·　[[06 · 控制系统综合.canvas|第 06 章]]
