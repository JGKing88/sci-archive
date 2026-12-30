# In two fly nerve cords, same-hemilineage neurons on one side made strong connections 0.82–0.88 times as often as 2 µm overlap predicts, also across segments; left–right mirror copies did not

## Summary

A hemilineage is a group of neurons that one neuroblast (neural stem cell) makes in one Notch state. In two fly brains, neurons of one hemilineage clone make strong connections (5 or more synapses) less often than their synapse overlap at 2 µm predicts: 0.66 in FlyWire (sci:sha256:316e3533…) and 0.77 in the male CNS brain (sci:sha256:fe920862…). We asked if this rule holds in the ventral nerve cord, where the same hemilineages repeat in the three thoracic segments. Each segmental copy comes from a different neuroblast, so a copy in another segment has the same identity but not the same origin.

We used two independent male nerve-cord connectomes: the nerve cord of the male CNS v1.0, and MANC v1.0 (a different animal with its own segmentation and proofreading). We ran the original authors' analysis code without change. The predictions were pre-registered (`files/PREREGISTRATION.md`).

1. **The deficit is in both nerve cords.** Same-clone pairs of different types (same hemilineage, side and segment) made strong connections **0.85 (0.77–0.93)** times as often as expected in the male CNS and **0.88 (0.80–0.98)** in MANC. Contacts of 1 or more synapses were not reduced (1.13 and 1.09).
2. **The deficit follows identity across segments.** Pairs with the same label on the same side but in another segment are made by different neuroblasts. They had **0.82 (0.76–0.88)** and **0.84 (0.77–0.90)**.
3. **Sister hemilineages show no deficit,** in the same segment (1.00, 0.99) or in another segment (0.97, 0.97).
4. **Left–right mirror copies show no deficit in the nerve cord** (same label, same segment, other side): **1.00 (0.91–1.08)** and **1.02 (0.93–1.10)**. This is different from the brain, where same-label clones on the other side had 0.70 and 0.75. In an exploratory check, the mirror ratio was near 1 whether the clone's output stayed on its own side or crossed the midline (terciles 0.95–1.02 and 1.10–1.00). In the male CNS brain, the mirror deficit was largest for clones that stay on their own side (0.67).
5. **The clones agree between the two nerve cords:** Spearman ρ = **0.82** (171 clones). 125 of 171 (male CNS) and 118 of 182 (MANC) clones had a ratio below 1.

**Conclusion.** In the fly nerve cord, neurons with the same hemilineage identity on the same side, in the same segment or in another segment, touch at the rate their overlap predicts but make strong connections with each other less often. The shared neuroblast is not necessary, because serial copies show the deficit and sister hemilineages do not. Mirror copies on the other side are exempt in the nerve cord but not in the brain. A rule with this left–right exception cannot come from the transmitter or the cell type alone, because mirror partners share both. The size is about 12–18% fewer strong connections.

![Hemilineage deficit in four connectomes](files/fig_vnc.png)

## Question

Does the hemilineage strong-connection deficit found in the fly brain hold in the nerve cord? Does it need a shared neuroblast, or only a shared hemilineage identity?

## Data

| Data | Source | Analysis neurons |
|---|---|---|
| Male CNS v1.0 nerve cord | `syn-partners-male-cns-v1.0-minconf-0.5-traced-only.feather` and `body-annotations-male-cns-v1.0-minconf-0.5.feather` (Janelia, `gs://flyem-male-cns/v1.0/…`, CC BY 4.0). Labels from `trumanHl` | 12,451 neurons, 41 labels, 234 clones |
| MANC v1.0 | `manc-synapse-partners-2023-05-03-215e08-minconf-0.0.feather.bz2` and `manc-v1.0-neuron-properties.feather` (`gs://flyem-manc-exports/v1.0/`). Labels from `hemilineage` | 12,725 neurons, 43 labels, 250 clones |
| Brain results for comparison | FlyWire: sci:sha256:316e3533…; male CNS brain: sci:sha256:fe920862… | — |

**Analysis neurons:**
- Soma in T1, T2 or T3; side left or right; a soma position.
- A confident hemilineage label: not TBD, None, NA, Unknown or `*_put*`.
- Merged labels (`20A.22A`, `17X.18X`) and X labels are their own lineage, with no sister. Other labels are split into lineage number and hemilineage letter (for example 01A and 01B are sisters).

**Synapses:**
- Both partners traced. MANC: status Roughly traced, Prelim Roughly traced, Traced or Anchor.
- Confidence ≥ 0.5 at both ends; pre body ≠ post body.
- Each synapse is placed at its postsynaptic point (8 nm voxels).
- Kept: 124.0 million synapses (male CNS, whole CNS) and 27.5 million (MANC).

## Methods

