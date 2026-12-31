# 翻译工作指南（交接文档）

> 本文档总结 openai-math-zh 项目「全文翻译」流水线的全部经验，供后续译者（人或 AI）直接接手下一篇的翻译。**先读本文档再动工，可以避开所有已踩过的坑。**

## 1. 项目定位与合规底线

- 本项目是 **openai/math（截至 `0364b3e` 为 764 篇 AI 生成数学手稿，Apache-2.0）的非官方中文对照阅读版**。
- 必须保留：LICENSE（Apache-2.0）、NOTICE.md 修改标注、每篇首页的「非官方中文对照翻译，以英文原文为准」声明。
- 定位是阅读辅助，不是官方译本；术语以仓库根目录 `glossary.md` 为准。

## 2. 目录结构（与上游 preprints/ 一一镜像）

```
openai-math-zh/
├── README.md / LICENSE / NOTICE.md / progress.md / glossary.md
├── contents-zh/CONTENTS-zh.md      # 382 成果族中文目录（脚本生成）
├── preprints-zh/
│   ├── <上游手稿 Slug>/            # 每篇全文翻译一个目录，Slug 与上游完全一致
│   │   ├── build/                  # 中文 LaTeX 译稿（对应上游 build/）
│   │   │   ├── main-zh.tex
│   │   │   ├── sections/*-zh.tex
│   │   │   ├── figures/*.tex       # 如上游有 tikz 图
│   │   │   └── references.bib / references.tex
│   │   └── paper-zh.pdf            # 编译产物（对应上游 paper.pdf 的位置）
│   └── summaries-zh/               # 10 篇成果族级摘要精译（本项目新增层级）
├── lean-zh/                        # 已译手稿对应 Lean 形式化的中文导读（只读上游源码）
├── tools/                          # 解析、拼装、转换脚本（见 §7）
└── upstream/math/                  # 上游只读镜像（.gitignore 排除，勿提交）
```

## 3. 翻译工作流（核心：编译前必须逐节精译）

上游 preprints/ 里的 821 个 .tex 是英文源码，直接编译得到的是英文 PDF。流程是：

```
英文 .tex 源码 → ① 逐节翻译正文 → 中文 .tex → ② XeLaTeX 编译 → ③ paper-zh.pdf
```

**只译正文**。以下内容一律原样保留，保证中文 PDF 与英文原版逐页镜像、可对照：

- 所有公式（行内 `$...$`、`\(...\)`、`\[...\]`、equation/align/gather 等）
- `\label`、`\cite`、`\ref`、`\eqref`、`\Cref` 的键名
- 定理编号体系、章节结构、图表位置
- 参考文献正文（保留英文，这是学术惯例）

不要机翻批量处理：数学论文机翻极易破坏公式边界、译歧义术语。瓶颈在翻译，不在编译。

## 4. LaTeX 导言区模板（已验证可用的配置）

单文件篇目用 `article` + 内联导言；多文件篇目把导言拆成 `preamble-zh.tex`。关键配置：

```latex
\usepackage[T1]{fontenc}
\PassOptionsToPackage{no-math}{fontspec}   % 关键！否则 amsart/摘要中数学公式报错
\usepackage{xeCJK}                           % 不要用 ctex 包（与 amsart 冲突）
\setCJKmainfont[BoldFont=SimHei,ItalicFont=KaiTi]{SimSun}
\setCJKsansfont[BoldFont=SimHei]{SimHei}
\setCJKmonofont{FangSong}
```

定理环境中文化（按上游的 newtheorem 对应替换名称）：

```latex
\newtheorem{theorem}{定理}[section]   % 其余：lemma引理 proposition命题
\newtheorem{corollary}[theorem]{推论} % corollary推论 claim断言 definition定义
\newtheorem{hypothesis}[theorem]{假设} % hypothesis假设 remark注
```

特殊文档类的额外注意：

- **amsart**（如 ETH 篇）：必须 `no-math` fontspec + xeCJK 直连，否则摘要里的数学公式报 `\textfont 6 is undefined`。
- **cleveref**：`\usepackage[nameinlink,capitalize,noabbrev]{cleveref}`，`\Cref` 会自动输出「定理 3.1」「式 (4.2)」式中文（由定理环境名决定）。

## 5. 已踩过的坑清单（重要度排序）

