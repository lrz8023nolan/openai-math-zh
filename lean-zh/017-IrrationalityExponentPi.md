# Lean 形式化导读：π 的无理性指数为 2（成果族 017）

- 译稿：[The irrationality exponent of π is 2](../preprints-zh/The-irrationality-exponent-of-pi-is-2-September-24-2026/paper-zh.pdf)（上游 `preprints/The-irrationality-exponent-of-pi-is-2-September-24-2026/`）
- Lean 源码（上游）：`lean/OAI/NumberTheory/PiExponent/`
- 官方说明：上游 `lean/docs/017.md`
- 规模（commit `0364b3e`）：**869 个 `.lean`、95,817 行（约 4.4 MB）**；8 个子目录 + 2 个根级文件；4,233 个 `theorem`/`lemma` 声明
- 本导读只读代码，不修改、不复制上游 `.lean` 文件

## 1. 结论与入口

`Main.lean` 在命名空间 `OAI.PiExponent` 下导出与 Comparator 对齐的主定理，并另外给出 Flint–Hills 级数的可和性：

```lean
theorem pi_eventual_lower_bound : PiEventualLowerBound :=
  piEventualLowerBound_of_globalInterpolation AdmissibleMatrixInterpolation.globalInterpolation

theorem pi_integer_eventual_lower_bound : IntegerEventualLowerBound Real.pi :=
  (eventualLowerBound_iff_integer Real.pi).mp pi_eventual_lower_bound

theorem pi_irrationalityExponent_eq_two : irrationalityExponent Real.pi = 2 :=
  pi_irrationalityExponent_eq_two_of_eventualLowerBound pi_eventual_lower_bound

theorem main :
  (∀ ν : ℝ, 2 < ν → ∃ Q : ℤ, 2 ≤ Q ∧
    ∀ p q : ℤ, Q ≤ q →
      (q : ℝ) ^ (-ν) ≤ |Real.pi - (p : ℝ) / (q : ℝ)|) ∧
  sSup {ν : ℝ | 0 < ν ∧
    Set.Infinite {r : ℚ | 2 ≤ r.den ∧
      0 < |Real.pi - (r : ℝ)| ∧
      |Real.pi - (r : ℝ)| < (r.den : ℝ) ^ (-ν)}} = 2

theorem flint_hills_summable :
    Summable (fun n : ℕ =>
      1 / (((n + 1 : ℕ) : ℝ) ^ 3 * Real.sin (n + 1 : ℕ) ^ 2))
```

`Statement.lean` 给出无理性指数的定义：好逼近集 `GoodRationalApproximations`、指数集 `ApproximationExponents`，以及它们的上确界 `irrationalityExponent`。`EventualLowerBound` 用自然数分母陈述最终下界；`IntegerEventualLowerBound` 改用整数分母，以便与 Comparator 陈述一致。

`main` 的第一合取是整数形式的最终下界，第二合取是 \(\mu(\pi)=2\) 的上确界刻画。证明链为：

1. `AdmissibleMatrixInterpolation.globalInterpolation` 给出整体插值满射；
2. `piEventualLowerBound_of_globalInterpolation` 把它与解析聚合界 `LiteralAnalytic.analyticAggregate` 合在一起，得到 `PiEventualLowerBound`；
3. `eventualLowerBound_iff_integer` 换成整数分母；
4. `pi_irrationalityExponent_eq_two_of_eventualLowerBound` 用鸽巢原理给出 \(\mu(\pi)\ge 2\)，再用最终下界给出 \(\mu(\pi)\le 2\)。

## 2. Comparator 范围与 Flint–Hills

官方说明 `lean/docs/017.md` 写明：所选陈述只覆盖 \(\mu(\pi)=2\) 本身，手稿中的 Flint–Hills 收敛推论不在该所选陈述内。Comparator 文件 `lean/ComparatorChallenges/PiExponent.lean` 与配置 `PiExponent.json` 也只挑战 `OAI.PiExponent.main`。

源码目录里另外实现了 Flint–Hills：

- `Analysis/FlintConsequence.lean`：由 `PiEventualLowerBound` 推出到最近整数距离的一致下界，再推出经典级数可和；
- `Analysis/DyadicSpacing.lean`、`FlintHills.lean`、`FlintSine.lean`：二进间距与正弦下界；
- `Main.lean` 的 `flint_hills_summable` 调用上述结果。

