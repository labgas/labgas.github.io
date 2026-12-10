---
title: "1 · BIDS conversion & prep"
permalink: /docs/prep-bids/
excerpt: "Raw scanner output to analysis-ready inputs: BIDS conversion, fMRIPrep, event timing files and smoothing."
---

<div class="step-meta" markdown="0">
  <span><strong>Owner</strong> LaBGAS</span>
  <span><strong>Folder</strong> <code>prep/</code></span>
  <span><strong>Scripts</strong> s0 – s2</span>
</div>

The prep stage turns what came off the scanner into something the first-level pipeline can
consume: a BIDS dataset, fMRIPrep derivatives, event timing files matched to the imaging runs,
and — where the analysis calls for it — smoothed images.

## What this stage produces

- A valid [BIDS](https://bids.neuroimaging.io/) dataset in the `BIDS` subdataset
- MRIQC quality-control reports in the `mriqc` subdataset
- fMRIPrep derivatives under `derivatives/fmriprep/` (`derivatives` is its own subdataset)
- Per-run **event timing files** (onsets, durations, conditions) in the format the first-level
  scripts expect
- Optionally, smoothed functional images

## Steps

The step-by-step commands are in the
[workflow document](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#dicom-to-nifti-conversion--bids-organization), and every script is
described in [`prep/README.md`](https://github.com/labgas/LaBGAScore/blob/main/prep/README.md). In outline:

### BIDS conversion

Converts `sourcedata/` into a BIDS-compliant dataset, resolving scanner naming into BIDS entities
(`sub-`, `ses-`, `task-`, `run-`) and writing the sidecar JSON metadata. This is not a numbered
MATLAB step: we run `KUL_dcm2bids.sh` wrapped in `datalad run`, or, for Philips PAR/REC data,
`LaBGAScore_prep_parrec2bids.m` (a study-specific example).

Validate before going further — fMRIPrep is unforgiving of malformed BIDS, and a problem caught
here costs minutes rather than a wasted preprocessing run.

### s0 · Define directories

`LaBGAScore_prep_s0_define_directories.m` — called by every later script. Generic: normally
only `study_prefix` changes. Run from the superdataset root. See
[Setup & dependencies]({{ '/docs/setup/' | relative_url }}) for what it defines and checks.

### s1 · Event timing files

Behavioural output from the stimulus presentation software is converted into `events.tsv` files:
onsets, durations and condition labels (`trial_type`), aligned to the imaging runs. Depending on
the design these are study-, subject- or run-specific, resolved by BIDS inheritance — see
[the three cases](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#creating-eventstsv-files-and-a-phenotype-file).

The `s1` scripts are worked examples, not generic code: this is the step most likely to need
study-specific work, because it depends entirely on what the paradigm logged. It is also the step
where errors are most costly and least visible — a misaligned onset produces a first-level model
that runs perfectly and means nothing. Check a subject's events against the raw log by hand
before running the whole cohort. First level matches the columns **by name**; the contract is in
[`prep/README.md`](https://github.com/labgas/LaBGAScore/blob/main/prep/README.md#the-eventstsv-contract-with-firstlevel).

### s2 · Smoothing

Smooths fMRIPrep's preprocessed BOLD images with SPM12 (default 6 mm, prefix `s6-`). Univariate
group analyses generally need this; multivariate pattern analyses often deliberately do not,
since smoothing discards the fine-grained spatial information those methods exploit. Keep
`prefix` and `fwhm` consistent with each other and with the first-level `DSGN`, which globs for
the prefix.

## Preprocessing with fMRIPrep

Preprocessing itself is [fMRIPrep](https://fmriprep.org/)'s job, run outside MATLAB on the
lab's Linux server. Its confound regressors are consumed at the
[first level]({{ '/docs/firstlevel/' | relative_url }}).

[MRIQC](https://mriqc.readthedocs.io/) and fMRIPrep run as containers from the study's `pipeline`
subdataset, through `datalad containers-run`, so every run is recorded — see
[quality control](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#quality-control) and [preprocessing](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#preprocessing).

**Optional: choroid plexus segmentation.** If your study needs choroid plexus segmentations
from the T1w images, the Docker-only tool
[chp_seg](https://github.com/Center-of-Imaging-Biomarker-Development/chp_seg) can be added to the
same `pipeline` subdataset — see
[chp-seg in the workflow document](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#choroid-plexus-segmentation-with-chp-seg-optional). The
[detailed guide](https://github.com/labgas/LaBGAScore/blob/main/pipeline/LaBGAS_docker_to_datalad_container.md),
by Melina Hehl, is also a general recipe for adding any other Docker-only tool.

Read fMRIPrep's own [outputs documentation](https://fmriprep.org/en/stable/outputs.html) — which
confounds exist and what they mean is a modelling decision, not a detail.

<div class="canlab-note" markdown="1">
**Related CANlab material.** For loading and inspecting images once they exist, see the
[CANlab walkthroughs](https://canlab.github.io/walkthroughs/) and the
[object documentation](https://canlab.github.io/docs/) — particularly `fmri_data` and its
quality-control methods, which are worth running on prep output before modelling.
</div>

---

**Next:** [First-level models]({{ '/docs/firstlevel/' | relative_url }})
[Source: `prep/`](https://github.com/labgas/LaBGAScore/tree/main/prep){: .btn .btn--inverse}
