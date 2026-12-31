# 翻译进度与认领状态

> 「摘要精译」指 summaries-zh/ 下的标准论文式对照翻译（标题／摘要／主结果中英对照 + 背景注解）；「全文翻译」指与上游 preprints/ 目录一一对应的完整论文中文版（LaTeX 复刻）；「成果族目录」指 contents-zh/CONTENTS-zh.md 的中文目录。

## 目录结构说明

`preprints-zh/` 目录结构与上游 `preprints/` 保持一致：

- **`preprints-zh/<手稿 Slug>/`**：与上游 `preprints/<手稿 Slug>/` 同名对应。内部 `build/` 为中文 LaTeX 译稿（`main-zh.tex` + `sections/` 等，对应上游的 `main.tex`），根目录 `paper-zh.pdf` 为编译产物（对应上游 `paper.pdf`）。
- **`preprints-zh/summaries-zh/`**：成果族级摘要精译（上游无对应层级，为本项目新增）。

## 摘要精译（summaries-zh/，按成果族编号排序）

| # | 成果族 | 学科 | Lean | 状态 | 译文 |
|---|---|---|---|---|---|
| 002 | 完整 BSD 公式（低 Selmer 余秩） | 数论 | ❌ | ✅ 完成 | [002-bsd-low-selmer-corank.md](preprints-zh/summaries-zh/002-bsd-low-selmer-corank.md) |
| 003 | 准黎曼猜想 | 数论 | ✅ | ✅ 完成 | [003-quasi-riemann-hypothesis.md](preprints-zh/summaries-zh/003-quasi-riemann-hypothesis.md) |
| 004 | ℚ 上的希尔伯特第十问题 | 数论 | ❌ | ✅ 完成 | [004-hilbert-tenth-q.md](preprints-zh/summaries-zh/004-hilbert-tenth-q.md) |
| 017 | π 的无理性指数为 2 | 数论 | ✅ | ✅ 完成 | [017-irrationality-exponent-pi.md](preprints-zh/summaries-zh/017-irrationality-exponent-pi.md) |
| 032 | CM 阿贝尔簇的有理 Hodge 猜想 | 代数与复几何 | ✅ | ✅ 完成 | [032-cm-hodge-k3.md](preprints-zh/summaries-zh/032-cm-hodge-k3.md) |
| 074 | 挂谷问题（三维/四维） | 实与复分析 | ❌ | ✅ 完成 | [074-kakeya-3d-4d.md](preprints-zh/summaries-zh/074-kakeya-3d-4d.md) |
| 102 | 唯一游戏猜想 | 理论计算机科学 | ✅ | ✅ 完成 | [102-unique-games.md](preprints-zh/summaries-zh/102-unique-games.md) |
| 143 | 希尔伯特第十六问题：极限环一致界 | 动力系统与遍历理论 | ✅ | ✅ 完成 | [143-hilbert-16-limit-cycles.md](preprints-zh/summaries-zh/143-hilbert-16-limit-cycles.md) |
| 246 | Cannon 猜想 | 群论 | ✅ | ✅ 完成 | [246-cannon-conjecture.md](preprints-zh/summaries-zh/246-cannon-conjecture.md) |
| 287 | 自由群因子同构 | 算子代数 | ✅ | ✅ 完成 | [287-free-group-factors.md](preprints-zh/summaries-zh/287-free-group-factors.md) |

## 全文翻译（LaTeX 原版复刻）

用 XeLaTeX + ctexart 翻译上游 .tex 源码并重编译，章节、公式编号、定理环境与英文原文一一镜像；目录结构与上游一一对应（见上）。

