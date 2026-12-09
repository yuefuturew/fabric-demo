# Garment Edit — interactive studio

**Live site: https://yuefuturew.github.io/fabric-demo/**

Companion interactive figures for *Learning to Initialize Simulation-Based Garment Panel Editing*.

The home page is the **Learned-initialization studio**: sculpt a target boundary on the dressed figure — a skirt
**hemline**, or a shirt **neckline and hem** — and the trained RBF kernel-ridge model predicts the sewing-pattern edit
that produces it, **live in the browser, with no cloth simulation and no precomputed grid**. That is the paper's learned
*initializer*. Beside it, a **precomputed** gallery reports real full-pipeline runs where the slow black-box simulation
correction refines each start (learned / neutral / retrieval / local-linear) to the final garment. The 3-D figure is a
fast geometric preview of the predicted edit, not online cloth simulation.

Other interactive figures are linked from the footer / [`all.html`](https://yuefuturew.github.io/fabric-demo/all.html):

- **Garment editing studio (grid-snap)** — [`studio/`](https://yuefuturew.github.io/fabric-demo/studio/): the earlier
  studio, where each drag snaps to the nearest precomputed cloth drape.
- **Edit pipeline 3D**, **Sleeved shirt edit 3D**, **Sleeved shirt studio**, **Skirt fit studio**, **Hem predictor**.

Static, self-contained pages (three.js from a CDN), hosted with GitHub Pages.
