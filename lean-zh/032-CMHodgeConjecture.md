# Lean 形式化导读：CM 阿贝尔簇的有理 Hodge 猜想（成果族 032）

- 译稿：[The rational Hodge conjecture for CM abelian varieties](../preprints-zh/The-rational-Hodge-conjecture-for-CM-abelian-varieties-October-6-2026/paper-zh.pdf)（上游 `preprints/The-rational-Hodge-conjecture-for-CM-abelian-varieties-October-6-2026/`）
- Lean 源码（上游）：
  - `lean/OAI/AlgebraicGeometry/HodgeConjecture/`：**2,205 个 `.lean`、190,257 行（约 12.0 MB）**；6 个子目录 + 59 个根级文件；8,006 个 `theorem`/`lemma` 声明
  - `lean/OAI/AlgebraicGeometry/ComplexMultiplication/`：**599 个 `.lean`、61,106 行（约 3.7 MB）**；6 个子目录 + 大量根级文件；2,633 个 `theorem`/`lemma` 声明
  - 两组共 **2,804 文件 / 251,363 行**
- 官方说明：上游 `lean/docs/032.md`
- 统计基于上游 commit `0364b3e`
- 本导读只读代码，不修改、不复制上游 `.lean` 文件

## 1. 结论与入口

Comparator 挑战的是：复 CM 阿贝尔簇上每个有理 Hodge 类都是代数子簇闭链类的有理线性组合。挑战陈述在 `ComparatorChallenges/HodgeConjectureCMAbelianVarieties/Challenge.lean`：

```lean
theorem hodge_conjecture_for_cm_abelian_varieties
    (X : Over (Spec ↧ℂ)) [IsIntegral X.left] [Smooth X.hom]
    [_root_.OAI.AlgebraicGeometry.Foundations.ProjectiveSpaceIs.IsProjective X.hom] [GrpObj X]
    (hCM : _root_.OAI.AlgebraicGeometry.ComplexMultiplication.Definitions.HasComplexMultiplication X) (p : ℕ) :
    Hdg^p(X; ℚ) ≤ _root_.OAI.AlgebraicGeometry.ComplexPoint.Basic.ComplexSchemePoint.algebraicCycleClassSpan X p
```

复乘假设写在几何有理 \(H^1\) 上：它是若干 CM 数域上秩一直线的有限直和，并且对角作用在有理到 de Rham 比较下保持全纯 Hodge 滤过。各直和项的域可以不同。定义见挑战目录中的 `CM.lean`，命名空间为 `OAI.AlgebraicGeometry.ComplexMultiplication.Definitions`。

解答入口是 `Solution.lean`，它把同一陈述转交给

```lean
OAI.AlgebraicGeometry.HodgeConjecture.MainSolution.hodge_conjecture_for_cm_abelian_varieties
```

`MainSubmission.lean` 只导入 `MainSolution`，并说明依赖图中旧的 `Monomorphisms` 模块与钉住的 `CommSq` 模块导出同名实例；先加载旧模块以保留钉住实现。该文件本身不引入新的声明或假设。

`MainSolution.lean` 的证明分三步：

1. `ComplexMultiplication.Reference.GeometricAlgebraicity.originalHodgeClass_nativeThomAlgebraic`：把挑战中的 Hodge 类送到原生几何闭链；
2. `ComplexMultiplication.Reference.IntrinsicCycleSpan.originalNativeCycle_mem_span`：把该原生闭链放进挑战所用的闭链类张成；
3. 用 `EvenHodgeClasses.originalEvenBettiBridge` 把偶次 Betti 实现与挑战上同调对齐。

