There are two main parts to Koopa – the core pipeline used to actually run everything and the subsequent visualization steps.

## Installation of the pipeline
For people at the institute there is no installation required. Just log into the provided cloud interface and follow the [usage chapter](https://github.com/BBQuercus/koopa/wiki/Usage-Pipeline).

All others can use `Koopa-prefect` by installing it via `pip`. Either use the `CLI` entry point and run it using `koopa --config PATH` or by `git cloning` it and deploying the `koopa-prefect/src/flows.py:workflow` to a on-prem/cloud [prefect](https://docs.prefect.io/tutorials/deployments/) instance.

## Installation of the visualization plugin
It’s advised to use [conda/anaconda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) as an environment manager and to create a conda environment using:
* `conda create --name NAME python=3.8`

Don’t forget to activate your environment before every use:
* `conda activate NAME`

The visualization can then be installed through python’s package index pypi.
* `pip install koopa-viz`