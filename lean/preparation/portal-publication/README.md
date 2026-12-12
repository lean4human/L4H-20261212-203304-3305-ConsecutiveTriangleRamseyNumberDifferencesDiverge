# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Divergence of consecutive triangle Ramsey number differences

## Original statement

    Show that $$R(3,k+1)-R(3,k)\longrightarrow +\infty \qquad (k\to\infty).$$

## Source or original work

    Paul Erdős, Some new problems and results in graph theory and other branches of combinatorial mathematics (1981), section 1, printed page 11, equation 9. Erdős Problems, number 544, first question.

## Definitions and assumptions

    Let $k$ run through the positive integers. The two-colour Ramsey number $R(3,k)$ is the least integer $N$ such that every red–blue edge colouring of the complete graph $K_N$ contains a red triangle or a blue clique on $k$ vertices. Equivalently, every simple graph on $N$ vertices contains a triangle or an independent set of size $k$.

## Source attribution

Authors: Paul Erdős, Vera T. Sós

Location: Erdős, 1981, section 1, printed page 11, equation 9 and the preceding attribution to Sós. This is the first question in Erdős Problems number 544.

Paul Erdős and Vera T. Sós posed the divergence conjecture. Erdős recorded it in his 1981 paper. Formal Conjectures records the corresponding open Lean statement.

Previous manuscript commit: `a6fbf2356f1bd75f85abcce8ddf8b00b62d2fa7c`

## 中文题名

相邻三角形拉姆齐数之差趋于无穷

## 中文题面

证明 $$R(3,k+1)-R(3,k)\longrightarrow +\infty \qquad (k\to\infty).$$

## 中文假设

令 $k$ 取正整数。二色拉姆齐数 $R(3,k)$ 是满足下述条件的最小整数 $N$。对完全图 $K_N$ 的边作任意红蓝二染色，总存在红色三角形或含 $k$ 个顶点的蓝色团。等价地，任意有 $N$ 个顶点的简单图都含有三角形或大小为 $k$ 的独立集。

## 中文来源说明

保罗·埃尔德什，《图论与组合数学其他分支中的若干新问题和结果》（1981），第 1 节，印刷第 11 页，式 9。Erdős Problems 第 544 题第一问。
