# Physics Grain Growth - Article Summaries

Last updated: 2026-06-25

This note stores short summaries of the article PDFs in this folder. The focus is the physics needed for the meeting/thesis: grain growth mechanisms, normal vs abnormal growth, grain-boundary migration, driving forces, and what quantities may be useful for TEM video tracking.

## Quick Map

| Local file | Article |
| --- | --- |
| `1-s2.0-S2352847821000289-main.pdf` | Hu et al., "A general mechanism of grain growth - I. Theory", Journal of Materiomics, 2021 |
| `unified_theory_grain_growth_hu_2019.pdf` | Hu et al., "A unified theory of grain growth in polycrystalline materials", preprint/manuscript |
| `why_grain_growth_not_curvature_flow_qiu_2024.pdf` | Qiu et al., "Why Grain Growth is Not Curvature Flow", arXiv preprint |
| `Gerogia_tech_effect og temperature and stress on grain growth.pdf` | Yang et al., "Decoupling the effects of temperature and stress on grain growth in nanocrystalline Ni films", Acta Materialia, 2026 |
| `1998-8.pdf` | Gottstein, Molodov and Shvindlerman, "Grain Boundary Migration in Metals: Recent Developments", Interface Science, 1998 |
| `grain_growth_different_time_scales_barmak_2021.pdf` | Barmak et al., "Grain Growth and the Effect of Different Time Scales", arXiv, 2021 |
| `grain_boundary_migration_polycrystalline_alpha_fe_xu_2023.pdf` | Xu et al., "Grain boundary migration in polycrystalline alpha-Fe" |

---

## Hu et al. - A General Mechanism of Grain Growth - I. Theory (2021)

**Local file:** `1-s2.0-S2352847821000289-main.pdf`

**Citation:** Jianfeng Hu, Xianhao Wang, Junzhan Zhang, Jun Luo, Zhijun Zhang and Zhijian Shen, "A general mechanism of grain growth - I. Theory", *Journal of Materiomics* 7, 1007-1013, 2021. DOI: `10.1016/j.jmat.2021.02.007`.

**Short summary:**  
This paper proposes a general grain-boundary migration model that tries to explain normal grain growth (NGG), abnormal grain growth (AGG), and grain-growth stagnation (GGS) in one framework. The authors argue that classical models often assume a linear relation between grain-boundary migration rate and driving force, which mainly predicts normal growth. Their model adds grain-boundary features, grain size, and local grain-size distribution into the growth-rate expression.

**Key physics idea:**  
The growth behavior of an individual grain is controlled not only by its own size/curvature, but also by the boundary state and the local neighborhood. A central parameter is the effective grain-boundary step free energy. When this parameter approaches zero, the model corresponds to grain-boundary roughening and predicts a switch toward normal grain growth. When the migration rate becomes nonlinear, some grains become rapid-growth grains while others stagnate, giving abnormal grain growth.

**Useful for thesis:**  
This is useful for explaining why tracking individual grains matters. If AGG depends on local grain-size distribution and different growth rates among individual grains, then population averages alone can hide the mechanism. For TEM videos, this supports measuring individual grain histories, not only mean grain size.

**Possible slide use:**  
Use as a recent theoretical source after the classical Burke-Turnbull/Hillert/von Neumann-Mullins discussion.

---

## Hu et al. - A Unified Theory of Grain Growth in Polycrystalline Materials

**Local file:** `unified_theory_grain_growth_hu_2019.pdf`

**Citation:** Jianfeng Hu, Xianhao Wang, Junzhan Zhang, Zhijian Shen, Jun Luo and Jian Luo, "A unified theory of grain growth in polycrystalline materials", manuscript/preprint.

**Short summary:**  
This appears to be an earlier manuscript/preprint version of the Hu unified-theory work. It presents the same broad motivation: classical capillarity-based models explain normal grain growth better than abnormal or stagnant growth, and a more general model is needed. The paper argues that grain-boundary migration is generally nonlinear with respect to capillary driving force, but becomes the classical linear relation in a special limiting case.

**Key physics idea:**  
The model connects atomic-scale boundary migration with macroscopic grain-growth behavior. It treats normal, abnormal, and stagnant growth as different outcomes of the same basic mechanism, depending on grain-boundary features, grain size, and local distribution of neighboring grains.

**Useful for thesis:**  
Use this together with the 2021 Journal of Materiomics paper, but cite the published 2021 paper if possible. The preprint is still useful for understanding the model development and for tracing how the authors argue against purely classical linear-growth assumptions.

