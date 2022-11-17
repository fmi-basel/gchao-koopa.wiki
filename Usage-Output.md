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