# Domain adaptation

Adapt a model to data from a different domain with unsupervised mean-teacher training.

```bash
synapse_net.run_domain_adaptation \
  -n <adapted_model_name> \
  -i <unlabelled_data_dir> \
  --file_pattern "*.rec" \
  --key data \
  -c <checkpoint_dir>/<source_model>/best.pt \
  --patch_shape 32 192 192 \
  --batch_size 4 \
  --n_samples_train 2000 \
  --n_samples_val 200 \
  --n_iterations 10000
```

The adapted model is saved in `checkpoints/<adapted_model_name>` (or under `--save_root`), together with a `domain_adaptation_config_<timestamp>.yaml` file of all arguments. It can be used for segmentation with `-c`.

## Arguments

**Model**

| Argument | Description |
|---|---|
| `-n`, `--name` | Name of the adapted model (required) |
| `--source_model` | Pretrained model used to initialize teacher and student (default `vesicles_3d`) |
| `-c`, `--checkpoint` | Path to a custom model checkpoint; overrides `--source_model` |
| `--save_root` | Root folder for the checkpoint and logs |

**Data**

| Argument | Description |
|---|---|
| `-i`, `--input_folder` | Folder with the unlabelled training data (required) |
| `--file_pattern` | Pattern for selecting files, e.g. `*.mrc` (default `*`) |
| `--key` | Internal data path; derived from the file extension if not given |
| `--resize_training_data` | Resize the data to the voxel size of the source model's training data |
| `--val_fraction` | Fraction of the data used for validation (default `0.15`) |

**Masks**

| Argument | Description |
|---|---|
| `--mask_folder` | Folder with masks for the training tomograms (e.g. a boundary or compartment mask); patches are only sampled where they overlap with the mask |
| `--mask_pattern` | Pattern for selecting mask files, e.g. `*_mask.mrc` (default `*`) |
| `--mask_key` | Internal data path of the masks (default `data` for mrc files) |
| `--min_mask_fraction` | Minimum fraction of a patch that must lie inside the mask (default `0.5`) |

Masks are matched to tomograms by file name: `tomo01.mrc` matches for example `tomo01.mrc` or `tomo01_mask.mrc`.

**Training settings**

| Argument | Description |
|---|---|
| `--patch_shape` | Patch shape (z, y, x); defaults to the patch shape of the source model |
| `--batch_size` | Batch size (default `1`) |
| `--n_samples_train` | Patches per training epoch; derived from the data size if not given |
| `--n_samples_val` | Patches per validation epoch; derived from the data size if not given |
| `--n_iterations` | Number of training iterations (default `10000`) |
| `--check` | Show samples from the data loaders instead of training |

!!! note "Using a custom checkpoint"
    The default patch shape and `--resize_training_data` are based on `--source_model`, also when `-c` is given. With a custom checkpoint, set `--patch_shape` explicitly, and set `--source_model` to the model your checkpoint was derived from.

!!! warning "Model collapse"
    Self-training can slowly drift towards predicting everything as foreground. In our tests, a source model that was already confident on the target data stayed stable for about 10,000 iterations but collapsed after 100,000. Keep runs short (5,000 to 10,000 iterations) and check the mean foreground prediction of the adapted model on a target patch. It should stay close to the source model's value, not approach 1.
