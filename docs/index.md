# SynapseNet Domain Adaptation

![Domain adaptation feature analysis](images/title.png)

An extension of [SynapseNet](https://github.com/computational-cell-analytics/synapse-net) for segmenting synaptic structures in cryo-electron tomograms and adapting models to new datasets.

## Key features

- **Segmentation** with MRC output, voxel size in the header, and control over rescaling
- **Supervised training** from a pretrained model, with region-of-interest (ROI) support
- **Domain adaptation** (mean teacher) starting from any custom checkpoint
- **Feature analysis**: bottleneck and decoder feature extraction, MMD and silhouette scores
- **Reproducibility**: every run saves its command-line arguments to a YAML file

## Getting started

1. [Install](installation.md) the package.
2. [Segment](usage/segmentation.md) a tomogram with a pretrained or custom model.
3. [Train](usage/supervised_training.md) or [adapt](usage/domain_adaptation.md) a model to your data.
4. [Analyse](tools/feature_analysis.md) how well domain adaptation aligned the feature spaces.
