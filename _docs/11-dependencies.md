---
title: "Dependencies & provenance"
permalink: /docs/dependencies/
excerpt: "What each script depends on, and how to record which version of those dependencies produced a given result."
---

<div class="step-meta" markdown="0">
  <span><strong>Owner</strong> LaBGAS</span>
  <span><strong>Repository</strong> LaBGAScore</span>
  <span><strong>Folder</strong> <code>clean/</code></span>
</div>

Analysis scripts are copied into a study's `code` subdataset and adapted there, so
every project keeps its own frozen copy. Their **dependencies are not frozen**:
[CanlabCore](https://github.com/canlab/CanlabCore), our
[fork of CANlab_help_examples](https://github.com/labgas/CANlab_help_examples),
CanlabPrivate, canlab_single_trials and the rest are shared clones that keep moving
underneath the scripts.

That gap is the practical reproducibility problem in this workflow. A result from
eighteen months ago can be re-read in its HTML report, but until recently nothing
recorded *which version of CanlabCore produced it*.

## Two questions, two tools

**Going forward — record it at run time.** Publish a script with
`LaBGAScore_prov_publish` instead of MATLAB's `publish`, and the HTML report gains a
Provenance section listing the commit of every dependency the script reaches, plus a
machine-readable copy in the model's `results/notes/`.

```matlab
% instead of
publish('cfs_secondlevel_m14_s7_c2a_second_level_regression', 'outputDir', htmlsavedir)

% use
LaBGAScore_prov_publish('cfs_secondlevel_m14_s7_c2a_second_level_regression', htmlsavedir)
```

In practice you rarely call it by hand. Scripts are normally run **headless**, from the
Linux command line, which publishes through `LaBGAScore_prov_publish` and additionally
checks that the run actually worked:

```bash
/data/master_github_repos/LaBGAScore/clean/labgascore_run_headless.sh -d /data/proj_xxx \
    -s proj_secondlevel_m1_s0_a_set_up_paths_always_run_first \
    -a data_objects.mat \
    proj_secondlevel_m1_s4_prep_2_load_image_data_and_save
```

For long chains, prepend `setsid nohup … > run.log 2>&1 < /dev/null &`, so the run survives
logging out.

That last point is easy to miss and expensive: **`publish` catches a script's error into
the HTML report and then returns normally.** No exception, exit status 0, report file
present. A chain of scripts can report success from beginning to end while one of them died
partway — sometimes after an hour of computation and before anything was saved.
`LaBGAScore_run_reports`, which the wrapper calls, reads each report back and fails on the
error markup, and can assert that the results file the script should have written exists.

**Looking back — reconstruct it.** For analyses already run,
`LaBGAScore_prov_resolve_retrospective` recovers the same information after the fact.
It works because two records survive independently. Every artifact carries its own date:
a published report has its run date, the MATLAB version and its complete source embedded
in the HTML; a result `.mat` has a `Created on:` stamp in its file header, with a time of
day, which survives git-annex. And every clone keeps a **git reflog** recording which
commit it actually had checked out, and when. Intersecting the two gives the commit that
was genuinely in place.

This matters more than it sounds: only a handful of scripts per model are ever published
to HTML — the `prep_` scripts write `.mat` files instead — so resolving reports alone
would leave most of the pipeline undocumented. Output is one page per *run*, grouping a
script's report with the `.mat` files it wrote. Existing files are never modified.

<div class="canlab-note" markdown="1">
**Protect the reflogs first.** Git prunes reflog entries after 90 days by default, and
it happens silently during garbage collection. The reflog cannot be reconstructed
afterwards — a commit's own date says nothing about when your clone moved to it.
`clean/labgascore_prov_protect_reflogs.sh` disables expiry; it has already been run on all
clones on the LaBGAS server, so run it yourself only on another machine. Archive the reflogs
periodically with `LaBGAScore_prov_protect_reflogs` in MATLAB, so the record survives a
re-clone — see [do this first](https://github.com/labgas/LaBGAScore/blob/main/clean/README_provenance.md#do-this-first).
</div>

## Figures depend on how you ran the script

Headless — the default — `publish()` **prints** figures rather than capturing them from a
screen, so no display setting affects them and their size is not limited by the 1024×768,
72 dpi virtual screen headless MATLAB reports. The only thing you give up is pixel density.

Run interactively in X2go when you want higher-resolution figures (96–144 dpi). There
`publish()` **captures** figures from the screen, so the size and DPI of your session decide
how they come out — and a figure larger than the session window is captured at display size
instead. Two consequences the workflow handles explicitly:

- Figure size is set in **inches**, not pixels, because MATLAB font sizes are in points.
  The request is treated as a maximum and scaled down to fit the display, preserving the
  aspect ratio.
- Every report records the session's screen geometry, DPI and the resulting figure
  dimensions, and flags figures whose size was decided by the display rather than the
  script — so a difference between two people's reports is measurable rather than
  puzzling.

Run `LaBGAScore_check_display` to see what your own session can produce — it applies to the
interactive route only. Both routes, and the recommended X2go settings per screen size, are
in section 2 of the
[fMRI analysis workflow](https://github.com/labgas/LaBGAScore/blob/main/LaBGAS_fMRI_analysis_workflow.md#2-decide-how-you-will-run-scripts-and-publish-reports).

## What a commit hash does and does not tell you

A hash alone is not enough, because shared clones accumulate uncommitted local edits.
The tooling therefore also reports **which modified files a given script actually
reaches**, using a call graph built with `mtree`. In practice most repository/script
pairs come back clean, and the few that do not are named precisely rather than left as
a blanket warning.

What genuinely cannot be recovered is whether a dependency was dirty *at the time* —
uncommitted work is not timestamped anywhere. That limit is stated in the output rather
than glossed over.

## Dependency overview

The tables below are generated by `LaBGAScore_dep_report`, which parses each script
with `mtree` and resolves every called name against an index of the installed toolboxes.
Full per-script detail lives in each repository's `DEPENDENCIES.md` — at the root for
LaBGAScore, and in `Second_level_analysis_template_scripts/` for the CANlab fork, where it
covers the 20 second-level templates LaBGAS actively maintains, plus five helper functions
for MVPA on a covariate, rather than the ~113 scripts present.

Resolution is deliberately conservative: only an unambiguous, repository-unique call can
introduce a dependency. Names that several toolboxes define, MATLAB's own builtins, and
`obj.name` reads (which are usually object properties, not method calls) can reinforce a
dependency the script already has, but never create one.

{% if site.data.dependencies %}
{% for repo in site.data.dependencies.repos %}

### {{ repo[0] }}

{% assign withdeps = repo[1].scripts | where_exp: "s", "s.depends_on.size > 0" -%}
{%- assign nall = repo[1].scripts | size -%}
{%- assign nwith = withdeps | size -%}
{%- assign nwithout = nall | minus: nwith -%}
{%- comment -%}
The two repositories differ: LaBGAScore publishes DEPENDENCIES.md from its root on main,
the CANlab fork from Second_level_analysis_template_scripts/ on master. A single hardcoded
link 404s for one of them.
{%- endcomment -%}
{%- if repo[0] == "CANlab_help_examples" -%}
{%- assign depurl = "https://github.com/labgas/CANlab_help_examples/blob/master/Second_level_analysis_template_scripts/DEPENDENCIES.md" -%}
{%- else -%}
{%- assign depurl = "https://github.com/labgas/LaBGAScore/blob/main/DEPENDENCIES.md" -%}
{%- endif %}
{{ nwith }} of {{ nall }} scripts depend on another repository (generated {{ repo[1].generated | slice: 0, 10 }}).
{% if nwithout > 0 %}The other {{ nwithout }} have no resolved dependency outside their own repository and are not listed here; [`DEPENDENCIES.md`]({{ depurl }}) has all {{ nall }}.{% else %}Full detail in [`DEPENDENCIES.md`]({{ depurl }}).{% endif %}

| Script | Domain | Depends on | Direct calls |
|---|---|---|---:|
{% for s in withdeps -%}
| `{{ s.name }}` | {{ s.domain }} | {% for d in s.depends_on %}{{ d.repo }}{% unless forloop.last %}, {% endunless %}{% endfor %} | {{ s.n_direct }} |
{% endfor %}

{% endfor %}
{% else %}
*Dependency data has not been collected yet. It is refreshed from each repository's
published `dependencies.yml` by `scripts/refresh_dependencies.py`.*
{% endif %}

## Reading the caveats

Resolution is static analysis, and MATLAB makes some of it genuinely undecidable. The
generated documents mark every uncertain edge rather than guessing:

- **`ambiguous`** — several classes define the name. `threshold` exists in `@atlas`,
  `@glm_map`, `@image_vector` and `@statistic_image`; deciding which one runs needs
  type inference these workspace-chained scripts do not support. All candidates are
  listed.
- **`dotcall`** — called as `obj.name(...)` and matched to a class method by name; it
  could also be a struct field.
- **`dynamic`** — the file uses `feval`/`eval`/`str2func`, so its real call set cannot
  be recovered statically at all.
- **`unparseable`** — the file has a syntax error. There are a handful of these in the
  CANlab tree, which is why MATLAB's own `requiredFilesAndProducts` is not used: it
  aborts on the first one it meets.
