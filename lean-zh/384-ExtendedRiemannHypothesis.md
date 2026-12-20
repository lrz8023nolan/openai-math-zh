# Lean 形式化导读：Dedekind zeta 函数的扩展黎曼假设（成果族 384）

- 论文：[The extended Riemann hypothesis for Dedekind zeta functions](../preprints-zh/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper-zh.pdf)（中文译稿，对应上游 `preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/`）
- Lean 源码（上游）：`lean/OAI/NumberTheory/ExtendedRiemannHypothesis/`，官方范围说明见上游 `lean/docs/384.md`
- 规模：**631 个 `.lean` 文件、78,709 行、3.10 MB**；17 个子目录 + 7 个根级文件；2,165 段 docstring，3,590 个 `theorem`/`lemma` 声明
- 本导读只读代码，不修改上游 `.lean` 文件

## 1. 入口与结论

`Main.lean`（47 行）在命名空间 `OAI.NumberTheory.ExtendedRiemannHypothesis` 下导出四个定理：

| 定理 | 内容 | 证明项 |
|---|---|---|
| `dedekindZeta_criticalLine` | 每个数域 $K$ 的 Dedekind zeta 函数去掉极点后为整函数，在 $1$ 处非零，开临界带内零点实部均为 $1/2$ | `critical_line_of_comparison Primes.primeTarget hasDigitPrimes arithmeticBound gainLowerBound` |
| `riemannHypothesis` | Mathlib 的 `_root_.RiemannHypothesis`（$K=\mathbb Q$ 特例） | `CriticalLine.riemannHypothesis dedekindZeta_criticalLine` |
| `exists_heckeLFunction` | 数域上每个有限阶 Hecke 特征，删去任意有限多个 Euler 因子后，其 $L$-函数在带内解析且带内零点落在临界线 | `heckeCriticalStrip_of_criticalLine dedekindZeta_criticalLine` |
| `exists_artinLFunction` | 任意有限维 Artin 表示，删去任意有限多个 Euler 因子后，带内零点与极点都在临界线 | `artinCriticalStrip_of_criticalLine dedekindZeta_criticalLine` |

第一条的完整陈述：

```lean
theorem dedekindZeta_criticalLine :
  ∀ (K : Type) [Field K] [NumberField K],
    ∃ g : ℂ → ℂ, Differentiable ℂ g ∧ g 1 ≠ 0 ∧
      (∀ s : ℂ, 1 < s.re → g s = (s - 1) * NumberField.dedekindZeta K s) ∧
      (∀ s : ℂ, 0 < s.re → s.re < 1 → g s = 0 → s.re = 1 / 2)
```

这里的 `g` 是 $(s-1)\zeta_K(s)$ 的整延拓：在 $\Re s>1$ 与 $(s-1)\zeta_K(s)$ 一致，在 $1$ 处非零，带内零点全在 $\Re s=1/2$。`Rational.lean` 再取 $K=\mathbb Q$，利用 $\zeta_{\mathbb Q}=\zeta$ 和 `riemannZeta_def_of_ne_zero` 将结论转成 Mathlib 的 `RiemannHypothesis`。

同级目录 `FormalConjectures.lean` 还给出两个 Formal Conjectures 表述的推论：

- `generalized_riemann_hypothesis`：原始 Dirichlet 特征 $L$- 函数的非平凡零点实部为 $1/2$
- `extended_riemann_hypothesis`：用解析延拓的唯一性，把 `meromorphicZeta g` 上的结论搬到任意满足 `IsDedekindZeta K Z` 的延拓 $Z$

## 2. 主定理的证明链

`Comparison/CriticalLine.lean` 中的 `critical_line_of_comparison` 把 `CriticalLine` 化归为四个接口命题，再反证：

