There are two and a half main parts to Koopa – the core package `koopa` (and the prefect-pipeline `koopa-flows` used to actually run everything) as well as the subsequent visualization steps `koopa-viz`.

## Installation of the pipeline
For people at the institute there is no installation required. Just log into the provided cloud interface and follow the [usage chapter](https://github.com/BBQuercus/koopa/wiki/Usage-Pipeline).

All others can use `koopa-flows` by cloning the [repository](https://github.com/bbquercus/koopa-flows). Either use the `CLI` entry point and run it using `python src/cli.py --config PATH` or by deploying the `src/flows.py:workflow` to a on-prem/cloud [prefect](https://docs.prefect.io/tutorials/deployments/) instance.

## Installation of the visualization plugin
It’s advised to use [conda/anaconda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) as an environment manager and to create a conda environment using:
* `conda create --name NAME python=3.8`

Don’t forget to activate your environment before every use:
* `conda activate NAME`

Your environment must have [napari](https://napari.org/stable/) installed since `koopa-viz` is only a plugin to it. You can install it using:
* `pip install "napari[all]"`

The visualization can then be installed through python’s package index pypi.
* `pip install koopa-viz`