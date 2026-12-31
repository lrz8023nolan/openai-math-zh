# Lean 形式化导读：平面曲线的 Nagata 猜想（成果族 039）

- 译稿：[平面曲线的 Nagata 猜想](../preprints-zh/Nagatas-Conjecture-for-Plane-Curves-September-23-2026/paper-zh.pdf)（上游 `preprints/Nagatas-Conjecture-for-Plane-Curves-September-23-2026/`）
- Lean 源码（上游）：
  - `lean/OAI/AlgebraicGeometry/PlaneCurves/`：**117 个 `.lean`、36,997 行（约 1.57 MB）**；1,841 个 `theorem`/`lemma` 声明，1,662 段 docstring
  - 同族另一目录 `lean/OAI/AlgebraicGeometry/Seshadri/`：**421 个 `.lean`、56,568 行（约 2.43 MB）**；2,003 个 `theorem`/`lemma` 声明
- 官方说明：上游 `lean/docs/039.md`（同时覆盖同族另一篇 *Maximal Seshadri constants on arbitrary polarized surfaces*）
- 统计基于上游 commit `0364b3e`
- 本导读只读代码，不修改、不复制上游 `.lean` 文件

039 的 Lean 覆盖两篇手稿。本次只译了平面曲线 Nagata 猜想。任意极化曲面上的最终极大 Seshadri 常数对应另一篇未译手稿，下文只说明它与本篇推论的关系。

## 1. 结论与入口

Comparator 挑战三件事，都在 `ComparatorChallenges/Nagata.lean`：

1. 齐次有效闭链可以写成正次数齐次方程；
2. 有效曲线形式的 Nagata 严格不等式；
3. 齐次坐标形式的同一不等式。

解答入口是 `OAI/AlgebraicGeometry/PlaneCurves/Nagata.lean`。有效曲线形式为：

```lean
theorem nagata_conjecture :
    ∀ r : ℕ, 10 ≤ r →
      ∃ E : ℕ → Set (OrderedDistinctPoints r),
        (∀ n, IsConfigurationZariskiClosed (E n) ∧ E n ≠ Set.univ) ∧
        (∃ p : OrderedDistinctPoints r, ∀ n, p ∉ E n) ∧
        ∀ p : OrderedDistinctPoints r, (∀ n, p ∉ E n) →
          ∀ C : Workers.W10.EffectivePlaneCurve, ∀ m : Fin r → ℕ,
            (∀ i, m i ≤ W15.curveOrdinaryMultiplicity C (p.val i)) →
            (∑ i, (m i : ℝ)) <
              (Workers.W10.curveDegree C : ℝ) * Real.sqrt (r : ℝ)
```

坐标形式 `nagata_conjecture_coordinates` 即 `FullNagata`：对每个 \(r\ge10\)，存在可数个真 Zariski 闭例外集，其外每个非零齐次多项式只要在各点重数至少为 \(m_i\)，就满足 \(\sum m_i < d\sqrt r\)。例外集在所有次数与重数向量之前一次选定，与译稿定理 1.1 的同时量词一致。

`Nagata.lean` 还证明坐标陈述与有效曲线陈述等价：`fullNagata_iff_effectiveCurves`、`fullNagataCurves_iff_ordinary`。`FullTarget.lean` 再给出数值通常重数形式 `FullNagataOrdinary` 与标量类形式 `FullNagataClassOrdinary`。可约曲线、重复分量与不相等重数都保留。

挑战文件里的 `exists_positive_degree_equation_of_homogeneous_cycle` 把齐次素理想的非零有限闭链实现为正次数齐次方程，对应官方说明中“从齐次有效闭链过渡到方程”。

## 2. 与手稿对应的证明链

最终装配在 `Nagata.lean` 的 `W13.nagata_full`：

```lean
theorem nagata_full : Nagata.FullNagata := by
  apply fullNagata_of_genuine_source_construction
  ...
  exact CoefficientSpaces.source_fixed_scaled_construction ...
```

`FullTarget.lean` 把目标约化为：平方情形，以及非平方时开区间 \(3<d/m<\sqrt r\) 内普遍等重数系的排除。

| 手稿位置 | Lean 文件 | 作用 |
|---|---|---|
| 引理：约化到普遍系 | `UniversalReduction.lean`、`ArithmeticReduction.lean`、`Avoidance.lean`、`PolynomialAvoidance.lean`、`Incidence.lean` | 关联轨迹闭、可数避开、循环置换乘积把违反变成等重数普遍系 |
| 命题：必要的法多项式 | `NormalPolynomials.lean`、`NormalSpecialization.lean`、`NormalCharts.lean`、`DividedFamilies.lean` | 把平面形式特殊化到光滑曲线的法丛 |
| 命题：平方 \(r\) 的严格不等式 | `SquareReduction.lean`、`SquareNormal.lean`、`SquareLinear.lean`、`Line*.lean` | \(r=k^2\)、\(k\ge4\) 时排除 \(d\le km\) |
| 引理：排除次数至多为 \(3m\) | `CubicEquations.lean`、`LowDegree.lean`、`Cubic*.lean` | 三次曲线上九个零位移；出口为 `cubic_low_degree` |
| 第 3 节：theta 与三次嵌入 | `Theta*.lean`、`MarkedCubic.lean`、`MarkedPoints.lean`、`Torus*.lean` | 乘性 theta、剩余类基、标记点 |
| 引理：其余点碰撞 | `Collision.lean`、`GeometricCollision.lean`、`CollisionBounds.lean` | 固定曲线上碰撞给出射流核 |
| 命题：极限矩阵 | `MatrixLimits.lean`、`ThetaLimits.lean`、`MixedDerivatives.lean` | \(\tau\to0^+\) 时矩阵趋于 \((K^\ell j^b)\) |
| 第 5 节：指数集插值 | `Interpolation.lean`、`Enclosure.lean`、`Rows.lean`、`ExponentSets.lean` | 水平行插值、包围多边形、整数行计数 |
| 最终矛盾 | `ScaledMatrices.lean`、`CoefficientSpaces.lean` | 公共倍乘后满秩，与核矛盾 |