**Possible slide use:**  
Mention as background only; prefer the 2021 published version for formal citation.

---

## Qiu et al. - Why Grain Growth Is Not Curvature Flow

**Local file:** `why_grain_growth_not_curvature_flow_qiu_2024.pdf`

**Citation:** Caihao Qiu, David J. Srolovitz, Gregory S. Rohrer, Jian Han and Marco Salvalaglio, "Why Grain Growth is Not Curvature Flow", arXiv:2411.15983.

**Short summary:**  
This paper challenges the common assumption that grain growth is simply mean-curvature flow, where grain boundaries move toward their center of curvature with velocity proportional to curvature. The authors use large-scale phase-field simulations that include shear-coupled grain-boundary migration. They show that internal stresses generated by shear coupling can strongly reduce or destroy the simple correlation between boundary velocity and curvature.

**Key physics idea:**  
Classical curvature flow says boundary velocity is mainly controlled by local curvature. Qiu et al. argue that crystalline grain boundaries are not soap-film boundaries: boundary motion is coupled to shear deformation and internal stress. With shear coupling, some boundaries can migrate in ways that do not follow local mean curvature, including anti-curvature motion.

**Useful for thesis:**  
Very relevant for the "why tracking is difficult" and "connection to TEM video" parts. If boundary motion is not always locally curvature-driven, then a tracking/segmentation method should not assume smooth curvature flow as the only motion prior. This paper supports using data-driven tracking while still measuring physical quantities such as curvature, boundary velocity, topology, and grain-size evolution.

**Possible slide use:**  
Good for a "classical models are a baseline, not the whole story" slide.

---

## Yang et al. - Decoupling Temperature and Stress Effects in Nanocrystalline Ni Films (2026)

**Local file:** `Gerogia_tech_effect og temperature and stress on grain growth.pdf`

**Citation:** Yichen Yang, Yazhuo Liu, Ting Zhu, Olivier Pierron and Josh Kacher, "Decoupling the effects of temperature and stress on grain growth in nanocrystalline Ni films", *Acta Materialia* 313, 122305, 2026. DOI: `10.1016/j.actamat.2026.122305`.

**Short summary:**  
This paper studies grain growth in 100 nm-thick nanocrystalline Ni films using in situ TEM, MEMS tensile testing, and 4D-STEM orientation mapping. The authors decouple thermal annealing and mechanical loading to show that temperature-driven and stress-driven grain growth follow different pathways. They analyze more than 100,000 grains and emphasize grain-resolved statistics rather than only global mean values.

**Key physics idea:**  
Thermal annealing at high temperature drives conventional growth through surface-energy and grain-boundary-energy minimization and strengthens low-energy texture components. Mechanical loading at room temperature drives size-biased coarsening: larger grains preferentially grow because of grain-size-dependent yielding. At moderate temperature, stress assists thermally driven grain growth by helping boundaries overcome kinetic barriers and by promoting low-surface-energy orientations.

**Useful for thesis:**  
This is highly relevant because it is close to our data style: in situ TEM plus grain-scale evolution. It shows why individual grain tracking matters: global descriptors like mean grain size and bulk texture are not enough to capture growth selectivity. It also gives language for explaining how stress, temperature, texture, and initial microstructure influence grain growth.

**Possible slide use:**  
Use for recent experimental motivation and to justify grain-resolved tracking/statistics in TEM videos.

---

## Gottstein, Molodov and Shvindlerman - Grain Boundary Migration in Metals: Recent Developments (1998)

**Local file:** `1998-8.pdf`

**Citation:** Gunter Gottstein, Dmitri A. Molodov and Lasar S. Shvindlerman, "Grain Boundary Migration in Metals: Recent Developments", *Interface Science* 6, 7-22, 1998.

**Short summary:**  
This review discusses grain-boundary migration in metals, focusing on individual boundary mobility, misorientation dependence, impurity drag, and triple-junction motion. The authors emphasize that average grain-boundary mobility measured from polycrystals can hide large differences between individual boundaries. Boundary mobility depends on crystallography, impurity content, temperature, and driving pressure.

**Key physics idea:**  
The classical assumption that all boundaries behave similarly is too simple. Different grain boundaries can have different mobilities because of misorientation and boundary structure. Impurities can drag boundaries, and triple junctions can also act as kinetic obstacles. The paper highlights that early-stage grain growth can be controlled by triple-junction mobility, giving a different time dependence than ordinary boundary-mobility-controlled growth.

