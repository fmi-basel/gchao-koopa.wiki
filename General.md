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

## Components
Koopa is built up of individual tasks that have their own unique input, output, and configuration. There are several important things to note about these tasks:
* Tasks will only run if their output is not yet present – if the pipeline has already run (partially or completely), already executed steps are not rerun.
* Tasks have dependencies as described in the dependency graph – a downstream task will only run after the dependent upstream tasks have finished running successfully.
* Tasks are parallelizable – each task can run as its own process. Therefore, the more cores a machine has the faster everything will get executed. There are some limitations described in the usage.

Below are a few descriptions and important configuration options for all koopa tasks.

### Reference alignment
Used to align channels based on bead images. This will only be run if in the configuration section `PreprocessingAlignment` enabled is set to True. There are two main ways of performing the alignment that can be set using the method:
* `pystackreg` – a pixel intensity based method that can be used in the majority of cases.
* `deepblink` – a model specified in `model` will be used to detect bead spots and subsequently align coordinates. Choose this in case illumination settings are suboptimal / streaks of overexposure appear.

Both of these methods use affine transforms. Specify the directory in which single frame bead images have been saved to `alignment_dir`. If multiple images are present, a maximum projection between them will be calculated (this should only be beneficial if bead density is low).

### Preprocess
This task transforms raw microscopy data into a unified tiff file to be used in the downstream analysis. Depending on the type of analysis (2D/3D/time series), different options can be passed for registration, cropping, and binning. Note that the previously calculated reference alignment will be applied to these images (allowing you to use them for representative images).

### Detect / Track
The “raw” spot detection step. Specify as many channels as have to be detected and the associated deepBlink model. A list of currently available models can be found below.

The `SpotsTracking` section is used to both create tracks for time series data as well as to combine single z-slices in 3D data into single spots. For the 3D case, it is advised to set `gap_frames` to 0 since spots usually don’t disappear like in time series.

### Colocalize frame / Colocalize track
Used to perform colocalization analysis on 2D/3D (colocalize frame) or time series (colocalize track). This will only be run if in the configuration section `SpotsColocalization` enabled is set to True. Pass channels pairs to colocalize the second channel with the first one (ie. [0, 1] will colocalize channel 1 to channel 0).

For 3D analyses, `z_distance` is required to set the relative pixel size of z-steps (ie. 5 if the xy-distance/pixel size is 10 nm and the z-steps is 50 nm).

### Segment cells
There are a few options that can be passed to the selection parameter to suit your potential needs:
* `nuclei` – will segment the nucleus only. The associated `method_nuclei` can either be `cellpose` or `otsu` dependent on preference
* `cyto` – will segment the cytoplasm only. This is frequently used in SunTag analyses. The associated `method_cyto` will be ignored as only `cellpose` will be used
* `both` – will segment the nucleus first and use them as seeds to expand into the cytoplasm. The `method_nuclei` can be either `cellpose` or `otsu` but the `method_cyto` must NOT be `cellpose`.

### Segment other
For non-cellular segmentation such as organelles or granules. This will only be run if in the configuration section `SegmentationOther` `enabled` is set to True. There are a few options that can be passed to methods to suit your needs:
* `deep` – Deep learning based segmentation models using this [library]https://github.com/qubvel/segmentation_models). Details on how to train a model are below. Specify the backbones in order to perform the right data normalization before prediction.
* `otsu` / `li` – Standard mathematical operators applied to the image.
* `multiotsu` – Assumes the image contains 3 classes (background, two foregrounds). Will choose the highest class / second cutoff. Can be useful for signal with medium-low levels of background.

### Fly brain cells
For Jess. You can write it yourself ( ͡ᵔ ͜ʖ ͡ᵔ ).

### Merge
All previous tasks run on a single image. Merge will combine all of these images into the summary output. This will also calculate additional features from segmentation maps such as association, area, eccentricity, and number of cells.


## Output summary file
The `summary.csv` file contains a bunch of columns that are described below.

Name | Description
-- | --
FileID | Filename without any extensions. Make sure to follow the conventions above to make your life easier later.
x/y | deepBlink detected spot coordinates in x/y on the image.
mass | Total integrated brightness of the blob (sum of intensities) using trackpy.
size | Radius of gyration of its Gaussian-like profile using trackpy.
eccentricity | Eccentricity (0 is circular) of spot using trackpy.
signal | Highest intensity in spot neighborhood, i.e. the central pixel (rounded since pixels can’t be floating point).
frame | Frame (time series) or z-step (3D) the spot is in.
channel | Channel index the spot is in.
particle | Particle ID assigned to tracks along a time series or for colocalization.
coloc_particle | Particle ID of the spot in the other channel (depending on colocalization). NaN/0 if not colocalized.
cell_id | ID of the segmented cell (based on segmentation map) – 0 is not assigned / in background.
area_* | Total area in px of nucleus/cytoplasm.
eccentricity_* | Eccentricity (0 is circular) of nucleus/cytoplasm.
num_cells | Total number of cells (since cell_id’s are only present if cells contain spots).
nuclear | Whether the spot is located in the nucleus or not.