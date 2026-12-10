---
title: "Connectivity & RSA"
permalink: /docs/connectivity-rsa/
excerpt: "Representational similarity analysis, decoding accuracy, graph-theoretical connectivity and receptor-spatial correlation."
---

<div class="step-meta" markdown="0">
  <span><strong>Owner</strong> LaBGAS</span>
  <span><strong>Folders</strong> <code>cosmomvpa/</code> <code>decoding_toolbox/</code> <code>graphvar/</code> <code>juspace/</code></span>
</div>

Four folders in LaBGAScore wrap external toolboxes, each answering a question the core pipeline
does not. All four dependencies are installed separately.

## Representational similarity analysis — `cosmomvpa/`

Built on [**CoSMoMVPA**](https://www.cosmomvpa.org/). RSA asks whether the *geometry* of neural
responses matches a hypothesised structure: are conditions that are conceptually similar also
represented similarly in the brain?

Rather than testing whether a region responds more to A than B, RSA compares the full pattern of
pairwise dissimilarities against candidate models. This suits questions about how classes of
sensation relate to one another — for instance whether visceral and somatic stimulation share a
representational structure, or whether interoceptive signals from different organs converge.

`LaBGAScore_cosmomvpa_searchlight_rsa.m` runs a within-subject searchlight RSA from each
subject's `SPM.mat`, comparing neural dissimilarity matrices with behavioural ones (leave-one-run-out
cross-validation), then tests the maps at group level with permutation testing and TFCE.

## Decoding accuracy — `decoding_toolbox/`

Built on [**The Decoding Toolbox**](https://sites.google.com/site/tdtdecodingtoolbox/) (TDT),
with its own [`decoding_toolbox/README.md`](https://github.com/labgas/LaBGAScore/blob/main/decoding_toolbox/README.md). Two pipelines:

- **`LaBGAScore_decoding_SVM_between_subjects.m`** decodes *group membership* (e.g. patients
  versus controls) from subjects' first-level images, as a searchlight, in ROIs or whole-brain,
  with permutation testing and TFCE throughout. It has been overhauled and tested. The helper
  `LaBGAScore_export_scaled_contrasts.m` decides which feature space TDT actually sees.
- **`LaBGAScore_decoding_template_xclass_acc.m`** decodes *condition identity* within each
  subject (leave-one-run-out) and summarises at group level. It was repaired in 2026 but has not
  been re-run since.

Our [PLS-DA]({{ '/docs/mvpa-plsda/' | relative_url }}) and
[Elastic Net]({{ '/docs/mvpa-enet/' | relative_url }}) pipelines, by contrast, work on a
subjects × features matrix of ROI or parcel values. Use TDT when the question is *where* in the
brain information is present; use the LaBGAScore pipelines when the question is whether a
pattern across a set of regions predicts an outcome, and how reliably.

## Graph-theoretical connectivity — `graphvar/`

`LaBGAScore_prep_graphvar_input_from_conn.m` turns ROI-to-ROI connectivity from the
[CONN toolbox](https://web.conn-toolbox.org/) into inputs for
[**GraphVar**](https://www.nitrc.org/projects/graphvar/), which computes graph-theoretical
measures — degree, clustering coefficient, path length, modularity and related metrics. It can
also write inputs for NBS-Predict and BrainNetClass. It is not yet adapted to the standard LaBGAS
dataset layout.

Two choices dominate the results and should be made and reported explicitly: the **parcellation**
defining the nodes, and the **thresholding** applied to the connectivity matrix. Both change the
graph metrics substantially.

This pipeline produced the analyses in
[`proj-IBS-somatization`](https://github.com/labgas/proj-IBS-somatization).

## Receptor-spatial correlation — `juspace/`

Built on [**JuSpace**](https://github.com/juryxy/JuSpace). Tests whether a spatial brain map
correlates with the distribution of specific neurotransmitter receptors and transporters, derived
from independent PET atlases. Our two scripts cover a specific use:
`LaBGAScore_prep_juspace_input.m` gathers each subject's first-level condition or contrast images
for a second-level model as JuSpace input, and `LaBGAScore_juspace_corr_behav.m` correlates the
resulting per-subject spatial correlations with behavioural responses.

This is a way to give a spatial result a neurochemical interpretation: if a pattern tracks
serotonergic or dopaminergic receptor density, that constrains what mechanism might produce it.
Because brain maps are spatially autocorrelated, the null model matters — spatial
autocorrelation-preserving nulls, rather than naive permutation of voxels. Choose it in JuSpace;
our scripts do not add one.

<div class="canlab-note" markdown="1">
**Overlap with CANlab tools.** CanlabCore provides `atlas` objects, region-based extraction and
connectivity utilities, plus the multivariate signatures in
[Neuroimaging_Pattern_Masks](https://github.com/canlab/Neuroimaging_Pattern_Masks). For many
questions the CANlab machinery is sufficient and better integrated with the rest of the
pipeline — see the [object docs](https://canlab.github.io/docs/). Reach for these external
toolboxes when you need something they specifically provide.
</div>

---

**Next:** [Atlases & masks]({{ '/docs/atlases-masks/' | relative_url }})
[Source on GitHub](https://github.com/labgas/LaBGAScore){: .btn .btn--inverse}
