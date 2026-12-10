---
title: "PET"
permalink: /docs/pet/
excerpt: "The TSPO PET pipeline: BIDS conversion, preprocessing, kinetic modelling with an arterial input function, and multivariate analysis."
---

<div class="step-meta" markdown="0">
  <span><strong>Owner</strong> LaBGAS</span>
  <span><strong>Folder</strong> <code>pet/</code></span>
  <span><strong>Repository</strong> LaBGAScore</span>
</div>

PET runs through several of our research lines: receptor imaging of dopamine, opioid and
endocannabinoid systems in the [appetite and food reward line]({{ '/research/#appetite-food-intake--reward' | relative_url }}),
and TSPO imaging of neuroinflammation with simultaneous PET-MR in our patient studies (e.g.
DISCOVERIE, CFS).

**What `pet/` currently scripts is the TSPO pipeline** — dynamic [¹⁸F]DPA-714 PET with an
arterial input function. Receptor-tracer analyses are not (yet) scripted in the repository.
`pet/` has no README of its own; the scripts are described in
[LaBGAScore's domain overview](https://github.com/labgas/LaBGAScore/blob/main/README.md#domain-by-domain-overview).

## The TSPO pipeline

1. **BIDS conversion** — `KUL_dcm2bids.sh`, completed for PET by `LaBGAScore_pet_dcm2bids.m`
   (dynamic PET plus the ZTE image used for MR-based attenuation correction on the scanner)
2. **Preprocessing** — `LaBGAScore_pet_preprocess_data.m`, adapted from the KU Leuven
   LCN12 PET-processing code vendored in `pet/functions/`
3. **Kinetic modelling** — `LaBGAScore_pet_model_TSPO_DPA714.m`: metabolite-corrected arterial
   input (Hill model for the parent fraction), regional Logan volume of distribution and K1,
   optionally voxel-wise Logan images, with atlas labels in the output tables.
   `LCN_DPA714_analysis_metab.m` documents how the Hill model was chosen over four alternatives;
   it is unadapted legacy code, kept for the record
4. **Second level** — `LaBGAScore_pet_a_set_up_paths_always_run_first`, `…a2_set_default_options`,
   `…prep_1`, `…prep_2` and `…prep_4` mirror the fMRI second-level templates: parametric images
   become `fmri_data` objects with quality control, and can have signatures applied

## Multivariate analysis of PET data

`LaBGAScore_pet_run_plot_PLS_ENet_pipeline.m` runs the
[PLS-DA]({{ '/docs/mvpa-plsda/' | relative_url }}) and
[Elastic Net]({{ '/docs/mvpa-enet/' | relative_url }}) pipelines on the regional output of the
kinetic model, with covariates such as TSPO genotype regressed out inside every
cross-validation fold — never beforehand on the full sample. Regional PET values suit these
pipelines well: strongly correlated features, modest sample sizes.

For relating spatial patterns to receptor distributions, see
[JuSpace]({{ '/docs/connectivity-rsa/' | relative_url }}).

{: .notice--info}
This page is an orientation rather than a manual. Scripts, exact model implementations and their
options are in the repository, which is the source of truth.

---

**Next:** [MR spectroscopy]({{ '/docs/mrs/' | relative_url }})
[Source: `pet/`](https://github.com/labgas/LaBGAScore/tree/main/pet){: .btn .btn--inverse}
