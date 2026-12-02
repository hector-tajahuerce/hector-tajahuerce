### Héctor Tajahuerce Alcalá

Brussels (ULB) · Valencia (UV) · Bilingual French / Spanish, English

Turning fragmented public, defense, and electoral datasets into reproducible data pipelines, out-of-sample validated models, and interactive decision tools.

---

#### Flagship Systems

**[escrutinio-espana](https://github.com/hector-tajahuerce/escrutinio-espana)** — Multi-level electoral intelligence & forecasting system ([Live Terminal](https://hector-tajahuerce.github.io/escrutinio-espana/))
- **Problem:** Translate noisy polling, demographic microdata, and multi-tier electoral rules into auditable seat forecasts and scenario simulations.
- **Data Pipeline:** Ingests `36,512` INE census sections, `8,135` SEPE municipal labor series, `542` Argos GVA municipalities (`2015–2023`), `681` national polls, and `40` regional polls across Spanish Congress (`350` seats / `52` provinces), Les Corts Valencianes (`99` seats / `5%` threshold), and the European Parliament (`61` MEPs).
- **Output & Verification:** Calibrated Structural + MRP + GBDT ensemble (`48/52` blind provincial accuracy, `2.03 pp` OOS MAE on 29-N 2026; `0.87 pp` OOS MAE in Les Corts), automated weekly GitHub Actions CI/CD, and an interactive zero-dependency ASCII/Braille web terminal.

**Defense & Policy Data Visualization Suite ([pruebaRstudio](https://github.com/hector-tajahuerce/pruebaRstudio))** — Quantitative analytics gallery ([Live Gallery](https://hector-tajahuerce.github.io/pruebaRstudio/))
- **Problem:** Synthesize long-horizon defense, arms transfer, and institutional datasets into reproducible publication-grade visuals.
- **Data Pipeline:** Automated R and Quarto pipeline (`88` distinct visualizations) spanning SIPRI international military expenditure (`1949–2025`), bilateral arms transfers (`2014–2025`), and Spanish `29-N 2026` electoral disproportionality.
- **Output & Verification:** `30` defense and security studies, `8` electoral mechanics analyses, and `50` macroeconomics, development, climate, and statistical method studies rendered reproducibly in Quarto.

**[neurobios](https://github.com/hector-tajahuerce/neurobios)** — Real-time WebGPU evolutionary neural simulation ([Live Simulation](https://hector-tajahuerce.github.io/neurobios/))
- **Problem:** Model multi-agent coevolution, recurrent neural control, and live speciation at interactive frame rates without server overhead.
- **Architecture:** Zero-dependency Structure-of-Arrays (`Float32Array`) and `O(N)` spatial-hash engine with WebGPU (`WGSL`) rendering running `12→8→5` recurrent neural networks at `60 FPS`.
- **Output & Verification:** Live phylogenetic cladogram, Lotka-Volterra population telemetry, and interactive synapse inspection with JSON genome export/import.

---

#### Public Policy & Institutional Decision Tools

| Project | Institutional Data & Analytical Focus | Access |
| :--- | :--- | :--- |
| **[presupuestos-espana](https://github.com/hector-tajahuerce/presupuestos-espana)** | Consolidated Spanish public expenditure breakdown (`€725B`, IGAE COFOG 2024) & personal tax contribution simulator | [Repository](https://github.com/hector-tajahuerce/presupuestos-espana) |
| **[cis-problemas-espana](https://github.com/hector-tajahuerce/cis-problemas-espana)** | 40-year longitudinal public opinion series from CIS barometers (`1985–2026`) | [Repository](https://github.com/hector-tajahuerce/cis-problemas-espana) |
| **[reforma-electoral-espana](https://github.com/hector-tajahuerce/reforma-electoral-espana)** | Institutional benchmark of 6 electoral systems on real `29-N 2026` votes (Gallagher LSq, Laakso-Taagepera ENP) | [Repository](https://github.com/hector-tajahuerce/reforma-electoral-espana) |
| **[vivienda-salarios-espana](https://github.com/hector-tajahuerce/vivienda-salarios-espana)** | Housing affordability effort model across Spain's 17 regions (INE 2024 Wages + MIVAU housing prices) | [Repository](https://github.com/hector-tajahuerce/vivienda-salarios-espana) |
| **[espana-vaciada](https://github.com/hector-tajahuerce/espana-vaciada)** | Provincial demographic & population density evolution across 52 provinces (INE Padrón `1996–2021` + IGN) | [Repository](https://github.com/hector-tajahuerce/espana-vaciada) |
| **[simulador-29n](https://github.com/hector-tajahuerce/simulador-29n)** | Counterfactual `29-N 2026` Congress seat simulator (vote transfers, coalitions, D'Hondt / Sainte-Laguë) | [Live App](https://hector-tajahuerce.github.io/simulador-29n/) |
| **[uv-simulator](https://github.com/hector-tajahuerce/uv-simulator)** | 1:1 3D campus digital twin built from OpenStreetMap geospatial geometry (`220` buildings, `884` paths/lanes, Three.js) | [Repository](https://github.com/hector-tajahuerce/uv-simulator) |

---

#### Domain Focus & Field Background

- **Quantitative Policy & Decision Systems:** Electoral mechanics, fiscal allocation, geospatial modeling, and longitudinal public datasets.
- **European Security & Disinformation:** FORTHEM Alliance / University of Latvia short-term mobility in Riga (April 2026), including institutional visits to the Latvian Ministry of Defence and Cabinet of Ministers.
- **Academic Track:** Double Degree in Sociology & Political Science / Public Administration, Universitat de València (`2023–2028`); Erasmus Exchange at Université Libre de Bruxelles (`ULB`, `2026–2027`).
- **Humanitarian & Stakeholder Outreach:** Outreach Representative at UNHCR (Valencia); bilingual French/Spanish education at Lycée Français International de Valence.

#### Stack & Languages

- **Technical:** Python (data pipelines, ensemble modeling, `pytest`), R & Quarto (`ggplot2`, SIPRI/statistical analytics), JavaScript (`WebGPU/WGSL`, `Three.js`, client-side simulation), GitHub Actions CI/CD
- **Languages:** French (native) · Spanish (native) · English (professional) · Valencian · Portuguese

---

[Portfolio & CV](https://hector-tajahuerce.github.io/portfolio/) · [Email](mailto:hector.tajahuerce@gmail.com)
