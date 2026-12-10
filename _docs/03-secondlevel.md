---
title: "3 · Second-level analysis"
permalink: /docs/secondlevel/
excerpt: "Group inference with the CANlab batch pipeline: contrasts, signature responses, multivariate prediction, and date-stamped HTML reports."
---

<div class="step-meta" markdown="0">
  <span><strong>Owner</strong> CANlab, extended by LaBGAS</span>
  <span><strong>Repository</strong> CANlab_help_examples (fork)</span>
  <span><strong>Folder</strong> <code>Second_level_analysis_template_scripts/</code></span>
</div>

Group-level analysis runs from the template scripts in our
[fork of CANlab_help_examples](https://github.com/labgas/CANlab_help_examples), built on the
CANlab batch system. Much of what those templates call is ours and lives in
[LaBGAScore `secondlevel/`](https://github.com/labgas/LaBGAScore/tree/main/secondlevel): the TFCE
stack, the region tables and display functions, the extraction scripts, and the multivariate
pipelines — PLS-DA, PLSR, Elastic Net. The fork owns the templates; LaBGAScore owns much of the
machinery they drive ([`secondlevel/README.md`](https://github.com/labgas/LaBGAScore/blob/main/secondlevel/README.md)).

<div class="canlab-note" markdown="1">
**This stage is mostly CANlab's.** The batch system, the object model and the report machinery
are documented at [canlab.github.io/batch](https://canlab.github.io/batch/) and
[canlab.github.io/docs](https://canlab.github.io/docs/). Read those alongside this page — what
follows is an orientation, not a replacement.
</div>

<div class="canlab-note" markdown="1">
**Reference documentation.** This page is an orientation. The authoritative guides live in
the repositories:

- [`Second_level_analysis_template_scripts/README.md`](https://github.com/labgas/CANlab_help_examples/blob/master/Second_level_analysis_template_scripts/README.md)
  — how LaBGAS uses the CANlab framework: the two script groups, the shared `DAT` data
  model, the 20 template scripts we maintain (plus five helper functions for MVPA on a
  covariate), and the notes on TFCE and its reporting options.
- [`LaBGAS_fMRI_analysis_workflow.md` § Second-level analysis](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#second-level-analysis)
  — the step-by-step protocol: creating the subdataset, downloading and adapting the
  scripts, and running them (headless by default — see
  [§ Before you start](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#before-you-start)).
- The multivariate pipelines have their own guides in
  [LaBGAScore `secondlevel/`](https://github.com/labgas/LaBGAScore/tree/main/secondlevel):
  one per method for the neuroimaging pipeline and one for the plotting.
</div>

## The philosophy, briefly

The design goals behind the batch system explain why it looks the way it does:

- **Interactive analysis** with reusable, well-vetted code rather than one-off scripts
- **Simple, readable scripts** that a reviewer or a future lab member can follow
- **Date-stamped HTML reports** carrying the figures, statistics and the code that produced
  them, archived as a durable record

That last point is the one that matters most in practice. A result from eighteen months ago can
be inspected without re-running anything, and the report says exactly what was run.

## How models are named

A second-level model is named after the **first-level model it is built on**:

```
model_<firstlevel number><letter>_<description>
```

`model_2a_casecontrol_cov_scanner` is built on `firstlevel/model_2_basic`, is the first
second-level analysis derived from it, and controls for scanner. Scripts inside follow
`<proj>_secondlevel_m<N><letter>_s<step>_<template name>.m`.

The first-level model is otherwise invisible from a second-level name, and it is the thing
most likely to change underneath an analysis — a refit, a different noise model, a different
high-pass filter. Two second-level results are only comparable if they share it, so the name
records it. The description is a claim about the design: if the covariates change, the model
gets a new name rather than a quietly widened old one.

Models named before this convention keep their names, because renaming would break the paths
recorded inside saved `.mat` files and every published report. For those, `s0` names the
first-level options script it runs.

## The workflow

The [fork README](https://github.com/labgas/CANlab_help_examples/blob/master/Second_level_analysis_template_scripts/README.md#per-study-workflow) has the full sequence; in outline:

**1 · Copy the templates into the study and rename them.** Four Group 1 scripts
(`a_set_up_paths…`, `a2_set_default_options`, `prep_1`, `prep_1b`) plus `prep_2` and `prep_3`
go into `code/secondlevel/model_…/` for every model; further Group 2 scripts only as the model
needs them. **Build them from the current templates, not from another study's copies**, which
were frozen when made and drift — use an older study only as an example of which values to
adapt.

**2 · Edit the Group 1 scripts.** Paths, conditions, contrasts, behavioural data, groups and
every option default (in `a2_set_default_options`). This is where nearly all study-specific work
happens. The Group 2 scripts need only their first section changed. Before you adapt your
first template, read the
[eleven traps when adapting a template](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#eleven-traps-when-adapting-a-template); if you
want ROI analyses, [make the ROI masks first](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#4b-if-you-want-roi-analysis-create-the-roi-masks-first).

**3 · Prepare the data.** `prep_2` and `prep_3` load the first-level images into `fmri_data`
objects and compute the contrasts; results are cached so later steps are fast. Note that
[re-running `prep_2` or `prep_3` destroys the signature results](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#re-running-prep_2-or-prep_3-destroys-the-signature-results).

**4 · Run the analyses the model needs.** Each is a `prep_` script that computes and saves,
followed by a lettered script that thresholds, tables and plots:

| Analysis | Scripts |
|---|---|
| Univariate group regression | `prep_3a` → `c2a` |
| Whole-brain SVM | `prep_3c` → `c2` |
| Signature responses (NPS, SIIPS …) | `prep_4` → `d`, `d10`, `h_signature_responses_group_diff` |
| Searchlight pattern correlation | `e1` |
| Single-trial or run-wise MVPA and mediation | `prep_3f`/`prep_3g` → `c2f`, `c2g`; `c2h` for mediation on contrast images |

The rest of the fork — the `z_batch_*` publishing scripts and the many other lettered scripts —
is generic CANlab machinery we do not currently use or document.

**5 · Publish.** Scripts are run headless from the Linux command line via
`labgascore_run_headless.sh`, which renders each into a date-stamped HTML report, records
the commit of every dependency it reached, and fails loudly if the script errored — `publish`
otherwise catches errors into the report and returns as if nothing were wrong.

## Inference

By default, `prep_3a` fits a robust voxelwise regression, and `c2a` thresholds the maps with
FDR (CanlabCore's plain Benjamini–Hochberg, deliberately, for every spatial map) and also shows
Bayes-factor maps. Bayes factors are stored as **2·ln(BF10)**, so convert with
BF10 = exp(value/2).

Threshold-free cluster enhancement with permutation testing is an option (`doTFCE`, off by
default because the permutations take time); when it is on, FWE is the reported correction.
It also handles a continuous predictor, with nuisance covariates handled by Freedman–Lane — see
[a note on TFCE](https://github.com/labgas/CANlab_help_examples/blob/master/Second_level_analysis_template_scripts/README.md#a-note-on-tfce). Do not put an extent threshold on TFCE.

For the small families of tests in ROI and neurotransmitter tables, the reported correction is
Storey's q with the chosen π₀ estimator.

Published multivariate signatures from
[Neuroimaging_Pattern_Masks](https://github.com/canlab/Neuroimaging_Pattern_Masks) — NPS,
SIIPS, PINES and others — are applied as *a priori* measures, which is a considerably stronger
test than an exploratory whole-brain map. `h_signature_responses_group_diff` tests group
differences in them, or their association with a continuous variable, optionally adjusted for
covariates.

## What else the templates do

One line each; the details are in the linked docs.

- **MVPA on a covariate** — `prep_3a` can predict a continuous between-subject variable from
  the maps, with a choice of engine (`mvpa_engine`, default `tuned_nested`), masked features,
  and pattern inference in `c2a` — see
  [MVPA on a covariate](https://github.com/labgas/CANlab_help_examples/blob/master/Second_level_analysis_template_scripts/README.md#mvpa-on-a-covariate-engines-masking-and-pattern-inference).
- **Site harmonisation** — ComBat switches in `prep_2`/`prep_3` — see
  [site harmonisation with ComBat](https://github.com/labgas/CANlab_help_examples/blob/master/Second_level_analysis_template_scripts/README.md#site-harmonisation-with-combat).
- **Region tables** — `c2a` uses LaBGAScore's `LaBGAScore_region_table`, which does not clip
  peaks above 7.03 as CanlabCore's does, and labels the Bayes column as 2·ln(BF10) next to
  BF10 itself — see [thresholding, tables and display](https://github.com/labgas/LaBGAScore/blob/main/secondlevel/README.md#thresholding-tables-and-display-7-files).
- **Extracting values for follow-up analyses** — LaBGAScore's `extract_direction` (per-subject
  values in the significant clusters, parcels and ROIs of one contrast, with an activation /
  deactivation direction label) and the `extractparcels`/`extractclusters` scripts for
  multi-session designs — see [`secondlevel/` scripts](https://github.com/labgas/LaBGAScore/blob/main/secondlevel/README.md#scripts).
- **Publication figures** — LaBGAScore's
  [`LaBGAScore_brain_figure`](https://github.com/labgas/LaBGAScore/blob/main/figures/README.md#labgascore_brain_figure) turns the maps the templates save
  into journal-ready figures at a fixed size and dpi: montages, surfaces, zoomed insets,
  topography and raincloud plots of the per-subject values. See its
  [gallery](https://github.com/labgas/LaBGAScore/blob/main/figures/README.md#gallery).

## Our multivariate pipelines

Three pipelines in [LaBGAScore `secondlevel/`](https://github.com/labgas/LaBGAScore/tree/main/secondlevel),
each with its own usage guide in the repository and a page here:

| Pipeline | Use when | Page |
|---|---|---|
| **PLS-DA** | the outcome is categorical and you want a dense latent-variable solution | [PLS-DA]({{ '/docs/mvpa-plsda/' | relative_url }}) |
| **PLSR** | the outcome is continuous — symptom severity, ratings, hormone levels | [PLSR]({{ '/docs/mvpa-plsr/' | relative_url }}) |
| **Elastic Net** | the outcome is categorical and you want a sparse, feature-selecting solution | [Elastic Net]({{ '/docs/mvpa-enet/' | relative_url }}) |

All three share the same design: repeated nested cross-validation, fold-wise covariate
residualisation to avoid leakage, permutation testing, bootstrap confidence intervals, stability
metrics and learning curves. A paired variant of PLS-DA handles within-subject designs.

The repository organises these into `classes/`, `functions/` and `scripts/`, with README guides
covering both the neuroimaging pipeline and the plotting for each method.

---

**Next:** [PLS-DA]({{ '/docs/mvpa-plsda/' | relative_url }})
[Batch scripts](https://github.com/labgas/CANlab_help_examples){: .btn .btn--inverse}
[Template scripts README](https://github.com/labgas/CANlab_help_examples/blob/master/Second_level_analysis_template_scripts/README.md){: .btn .btn--inverse}
[Workflow protocol](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#second-level-analysis){: .btn .btn--inverse}
[CANlab batch docs](https://canlab.github.io/batch/){: .btn .btn--inverse}
