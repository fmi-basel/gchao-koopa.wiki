## Output folder and file structure
After running koopa, every task will have its own output directory. These are named after the task and might contain the channel index to avoid duplication. Every folder contains all task-output files for every image to be processed. In addition there are a few more “wildcard” files that will appear in the analysis directory:
* `koopa.cfg` – The same configuration file you used to run the pipeline with some additional metadata. In case you want to rerun your analysis or check which parameters were used, this is the place to go.
* `summary.csv` / `summary_cells.csv` – The key output files containing everything you need for subsequent analysis. Every row corresponds to one spot / cell respectively and its associated values and measurements. The details of the output files are described below. They can be combined to one large summary file by joining the `FileID` and `cell_id` columns.
* `alignment.npy` / `alignment_pre.tif` / `alignment_post.tif` – In case alignment was performed, the two `.tiff` files serve as a quick visual check for proper transformations. The `.npy` file is used internally and stores the affine transformation matrix.
* `conda-environment.yaml` - A list of all packages used for the analysis to report specific versions or for troubleshooting.
* `system-info.json` - Basic system information for reproducibility in case of differing operating systems.


## Output summary files
The `summary.csv` and `summary_cells.csv` files contain a bunch of columns that are described below.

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

## Analysis
All subsequent analysis can be done in any software of choice (python, R, Knime, Matlab). Lab members can upload their analysis workflows to the `Koopa-analysis` folder in this repository in a folder with their FMI name and subsequently the project folder, e.g. `koopa-analysis/eichbast/smgcn4`. Every folder should contain the following files:
* `koopa.cfg` – to reproduce the analysis
* `README.md` - short readme outlining what the project was about for future reference. GitHub will display this in the folder using [Markdown syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
* `requirements.txt` - any requirements to reproduce the analysis (e.g. package versions)
* `analysis` - the actual analysis as notebook, workflow, script, etc.