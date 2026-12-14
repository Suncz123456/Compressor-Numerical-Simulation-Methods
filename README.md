# 压缩机数值模拟方法

**Numerical Simulation Methods for Compressors**
结构构成 · 型线生成 · 数值计算 · 性能仿真

**孙崇洲 · AI 著** ｜ 2026 年 12 月第 1 版 ｜ 569 页

---

## 这是一本什么书

这是一本关于"算"出来的压缩机的书。它按压缩机类型分章，每一章都沿同一条线索展开：从工程现场的**问题**出发，讲清**结构构成与工作过程**，再进入**几何/型线生成方法**，然后给出**数学模型**（零维分腔、一维流道、三维 CFD 与多物理场），最后落到**性能仿真算例、校核与工程判据**。

本书试图回答三个问题：

1. 不同压缩机究竟该用哪种数值模型？
2. 这些模型从哪里来、假设了什么？
3. 结果又该怎样判断可信？

写作上采取"三层递进"：先给物理图像与工程直觉，再给数学表述与推导要点，最后给数值实现的关键细节与常见陷阱。读第一层可以理解模型在做什么；读到第三层，应当能够独立复现。

## 内容规模

| 页数 | 正文汉字 | 公式 | 插图 | 表格 | 参考文献 |
|---:|---:|---:|---:|---:|---:|
| 569 | 24.6 万 | 437 | 120 | 83 | 138 |

- 开本 185 mm × 260 mm（16 开），提供成品 PDF 与可编辑 Word 两种版本
- 公式为 **Word 原生 OMML**，在 Word 中可直接编辑
- 全部插图由脚本参数化计算生成，书中数据与图形可复现
- 全书使用统一算例集（算例 A～E）与统一的符号表、术语中英对照表
- 参考文献 138 条，按章末 GB/T 7714-2015 顺序编码制编号

## 全书结构

- **第一篇　总论与方法论基础**（第 1～4 章）：绪论与知识谱系、热力学与工质物性、数值方法基础、实验/相似理论与模型标定
- **第二篇　容积式压缩机**（第 5～12 章）：往复活塞、滚动转子、涡旋、双螺杆、单螺杆、滑片/液环/干式真空泵、罗茨与爪式、特种容积式
- **第三篇　速度式压缩机**（第 13～15 章）：离心、轴流、混流与透平膨胀机
- **第四篇　共性物理场与工程化**（第 16～19 章）：泄漏/间隙流动与润滑油、传热与热变形、气动噪声与振动、多目标优化/代理模型与数字孪生

<details>
<summary>展开完整目录</summary>

1. 第 1 章　绪论：压缩机数值模拟的知识谱系
2. 第 2 章　压缩机热力学与工质物性基础
3. 第 3 章　数值方法基础：从守恒方程到可算的模型
4. 第 4 章　实验、相似理论与模型标定
5. 第 5 章　往复活塞式压缩机
6. 第 6 章　滚动转子式压缩机
7. 第 7 章　涡旋式压缩机
8. 第 8 章　双螺杆式压缩机
9. 第 9 章　单螺杆式压缩机
10. 第 10 章　滑片式、液环式与干式真空泵
11. 第 11 章　罗茨鼓风机与爪式压缩机
12. 第 12 章　特种容积式压缩机
13. 第 13 章　离心式压缩机
14. 第 14 章　轴流式压缩机
15. 第 15 章　混流式压缩机与透平膨胀机
16. 第 16 章　泄漏、间隙流动与润滑油系统
17. 第 17 章　传热、热变形与固-流-热耦合
18. 第 18 章　气动噪声与振动数值模拟
19. 第 19 章　多目标优化、代理模型与数字孪生
- 附录 A　常用工质物性数据与调用（CoolProp 实算）
- 附录 B　型线方程与齿间容积计算汇编
- 附录 C　典型算例参数设置模板
- 附录 D　中英文术语对照

</details>

## 适合谁读

压缩机、制冷低温、动力工程与流体机械方向的研究生，以及相关领域的工程技术人员。

建议阅读路线：第 1～4 章通读，建立模型谱系与数值方法基础；随后按研究对象选读相应章节；第 16～19 章讨论各类压缩机共有的物理场与工程化问题，可在需要时查阅。

## 文件与下载

| 文件 | 说明 |
| --- | --- |
| [压缩机数值模拟方法_孙崇洲_AI_2026-12.pdf](压缩机数值模拟方法_孙崇洲_AI_2026-12.pdf) | 成品排版稿，569 页，16 开，带版权水印与权限保护 |
| [压缩机数值模拟方法_孙崇洲_AI_2026-12.docx](压缩机数值模拟方法_孙崇洲_AI_2026-12.docx) | 可编辑 Word 版，公式为原生 OMML |

## 关于 AI 的参与

本书由孙崇洲与 AI 协同完成：AI 参与了文献梳理、公式推导核对、算例计算、插图绘制与初稿撰写；孙崇洲负责全书架构设计、技术路线判断、逐章审校与最终定稿。凡书中出现的模型假设、数据与结论，均经作者逐条核对；随书脚本可复现全部插图与算例。

## 版权

© 2026 孙崇洲 · AI。保留所有权利。未经作者书面许可，不得复制、修改、再分发或用于商业用途。PDF 版带权限保护：允许打印与辅助阅读，限制复制、修改与注释。

---

## English overview

**Numerical Simulation Methods for Compressors: Structure, Profile Generation, Computation and Performance Prediction**
by Chongzhou Sun (with AI assistance) — December 2026, 569 pages.

A reference work on numerical methods for compressors. Organized by machine type, each chapter moves from engineering problems to machine structure and working process, profile/geometry generation, mathematical models (lumped-parameter chamber models, 1-D flow models, 3-D CFD and multi-physics), and finally to performance simulation cases, validation and engineering criteria. It answers three questions: Which numerical model fits which compressor? Where do the models come from and what do they assume? How trustworthy are the results?

- 437 equations, 120 computed figures, 83 tables, 138 references
- Positive-displacement compressors (reciprocating, rolling-piston, scroll, twin/single screw, sliding-vane, liquid-ring, dry vacuum pumps, Roots, claw, special types)
- Dynamic compressors (centrifugal, axial, mixed-flow and turbo-expanders)
- Cross-cutting physics and engineering: leakage and lubrication, heat transfer and thermal deformation, aeroacoustics and vibration, multi-objective optimization, surrogate models and digital twins
- Four appendices: fluid property data (CoolProp), profile equations, case-parameter templates, bilingual glossary

This repository hosts the PDF and editable DOCX versions. © 2026 Chongzhou Sun & AI. All rights reserved.
