# Benjamin Ruby — Thermodynamic Epistemologist, Independent Researcher & Commercial Operations

Repository and documentation for **benjaminruby.com**, the personal research hub, public works archive, and interactive tools of **Benjamin Ruby** (ORCID: `0009-0005-4568-8800`), based in Columbus, Ohio.

## Overview

This project pairs formal modeling in computational cognitive science, active inference, thermodynamic epistemology, and analytic epistemology with day-to-day field and commercial operations in Columbus, Ohio.

- **Research Focus:** Active inference and the Free Energy Principle (FEP), prefrontal metabolic states and the Thermodynamic State-Space Model (TSSM), doxastic states and agnosticism, and phase collapse / polarization under bounded energy.
- **Featured Newest Preprint (Dec 5, 2026):** *Decay Sensitivity of Residual Cost Hysteresis in OpenNeuro ds004917 Across fMRI and EEG-TMS Cohorts*
  - **Figshare DOI:** `10.6084/m9.figshare.35233324`
  - **Zenodo Record:** `24875406`
  - **Key Findings ($\delta \in [0.10, 0.90]$, pure-risk post-warmup trials `trial_num > 5`, $N = 53$ subjects / $7,185$ valid trials / $3,318$ filtered sweep trials):**
    - **Sample Accounting:** Evaluates **fMRI** ($n_{\text{obs}} = 608$, $n_{\text{subs}} = 38$) and **EEG-TMS** ($n_{\text{obs}} = 2,710$, $n_{\text{subs}} = 24$) across a nine-point recovery decay grid ($\delta \in \{0.10, 0.20, 0.35, 0.50, 0.60, 0.65, 0.70, 0.80, 0.90\}$).
    - **Crossover & Diverging Standardized Trajectories:** Cohorts cross near $\delta \approx 0.35$ and diverge in standardized effect size ($\text{ms per }+1\text{ SD}$ residual cost). **fMRI** rises monotonically from $100.97\text{ ms}$ ($\delta = 0.10$) to $221.73\text{ ms}$ ($\delta = 0.90$), while **EEG-TMS** declines from $111.62\text{ ms}$ ($\delta = 0.10$) to $14.25\text{ ms}$ ($\delta = 0.90$).
    - **Test Statistics & Variance Boundary Shifts:** In **fMRI**, mixed-effects test statistics rise from $z = 2.3121$ ($p = 0.0208$, $\delta = 0.10$) to a peak of $3.0201$ ($p = 0.0025$, $\delta = 0.70$), remaining above $|z| = 2.58$ across $\delta \in [0.50, 0.90]$ with positive random-intercept variance ($\sigma^2 \approx 3.08 \times 10^5$) throughout. In **EEG-TMS**, test statistics stay above $|z| = 2.58$ through $\delta = 0.70$ (peaking at $3.7177$, $p = 0.0002$ at $\delta = 0.20$; $2.6880$, $p = 0.0072$ at $\delta = 0.70$) before dropping to $1.9296$ ($p = 0.0537$, $\delta = 0.80$) and $0.8849$ ($p = 0.3762$, $\delta = 0.90$), with zero-boundary random-intercept variance ($\sigma^2 = 0.0000$, `near_boundary_var = True`) across $\delta \in [0.10, 0.80]$ before lifting off to $132,257.60$ at $\delta = 0.90$.

## Public Works Archive (12 Open Works)

The site indexes **12 open works** (**10 preprints** and **2 software releases**) with search, type and topic filtering, sorting, Quick Scan vs. Academic View toggle, and APA / BibTeX citation copying:

