# In 140 DANDI datasets, the width of the log firing-rate distribution follows the dataset more than the brain region, and the standard presence-ratio filter halves it

## Summary

Many papers state that neuron firing rates follow a log-normal distribution (most neurons fire slowly, a few fire fast), with a similar width in different brain regions and species. Models use this width as a target. We measured it in public spike-sorted data from the DANDI archive: **140,686 units, 1,033 sessions and 140 datasets**, from mouse, rat, macaque, human and four other species. The test was pre-registered (`files/PREREGISTRATION.md`).

The width is the standard deviation of log10 firing rate across the units of one session and one brain region (one "group", 20 or more units). A width of 0.5 means that the middle two-thirds of neurons span about 1 order of magnitude in rate.

1. **The width is not universal.** The median width is 0.58 (95% CI 0.54 to 0.63), close to the textbook value. But only 57% of the 1,171 groups were in the pre-registered range 0.35 to 0.65 (the prediction was 75% or more). The range across datasets is 0.15 to 1.2.
2. **The dataset sets the width more than the brain region does.** In a mixed model of 773 region-labelled groups, the dataset variance was 5 times the region variance, and species variance was near zero. Dataset identity explained 44% of the variance beyond region. Region explained 6% beyond dataset.
3. **The inclusion rule changes the width directly.** In the same sessions:
   - The common presence-ratio filter (keep units with spikes in 90% or more of time blocks), plus amplitude-cutoff and refractory filters, narrowed the median width from **0.77 to 0.44**. This happened in 98% of 179 groups from 9 datasets.
   - Keeping only units labelled "good" narrowed it by 0.06 (80% of 95 groups, 15 datasets).
4. **The presence filter removes full-session sparse units, not drifting units.**
   - 52% of the units that fail the presence filter have spikes scattered over the whole session, at a median of 0.057 Hz.
   - A span test removes only the units whose spikes fill a much shorter part of the session than random scatter allows (drift, or appear and disappear). It changed the width very little (0.78 to 0.77), against 0.44 with the presence filter (95% of 160 groups wider).
   - The presence rule sets a rate floor of about 230/T Hz for a session of length T. In two Allen-pipeline datasets, the slowest retained unit sat exactly on this floor.
5. **One shared inclusion rule makes biology more visible, but not enough to rank regions.**
   - With the span filter applied to all datasets, the dataset share of the variance fell from 52% to 41%, and the region share rose from 8% to 18%.
   - But in 7 datasets that record 3 or more regions at the same time, the order of regions by width agreed only weakly between datasets (median pairwise Spearman ρ = 0.40; 3 of 9 pairs had the opposite sign). Thalamus was the narrowest region in 5 of 6 datasets.

**Conclusion.** In public data, the width of the "log-normal brain" is set mainly by which units each lab keeps. A widely used quality filter has a built-in rate floor that removes the slowest neurons and halves the width. Thus the fraction of very quiet neurons, and the width of the rate distribution, cannot be compared between data sets unless the inclusion rule is the same.

![Figure 1](files/fig1_dataset_effect.png)

![Figure 2](files/fig2_inclusion_rule.png)

## Question

Is the width of the log firing-rate distribution a biological constant across regions and species, as is often assumed? If it is not, what sets it?

## Data

| Item | Value |
|---|---|
| Source | DANDI Archive API, all public dandisets with "Units" in `variableMeasured` (187 of 688), on 2026-12-02 |
| Session sampling | At most 3 sessions per subject and 10 per dandiset, random with a fixed seed per dandiset; ecephys files preferred |
| Read method | Units table only, streamed with HTTP range reads (`remfile` + `h5py`): spike counts, first and last spike time, region labels, quality labels and metrics |
| Files | 1,490 tried, 1,129 read. Failures: 259 had no units table, 51 were over the 400 MB spike-time cap, 51 had other format errors |
| Excluded | Simulated, test and benchmark sets (000028, 001250, 001444, 000029, 000299, 000544, 001951, 000717, 000034, 000618). In vitro or ex vivo (001336, 001603, 001611, 001677). Sessions with more than 5,000 units-table rows |
| Final | 140,686 units, 1,033 sessions, 140 dandisets. Of the 114 dandisets with at least one group of 20 or more units: mouse 59, rat 26, macaque 14, human 12, marmoset 1, wasp 1, other 1 |
| Licenses | 128 dandisets CC BY 4.0, 10 CC0, 2 not recorded (000060, 000894; used in the analysis, not included in the shared unit table) |

The full list with versions, licenses and titles is in `files/dandisets_used.csv`.

## Methods