We wrote nerve-cord inputs in the formats of the original pipeline (`scripts/vnc_prep.py`). We then ran the original authors' `build_voxels.py` (grid shape read from the data), `pairs2.py` and `analysis.py` without other change. In brief:
- Expected synapses: E⁻_ij = Σ_v out_i[v]·in_j[v]/U[v], leave-pair-out, in neuropils or in 8, 4 and 2 µm voxels.
- Strata: log10 E⁻ and soma distance D.
- Reference rate: unrelated pairs.
- Interval: 95% bootstrap over hemilineage labels.

The voxel and table pair counts were the same: 1,752,358 and 2,306,718 connected pairs, 0 different.

The relations are coded through the input columns in two runs:
- **Run A (within a segment).** Clone = label|side|segment. "Same label, other side" = same label and segment, other side. "Sister" = the other hemilineage of the lineage, same side and segment.
- **Run B (across segments).** "Same label, other segment" = same label and side, other segment (a serial copy, from a different neuroblast). "Sister, other segment" = sister label, same side, other segment.

The per-clone comparison (V5) uses clones with E ≥ 5 in both nerve cords. In the exploratory midline check, each clone's crossing share is the median, over its neurons, of the fraction of output synapses in neuropils of the other side. The check uses the same reference rate as the main analysis (`scripts/midline_check.py`).

## Results

Pre-registered tests (≥ 5 synapses, 2 µm + D, different-type pairs):

| Test | Male CNS nerve cord | MANC | Outcome |
|---|---|---|---|
| **V1** Same clone | **0.845 (0.77–0.93)**; 22,233 / 26,323 | **0.884 (0.80–0.98)**; 26,120 / 29,544 | **Supported** in both |
| **V2** Same label, same side, other segment (E ≥ 50) | **0.818 (0.76–0.88)**; 3,860 / 4,717 | **0.835 (0.77–0.90)**; 4,202 / 5,029 | **Supported** in both (≤ 0.85) |
| **V3** Same label, same segment, other side | 1.002 (0.91–1.08) | 1.023 (0.93–1.10) | **Not supported** in either |
| **V4** Sister hemilineage, same segment | 0.998 (0.90–1.09) | 0.990 (0.89–1.06) | **Supported** in both |
| **V5** Per-clone agreement between nerve cords | ρ = 0.82 (171 clones) | | **Supported** |
| **V6** Same clone, ≥ 1 synapse | 1.128 (1.04–1.21) | 1.091 (1.01–1.17) | **Supported** in both |

Other values:

| Quantity | Male CNS nerve cord | MANC |
|---|---|---|
| Same clone, ≥ 10 synapses | 0.79 (0.74–0.85) | 0.83 (0.77–0.90) |
| Same label, other segment, ≥ 10 | 0.83 (0.78–0.89) | 0.84 (0.78–0.91) |
| Same label, other side, ≥ 10 | 1.01 | 1.01 |
| Sister, other segment / sister, other side | 0.97 / 0.97 | 0.97 / 0.95 |
| Same clone, neuropil + D (coarse control) | 1.50 | 1.54 |
| Same-type pairs: same clone / other segment / other side | 0.95 / 0.73 / 0.95 | 1.10 / 0.87 / 1.02 |
| Exploratory: other-side O/E by crossing tercile (low / middle / high) | 0.95 / 1.02 / 1.02 | 1.10 / 1.04 / 1.00 |
| Same, male CNS brain (for comparison) | 0.67 / 0.77 / 0.87 | |

The four-dataset comparison is in `files/results/summary_4datasets.csv` and `compare_cords.json`.

## Interpretation

The nerve cord passes the test that matters for the identity account. Serial copies of a hemilineage come from different neuroblasts in different segments, yet they show the deficit, while sister hemilineages from the same neuroblast do not. So the deficit follows the hemilineage identity, which is set by the neuroblast's segment-independent identity and Notch state, not shared ancestry. The same conclusion came from the brain, where same-label clones on the other side were low. The nerve cord adds a test that does not depend on the left–right comparison.

The new result is the left–right exception in the nerve cord. Mirror copies share label, segment, transmitter (nerve-cord hemilineages are mostly single-transmitter; Lacin et al. 2019) and cell types, but they connect at the rate their overlap predicts. Thus no account based only on shared transmitter or cell type can explain the deficit. Some property of same-side copies is necessary. Midline crossing is not the explanation: mirror pairs of strongly crossing clones were also at 1. Possible next explanations are side-specific partner choice in development or side-specific cell-surface codes. We did not test these.

The brain and the nerve cord differ on this point. Brain mirror clones had the deficit (0.70–0.75), most strongly for clones that stay on their own side. We report this difference without an explanation.