| 接口命题 | 位置 | 含义 |
|---|---|---|
| `Primes.primeTarget : PrimeTarget` | `Primes/Theorem.lean` | 若 `¬ CriticalLine`，则存在伽罗瓦数域 $K$，满足 `Chebotarev K`；对每个素数 $q$ 存在 $h\in\mathrm{Gal}(K/\mathbb Q)$ 与尺度参数 $P$，使 `s.Excess h` 在 `Scale.large q P` 上频繁发生（§3 的素数超出） |
| `hasDigitPrimes : HasDigitPrimes` | `Primes/Digit/Exists.lean` | 对任意数域 $K$，存在 $q$ 任意大的“数字素数” `DigitPrime K`，带一致误差界 |
| `arithmeticBound : ArithmeticBound` | `Activation/Theorem.lean` | 算术侧上界：对给定数字素数 $Q$，存在一对冷价 $H,J$，对所有固定尺度参数、Frobenius 元 $g$ 与规模参数 $C$，存在 $B$，使得在带素数超出的充分大尺度上，任一 `Admissible` 构型的每通道增益 `gain H J V lows y ≤ B` |
| `gainLowerBound : GainLowerBound` | `Comparison/UnboundedGain.lean` | 构造侧下界：若 $Q.q\ge 10^6$，则对任意 `ScaleParams` 与任意冷价 $H,J$，以及任意 $R$，在带素数超出的充分大尺度上存在 `Admissible` 构型使 `R ≤ gain H J V lows y` |

证明结构（反证）：

1. 假设 `¬ CriticalLine`，由 `primeTarget` 得到 $K$ 与 `Chebotarev K`；
2. 由 `hasDigitPrimes` 取 $q=Q.q\ge 10^6$，再由 `primeTarget` 得到 $h$、$P$ 与 `s.Excess h` 的频繁发生；
3. 由 `arithmeticBound` 取 $H,J$，在同一对上由 `gainLowerBound` 得到任意大的增益构型；
4. 上下界在同一 `s` 处冲突，完成反证。

`gainLowerBound` 的证明项是 `DigitSum.unboundedGain_of_digitCircuits (hasDigitCircuits ...)`，而

```lean
theorem hasDigitCircuits ... :
    HasDigitCircuits Q sa H J :=
  Clock.digit Fan.splitting Resonance.pulse Q hq sa H J
```

即数字定理由三部分组成：`Clock.digit`（高数字升级，§19–§20）、`Fan.splitting`（扇形分裂，§15）、`Resonance.pulse`（滤波幂，§17–§18）。

## 3. 目录与模块分工

| 模块 | 文件 / 行数 | 职责 | 手稿对应 |
|---|---:|---|---|
| `Pressure` | 118 / 14,864 | 压力、掩码、扇区、交换与相位/包络律（子目录 `Bose`、`Exchange`、`Mask`、`Measure`、`PL`、`Sector`、`Tag`） | §7 压力与掩码、§9 Frobenius 与乘积的压力 |
| `Activation` | 87 / 10,120 | 激活不等式、传感器、增益、高低信号、掩码价格与算术上界 `arithmeticBound` | §11 幂的激活不等式、§12 侧重 |
| `Resonance` | 66 / 8,796 | 滤波幂回路、脉冲定理 `Resonance.pulse`、传播/切线/割线估计（子目录 `Birth`、`Construct`、`Geometry`、`Integration`、`Propagate`、`Secant`、`Seed`、`Tangent`） | §17 滤波幂、§18 增量下界 |
| `Price` | 60 / 8,700 | 冷价、张量价格、乘积公式、留数约化、高度障碍与谱价格接口（子目录 `Envelope`、`Geometry`、`Height`、`Joint`、`View`） | §4–§5、§10–§12 的价格框架 |
| `Reflection` | 65 / 7,571 | 镜像界 `Reflection.Mirror.Main`、受控置换反射、扇形分裂（`Fan`）、Frobenius 读取（`FrobRead`）、径向探针规则（`Probes`） | §8 径向探针、§16 反射 |
| `Clock` | 53 / 7,362 | 角度时钟、槽与窗口回路、修正项、`Job*` 接口与高数字升级 `Clock.digit`（子目录 `Bits`、`Formula`、`Geometry`、`Integer`、`Peel`、`Tag`、`Upgrade`、`Window`） | §19 有序分解、§20 整数回路 |
| `TensorRate` | 45 / 5,798 | 张量速率、谱比较、凸性、直接和、限制与宽度（子目录 `Copy`） | 谱侧几何与 §4 张量泛函 |
| `Primes` | 43 / 5,368 | 素数超出、Chebotarev、Dirichlet/Hecke 素数级数、数字素数（`Digit`、`Gaussian`、`Round`、`Select`）、`primeTarget` | §3 素数超出、§12 精确副本、§20 选取 |
| `Read` | 13 / 1,765 | 有限读取、知识定理（`Read/FreeCost.lean` 等）、基线、成本比较与掩码剖面 | §6 读取一个有限值 |
| `Label` | 11 / 1,338 | 标号、保持多面体、凸性、有限加性读取的单位化与价格恒等式 | §6–§7 标号与读取 |
| `Comparison` | 15 / 1,296 | 有限比较接口（`Admissible`、`gain`、`UnboundedGain`）、孔径、饱和、`critical_line_of_comparison` 与 `gainLowerBound` | §2 纲要、§20 装配与比较 |
| `LFunction` | 11 / 1,102 | Hecke 与 Artin $L$-函数的临界带结论（推论 1.2）与类域论输入 | §1 推论 1.2 |
| `DigitSum` | 8 / 1,092 | 数字和、进位、正合序列、对角初始化、三角估计与 `unboundedGain_of_digitCircuits` | §13–§14 重数与组合数字 |
| `Marginal` | 8 / 1,006 | 边缘退化界、Witt 网格插值、三次读取与局部成本 | 装配部分用到的插值估计 |
| `Angular` | 7 / 612 | 角度测度、极坐标与径向积分、宽度公式、正交变换 | 各扇区与径向积分估计的基础 |
| `Zeta` | 8 / 507 | Dedekind zeta 延拓组装、主素数、带内零点反射、实轴非零与唯一性 | §1–§2、§18 的 zeta 输入 |
| `SpectralPrice` | 6 / 495 | 谱空间输入与谱价格公理、张量价格的谱化 | §10 从谱割到有限证书 |

