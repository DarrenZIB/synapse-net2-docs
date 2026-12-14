# Vesicle spatial analysis

Tests whether synaptic vesicles are **clustered**, **randomly placed** or **evenly spaced** within presynaptic compartments, using nearest-neighbour distances (NND) and Ripley's K / L function. Each compartment region is compared with simulated patterns that place the same number of vesicles at random in the same region, with a hard-core distance so random vesicles cannot overlap.

The pipeline has three stages:

1. **Prepare**: clean the vesicle centres and compute distances.
2. **Test**: run the spatial statistics per compartment region.
3. **Plot**: figures per region and pooled over all regions.

## Input files

| Input | Required name | Content |
|---|---|---|
| Vesicle centres | `<tomogram>_centers.csv` | One row per vesicle: `labelId, centerX, centerY, centerZ, radius` (nm) |
| Compartment masks | `<tomogram>_compartment_Region_<NN>.mrc` | Binary mask of one presynaptic compartment, on the same voxel grid as the tomogram; one file per region |

`<tomogram>` must be identical in both names (for example `tomo_0005_prediction_mes`). A tomogram can have any number of region masks (`Region_01`, `Region_02`, ...).

## Requirements

Python ≥ 3.9 with `numpy`, `scipy`, `matplotlib` and `mrcfile`.

---

## Stage 1: Prepare vesicle centres and distances

```bash
python <scripts_dir>/prepare_vesicle_centers.py <centers_dir>/*_centers.csv \
  --out-dir <prepared_dir> \
  --stats-script <scripts_dir>/vesicle_spatial_stats.py
```

Two detections whose centres are closer than `--merge-factor` × the larger radius (one centre lies inside the other vesicle) are merged into one, keeping the larger vesicle.

| Argument | Description |
|---|---|
| `inputs` | One centre CSV per tomogram; pass all tomograms in one call |
| `--out-dir` | Output folder for cleaned centres, distance tables and summary |
| `--stats-script` | Path to `vesicle_spatial_stats.py` (written into `run_spatial_stats.sh`) |
| `--id-col`, `--cols`, `--radius-col` | Column names (defaults `labelId`, `centerX,centerY,centerZ`, `radius`) |
| `--merge-factor` | Merge two detections if their centre distance < factor × the larger radius (default `1.0`) |
| `--min-vesicles` | Tomograms with fewer vesicles are left out of `run_spatial_stats.sh` (default `10`) |

**Outputs per tomogram:** `<tomogram>_centers_clean.csv`, `<tomogram>_pairwise_distances.csv` and `<tomogram>_nearest_neighbor.csv` (centre-to-centre distance and surface-to-surface gap).

**Over all tomograms:** `distance_summary.csv` (including `suggested_min_dist`, 0.95 × the smallest nearest-neighbour distance over all included tomograms) and `run_spatial_stats.sh` (whole-tomogram analysis without masks).

---

## Stage 2: Spatial statistics per compartment region

Assigns each vesicle to the region mask that contains its centre, then runs Ripley's K / L and the nearest-neighbour G analysis once per region, against hard-core random placement in that region.

First check the vesicle-to-region assignment (fast, no statistics):

```bash
python <scripts_dir>/run_region_spatial_stats.py \
  --prepared-dir <prepared_dir> \
  --mask-dir <masks_dir> \
  --stats-script <scripts_dir>/vesicle_spatial_stats.py \
  --voxel-size <nm_per_voxel> --r-max 200 --dry-run
```

Then the full run, with the same command without `--dry-run`:

```bash
python <scripts_dir>/run_region_spatial_stats.py \
  --prepared-dir <prepared_dir> \
  --mask-dir <masks_dir> \
  --stats-script <scripts_dir>/vesicle_spatial_stats.py \
  --voxel-size <nm_per_voxel> --r-max 200
```

| Argument | Description |
|---|---|
| `--prepared-dir` | Output folder of stage 1 |
| `--mask-dir` | Folder with the compartment masks |
| `--stats-script` | Path to `vesicle_spatial_stats.py` |
| `--voxel-size` | Mask voxel size in nm (same unit as the centre coordinates) |
| `--min-dist` | Hard-core distance in nm (default: `suggested_min_dist` from `distance_summary.csv`) |
| `--r-max` | Largest Ripley radius in nm, identical for all regions |
| `--n-sim` | Random simulations per region (default `999`) |
| `--min-vesicles` | Regions with fewer vesicles are skipped (default `10`) |
| `--out-dir` | Output folder (default `<prepared_dir>/spatial_stats_masked`) |
| `--dry-run` | Only assign vesicles to regions and report, without running the statistics |

