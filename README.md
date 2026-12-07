# Benjamin Ruby — Website & Interactive Research Explorer (`benjaminruby.com`)

Single-file web application (`index.html`) serving the research overview, empirical TSSM notes, interactive parameter explorers, doxastic stance tools, public works archive, and total visits counter for **Benjamin Ruby** (Thermodynamic Epistemologist, Independent Researcher, and Commercial Operations Manager in Columbus, Ohio; ORCID: `0009-0005-4568-8800`).

## Repository & Hosting Overview

- **Live Custom Domain:** `https://benjaminruby.com/` (configured via `CNAME` and GitHub Pages custom domain settings)
- **GitHub Pages Host:** `https://benrubuxcubed.github.io/` (published from the `main` branch of the repository)
- **Primary File:** `index.html` (self-contained HTML, CSS, and vanilla JavaScript)
- **Figure & Media Assets:** Local image files referenced alongside `index.html` (such as `download (4).png`, `Figure_1_Phase_Collapse (1).png`, `Figure1_TSSM_Unified_Metabolic_Cascade.png`, `Figure2_TSSM_Empirical_Phase_Collapse (2).png`, and `Screenshot_20261206-000609_Cash App.png`)

## Sections & Interactive Features

1. **Header & Guided Tour:**
   - Light/dark theme switcher (`Switch Theme`).
   - Guided 6-step walkthrough (`Guided Tour`) with progress persisted in `localStorage` under `br_guided_tour_step`.
   - Direct links to ORCID, GitHub (`v1.1.6`), the TSSM Streamlit app, and `#personal-story-section`.
2. **Biography & Repositories:** Overview of research focus areas and links to PhilArchive, PhilPeople, OSF, Zenodo, Figshare, and the Etsy shop (`BenandBriBoutique`).
3. **Plain-English TSSM Summary:** Plain-language overview of empirical findings across OpenNeuro cohorts (`ds004873` and `ds008786`) and implications for the Thermodynamic State-Space Model (TSSM).
4. **Figures & `ds004917` Sweep Inspector:** Interactive sliders (`input` and `change` events) for **Decay Rate (`k`)** and **Metabolic Budget** computing a **Residual Hysteresis Index**, paired with figure cards.
5. **TSSM Precision Explorer:** Interactive slider (`input` and `change` events) for **Cognitive Integration (`C`)** that updates the readout (`γ(C)`), SVG curve, and plotted marker.
6. **Doxastic Mapper & Stance Check Receipt:**
   - 3-question stance classifier (`Classify Doxastic State`).
   - Timestamped stance check receipt generator (`Generate Receipt`) including claim, confidence percentage, and ORCID.
7. **Public Works Archive:** Searchable, filterable (`All Works`, `TSSM & Active Inference`, `ds004917 & Neuro`, `Epistemology & Doxastic States`), and sortable list of papers, preprints, and tools—including *Integrated Neuroepistemological & Bioenergetic Compendium* (`10.6084/m9.figshare.35238643`)—with one-click **Copy APA** and **Copy BibTeX** citation output.
8. **Pushbacks, Peer Review, Ventures & Personal Context:** Notes on theoretical pushbacks, peer review status, governance direction (ITNE), Columbus operations/ventures, and personal context.
9. **Support & Visitor Counter:**
   - Cash App support link (`$benrubixcubed`) and QR display.
   - **Total Visits** display reading from CounterAPI v2 (`benrubixcubeds-team-6408` / `first-counter-6408` via `https://api.counterapi.dev/v2/benrubixcubeds-team-6408/first-counter-6408/up`).

## Updating & Deploying to GitHub Pages

1. Save your latest build (`index-v14.html`) as `index.html` in the root of the GitHub repository.
2. Commit or upload `index.html` and `README.md` to the `main` branch along with any referenced image files in the repository root.
3. Check the repository's **Actions** or **Activity** tab until the latest GitHub Pages build finishes.
4. Open `https://benjaminruby.com/` (or `https://benrubuxcubed.github.io/`) in a fresh or private browser window to verify interactive controls, the updated compendium entry in the archive, and the total visits readout.
