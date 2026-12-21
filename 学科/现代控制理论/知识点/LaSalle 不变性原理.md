---
title: LaSalle 不变性原理
tags: [现代控制理论, 稳定性]
---
# LaSalle 不变性原理

## 定义

**LaSalle 不变性原理**给出自治系统轨迹的极限行为。在紧的正不变集内，若 $\dot V\le0$，则轨迹趋近于零导数集中的[[最大不变集]]。

## 定理与适用条件

设 $\dot x=f(x)$，$f$ 在开集 $D\subseteq\mathbb R^n$ 上局部 Lipschitz 连续。设 $\Omega\subset D$ 为非空、紧的[[最大不变集#定义|正不变集]]，$V:D\to\mathbb R$ 连续可微，且

$$
\dot V(x)=\nabla V(x)^{\mathsf T}f(x)\le0,\qquad \forall x\in\Omega.
$$

令 $E=\{x\in\Omega:\dot V(x)=0\}$，$M$ 为 $E$ 中的最大不变集。则对任意初值 $x(0)\in\Omega$，有

$$
\lim_{t\to\infty}\operatorname{dist}(x(t),M)=0,
\qquad \operatorname{dist}(x,M)=\inf_{y\in M}\|x-y\|.
$$

## 性质

- **函数条件**　定理本身不要求 $V$ 正定。$V$ 在紧集 $\Omega$ 上有下界，且沿轨迹单调不增，故 $V(x(t))$ 收敛到有限值。
- **集合收敛**　若 $M=\{x_e\}$，则 $x(t)\to x_e$。若 $M$ 包含多点，轨迹到 $M$ 的距离趋于零，一般无法据此断定轨迹收敛到某个固定点。

## 全局渐近稳定的充分条件

设 $D=\mathbb R^n$ 且 $f(0)=0$。若 $V$ [[正定性与径向无界性|正定且径向无界]]，$\dot V\le0$ 在全空间成立，且 $\{x:\dot V(x)=0\}$ 中的最大不变集仅为 $\{0\}$，则原点[[平衡点与稳定性|全局渐近稳定]]。

1. **稳定性**　由[[李雅普诺夫直接法]]，原点稳定。
2. **全局吸引性**　任给初值 $x_0$，子水平集 $\Omega=\{x:V(x)\le V(x_0)\}$ 紧且正不变。在该集合上应用本原理，得 $x(t)\to0$。

[延伸阅读 · MIT《Lyapunov Analysis》](https://underactuated.mit.edu/lyapunov.html)

---
[[05 · 稳定性理论.canvas|05 · 稳定性理论]]　·　[[现代控制理论.canvas|学科总览]]
