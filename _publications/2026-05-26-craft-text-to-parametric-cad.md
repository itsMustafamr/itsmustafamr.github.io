---
title: "CRAFT: Corrective and Robust Multi-Agent Framework for Text-to-Parametric CAD"
collection: publications
category: conferences
permalink: /publication/2026-05-26-craft-text-to-parametric-cad
excerpt: 'CRAFT turns natural language into editable, parametric CAD by combining semantic understanding, parametric planning, compilation, rendering, self-correction, and component-level verification within a layered recovery process, using multi-view visual feedback to detect and repair geometric errors.'
date: 2026-05-26
venue: 'IEEE ICLAD 2026 (International Conference on LLM-Aided Design), Oral'
paperurl: 'https://ieeexplore.ieee.org/abstract/document/11768123'
slidesurl: 'https://docs.google.com/presentation/d/1NSe4Z8NGDvkqyn5Wd0xudYVhICpOyLB2/preview'
codeurl: 'https://github.com/idealab-isu/CRAFT'
projecturl: 'https://idealab-isu.github.io/CRAFT/'
share: false
---

Text-to-CAD generation has the potential to make mechanical CAD more accessible, but existing approaches face a trade-off between data dependence and output fidelity. CRAFT combines semantic understanding, parametric planning, compilation, rendering, self-correction, and component-level verification within a layered recovery process, using multi-view visual feedback to detect and repair geometric errors.

Across the NopSCADlib, ABC, and Slice-100K datasets, CRAFT produces models that stay genuinely editable — averaging **13.1 editable parameters per model** (compared to 0.1 for GPT-4o) with **66.8% symbolic-expression preservation** — while achieving a **0.2226 CLIP score** and a **95.11 FID score**.

**Project page:** [idealab-isu.github.io/CRAFT](https://idealab-isu.github.io/CRAFT/) &nbsp;·&nbsp; **Paper:** [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11768123) ([PDF](https://idealab-isu.github.io/CRAFT/static/pdfs/CRAFT_paper.pdf)) &nbsp;·&nbsp; **Code:** [idealab-isu/CRAFT](https://github.com/idealab-isu/CRAFT)

**Authors:** Mohammed Musthafa Rafi, Anushrut Jignasu, Mahdi Saraeian, Chinmay Hegde, Aditya Balu, Adarsh Krishnamurthy

**Keywords:** Text-to-CAD, Multi-Agent LLM Systems, Parametric CAD, Self-Correction, Visual Feedback, Program Synthesis