**Outputs per region:** `<tomogram>_<region>_centers_spatial_summary.csv`, `<tomogram>_<region>_centers_spatial_arrays.npz` and two plots (Ripley's L and nearest-neighbour G). `regions_overview.csv` lists the vesicles per region and whether each region was analysed or skipped.

!!! tip
    Using the same `--r-max` for every region makes the curves comparable and is needed for pooling in stage 3. Observed and simulated patterns use the same region, so edge effects cancel and no edge correction is needed.

### Interpreting the results

| Measure | Meaning |
|---|---|
| NND ratio < 1 | Vesicles closer together than random: **clustering** |
| NND ratio ≈ 1 | Consistent with random placement |
| NND ratio > 1 | Vesicles more evenly spaced than random: **dispersion** |
| L(r) − r above the envelope | Clustering at distance r |
| L(r) − r below the envelope | Dispersion at distance r |

The NND ratio is the observed mean nearest-neighbour distance divided by the mean under random placement, with a two-sided Monte Carlo p-value. Ripley's L uses a global envelope test (maximum absolute deviation over all radii), so one p-value covers all r.

### Running a single file directly

`run_region_spatial_stats.py` calls `vesicle_spatial_stats.py` for each region. To analyse one centre file yourself:

```bash
python <scripts_dir>/vesicle_spatial_stats.py \
  --csv <prepared_dir>/<tomogram>_centers_clean.csv \
  --mask <masks_dir>/<tomogram>_compartment_Region_01.mrc \
  --voxel-size <nm_per_voxel> --min-dist <nm> --n-sim 999 --out-dir <output_dir>
```

| Argument | Description |
|---|---|
| `--csv` | Vesicle centres (required) |
| `--cols` | x, y, z column names (default `x,y,z`) |
| `--mask` | Optional binary mask (`.mrc`, `.rec`, `.h5`, `.tif`, `.npy`), axes (z, y, x) |
| `--mask-key` | Dataset key for `.h5` masks |
| `--voxel-size` | Size of one mask voxel, same unit as the coordinates (default `1.0`) |
| `--coords-in-voxels` | CSV coordinates are voxel indices; multiply them by `--voxel-size` |
| `--min-dist` | Hard-core distance (default `0`) |
| `--n-sim` | Number of random simulations (default `999`) |
| `--r-max` | Largest radius for Ripley's L (default: chosen from the region size) |
| `--n-r` | Number of radii (default `50`) |
| `--seed` | Random seed (default `0`) |
| `--out-dir` | Output folder (default: current folder) |

Without `--mask`, the convex hull of the vesicles is used as the region, which is smaller than the real compartment. If fewer than 90% of the vesicles fall inside the mask, the script warns you: check `--voxel-size`, `--coords-in-voxels` and the column order.

---

## Stage 3: Figures

```bash
python <scripts_dir>/plot_vesicle_distances.py \
  --prepared-dir <prepared_dir> \
  --stats-dir <prepared_dir>/spatial_stats_masked \
  --out-dir <prepared_dir>/plots_masked
```

| Argument | Description |
|---|---|
| `--prepared-dir` | Output folder of stage 1 (distance figures) |
| `--stats-dir` | Output folder of stage 2 (Ripley and G figures) |
| `--out-dir` | Folder for the figures (PNG and PDF) |

| Figure | Content |
|---|---|
| `nnd_center_by_tomogram` | Nearest-neighbour centre-to-centre distance per tomogram |
| `nnd_surface_by_tomogram` | Nearest-neighbour surface-to-surface gap per tomogram |
| `nnd_pooled_histograms` | Both distances pooled over all tomograms |
| `pairwise_center_by_tomogram` | All pairwise centre-to-centre distances per tomogram |
| `ripley_L_by_tomogram` | Ripley's L(r) − r vs. random envelope, per region |
| `nnd_G_by_tomogram` | Nearest-neighbour G function vs. random envelope, per region |
| `ripley_L_pooled`, `nnd_G_pooled` | One curve over all regions (weighted pooling) with a global p-value |

`pooled_spatial_summary.csv` contains the global p-values of the two pooled tests. Pooling weights each region by its number of vesicles (K by n(n−1), G by n) and needs the same `--n-sim` for every region.
