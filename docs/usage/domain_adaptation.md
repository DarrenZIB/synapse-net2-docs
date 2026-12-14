# Domain adaptation

Adapt a trained model to a new, unlabelled dataset with mean-teacher self-training.

```bash
synapse_net.run_domain_adaptation \
  -n <adapted_model_name> \
  -i <unlabelled_data_dir> \
  --file_pattern "*.rec" \
  --key data \
  --val_fraction 0.15 \
  -c <checkpoint_dir>/<source_model>/best.pt \
  --batch_size 4 \
  --patch_shape 32 192 192 \
  --n_samples_train 2000 \
  --n_samples_val 200 \
  --n_iterations 10000
```

| Argument | Description |
|---|---|
| `-n` | Name of the adapted model |
| `-i` | Folder with unlabelled target tomograms |
| `--file_pattern` | Pattern for the input files |
| `-c`, `--checkpoint` | Custom source checkpoint; overrides `--source_model` |
| `--source_model` | Pretrained model name to start from |
| `--n_iterations` | Total training iterations |

!!! warning "Model collapse"
    Self-training can slowly drift towards predicting everything as foreground. In our tests, a source model that was already confident on the target data stayed stable for about 10,000 iterations but collapsed after 100,000. Keep runs short (5,000 to 10,000 iterations) and check the mean foreground prediction of the adapted model on a target patch. It should stay close to the source model's value, not approach 1.
