---
title: "2 · First-level models"
permalink: /docs/firstlevel/
excerpt: "Subject-level GLM with SPM and CANlab: design specification, estimation, contrasts and diagnostic reports."
---

<div class="step-meta" markdown="0">
  <span><strong>Owner</strong> LaBGAS</span>
  <span><strong>Folder</strong> <code>firstlevel/</code></span>
  <span><strong>Depends on</strong> SPM12, CanlabCore</span>
</div>

The first level fits a general linear model to each subject's preprocessed time series, and
produces the contrast images that group analysis consumes.

<div class="canlab-note" markdown="1">
**Reference documentation.** This page is an orientation. The authoritative guides live in
the repositories:

- [`firstlevel/README.md`](https://github.com/labgas/LaBGAScore/blob/main/firstlevel/README.md)
  — the reference guide for the task-fMRI first-level chain: the `DSGN` struct, the scripts
  in order, the options, and the diagnostics.
- [`firstlevel/README_phMRI.md`](https://github.com/labgas/LaBGAScore/blob/main/firstlevel/README_phMRI.md)
  — the pharmacological-challenge variant, which does **not** feed the second level.
- [`LaBGAS_fMRI_analysis_workflow.md` § First-level analysis](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#first-level-analysis)
  — the step-by-step protocol: creating the subdataset, downloading and adapting the
  scripts, running them, and checking the results.
</div>

## What this stage produces

- A specified and estimated SPM design per subject and model
- Contrast images, one set per subject, named consistently across the cohort
- Diagnostic reports for quality control before anything reaches the group level

## Design specification

The design is built from the event timing files created during
[prep]({{ '/docs/prep-bids/' | relative_url }}) together with fMRIPrep's confound regressors.
Decisions that matter here:

- **Which conditions are modelled**, and which are collapsed
- **Which confounds enter the model** — fMRIPrep offers far more than any single model should
  use. The LaBGAS default is 12 head-motion parameters (24 with their squares, optional), the
  global CSF signal and spike regressors, applied uniformly across subjects — see
  [the noise model](https://github.com/labgas/LaBGAScore/blob/main/firstlevel/README.md#the-noise-model)
- **High-pass filtering and autocorrelation modelling** — LaBGAS uses a 180 s high-pass filter
  and leaves SPM's AR(1) off — see
  [where LaBGAS deviates from CANlab/SPM defaults](https://github.com/labgas/LaBGAScore/blob/main/firstlevel/README.md#where-labgas-deviates-from-canlabspm-defaults)
- **Whether runs are concatenated** or modelled separately with run regressors

The model definition is study-specific, so this is expected to be adapted. Keep it in the
study's own repository so the choices are versioned alongside the results they produced.

## Estimation

Estimation is SPM's, driven from the LaBGAScore scripts so that the same model can be applied
across the cohort without hand-editing batch files per subject. You run `s2` only, from the
superdataset root: it runs `s1` (the design) itself if needed, and publishes the `s3`
diagnostics for each subject — see [how the scripts hand off](https://github.com/labgas/LaBGAScore/blob/main/firstlevel/README.md#how-the-scripts-hand-off).
Fitting is memory-hungry; before running subjects in parallel, read
[memory, and running subjects in parallel](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#memory-and-running-subjects-in-parallel).

Contrasts are specified once, centrally, and applied to every subject — consistent contrast
naming is what makes the second-level scripts able to find images automatically. Renaming a
contrast midway through a cohort is a reliable way to lose an afternoon. **The order of the
contrasts fixes the `con_000N` numbering that the second level relies on**: inserting or
reordering a contrast silently points every downstream analysis at the wrong images — see
[contrast order is a cross-repo contract](https://github.com/labgas/LaBGAScore/blob/main/firstlevel/README.md#contrast-order-is-a-cross-repo-contract).

## Diagnostics

Run diagnostics before group analysis, not after a result looks odd. Worth inspecting:

- **Design matrix** — collinearity between regressors, particularly between conditions of
  interest and motion
- **Model fit** — residual structure, variance explained
- **Motion** — per-subject summaries, and an explicit, pre-registered exclusion rule applied
  uniformly
- **Contrast images** — visual inspection for coverage dropout, especially in ventral regions,
  which matters for the gut-brain circuitry we study

The diagnostic reports are published automatically, with a provenance section recording which
version of each dependency produced them ([provenance](https://github.com/labgas/LaBGAScore/blob/main/firstlevel/README.md#provenance)).

CanlabCore's `fmri_data` methods are useful here — see the
[CANlab object documentation](https://canlab.github.io/docs/) and the quality-control material
in the [walkthroughs](https://canlab.github.io/walkthroughs/).

<div class="canlab-note" markdown="1">
**CANlab equivalents.** CanlabCore has its own first-level machinery, including the `fmri_model`
object and `canlab_glm_*` batch tools, documented at
[canlab.github.io/docs](https://canlab.github.io/docs/). LaBGAScore's task-fMRI chain fits the
models with SPM12 through those `canlab_glm_*` tools and CANlab's `DSGN` structure, adapted to
our BIDS/fMRIPrep conventions. Only the pharmacological-challenge (phMRI) chain builds SPM
batches directly, without `DSGN`.
</div>

## Handing off to the group level

The second-level scripts expect to find contrast images in a predictable location with
predictable names. Getting that right at the first level is what makes
[second-level analysis]({{ '/docs/secondlevel/' | relative_url }}) close to configuration-only.

---

**Next:** [Second-level analysis]({{ '/docs/secondlevel/' | relative_url }})
[Source: `firstlevel/`](https://github.com/labgas/LaBGAScore/tree/main/firstlevel){: .btn .btn--inverse}
[`firstlevel/README.md`](https://github.com/labgas/LaBGAScore/blob/main/firstlevel/README.md){: .btn .btn--inverse}
[Workflow protocol](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#first-level-analysis){: .btn .btn--inverse}
