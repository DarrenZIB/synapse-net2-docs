# Vesicle spatial analysis

Tests whether synaptic vesicles are **clustered**, **randomly placed** or **evenly spaced**, using nearest-neighbour distances (NND) and Ripley's K / L function. Each tomogram is compared with simulated patterns that place the same number of vesicles at random in the same region (complete spatial randomness, CSR).

The workflow has three steps:

1. **Prepare** the vesicle centres: merge duplicate detections and compute distance tables.
2. **Test** each tomogram against random placement.
3. **Plot** the results per tomogram and pooled over all tomograms.

---

## 1. Prepare vesicle centres

```bash
python synapse_net/tools/prepare_vesicle_centers.py <centers_dir>/*_centers.csv \
  --out-dir prepared/ \
  --stats-script synapse_net/tools/vesicle_spatial_stats.py
```

The input is one CSV per tomogram with one row per vesicle and centres in nm. Two detections whose centres are closer than `--merge-factor` × the larger radius (one centre lies inside the other vesicle) are merged, keeping the larger vesicle.

| Argument | Description |
|---|---|
| `inputs` | One centre CSV per tomogram |
| `--out-dir` | Output folder (required) |
| `--id-col` | Vesicle ID column (default `labelId`) |
| `--cols` | x, y, z columns, centres in nm (default `centerX,centerY,centerZ`) |
| `--radius-col` | Radius column in nm (default `radius`); pass `''` if there is none |
| `--merge-factor` | Merge if centre distance < factor × larger radius (default `1.0`) |
| `--merge-dist` | Fixed merge distance in nm, used only without a radius column (default `20`) |
| `--min-vesicles` | Tomograms with fewer vesicles are left out of the run script (default `10`) |
| `--stats-script` | Path to `vesicle_spatial_stats.py`, used in the run script |
| `--n-sim` | Number of simulations written into the run script (default `999`) |

**Outputs** in `--out-dir`:

| File | Content |
|---|---|
| `<name>_centers_clean.csv` | Cleaned centres (`vesicle_id, x, y, z, radius`), input for step 2 |
| `<name>_pairwise_distances.csv` | All vesicle pairs: centre distance and surface gap |
| `<name>_nearest_neighbor.csv` | Nearest neighbour of each vesicle: distance and surface gap |
| `distance_summary.csv` | One row per tomogram, including a suggested `--min-dist` |
| `run_spatial_stats.sh` | Ready-made step 2 command for every tomogram |

The suggested hard-core distance `--min-dist` is 0.95 × the smallest nearest-neighbour distance over all included tomograms, so random vesicles cannot overlap more than real ones do.

---

## 2. Test against random placement

Run all tomograms with the generated script:

```bash
bash prepared/run_spatial_stats.sh
```

or a single tomogram directly:

```bash
python synapse_net/tools/vesicle_spatial_stats.py \
  --csv prepared/tomo_0008_centers_clean.csv \
  --mask tomo_0008_presynapse_mask.mrc --voxel-size 1.0012 \
  --min-dist 40 --n-sim 999 --out-dir prepared/spatial_stats/
```

| Argument | Description |
|---|---|
| `--csv` | Vesicle centres of one tomogram (required) |
| `--cols` | x, y, z column names (default `x,y,z`) |
| `--mask` | Optional binary compartment mask (`.mrc`, `.rec`, `.h5`, `.tif`, `.npy`), axes (z, y, x) |
| `--mask-key` | Dataset key for `.h5` masks |
| `--voxel-size` | Size of one mask voxel, in the same unit as the coordinates (default `1.0`) |
| `--coords-in-voxels` | CSV coordinates are voxel indices; multiply them by `--voxel-size` |
| `--min-dist` | Hard-core distance, e.g. the vesicle diameter (default `0`) |
| `--n-sim` | Number of random simulations (default `999`) |
| `--r-max` | Largest radius for Ripley's L (default: chosen from the region size) |
| `--n-r` | Number of radii (default `50`) |
| `--seed` | Random seed (default `0`) |
| `--out-dir` | Output folder (default: current folder) |

!!! tip "Use a compartment mask"
    Without `--mask`, the region is the convex hull of the vesicles, which is smaller than the real compartment. A mask gives a more accurate random model, and dense patterns with a large `--min-dist` may not fit into the convex hull at all. If fewer than 90% of the vesicles fall inside the mask, the script warns you; check `--voxel-size`, `--coords-in-voxels` and the column order.

Because observed and simulated patterns use the same region and estimator, edge effects cancel and no edge correction is needed.

**Outputs** per tomogram: `<name>_spatial_summary.csv` (one row of statistics), `<name>_spatial_arrays.npz` (all curves and envelopes), and the plots `<name>_ripley_L.png` and `<name>_nnd_G.png`.

### Interpreting the results

| Measure | Meaning |
|---|---|
| NND ratio < 1 | Vesicles closer together than random: **clustering** |
| NND ratio ≈ 1 | Consistent with random placement |
| NND ratio > 1 | Vesicles more evenly spaced than random: **dispersion** |
| L(r) − r above the envelope | Clustering at distance r |
| L(r) − r below the envelope | Dispersion at distance r |

The NND ratio is the observed mean NND divided by the mean NND under random placement, with a two-sided Monte Carlo p-value. Ripley's L uses a global envelope test (maximum absolute deviation over all radii), so one p-value covers all r.

---

## 3. Plot the results

```bash
python synapse_net/tools/plot_vesicle_distances.py --prepared-dir prepared/
```

| Argument | Description |
|---|---|
| `--prepared-dir` | Folder written by step 1 (required) |
| `--stats-dir` | Folder written by step 2 (default `<prepared-dir>/spatial_stats`) |
| `--out-dir` | Output folder (default `<prepared-dir>/plots`) |

Every figure is saved as PNG and PDF:

| Figure | Content |
|---|---|
| `nnd_center_by_tomogram` | Nearest-neighbour centre-to-centre distance per tomogram |
| `nnd_surface_by_tomogram` | Nearest-neighbour surface-to-surface gap per tomogram |
| `nnd_pooled_histograms` | Both distances pooled over all tomograms |
| `pairwise_center_by_tomogram` | All pairwise centre distances, one panel per tomogram |
| `ripley_L_by_tomogram` | Ripley's L(r) − r with random envelope, one panel per tomogram |
| `nnd_G_by_tomogram` | Nearest-neighbour G function with random envelope, per tomogram |
| `ripley_L_pooled` | One Ripley's L curve over all tomograms |
| `nnd_G_pooled` | One G curve over all tomograms |

The pooled curves weight each tomogram by its number of vesicles (K by n(n−1), G by n), and their global p-values are saved in `pooled_spatial_summary.csv`. Pooling needs the same `--n-sim` for every tomogram. Surface-gap figures are skipped when there is no radius column.
