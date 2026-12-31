# Lean 形式化导读：积和式边界行列式复杂度的立方下界（成果族 108）

- 译稿：[积和式边界行列式复杂度的立方下界](../preprints-zh/A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026/paper-zh.pdf)（[英文原文][paper]）
- 上游：[形式化范围说明][scope]、[证明目录][src]（`lean/OAI/Algebra/Determinantal/`，共 57 个 `.lean` 文件）
- 版本：`openai/math` 的 `0364b3e`。本导读核对了上游的目标陈述、Comparator 配置与证明入口，未在本地重新运行 Lean。

上游 Lean 形式化证明了两件事：复 \(m\times m\) 积和式的精确与边界行列式复杂度都有立方下界；以及光滑初始形式给出的行列式规模下界。手稿第 9 节关于仿射线性代数分支程序的推论不在这两个 Comparator 陈述中。

## 1. 两个挑战分别在问什么？

[PermanentCubic.lean][cubic] 把积和式写成 \(m^2\) 个变量上的多项式。规模为 \(n\) 的精确表示，是某个仿射线性矩阵的行列式恰好等于该多项式；边界表示则允许一列这样的行列式逐系数收敛到它。挑战要求：当 \(m\ge1408\) 时，两种表示的规模都满足
\[
n\ge\frac{m^3}{5529600\,e}.
\]
这与手稿定理 1.1 的常数一致。挑战文件里的 `sorry` 只给待证命题占位。配置文件 [PermanentCubic.json][cubicjson] 把解答指向 `OAI.Algebra.Determinantal.Main` 中的 `permanent_cubic_lower_bounds`。

[SmoothInitialForm.lean][smooth] 不要求多项式齐次。它在一点 \(a\) 处平移后，要求低于 \(r\) 次的齐次分量全为零，第 \(r\) 次分量非零，并且该初始形式在射影空间中没有非零奇异零点。结论是精确与边界规模都不小于 \((r-1)(d-1)/(4e)\)。这对应手稿推论 9.3；光滑齐次形式本身的下界是手稿定理 2.3。配置文件 [SmoothInitialForm.json][smoothjson] 把解答指向 `InitialForm.lean` 中的 `smooth_initial_form_lower_bound`。

## 2. 形式化证明怎样接到这两个结论？

`Main.lean` 先在特征二的代数闭域上工作。对 \(k\ge128\)，它取出一组互异参数，并证明系数多项式的梯度理想具有足够大的余维数。随后用这一临界维数界，通过积和式选择子把边界表示的规模从下方卡住。精确表示是边界表示的特例，所以同一估计也给出精确下界。最后把 \(k=\lfloor m/11\rfloor\) 代回，得到与手稿相同的常数 \(m^3/(5529600e)\)。

`InitialForm.lean` 先证明：若一个多项式的低次齐次分量全为零，则它的边界行列式规模也是其最低非零齐次分量的边界规模。做法是沿趋于零的非零尺度作规范化伸缩，并逐系数取极限。再把光滑初始形式的下界接到这一退化上。

## 3. 与手稿路线有哪些差别？

结论中的常数与阈值相同，但中间步骤并不逐条对应。

- 手稿第 6 节用任意特征的 Severi 维数定理，把正规化亏量至少为 \(T=\binom{q+2}{2}\) 的曲线轨迹维数界为 \(k(k+3)/2-T\)，再得到梯度轨迹维数至多 \(k^2+k-T\)。
- Lean 的 `Main.lean` 使用另一套有效估计：截面规模取 `sectionSize k = T/18`，临界维数上界写成 \(k^2-T/18\)，而不是手稿中的 \(d=\lfloor k^2/100\rfloor\)。
- 手稿第 7 节通过真族特化，把特征二的梯度界转移到复数域，再取横截线性截面。形式化证明同样经过特征二与复系数，但临界维数的来源是上述有效估计。

因此，Lean 核验的是 Comparator 中的两个陈述，不能据此认定手稿第 3–8 节的每一步都已按原文路线形式化。

## 4. 哪些结论不在本次形式化范围内？

手稿推论 9.2 给出仿射线性代数分支程序的顶点数与边数下界，包括固定预算下的逐系数极限。据[上游说明][scope]，这一推论不在上述两个 Comparator 陈述中。精确行列式复杂度的立方下界则包含在 `permanent_cubic_lower_bounds` 的第二个合取项中。

[paper]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026/A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026.pdf
[scope]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/108.md
[src]: https://github.com/openai/math/tree/0364b3e06d1c3b91010358658966a9ae79491f15/lean/OAI/Algebra/Determinantal
[cubic]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/ComparatorChallenges/PermanentCubic.lean
[smooth]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/ComparatorChallenges/SmoothInitialForm.lean
[cubicjson]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/ComparatorChallenges/PermanentCubic.json
[smoothjson]: https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/ComparatorChallenges/SmoothInitialForm.json
