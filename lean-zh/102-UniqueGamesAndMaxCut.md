# Lean 形式化导读：唯一游戏定理与最优 Max-Cut 难度（成果族 102）

- 译稿：
  - [The Unique Games Theorem](../preprints-zh/The-Unique-Games-Theorem-September-23-2026/paper-zh.pdf)（上游 `preprints/The-Unique-Games-Theorem-September-23-2026/`）
  - [A Direct Proof of Optimal Max-Cut Hardness](../preprints-zh/A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026/paper-zh.pdf)（上游 `preprints/A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026/`）
- Lean 源码（上游）：
  - `lean/OAI/Computability/UniqueGames/`：**478 个 `.lean`、187,260 行**
  - `lean/OAI/Computability/MaxCut/`：**372 个 `.lean`、187,135 行**
  - 两套合计 850 个文件 / 374,395 行（commit `0a7d702`）
- 官方说明：`lean/docs/102.md`。该族的 Lean 范围还包括同一批手稿中的 Vertex Cover、Min-UnCut 与有向反馈点集三条结论；本仓库目前只翻译了上列两篇。

## 1. 主定理与入口

### 唯一游戏定理

`UniqueGames/Theorem.lean` 导出：

```lean
theorem theorem11 (ε δ : ℝ)
    (hε : 0 < ε) (hεhalf : ε < 1 / 2)
    (hδ : 0 < δ) (hδhalf : δ < 1 / 2) :
    Nonempty (Explicit.MachineOutputContract.BinaryGapReduction ε δ)
```

`BinaryGapReduction ε δ`（同一文件名空间下的 `Model.lean`）给出：存在确定的、多项式时间的图灵机，把二进制 3SAT 输入归约为非空、无权、简单二分图上的平移唯一游戏实例，字母表固定为 $\mathbb F_2^s$（大小只依赖误差），可满足输入的值至少为 $1-\varepsilon$，不可满足输入的值至多为 $\delta$。证明项：

```lean
Theorem.exists_binaryGapReduction ε δ hε hεhalf hδ hδhalf
```

其内部依赖 `ParameterSelection.exists_outerParameters`、`Decoder.MatrixGap.exists_parameters` 与 `FromMatrixGap.reduction`（见 `Theorem.lean` 顶部导入）。

### 最优 Max-Cut 难度

`MaxCut/Main.lean` 导出：

```lean
theorem main : MainStatement
```

其中 `MainStatement` 定义在 `MaxCut/Model.lean`：

```lean
def MainStatement : Prop :=
  ∀ α : ℝ, alphaGW < α → α ≤ 1 → Nonempty (GapReduction α)
```

`GapReduction α` 要求存在一个有限字母表上的多项式时间图灵机 `construct`，将输入映射为带正整数尺度的简单无权图，使得可满足输入有 $\mathrm{maxCut}/\mathrm{scale} \ge \mathrm{yesBound}$、不可满足输入有 $\mathrm{maxCut}/\mathrm{scale} \le \mathrm{noBound}$，且 `noBound < α * yesBound`。即对任意严格大于 Goemans–Williamson 常数 $\alpha_{\mathrm{GW}}$ 的 $\alpha\le1$，不存在多项式时间 $\alpha$-近似（除非 $\mathrm P=\mathrm{NP}$）。证明中调用 `Game.exists_grid_gap_parameters`、`MaxCutGames.theorem11` 与 `exists_encoded_gridComputer` 等。

## 2. 目录与主要模块

### `UniqueGames/`（478 文件 / 187,260 行）

| 目录/文件 | 规模 | 内容 |
|---|---:|---|
| `Machines` | 144 / 55,829 | 计算模型、图灵机与多项式时间/空间核算 |
| `PCP` | 104 / 40,616 | PCP 与长码检验构造 |
| `Inverse` | 39 / 18,718 | 逆定理/解码相关 |
| `Reduction` | 48 / 16,811 | 从 3SAT 到唯一游戏的归约 |
| `Analysis` | 26 / 13,921 | 分析估计 |
| `Decoding` | 35 / 11,966 | 解码器 |
| `Games` | 19 / 7,901 | 唯一游戏定义与基本性质 |
| `Soundness` | 13 / 5,334 | 可靠性证明 |
| `Gadgets` | 10 / 4,970 | 小工具 |
| `Quadratic` | 18 / 4,164 | 二次型相关构造 |
| `Foundations` | 11 / 3,641 | 基础定义 |
| `Repetition` | 8 / 3,118 | 重复/放大 |
| 顶层 3 个文件 | 271 | `Model.lean`、`Main.lean`、`Theorem.lean`（入口） |

### `MaxCut/`（372 文件 / 187,135 行）

| 目录/文件 | 规模 | 内容 |
|---|---:|---|
| `Machines` | 103 / 64,084 | 图灵机、表格程序与运行时间上界 |
| `Games` | 117 / 63,432 | 网格游戏、最大割实例与间隙参数 |
| `PCP` | 78 / 38,110 | PCP 与长码构造 |
| `Encoding` | 48 / 13,446 | 二进制编码与机器接口 |
| `Estimates` | 15 / 6,875 | 数值/分析估计 |
| `Gadgets` | 2 / 287 | 小工具 |
| `Arithmetic` | 3 / 237 | 算术辅助 |
| `Analysis` | 2 / 191 | 分析辅助 |
| `Graphs` | 1 / 173 | 图结构辅助 |
| 顶层 3 个文件 | 300 | `Model.lean`（`MainStatement` 与 `GapReduction`）、`Main.lean`、`Model2.lean` |

## 3. 验证入口

据 `lean/docs/102.md`，与本仓库两篇译文对应的 Comparator 目标为：

| 结果 | Comparator 文件（上游 `lean/ComparatorChallenges/`） |
|---|---|
| 唯一游戏间隙归约 | `UniqueGamesTheorem.lean` |
| 最优 Max-Cut 难度间隙 | `OptimalMaxCut.lean` |

同族其余三条结论的 Comparator 为 `VertexCover.lean`、`MinUncut.lean`、`DirectedFeedback.lean`（对应未译手稿）。