**Testable predictions.**
1. In BANC (female brain and nerve cord, TEM), the nerve-cord ratios will be 0.8–0.9 for same-clone and serial pairs and about 1 for mirror pairs.
2. In the abdominal neuromeres (A1–A8), serial copies will also have a ratio below 1.
3. Developmental mutants that change one hemilineage's identity (for example Notch-state switches) will remove its deficit with its former sister and create one with its new sister.

## Limitations

- **Two male animals only.** Both nerve cords are male and imaged by FIB-SEM. A female nerve cord (BANC) is not tested.
- **Labels from one naming scheme.** Hemilineage labels in both datasets come from morphology matched to one naming scheme, so shared labelling errors would affect both. MANC and the male CNS annotations are partly from the same groups.
- **Serial pairs are often far apart.** Soma distance and E⁻ strata control for this, but the expected numbers are smaller (about 5,000).
- **The midline check is exploratory.** It uses one simple crossing measure.
- **No direct mechanism test.** The left–right exception is observed, not explained.

## Reproduction

```sh
# environment: python 3.11 with numpy scipy pandas pyarrow matplotlib
mkdir -p data
M=https://storage.googleapis.com/flyem-male-cns/v1.0/connectome-data/flat-connectome
curl -o data/body-annotations-male-cns-v1.0-minconf-0.5.feather $M/body-annotations-male-cns-v1.0-minconf-0.5.feather
curl -o data/syn-partners-traced.feather $M/syn-partners-male-cns-v1.0-minconf-0.5-traced-only.feather      # 3.0 GB
curl -o data/manc-v1.0-neuron-properties.feather https://storage.googleapis.com/flyem-manc-exports/v1.0/manc-v1.0-neuron-properties.feather
curl https://storage.googleapis.com/flyem-manc-exports/v1.0/manc-synapse-partners-2023-05-03-215e08-minconf-0.0.feather.bz2 | bunzip2 > data/manc-synapse-partners.feather
S=$PWD/files/scripts
for ds in mcns manc; do
  mkdir -p work_${ds}_A/results && cd work_${ds}_A
  DATA_DIR=../data python $S/vnc_prep.py $ds A && python $S/orig/build_voxels.py
  for m in neuropil vox8 vox4 vox2; do python $S/orig/pairs2.py $m; done
  python $S/orig/analysis.py neuropil vox8 vox4 vox2 && python $S/midline_check.py
  mkdir -p ../work_${ds}_B/data ../work_${ds}_B/results && cd ../work_${ds}_B
  for f in vectors.npz edges_neuropil.npz grid.json voxels_vox2.npz voxels_vox4.npz voxels_vox8.npz voxels_vox16.npz; do ln -sf ../../work_${ds}_A/data/$f data/$f; done
  SKIP_SYN=1 DATA_DIR=../data python $S/vnc_prep.py $ds B
  for m in neuropil vox8 vox4 vox2; do python $S/orig/pairs2.py $m; done
  python $S/orig/analysis.py neuropil vox8 vox4 vox2 && cd ..
done
python $S/vnc_compare.py      # needs the brain results folders; see the script header
```

The run time is about 10 minutes per nerve cord on a laptop, plus the downloads. The original `analysis.py` uses one random generator (seed 20261027) for all models in one call. Run the models in the order shown to reproduce the intervals exactly; another order changes the headline intervals by about 0.01 (a fresh-folder rerun of MANC run A gave the same ratios in all 72 rows). `files/scripts/orig/` holds the original authors' code (sci:sha256:316e3533…, MIT); only `build_voxels.py` was changed, to read the grid shape. `files/results/` holds the summaries, the per-clone tables and the stratified counts.

## References

- Brain studies: sci:sha256:316e3533d7578352c242e9f68ba0a8c9c17ebad1e73464015b5524a8f93aef5f (FlyWire); sci:sha256:fe920862a262543262ba91616f840abd1a2c25cb85ac1607b4ef59eb56235a43 (male CNS brain)
- Takemura S et al. (2024). A connectome of the male *Drosophila* ventral nerve cord. *eLife*. doi:10.7554/eLife.97769
- Marin EC et al. (2024). Systematic annotation of a complete adult male *Drosophila* nerve cord connectome reveals principles of functional organisation. *eLife*. doi:10.7554/eLife.97766
- Male CNS connectome v1.0, Janelia FlyEM: https://male-cns.janelia.org (CC BY 4.0)
- Harris RM et al. (2015). Neuron hemilineages provide the functional ground plan for the *Drosophila* ventral nervous system. *eLife*. doi:10.7554/eLife.04493
- Lacin H, Truman JW (2016). Lineage mapping identifies molecular and architectural similarities between the larval and adult *Drosophila* central nervous system. *eLife*. doi:10.7554/eLife.13399
- Lacin H et al. (2019). Neurotransmitter identity is acquired in a lineage-restricted manner in the *Drosophila* CNS. *eLife*. doi:10.7554/eLife.43701
