# Lean 形式化导读：Schanuel 猜想（成果族 382）

- 译稿：[Schanuel 猜想](../preprints-zh/Schanuels-conjecture-December-11-2026/paper-zh.pdf)（上游 `preprints/Schanuels-conjecture-December-11-2026/`）
- Lean 源码（上游）：族级目录 `lean/OAI/NumberTheory/Transcendence/`
- 官方说明：上游 `lean/docs/382.md`（同时覆盖同族另外 7 篇手稿）
- 统计基于上游 commit `0364b3e`
- 本导读只读代码，不修改、不复制上游 `.lean` 文件

382 的 Lean 是**族级**形式化，覆盖面大于本次翻译的这一篇。同一目录还形式化了 \(p\)-进 Schanuel、Leopoldt 与 Gross–Kuz’min、奇数 zeta 值与多重 zeta、曲线周期逼近、Mumford–Tate 等结论。那些手稿本次未译，下文只在范围说明里点到。

本次只读拉取了与复 Schanuel 直接相关的子集：`Schanuel/`、`Exponential/`、`Proofs/`、根级文件，以及 `MixedTate/NumericalPeriods.lean`。全树文件数来自 `git ls-tree`。

## 1. 范围：一篇手稿与一族形式化

官方说明写明，Lean 证明：

- \(\mathbb C\) 上的 Schanuel 猜想，以及每个素数 \(p\) 在 \(p\)-进指数收敛开圆盘上的类似陈述；
- 有限元组连同其指数在 \(\mathbb Q\) 上的超越次数，至少等于该元组的有理秩；该秩等于微分 \(dz-d(\exp z)/\exp z\) 所张成空间的维数；
- 特别地，\(e\) 与 \(\pi\) 代数无关；
- 四指数猜想的复形式、强复形式与 \(p\)-进形式；
- 非零代数数的有理无关对数在代数数上代数无关（复对数与规范化 \(p\)-进对数）；
- 以及同族其他手稿中的 Leopoldt、奇数 zeta、曲线周期逼近等。

Comparator **不**覆盖各手稿中的一般张量界、Hodge 滤链的阿代尔比较、周期关系的单值定理、阿贝尔簇的 Mumford–Tate 猜想。也不陈述实指数域的可判定性、Gross 首项公式，以及 \(p\)-进指数图的局部维数公式。

因此：本次译稿第 1 节推论「实指数域一阶理论可判定」不在 Comparator 陈述内；在已拉取的源码中也没有对应的可判定性出口定理。

全树 `lean/OAI/NumberTheory/Transcendence/` 共 **12,033** 个 `.lean` 文件。其中与本篇关系最直接的是：

| 目录 / 文件 | 文件 / 行数 | 职责 |
|---|---:|---|
| `Schanuel/` | 880 / 176,081 | 复 Schanuel 的反例排除、射流与轨道估计、主证明装配 |
| `Exponential/` | 363 / 83,577 | \(e,\pi\)、四指数、对数无关、幂的超越性等数值推论 |
| `Proofs/` | 29 / 9,323 | 把各接口命题装配成 `assembled` 证明项 |
| 根级 6 个文件 | 516 行 | 含出口 `Schanuel.lean`，以及 `qbar` 等公共记号 |
| `MixedTate/NumericalPeriods.lean` | 27 行 | 对数无关与 \(\pi\) 加素数对数的 Comparator 出口 |

`Schanuel/` 内规模最大的子目录包括 `Presentation`（85 / 13,378）、`Growth`（37 / 8,707）、`GHZ`（37 / 8,094）、`Leakage`（34 / 7,353）、`Register`（29 / 7,329）。`Exponential/` 内较大的是 `Transport`、`RR`、`ME`、`Siegel`。

同族其余大目录（本次未展开阅读）包括 `PeriodBounds`（2,812）、`MumfordTate`（1,487）、`MixedTate`（986）、`PadicSchanuel`（295）、`PadicLogarithms`（53）、`CurvePeriods`（159）。

## 2. 与本篇对应的 Comparator 出口

根文件 `Schanuel.lean` 导出与挑战一致的复 Schanuel 界：

