## FMI network architecture
On all connected servers at the FMI, the `tungsten` network will be the main file storage. Tungsten is mounted as a root folder and can be accessed at `/tungstenfs/`. There are three main partitions:
* `/tungstenfs/groups` – shouldn’t be used as storage space is very limited
* `/tungstenfs/scratch` – can be used for important raw data. Is backed up securely
* `/tungstenfs/nobackup` – should be used for all analysis outputs since they can be recovered easily

Note if you connect to tungsten locally on Mac, the path will change to `/Volumes/tungsten/`. Everything else will stay the same.

## FMI server architecture
While koopa is run independently of any visible servers, the analysis might be more computationally intense than usual. If you need a server to run any followup, there are a few available for usage:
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

