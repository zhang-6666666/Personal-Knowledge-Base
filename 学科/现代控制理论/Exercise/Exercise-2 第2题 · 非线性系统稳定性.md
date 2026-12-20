# 题目

2\. For the system described by<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（对于下列系统，）</span>

$$
\begin{cases}
\dot x_1=x_2,\\
\dot x_2=-x_1^3-x_2
\end{cases}
$$

try to determine the stability of the system.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（试判断其稳定性。）</span>

# 考试步骤

**Answer**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（解答）</span>

**1. Find the equilibrium.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（求平衡点。）</span>

$$
\dot x_1=\dot x_2=0
\ \Longrightarrow\ x_2=0,\quad -x_1^3-x_2=0
\ \Longrightarrow\ \boxed{x_e=(0,0)^T}.
$$

**2. Choose a Lyapunov function.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（选取李雅普诺夫函数。）</span>

$$
V(x)=\int_0^{x_1}\xi^3\,\mathrm d\xi+\frac12x_2^2
=\frac14x_1^4+\frac12x_2^2.
$$

Since $V(0)=0$, $V(x)>0$ for $x\ne0$ and $V(x)\to\infty$ as $\lVert x\rVert\to\infty$, $V$ is positive definite and radially unbounded.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（该函数在原点为零，在其余各点为正，且随状态范数趋于无穷而趋于无穷，因此正定且径向无界。）</span>

**3. Differentiate along system trajectories.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（沿系统轨迹求导。）</span>

$$
\begin{aligned}
\dot V&=x_1^3\dot x_1+x_2\dot x_2\\
&=x_1^3x_2+x_2(-x_1^3-x_2)\\
&=-x_2^2\le 0.
\end{aligned}
$$

The origin is stable and all trajectories are bounded.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（原点稳定，所有轨迹均有界。）</span>

**4. Apply LaSalle’s invariance principle.**<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（应用 LaSalle 不变性原理。）</span>

$$
E=\{x:\dot V(x)=0\}=\{x:x_2=0\}.
$$

A trajectory that stays in $E$ must satisfy<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（若轨迹始终留在集合 E 内，则必须满足）</span>

$$
x_2(t)\equiv 0
\ \Longrightarrow\ \dot x_2(t)\equiv 0
\ \Longrightarrow\ -x_1^3(t)=0
\ \Longrightarrow\ x_1(t)\equiv 0.
$$

The largest invariant subset of $E$ is $\{0\}$. Hence the origin is **globally asymptotically stable**.<br>
<span style="color:var(--text-muted, #858b96);font-size:0.92em">（集合 E 中的最大不变集只有原点，故原点全局渐近稳定。）</span>
