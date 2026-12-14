# Supervised training

```bash
synapse_net.run_supervised_training \
  -n <model_name> \
  --initial_model vesicles_cryo \
  --train_folder <data_dir>/tomograms/train \
  --image_file_pattern "*.mrc" \
  --label_folder <data_dir>/labels/train \
  --label_file_pattern "*.mrc" \
  --val_folder <data_dir>/tomograms/val \
  --val_label_folder <data_dir>/labels/val \
  --patch_shape 32 192 192 \
  --batch_size 4 \
  --n_samples_train 5000 \
  --n_samples_val 500 \
  --n_iterations 50000
```

| Argument | Description |
|---|---|
| `-n` | Model name; checkpoints go to `checkpoints/<name>/` |
| `--initial_model` | Pretrained model name or checkpoint path to start from |
| `--train_folder`, `--label_folder` | Training tomograms and labels |
| `--val_folder`, `--val_label_folder` | Validation tomograms and labels |
| `--val_fraction` | Fraction of training data used for validation if no validation folder is given |
| `--patch_shape` | Patch size (z, y, x) |
| `--n_samples_train`, `--n_samples_val` | Patches per epoch |
| `--n_iterations` | Total training iterations |
| `--roi_file` | Text file restricting training to regions of interest |
| `--save_root` | Alternative root folder for checkpoints |

!!! tip
    Always set `--n_samples_val`. The default is only 10, which makes validation scores noisy.

Number of epochs = `n_iterations / (n_samples_train / batch_size)`.

## Regions of interest

Use `--roi_file` to train only on part of each tomogram, for example the annotated region. One line per file:

```
Tomo_09_Pos_06.mrc : [60:230, :, :]
Tomo_04_Pos_02.mrc : [:150, 100:900, :]
```

Axes are `[z, y, x]`. Files without an entry use the full volume.
