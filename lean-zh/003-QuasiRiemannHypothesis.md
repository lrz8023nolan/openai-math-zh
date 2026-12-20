# Lean 形式化导读：准黎曼猜想（成果族 003）

- 译稿：[The Quasi-Riemann Hypothesis: A Zero-Free Half-Plane Re(s)>7/8](../preprints-zh/The-Quasi-Riemann-Hypothesis-October-5-2026/paper-zh.pdf)（上游 `preprints/The-Quasi-Riemann-Hypothesis-October-5-2026/`）
- Lean 源码（上游）：`lean/OAI/NumberTheory/DirichletL/` 与配套的 `lean/OAI/NumberTheory/SiegelZeros/`
- 官方说明：上游 `lean/docs/003.md`（同时覆盖同族另一篇 *Uniform exclusion of Landau–Siegel zeros*，该篇本仓库尚未翻译）
- 规模（commit `0a7d702`）：`DirichletL` **2,926 个 `.lean`、489,484 行（约 29 MB）**，23 个子目录 + 54 个根级文件；`SiegelZeros` 306 个文件、70,124 行；两组共 3,232 文件 / 559,608 行

## 1. 结论与入口

译稿所对应的 Quasi-Riemann 结论在 `DirichletL/Nonvanishing.lean` 中给出（`7/8 < Re s` 无零点）：

```lean
/-- 黎曼 zeta 函数在 `7/8 < Re s` 不为零。 -/
theorem riemannZeta_ne_zero_of_seven_eighths_lt_re
    {s : ℂ} (hs : (7 / 8 : ℝ) < s.re) : riemannZeta s ≠ 0

/-- Dirichlet L 函数在 `7/8 < Re s` 不为零，主特征在 `s = 1` 的极点除外。 -/
theorem LFunction_ne_zero_of_seven_eighths_lt_re
    {q : ℕ} [NeZero q] (χ : DirichletCharacter ℂ q) {s : ℂ}
    (hs : (7 / 8 : ℝ) < s.re) (hpole : ¬ (χ = 1 ∧ s = 1)) :
    _root_.DirichletCharacter.LFunction χ s ≠ 0
```

证明项都指向 `SevenEighths.ProbeFinalAssemblyUnconditional`（`DirichletL/Detector/FinalAssemblyUnconditional.lean`）：

- `riemannZeta_ne_zero_of_seven_eighths_lt_re` 用 `.zeta_nonzero`
- `LFunction_ne_zero_of_seven_eighths_lt_re` 用 `.dirichlet_nonzero`

Hecke 情形在 `DirichletL/Hecke/Nonvanishing.lean`：对 $\mathbb Q(\sqrt{-3})$ 上的有限阶 Hecke 特征（含 ray class 特征版本）证明同一 $7/8$ 界，证明项为 `LFunction_ne_zero_of_certified_bands` 与 `ProbeFinalAssemblyUnconditional.detector_certified_bands`：

```lean
theorem LFunction_ne_zero_of_seven_eighths_lt_re
    (χ : Character) {s : ℂ} (hs : (7 / 8 : ℝ) < s.re)
    (hpole : ¬ (χ.residue = 1 ∧ s = 1)) : LFunction χ s ≠ 0
```

配套 `SiegelZeros/` 证明 Landau–Siegel 零点的统一对数排除区（主声明 `OAI.SiegelZeros.WeightedTorusJets.exists_absolute_real_zero_gap`，文件 `SiegelZeros/Conclusions/Theorem.lean`）；它对应同族另一篇手稿，不属于本仓库已译的 Quasi-Riemann 文本。

## 2. 目录与主要模块

`DirichletL/` 按证明环节分为 23 个子目录，规模前 12 的组如下（文件数 / 行数）：

| 目录 | 规模 | 内容（按目录名与入口文件） |
|---|---:|---|
| `Moments` | 679 / 83,304 | 矩估计与均方估计 |
| `Eisenstein` | 82 / 53,451 | Eisenstein/theta 级数与相关展开 |
| `Detector` | 414 / 42,514 | 检测器构造、认证频带与最终装配（`FinalAssembly*`） |
| `Descent` | 419 / 41,920 | 下降与归纳环节 |
| `CubicSieve` | 91 / 37,108 | 三次筛 |
| `Energy` | 208 / 27,602 | 能量估计 |
| `Inversion` | 155 / 24,412 | 反演（`Continuation*` 等） |
| `QuadraticSieve` | 36 / 24,010 | 二次筛 |
| `Reflection` | 266 / 23,469 | 反射 |
| `GaussSum` | 34 / 23,396 | Gauss 和 |
| `Hecke` | 182 / 21,609 | $\mathbb Q(\sqrt{-3})$ 上的 Hecke $L$ 函数入口（`Hecke/Nonvanishing.lean`） |
| `PrimeRows` | 182 / 18,265 | 素数行与素数计数 |

其余子目录：`MeanSquare`、`RowCompletion`、`Mellin`、`Poisson`、`Arithmetic`、`Dictionary`、`Reciprocity`、`Cusp`、`Fourier`、`ChineseRemainder`、`PrimeCounting`；根级还有 54 个 `.lean` 文件（如 `Nonvanishing.lean`、`Foundation.lean`、`Parameters*.lean`），共 11,062 行。

## 3. 验证入口

据 `lean/docs/003.md`，Comparator 目标为：

| 结果 | Comparator 文件（上游 `lean/ComparatorChallenges/`） |
|---|---|
| 黎曼 zeta 的 $7/8$ 界 | `QuasiRiemannHypothesis.lean` |
| Dirichlet $L$ 函数的 $7/8$ 界 | `DirichletSevenEighths.lean` |
| 有限阶 Hecke $L$ 函数的 $7/8$ 界 | `HeckeSevenEighths.lean` |
| 实零点的统一间隙（Siegel 零点配套论文） | `SiegelZeros.lean` |

`formalization.yaml` 中对应的主声明文件为 `OAI/NumberTheory/DirichletL/Nonvanishing.lean`（zeta 与 Dirichlet）、`OAI/NumberTheory/DirichletL/Hecke/Nonvanishing.lean`（Hecke）、`OAI/NumberTheory/SiegelZeros/Conclusions/Theorem.lean`（Siegel 零点）。
