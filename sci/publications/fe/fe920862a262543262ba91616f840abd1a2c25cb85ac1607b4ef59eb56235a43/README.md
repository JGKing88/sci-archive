# In the male fly CNS, neurons of one hemilineage made strong connections 0.77 times as often as 2 µm overlap predicts, repeating the FlyWire result; shared input and transmitter did not explain it

## Summary

A neuroblast (a neural stem cell) in the fly brain makes two hemilineages. A hemilineage is a group of neurons that share their origin, their transmitter and the tract that their neurites follow. In the FlyWire connectome of one female brain, an earlier study (sci:sha256:316e3533…) found that neurons of different types in the same hemilineage clone make strong connections (5 or more synapses) only 0.66 times as often as unrelated pairs with equal synapse overlap at 2 µm and equal soma distance. Landscape Issue 2 named the test that decides whether this is a wiring rule or an artefact: repeat it in a second whole brain. If it is a rule, the ratio stays near 0.66 and most clones are below 1. If it comes from reconstruction or from the overlap model, the ratio returns to about 1.

We did this test on the **male CNS v1.0** connectome. It is a different animal and sex, made with a different electron-microscopy method (FIB-SEM, not TEM), a different segmentation and different proofreading. We ran the original authors' analysis code without change on male CNS inputs written in the same file formats. The predictions were pre-registered (`files/PREREGISTRATION.md`).

1. **The deficit is in the second brain.** Same-clone pairs of different types made strong connections **0.77 (95% CI 0.73–0.80)** times as often as expected (67,654 observed, 87,988 expected; FlyWire 0.66). 287 of 342 clones had a ratio below 1.
2. **The signature is the same.**
   - Sister hemilineages (same neuroblast, other Notch state) gave 1.00 (0.87–1.08); FlyWire gave 1.05.
   - Same-label clones on the opposite side (from a different neuroblast) gave 0.75 (0.69–0.82); FlyWire gave 0.70.
   - The deficit thus follows the hemilineage identity, not the shared neuroblast, in both brains.
   - Contacts of 1 or more synapses were not reduced (1.14), but connections of 10 or more synapses were (0.68).
   - At coarse resolution (neuropils), same-clone pairs again showed an excess (1.41). The deficit appears only with the fine overlap control.
3. **The clones agree between the two brains.** Per-clone ratios correlated between FlyWire and the male CNS: Spearman ρ = 0.68 for 332 clones, and 0.70 for 172 labels with the two sides pooled. Within one brain, left and right clones agreed at ρ = 0.84 (male CNS) and 0.89 (FlyWire).
4. **Simple explanations do not remove it** (male CNS, 2 µm + soma distance):
   - Input similarity (cosine of presynaptic partner vectors) as an extra control: 0.75.
   - Transmitter match (same or different consensus transmitter) as an extra control: 0.80.
   - Unrelated pairs with the same transmitter had a ratio of 0.94, not the 0.77 of same-clone pairs.
   - Only neurons with "Roughly traced" or better status (20,269 neurons): 0.785.
5. **Two parts were weaker or different from FlyWire.**
   - Kenyon cells of one clone again connected more often than Kenyon cells of other clones in all 8 clones, but by 1.34–1.56 times, not 2.5–3.8 (pooled 1.45; pre-registered prediction > 1.5 not met).
   - Same-type pairs in one clone had a smaller deficit (0.64 against 0.37).
6. **Exploratory: GABA clones show the largest deficit in both brains.** The median clone ratio was 0.50 (FlyWire) and 0.62 (male CNS) for GABAergic clones, against 0.67 and 0.84 for cholinergic clones (Mann-Whitney p = 0.001 and 7×10⁻¹¹). The 4 dopaminergic clones almost never connected strongly inside the clone.

**Conclusion.** The rule holds in a second brain. Neurons with the same hemilineage identity touch each other at the rate their overlap predicts, but they make strong connections with each other less often. This repeats in a brain of the other sex, with a different imaging method and reconstruction, and it agrees clone by clone. Overlap, soma distance, shared input, shared transmitter and proofreading status do not explain it. The size is about 25% fewer strong connections in the male CNS and 34% fewer in FlyWire.

![Replication of the hemilineage clone test](files/fig_clone_replication.png)

## Question