1. **Decay Sensitivity of Residual Cost Hysteresis in OpenNeuro ds004917 Across fMRI and EEG-TMS Cohorts** (Preprint, Dec 5, 2026) — `10.6084/m9.figshare.35233324` / Zenodo `24875406`
2. **The Agnostic's Wager: Epistemic Honesty, Thermodynamic Control Costs, and Decision Theory Under Bounded Rationality** (Preprint, Nov 30, 2026) — `10.6084/m9.figshare.35147710`
3. **Metabolic Phase Collapse in High-Stakes Sequential Judgment: Reconciling Decision Fatigue, Bottleneck Diagnostics, and Circuit Breakers via the Thermodynamic State-Space Model (TSSM)** (Preprint, Nov 25, 2026) — `10.5281/zenodo.24541911`
4. **The Agnostic's Burden... What It Actually Takes to Refuse a Side on Facebook...: A Philosophical, Socio-Epistemic, and Neuroepistemological Taxonomy of Agnosticism, Implicit Atheism, and Explicit Atheism** (Preprint, Nov 25, 2026) — `10.5281/zenodo.24521735`
5. **A Hierarchical Thermodynamic Taxonomy of Doxastic States: An Active Inference Model, Neuro-Computational Opportunity Cost Architecture, and EEG-fMRI Fusion Paradigm** (Preprint, Nov 22, 2026) — `10.5281/zenodo.23205655`
6. **TSSM-FCABP: Forced-Choice Asymmetric Betting Paradigm and Thermodynamic State-Space Model** (Software, Nov 22, 2026) — `10.5281/zenodo.24433514`
7. **The Cost of Equanimity: Why Consciousness Cannot Outrun the Physics of the Brain** (Preprint, Nov 22, 2026) — `10.5281/zenodo.24430724`
8. **Thermodynamic Unification of Propositional Belief Evaluation: Subsuming Content-Independent fMRI Signatures Under Metabolic Active Inference** (Preprint, Nov 21, 2026) — `10.5281/zenodo.24425421`
9. **TSSM Core (v0.2.0): Digital Polarization and Dynamic Reserve Bifurcation Solver** (Software, Nov 21, 2026) — `10.5281/zenodo.24347540`
10. **Metabolic Bottlenecks in the Digital Public Square: A Thermodynamic Model of Online Polarization** (Preprint, Nov 21, 2026) — `10.5281/zenodo.24412080`
11. **Thermodynamic Boundaries of Metaphysics: Resolving Epicurean Theology and Simulation Teleology through the Thermodynamic State-Space Model** (Preprint, Nov 17, 2026) — `10.6084/m9.figshare.35044372`
12. **All Toads Are Frogs: The Metabolic Architecture of Belief and the Erasure of Agnosticism** (Preprint, Nov 14, 2026) — `10.5281/zenodo.24214985`

## Interactive Features

- **TSSM Precision & Cost Explorer:** Adjust accumulated executive cost load ($C$), critical threshold ($C_{\text{crit}}$), and steepness ($\lambda$), test scenario presets, inspect exact $(C, \gamma(C))$ points, overlay trait profiles, and copy a snapshot takeaway.
- **Quick Stance Check:** Maps responses on evidence thresholds, debate engagement, and workload pace to doxastic stances and recommended papers.
- **Thematic Thread Jumpers:** Filter the archive directly by *Agnosticism*, *Polarization*, *TSSM*, *Active Inference*, or *Metabolic* themes.

## Operations & Ventures (Columbus, Ohio)

- **Ruby Home and Hauling Services, Inc. (Est. 2012):** Hauling, property clearing, and operational field services in Columbus, Ohio.
- **Ben and Bri's Black RAVE Boutique LLC (`BenandBriBoutique`):** Curated vintage tools, precision instruments, electronics, analog media, and books on Etsy.

## Links

- **Website:** [benjaminruby.com](https://benjaminruby.com/)
- **ORCID:** [0009-0005-4568-8800](https://orcid.org/0009-0005-4568-8800)
- **PhilPeople:** [ben-ruby](https://philpeople.org/profiles/ben-ruby)
- **GitHub:** [tssm-fcabp-experiment](https://github.com/benrubixcubed/tssm-fcabp-experiment)
- **LinkedIn:** [Benjamin Ruby](https://www.linkedin.com/in/benjamin-ruby-4344b090)
- **Etsy:** [BenandBriBoutique](https://www.etsy.com/shop/BenandBriBoutique)
- **Cash App (Optional Tip Jar):** `$benrubixcubed`
