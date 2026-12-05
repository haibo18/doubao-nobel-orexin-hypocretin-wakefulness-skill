# 食欲素（Hypocretin/Orexin）：下丘脑神经肽、觉醒维持与发作性睡病

- 日期 / date: 2026-12-05 09:15 (Asia/Shanghai)
- 学科 / field: 生理学或医学 / Physiology or Medicine
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

食欲素（又称下丘泌素 hypocretin）是一对由同一前体蛋白切割产生的下丘脑神经肽，即 orexin-A（hypocretin-1）与 orexin-B（hypocretin-2），并对应两个 G 蛋白偶联受体 OX1R（Hcrtr1）与 OX2R（Hcrtr2）。合成这些肽的神经元局限于下丘脑外侧与后部，并广泛投射至全神经轴，参与觉醒维持、注意、情绪与摄食等多种功能。

1998 年，两个独立团队近乎同时发现了这一肽系统，随后才意识到他们找到的是同一分子：

- Luis de Lecea、Thomas Kilduff 与 J. Gregor Sutcliffe 团队（当时隶属 Scripps Research Institute, La Jolla, California）通过下丘脑富集转录本筛选得到该前体 mRNA，因其下丘脑来源并与分泌素（secretin）序列同源，命名为 hypocretin。
- Takeshi Sakurai 与 Masashi Yanagisawa（柳泽正史，1998 年论文时隶属 University of Texas Southwestern Medical Center, Dallas）通过对孤儿 G 蛋白偶联受体进行配体去孤儿化，鉴定出 orexin-A/B 及其受体 OX1R/OX2R；相关论文见 Sakurai T, Amemiya A, Ishii M, et al. Cell 1998;92:573-585。

1999 年前后，机制在动物模型中得到衔接：Yanagisawa 团队构建的 orexin 缺失小鼠出现类似发作性睡病的猝倒与睡眠发作表型；Emmanuel Mignot（Stanford University）团队从遗传性犬类发作性睡病入手，将致病突变定位到 OX2R（Hcrtr2）受体基因。后续研究显示，人类 1 型发作性睡病极少由受体突变直接引起，而主要源于下丘脑 orexin 神经元被自身免疫性攻击而丢失，脑脊液中 orexin 水平显著降低。

在前哨奖项层面，2026 年 Albert Lasker 基础医学研究奖授予 Emmanuel Mignot（Stanford University School of Medicine）与 Masashi Yanagisawa（University of Tsukuba），表彰他们鉴定出维持觉醒的脑肽 orexin，并发现 orexin 缺乏导致发作性睡病中的失控睡眠。该方向与 2017 年获奖的昼夜节律生物钟、以及 2026 年获奖的光遗传学属于不同研究方向，不在同一获奖主题内。

## 待解命题

本仓库将该课题登记为一个开放的形式化目标，而非已完成的证明。以朴素语言表述的核心命题是：

- 下丘脑外侧 orexin 神经元通过 OX1R/OX2R 信号维持觉醒状态；当 orexin 肽或受体信号缺失时，个体在觉醒与快速眼动睡眠之间出现失控切换，表现为发作性睡病（日间过度嗜睡、猝倒等）。

尚未完全澄清、仍属开放的问题包括：

- 人类发作性睡病中攻击 orexin 神经元的自身免疫触发因素与易感背景；
- OX1R 与 OX2R 在觉醒维持、情绪调节与奖赏中的亚型分工；
- 睡眠缺失后睡眠需求代偿性增加（sleep debt）的分子与神经元基础；
- 如何把上述神经环路与肽信号机制，整理为可被 Lean 4 检验的严格命题。

## 预期贡献

若相关机制被进一步厘清并形式化，可能带来的价值包括：

- 深化对睡眠—觉醒调控神经环路的理解，明确 orexin 系统在觉醒稳定性中的节点作用；
- 支撑发作性睡病的分型、生物标志物（如脑脊液 orexin 水平）与机制研究；
- 服务转化应用：orexin 受体拮抗剂作为非镇静类催眠药物用于失眠；orexin 受体激动方向用于改善发作性睡病的觉醒与猝倒症状；
- 为睡眠医学、神经药理学与相关神经退行研究提供可追溯的基础事实索引。

## 局限与风险

- 本仓库登记的是面向后续颁奖周期的前沿候选课题梳理，不是获奖预测，也不代表原创科研结论；具体奖项归属由诺贝尔奖委员会决定。
- 既往公开资料中，部分早期论文的卷期页码与机构归属以本仓库 References 中列出的可追溯来源为准；未在已核实来源中确认的细节，本仓库不作断言。
- 人类发作性睡病的免疫机制、受体亚型分工与睡眠稳态机制仍有未决争论；动物模型表型不能直接等同于人类疾病全貌。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 仅标记开放目标，不代表证明已完成。

## 关键资料 / References

- Lasker Foundation: Orexin — a brain peptide that maintains wakefulness（2026 Albert Lasker Basic Medical Research Award, Mignot & Yanagisawa）. https://laskerfoundation.org/winners/orexin-a-brain-peptide-that-maintains-wakefulness/
- New England Journal of Medicine: The Legacy of Orexin (Hypocretin) Research in Narcolepsy and Beyond. https://www.nejm.org/doi/full/10.1056/NEJMcibr2608811
- Journal of Clinical Investigation: Mignot and Yanagisawa win Lasker prize for discovery of the role of orexins in wake, sleep, and narcolepsy. https://www.jci.org/articles/view/211621/pdf
- PMC: Discovery of hypocretin/orexin ushers in a new era of sleep research. https://pmc.ncbi.nlm.nih.gov/articles/PMC5805467/
- Stanford Medicine (Hungs & Mignot): Hypocretin/orexin, sleep and narcolepsy. https://med.stanford.edu/content/dam/sm/narcolepsy/documents/publications/bioessays23.pdf
- 里程碑论文书目：Sakurai T, Amemiya A, Ishii M, et al. Orexins and orexin receptors: a family of hypothalamic neuropeptides and G protein-coupled receptors that regulate feeding behavior. Cell 1998;92:573-585.

## 仓库结构

- `README.md`：中文课题摘要（本文件）。
- `README.en.md`：与中文章节逐条对齐的英文摘要。
- `Topic.lean`：Lean 4 开放命题 stub，namespace `NobelDaily`，目标以 `sorry` 标记。
- `lakefile.toml`：Lake 工程配置，默认目标与 lean_lib 名为 `NobelDaily`。
- `lean-toolchain`：固定 Lean 4 工具链版本 `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore`：忽略 Lean 构建产物。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 诚实边界说明

“有望获奖”是基于公开研究热度、影响力与既有前哨奖项（如 2026 年拉斯克奖）的选题判断，不构成对未来诺贝尔奖获奖结果的预测，也不代表本仓库拥有相关原创科研成果；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。本仓库不存储任何账号凭证、token 或密码。

## 许可 / License

本仓库代码与文档以 Apache-2.0 许可证发布；引用的第三方文献版权归原作者与出版方所有。
