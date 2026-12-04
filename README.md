# alduston.github.io

Personal academic website. Plain HTML/CSS, no build step.

## Publish on GitHub Pages

Copy these updated files into the repository root, preserving their relative paths and the other
repository files (including `.nojekyll`), then commit and push to `main`.
Pages deploys from `main`, folder `/ (root)`; the site updates at https://alduston.github.io within a
minute or two.

Copying this folder over the old checkout does not delete files that are no longer here. Delete
these from the repository explicitly (`git rm`):

- the stale nested copy of the site in `alduston.github.io/` and the root-level `style.css`
  (every page loads `assets/style.css`);
- retired figures in `assets/img/`, if present: `gad_1d_progression.png`, `gad_darcy.png`, `gad_ess.png`,
  `gad_navier_stokes.png`, `gad_ns_pca.png`, `gad_acoustic_geometry.png`, `gad_gate_ablation.png`,
  `gad_mode_separation.png`, `gad_2d_benchmarks.png`, `lfgi_gate.png`, `lfgi_funnel_samples.png`,
  `lfgi_gmm24_samples.png`, `lfgi_score_rmse_sweep.png`, `lfgi_gate_error_t04.png`,
  `lfgi_gate_error_t08.png`, `lfgi_gate_error_t16.png`, `lfgi_darcy_density.png`, and `tsi_blend.png`.

## Structure

```
index.html        Home: bio, internship note, featured CSEM block, other projects, news
research.html     One section per project (CSEM first), figures, results, protocol notes
papers.html       Preprints and manuscripts in preparation, with BibTeX
cv.html           HTML CV (mirrors assets/Alois_Duston_CV.pdf)
assets/style.css
assets/img/       Figures, diagram, social preview card, portrait
tools/            plot_cifar_matched.py (CSEM results figure), plot_lfgi_density_error.py and
                  compute_lfgi_density_grid.py (LFGI density figure and its data)
```

## Current CIFAR-10 comparison (23 November 2026)

The homepage and research page use one architecture-matched comparison, averaged over development seeds 42 and 43:

| Method | Final CFG | Epoch-800 generation FID (mean ± sample SD) | Mean reconstruction FID |
|---|---:|---:|---:|
| Two-stage Tweedie, beta0=0.03 | 3.0 | 10.912353 ± 0.332405 | 4.533206 |
| Historical CSEM co-training | 2.5 | 8.672417 ± 0.078553 | 4.967020 |

The headline is the 20.5% reduction in raw generation FID. These are
architecture-matched, not exactly reconstruction-matched, development results.
Both regimes use the same flat VAE and width-384/depth-12 DiT architecture,
800 prior/joint epochs, 10,000 samples, Gaussian starts and RK4-20. The
two-stage pipeline additionally has 800 VAE-pretraining epochs.
The log-scale learning curves use only measured common CFG 2.5 evaluations,
with mean ± sample SD across the two seeds. A diamond denotes Tweedie's
optimized final evaluation at CFG 3.0; its intermediate CFG 3.0 curve is not available.

The plot has a new asset name to avoid reusing the cached historical figure. Reproduce it with:

```bash
python tools/plot_cifar_matched.py
```

Inputs are `assets/data/cifar_matched.csv` and `.json`; outputs are
`assets/img/csem_fid_cifar_matched.png` and `.svg`. The JSON retains exact endpoints,
protocol and source provenance. The homepage and research CIFAR stat tiles must be updated together.

The homepage also retains the preliminary, reconstruction-matched Fashion-MNIST seed-42
tile: two-stage Tweedie FID 4.454899 versus unrouted half-pressure CSEM FID 4.059285.
Relative to the measured reconstruction reference (2.315710), this is an 18.5% reduction in
the remaining FID gap. The historical Fashion-MNIST data and plotting scripts remain in the
source (`assets/data/fmnist_reconstruction_matched.csv` and `.json`); its learning curve is
replaced on the research page by the CIFAR-10 figure.

## Figures

- `csem_cotraining.svg`: architecture diagram drawn for the site. Its fonts are embedded and
  subset, so it renders the same inside `<img>` on every platform. Plain-text label edits work,
  but characters that were not in the original labels fall back to system fonts.
- `og_card.png`: the 1200×630 preview image that appears when the site is linked on LinkedIn,
  Slack, or email. It is a render of the diagram. Regenerate it if the diagram changes.
- `csem_fid_cifar_matched.png` / `.svg`: current measured two-seed CIFAR comparison (see above).
- `csem_fid_fmnist_matched.png` / `.svg`: historical comparison, retained as unused assets.
- `csem_fid_fmnist.png`: historical figure, retained as an unused asset.
Each project section is a short pitch: a few plain-language points, one or two figures from the
paper, and a sentence of headline results. Detailed tables stay in the papers.

