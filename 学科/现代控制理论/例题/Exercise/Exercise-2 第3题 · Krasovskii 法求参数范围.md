# 题目

3\. Determine the range of parameter $a$ by Krasovskii’s method, given that the following system is globally asymptotically stable<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（已知下列系统全局渐近稳定，试用 Krasovskii 法求参数 a 的取值范围。）</span>

$$
\begin{aligned}
\dot x_1&=ax_1+x_2\\
\dot x_2&=x_1-x_2-x_2^3
\end{aligned}
$$

# 考试步骤

**Answer**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（解答）</span>

**1. Form the Krasovskii function and the Jacobian.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（构造 Krasovskii 函数，求雅可比矩阵。）</span>

$$
f=\begin{bmatrix}ax_1+x_2\\x_1-x_2-x_2^3\end{bmatrix},
\qquad V=f^Tf=f_1^2+f_2^2.
$$

$$
J=\frac{\partial f}{\partial x}
=\begin{bmatrix}a&1\\1&-1-3x_2^2\end{bmatrix},
\qquad\dot V=f^T(J^T+J)f=2f^TJf.
$$

**2. Apply the strict negative-definiteness test.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（用顺序主子式判定雅可比矩阵严格负定。）</span>

$$
J\prec0
\ \Longleftrightarrow\
a<0,\qquad \det J=-a(1+3x_2^2)-1>0.
$$

For $a<0$, the determinant is smallest at $x_2=0$.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（当 a 为负时，行列式在 x₂＝0 处取最小值。）</span>

$$
\min_{x_2}\det J=-a-1>0
\ \Longleftrightarrow\ \boxed{a<-1}.
$$

**3. Verify the global conditions for $a\le -1$.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（对 a ≤ −1 验证全局稳定性所需的条件。）</span>

$$
f_1-af_2=x_2\big[(1+a)+ax_2^2\big].
$$

If $f=0$, this identity gives $x_2=0$ and then $x_1=0$. Thus $V$ is positive definite.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（若 f 为零，上式先给出 x₂＝0，再得 x₁＝0，故 V 正定。）</span>

Bounded $V$ implies bounded $f_1,f_2$. The cubic above then bounds $x_2$, and $x_1=f_2+x_2+x_2^3$ is bounded. Thus $V$ is radially unbounded.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（若 V 有界，则 f 的两个分量有界。由上式的三次项可知 x₂ 有界，继而 x₁ 也有界，故 V 径向无界。）</span>

For $a<-1$, $J\prec0$ gives $\dot V<0$ for all $x\ne0$. The origin is globally asymptotically stable.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（当 a＜−1 时，雅可比矩阵负定，V 的导数在非零状态下严格为负，故原点全局渐近稳定。）</span>

**4. Test the boundary $a=-1$ directly.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（单独检验边界 a＝−1。）</span>

$$
\dot V=-2(f_1-f_2)^2-6x_2^2f_2^2\le0.
$$

Equality requires $f_1=f_2$ and $x_2f_2=0$.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（等号成立要求 f₁＝f₂ 且 x₂f₂＝0。）</span>

$$
\begin{aligned}
x_2=0&\ \Longrightarrow\ -x_1=x_1\ \Longrightarrow\ x_1=0,\\
f_2=0&\ \Longrightarrow\ f_1=f_2=0\ \Longrightarrow\ x=0.
\end{aligned}
$$

Thus $\dot V<0$ at every nonzero state, so the boundary is included.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（因此除原点外导数处处为负，边界值也满足全局渐近稳定条件。）</span>

**5. Exclude $a>-1$ and state the range.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（排除 a＞−1 的情形，写出最终范围。）</span>

$$
a>-1\ \Longrightarrow\ \det J(0)=-a-1<0.
$$

The origin is then a saddle. The exact range for global asymptotic stability is<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（此时原点为鞍点。故系统全局渐近稳定的准确范围为）</span>

$$
\boxed{a\in(-\infty,-1]}.
$$

# 相关笔记

[[Krasovskii 法]]　·　[[正定性与径向无界性]]　·　[[LaSalle 不变性原理]]　·　[[05 · 稳定性理论.canvas|第 05 章]]
