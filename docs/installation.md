# Installation

Clone the repository and create the conda environment:

```bash
git clone https://github.com/DarrenZIB/synapse-net.git
cd synapse-net
conda env create -f environment.yaml
conda activate synapse-net
pip install -e .
```

The command-line tools (`synapse_net.run_segmentation`, `synapse_net.run_supervised_training`, `synapse_net.run_domain_adaptation`) are then available in the environment.

!!! note
    `environment.yaml` pins `torch_em` to version 0.8.3. Newer versions are not compatible with the saved pretrained models.
