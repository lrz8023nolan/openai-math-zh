# Lean 形式化导读：Beal 猜想与三阶素数（成果族 385）

- 译稿：[Beal 猜想与三阶素数](../preprints-zh/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper-zh.pdf)（[英文原文][paper]）
- 上游：[形式化范围说明][scope]、[证明目录][src]（`lean/OAI/NumberTheory/Beal/`，共 655 个 `.lean` 文件）
- 版本：`openai/math` 的 `0364b3e`。本导读核对了上游的目标陈述、声明映射与证明入口，未在本地重新运行 Lean。

上游 Lean 形式化证明了 **Beal 猜想和费马大定理**。它与手稿第 1 节定理 1.1 的结论一致，但证明路线不同。不能据此认定手稿第 2–7 节的每一步都已由 Lean 验证。

## 1. 三个底有公共素因子，还是最大公因子大于一？

两者在这里等价。手稿用 $`x,y,z`$ 表示底数，$`i,j,k`$ 表示指数；[Beal 的 Comparator 目标][beal] 则把底数写作 $`A,B,C`$，把指数写作 $`x,y,z`$。所有变量都是自然数，底数非零，指数大于二。所要证明的是

$$
A^x+B^y=C^z \quad\Longrightarrow\quad \gcd(A,B,C)>1.
$$

[Main.lean][main] 中的 `OAI.NumberTheory.Beal.conjecture` 直接给出一个同时整除三个底的素数。[GCD.lean][gcd] 中的 `BealConjecture.beal_conjecture` 用它得到 Comparator 要求的形式：这个素数整除三者的最大公因子，而第一个底非零保证最大公因子为正，所以它至少等于这个素数。

阅读时要区分目标和解答。[Beal.lean][beal] 与 [FermatLastTheorem.lean][flt] 是挑战文件，其中的 `sorry` 只给待证命题占位。`formalization.yaml` 分别给出了 [Beal 猜想][mapbeal] 和 [费马大定理][mapflt] 的解答文件及声明名。

## 2. 手稿与 Lean 如何分情况？

手稿第 2 节先看有几个指数等于三。至多一个时，至少有两项是 4-满数，手稿用第 7 节证明的高度界把搜索范围缩到 $`M<2^{57}`$。至少两个时，经过移项和变号，把方程化为 $`x^3+y^3=z^k`$。

Lean 的入口是 [Signatures.lean][signatures]。如果三个底没有公共素因子，方程就给出三个两两互素的幂值。引理 `shrink` 保持各个幂值不变，把指数约化为四或奇素数：若 $`d\mid n`$，则 $`a^n=(a^{n/d})^d`$。例如，指数十二可约化为四，指数十五可约化为三。排序时还要记录原来哪一项是另外两项之和。

对排好序的约化指数 $`i\le j\le k`$，`conjecture_of_signature_families` 将三个小情形 $`(3,3,3)`$、$`(3,3,4)`$、$`(3,4,4)`$ 交给 [SmallSignatures.lean][small]。其余四类可在 [Main.lean][main] 的最后四个调用中逐一对照：

- `Pair.exclude`：$`i\ge4`$ 或 $`j\ge5`$。
- `exclude33k`：$`(3,3,p)`$，其中 $`p\ge5`$ 为素数。
- `Edwards.exclude345`：$`(3,4,5)`$。
- `Mordell.exclude34`：$`(3,4,p)`$，其中 $`p\ge7`$ 为素数；这里还用到了 `Klein.finite347`。

这些调用之前，`Main.lean` 先将谱不等式和局部估计合成全局高度界，再导出有理情形以及六次、十二次情形所需的界。对照两种证明时，最明显的差别是：手稿把 $`(3,4,5)`$ 归入至多一个指数为三的情形，Lean 则为它单列一个证明。

## 3. 为什么等指数情形能推出费马大定理？

若 $`a^n+b^n=c^n`$ 且 $`n\ge3`$，只知道三个底有公共素因子还不是矛盾。关键是三个指数相同：以 $`g=\gcd(a,b,c)`$ 同除三个底，等式两边便同时除以 $`g^n`$，所得解的三个底的最大公因子为一。

[费马大定理的证明][proof] 先调用 Mathlib 的 `fermatLastTheoremWith_of_fermatLastTheoremWith_coprime` 作上述约化，再把三个指数都取为 $`n`$，应用 `BealConjecture.beal_conjecture`。将最大公因子改写为一后，所得不等式就是 $`1<1`$。

## 4. 哪些结论不在本次形式化范围内？

手稿第 8 节的正整数 Nagell–Ljunggren 方程分类、第 9 节的带符号有理 Catalan 方程分类，都不在上述两个 Comparator 目标中。第 9 节用到了 Beal 猜想，但还要处理一个指数为二的情形，这已经超出了 Beal 猜想的假设。

据[上游说明][scope]，同族另外三篇手稿的主结果也不在本次形式化范围内：Erdős–Mollin–Walsh 猜想与 powerful 数等差数列的间隔、同时 adelic 比较与算术张量几何、射影直线上的绝对谱高度不等式。

[paper]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf
[scope]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/385.md
[src]: https://github.com/openai/math/tree/0364b3e06d1c3b91010358658966a9ae79491f15/lean/OAI/NumberTheory/Beal
[beal]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/ComparatorChallenges/Beal.lean#L22-L26
[flt]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/ComparatorChallenges/FermatLastTheorem.lean#L22
[mapbeal]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/formalization.yaml#L1261-L1263
[mapflt]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/formalization.yaml#L1617-L1619
[main]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/OAI/NumberTheory/Beal/Main.lean#L31-L44
[gcd]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/OAI/NumberTheory/Beal/GCD.lean#L33-L47
[proof]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/OAI/NumberTheory/Beal/FermatLastTheorem.lean#L32-L38
[signatures]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/OAI/NumberTheory/Beal/Signatures.lean
[small]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/OAI/NumberTheory/Beal/SmallSignatures.lean