因此：Comparator 验收对象是 \(\mu(\pi)=2\)；同一开发目录中已经形式化了经典 Flint–Hills 级数的收敛。手稿第 5 节的双参数推广级数不在 `Main.lean` 的出口定理中。

## 3. 目录与主要模块

| 目录 | 文件 / 行数 | 内容（按目录名与入口文件） |
|---|---:|---|
| `Geometry` | 181 / 19,957 | 加权射影紧化、曲线次数、接触、曲线不等式（`CurveInequality.lean`） |
| `LocalAlgebra` | 172 / 16,427 | 局部长度、加权 Bézout、完全交与重数 |
| `Approximation` | 133 / 15,257 | 参数选择、插值矩阵、算术下界、行列式矛盾、指数装配 |
| `Cohomology` | 99 / 14,821 | Čech 上同调、Euler 特征、Serre 消灭 |
| `Ampleness` | 119 / 11,028 | 通常爆发、Rees 代数、nef-plus-ample、jet 满射 |
| `Jets` | 63 / 6,945 | 形式 jet、法基、横向重数、对数 jet 理想 |
| `Polynomials` | 68 / 6,698 | 加权单纯形计数、齐次化、单项式格点 |
| `Analysis` | 32 / 3,752 | 行平移、碰撞估计、解析上界、Flint–Hills |
| 根级 | 2 / 63 | `Statement.lean`、`Main.lean` |

与手稿章节的对应大致是：

- 第 2 节（分离权重插值）→ `Jets`、`Geometry`、`LocalAlgebra`、`Ampleness`、`Cohomology`、`Polynomials`
- 第 3 节（行列式估计）→ `Approximation` 的矩阵/算术文件，以及 `Analysis` 的平移与碰撞文件
- 第 4 节（参数与主定理）→ `Approximation/Parameters.lean`、`AdmissibleParameters.lean`、`DeterminantContradiction.lean`、`Exponent.lean`
- 第 5 节（Flint–Hills）→ `Analysis/Flint*.lean`、`DyadicSpacing.lean`

## 4. 证明链上的关键接口

整体插值陈述在 `Approximation/DeterminantContradiction.lean`：

```lean
def GlobalInterpolationStatement : Prop :=
  ∀ nu : ℝ, 2 < nu → ∀ d : FixedData nu,
    ∀ L : ℝ, ∃ H : ℝ, L ≤ H ∧ Function.Surjective (actualMatrix d H).mulVecLin
```

`AdmissibleMatrixGeometry.globalInterpolation` 把它化归为爆发上 jet 限制的最终满射；后者由 `Jets/AdmissibleJetSurjectivity.lean` 调用 `Ampleness` 中的 `blowupBundle_ample` 与 Rees/Serre 机制给出。

行列式矛盾的装配在 `DeterminantContradiction.piEventualLowerBound_of_interpolation_and_analytic_aggregate`：若存在任意大分母的例外逼近，则可选出固定数据 `d`，再对充分大的 \(H\) 取出满行子式。算术下界与解析上界不能同时成立，从而排除该例外逼近。

解析一侧的接口是

```lean
def AnalyticAggregateStatement : Prop :=
  ∀ nu : ℝ, 2 < nu → ∀ d : FixedData nu,
    ∃ error : ℝ → ℝ, Tendsto error atTop (𝓝 0) ∧
      ∀ᶠ H : ℝ in atTop, ∀ selection : Row d H → Column d H,
        (actualMinor d H selection).det ≠ 0 →
        Real.log ‖(actualMinor d H selection).det‖ / ((actualRowCount d H : ℝ) * H) ≤
          d.analyticError + error H +
            max (-collisionRate d H)
              (-nu * ((d.base.A : ℝ) * (1 - d.base.eta) - actualMean d H))
```

实现见 `Analysis/AnalyticAggregate.lean`。它对应手稿中“许多小横向指标则碰撞节省，否则大指标提供逼近误差因子”的两分法。

## 5. 验证入口

据 `lean/docs/017.md`，Comparator 目标为：

| 结果 | Comparator 文件（上游 `lean/ComparatorChallenges/`） |
|---|---|
| \(\pi\) 的无理性指数等于 2 | `PiExponent.lean` |

`PiExponent.json` 指定解答模块为 `OAI.NumberTheory.PiExponent.Main`，定理名为 `OAI.PiExponent.main`，允许公理为 `propext`、`Quot.sound`、`Classical.choice`。