- **Rate.** The main rate is spike count / session span, where the span runs from the earliest to the latest spike in the session. A unit-span rate (count / own first-to-last spike) gave the same conclusions.
- **Region.** We took the first non-empty label from the unit-level region columns, then electrode location, then electrode-group location. JSON-formatted labels were parsed for their region field. Labels were mapped to 17 coarse regions by keyword rules (`analyze.py`). Groups with no usable label are "unknown" and are not in the region analyses.
- **Width.** w = SD of log10 rate per session × region group with 20 or more units. Skewness and the 5th, 50th and 95th percentiles were also computed.
- **Pre-registered tests.**
  - H1 (universal width).
  - H2 (variance components: a mixed model with crossed dandiset, species and coarse-region effects, checked with OLS adjusted R² parts).
  - H3 (width vs session length within datasets, and negative skew).
  - H4 (5th-percentile rate vs session length).
  - Confidence intervals come from bootstraps over dandisets.
- **Curation test.** In datasets with labels (good/mua/noise) or with presence ratio, amplitude cutoff and ISI violations, we computed w for all units and for each subset in the same groups. Inference uses a Wilcoxon test on the per-dandiset median differences.
- **Span test (Addendum B).** For n spikes scattered at random over span T, the span fraction x = (t_last − t_first)/T has CDF F(x) = n x^(n−1) − (n−1) x^n. A unit with F < 0.001 is "partial-span". We pre-registered B1 to B3 before we ran this test.

## Results

| Test | Result | Pre-registered outcome |
|---|---|---|
| H1 median width | 0.58 [0.54, 0.63] | — |
| H1 groups in 0.35–0.65 | 57% [46%, 67%] (prediction ≥ 75%) | **Not supported** |
| H2 variance components (dandiset / region / species / residual) | 0.0153 / 0.0031 / 0.0002 / 0.0144 | **Supported** (dandiset > region) |
| H2 adjusted R²: dandiset beyond region / region beyond dandiset | 0.44 / 0.06 | |
| H3 width vs log10 session length, within datasets | +0.04 per decade [−0.01, +0.09], p = 0.08 | Not supported (unit-span rate: p = 0.02) |
| H3 median skewness of log rate | −0.24 [−0.40, −0.08] | Supported |
| H4 5th-percentile rate vs session length (log-log slope) | −0.52 [−0.90, −0.14] (prediction −1.3 to −0.7) | **Not supported** |
| Units per group, across datasets / within datasets | ρ = 0.37 / slope −0.002 [−0.05, +0.04] | Exploratory: yield is not the cause within datasets |
| All → "good" units (same groups) | 0.80 → 0.68; 80% narrower; p = 0.0003 (15 datasets) | Exploratory |
| All → presence + amplitude + ISI filters | 0.77 → 0.44; 98% narrower; p = 0.008 (9 datasets) | Exploratory |
| B1: presence-fail units that are partial-span | 48% (prediction > 50%); the other 4,152 are full-span at 0.057 Hz median | **Not supported** |
| B2: span filter vs presence filter (same groups) | 0.77 vs 0.44; span wider in 95% of 160 groups; p = 0.008 | **Supported** |
| B3: dandiset share / region share, all units → span filter | 0.52 → 0.41 / 0.085 → 0.18; ΔR² dandiset −0.08 [−0.11, −0.02], region +0.03 [+0.01, +0.06] | **Supported** |
| Region order across 7 multi-region datasets | median pairwise ρ = 0.40; 3 of 9 pairs negative; thalamus narrowest in 5 of 6 | Exploratory |
| Slowest retained unit vs 230/T floor | at the floor (0.01 decade) in 000363 and 001950; 0.5–1.1 decades above it in 6 others | Exploratory |

All values are in `files/out/*.json`.

## Interpretation

The pre-registered question was whether the width is a biological constant. It is not constant, and most of its variation follows the data source. Two findings show that part of this is a measurement effect, not lab-specific biology:

- **The same sessions give different widths with different inclusion rules.** The largest effect comes from the presence-ratio filter. It is a standard rule in the Allen Institute and IBL pipelines and in SpikeInterface.
- **The filter's effect is a rate floor, not removal of bad units.** A unit that fires at 0.05 Hz in a 1-hour session cannot have spikes in 90% of 100 time blocks. Half of the units that the filter removes fire sparsely through the whole session, which a drifting unit does not do.

We cannot say from units tables alone whether these sparse units are real neurons: 20% were labelled "good" and 28% "mua", and many have a high amplitude cutoff. So the true width is not known. It is between the filtered value (about 0.44) and the unfiltered value (about 0.77), and it depends on how many of the quiet units are real. This is the "dark matter" question of how many neurons are nearly silent (Shoham et al. 2006). Current public pipelines do not answer it; their inclusion rules decide it.

