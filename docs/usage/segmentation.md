# Segmentation

```bash
synapse_net.run_segmentation \
  -i <tomogram>.rec \
  -o <output_dir>/ \
  -m vesicles_cryo \
  -c <checkpoint_dir>/best.pt \
  --resolution 1.221 \
  --scale 1.0 \
  --force
```

## Arguments

**Input and output**

| Argument | Description |
|---|---|
| `-i`, `--input_path` | Tomogram file, or a folder with tomograms (required) |
| `-o`, `--output_path` | Folder for the segmentations (required) |
| `-k`, `--input_key` | Internal data path inside the input file (e.g. for `.h5`) |
| `--data_ext` | File extension of the tomograms when `-i` is a folder (default `.mrc`) |
| `-s`, `--segmentation_key` | Save the output to an HDF5 file with this key instead of `.mrc` |
| `--force` | Overwrite existing segmentation results |

**Model**

| Argument | Description |
|---|---|
| `-m`, `--model` | Model type, e.g. `vesicles_cryo` (required) |
| `-c`, `--checkpoint` | Custom model, e.g. from training or domain adaptation (folder or `best.pt`) |

**Voxel size and scaling**

| Argument | Description |
|---|---|
| `--resolution` | Voxel size of the tomogram in nm, written into the output MRC header (default `1.0`) |
| `--model_resolution` | Voxel size in nm that a custom model was trained on; used to compute the scaling |
| `--scale` | Rescaling factor applied before prediction; overrides the automatic scaling. `1.0` disables rescaling |

**Masks and prediction**

| Argument | Description |
|---|---|
| `--mask_path` | Mask file (or folder of masks matching the input files) restricting the segmentation |
| `--mask_ext` | File extension of the masks (default `.tif`) |
| `--tile_shape` | Tile shape for prediction in ZYX order; lower it if GPU memory is insufficient |
| `--halo` | Halo for prediction in ZYX order; increase it to reduce artifacts at tile borders |
| `--scalable` | Chunked implementation for very large volumes (vesicles, mitochondria and active zones only) |
| `-v`, `--verbose` | Print progress information |

**Post-processing**

| Argument | Description |
|---|---|
| `-pp`, `--no_postprocessing` | Return the raw thresholded prediction without instance post-processing; useful for structures the vesicle post-processing does not fit, such as tubes |
| `--distance_based_segmentation` | Use distance-based vesicle segmentation |

**Feature extraction**

| Argument | Description |
|---|---|
| `--save_bottleneck` | Save bottleneck features as `<name>_features_bottleneck.npy` next to the segmentation |
| `--save_decoder` | Save mean-pooled decoder features as `<name>_features_decoder.npy` next to the segmentation |

**Cristae segmentation**

| Argument | Description |
|---|---|
| `--extra_input_path` | Extra inputs needed for cristae segmentation |
| `--extra_input_ext` | File extension of the extra inputs (default `.tif`) |

## Output

The segmentation is saved as `<name>_prediction.mrc` (or HDF5 with `-s`). The voxel size in the MRC header is taken from `--resolution`, so pass the tomogram's real voxel size to make the segmentation overlay with the tomogram in Amira. The command-line arguments are saved to `<name>_<timestamp>.yaml` in the output folder.

## Voxel size and scaling

The model expects data at the voxel size it was trained on. Unless `--scale` is given, the input is rescaled by

```
scale = input voxel size / model training voxel size
```

The input voxel size is read from the file header. The model training voxel size is known for the pretrained models; for a custom model, pass it with `--model_resolution`.

Some files, for example IMOD `.rec` files, store their real voxel size in an extended header that is not read, so the input voxel size is read as `1.0`. Check the real value with IMOD:

```bash
header <tomogram>.rec
```

and look for `Pixel size in nanometers`. If the output does not match the input dimensions, use `--scale 1.0`.

## Feature files

The bottleneck features are stored flattened (about 2 MB per block), so a large tomogram can produce files of several GB. The decoder features are mean-pooled (32 values per block) and stay small.