| # | 手稿（Slug） | 所属成果族 | 状态 | 译稿 / PDF |
|---|---|---|---|---|
| 102-1 | [The-Unique-Games-Theorem-September-23-2026](https://github.com/openai/math/blob/main/preprints/The-Unique-Games-Theorem-September-23-2026/paper.pdf)（唯一游戏定理） | 102 唯一游戏猜想 | ✅ 完成（59 页） | [build/](preprints-zh/The-Unique-Games-Theorem-September-23-2026/build/) ｜ [paper-zh.pdf](preprints-zh/The-Unique-Games-Theorem-September-23-2026/paper-zh.pdf) |
| 102-2 | [A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026](https://github.com/openai/math/blob/main/preprints/A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026/paper.pdf)（最优 Max-Cut 难度的直接证明） | 102 唯一游戏猜想 | ✅ 完成（37 页） | [build/](preprints-zh/A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026/build/) ｜ [paper-zh.pdf](preprints-zh/A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026/paper-zh.pdf) |
| 017 | [The-irrationality-exponent-of-pi-is-2-September-24-2026](https://github.com/openai/math/blob/main/preprints/The-irrationality-exponent-of-pi-is-2-September-24-2026/paper.pdf)（π 的无理性指数为 2） | 017 π 的无理性指数为 2 | ✅ 完成（20 页） | [build/](preprints-zh/The-irrationality-exponent-of-pi-is-2-September-24-2026/build/) ｜ [paper-zh.pdf](preprints-zh/The-irrationality-exponent-of-pi-is-2-September-24-2026/paper-zh.pdf) |
| 287 | [An-isomorphism-of-the-free-group-factors-September-23-2026](https://github.com/openai/math/blob/main/preprints/An-isomorphism-of-the-free-group-factors-September-23-2026/An-isomorphism-of-the-free-group-factors-September-23-2026.pdf)（自由群因子的一个同构） | 287 自由群因子同构 | ✅ 完成（20 页） | [build/](preprints-zh/An-isomorphism-of-the-free-group-factors-September-23-2026/build/) ｜ [paper-zh.pdf](preprints-zh/An-isomorphism-of-the-free-group-factors-September-23-2026/paper-zh.pdf) |
| 032 | [The-rational-Hodge-conjecture-for-CM-abelian-varieties-October-6-2026](https://github.com/openai/math/blob/main/preprints/The-rational-Hodge-conjecture-for-CM-abelian-varieties-October-6-2026/paper.pdf)（CM 阿贝尔簇的有理 Hodge 猜想） | 032 CM 阿贝尔簇的有理 Hodge 猜想 | ✅ 完成（43 页） | [build/](preprints-zh/The-rational-Hodge-conjecture-for-CM-abelian-varieties-October-6-2026/build/) ｜ [paper-zh.pdf](preprints-zh/The-rational-Hodge-conjecture-for-CM-abelian-varieties-October-6-2026/paper-zh.pdf) |
| — | 004、143、246 等精选全文 | — | ⏳ 待译 | 摘要精译已完成；全文按篇推进 |

**上游新增（2026-10-27 同步，上游 commit `7ef5c0c`）**：

| # | 手稿（Slug） | 说明 | 状态 | 译稿 / PDF |
|---|---|---|---|---|
| 新 | [The-Exponential-Time-Hypothesis-is-False-October-25-2026](https://github.com/openai/math/blob/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf)（时间指数猜想是错误的） | 证伪 ETH 的全文翻译；约 5900 行源码（主文件 + 3 个 quantitative 附录），55 页 | ✅ 完成（55 页） | [build/](preprints-zh/The-Exponential-Time-Hypothesis-is-False-October-25-2026/build/) ｜ [paper-zh.pdf](preprints-zh/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper-zh.pdf) |
| 新 | [The-Quasi-Riemann-Hypothesis-October-5-2026](https://github.com/openai/math/blob/main/preprints/The-Quasi-Riemann-Hypothesis-October-5-2026/paper.pdf)（准黎曼猜想） | 成果族 003 的 10-5 修订版全文翻译；3988 行源码，正文 7 节 + 2 个附录，45 页 | ✅ 完成（45 页） | [build/](preprints-zh/The-Quasi-Riemann-Hypothesis-October-5-2026/build/) ｜ [paper-zh.pdf](preprints-zh/The-Quasi-Riemann-Hypothesis-October-5-2026/paper-zh.pdf) |
| 新 | [The-Kakeya-maximal-conjecture-in-three-dimensions-September-23-2026](https://github.com/openai/math/blob/main/preprints/The-Kakeya-maximal-conjecture-in-three-dimensions-September-23-2026/paper.pdf)（三维挂谷极大猜想） | 成果族 074 的三维极大猜想全文翻译；约 7800 行源码，正文 8 节 + 3 幅示意图（标签已中文化），79 页 | ✅ 完成（79 页） | [build/](preprints-zh/The-Kakeya-maximal-conjecture-in-three-dimensions-September-23-2026/build/) ｜ [paper-zh.pdf](preprints-zh/The-Kakeya-maximal-conjecture-in-three-dimensions-September-23-2026/paper-zh.pdf) |
| 新 | [Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026](https://github.com/openai/math/blob/main/preprints/Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026/paper.pdf)（低 Selmer 余秩下的精确 BSD 公式） | 成果族 002 主论文全文翻译（10-7 修订版）；约 7500 行源码，正文 10 节 + 1 幅流程图，71 页 | ✅ 完成（71 页） | [build/](preprints-zh/Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026/build/) ｜ [paper-zh.pdf](preprints-zh/Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026/paper-zh.pdf) |

**上游新增（2026-12-17 同步，上游 commit `0a7d702`，PR #8）**：

| # | 手稿（Slug） | 说明 | 状态 | 译稿 / PDF |
|---|---|---|---|---|
| 384 | [The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026](https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper.pdf)（Dedekind zeta 函数的扩展黎曼假设） | 成果族 384 全文翻译；11,824 行单文件源码，20 节 + 附录 A + 40 条参考文献，10 幅 tikz 图；118 页。Lean 形式化导读见 [lean-zh/384-ExtendedRiemannHypothesis.md](lean-zh/384-ExtendedRiemannHypothesis.md)（631 文件 / 78,709 行） | ✅ 完成（118 页） | [build/](preprints-zh/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/build/) ｜ [paper-zh.pdf](preprints-zh/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper-zh.pdf) |

**成果族 382（本次仅译 Schanuel 猜想一篇）**：

| # | 手稿（Slug） | 说明 | 状态 | 译稿 / PDF |
|---|---|---|---|---|
| 382 | [Schanuels-conjecture-December-11-2026](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf)（Schanuel 猜想） | 成果族 382 第 4 篇全文翻译；1,877 行单文件源码，正文 7 节 + 24 条参考文献，1 幅 amscd 交换图；17 页。Lean 形式化导读见 [lean-zh/382-SchanuelConjecture.md](lean-zh/382-SchanuelConjecture.md)。382 的 Lean 是族级目录 `lean/OAI/NumberTheory/Transcendence/`（12,033 个 `.lean`），覆盖面大于这一篇。同族另外 7 篇本次未译。 | ✅ 完成（17 页） | [build/](preprints-zh/Schanuels-conjecture-December-11-2026/build/) ｜ [paper-zh.pdf](preprints-zh/Schanuels-conjecture-December-11-2026/paper-zh.pdf) |

**成果族 039（本次仅译平面曲线 Nagata 猜想一篇）**：

| # | 手稿（Slug） | 说明 | 状态 | 译稿 / PDF |
|---|---|---|---|---|
| 039 | [Nagatas-Conjecture-for-Plane-Curves-September-23-2026](https://github.com/openai/math/blob/main/preprints/Nagatas-Conjecture-for-Plane-Curves-September-23-2026/main.pdf)（平面曲线的 Nagata 猜想） | 成果族 039 主手稿全文翻译；多文件 `article`，引言 + 4 节正文 + 推论，1 幅 tikz 图，17 条参考文献；21 页。Lean 形式化导读见 [lean-zh/039-NagataConjecture.md](lean-zh/039-NagataConjecture.md)。039 的 Lean 同时覆盖同族另一篇极大 Seshadri 常数，该篇本次未译。 | ✅ 完成（21 页） | [build/](preprints-zh/Nagatas-Conjecture-for-Plane-Curves-September-23-2026/build/) ｜ [paper-zh.pdf](preprints-zh/Nagatas-Conjecture-for-Plane-Curves-September-23-2026/paper-zh.pdf) |

**成果族 001**：

| # | 手稿（Slug） | 说明 | 状态 | 译稿 / PDF |
|---|---|---|---|---|
| 001 | [Milnes-rationality-conjecture-for-abelian-varieties-October-7-2026](https://github.com/openai/math/blob/main/preprints/Milnes-rationality-conjecture-for-abelian-varieties-October-7-2026/paper.pdf)（阿贝尔簇的 Milne 有理性猜想） | 成果族 001 全文翻译；多文件 `article`，引言 + 5 节正文，1 幅 tikz 图，参考文献用 `thebibliography`；30 页。上游 `lean/docs/` 与 `lean/formalization.yaml` 中无对应 Lean 形式化，因此没有导读。 | ✅ 完成（30 页） | [build/](preprints-zh/Milnes-rationality-conjecture-for-abelian-varieties-October-7-2026/build/) ｜ [paper-zh.pdf](preprints-zh/Milnes-rationality-conjecture-for-abelian-varieties-October-7-2026/paper-zh.pdf) |

**成果族 385（本次仅译 Beal 猜想与三阶素数一篇）**：

| # | 手稿（Slug） | 说明 | 状态 | 译稿 / PDF |
|---|---|---|---|---|
| 385 | [Beals-conjecture-and-primes-of-order-three-December-14-2026](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf)（Beal 猜想与三阶素数） | 成果族 385 第 1 篇全文翻译；英文原稿 3,928 行、45 页，正文 9 节，2 幅 TikZ 图，43 条参考文献。[Lean 形式化导读](lean-zh/385-BealConjecture.md) 对照手稿与形式化证明的不同路线。 | ✅ 完成（41 页） | [build/](preprints-zh/Beals-conjecture-and-primes-of-order-three-December-14-2026/build/) ｜ [paper-zh.pdf](preprints-zh/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper-zh.pdf) |

**成果族 108**：

| # | 手稿（Slug） | 说明 | 状态 | 译稿 / PDF |
|---|---|---|---|---|
| 108 | [A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026](https://github.com/openai/math/blob/main/preprints/A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026/A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026.pdf)（积和式边界行列式复杂度的立方下界） | 成果族 108 全文翻译；英文原稿 35 页，多文件 `article`，正文 9 节，2 幅图，natbib 参考文献，原文有目录。[Lean 形式化导读](lean-zh/108-PermanentCubic.md) 对照 Comparator 陈述与手稿路线。 | ✅ 完成（31 页） | [build/](preprints-zh/A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026/build/) ｜ [paper-zh.pdf](preprints-zh/A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026/paper-zh.pdf) |

## Lean 形式化导读（lean-zh/）

已译全文手稿中，成果族 003、017、032、039、102、108、287、378、382、384、385 附有 Lean 形式化，各有中文导读（只读上游源码，不含代码副本）；成果族 001（Milne 有理性）、002（BSD）与 074（三维挂谷）上游没有 Lean 目录。017 的 Comparator 只挑战 \(\mu(\pi)=2\)；导读同时记录同一目录中对经典 Flint–Hills 级数收敛的形式化。287 的 Comparator 挑战全部插值自由群因子同构。032 的 Comparator 只挑战 CM 阿贝尔簇上有理 Hodge 类的代数性。382 的 Lean 是族级形式化；导读以 Schanuel 猜想一篇为主，并写明 Comparator 未覆盖实指数域可判定性。039 的 Lean 同时覆盖平面曲线 Nagata 猜想与任意极化曲面的最终极大 Seshadri 常数；导读以已译的平面曲线一篇为主。385 的 Lean 覆盖 Beal 猜想与费马大定理，证明路线与手稿不同，不包括第 8、9 节的方程分类或同族另三篇的主结果。108 的 Lean 覆盖积和式的精确与边界行列式立方下界，以及光滑初始形式下界；手稿中的代数分支程序推论不在 Comparator 陈述中。

| 成果族 | 手稿 | 上游 Lean 源码 | 中文导读 |
|---|---|---|---|
| 003 | 准黎曼猜想 | `lean/OAI/NumberTheory/DirichletL/` | [003-QuasiRiemannHypothesis.md](lean-zh/003-QuasiRiemannHypothesis.md) |
| 017 | π 的无理性指数为 2 | `lean/OAI/NumberTheory/PiExponent/` | [017-IrrationalityExponentPi.md](lean-zh/017-IrrationalityExponentPi.md) |
| 032 | CM 阿贝尔簇的有理 Hodge 猜想 | `lean/OAI/AlgebraicGeometry/HodgeConjecture/`、`ComplexMultiplication/` | [032-CMHodgeConjecture.md](lean-zh/032-CMHodgeConjecture.md) |
| 102 | 唯一游戏定理、最优 Max-Cut 难度 | `lean/OAI/Computability/UniqueGames/`、`MaxCut/` | [102-UniqueGamesAndMaxCut.md](lean-zh/102-UniqueGamesAndMaxCut.md) |
| 287 | 自由群因子的同构 | `lean/OAI/Analysis/FreeGroupFactor/`、`InterpolatedFactors/` | [287-FreeGroupFactors.md](lean-zh/287-FreeGroupFactors.md) |
| 378 | 时间指数猜想的证伪 | `lean/OAI/Algorithms/SubexponentialSAT/` | [378-ExponentialTimeHypothesis.md](lean-zh/378-ExponentialTimeHypothesis.md) |
| 384 | Dedekind zeta 扩展黎曼假设 | `lean/OAI/NumberTheory/ExtendedRiemannHypothesis/` | [384-ExtendedRiemannHypothesis.md](lean-zh/384-ExtendedRiemannHypothesis.md) |
| 382 | Schanuel 猜想 | `lean/OAI/NumberTheory/Transcendence/` | [382-SchanuelConjecture.md](lean-zh/382-SchanuelConjecture.md) |
| 039 | 平面曲线的 Nagata 猜想 | `lean/OAI/AlgebraicGeometry/PlaneCurves/`、`Seshadri/` | [039-NagataConjecture.md](lean-zh/039-NagataConjecture.md) |
| 385 | Beal 猜想与三阶素数 | `lean/OAI/NumberTheory/Beal/` | [385-BealConjecture.md](lean-zh/385-BealConjecture.md) |
| 108 | 积和式边界行列式复杂度的立方下界 | `lean/OAI/Algebra/Determinantal/` | [108-PermanentCubic.md](lean-zh/108-PermanentCubic.md) |

索引见 [lean-zh/README.md](lean-zh/README.md)。

## 成果族目录翻译（contents-zh/）

- 状态：**✅ 完成**——[CONTENTS-zh.md](contents-zh/CONTENTS-zh.md) 覆盖全部 **382 个成果族 / 764 篇手稿**（255 个族带 Lean 形式化标记，已随上游 2026-12-27 更新同步），编号与上游一一对应，按 17 个学科分组。
- 后续深化：各手稿摘要的中文翻译与逐节精读。认领说明尚未单独成文。

## 上游同步

- 目录翻译基于上游 commit `adc7f12`（2026-10-06）。
- 2026-10-27 同步至上游 commit `7ef5c0c`，新增 ETH 证伪论文全文翻译（见上表）。
- 2026-12-17 同步至上游 commit `0a7d702`（2026-12-12，PR #8），新增成果族 384 全文翻译与 Lean 导读（见上表）。
- 2026-12-30 同步至上游 commit `0364b3e`（2026-12-27，PR #11），中文目录更新为 382 族 / 764 篇 / 255 个 Lean 标记；重写已过时的 `summaries-zh/032`。已译 7 篇全文对应的上游源码在此次更新中未改动。
- 上游承诺持续补充 Lean 形式化与修订。上游更新后，本表将标记过时译文。
