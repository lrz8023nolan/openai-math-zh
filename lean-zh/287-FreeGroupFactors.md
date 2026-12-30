# Lean 形式化导读：自由群因子的同构（成果族 287）

- 译稿：[An isomorphism of the free group factors](../preprints-zh/An-isomorphism-of-the-free-group-factors-September-23-2026/paper-zh.pdf)（上游 `preprints/An-isomorphism-of-the-free-group-factors-September-23-2026/`）
- Lean 源码（上游）：
  - `lean/OAI/Analysis/FreeGroupFactor/`：**27 个 `.lean`、9,218 行**
  - `lean/OAI/Analysis/InterpolatedFactors/`：**50 个 `.lean`、17,586 行**
  - 两组共 **77 个文件 / 26,804 行（约 1.3 MB）**；约 1,737 个 `theorem`/`lemma` 声明
- 官方说明：上游 `lean/docs/287.md`
- 统计基于上游 commit `0364b3e`
- 本导读只读代码，不修改、不复制上游 `.lean` 文件

## 1. 结论与入口

Comparator 挑战的是全部插值自由群因子彼此同构，而不是手稿标题中单独写出的 \(L(\mathbb F_2)\cong L(\mathbb F_3)\)。解答模块为 `OAI.Analysis.InterpolatedFactors.Interpolation`，主定理：

```lean
theorem allInterpolatedIsomorphic (r s : ℝ≥0∞) (hr : 1<r) (hs : 1<s) :
    Nonempty (NormalTracialEquiv (interpolatedTrace r) (interpolatedTrace s)
      (interpolatedTopology r) (interpolatedTopology s)) :=
  Model.allIsomorphic _ _ (parameterModel_valid r hr) (parameterModel_valid s hs)
```

`NormalTracialEquiv` 要求：复 `*`-代数同构、保迹，并且正逆映射都对超弱拓扑连续。参数 \(r=\infty\) 对应 `Model.infinity`，即 `FreeGroup ℕ` 的群冯·诺依曼代数。

同一文件还给出放大与基本群：

```lean
theorem allInterpolatedAmplifications ...
theorem allInterpolatedFundamentalGroups (r : ℝ≥0∞) (hr : 1<r) :
    fundamentalGroup r=Set.Ioi (0:ℝ)
```

官方说明写明：所选陈述是插值因子的正规保迹同构；手稿中的基本群结论是进一步推论，不是单独的 Comparator 陈述。源码里基本群等式已经写出。手稿第 7 节的自由熵维数在这两组 Lean 文件中没有对应出口定理。

## 2. 有限秩比较

有限秩构造在 `FreeGroupFactor/`。`FiniteRank.lean` 给出：

```lean
theorem rankTwo : HasNormalTracialIso (FreeGroupRank 2) (FreeGroupRank 3) :=
  rank_step_ge_two 2 le_rfl

theorem rankStep (n : ℕ) (hn : 3 ≤ n) :
    HasNormalTracialIso (FreeGroupRank n) (FreeGroupRank (n + 1)) := rank_step n hn
```

手稿定理 1.1 只对 \(n\geq 3\) 陈述相邻秩同构，再用放大得到 \(L(\mathbb F_2)\cong L(\mathbb F_3)\)。Lean 把 \(n=2\) 的相邻步也直接做成 `rankTwo`。`Main.lean` 另外给出

```lean
theorem rankThreeInfinite : HasNormalTracialIso (FreeGroupRank 3) (FreeGroup ℕ)
```

`InterpolatedFactors/NormalTransport.lean` 中的 `finiteRank_to_two` 对 \(n\geq 2\) 归纳：\(n=2\) 用 `rankTwo`，其后用 `rankStep`，把每个有限秩送到秩二。

## 3. 与手稿章节的对应

| 手稿 | Lean 位置 | 内容 |
|---|---|---|
| 第 2 节 迹预备与自由和 | `FreeSum.lean`、`Operators.lean`、`Model.lean` | 自由和范数、群代数模型 |
| 第 3 节 保迹多项式流 | `PolynomialFlow.lean`、`GlobalODE.lean`、`MomentFlow.lean`、`TraceCocycle.lean`、`NormalExtension.lean` | 形式导子、整体 ODE、矩不变、正规延拓 |
| 第 4 节 小上闭链 | `Cocycles.lean`、`SmallCocycle.lean`、`RadialCoefficients.lean`、`RankTwoWords.lean`、`RankTwoCounting.lean`、`RankTwoCoefficients.lean` | 前缀字、Catalan 矩、截断求逆 |
| 第 5 节 扰动与生成极限 | `LocalAutomorphism.lean`、`Generation.lean`、`FiniteRank.lean`、`InfiniteGeneration.lean` | 一步扰动、极限生成、相邻秩同构 |
| 第 6 节 放大与插值 | `InterpolatedFactors/` 的 `Stabilization.lean`、`Scaling.lean`、`Positive.lean`、`Interpolation.lean` | 角、放大公式、全部参数同构与基本群 |
| 第 7 节 自由熵维数 | 无对应出口 | 官方所选陈述不含此项 |

`InterpolatedFactors/` 还包含 Fock 空间、高斯代数、角与稳定化等基础设施，供插值参数与放大使用。

## 4. 装配顺序

1. `FreeGroupFactor` 构造相邻秩（含秩二到秩三）以及秩三到无穷秩的正规保迹同构。
2. `finiteRank_to_two` 把任意有限秩送到秩二。
3. `Model.toRankTwo` 把整数模型、连续插值模型与无穷模型都送到秩二。
4. `Model.allIsomorphic` 再复合，得到任意两个合法模型同构。
5. `allInterpolatedIsomorphic` 把 \(\mathbb R_{\geq 0}\cup\{\infty\}\) 中大于 1 的参数送进上述模型。

放大一侧，`rankTwo_allPositiveScaling` 把无穷秩的小压缩结果经 `rankTwo.trans rankThreeInfinite` 运回秩二，再对一般参数使用。

## 5. 验证入口

据 `lean/docs/287.md` 与 `InterpolatedFactors.json`：

| 结果 | Comparator 文件 |
|---|---|
| 全部插值自由群因子同构 | `InterpolatedFactors.lean` |

配置指定解答模块 `OAI.Analysis.InterpolatedFactors.Interpolation`，定理名 `OAI.FreeGroupFactorMain.Interpolation.allInterpolatedIsomorphic`，允许公理为 `propext`、`Quot.sound`、`Classical.choice`。