- The displayed `gad_*.png` figures come from the GAD manuscript dated December 3, 2026
  (`GAD_LaTeX_Source/Figures/`), rasterized at approximately 1760 px wide for the project page:
  - `gad_round_schematic.png`: Fig. 1, `gad_round_schematic.pdf` (replaces the round-progression plot).
  - `gad_quake_geometry.png`: Fig. 7, `InverseRefactor/quake_geometry.pdf` (NUTS, annealed GN-GAD,
    direct GN-GAD and annealed HMC; seed 43).
  - `gad_accuracy_vs_requests.png`: Fig. 8, `InverseRefactor/inverse_accuracy_vs_requests.pdf`
    (common weighted target-work allowances, with GN matrices charged at four units).
  - `gad_mala_vs_annealed_gad.png`: E2 plot areas from Online Appendix 1, Fig. S5,
    `InverseRefactor/quake_geometry_gn_sm.pdf` (GN-smMALA left, annealed GN-GAD right), retaining
    the manuscript's bins, colors, probability scale and plotted domain; axis text and panel letters
    are omitted without density smoothing. The GN-smMALA panel uses native retained states and
    the GN-GAD panel uses the 10,000 display draws described in the appendix.
- `assets/GAD_Manuscript.pdf`: the December 3, 2026 manuscript (49 pages), compiled from the supplied
  LaTeX source. `assets/supplement.pdf` is Online Appendix 1 (31 pages). `assets/main.pdf` is an
  identical copy of the manuscript under its original LaTeX build filename, so the cross-document
  links in the appendix resolve. Keep these three paths together.
- `lfgi_*.png` come from the LFGI manuscript (draft of 6 Nov 2026), Overleaf `Figs/`:
  - `lfgi_gmm8_samples.png`: Fig. 2, `gmm8_heatmap.png`, re-tiled from one row of seven panels into
    rows of four and three (same panels, order, and axes; figure-wide title dropped).
  - `lfgi_thumb.png`: Fig. 2 plot areas, Tweedie beside LFGI, no axis text.
- `lfgi_density_error.png` (24 Nov 2026) is drawn for the site from the current LFGI manuscript's
  acoustic application (bank seed 22003, N = 450, the manuscript display bank) by
  `tools/plot_lfgi_density_error.py` from `assets/data/lfgi_acoustic_density_grid.npz`. The data file
  records its provenance: LFGI-GN and DPSMC-gate densities come from the frozen probability-flow code in
  `Code/RunBundles/Acoustic2D_S2_20261119.zip`; Tweedie uses the closed form of its flow density,
  checked against the integrated flow; the Gaussian mixture is the bank-only BIC selection. The plot
  script averages every density over 6 cm cells (3 x 3 grid points); Tweedie's 2 mm kernels are
  integrated exactly over each cell, so its panel is a histogram of the samples rather than missing
  them between grid points. RMS errors reproduce the manuscript (LFGI 0.10 nats here vs 0.098
  averaged over 20 banks).
  `tools/compute_lfgi_density_grid.py` regenerates the data file from the LFGI full project
  (about 5 minutes on two cores).
- `tsi_*.png` come from the TSI paper (`Paper/Paper_Figures/` in the SISC project):
  - `tsi_helix_samples.png`: the 9-D helix comparison, `5way.png`.
  - `tsi_mnist_posterior.png`: Fig. 4.7, the MNIST deblurring posterior histograms, `MNIST_hist2.png`
    (alpha flattened onto white, resized to 1760 px wide).
  - `tsi_thumb.png`: top-row plot areas of `5way.png`, Tweedie beside Blend, no axis text.

## Common edits

- **Internship note:** the `seeking` paragraph on `index.html`. Remove it when the search is done.
- **New paper:** copy a `<div class="pub">…</div>` block in `papers.html`. When a manuscript
  becomes a preprint, change its tag on `research.html` and `index.html` to
  `<span class="tag preprint">Preprint</span>`.
- **News:** add an `<li>` at the top of the News list in `index.html`.
- **PDF CV:** replace `assets/Alois_Duston_CV.pdf`. The home page and the CV page both link to it.

## Open items

- Author list for the CSEM technical report (`papers.html`).
- `assets/Alois_Duston_CV.pdf` still has the old GAD bullet (Darcy and Navier–Stokes). Regenerate
  it from the CV source with the bullet now on `cv.html`.

## GAD card image update

The Home and Papers pages load `assets/img/gad_mala_vs_annealed_gad.png?v=20261203` to
avoid reusing a cached thumbnail. The left panel is GN-smMALA; the right panel is annealed
GN-GAD, both from the current supplementary figure. `gad_thumb.png` contains the same updated
pair for older references. The legacy nested HTML copy also points its GAD links to the current
root-level figures and PDFs until that copy is removed from the repository.
The CSEM results now use the two-seed architecture-matched CIFAR-10 comparison described above.
