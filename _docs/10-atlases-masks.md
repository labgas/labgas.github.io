---
title: "Atlases & masks"
permalink: /docs/atlases-masks/
excerpt: "Atlas and mask generation, ready-made brain templates, and the CANlab pattern masks that underpin signature analyses."
---

<div class="step-meta" markdown="0">
  <span><strong>Owner</strong> LaBGAS + CANlab</span>
  <span><strong>Folder</strong> <code>atlas_mask_tools/</code></span>
  <span><strong>Depends on</strong> Neuroimaging_Pattern_Masks</span>
</div>

`atlas_mask_tools/` holds two scripts that build masks and ROI sets from atlas parcels, and a
library of ready-made gray-matter and whole-brain masks plus one MNI152 template for display.
[`atlas_mask_tools/README.md`](https://github.com/labgas/LaBGAScore/blob/main/atlas_mask_tools/README.md) is the reference.

<div class="canlab-note" markdown="1">
**Most of what you need is already in CANlab.**
[Neuroimaging_Pattern_Masks](https://github.com/canlab/Neuroimaging_Pattern_Masks) is a large,
curated collection of parcellations, region masks and published multivariate signatures, and
CanlabCore's `atlas` object provides the methods for working with them — selecting regions,
combining atlases, extracting data. The
[CANlab atlas documentation](https://canlab.github.io/docs/) is the reference. Build a custom
mask only when nothing suitable exists.
</div>

## What we build on top

- **A binary mask** from atlas parcels (`LaBGAScore_atlas_binary_mask_from_atlas.m`) — to
  restrict an analysis to a region, e.g. an SVM inside a reward mask.
- **A set of ROIs** (`LaBGAScore_atlas_rois_from_atlas.m`) — to report one value per region,
  e.g. an ROI analysis with eight a priori targets. The second-level `prep_3a` loads it by name
  — see [who consumes the output](https://github.com/labgas/LaBGAScore/blob/main/atlas_mask_tools/README.md#who-consumes-the-output).

Both are worked examples built on one study's reward regions: keep the structure, rewrite the
atlas names and labels for yours. Regions can be drawn from any of an atlas's three granularity
levels, and since 2026-11-26 a level may be left empty; `strict_labels` stops a label that matches
nothing, and `prob_threshold` sets the probability threshold — see
[granularity levels](https://github.com/labgas/LaBGAScore/blob/main/atlas_mask_tools/README.md#granularity-levels).

**Choosing a bundled mask.** A higher trailing number means a sparser mask. The usual choices are
`gm_mask_canlab2023_coarse_fmriprep20_0_20` (gray matter, 2 mm, second level) and
`brain_mask_fmriprep20_template_1000` (whole brain) — see
[choosing a mask](https://github.com/labgas/LaBGAScore/blob/main/atlas_mask_tools/README.md#choosing-a-mask). Build region-specific masks with the scripts rather than
hand-editing an existing one, so the parcel provenance is saved with it.

## Coverage matters here

Ventral brain regions suffer signal dropout in EPI, and those are exactly the regions our
research lines care about. Two practical consequences:

- Check the **group coverage mask** before interpreting any ROI result. A region can appear
  null simply because half the subjects have no usable signal there.
- Restrict analyses to voxels with adequate coverage across subjects, and report the
  restriction.

## Signatures

Published multivariate signatures — NPS, SIIPS, PINES and others in
[Neuroimaging_Pattern_Masks](https://github.com/canlab/Neuroimaging_Pattern_Masks) — are applied
as *a priori* measures during
[second-level analysis]({{ '/docs/secondlevel/' | relative_url }}). Applying an established
signature is a far stronger test than an exploratory whole-brain search, because the pattern and
its interpretation were fixed before your data existed.

The batch pipeline produces a dedicated signature response report. See
[the CANlab batch documentation](https://canlab.github.io/batch/).

---

**Next:** [Dependencies & provenance]({{ '/docs/dependencies/' | relative_url }})
[Source: `atlas_mask_tools/`](https://github.com/labgas/LaBGAScore/tree/main/atlas_mask_tools){: .btn .btn--inverse}
[CANlab pattern masks](https://github.com/canlab/Neuroimaging_Pattern_Masks){: .btn .btn--inverse}
