# Segmentation

```bash
synapse_net.run_segmentation \
  -i <input_tomogram>.rec \
  -o <output_dir>/ \
  -m vesicles_cryo \
  -c <checkpoint_dir>/best.pt \
  --scale 1.0 \
  --force
```

| Argument | Description |
|---|---|
| `-i` | Input tomogram or folder (`.mrc`, `.rec`, `.tif`, ...) |
| `-o` | Output folder |
| `-m` | Model type, e.g. `vesicles_cryo` |
| `-c`, `--checkpoint` | Custom model checkpoint (folder or `best.pt`) |
| `--scale` | Rescaling factor applied before prediction; `1.0` disables rescaling |
| `--resolution` | Training voxel size of a custom model, in nm |
| `--save_bottleneck` | Save bottleneck features as `<name>_features_bottleneck.npy` |
| `--save_decoder` | Save mean-pooled decoder features as `<name>_features_decoder.npy` |
| `--force` | Overwrite existing outputs |
| `--scalable` | Process very large volumes in chunks on disk |

The segmentation is written as `<name>_prediction.mrc` with the voxel size stored in the header, so it overlays with the original tomogram in Amira.

## Voxel size and scaling

The model expects data at the voxel size it was trained on. The input is rescaled by

```
scale = input voxel size / model training voxel size
```

Some files (for example IMOD `.rec` files) store their real voxel size in an extended header that is not read, so the input voxel size is read as `1.0`. Check the real value with IMOD:

```bash
header <tomogram>.rec
```

and look for `Pixel size in nanometers`. If the output does not match the input dimensions, use `--scale 1.0`.

## Feature files

The bottleneck features are stored flattened (about 2 MB per block), so a large tomogram can produce files of several GB. The decoder features are mean-pooled (32 values per block) and stay small.