1. **公式环境内不能有空行**：`\[...\]`、equation/align/gather/split 等环境内部的空行会导致 `Missing $ inserted`。翻译分段写入时最容易犯。修复脚本见 §7（tools/ 内的思想：删除环境内空行，按 `\begin/\end` 与 `\[\]` 状态机处理）。
2. **`\cite[...]{...}` 参数内不能有空行**：长引用拆行时若夹空行，报 `Paragraph ended before \@citex@checkblank was complete`。
3. **全角标点不能出现在公式模式**：`；`、`、` 等若在 `$...$` 或 `\[\]` 内部，报 `Missing character ... in font cmr10`。中文标点要么放 `\text{...}` 内，要么放在环境外。
4. **`\rank`、`\Hom` 等 DeclareMathOperator 算子必须处于数学模式**：漏掉外围 `\( \)` 会连锁报错。
5. **amsart + ctex 不兼容**：见 §4，用 xeCJK 方案。
6. **tlmgr 自更新**：CTAN 镜像更新后 tlmgr 拒绝工作，先 `tlmgr update --self`。
7. **包名与文件名不一致**：`dsfont.sty` 属于包 `doublestroke`；`mathrsfs.sty` 属于包 `jknapltx`。找不到宏包先 `tlmgr search --global --file xxx.sty`。
8. **Windows 长路径**：克隆/检出上游需 `git config core.longpaths true`（`-c` 只对单命令生效，要写入仓库配置）。
9. **partial clone 的取文件**：sparse-checkout 台账被污染时 checkout 不可用，改用 `git cat-file -p HEAD:<path> > <path>` 直接提取单个文件。
10. **不要 WIP 中间 commit**：一次任务收尾后一个完整 commit（历史教训：9 个碎 commit 曾需 force push 合并）。

## 6. 术语与风格约定

- 术语基准：`glossary.md`（通用高频词 + 学科分组 + 裁决条目）。
- 惯例：人名保留原文；conductor / ray class / primary / ordinary / unipotent / tempered 等无通行译名的术语**首次出现保留英文**（可加括号注）；
  metaplectic 一类易误译词保留英文（曾误译「亚光子」，已改）。
- 中文正文用宋体语感的书面语；句子宁短勿长；数学叙述中「我们」与原文 we 对应。
- 上游有多个版本的论文（Slug 带日期）：**一律译日期最新版**，并在 progress.md 注明。

## 7. 工具与脚本（tools/）

| 文件 | 用途 |
|---|---|
| `parse_contents.py` | 解析上游 CONTENTS.md → `contents_parsed.json`（382 族/764 篇/255 Lean） |
| `patch.py` | 修补解析器漏抓的 2 篇（CAT(0) 括号路径问题） |
| `enrich.py` | 从 overview.tex 回填学科标签 |
| `assemble_contents.py` | 拼装 CONTENTS-zh.md，按解析结果校验族数；上游更新后重跑即可 |
| `tools/zh/zh_*.tsv` | 382 条目录译文（`编号\t标题\t描述\tlean`）；族有更新时改 tsv 再重跑拼装 |

翻译中间产物（分段译文）曾放在 `tools/<paper>_parts/`，最终会拼回 sections/；这个环节可选，直接写 sections/ 也可以。

## 8. 编译命令（已验证）

```bash
cd "preprints-zh/<Slug>/build"
export PATH="/c/Users/Nolan/AppData/Roaming/TinyTeX/bin/windows:$PATH"
xelatex -interaction=nonstopmode main-zh.tex          # 第 1 遍
bibtex main-zh                                        # 仅当用 references.bib（natbib）时
xelatex -interaction=nonstopmode main-zh.tex          # 第 2、3 遍收交叉引用
xelatex -interaction=nonstopmode main-zh.tex
cp main-zh.pdf ../paper-zh.pdf
```

验收标准：**零 error、零 undefined reference**（宋体 small-caps 缺字形警告可忽略）。用 pypdf 抽取首页文本核对内容。