```lean
theorem schanuel (n : ℕ) (z : Fin n → ℂ) (hz : LinearIndependent ℚ z) :
    (n : Cardinal) ≤ Algebra.trdeg ℚ (IntermediateField.adjoin ℚ
      (Set.range z ∪ Set.range (Complex.exp ∘ z))) :=
  Schanuel.Conjecture.holds n z hz
```

挑战文件 `ComparatorChallenges/Schanuel.lean` 的陈述用 `adjoin` 与 `cexp`，数学内容相同：有理无关的 \(n\) 元组连同指数，超越次数至少为 \(n\)。空元组包含在内。

微分形式在 `Schanuel/Discrepancy.lean`：

```lean
noncomputable def discrepancy (z : ℂ) : Ω[ℂ⁄ℚ] :=
  D ℚ ℂ z - (exp z)⁻¹ • D ℚ ℂ (exp z)

theorem finrank_span_discrepancy (ι : Type) [Finite ι] (z : ι → ℂ) :
    Module.finrank ℂ (Submodule.span ℂ (Set.range (discrepancy ∘ z))) =
      Module.finrank ℚ (Submodule.span ℚ (Set.range z))

theorem exists_derivation_discrepancy_eq (f : ℂ →+ ℂ) :
    ∃ δ : Derivation ℚ ℂ ℂ, ∀ z : ℂ, δ z - δ (exp z) / exp z = f z
```

这对应译稿定理「微分无关」：\(w(z_j)\) 的复张成维数等于有理秩，并且任意加性映射可由某个域导子实现为指数偏差。

与本篇推论直接相关、且被 Comparator 点名的数值结论包括：

| 结论 | 出口 |
|---|---|
| \(e\) 与 \(\pi\) 在 \(\mathbb Q\) 上代数无关 | `Exponential/EulerPi.lean` 的 `algebraicIndependent_e_pi` |
| 非零代数 \(\beta\) 时 \(e^\beta\) 与 \(\pi\) 代数无关；\(e+\pi\) 与 \(e\pi\) 代数无关 | 同文件 |
| 代数数的有理无关对数代数无关；\(\pi\) 与全体素数实对数代数无关 | `MixedTate/NumericalPeriods.lean` |
| 四指数猜想及其对数形式；无理实 \(t\) 时 \(2^t\) 或 \(3^t\) 超越 | `Exponential/FourExponentials.lean` |
| \(e^e\)、\(2^e\) 超越，以及二者非平凡整数幂乘积超越 | `Exponential/Powers.lean` |

译稿推论中的五常数 \(e,\pi,\log\pi,e^\pi,\pi^e\) 联合代数无关，在已拉取源码中没有单独的同名出口；它在数学上由 Schanuel 界推出，但不是 Comparator 条目。

## 3. 主证明链

陈述在 `Schanuel/Statement.lean`：

```lean
def Conjecture : Prop :=
  ∀ (n : ℕ) (z : Fin n → ℂ), LinearIndependent ℚ z →
    (n : Cardinal) ≤ Algebra.trdeg ℚ
      (IntermediateField.adjoin ℚ (Set.range z ∪ Set.range (Complex.exp ∘ z)))
```

`Schanuel/Proof.lean` 最后两步是：

```lean
theorem NoCounterexample.holds : NoCounterexample :=
  @NoCounterexample.of_estimates
    (@PolynomialGap.Sheets.holds)
    (@Orbit.SheetOrbits.holds)
    (@Places.PacketBound.holds)
    (@ArithmeticPlane.NoApproxData.holds)

theorem Conjecture.holds : Conjecture :=
  @Conjecture.of_noCounterexample
    (@OAI.NumberTheory.Transcendence.Exponential.LogAI.assembled.{0})
    (@NoCounterexample.holds)
```

也就是：先承认代数数对数的代数无关 `LogAI`，再排除一类特殊反例，然后由 `Reduction.lean` 把偏差满射升级为超越次数下界。

### 3.1 约化到特殊反例

`Counterexample.lean` 把「微分秩亏损」整理成带 \(2\pi i\) 的本原构型：坐标 \(z\) 有理无关，某个指数超越，生成域的超越次数等于元组长度减一（计入 \(\tau=2\pi i\) 之后），偏差映射单射，并带一条 Ax 型切向条件。

