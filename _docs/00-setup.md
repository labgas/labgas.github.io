---
title: "Setup & dependencies"
permalink: /docs/setup/
excerpt: "What to install, how the MATLAB path is arranged, and the directory conventions every LaBGAScore script assumes."
---

<div class="step-meta" markdown="0">
  <span><strong>Owner</strong> LaBGAS + CANlab</span>
  <span><strong>Repository</strong> LaBGAScore</span>
  <span><strong>Language</strong> MATLAB</span>
</div>

Before any pipeline stage will run, three things have to be true: the dependencies are installed
and on the MATLAB path, the study directory follows the expected layout, and the path-definition
script has been adapted for the study.

<div class="canlab-note" markdown="1">
**Install and read the CANlab tools first.** Follow the
[CANlab setup guide](https://canlab.github.io/setup/) — it covers cloning the repositories,
path configuration and the common pitfalls. Then read
[why interactive analysis](https://canlab.github.io/objectoriented/), which explains the object
model that everything below is written against.
</div>

## Required dependencies

| Dependency | Why |
|---|---|
| [MATLAB](https://mathworks.com/) with Statistics & Machine Learning and Signal Processing toolboxes | The pipelines are MATLAB throughout |
| [SPM12](https://www.fil.ion.ucl.ac.uk/spm/) | First-level model specification and estimation |
| [CanlabCore](https://github.com/canlab/CanlabCore) | The object model (`fmri_data`, `statistic_image`, `atlas`, …) and the analysis and plotting methods |
| [Neuroimaging_Pattern_Masks](https://github.com/canlab/Neuroimaging_Pattern_Masks) | Atlases, parcellations, and published multivariate signatures |
| [LaBGAScore](https://github.com/labgas/LaBGAScore) | Our scripts and templates |
| [CANlab_help_examples](https://github.com/labgas/CANlab_help_examples) | The second-level batch pipeline and reporting |
| [CanlabPrivate](https://github.com/canlab/CanlabPrivate) — **private** | Called by the second-level pipeline; you need CANlab access to clone it |
| [canlab_single_trials](https://github.com/labgas/canlab_single_trials) | The `fmri_data_st` object the pipeline loads image data into |

`a_set_up_paths_always_run_first.m` clones four of these automatically if they are missing
(CanlabCore, CanlabPrivate, CANlab_help_examples, canlab_single_trials) — but `CanlabPrivate` is a **private repository**, so that clone fails unless your
GitHub account has been granted access. Ask CANlab for it before your first run rather than
discovering it mid-analysis.

Signature analyses (`prep_4_apply_signatures_and_save.m`) additionally need
[MasksPrivate](https://github.com/canlab/MasksPrivate), also private.

## Optional, per analysis domain

Install these only when the corresponding pipeline is used:
[CoSMoMVPA](https://www.cosmomvpa.org/) (RSA),
[The Decoding Toolbox](https://sites.google.com/site/tdtdecodingtoolbox/) (classification
accuracy), [GraphVar](https://www.nitrc.org/projects/graphvar/) (graph-theoretical connectivity),
[JuSpace](https://github.com/juryxy/JuSpace) (receptor–spatial correlation),
[Osprey](https://github.com/schorschinho/osprey) (MR spectroscopy),
[ooFmriDataObjML](https://github.com/canlab/ooFmriDataObjML) (the object-oriented
machine-learning path used by the SVM scripts),
[MediationToolbox](https://github.com/canlab/MediationToolbox) (multivariate mediation, PDM),
[ComBatHarmonization](https://github.com/canlab/ComBatHarmonization) (site harmonisation,
only when a ComBat switch is on), and [MRtrix3](https://www.mrtrix.org/) with the
SMI toolbox (diffusion MRI, `dwi/`, work in progress).

This page lists what you need **installed**. It is not the full dependency picture: a
script also reaches repositories indirectly, through CanlabCore. The complete,
machine-generated per-script list is in each repository's `DEPENDENCIES.md` — see
[Dependencies & provenance](/docs/dependencies/).

## Preprocessing and data management

Functional data are preprocessed with [fMRIPrep](https://fmriprep.org/) on
[BIDS](https://bids.neuroimaging.io/)-formatted input. Code and data are version-controlled with
[DataLad](https://www.datalad.org/), built on git and git-annex, with code pushed to GitHub and
data to [GIN](https://gin.g-node.org/).

Analyses run on the lab's shared Linux server rather than on individual machines. There, all
repositories above are already cloned in `/data/master_github_repos` and SPM12 is installed in
`/opt/KUL_apps/spm12`, with five lab edits to its defaults (e.g. a 180 s high-pass filter and a
memory cap) — see [the lab's edits to the shared SPM defaults](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#the-labs-edits-to-the-shared-spm-defaults).
Scripts run **headless** from the Linux command line by default; X2go is the alternative when you
want higher-resolution figures — see
[how to run scripts and publish reports](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#2-decide-how-you-will-run-scripts-and-publish-reports).

Containerised tools (fMRIPrep, MRIQC and, optionally, the Docker-only chp-seg for choroid plexus
segmentation) live in each study's `pipeline` subdataset and run through
`datalad containers-run` — see
[set up QC and preprocessing pipeline](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#set-up-qc-and-preprocessing-pipeline).

Every lab member also sets up [Claude Code with the MATLAB Agentic Toolkit](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#7-set-up-claude-code-with-the-matlab-agentic-toolkit-required)
on the server ([setup guide](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_Claude_setup.md)).

## Directory conventions

LaBGAScore assumes a consistent layout so that path-definition happens once and every downstream
script inherits it. In outline:

```
proj_<study>/          DataLad superdataset; each folder below is a subdataset
├── sourcedata/        raw data as it came off the scanner (backed up off GIN)
├── BIDS/              BIDS-converted data
├── pipeline/          containers: fMRIPrep, MRIQC, optionally chp-seg
├── mriqc/             quality-control output
├── derivatives/       preprocessing output, e.g. derivatives/fmriprep/
├── code/              study-specific copies of the adapted scripts
├── firstlevel/        per-model subject-level results
└── secondlevel/       group-level results and HTML reports
```

## Path definition

Each study starts from `LaBGAScore_prep_s0_define_directories.m`. It is generic — normally only
`study_prefix` changes — and is run from the superdataset root (it sets `rootdir = pwd`). It
resolves the directory structure above into variables (`BIDSdir`, `derivdir`, `codedir`, …),
checks that SPM12 is on the path and that `sourcedata`, `BIDS` and `derivatives/fmriprep` list the
same subjects, and every later script calls it. The details are in
[`prep/README.md`](https://github.com/labgas/LaBGAScore/blob/main/prep/README.md).

The heavy study-specific editing happens elsewhere: in the `events.tsv` script, the first-level
options script, and the second-level Group 1 scripts.

## Getting the code

LaBGAScore is **copied into a study repository and adapted**, not added to the path and called.
The scripts are canonical templates; numbered prefixes (`s0`, `s1`, `s2` …) mark pipeline order.
This means each study's analysis code is versioned with that study, rather than silently
drifting against a shared library. LaBGAScore's *functions* are the exception: they are called
from the shared clone on the path.

**Build each study's scripts from the current templates in the repositories, not from another
study's copies.** Study copies are frozen when they are made and drift — one measured set was
66 to 628 lines behind the templates. Use an older study only as an example of which values to
adapt — see
[downloading the second-level scripts](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#3-download-the-scripts-from-the-labgas-fork-of-the-canlab_help_examples-github-repo-to-your-code-subdataset-and-rename-them).

On the LaBGAS server the repositories are already cloned in `/data/master_github_repos`, so
there is nothing to clone there. Elsewhere:

```bash
git clone https://github.com/labgas/LaBGAScore.git
git clone https://github.com/labgas/CANlab_help_examples.git
git clone https://github.com/canlab/CanlabCore.git
git clone https://github.com/canlab/Neuroimaging_Pattern_Masks.git
git clone https://github.com/labgas/canlab_single_trials.git
git clone https://github.com/canlab/CanlabPrivate.git      # private: needs CANlab access
```

## Checking your scripts

Three checkers stand in for a test suite. Run all of them before launching a long chain —
together they take seconds, and each exists because of a specific failure that cost hours.

`LaBGAScore_check_all_scripts.m` runs MATLAB's Code Analyzer over every script in the
repository. It catches syntax errors and style problems. It does **not** catch undefined
variables or logic errors, so it complements code review rather than replacing it.

Two further checkers in LaBGAScore's `clean/` catch failures the Code Analyzer is
provably blind to — it reports zero messages on either of their test cases. Point them at
your study's model script folder, not at the repository:

```bash
python3 clean/use_before_def.py /data/proj_xxx/code/secondlevel/model_N_name
python3 clean/set_after_use.py  /data/proj_xxx/code/secondlevel/model_N_name
```

`use_before_def.py` finds an option **read above the line that defines it** — the script
then dies late, after the expensive work and before anything is saved. `set_after_use.py`
finds an option **set below the line that already consumed it** — nothing errors, the
default silently wins, and runs quietly overwrite each other's output. The second is
advisory: a variable legitimately reused for successive outputs trips it, so read those
rather than chase them.

Neither replaces reading the code. The catalogue they were distilled from is
[**"Eleven traps when adapting a template"**](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#eleven-traps-when-adapting-a-template)
in the workflow document — every entry is a real analysis that ran cleanly to completion
and produced the wrong answer. Read it before you adapt your first template.

## Citing LaBGAScore

LaBGAScore has versioned releases (currently
[v3.1.0](https://github.com/labgas/LaBGAScore/releases)); cite the version you used, as given in
its [`CITATION.cff`](https://github.com/labgas/LaBGAScore/blob/main/CITATION.cff) (GitHub's
"Cite this repository" button reads it).

---

**Next:** [BIDS conversion & prep]({{ '/docs/prep-bids/' | relative_url }})
[Source on GitHub](https://github.com/labgas/LaBGAScore){: .btn .btn--inverse}
