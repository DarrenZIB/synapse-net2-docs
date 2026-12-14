# Supervised training

Train a model for foreground and boundary segmentation from labelled data.

```bash
synapse_net.run_supervised_training \
  -n <model_name> \
  --initial_model vesicles_cryo \
  -i <data_dir>/tomograms/train \
  -l <data_dir>/labels/train \
  --val_folder <data_dir>/tomograms/val \
  --val_label_folder <data_dir>/labels/val \
  -p 32 192 192 \
  --batch_size 4 \
  --n_samples_train 5000 \
  --n_samples_val 500 \
  --n_iterations 50000
```

The trained model is saved in `checkpoints/<model_name>` (or under `--save_root`), together with a `supervised_training_config_<timestamp>.yaml` file of all arguments.

## Arguments

**Model**

| Argument | Description |
|---|---|
| `-n`, `--name` | Name of the model to train (required) |
| `--initial_model` | Pretrained model name or path to a checkpoint used for weight initialization (default `vesicles_cryo`) |
| `--save_root` | Root folder for the checkpoint and logs |

**Training data**

| Argument | Description |
|---|---|
| `-i`, `--train_folder` | Folder with the training images |
| `--image_file_pattern` | Pattern for selecting image files (default `*.mrc`) |
| `--raw_key` | Internal data path of the images; derived from the file extension if not given |
| `-l`, `--label_folder` | Folder with the training labels |
| `--label_file_pattern` | Pattern for selecting label files (default `*.mrc`) |
| `--label_key` | Internal data path of the labels; derived from the file extension if not given |

**Validation data**

| Argument | Description |
|---|---|
| `--val_folder` | Folder with validation images; if not given, the training data is split |
| `--val_label_folder` | Folder with validation labels |
| `--val_fraction` | Fraction of the training data used for validation if no validation folders are given (default `0.15`) |

**Training settings**

| Argument | Description |
|---|---|
| `-p`, `--patch_shape` | Patch shape (z, y, x) (default `32 32 32`) |
| `--batch_size` | Batch size |
| `--n_samples_train` | Patches per training epoch; derived from the data size if not given |
| `--n_samples_val` | Patches per validation epoch; derived from the data size if not given |
| `--n_iterations` | Maximum number of training iterations (default `100`) |
| `--sfd` | Use the surface dice loss |
| `--roi_file` | Text file with a region of interest per file (see below) |
| `--check` | Show samples from the data loaders instead of training |

!!! warning
    `--n_iterations` defaults to only 100 iterations, which is far too few for real training. Always set it explicitly.

!!! tip
    Set `--n_samples_val` explicitly. The value derived from the data size can be very small, which makes the validation score noisy.

Number of epochs = `n_iterations / (n_samples_train / batch_size)`.

## Regions of interest

Use `--roi_file` to train only on part of each tomogram, for example the annotated region. One line per file, in the form `filename.mrc : [z, y, x]`:

```
Tomo_09_Pos_06.mrc : [60:230, :, :]
Tomo_04_Pos_02.mrc : [:150, 100:900, :]
```

Files without an entry use the full volume.