`Reduction.lean` 的 `Ax.disc_complex` 对有限有理无关元组证明偏差映射的值域是满的。论证对包含 \(\tau\) 的有限维有理空间按维数归纳：若某层不满，就得到 `Counterexample`，与 `NoCounterexample` 矛盾。随后

```lean
theorem Conjecture.of_noCounterexample :
    Exponential.LogAI.{0} → NoCounterexample → Conjecture
```

用 Kähler 微分的维数等于超越次数，从偏差满射推出 Schanuel 界。这对应译稿第 1 节「由微分无关推出 Schanuel」以及第 2 节开头并入 \(\theta=2\pi i\) 的步骤。

若所有指数都是代数数，`movable` 用 `LogAI` 直接得到代数无关，从而偏差已满。这对应译稿命题「代数终点情形的代数无关性」。

### 3.2 留数与切向 Ax 引理

`Schanuel/Ax/Residue.lean` 用 Laurent / Puiseux 展开计算对数微分的留数：恰当微分留数为零，对数微分的留数是阶。若某个乘性坐标非常数，就能在偏差模常数线性检验之后读出非零整向量。

`Schanuel/Ax/Tangents.lean` 处理切向情形：若某导子的偏差落在该导子的常数方向所张成的平面里，并且某个乘性坐标被移动，则该平面与全体导子的偏差像之和含有平移坐标上的非零整向量。对本原反例，极小性迫使偏差满射。这对应译稿第 2 节的留数论证与仿射群。

### 3.3 叶、间隙与 Kummer 轨道

`PolynomialGap/Sheets.lean` 给出尺度 \(k\) 上的一张叶：解析、靠近原点、坐标满足高度受控的多项式方程，并且次数与系数高度受 \(k^\xi\) 控制的非零多项式在叶上要么为零、要么模至少为 \(\exp(-k^{1-\xi})\)。这对应译稿第 4 节细叶上的间隙。

`Orbit/Kummer.lean` 在 2-幂水平上做 Kummer 开性，带多项式界；`Orbit/Sheet.lean` 把对数的仿射子群写成过零点的平面，并用间隙把比较向量放到该平面上。注释写明：对对数论证，返回估计不需要第二张更粗的逼近尺度。这对应译稿第 3 节的 Kummer 像与第 4 节分支像落在算术单值群中。

### 3.4 射流与矩的不相容

`JetBound/Profile.lean` 比较同一剖面的两种拉回：一种把矩限制到平面，另一种再在零处求值。证书给出第一拉回的上界、第二拉回的下界，以及每行次数和的严格间隙。

`Specialization/Contradiction.lean` 写明装配逻辑：`SystemExistence` 的正下界让 `JetBound.Certificates` 选出两个次数，使长度出现严格间隙；路径图的特殊化在每个样本上给出带此间隙的矩测量；算术填装界排除这一族，从而得到 `ArithmeticPlane.NoApproxData`。这对应译稿第 5–7 节：若群芽不含于像芽，平均消失阶会同时满足一个线性上界和一个随截断增大的下界。

`Proof.lean` 本身是一张很长的接口装配表：`PolynomialGap.Sheets`、`Orbit.SheetOrbits`、`Places.PacketBound`、`JetBound.Certificates`、`PathTransport`、`EllipticReturn`、`Calibration` 等先各自 `of_estimates`，再合成 `NoCounterexample.holds`。手稿中的固定直线检验、平均阶界、细/粗叶返回，在代码里分散在这些接口及其估计文件中，而不是逐节同名。

## 4. 对数无关与四指数

`Proofs/ExponentialAndLogarithmIndependence.lean` 把 `LogAI` 装配为：

`Kummer.Obstruction` → `LogAIScaled` → `LogAI`