**Useful for thesis:**  
This is a strong source for explaining why grain-boundary tracking is physically meaningful. If different boundaries have different mobilities, then a computer vision model that only segments grains may not be enough; we may eventually want boundary motion, neighbor changes, and possibly topology/triple-junction information.

**Possible slide use:**  
Use for "grain-boundary migration is not one universal mobility" and "triple junctions may matter" slides.

---

## Barmak et al. - Grain Growth and the Effect of Different Time Scales (2021)

**Local file:** `grain_growth_different_time_scales_barmak_2021.pdf`

**Citation:** Katayun Barmak, Anastasia Dunca, Yekaterina Epshteyn, Chun Liu and Masashi Mizuno, "Grain Growth and the Effect of Different Time Scales", arXiv:2105.07255, 2021.

**Short summary:**  
This work studies grain-boundary network evolution using two mathematical/numerical models: one with curved grain boundaries and one vertex-style model without curvature. Both include dynamic lattice misorientations and triple-junction drag. The authors compare how different relaxation time scales affect energy decay, coarsening, grain-boundary character distribution, and thin-film grain-growth behavior.

**Key physics idea:**  
Grain growth depends on multiple time scales: curvature relaxation, triple-junction mobility, and misorientation/grain-rotation dynamics. A model that only moves boundaries by curvature can miss how triple junctions and anisotropic boundary energies influence network evolution. The paper also connects simulations to experimental thin-film grain growth and grain-boundary character distribution.

**Useful for thesis:**  
This is useful for explaining why tracking should include time-sequence information. The evolution is not just frame-by-frame segmentation; the grain-boundary network has dynamics, and triple junctions/neighborhoods can control how the system coarsens. For CV, this supports video-based tracking over independent image segmentation.

**Possible slide use:**  
Use for "time scales and topology matter" or "why sequences are useful" slides.

---

## Xu et al. - Grain Boundary Migration in Polycrystalline alpha-Fe

**Local file:** `grain_boundary_migration_polycrystalline_alpha_fe_xu_2023.pdf`

**Citation:** Zipeng Xu, Yu-Feng Shen, S. Kiana Naghibzadeh, Xiaoyao Peng, Vivekanand Muralikrishnan, S. Maddali, D. Menasche, Amanda R. Krause, Kaushik Dayal, Robert M. Suter and Gregory S. Rohrer, "Grain boundary migration in polycrystalline alpha-Fe".

**Short summary:**  
This paper uses high-energy X-ray diffraction microscopy to compare the alpha-Fe microstructure before and after annealing at 600 C. The authors measure areas, curvatures, energies, and velocities for about 40,000 grain boundaries. A key result is that boundary velocities are not well correlated with the usual assumed driving-force term based on mean boundary curvature times grain-boundary energy.

**Key physics idea:**  
Grain-boundary migration can involve both normal motion and lateral area changes. Low-energy boundaries tend to expand while high-energy boundaries shrink, reducing average boundary energy through grain-boundary replacement. This mechanism is not simply curvature driven, so it can disrupt the expected curvature-velocity relationship.

**Useful for thesis:**  
This is a useful bridge between grain-growth physics and what we may want to measure from images/videos. It supports measuring boundary motion, boundary replacement, and topology/neighborhood changes, not only grain area. It also reinforces the idea that simple curvature-flow assumptions may be too weak for real crystalline microstructures.

**Possible slide use:**  
Use together with Qiu et al. for "why grain growth is not always curvature flow" and "what people measure: boundary area, curvature, energy, velocity".

---

## Cross-Article Takeaways For The Thesis

- Classical grain-growth models are a necessary baseline, especially curvature/capillarity-driven growth and parabolic kinetics.
- Real grain growth is more complicated because boundary mobility, boundary character, solutes/impurities, stress, temperature, surface energy, local grain-size distribution, and triple junctions can all change the growth path.
- Normal grain growth is often population-level coarsening, but abnormal grain growth requires individual-grain histories because a few grains grow much faster than the rest.
- Recent experimental and simulation papers increasingly emphasize grain-resolved data, not only mean grain size.
- For our TEM video project, the physics points toward tracking grains as objects through time, measuring area/size changes, disappearance events, neighbor/topology changes, and possibly boundary velocities.
- A purely image-by-image segmentation approach may be insufficient if the research question is mechanism-focused rather than only "how many grains / what is average size?"
