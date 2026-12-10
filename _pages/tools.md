---
layout: single
title: "Tools"
permalink: /tools/
author_profile: false
toc: true
toc_sticky: true
toc_label: "On this page"
---

Everything we use to analyse our data is developed in the open at
[github.com/labgas](https://github.com/labgas). Two repositories hold the reusable methods; the
rest are study-specific code released alongside papers.

<div class="canlab-note" markdown="1">
**Built on CANlab tools.** Our neuroimaging code is a layer *on top of* the toolset developed by
the [Cognitive and Affective Neuroscience Lab (CANlab)](https://canlab.github.io/), not a
replacement for it. Nothing here runs without
[CanlabCore](https://github.com/canlab/CanlabCore) and
[Neuroimaging_Pattern_Masks](https://github.com/canlab/Neuroimaging_Pattern_Masks) on the MATLAB
path, alongside [SPM12](https://www.fil.ion.ucl.ac.uk/spm/).

If you are new to this ecosystem, read the CANlab material first — the
[setup guide](https://canlab.github.io/setup/), the
[object-oriented analysis philosophy](https://canlab.github.io/objectoriented/), the
[object and method docs](https://canlab.github.io/docs/), and the
[walkthroughs](https://canlab.github.io/walkthroughs/). Our
[pipeline documentation]({{ '/docs/' | relative_url }}) assumes it.
</div>

## Who owns which layer

It is worth being explicit about where the boundary sits, because the two codebases are used
together constantly.

| Layer | Provided by | What it covers |
|---|---|---|
| Object model and core methods | **CANlab** — [CanlabCore](https://github.com/canlab/CanlabCore) | `fmri_data`, `statistic_image`, `atlas`, `fmri_model` and friends; plotting, thresholding, predictive modelling machinery |
| Brain masks, atlases, signatures | **CANlab** — [Neuroimaging_Pattern_Masks](https://github.com/canlab/Neuroimaging_Pattern_Masks) | Published multivariate signatures (NPS, SIIPS, PINES …), parcellations, region masks |
| Second-level template scripts | **CANlab**, extended in our fork — [CANlab_help_examples](https://github.com/labgas/CANlab_help_examples) | The `prep_*` and lettered (`c2a`, `d`, `h` …) scripts each study copies and adapts; date-stamped HTML reports |
| Study initialisation, BIDS prep, first-level modelling | **LaBGAS** — [LaBGAScore](https://github.com/labgas/LaBGAScore) | Directory conventions, BIDS conversion, event timing, SPM first-level specification and diagnostics |
| Second-level machinery the templates call | **LaBGAS** — [LaBGAScore](https://github.com/labgas/LaBGAScore) | TFCE, region tables and display, extraction of per-subject values, publication brain figures |
| PLS-DA / PLSR / Elastic Net neuroimaging pipelines | **LaBGAS** — [LaBGAScore](https://github.com/labgas/LaBGAScore) | `secondlevel/` classes, functions and scripts with their own usage guides |
| PET and MR spectroscopy | **LaBGAS** — [LaBGAScore](https://github.com/labgas/LaBGAScore) | The TSPO PET pipeline (kinetic modelling); MRS around Osprey |
| Decoding, RSA, connectivity, receptor mapping | **LaBGAS** — [LaBGAScore](https://github.com/labgas/LaBGAScore) | Wrappers around The Decoding Toolbox, CoSMoMVPA, GraphVar, JuSpace |
| Reproducibility | **LaBGAS** — [LaBGAScore](https://github.com/labgas/LaBGAScore) | Headless runs that fail loudly, provenance in every report, script checkers |

## LaBGAScore

[**github.com/labgas/LaBGAScore**](https://github.com/labgas/LaBGAScore) · MATLAB · GPL-3.0

The core scripts — and templates for them — implementing our standard neuroimaging workflow.
The repository is deliberately **not** a toolbox you add to your path and call. The scripts are
canonical examples meant to be copied into a study-specific repository and adapted there, which
keeps every project's analysis code versioned with that project rather than drifting against a
shared library.

Scripts carry numbered prefixes (`s0`, `s1`, `s2` …) marking the order of the pipeline stages.
LaBGAScore has versioned releases (currently
[v3.1.0](https://github.com/labgas/LaBGAScore/releases)); to cite it, use the version you
used, as given in its [`CITATION.cff`](https://github.com/labgas/LaBGAScore/blob/main/CITATION.cff).

| Folder | Purpose |
|---|---|
| `prep/` | BIDS conversion, directory definition, event timing files, smoothing |
| `firstlevel/` | SPM + CANlab GLM specification, estimation, diagnostic reports |
| `secondlevel/` | The PLS-DA/PLSR/Elastic Net pipelines (seven usage guides), the TFCE stack, region tables and display, and scripts that extract per-subject values for follow-up analyses |
| `stats_tools/` | Multiple-comparison corrections (Storey q-values and others) in `functions/`, plus `sas_macros/` — SAS macros for effect sizes on the fixed effects of a `PROC MIXED` model |
| `atlas_mask_tools/` | Masks and ROI sets from atlas parcels, plus ready-made gray-matter and whole-brain masks |
| `pet/` | The TSPO PET pipeline: BIDS conversion, preprocessing, kinetic modelling, second level |
| `mrs/` | MR spectroscopy, built on [Osprey](https://github.com/schorschinho/osprey) |
| `cosmomvpa/` | Representational similarity analysis via [CoSMoMVPA](https://www.cosmomvpa.org/) |
| `decoding_toolbox/` | Classification accuracy via [The Decoding Toolbox](https://sites.google.com/site/tdtdecodingtoolbox/) |
| `graphvar/` | Connectivity analysis inputs for [GraphVar](https://www.nitrc.org/projects/graphvar/) |
| `juspace/` | Receptor–spatial correlation via [JuSpace](https://github.com/juryxy/JuSpace) |
| `dwi/` | Diffusion MRI with [MRtrix3](https://www.mrtrix.org/) and the SMI toolbox — work in progress (Elin Johansson) |
| `power/` | Power analysis helpers |
| `figures/` | `LaBGAScore_brain_figure` for publication brain figures (montages, surfaces, zoomed insets, topography and raincloud plots), plus report figure sizing |
| `clean/` | Provenance and dependency tooling, the headless runner and report checker, the script checkers, housekeeping |
| `pipeline/` | No code: how to add a Docker-only tool, such as chp-seg for choroid plexus segmentation, as a DataLad container |
| `qr_code/` | Standalone Python utilities for QR codes, e.g. on posters |
| `conference_presentations/` | The lab's posters and talks (CC BY 4.0), linked from the [Team]({{ '/team/' | relative_url }}) page |

Three checkers stand in for a test suite. `LaBGAScore_check_all_scripts.m` runs MATLAB's Code
Analyzer across every file in the repository, catching syntax problems but not undefined
variables or logic errors. Two Python checkers in `clean/` catch the option-ordering failures
the Code Analyzer cannot see — an option read above the line that defines it
(`use_before_def.py`), and an option set below the line that already consumed it
(`set_after_use.py`). Both ship test cases that verify they still work. Code review is still
required; see [Setup & dependencies]({{ '/docs/setup/' | relative_url }}).

[Pipeline documentation]({{ '/docs/' | relative_url }}){: .btn .btn--primary}

## CANlab_help_examples (LaBGAS fork)

[**github.com/labgas/CANlab_help_examples**](https://github.com/labgas/CANlab_help_examples) ·
forked from [canlab/CANlab_help_examples](https://github.com/canlab/CANlab_help_examples)

Carries the template scripts for second-level analysis, in
`Second_level_analysis_template_scripts/`. Its design philosophy is worth stating because it
shapes how we work: analysis using well-vetted, readable code, producing
**date-stamped HTML reports** with figures and statistics that are archived as a durable record
of what was run and when.

We maintain 20 of the scripts in that folder. For each second-level model, a study copies them
into its `code` subdataset and renames them, edits the four Group 1 scripts (paths, conditions,
contrasts, behavioural data, options), loads the images and computes contrasts (`prep_2`,
`prep_3`), then runs the analyses the model needs, each a `prep_` script followed by a lettered
results script (e.g. `prep_3a` → `c2a`), and publishes them headless. Our additions to the CANlab
originals include TFCE (also for a continuous predictor), Bayes-factor maps, Storey q-values for
ROI tables, a choice of MVPA engines for predicting a covariate, and ComBat site harmonisation —
see the [fork README](https://github.com/labgas/CANlab_help_examples/blob/master/Second_level_analysis_template_scripts/README.md).

See the [second-level documentation]({{ '/docs/secondlevel/' | relative_url }}) and the
[CANlab batch system pages](https://canlab.github.io/batch/).

## Dependencies

Installed separately and added to the MATLAB path:

**Required** — [CanlabCore](https://github.com/canlab/CanlabCore),
[Neuroimaging_Pattern_Masks](https://github.com/canlab/Neuroimaging_Pattern_Masks),
[SPM12](https://www.fil.ion.ucl.ac.uk/spm/), MATLAB with the Statistics and Machine Learning and
Signal Processing toolboxes; for second-level analysis also
[CanlabPrivate](https://github.com/canlab/CanlabPrivate) (private) and
[canlab_single_trials](https://github.com/labgas/canlab_single_trials).

**Per-domain** — [CoSMoMVPA](https://www.cosmomvpa.org/),
[The Decoding Toolbox](https://sites.google.com/site/tdtdecodingtoolbox/),
[GraphVar](https://www.nitrc.org/projects/graphvar/),
[JuSpace](https://github.com/juryxy/JuSpace),
[Osprey](https://github.com/schorschinho/osprey),
[MediationToolbox](https://github.com/canlab/MediationToolbox),
[ComBatHarmonization](https://github.com/canlab/ComBatHarmonization),
[MRtrix3](https://www.mrtrix.org/) and the SMI toolbox.

**Preprocessing and data management** — [fMRIPrep](https://fmriprep.org/) and
[MRIQC](https://mriqc.readthedocs.io/), run as Singularity containers through
[DataLad](https://www.datalad.org/), on [BIDS](https://bids.neuroimaging.io/) data, with
[GIN](https://gin.g-node.org/) for data hosting.

Start with [Setup & dependencies]({{ '/docs/setup/' | relative_url }}).

## All repositories

{% assign methods = site.data.repos.repos | where: "category", "methods" %}
{% assign studies = site.data.repos.repos | where: "category", "study" %}

### Methods

<table class="repo-table">
<thead><tr><th>Repository</th><th>Language</th><th>Description</th></tr></thead>
<tbody>
{% for r in methods %}
<tr>
  <td><a href="https://github.com/labgas/{{ r.name }}"><code>{{ r.name }}</code></a></td>
  <td>{% if r.lang %}<span class="lang-tag">{{ r.lang }}</span>{% endif %}</td>
  <td>{{ r.desc }}</td>
</tr>
{% endfor %}
</tbody>
</table>

### Study code

Code — and in some cases data — released alongside specific projects and papers.

<table class="repo-table">
<thead><tr><th>Repository</th><th>Language</th><th>Description</th></tr></thead>
<tbody>
{% for r in studies %}
<tr>
  <td><a href="https://github.com/labgas/{{ r.name }}"><code>{{ r.name }}</code></a></td>
  <td>{% if r.lang %}<span class="lang-tag">{{ r.lang }}</span>{% endif %}</td>
  <td>{{ r.desc }}</td>
</tr>
{% endfor %}
</tbody>
</table>

{: .notice--info}
This index was compiled on {{ site.data.repos.compiled }}. The organisation page at
[github.com/labgas](https://github.com/labgas) is always authoritative.
