# Lean 形式化导读：时间指数猜想的证伪（成果族 378）

- 译稿：[The Exponential Time Hypothesis is False](../preprints-zh/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper-zh.pdf)（上游 `preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/`）
- Lean 源码（上游）：`lean/OAI/Algorithms/SubexponentialSAT/`
- 官方说明：上游 `lean/docs/378.md`
- 规模（commit `0a7d702`）：**3,977 个 `.lean`、714,297 行（约 44 MB）**；分为 `SqrtLog`、`SqrtLogSpace`、`Subexp` 三个子目录与 1,258 个根级文件：

| 分组 | 文件 / 行数 | 说明 |
|---|---:|---|
| 根级 `.lean` | 1,258 / 291,255 | 程序与证明基础库（比特程序、算术程序、限定机器与编译基础设施等） |
| `SqrtLog/` | 2,004 / 226,579 | 平方根对数时间尺度、程序与运行时核算 |
| `SqrtLogSpace/` | 327 / 114,789 | 最终单台图灵机与主定理装配 |
| `Subexp/` | 388 / 81,674 | 条件期望/子指数辅助部分 |

## 1. 主定理

最终入口在 `SqrtLogSpace/Final.lean`（全证见同文件后面的 `compiled_exact_count_and_sat`）：

```lean
theorem exact_count_and_sat (k : ℕ) (hk : 2 ≤ k) :
    ∃ (machine : Computation.PrimitiveMachine)
      (countTape answerTape : Fin machine.tapeCount)
      (C A S : ℝ) (d e : ℕ),
      0 < C ∧ 0 < A ∧ 0 < S ∧ 0 < d ∧ 0 < e ∧
      ∀ (n : ℕ) (F : SAT.CNF (Fin n)), SAT.WidthAtMost k F →
        ∃ (time : ℕ) (final : LocatedCfg machine),
          Computation.Trace (locatedStep machine) time
            (locatedInit machine (Encoding.encodeCNF F)) final ∧
          final.config.tapes countTape =
            Turing.Tape.mk₁ ((countWord (SAT.count F)).map some) ∧
          final.config.tapes answerTape =
            Turing.Tape.mk₁ [some (decide (0 < SAT.count F))] ∧
          final.config.state = Sum.inl (decide (0 < SAT.count F)) ∧
          BinaryArithmetic.toNat (countWord (SAT.count F)) = SAT.count F ∧
          (countWord (SAT.count F)).length ≤ n + 1 ∧
          (time : ℝ) ≤ SqrtLog.Statement.runtimeBound C A d
            (Encoding.formulaBitLength F) n ∧
          ∀ (prefixSteps : ℕ) (intermediate : LocatedCfg machine),
            prefixSteps ≤ time →
            Computation.Trace (locatedStep machine) prefixSteps
              (locatedInit machine (Encoding.encodeCNF F)) intermediate →
            (visitedSpace intermediate : ℝ) ≤
              S * ((Encoding.formulaBitLength F : ℝ) + 1) ^ e
```

固定宽度 $k\ge2$ 后，存在**一台**原始图灵机与两条带 `countTape`、`answerTape`，它对每个 $k$-CNF 公式 $F$ 一次性精确计数并判定可满足性：

- 计数带内容为 `SAT.count F` 的一元表示，且长度不超过 $n+1$；
- 判定带内容为 `decide (0 < SAT.count F)`，终止状态同样携带该布尔值；
- 运行时间有界 `runtimeBound C A d (formulaBitLength F) n`，其中（`SqrtLog/StatementScale.lean`）
  `runtimeBound C A d L n = C * (L + 1)^d * 2 ^ (A * n * (log log n)^2 / sqrt(log n))`（$n$ 处有 $+16$ 的平移），即时间 $(L+1)^{O_k(1)}2^{O_k(n(\log\log n)^2/\sqrt{\log n})}$；
- 每个前缀步骤的访问空间不超过 $S(L+1)^e$，即 $L$ 的多项式。

同文件还导出带 $\rho(n)$ 显式形式的时间界 `exact_count_eth`。该定理对固定 $k$ 给出确定性亚指数时间精确计数与 SAT 判定，与 `docs/378.md` 的范围一致（文档同时说明 10 月 25 日手稿中关于 $(n+m)$ 的更强写法与 $m\le DN$ 时的改进）。

## 2. 证明装配链

- `SqrtLogSpace/NativeLargeEntry.lean`：`NativeLargeEntry.run` 构造实际规范化大输入运行——所有叶服务内部构造，固定程序同时给出完整物理输出与单条原始轨迹。
- `SqrtLogSpace/NativeLeafProgram*`、`NativeOuterBudgets`、`Native.countingProgram`：叶程序的计数、预算合并与小输入回退；`Final.lean` 把回退组合成对所有 $n$ 成立的单台机器。
- `SqrtLog/StatementCanonical.lean`：原始机器语义下的规范 SAT 目标（命题陈述）。
- `SqrtLog/StatementScale.lean`：`runtimeScale` 与 `runtimeBound` 的数值定义和初等界；`SqrtLog/SqrtLog.lean` 等文件建立对数—对数时间尺度上的组合引理。
- `SqrtLogSpace/Statement.lean`：把规范化目标的界搬运到 `runtimeBound`/`exact_count_and_sat` 所需的 `runtimeBound_le_eth`。
- `Subexp/`：条件期望与子指数部分的辅助程序及估计。

## 3. 验证入口

据 `lean/docs/378.md` 与上游 `formalization.yaml`：唯一主结果与 Comparator 目标为

| 结果 | Comparator 文件（上游 `lean/ComparatorChallenges/`） |
|---|---|
| 规范输入上的精确计数与 SAT（亚指数时间、多项式空间） | `SubexponentialSAT.lean` |

对应声明为 `OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.exact_count_and_sat`，文件 `OAI/Algorithms/SubexponentialSAT/SqrtLogSpace/Final.lean`。