**Practical rule.** Report the inclusion rule with any rate distribution. Do not compare widths, or fractions of quiet neurons, between data sets with different rules. A span test removes drifting units without the rate floor of a presence filter.

**Testable predictions.**
1. If the same raw recordings are sorted with one pipeline and no presence filter, the dataset share of width variance will fall below the 41% seen here.
2. In recordings with ground truth for sparse neurons (for example juxtacellular or optotagged cells), most full-span units at about 0.05 Hz will be real neurons: their waveforms will be stable and isolated.
3. Thalamus will have a narrower log-rate distribution than cortex under one shared pipeline.

## Limitations

- **Coarse region labels.** Region labels are heterogeneous and were mapped with keyword rules. Many groups are "unknown" (no label), so the region analyses use 51 datasets. Layers and cell types are not separated.
- **Uncontrolled conditions.** Brain state, task, anesthesia and probe type are not controlled. They are part of the "dataset" effect, together with pipeline and curation.
- **Missing large sessions.** Sessions with more than 50 million spikes (the 400 MB cap) were not read. These include all sessions of 001191, 001417 and 001637 and some IBL and MAP sessions. At most 10 sessions per dataset were sampled.
- **Session span estimate.** The span is estimated from the spikes, not from the recording metadata. Datasets with concatenated or gapped epochs can make the span too long. Width is scale-free, so units errors (for example timestamps in samples) do not change w.
- **The span test assumes random scatter.** A neuron that is silent during one long epoch (for example sleep at the end of a session) is flagged as partial-span even if it is well isolated.
- **Pipeline-specific metrics.** Presence-ratio definitions differ between pipelines, which is why the 230/T floor applies exactly only to Allen-style 100-block metrics.
- **Curation subsets are small.** The curation tests use 8 to 15 datasets, mostly Neuropixels with Kilosort.

## Reproduction

```sh
uv venv -p 3.11 .venv && uv pip install --python .venv/bin/python \
  numpy scipy pandas statsmodels matplotlib h5py remfile requests pyarrow
export LN_ROOT=$PWD            # folder that will hold data/
mkdir -p data
# 1. dandiset list and metadata (writes data/dandisets.json, data/dandiset_meta.json): see list_dandisets.py
python files/list_dandisets.py
# 2. stream units tables (about 1 hour, 6 processes; rerun to retry failures)
python files/extract_units.py
# 3. analysis
cd files
python analyze.py && python curation_test.py && python span_test.py && python extra_checks.py && python make_figures.py
```

Results depend on the DANDI versions in `files/dandisets_used.csv`. `files/unit_table.parquet` holds the per-unit table (138,573 units from the 138 dandisets with a recorded license): dataset, session, species, region, spike count, first and last spike, session span, rates and span-test values. With it, the width, variance and span analyses can be repeated without streaming. The curation tests need the quality columns, so for them run step 2 again. The intermediate files `units_all.parquet`, `units_span.parquet` and `curation_units.parquet` are written by the scripts and are not in the bundle.

## References

- Buzsáki G, Mizuseki K (2014). The log-dynamic brain: how skewed distributions affect network operations. *Nat Rev Neurosci*. doi:10.1038/nrn3687
- Mizuseki K, Buzsáki G (2013). Preconfigured, skewed distribution of firing rates in the hippocampus and entorhinal cortex. *Cell Rep*. doi:10.1016/j.celrep.2013.07.039
- Shoham S, O'Connor DH, Segev R (2006). How silent is the brain: is there a "dark matter" problem in neuroscience? *J Comp Physiol A*. doi:10.1007/s00359-006-0117-6
- Hill DN, Mehta SB, Kleinfeld D (2011). Quality metrics to accompany spike sorting of extracellular signals. *J Neurosci*. doi:10.1523/JNEUROSCI.0971-11.2011
- Siegle JH et al. (2021). Survey of spiking in the mouse visual system reveals functional hierarchy. *Nature*. doi:10.1038/s41586-020-03171-x
- Buccino AP et al. (2020). SpikeInterface, a unified framework for spike sorting. *eLife*. doi:10.7554/eLife.61834
- International Brain Laboratory et al. (2025). Reproducibility of in vivo electrophysiological measurements in mice. *eLife*. doi:10.7554/eLife.100840
- Rübel O et al. (2022). The Neurodata Without Borders ecosystem for neurophysiological data science. *eLife*. doi:10.7554/eLife.78362
- All 140 source dandisets: `files/dandisets_used.csv`.
