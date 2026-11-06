# Hall Effect Virtual Laboratory

A self-contained, offline-capable HTML application for an educational Hall-effect experiment.

## Run locally
Open `index.html` in any modern browser. No installation, internet connection or backend is required.

## Publish on GitHub Pages
1. Create a repository (for example `hall-effect-virtual-lab`).
2. Upload `index.html` to the repository root.
3. Go to Settings > Pages > Build and deployment, choose **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. Open the GitHub Pages URL displayed in the Pages settings.

## Experiment
- Adjust sample current and magnetic field.
- Record readings at positive and negative field polarity.
- Collect at least two different field magnitudes at a common current (more are recommended).
- Observe the corrected Hall-voltage graph and fitted slope.
- Calculate Hall coefficient, carrier density, resistivity and mobility.
- Export a CSV observation table.

## Physics and teaching assumptions
The virtual n-type specimen has carrier density 2.0 × 10^22 m^-3 and mobility 0.12 m²/(V·s). Thickness 0.50 mm, width 5.00 mm, length 10.0 mm. Single-carrier Drude relations and Hall factor 1 are assumed. A small fixed offset and deterministic variation are added to meter readings. This is a model, not real laboratory instrumentation.
