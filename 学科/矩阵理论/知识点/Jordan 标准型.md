---
title: Jordan 标准型
aliases:
  - 若尔当标准型
tags:
  - 矩阵理论
seq: 4
step: 反例
question: 特征向量不够时如何换基？
---
# Jordan 标准型

在复数域上，每个方阵都相似于若干 Jordan 块组成的分块对角矩阵。所有块都只有一阶时，就得到[[矩阵对角化]]。

## 反例 · 同一个重根，两种结果

$$
B=\begin{pmatrix}2&1\\0&2\end{pmatrix},
\qquad C=\begin{pmatrix}2&0\\0&2\end{pmatrix}.
$$

两者的[[特征值]]都是二重根 $2$。但 $B$ 的特征空间只有一维，$C$ 的特征空间有两维。所以只有 $C$ 可对角化。

取标准基 $e_1,e_2$，有 $(B-2I)e_1=0$ 和 $(B-2I)e_2=e_1$。第二个向量是广义特征向量，这条链恰好给出一个二阶 Jordan 块。

---
[[从特征值到 Jordan 标准型.canvas|特征值与标准型]]　·　[[矩阵理论.canvas|学科总览]]
