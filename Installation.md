There are two main parts to Koopa – the core pipeline used to actually run everything and the subsequent visualization steps:

* The pipeline can be installed using python's package index pypi - and has been tested for python versions 3.7-3.9
    * `pip install koopa`
* The visualization can also be installed through python’s package index pypi
    * `pip install koopa-viz`

It’s advised to use [conda/anaconda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) as an environment manager and to create a conda environment using:
* `conda create --name NAME python=3.8`

Don’t forget to activate your environment before every use:
* `conda activate NAME`

In general, it makes sense to run everything on a server (koopa) to have the largest available compute power and visualize everything locally (koopa-viz, since there is no graphical interface with servers).