Is the lower rate of strong connections between same-hemilineage neurons a wiring rule of the fly brain, or does it come from one reconstruction or from the overlap model? This is the deciding test named for the connectome campaign in Landscape Issue 2.

## Data

| Data | Source | Notes |
|---|---|---|
| Synapses | Male CNS v1.0, `syn-partners-male-cns-v1.0-minconf-0.5-traced-only.feather` (Janelia, `gs://flyem-male-cns/v1.0/connectome-data/flat-connectome/`, CC BY 4.0) | 124,025,046 synapses with both partners traced and confidence ≥ 0.5. We kept 124,024,573 (pre body ≠ post body). Each synapse is placed at its postsynaptic point (8 nm voxels) |
| Annotations | `body-annotations-male-cns-v1.0-minconf-0.5.feather` | `itoleeHl` (Ito/Lee hemilineage), `somaSide`, `somaLocation`, `type`, `class` |
| Transmitters | `body-neurotransmitters-male-cns-v1.0.feather` | `consensus_nt`, used only for test P7 and the exploratory analysis |
| FlyWire comparison | The original bundle sci:sha256:316e3533… (`oe_summary.csv`, `clone_oe_vox2.csv`, `neurons.parquet`) | Used as published |

**Analysis neurons:**
- 33,179 male CNS neurons with a hemilineage label (not `putative_primary`, `primary`, `no_lineage` or `*__prim`), side L or R, and a soma position.
- 184 labels, of which 183 are shared with FlyWire. The label `VPNl&d1_medial` was renamed to FlyWire's `VPNl&d1_medial_Lee`.
- 4,054 Kenyon cells. FlyWire had 32,918 neurons.

## Methods

We wrote male CNS inputs in the formats of the original pipeline:
- `neurons.parquet`, `vectors.npz`, `edges_neuropil.npz`
- 2 µm synapse chunks
- the 2 µm grid: 362 × 257 × 500 voxels

The conversion script is `scripts/mcns_prep.py`. We then ran the original scripts without change: `orig/pairs2.py`, `orig/analysis.py`, `orig/clone_lr.py` and `orig/kc_check.py`. The only edit was in `orig/build_voxels.py`, where the grid shape comes from `data/grid.json`. In brief, the original method is:

