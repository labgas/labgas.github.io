---
title: "MR spectroscopy"
permalink: /docs/mrs/
excerpt: "MRS processing built on Osprey, for quantifying neurometabolites such as glutamate and GABA."
---

<div class="step-meta" markdown="0">
  <span><strong>Owner</strong> LaBGAS</span>
  <span><strong>Folder</strong> <code>mrs/</code></span>
  <span><strong>Depends on</strong> Osprey</span>
</div>

Magnetic resonance spectroscopy quantifies neurometabolite concentrations — glutamate, GABA,
glutamine, NAA and others — within a defined voxel. It answers a different question from fMRI:
not where activity changes, but what the local neurochemistry is.

The `mrs/` workflows are built on [**Osprey**](https://github.com/schorschinho/osprey), an open
MRS analysis toolbox, which must be installed separately and added to the MATLAB path.
[`mrs/README.md`](https://github.com/labgas/LaBGAScore/blob/main/mrs/README.md) is the reference: which scripts to copy into your study's `code/mrs` and
adapt, how they hand off, what lands on disk, and the known traps.

The templates cover unedited single-voxel PRESS from **Philips and GE**. There is no Siemens
template yet.

## The workflow in outline

1. **Organise** the raw spectroscopy data in BIDS (`LaBGAScore_prep_mrs2bids.m`), then run
   Osprey per voxel through `LaBGAScore_mrs_run_osprey_Philips.m` or `…_GE.m`, which:
2. **Load** raw spectroscopy data and the associated structural scan
3. **Process** — coil combination, frequency and phase correction, eddy-current correction,
   averaging
4. **Fit** the spectrum to a basis set to estimate metabolite concentrations
5. **Segment and co-register** the voxel against the structural image, so tissue composition is
   known
6. **Quantify**, correcting for the grey matter, white matter and CSF fractions within the voxel
7. **Export** to a table for statistical analysis, one per voxel

The default quantification is tissue-corrected water-scaled (`quant_method =
'TissCorrWaterScaled'`); creatine ratios (`'tCr'`) are the alternative. Tissue correction is
not something to skip. A voxel containing more CSF has less tissue to generate signal, so
uncorrected concentrations partly reflect voxel placement rather than neurochemistry — and voxel
placement varies systematically with brain morphology, which can differ between the groups being
compared.

## Before you start

- **Take fresh copies.** Nine defects were fixed on 2026-11-30 — the most important: subject
  labels in the results table could shift onto another subject's results (now checked). Study
  copies made before that date still carry them — see
  [known limitations and traps](https://github.com/labgas/LaBGAScore/blob/main/mrs/README.md#known-limitations-and-traps). All existing results were
  checked and are aligned.
- **A voxel acquired twice in a session?** Choose the acquisition with `series2use` — see
  [using a repeated acquisition](https://github.com/labgas/LaBGAScore/blob/main/mrs/README.md#using-a-repeated-acquisition).
- **Privacy.** Philips SPAR files contain participant names and dates of birth. Never print or
  share them — see [privacy](https://github.com/labgas/LaBGAScore/blob/main/mrs/README.md#privacy-spar-files-hold-names-and-dates-of-birth).

## Quality control

Osprey reports linewidth, signal-to-noise ratio and fit residuals. Set exclusion criteria in
advance and apply them uniformly. Spectral quality varies more between subjects than fMRI data
quality does, and deciding what to exclude after seeing the group results is not a decision you
can defend.

## Downstream

MRS output is typically a small table of metabolite concentrations per subject and voxel, which
goes into conventional statistical models rather than the imaging pipelines. Where MRS is
combined with fMRI or PET in the same study, the metabolite measure usually enters as a
predictor or covariate.

{: .notice--info}
Consult [Osprey's own documentation](https://schorschinho.github.io/osprey/) for the processing
and fitting detail; the `mrs/` scripts handle our study conventions around it.

---

**Next:** [Connectivity & RSA]({{ '/docs/connectivity-rsa/' | relative_url }})
[Source: `mrs/`](https://github.com/labgas/LaBGAScore/tree/main/mrs){: .btn .btn--inverse}
