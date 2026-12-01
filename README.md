# Benjamin Ruby — Public Archive, TSSM Explorer & Operations Hub

This repository contains the static site (`index.html`) for **Benjamin Ruby**, independent researcher in thermodynamic epistemology, active inference, and bounded rationality, as well as commercial operations manager in Columbus, Ohio.

## What Is Included in `index.html`

- **Research & Theoretical Focus:** Overview of Active Inference / Free Energy Principle (FEP), Prefrontal Metabolic States & the Thermodynamic State-Space Model (TSSM), field notes on nuance and energetic cost, and *Figure 1: Non-Linear Phase Collapse Dynamics*.
- **Public Works & Archive (11 Works):** Filterable and searchable archive of 9 preprints and 2 software releases across Figshare and Zenodo, with:
  - Type filters (`All`, `Preprints`, `Software`) and topic chips (`Agnosticism`, `Polarization`, `TSSM`, `Active Inference`, `Metabolic`)
  - Instant search, sorting (`Newest First`, `Oldest First`, `Title A–Z`), and a `Quick Scan` / `Academic View` toggle for expanding paper overviews
  - One-click citation copying in **APA** and **BibTeX** formats
  - URL query-state synchronization for shareable filter and simulation states
- **Business Ventures, Advisory & Operations:** Summary of *Ruby Home and Hauling Services, Inc.* (est. 2012, Columbus, OH), *Ben and Bri's Black RAVE Boutique LLC* (`BenandBriBoutique` on Etsy), workload/bottleneck discussions, and talks/debates.
- **Interactive Models & Explorers:**
  - **TSSM Precision & Cost Explorer:** Interactive logistic curve $\gamma(C) = \frac{1}{1 + \exp(\lambda (C - C_{\text{crit}}))}$ with scenario presets, trait profiles (*Healthy Control*, *Clinical Burnout*, *MDD Profile*), custom $C_{\text{crit}}$ and $\lambda$ sliders, 3-profile overlay, hover inspection, and takeaway copying.
  - **Quick Check: Where Does Your Stance Land?:** Interactive doxastic stance check mapping evidence handling, debate posture, and workload load to related reading.
  - **Thematic Threads:** Quick archive jumps for *Doxastic States & Agnosticism*, *Phase Collapse & Polarization*, and *Executable Simulation & Wagers*.

## Configuring the Site-Wide Visitor Counter

The `#site-views-val` metric pill in the hero header supports a live site-wide JSON/REST counter endpoint:

1. Set `data-counter-url="https://your-counter-endpoint"` on `#site-views-val`, **or** define `window.BENRUBY_COUNTER_URL = "https://your-counter-endpoint"` before the inline script executes.
2. On a visitor's first load in a browser session (`sessionStorage`), the script sends a `POST` request to increment and fetch the count; subsequent reloads in the same session send a `GET` request.
3. Response parsing checks for `count`, `value`, or `data.up_count` and updates the label to **Site Page Loads**.
4. If no endpoint is configured or the request fails/is blocked, the counter gracefully falls back to a local `localStorage` visit count labeled **Browser Visits (Fallback)**.

## Local Preview & Deployment

Because `index.html` is self-contained (with Google Fonts, OpenGraph/JSON-LD metadata, and client-side JavaScript), you can open it directly in a browser or serve the folder with any static web server:

```bash
python3 -m http.server 8000
```

Make sure image assets referenced by `index.html` (`Screenshot_20261125-183305_Photos~2.jpg` and `Figure_1_Phase_Collapse (1).png`) are placed alongside `index.html` when publishing.