上游镜像重建（勿全量克隆，12 万 Lean 文件会拖垮机器）：

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/openai/math upstream/math
cd upstream/math && git config core.longpaths true
git sparse-checkout set --no-cone '/README.md' '/CONTENTS.md' '/overview.tex' '/lean/docs/*.md' '/preprints/**/*.tex' '/preprints/**/*.bib'
```

网络注意：GitHub 走本机代理。若 Clash(7897) 未运行，用 `-c "http.https://github.com.proxy=http://127.0.0.1:50551"` 指定可用代理。

## 9. 当前进度（2026-12-31）

全文翻译 **15** 篇完成（数字为中文 PDF 页数）：

| Slug | 页数 | 备注 |
|---|---|---|
| The-Unique-Games-Theorem-September-23-2026 | 59 | 成果族 102；有 Lean 导读 `lean-zh/102-UniqueGamesAndMaxCut.md` |
| A-Direct-Proof-of-Optimal-Max-Cut-Hardness-September-23-2026 | 37 | 成果族 102；首篇，ctexart 方案；同上有 Lean 导读 |
| The-Exponential-Time-Hypothesis-is-False-October-25-2026 | 55 | 成果族 378；amsart，no-math 方案确立；有 Lean 导读 `lean-zh/378-ExponentialTimeHypothesis.md` |
| The-Quasi-Riemann-Hypothesis-October-5-2026 | 45 | 成果族 003 最新修订版；有 Lean 导读 `lean-zh/003-QuasiRiemannHypothesis.md` |
| The-Kakeya-maximal-conjecture-in-three-dimensions-September-23-2026 | 79 | 成果族 074；3 个 tikz 图已中文化；上游无 Lean |
| Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026 | 71 | 成果族 002 主论文；上游无 Lean |
| The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026 | 118 | 成果族 384；amsart 复刻原版式；有 Lean 导读 `lean-zh/384-ExtendedRiemannHypothesis.md` |
| The-irrationality-exponent-of-pi-is-2-September-24-2026 | 20 | 成果族 017；多文件 `article` + natbib；有 Lean 导读 `lean-zh/017-IrrationalityExponentPi.md` |
| An-isomorphism-of-the-free-group-factors-September-23-2026 | 20 | 成果族 287；多文件 `article` + 1 幅 tikz 流程图；有 Lean 导读 `lean-zh/287-FreeGroupFactors.md` |
| The-rational-Hodge-conjecture-for-CM-abelian-varieties-October-6-2026 | 43 | 成果族 032 主手稿；多文件 `article`；有 Lean 导读 `lean-zh/032-CMHodgeConjecture.md` |
| Schanuels-conjecture-December-11-2026 | 17 | 成果族 382 第 4 篇；amsart 单文件；有 Lean 导读 `lean-zh/382-SchanuelConjecture.md` |
| Nagatas-Conjecture-for-Plane-Curves-September-23-2026 | 21 | 成果族 039 主手稿；多文件 `article` + bibtex + 1 幅 tikz；有 Lean 导读 `lean-zh/039-NagataConjecture.md` |
| Milnes-rationality-conjecture-for-abelian-varieties-October-7-2026 | 30 | 成果族 001；多文件 `article` + thebibliography + 1 幅 tikz；上游无 Lean |
| Beals-conjecture-and-primes-of-order-three-December-14-2026 | 41 | 成果族 385 第 1 篇；多文件 `article` + thebibliography + 2 幅 TikZ 图；有 Lean 导读 [385-BealConjecture.md](lean-zh/385-BealConjecture.md) |
| A-cubic-lower-bound-for-border-determinantal-complexity-of-the-permanent-September-24-2026 | 31 | 成果族 108；多文件 `article` + natbib + 目录 + 2 幅图；有 Lean 导读 [108-PermanentCubic.md](lean-zh/108-PermanentCubic.md) |

`lean-zh/` 只收有上游 Lean 形式化的成果族（003、017、032、039、102、108、287、378、382、384、385），索引见 `lean-zh/README.md`。001、002 与 074 上游没有 Lean 形式化。

**待译**：004 希尔伯特第十（ℚ）、143 希尔伯特第十六、246 Cannon；另有 074 四维挂谷（约 13700 行，工作量约两倍）与 003 族另两篇（9-30 初版、Landau–Siegel 零点）可选。`summaries-zh/032` 已按现行 5 篇手稿重写。

上游同步方法：fetch 最新 main → 重跑 §7 的解析/拼装管线 → 对比 `contents_parsed.json` 差异（新增族需补 tsv 译文）。2026-12-30 已同步至 `0364b3e`。

## 10. Git 与交付约定

- 分工：AI 完成翻译与编译；每次推送前由用户指定将哪些变更合并为一个 commit，默认由用户用 Git Bash 手动 push 到 github.com/lrz8023nolan/openai-math-zh。只有用户明确指示时，助手才直接操作该 GitHub 库。
- commit 粒度：一次任务一个完整 commit；多篇合并交付时可并入一个 commit（须用户同意）。
- commit message 用英文，说明：论文 Slug、源码行数、页数、编译结果。
- 编译中间产物（aux/log/out/bbl/blg/toc/brf/synctex）已在 .gitignore；`paper-zh.pdf` 与译稿源码都提交。
- 每篇译完后更新 `progress.md` 的全文翻译表（Slug 链接上游 paper.pdf、页数、build/paper-zh.pdf 相对链接）。
