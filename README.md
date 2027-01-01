# Shed Plans

This repository contains the build plan for a modular 8′ × 4′ shed/chicken coop, including dimensioned elevations, a roof plan, framing and material details, optional door and clear-panel modules, and a materials estimate.

## View the plan

[Open the shed plan on GitHub Pages](https://enfcyco.github.io/shed-plans/)

The site is published from `index.html` and the reference photos in this repository.

## Enable GitHub Pages

The repository includes a GitHub Actions workflow that publishes the site whenever changes are pushed to `main`. To enable it:

1. Open the repository’s **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Merge the Pages setup pull request into `main`. The **Deploy GitHub Pages** workflow will run automatically. If needed, start it from **Actions → Deploy GitHub Pages → Run workflow**.
4. Once the workflow succeeds, open the Pages link above. Future pushes to `main` publish updates automatically.

## Files

- `index.html` — the shed plan, drawings, and add-on links.
- `nesting-box.html` — concept dimensions and layout for the triple nest box add-on.
- `IMG_*.jpeg` — reference photos used by the plan.
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow.