根级文件（7 个，917 行）：

| 文件 | 职责 |
|---|---|
| `Main.lean` | 四个主定理的汇总导出 |
| `DedekindZeta.lean` | `IsContinuation`、`meromorphicZeta`、亚纯延拓的零点/极点阶（与 Mathlib 的 `DedekindZeta` 接口） |
| `Rational.lean` | `CriticalLine` 定义、$\zeta_{\mathbb Q}=\zeta$、`CriticalLine.riemannHypothesis` |
| `FormalConjectures.lean` | `generalized_riemann_hypothesis` 与 `extended_riemann_hypothesis` |
| `HolomorphicIntegral.lean` | 积分号下求导与全纯（控制收敛） |
| `Rectangle.lean` | 矩形边界积分与留数 |
| `SeriesBlocks.lean` | 多元幂级数按变量块拆分的代数等价 |

## 4. 关键定义速查

- `CriticalLine`（`Rational.lean`）：`∀ K, ∃ g, Differentiable g ∧ g 1 ≠ 0 ∧ (Re s > 1 → g s = (s-1)ζ_K(s)) ∧ (0 < Re s < 1 ∧ g s = 0 → Re s = 1/2)`
- `IsContinuation K g`（`DedekindZeta.lean`）：`entire : Differentiable ℂ g`、`one_ne_zero : g 1 ≠ 0`、`eqOn : ∀ s, 1 < s.re → g s = (s-1) * dedekindZeta K s`；`meromorphicZeta g s = g s / (s - 1)`
- `PrimeTarget`（`Primes/Target.lean`）：见上表；`Chebotarev K` 为定性 Chebotarev 输入
- `ArithmeticBound`、`GainLowerBound`、`Admissible`、`gain`、`UnboundedGain`（`Activation/Statement.lean`、`Comparison/Gain.lean`、`Comparison/UnboundedGain.lean`）
- `HasDigitPrimes`（`Primes/Digit/Defs.lean`），构造见 `Primes/Digit/Exists.lean`
- `HeckeCriticalStrip`、`ArtinCriticalStrip`（`LFunction/EulerFactors.lean`）

## 5. 验证入口

上游 `lean/docs/384.md` 列出的 Comparator 验证目标：

| 结果 | Comparator 文件（上游 `lean/ComparatorChallenges/`） |
|---|---|
| 数域 Dedekind zeta 的扩展黎曼假设 | `ExtendedRiemannHypothesis.lean`（约 L110–111） |
| 经典黎曼假设 | `ExtendedRiemannHypothesis.lean`（L58） |
| 原始 Dirichlet 特征的 GRH | `ExtendedRiemannHypothesis.lean`（约 L81–84） |
| 有限阶 Hecke $L$-函数的带内全纯与零点位置 | `HeckeArtin.lean`（约 L66–69） |
| Artin $L$-函数的带内零点与极点位置 | `HeckeArtin.lean`（约 L102–108） |