同一文件还装配 `ExpOverLog`：非零代数 \(\beta\) 的 \(\exp\beta\) 在对数域上超越。`Exponential/Numerical/Independence.lean` 由此得到 \(\pi\) 属于对数域，以及 \(\pi\) 与素数对数的联合无关。`Numerical/Again.lean` 给出 \(e\notin\logField\)，以及 \(z\notin\logField\) 时 \(\exp z\) 超越。这些对应译稿第 1 节「代数数的对数与四指数」和「迭代指数与对数」中可形式化的数值部分；Cheng 等人关于迭代指数域与迭代对数域线性无交的完整表述，没有作为单独 Comparator 出现。

四指数的出口 `four_exponentials` 同时给出 \(\mathbb Q\)-线性无关形式与 \(\overline{\mathbb Q}\)-线性无关的对数形式，再推出 `two_pow_three_pow_transcendental`。

## 5. 验证入口

据 `lean/docs/382.md` 与各 `ComparatorChallenges/*.json`，与本篇直接相关的挑战是：

| 结果 | Comparator | 解答模块 |
|---|---|---|
| 复 Schanuel 猜想 | `Schanuel.lean` | `OAI.NumberTheory.Transcendence.Schanuel` |
| 指数微分的秩，以及用导子实现加性映射 | `SchanuelDiscrepancies.lean` | `OAI.NumberTheory.Transcendence.Schanuel.Discrepancy` |
| \(e\) 与 \(\pi\) 代数无关 | `AlgebraicIndependenceEPi.lean` | `OAI.NumberTheory.Transcendence.Exponential.EulerPi` |
| \(e^\beta\) 与 \(\pi\)，以及 \(e+\pi\) 与 \(e\pi\) | `AlgebraicIndependenceExpPi.lean` | 同上 |
| \(e^e\) 超越 | `TranscendentalExpExp.lean` | `OAI.NumberTheory.Transcendence.Exponential.Powers` |
| \(2^e\) 及 \(e^e\)、\(2^e\) 的非平凡整数幂乘积 | `ExponentialPowers.lean` | 同上 |
| 复四指数；无理 \(t\) 时 \(2^t\) 或 \(3^t\) 超越 | `FourExponentials.lean` | `OAI.NumberTheory.Transcendence.Exponential.FourExponentials` |
| 强四指数的对数形式 | `ComplexFourExponentials.lean` | 同上 |
| 复对数无关；\(\pi\) 与全体素数对数 | `ComplexLogarithms.lean` | `OAI.NumberTheory.Transcendence.MixedTate.NumericalPeriods` |

允许公理均为 `propext`、`Quot.sound`、`Classical.choice`。

同族但不属于本篇译文范围的挑战包括 `PadicSchanuel`、`PadicLogarithms`（含 Leopoldt 与 Gross–Kuz’min）、`HoffmanBasis`、`ZagierMZV`、`RiemannZetaValues`、`CurvePeriodApproximation`、`PiPolynomialApproximation`、`CurvePeriodSubspace`。

## 6. 手稿结论与形式化陈述的对照

| 译稿结论 | Lean 情况 |
|---|---|
| 定理：Schanuel 猜想 | Comparator 挑战；`Schanuel.schanuel` |
| 定理：微分无关 | Comparator 挑战；`Discrepancy.lean` |
| 推论：\(e,\pi\) 代数无关 | Comparator 挑战 |
| 推论：\(\pi\) 与素数实对数代数无关 | Comparator 挑战 |
| 推论：四指数及其强形式 | Comparator 挑战 |
| 推论：\(e,e^e\) 代数无关 | 由 `e` 与 \(e^e\) 的超越性相关出口覆盖一部分；联合无关可由 Schanuel 推出 |
| 推论：五常数 \(e,\pi,\log\pi,e^\pi,\pi^e\) | 未见单独出口或 Comparator |
| 推论：实指数域一阶理论可判定 | 官方说明写明 Comparator 不陈述；已读源码中无对应出口 |
| 迭代指数域与对数域的线性无交 | 有对数域上的超越性推论；完整线性无交未见 Comparator |

阅读代码时可以把 `Proof.lean` 的最后两行当作入口，再沿 `Reduction.lean`、`Discrepancy.lean`、`Ax/`、`PolynomialGap/`、`Orbit/`、`JetBound/`、`Specialization/` 回看与手稿第 2–7 节对应的接口。