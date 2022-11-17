## FMI network architecture
On all connected servers, the tungsten network will be the main file storage. Tungsten is mounted as a root folder and can be accessed at `/tungstenfs/`. There are three main partitions:
* `/tungstenfs/groups` – shouldn’t be used as storage space is very limited
* `/tungstenfs/scratch` – can be used for important raw data. Is backed up securely
* `/tungstenfs/nobackup` – should be used for all analysis outputs since they can be recovered easily

Note if you connect to tungsten locally on Mac, the path will change to `/Volumes/tungsten/`. Everything else will stay the same.

## FMI server architecture
While koopa could be run locally, it is highly advised to take advantage of available servers. These include:
* `xenon7.fmi.ch` – interactive server from bioinformatics
* `xenon8.fmi.ch` – interactive server from bioinformatics
* `vcl1043.fmi.ch` – slurm cluster, need to ask for access from Enrico

All of these can be accessed via ssh. The slurm cluster requires jobs to be submitted and scheduled ([more info](https://slurm.schedmd.com/quickstart.html)).

## Folder structure and file naming conventions
Koopa will run one directory at a time. It is therefore advised to combine all files belonging to one experiment (or replicate) into a single directory (compared to each cell line and condition in subfolders). Folders should be named:
* `Date_UniqueIdentifier_Replicate`
* Eg. `20220810_hela_smfish_gpaa1_tia1_replicate1`

For subsequent analyses, life is easiest if files are named using separators for example:
* Date_CellLine_Condition_Image
* Eg. `20220512_18xSunTag_0h_10.tif`

To ensure all microscopy settings are saved properly, it is best practice to save the `.acq` settings file as well as a short `.txt` file describing which laser intensities and exposure time were used (e.g. “1: 561 100%, 500 ms”) as well as a short description of the Z-step acquisition process (e.g. “centered Range 5.04 um total distance, 25 steps of 0.21 um each”).


## Output folder and file structure
After running koopa, every task will have its own output directory. These are named after the task and might contain the channel index to avoid duplication. Every folder contains all task-output files for every image to be processed. In addition there are a few more “wildcard” files that will appear in the analysis directory:
* `koopa.cfg` – The same configuration file you used to run the pipeline with some additional metadata. In case you want to rerun your analysis or check which parameters were used, this is the place to go.
* `summary.csv` – The key output file containing everything you need for subsequent analysis. Every row corresponds to one spot and its associated values / measurements. The details of the output file are described below.
* `alignment.npy` / `alignment_pre.tif` / `alignment_post.tif` – In case alignment was performed, the two `.tiff` files serve as a quick visual check for proper transformations. The `.npy` file is used internally and stores the affine transformation matrix.

Finally, a `koopa.log` file is saved wherever koopa is run from. This makes debugging a lot easier – ideally send this instead of a random screenshot. While you can have a look to check if a run was successful you can ignore it for the most part.

## Configuration file conventions
Koopa has a central configuration file. There are a few key conventions that must be followed in order to make koopa happy:
* Channels are always 0-indexed and are based on alphabetical order (ie. w1 before w2).
* Paths should always be passed in their entirety. Remember to check the root name (as described above).
* For list parameters, integers (channel indices) can be passed directly but strings have to be set in quotes (e.g. `[0, 1]`, `[“one”, “two”]`)
* Boolean parameters have to be written as `True` and `False` respectively.
