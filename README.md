# Virtual Physics Laboratory — GC Kottayam

A collection of six browser-based physics experiments on semiconductor, dielectric and magnetic materials. The virtual laboratory is intended for physics practical learning, revision and demonstration.

**[Open the Virtual Physics Laboratory](index.html)**

When this repository is published using GitHub Pages, its `index.html` serves as the laboratory home page. Open the Pages deployment URL (available under **Settings → Pages**) to run the simulations rather than viewing their source files on GitHub.

## Experiments

| No. | Experiment | HTML file |
| --- | --- | --- |
| 1 | Hall Effect | [`hall_effect.html`](hall_effect.html) |
| 2 | Determination of e/k of Silicon | [`e_k_silicon.html`](e_k_silicon.html) |
| 3 | Determination of Band Gap of a Semiconductor by Four Probe Method | [`four_probe_band_gap.html`](four_probe_band_gap.html) |
| 4 | Study of the Temperature Dependence of Dielectric Constant of a Ceramic Capacitor and Verification of Curie–Weiss Law | [`dielectric_curie_weiss.html`](dielectric_curie_weiss.html) |
| 5 | Study of the Variation of Photoconductivity of a Semiconductor with Light Intensity/Wavelength | [`photoconductivity.html`](photoconductivity.html) |
| 6 | Drawing the Hysteresis Curve (B–H Curve) of a Ferromagnetic Material and Determination of Coercivity | [`bh_curve.html`](bh_curve.html) |

## Features

- Brief theory, relevant equations and step-by-step experimental procedures.
- Interactive virtual apparatus with adjustable experimental parameters and live readings.
- Observation tables, graphs and analysis tools.
- Student calculation checks, teacher reference values and CSV export.
- Responsive, self-contained HTML pages using HTML, CSS and JavaScript, with no login, server-side software or external libraries required.
- Offline use when the HTML files are downloaded together.

## How to use

1. Open the laboratory home page and select an experiment.
2. Read the aim, brief theory and procedure.
3. Adjust the virtual controls and record readings as instructed.
4. Analyze the graph, perform calculations and check your results.
5. Export observations if required. Use the browser's Back button to return to the home page.

## Repository structure

Keep the following files in the same directory (typically the repository root). File names are case-sensitive on GitHub Pages.

```text
├── index.html
├── README.md
├── hall_effect.html
├── e_k_silicon.html
├── four_probe_band_gap.html
├── dielectric_curie_weiss.html
├── photoconductivity.html
└── bh_curve.html
```

## Run locally

Download or clone the repository, keep the HTML files together, and open `index.html` in a modern web browser. No installation or internet connection is needed for local use.

## Publish with GitHub Pages

If GitHub Pages is already enabled, replace the old `index.html` with the new laboratory home page, add `README.md` and the six experiment files, and commit the changes to the existing publishing branch and folder.

For a new setup:

1. Upload all eight files to the repository root and commit them.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the branch containing the files (for example, `main`) and **/ (root)** as the folder, then select **Save**.
5. Use the deployment URL displayed in the Pages settings to open the laboratory.

If your repository already publishes from another directory, such as `/docs`, place all eight files in that directory instead (the repository README may also be kept at the repository root).

## Educational note

The experiments are virtual teaching simulations, not remotely operated physical instruments. Simulated readings and model constants may differ from measurements obtained with real samples and laboratory equipment. They are intended to support understanding of experimental principles, data analysis and physical quantities.

---

**GC Kottayam · Virtual Physics Laboratory**