官方说明写明：形式化覆盖任意维数与余维数下、CM 阿贝尔簇上有理 Hodge 类的代数性。手稿第 8 节关于有限域 Tate 猜想、任意特征 Hodge 标准猜想，以及广义 Hodge 猜想的推论，不在该所选陈述内。Comparator 的 Hodge 猜想陈述沿用 [HodgeConjecture](https://github.com/Paul-Lez/HodgeConjecture) 的 Lean 表述。

## 2. 与手稿对应的目录

`HodgeConjecture/` 的子目录与手稿章节大致对应：

| 目录 | 文件 / 行数 | 内容（按目录名与入口文件） |
|---|---:|---|
| 根级 | 59 / 7,128 | 主定理装配、曲面构造、四因子开关、对应与闭链系数 |
| `CMReduction` | 59 / 4,755 | 四因子开关代数性推出 CM Hodge 断言（手稿第 2、7 节） |
| `CMVariety` | 62 / 6,287 | CM 阿贝尔簇、Riemann 实现、一次映射代数性、开关接口 |
| `DegreeTwo` | 301 / 27,821 | 除子与二次闭链、Lefschetz (1,1)、权一映射代数性 |
| `ThetaCycle` | 325 / 32,480 | theta 形式、球商上的周期与曲面配对（手稿第 3、4 节） |
| `CMExtraction` | 557 / 44,735 | 模空间、Satake 参数、从斜率到 Hodge 型（手稿第 5、6 节） |
| `HeckeCycles` | 842 / 67,051 | 代数 Hecke 作用、通常邻点、Frobenius 多项式（手稿第 5 节） |

`ComplexMultiplication/` 提供挑战所用的 CM 定义、\(H^1\) 分解、标量下降，以及把原生几何闭链送回挑战张成的比较层。其中 `Reference/`（105 文件 / 9,888 行）与 `HodgeComparison/`（262 文件 / 27,960 行）是 `MainSolution` 的直接依赖。

证明还导入 `HodgeConjecture` 与 `ComplexMultiplication` 以外的模块，例如 `OAI.AlgebraicGeometry.AbelianScheme.TateComparison`、`OAI.RepresentationTheory.Theta`、`OAI.AlgebraicGeometry.CycleClass`。上表只统计两处主目录。

## 3. 证明链上的关键接口

几何代数性的核心化归在 `CMReduction/Core.lean`：

```lean
theorem cm_hodge : ComplexMultiplication.CMCore.CM.cmHodgeClaim := by
  exact FourFactorSwitches.CM.Construction.four_factor_switches_imply_cm ...
```

`cmHodgeClaim` 在 `ComplexMultiplication/CMCore.lean` 中写成：对每个具有 \(H^1\) 复乘的 CM 阿贝尔簇、每个允许余维数，几何代数类与有理 Hodge 类相等。

`CMReduction/Established.lean` 把该化归所需的输入全部换成已证定理，其中包括：

- `scalarTrace`：标量迹下降
- `connectivity`：由成对开关得到连通性
- `fullness` / `lefschetz`：权一映射代数性与 Lefschetz (1,1)
- `switches`：四因子开关代数性，来自 `CycleCoefficientsP.p54_input`

四因子开关本身由曲面构造给出。`SurfaceConstructionCycle.algebraic_cycle_realizing_switch` 调用 `SurfaceConstructionNe.algebraic_cycle_realizing_switch`，后者在平衡符号条件下，于四个 CM 实现的乘积上给出实现开关张量的代数闭链。这对应手稿定理 2.5 与第 7 节的装配。

Hecke 与 theta 一侧，`HeckeCycles/Established.lean` 给出两个已构造输入：

```lean
theorem spherical_hecke : TateComparison.CM.TateComparisonInput :=
  AbelianScheme.TateComparison.Action.spherical_hecke_algebra_action_constructed

theorem theta_covariance : Geometric.Theta.CM.GeometricThetaInput :=
  RepresentationTheory.Theta.Geometric.Theorem.active_hecke_action_and_finite_weil_covariance_constructed
```

`CMExtraction/` 再把这些输入接到径向 Satake 计算、通常约化上的 Frobenius 多项式，以及 Hecke 投影子所保持的 Hodge 滤过。`GeometricConclusion.lean` 把充分可除水平上的几何 CM 提取写成一个完整结论命题。

`GeometricAlgebraicity.lean` 把挑战对象桥接到上述原生 CM 定理：若某个有理 Hodge 类不是几何代数的，则 `CMReduction.Core.cm_hodge` 给出的等式与该假设矛盾。随后 `MainSolution` 再把原生闭链送进挑战的 `algebraicCycleClassSpan`。

## 4. Comparator 范围

据 `lean/docs/032.md` 与 `HodgeConjectureCMAbelianVarieties/main.json`：

| 结果 | Comparator 文件 |
|---|---|
| CM 阿贝尔簇上的有理 Hodge 类是代数的 | `HodgeConjectureCMAbelianVarieties/Challenge.lean` |

配置指定解答模块 `ComparatorChallenges.HodgeConjectureCMAbelianVarieties.Solution`，定理名 `HodgeCM.hodge_conjecture_for_cm_abelian_varieties`，允许公理为 `propext`、`Quot.sound`、`Classical.choice`。挑战目录本身约 260 个 `.lean` 文件，用于复述 Hodge 猜想的既有 Lean 陈述；主证明在 `OAI.AlgebraicGeometry` 下。
