# Investigation-Report-on-Academic-Misconduct-of-Feng-Wenlin

# 关于重庆理工大学研究生院院长冯文林学术不端行为的调查报告
# Investigation Report on Academic Misconduct of Feng Wenlin, Dean of Graduate School, Chongqing University of Technology

# 冯文林论文图像与数据问题汇总
# A Summary of Image and Data Concerns in Publications by Wenlin Feng

[简体中文](#简体中文) | [English](#english)

## 简体中文

### 报告下载

- [中文版 PDF](冯文林文章分析.pdf)

具体原文位置、作者名单、截图及分析说明见PDF。

### 内容概述

本仓库整理重庆理工大学研究生院院长冯文林参与署名的12篇论文中发现的图像复用、数据不一致、参数计算不一致、公式错误及正文与图示矛盾。

其中，一篇电催化论文的两组图像与绘图复用，是本次涉嫌学术不端质疑的主要依据：

1. **不同样品及反应条件使用相同内嵌显微图。** 补图S15(a)对应不带pi后缀样品经2小时析氢反应，S32(b)对应pi样品经2小时析氧反应。两处EDS窗口内嵌电子显微图具有相同的不规则纹理和空间排布。排除文字与比例尺后配准，重叠区域像素相关系数为0.998938。

2. **反应前后三条P 2p绘图折线的坐标完全相同。** 补图S6表示反应前，S20表示2小时析氢反应后。三条对应EMF折线分别包含181、182、181个顶点，共544个顶点的横纵坐标逐点相同，最大坐标差为0。

[该论文官方补充材料](https://ars.els-cdn.com/content/image/1-s2.0-S0021979723022907-mmc1.docx)


### 12篇论文与主要问题

#### 01. Triggering efficient reconstructions of Co/Fe dual-metal incorporated Ni hydroxide by phosphate additives for electrochemical hydrogen and oxygen evolutions

DOI：[10.1016/j.jcis.2023.11.167](https://doi.org/10.1016/j.jcis.2023.11.167)

反应前后P 2p谱的三条绘图折线共544个顶点逐点相同；不同样品及HER/OER条件下的两处EDS窗口使用相同内嵌显微形貌。

#### 02. ZnO thin film-enhanced solar-blind ultraviolet photodetection in β-Ga2O3 and its application for highly sensitive albumin detection

DOI：[10.1016/j.jallcom.2026.189227](https://doi.org/10.1016/j.jallcom.2026.189227)

若指标对应相同测试条件，纯Ga₂O₃器件的0.55 A/W响应度和254 nm波长换算得到的外量子效率约为268.5%，正文另处报告约230%。

#### 03. Dual-channel fiber-optic biosensors based on LSPR and SPR for the trace detection of rabies virus

DOI：[10.1063/5.0253941](https://doi.org/10.1063/5.0253941)

温度灵敏度及测试范围在摘要、图例和拟合图中不一致；元素重量百分比合计100.62%，表内总计为100.00%。另有检出限变量量纲、灵敏度单位及制备配方浓度与加入体积的问题。

#### 04. DBANN: Dual-Branch Attention Neural Networks with hierarchical spatiotemporal-perception for multi-node offshore wind power forecasting

DOI：[10.1016/j.energy.2025.137521](https://doi.org/10.1016/j.energy.2025.137521)

第一类切比雪夫多项式定义使用arcsin，标准表达应使用arccos；所述对称归一化公式及reshape前后的元素数量存在不一致。

#### 05. Citric acid-tailored cadmium germanate nanoparticles: A real-time sensing platform for listeria monocytogenes monitoring

DOI：[10.1016/j.snb.2025.138391](https://doi.org/10.1016/j.snb.2025.138391)

根据所列噪声和斜率复算，检出限约为2.597 ppb，报告值为2.766 ppb；正文与补表对吸附能的分子归属不同；所列校准公式无法覆盖低于2.18 ppm的浓度。

#### 06. Fabrication and Optoelectronic Properties of Advanced Quinary Amorphous Oxide Semiconductor InGaZnSnO Thin Film

DOI：[10.3390/ma18092090](https://doi.org/10.3390/ma18092090)

按所列载流子浓度和迁移率复算，电阻率约为0.007896 Ω·cm，正文报告0.0057 Ω·cm。摘要中的透过率和带隙范围未涵盖正文厚度系列的部分数值。

#### 07. High thermal conductivity in covalently bonded bi-layer honeycomb boron arsenide

DOI：[10.1016/j.mtphys.2021.100346](https://doi.org/10.1016/j.mtphys.2021.100346)

Table 3前两行平均自由程与复算结果恰好互换：复算约为214.6 nm、226.0 nm，表列值为226.0 nm、214.6 nm。原胞原子数及声子支数的描述也前后冲突。

#### 08. Large-area black phosphorus/perylene-3,4,9,10-tetracarboxylic dianhydride surface charge transfer doped flexible photodetector

DOI：[10.1016/j.sna.2025.116903](https://doi.org/10.1016/j.sna.2025.116903)

正文描述p型掺杂，图示标注n-doping；明确引用同一子图时，正文和图中给出不同响应时间。另有I-V曲线横轴、结合能方向及子图引用问题。

#### 09. Acoustic-Focusing Membrane-Free Fiber-Optic Fabry-Pérot Sensor for Broadband High-Fidelity Partial Discharge Detection

DOI：[10.1109/JSEN.2026.3708883](https://doi.org/10.1109/JSEN.2026.3708883)

固定R₂＝0.97，按所印式6计算，R₁＝0.20时可见度约为0.0340，R₁＝0.97时为1；该表达式不支持正文所称第一反射面反射率约20%时可见度最优。

#### 10. Electrocatalytic oxygen evolution activities of metal chalcogenides and phosphides: Fundamentals, origins, and future strategies

DOI：[10.1016/j.jechem.2023.01.062](https://doi.org/10.1016/j.jechem.2023.01.062)

碱性总反应式的电子数有误，另一反应式的H、O原子数不守恒；所印动力学表达缺少支持后续Tafel对数关系的指数项。

#### 11. Synthesis of thermally stable Cu3SbS4 thin films with high charge density: Doping of Sb atoms in hexagonal Cu9S5 close-packed planes

DOI：[10.1016/j.apsusc.2024.162123](https://doi.org/10.1016/j.apsusc.2024.162123)

两段正文对Cu 2p自旋轨道峰的能级归属相反：一处将低结合能峰归于2p₁/₂、高结合能峰归于2p₃/₂，另一处给出相反归属。

#### 12. High-performance solar-blind ultraviolet photodetector based on β-Ga2O3/SnO2 heterojunction and its corona discharge detection performance

DOI：[10.1016/j.jallcom.2026.187953](https://doi.org/10.1016/j.jallcom.2026.187953)

官方补充材料S3(b)(c)的器件标签与图注对应关系颠倒：图注与图内标签对β-Ga₂O₃器件和β-Ga₂O₃/SnO₂异质结器件给出相反对应。

### 已有公开讨论

第一篇电催化论文在PubPeer已有公开评论，内容涉及相关图像对照与比较方法：

[PubPeer公开讨论](https://pubpeer.com/publications/7F758ECDF84486D406C3F7ECD4F0B8)

---

## English

### Report downloads

- [English PDF](Wenlin-Feng-paper-analysis.en.pdf)

Both reports cover 12 papers, 28 numbered observations and 32 screenshots or comparison graphics. Author lists, source locations, screenshots and detailed explanations are provided in the PDFs.

### Overview

This repository documents image reuse, numerical inconsistencies, calculation discrepancies, formula errors and text-figure conflicts in 12 publications co-authored by Wenlin Feng.

Feng was identified as **Dean of the Graduate School, Chongqing University of Technology**, in a [CQNews report dated 10 July 2026](https://www.cqnews.net/web/content_1525082305975480320.html).

Two instances of image/plot reuse in an electrocatalysis paper form the principal basis of the research-integrity concerns presented here:

1. **The same embedded micrograph is assigned to different samples and reaction conditions.** Supplementary S15(a) represents the sample without the pi suffix after 2 h hydrogen evolution reaction (HER), whereas S32(b) represents the pi sample after 2 h oxygen evolution reaction (OER). The electron micrographs embedded in the EDS windows show the same irregular texture and spatial arrangement. Registration after excluding text and scale bars gives a pixel correlation coefficient of 0.998938 in the overlapping region.

2. **Three P 2p plotting polylines have identical coordinates before and after HER.** S6 represents the pre-reaction state, while S20 represents the state after 2 h HER. The three corresponding EMF polylines contain 181, 182 and 181 vertices, respectively. All 544 corresponding x/y coordinates are identical, with a maximum coordinate difference of zero.

[Official supplementary material](https://ars.els-cdn.com/content/image/1-s2.0-S0021979723022907-mmc1.docx)

The 544 points are vertices of published drawing objects, not raw instrument acquisition points. Registration and overlay graphics are comparisons. The separate local-correspondence lead recorded as report item 1.3 is not counted as a third confirmed instance of reuse.

### The 12 papers and principal observations

#### 01. Triggering efficient reconstructions of Co/Fe dual-metal incorporated Ni hydroxide by phosphate additives for electrochemical hydrogen and oxygen evolutions

DOI: [10.1016/j.jcis.2023.11.167](https://doi.org/10.1016/j.jcis.2023.11.167)

All 544 vertices of three P 2p plotting polylines match exactly between the pre-reaction and post-HER figures. An embedded electron micrograph is also reused under different sample and HER/OER labels.

#### 02. ZnO thin film-enhanced solar-blind ultraviolet photodetection in β-Ga2O3 and its application for highly sensitive albumin detection

DOI: [10.1016/j.jallcom.2026.189227](https://doi.org/10.1016/j.jallcom.2026.189227)

If the reported values describe the same test conditions, a responsivity of 0.55 A/W at 254 nm gives an external quantum efficiency of approximately 268.5%, whereas approximately 230% is reported elsewhere.

#### 03. Dual-channel fiber-optic biosensors based on LSPR and SPR for the trace detection of rabies virus

DOI: [10.1063/5.0253941](https://doi.org/10.1063/5.0253941)

Temperature sensitivity and test ranges conflict between the abstract, legend and fitted plot. Elemental weight percentages sum to 100.62%, versus the stated total of 100.00%. Further issues concern detection-limit dimensions, sensitivity units, and the concentration and added volume specified in the synthesis recipe.

#### 04. DBANN: Dual-Branch Attention Neural Networks with hierarchical spatiotemporal-perception for multi-node offshore wind power forecasting

DOI: [10.1016/j.energy.2025.137521](https://doi.org/10.1016/j.energy.2025.137521)

The definition of a Chebyshev polynomial of the first kind uses arcsin instead of arccos. The stated symmetric normalization and the element counts before and after reshaping are also inconsistent.

#### 05. Citric acid-tailored cadmium germanate nanoparticles: A real-time sensing platform for listeria monocytogenes monitoring

DOI: [10.1016/j.snb.2025.138391](https://doi.org/10.1016/j.snb.2025.138391)

The stated noise and slope give a recalculated detection limit of approximately 2.597 ppb, versus 2.766 ppb reported. Molecular assignments of adsorption energies conflict between the main-text figure and supplementary table. The printed calibration formula cannot represent concentrations below 2.18 ppm.

#### 06. Fabrication and Optoelectronic Properties of Advanced Quinary Amorphous Oxide Semiconductor InGaZnSnO Thin Film

DOI: [10.3390/ma18092090](https://doi.org/10.3390/ma18092090)

The reported carrier concentration and mobility give a recalculated resistivity of approximately 0.007896 Ω·cm, versus 0.0057 Ω·cm reported. Abstract transmittance and bandgap ranges do not encompass some main-text thickness-series values.

#### 07. High thermal conductivity in covalently bonded bi-layer honeycomb boron arsenide

DOI: [10.1016/j.mtphys.2021.100346](https://doi.org/10.1016/j.mtphys.2021.100346)

The first two mean-free-path values in Table 3 are interchanged relative to recalculation: approximately 214.6 nm and 226.0 nm are obtained, while 226.0 nm and 214.6 nm are listed. Unit-cell atom counts and phonon-branch counts also conflict.

#### 08. Large-area black phosphorus/perylene-3,4,9,10-tetracarboxylic dianhydride surface charge transfer doped flexible photodetector

DOI: [10.1016/j.sna.2025.116903](https://doi.org/10.1016/j.sna.2025.116903)

The text describes p-type doping while the diagram is labelled n-doping. Different response times are given while explicitly referring to the same panel. Additional issues concern an I-V axis label, binding-energy direction and panel references.

#### 09. Acoustic-Focusing Membrane-Free Fiber-Optic Fabry-Pérot Sensor for Broadband High-Fidelity Partial Discharge Detection

DOI: [10.1109/JSEN.2026.3708883](https://doi.org/10.1109/JSEN.2026.3708883)

With R₂ fixed at 0.97, the printed Equation 6 gives a visibility of approximately 0.0340 at R₁ = 0.20 and a visibility of 1 at R₁ = 0.97. This expression does not support the claimed optimal first-surface reflectivity of approximately 20%.

#### 10. Electrocatalytic oxygen evolution activities of metal chalcogenides and phosphides: Fundamentals, origins, and future strategies

DOI: [10.1016/j.jechem.2023.01.062](https://doi.org/10.1016/j.jechem.2023.01.062)

The overall alkaline reaction has an incorrect electron count, and another reaction equation fails to conserve H and O atoms. The printed kinetic expression lacks the exponential term needed to support the subsequent logarithmic Tafel relationship.

#### 11. Synthesis of thermally stable Cu3SbS4 thin films with high charge density: Doping of Sb atoms in hexagonal Cu9S5 close-packed planes

DOI: [10.1016/j.apsusc.2024.162123](https://doi.org/10.1016/j.apsusc.2024.162123)

Two passages reverse the Cu 2p spin-orbit assignments. One assigns the lower-binding-energy peak to 2p₁/₂ and the higher-binding-energy peak to 2p₃/₂; another gives the opposite assignments.

#### 12. High-performance solar-blind ultraviolet photodetector based on β-Ga2O3/SnO2 heterojunction and its corona discharge detection performance

DOI: [10.1016/j.jallcom.2026.187953](https://doi.org/10.1016/j.jallcom.2026.187953)

In the official Supporting Information, the device labels in S3(b,c) are reversed relative to the caption. The panel labels and caption give opposite assignments for the β-Ga₂O₃ device and β-Ga₂O₃/SnO₂ heterojunction device.

### Existing public discussion

Paper 01 has an existing PubPeer discussion concerning the image comparisons and comparison methods:

[PubPeer discussion](https://pubpeer.com/publications/7F758ECDF84486D406C3F7ECD4F0B8)
