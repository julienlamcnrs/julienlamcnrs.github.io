---
date: 2026-10-30
draft: false
toc:
  enable: false
---

Welcome! I am Julien Lam, a permanent CNRS researcher at the Unité Matériaux et Transformations (UMET) in Lille, with a background spanning Lyon, Bristol, Brussels and Toulouse. My research sits at the intersection of materials science, artificial intelligence and molecular simulation: I want to understand, and ultimately control, how nanocrystals nucleate and grow. Three themes structure my work.

{{< about-section title="Machine-learning interatomic potentials with PLIP" image="/images/2020/12/emstttgxuaesu4c.jpeg" caption="Related paper: Benoit *et al.*, MLST 2021" side="right" >}}
Simulating the birth of a crystal requires interatomic forces as accurate as quantum calculations, yet cheap enough for large systems and long times. Machine-learning interatomic potentials (MLIPs) offer this compromise, but their transferability to configurations absent from the training set remains a recurring concern.

We develop the **Physical LassoLars Interaction Potential (PLIP)**: a linearized MLIP built on physically motivated descriptors and fitted with a penalized regression, which lets us control the complexity of the model. Our first study on gold–iron nanoparticles showed that a more complex potential fits its training database better, but can overfit and lose accuracy on untrained structures such as Janus and core–shell orderings. We then applied PLIP to zinc oxide, where it remains predictive for untrained structures, and extended it into **PLIP+Q** with a scaled point-charge model for long-range electrostatics, which is needed, for example, to describe polar surfaces correctly.

**Key papers:** [MLST 2021](https://iopscience.iop.org/article/10.1088/2632-2153/abc9fd) · [J. Phys. Chem. C 2022](https://pubs.acs.org/doi/10.1021/acs.jpcc.2c06341) · [Phys. Rev. B 2023](https://journals.aps.org/prb/abstract/10.1103/PhysRevB.107.174106) · [npj Comput. Mater. 2024](https://doi.org/10.1038/s41524-024-01371-x) · [Book chapter 2022](https://www.sciencedirect.com/science/article/pii/B9780323900492000214)
{{< /about-section >}}

{{< about-section title="Rare-event sampling" image="/images/2026/01/graph2-w620.png" caption="Related paper: Wu *et al.*, Phys. Rev. Lett. 2026" side="left" >}}
Nucleation is a rare event: a long waiting time, set by a free-energy barrier, followed by a very short transition. Brute-force molecular dynamics rarely captures it under realistic conditions, so we rely on **enhanced and path sampling**: metadynamics, steered dynamics, committor analysis and aimless shooting (transition path sampling) to harvest ensembles of critical nuclei.

These tools let us ask precise questions. How does the cooling rate select the polymorph of a Ni₃Al nanoparticle, switching between two kinetic pathways? Which collective variables best track nucleation, and do two popular general-purpose choices agree? What do critical nuclei of gold, silver and iron look like? We found that they become smaller and move toward the surface as droplets shrink, surrounded by a more ordered liquid. And in a Lennard-Jones gas, we showed that critical liquid clusters nucleate at a density different from the macroscopic liquid, which led to a two-variable nucleation theory going beyond classical nucleation theory.

**Key papers:** [J. Phys. Chem. Lett. 2020](https://pubs.acs.org/doi/10.1021/acs.jpclett.0c02129) · [Phys. Rev. E 2023](https://journals.aps.org/pre/abstract/10.1103/PhysRevE.107.L012601) · [J. Chem. Phys. 2024](https://doi.org/10.1063/5.0200850) · [Phys. Rev. Lett. 2026](https://doi.org/10.1103/n3b1-tgjv)
{{< /about-section >}}

{{< about-section title="Nanoparticle crystallization simulations" image="/images/2024/07/image-w1024.png" caption="Related paper: Salazar *et al.*, npj Comput. Mater. 2024" side="right" >}}
Combining PLIP potentials with rare-event sampling lets us follow how nanoparticles actually crystallize. In zinc oxide nanoparticles, competing pathways emerge depending on the degree of supercooling: a multi-step route through a metastable crystal phase at high supercooling, and classical nucleation at moderate supercooling. Mimicking bottom-up synthesis with atom-by-atom deposition, we also showed that growth itself can induce a phase transition out of a metastable state.

We extend this approach to nanoalloys, such as Au–Ag particles studied together with gas-phase synthesis experiments, to the nucleation and growth of alloy, Janus and core–shell particles, and to the formation of carbon nanoparticles. Data-driven structural analysis, for instance Steinhardt Gaussian mixture analysis, supports this work by identifying crystal phases and defects in complex structures. The long-term goal is a predictive framework linking synthesis conditions to the final nanostructure.

**Key papers:** [npj Comput. Mater. 2024](https://doi.org/10.1038/s41524-024-01371-x) · [Nanoscale 2026](https://doi.org/10.1039/d5nr04147c) · [Nanoscale 2024](https://doi.org/10.1039/D3NR04471H) · [Phys. Chem. Chem. Phys. 2019](https://pubs.rsc.org/en/content/articlelanding/2019/cp/c9cp04231h) · [Carbon Trends 2023](https://doi.org/10.1016/j.cartre.2023.100268) · [Comput. Phys. Commun. 2025](https://doi.org/10.1016/j.cpc.2024.109480)
{{< /about-section >}}
