# Lean 形式化导读索引

本目录为 `openai-math-zh` 已译手稿所对应的上游 Lean 形式化提供中文结构导读。导读只读上游源码，不改动任何 `.lean` 文件。003、102、378、384 的统计基于上游 commit `0a7d702`（2026-12-12，PR #8）；017、032、039、108、287、382 与 385 的统计基于上游 commit `0364b3e`（2026-12-27，PR #11）。

## 已译全文与 Lean 覆盖情况

| 成果族 | 中文译稿 | 上游是否附带 Lean | Lean 形式化源码（上游） | 导读 |
|---|---|---|---|---|
| 003 准黎曼猜想 | [The-Quasi-Riemann-Hypothesis-October-5-2026](../preprints-zh/The-Quasi-Riemann-Hypothesis-October-5-2026/paper-zh.pdf) | 有 | `lean/OAI/NumberTheory/DirichletL/`（另有配套的 `SiegelZeros/`） | [003-QuasiRiemannHypothesis.md](003-QuasiRiemannHypothesis.md) |
| 017 π 的无理性指数为 2 | [The-irrationality-exponent-of-pi-is-2-September-24-2026](../preprints-zh/The-irrationality-exponent-of-pi-is-2-September-24-2026/paper-zh.pdf) | 有 | `lean/OAI/NumberTheory/PiExponent/` | [017-IrrationalityExponentPi.md](017-IrrationalityExponentPi.md) |
| 032 CM 阿贝尔簇的有理 Hodge 猜想 | [The-rational-Hodge-conjecture-for-CM-abelian-varieties-October-6-2026](../preprints-zh/The-rational-Hodge-conjecture-for-CM-abelian-varieties-October-6-2026/paper-zh.pdf) | 有 | `lean/OAI/AlgebraicGeometry/HodgeConjecture/`、`ComplexMultiplication/` | [032-CMHodgeConjecture.md](032-CMHodgeConjecture.md) |
| 287 自由群因子的同构 | [An-isomorphism-of-the-free-group-factors-September-23-2026](../preprints-zh/An-isomorphism-of-the-free-group-factors-September-23-2026/paper-zh.pdf) | 有 | `lean/OAI/Analysis/FreeGroupFactor/`、`InterpolatedFactors/` | [287-FreeGroupFactors.md](287-FreeGroupFactors.md) |
| 102 唯一游戏定理与最优 Max-Cut 难度 | [The-Unique-Games-Theorem-September-23-2026](../preprints-zh/The-Unique-Games-Theorem-September-23-2026/paper-zh.pdf) | 有 | `lean/OAI/Computability/UniqueGames/` | [102-UniqueGamesAndMaxCut.md](102-UniqueGamesAndMaxCut.md) |
| 102 最优 Max-Cut 难度（同族第二篇） | [A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026](../preprints-zh/A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026/paper-zh.pdf) | 有 | `lean/OAI/Computability/MaxCut/` | 同上 |
| 378 时间指数猜想的证伪 | [The-Exponential-Time-Hypothesis-is-False-October-25-2026](../preprints-zh/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper-zh.pdf) | 有 | `lean/OAI/Algorithms/SubexponentialSAT/` | [378-ExponentialTimeHypothesis.md](378-ExponentialTimeHypothesis.md) |
| 384 Dedekind zeta 扩展黎曼假设 | [The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026](../preprints-zh/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper-zh.pdf) | 有 | `lean/OAI/NumberTheory/ExtendedRiemannHypothesis/` | [384-ExtendedRiemannHypothesis.md](384-ExtendedRiemannHypothesis.md) |
| 382 Schanuel 猜想 | [Schanuels-conjecture-December-11-2026](../preprints-zh/Schanuels-conjecture-December-11-2026/paper-zh.pdf) | 有（族级） | `lean/OAI/NumberTheory/Transcendence/` | [382-SchanuelConjecture.md](382-SchanuelConjecture.md) |
| 039 平面曲线的 Nagata 猜想 | [Nagatas-Conjecture-for-Plane-Curves-September-23-2026](../preprints-zh/Nagatas-Conjecture-for-Plane-Curves-September-23-2026/paper-zh.pdf) | 有（族级） | `lean/OAI/AlgebraicGeometry/PlaneCurves/`（同族另有 `Seshadri/`） | [039-NagataConjecture.md](039-NagataConjecture.md) |
| 385 Beal 猜想与三阶素数 | [Beals-conjecture-and-primes-of-order-three-December-14-2026](../preprints-zh/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper-zh.pdf) | 有（Beal 猜想与费马大定理） | `lean/OAI/NumberTheory/Beal/` | [385-BealConjecture.md](385-BealConjecture.md) |
| 108 积和式边界行列式复杂度的立方下界 | [A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026](../preprints-zh/A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026/paper-zh.pdf) | 有（精确与边界立方下界，以及光滑初始形式） | `lean/OAI/Algebra/Determinantal/` | [108-PermanentCubic.md](108-PermanentCubic.md) |
| 001 阿贝尔簇的 Milne 有理性猜想 | [Milnes-rationality-conjecture-for-abelian-varieties-October-7-2026](../preprints-zh/Milnes-rationality-conjecture-for-abelian-varieties-October-7-2026/paper-zh.pdf) | 无 | 上游 `lean/docs/` 与 `lean/formalization.yaml` 中无对应目录 | — |
| 002 低 Selmer 余秩精确 BSD 公式 | [Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026](../preprints-zh/Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026/paper-zh.pdf) | 无 | 上游 `lean/docs/` 与 `lean/formalization.yaml` 中无对应目录 | — |
| 074 三维挂谷极大猜想 | [The-Kakeya-maximal-conjecture-in-three-dimensions-September-23-2026](../preprints-zh/The-Kakeya-maximal-conjecture-in-three-dimensions-September-23-2026/paper-zh.pdf) | 无 | 同上 | — |

上游为成果族 003、017、032、039、102、108、287、378、382、384、385 分别提供了相应的 `lean/docs/*.md`；001、002 与 074 只有手稿与 PDF，没有 Lean 形式化，因此本目录没有它们的导读。017 的 Comparator 只挑战 \(\mu(\pi)=2\)；同一 Lean 目录另外形式化了经典 Flint–Hills 级数的收敛。287 的 Comparator 挑战全部插值自由群因子同构；基本群结论在源码中写出，自由熵维数不在该形式化范围内。032 的 Comparator 只挑战 CM 阿贝尔簇上有理 Hodge 类的代数性；手稿中的 Tate 猜想与 Hodge 标准猜想推论不在该形式化范围内。382 的 Lean 是族级形式化，覆盖 \(p\)-进 Schanuel、Leopoldt、奇数 zeta 等同族其他手稿；本仓库目前只译了 Schanuel 猜想一篇。Comparator 不陈述实指数域可判定性。039 的 Lean 同时覆盖平面曲线 Nagata 猜想与任意极化曲面的最终极大 Seshadri 常数；本仓库目前只译了前一篇。

385 的 Lean 以不同于手稿的路线证明 Beal 猜想，并推出费马大定理。正整数 Nagell–Ljunggren 方程、带符号的有理 Catalan 方程和同族另外三篇手稿的主结果不在该形式化范围内。

108 的 Lean 证明积和式精确与边界行列式复杂度的立方下界，以及光滑初始形式下界。手稿中的代数分支程序推论不在该形式化范围内；中间维数估计与手稿第 6 节的 Severi 论证也不相同。详见各导读。