`UniversalReduction.lean` 的注释写明：置换乘积约化对应手稿引理 `lem:universal`（译稿第 2 节）。`Enclosure.lean` 写明对应文件 `04-interpolation` 中的引理 `lem:exponent-enclosure`（译稿第 5 节）。平方情形的严格界在 `SquareReduction.square_universalSupport_degree_gt`：若普遍支撑成立且 \(k\ge4\)，则 \(km<d\)。低次数界在 `CubicEquations.cubic_low_degree`：\(r\ge10\) 且普遍支撑成立时，\(3m<d\)。

非平方分支的几何矛盾在 `fullNagata_of_genuine_source_construction`：对每个固定 \(\tau\) 与靠近零的位置，源截面空间给出在碰撞点重数至少为放缩后 \(m\) 的非零截面；随后矩阵极限与插值给出单射，矛盾。

## 3. 目录分工

`PlaneCurves/` 是扁平的 117 个文件，没有子目录。按文件名前缀大致对应：

- 基础：`AffineMultiplicity`、`ProjectiveMultiplicity`、`Forms`、`EffectiveCurves`、`IdealCycles`、`Configuration`
- 约化与避开：`Universal*`、`ArithmeticReduction`、`Avoidance`、`PolynomialAvoidance`、`Incidence`
- 法丛与低次数：`Normal*`、`Square*`、`Line*`、`LowDegree`、`Cubic*`
- 椭圆与 theta：`Theta*`、`Torus*`、`Marked*`、`LaurentCoefficients`、`Multiplier*`
- 碰撞与极限：`Collision*`、`MatrixLimits`、`MixedDerivatives`、`JetGerms`
- 插值：`Interpolation`、`Enclosure`、`Rows`、`RowData`、`Exponent*`

`Seshadri/` 有 15 个子目录，另有根级 `Definitions.lean`、`Model.lean`、`Main.lean`。较大的子目录是 `Cohomology`（69 / 7,664）、`Sheaves`（51 / 6,496）、`Blowup`（34 / 6,125）、`Geometry`（49 / 4,958）。解答入口是 `Main.lean`。

## 4. 验证入口

| 结果 | Comparator | 解答模块 |
|---|---|---|
| Nagata 猜想（有效曲线、坐标形式，以及闭链到方程） | `Nagata.lean` | `OAI.AlgebraicGeometry.PlaneCurves.Nagata` |
| 最终极大 Seshadri 常数 | `MaximalSeshadriConstants.lean` | `OAI.AlgebraicGeometry.Seshadri.Main` |

`Nagata.json` 的定理名为：

- `OAI.Nagata.Workers.W30.exists_positive_degree_equation_of_homogeneous_cycle`
- `OAI.Nagata.nagata_conjecture`
- `OAI.Nagata.nagata_conjecture_coordinates`

`MaximalSeshadriConstants.json` 挑战 `OAI.MaximalSeshadri.Geometry.maximalSeshadriConstants`：对每个光滑整复射影曲面与 ample 线丛，存在阈值 \(r_0\)，使 \(r\ge r_0\) 时在可数个真闭例外集之外，多点 Seshadri 常数等于 \(\sqrt{L^2/r}\)，且爆发上定义该常数的边界类是 nef。阈值不显式，也不对所有曲面一致。这是同族另一篇手稿的主结论。

允许公理均为 `propext`、`Quot.sound`、`Classical.choice`。

## 5. 手稿结论与形式化陈述的对照

| 译稿结论 | Lean 情况 |
|---|---|
| 定理：\(r\ge10\) 非常一般点上的严格 Nagata 不等式 | Comparator 挑战；有效曲线与坐标两种形式 |
| 可约、非约化、不相等重数 | 形式化包含 |
| 从有效闭链到齐次方程 | Comparator 挑战 |
| 推论：推广到特征零不可数代数闭域 | Comparator 陈述在 \(\mathbb C\) 上。`PolynomialAvoidance.lean` 在不可数整环上做可数多项式避开，供例外集补集非空使用；`PlaneCurves/` 中未见单独导出该域推广定理 |
| 推论：平面多点 Seshadri 常数等于 \(1/\sqrt r\)，以及 \(\sqrt r\,H-\sum E_i\) 严格 nef | `PlaneCurves/` 中未见 Seshadri 常数或 nef 的单独出口。任意光滑极化曲面上的最终极大常数由 `Seshadri` 的 Comparator 覆盖 |

阅读代码时，可以从 `Nagata.lean` 的 `nagata_conjecture` 进入，再沿 `FullTarget.lean`、`UniversalReduction.lean`、`SquareReduction.lean`、`Collision.lean`、`Interpolation.lean` 回看与手稿第 2–5 节对应的模块。
