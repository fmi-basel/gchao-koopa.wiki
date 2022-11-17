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