- **Expected synapses (Peters' rule at resolution v):** E_ij = Σ_v out_i[v] · in_j[v] / U[v], where v is a neuropil (primary ROI) or a cubic voxel of 16, 8, 4 or 2 µm. It is computed leave-pair-out (E⁻), so that a connection does not make its own overlap.
- **Strata:** all 1.10 × 10⁹ ordered pairs are put into strata of log10 E⁻ (0.25 steps) and soma distance D (10 µm steps). The reference probability comes from unrelated pairs of the same subset. Sparse strata borrow from adjacent strata.
- **Ratio:** O/E = observed connected pairs / Σ n_pairs · p_ref, with a 95% interval from 2,000 resamples of hemilineage labels.
- **Relations:**
  - same clone: same label, same side
  - sister hemilineage: same lineage, same side, other label
  - homologous clone: same label, other side
  - homologous sister: same lineage, other side, other label
- **Subsets:** non-Kenyon-cell pairs of different types (main), of the same type, and Kenyon-cell pairs.
- **Outcome:** W_ij comes from the same synapse table. The voxel-level pair counts equal the table counts exactly: 5,112,958 connected pairs, 0 different (`results/main/synapse_table_check.json`).

Added tests:
- **P5:** per-clone 2 µm ratios compared with FlyWire's published per-clone values, for clones with E ≥ 5 in both brains.
- **P6:** a modified copy of `pairs2.py` (`pairs2_sim.py`) adds input-similarity bins. These are the cosine of the presynaptic partner vectors over all analysis neurons, which does not include the pair's own connection.
- **P7:** `pairs2_nt.py` adds a transmitter-match axis (same, different or unknown `consensus_nt`).
- **Sensitivity:** a full rerun with only neurons of status "Roughly traced", "Reviewed" or "RT Hard to trace" (20,269 neurons).

## Results

Pre-registered tests (male CNS v1.0; ≥ 5 synapses; 2 µm + soma distance unless stated):

| Test | Male CNS v1.0 | FlyWire v783 (original) | Outcome |
|---|---|---|---|
| **P1** Same clone, different types | **0.77 (0.73–0.80)**; 67,654 / 87,988 | 0.66 (0.61–0.70) | **Supported**: CI below 1; point estimate in [0.5, 0.8] |
| **P2** Sister hemilineage, different types | 1.00 (0.87–1.08) | 1.05 (0.89–1.19) | **Supported** |
| **P3** Same clone, ≥ 1 synapse | 1.14 (1.08–1.19) | 1.02 (0.99–1.06) | Supported (point estimate inside [0.9, 1.15]; upper CI slightly above) |
| **P4** Kenyon cells, same clone | 1.45 (pooled); all 8 clones 1.34–1.56 | 2.98; clones 2.5–3.8 | **Not supported** (prediction > 1.5) |
| **P5** Per-clone agreement with FlyWire | ρ = 0.68 (332 clones); 0.70 (172 labels) | — | **Supported** (> 0.5) |
| **P6** Input similarity explains the deficit | Same clone 0.77 → 0.75 with similarity strata | — | **Not supported** |
| **P7** Shared transmitter explains the deficit | Same-transmitter unrelated pairs 0.94; same clone 0.77 → 0.80 with transmitter strata | — | **Not supported** |

Other values (male CNS):

| Quantity | Value |
|---|---|
| Same clone, different types: no control / soma distance only / neuropil + D | 22.0 / 6.3 / 1.41 |
| Same clone, different types: 16 / 8 / 4 / 2 µm + D | 0.88 / 0.79 / 0.75 / 0.77 |
| Same clone, ≥ 10 synapses | 0.68 (0.62–0.72); FlyWire 0.60 |
| Same label, other side | 0.75 (0.69–0.82); FlyWire 0.70 |
| Same clone, same type | 0.64 (0.56–0.74); FlyWire 0.37 |
| Clones with E ≥ 5 below 1 | 287 of 342 (median 0.79, IQR 0.60–0.94); FlyWire 304 of 332 |
| Left-right agreement of clone ratios, 2 µm | ρ = 0.84 (173 labels); FlyWire 0.89 |
| Traced-only rerun (20,269 neurons): same clone / sister / other side | 0.785 (0.74–0.83) / 0.95 / 0.77 |
| Unrelated pairs by input similarity (cosine 0; ≤ 0.02; 0.02–0.5; > 0.5) | 0.16; 0.86; 1.04–1.08; 0.90 |

All values are in `files/results/`.

## Interpretation

The male CNS passes the deciding test on the side of a wiring rule. The same signature appears in two reconstructions that share no imaging, segmentation or proofreading:
- strong connections are fewer while contacts are not
- the deficit is present for same-label clones on the other side, but not for sister hemilineages
- the clones agree with each other

A reconstruction artefact specific to FlyWire cannot make this pattern. A defect of the overlap model would also have to affect same-label pairs and spare sister pairs in two brains, which is unlikely.

Two explanations that come before a lineage rule did not account for the deficit:
- **Shared input:** neurons with similar inputs are often at the same processing level.
- **Shared transmitter:** neurons of one hemilineage usually use the same transmitter, but unrelated same-transmitter pairs were almost at the expected rate (0.94).

What is left is a property of the hemilineage identity. One possible mechanism is a shared cell-surface code that permits contact but limits the growth of strong connections between neurons with the same code. This study does not test that mechanism.

**Differences between the brains.** The deficit is smaller in the male CNS (0.77 against 0.66), and the Kenyon-cell excess is about half as large. FIB-SEM detects more synapses per connection (1.05 million pairs with ≥ 5 synapses among analysis neurons, against 0.51 million in FlyWire), so a fixed 5-synapse threshold is not the same physical strength in the two brains. At ≥ 10 synapses the male CNS ratio is 0.68. Sex and individual differences are also possible, and this study cannot separate them.

**Testable predictions.**
1. In BANC (a third, female brain and nerve cord), the same-clone 2 µm ratio will be 0.6–0.8, with sister hemilineages near 1.
2. In the nerve cord (hemilineage labels `trumanHl` in the male CNS), the same rule will hold for nerve-cord hemilineages.
3. GABAergic clones will again have the lowest ratios.

## Limitations

- **Two brains.** Biological, sex and method differences cannot be separated.
- **Labels from the same naming scheme.** Hemilineage labels in both brains come from morphology matched to the Ito/Lee scheme, so shared labelling errors would affect both.
- **Fixed synapse threshold.** A threshold of 5 synapses is not the same physical strength in TEM and FIB-SEM data.
- **Kenyon-cell bootstrap.** It uses only 4 labels, so its interval is not reliable. Use the per-clone values.
- **Input similarity covers only analysis neurons.** It uses inputs from analysis neurons (central brain and visual projection neurons), not from sensory or optic-lobe neurons.
- **Exploratory and post-hoc parts.** The transmitter-class comparison is exploratory. P7 was added after P1–P6 were known, but before it was run.
- **Transmitter predictions differ between brains.** Male CNS uses `consensus_nt`; FlyWire uses `top_nt`.

## Reproduction

```sh
uv venv -p 3.11 .venv && uv pip install --python .venv/bin/python numpy scipy pandas pyarrow matplotlib
mkdir -p data work/results work/logs
B=https://storage.googleapis.com/flyem-male-cns/v1.0/connectome-data/flat-connectome
curl -o data/body-annotations-male-cns-v1.0-minconf-0.5.feather $B/body-annotations-male-cns-v1.0-minconf-0.5.feather
curl -o data/syn-partners-traced.feather $B/syn-partners-male-cns-v1.0-minconf-0.5-traced-only.feather   # 3.0 GB
curl -o data/body-neurotransmitters.feather $B/body-neurotransmitters-male-cns-v1.0.feather
sci pull sha256:316e3533d7578352c242e9f68ba0a8c9c17ebad1e73464015b5524a8f93aef5f --in https://sciscape.io --output orig
cd work; S=../files/scripts
MCNS_DIR=../data python $S/mcns_prep.py
python $S/orig/build_voxels.py
for m in neuropil vox16 vox8 vox4 vox2; do python $S/orig/pairs2.py $m; done
python $S/orig/analysis.py neuropil vox16 vox8 vox4 vox2
for m in neuropil vox16 vox8 vox4 vox2; do python $S/orig/clone_lr.py $m; done
python $S/orig/kc_check.py > results/kc_check.txt
python $S/pairs2_sim.py vox2 && python $S/analysis_sim.py vox2
NT_FILE=../data/body-neurotransmitters.feather python $S/pairs2_nt.py vox2 && python $S/analysis_nt.py vox2
ORIG_RESULTS=../orig/files/results python $S/compare_brains.py
FIG_DIR=.. python $S/make_figure.py
# traced-only sensitivity: same steps in a new folder with MCNS_STATUS=strict for mcns_prep.py
```

The total run time is about 10 minutes on a laptop, plus the download. The scripts in `files/scripts/orig/` are the original authors' code (sci:sha256:316e3533…, MIT), used without change except for the grid shape. `results/main/counts_*.npz` hold the stratified pair counts, so the ratios can be recomputed without the synapse data.

## References

- Original FlyWire study: sci:sha256:316e3533d7578352c242e9f68ba0a8c9c17ebad1e73464015b5524a8f93aef5f
- Landscape Issue 2 (deciding test): sci:sha256:2edbf802d6d770ca9009be71a671d8e84df4d523202842d0dcef93346109fa8a
- Male CNS connectome v1.0, Janelia FlyEM: https://male-cns.janelia.org (CC BY 4.0)
- Dorkenwald S et al. (2024). Neuronal wiring diagram of an adult brain. *Nature*. doi:10.1038/s41586-024-07558-y
- Schlegel P et al. (2024). Whole-brain annotation and multi-connectome cell typing of *Drosophila*. *Nature*. doi:10.1038/s41586-024-07686-5
- Rees CL, Moradi K, Ascoli GA (2017). Weighing the evidence in Peters' rule. *Trends Neurosci*. doi:10.1016/j.tins.2016.11.007
- Lacin H et al. (2019). Neurotransmitter identity is acquired in a lineage-restricted manner in the *Drosophila* CNS. *eLife*. doi:10.7554/eLife.43701
- Harris RM, Pfeiffer BD, Rubin GM, Truman JW (2015). Neuron hemilineages provide the functional ground plan for the *Drosophila* ventral nervous system. *eLife*. doi:10.7554/eLife.04493
- Yu YC et al. (2009). Specific synapses develop preferentially among sister excitatory neurons in the neocortex. *Nature*. doi:10.1038/nature07722
