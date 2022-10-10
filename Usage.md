## Creating a configuration file
To run koopa, a configuration file is required where all parameters are kept. This can be created using:
* `koopa --create-config`

A `koopa.cfg` file will appear in the current working directory. Descriptions as to what the parameters do are described in the file directly. Once you have this configuration file you can reuse it for all subsequent analyses.

## Running the full pipeline
Once a suitable set of parameters have been determined, running koopa is nothing more than a single command:
* `koopa --config CONFIG --workers WORKERS`

Where `CONFIG` is the path to the configuration file and `WORKERS` is the number of parallel workers to be employed. This is mainly limited by the number of cores on your computer/server as well as the number of images to be processed at once. For local runs a good starting point is 2 and for xenon servers 12.

Once koopa has finished running you will see a summary at the end of the standard output which will look something like this:

![execution_summary](https://user-images.githubusercontent.com/45177685/194834520-7cfe842c-b8e8-4425-8909-5bb01fdf0db5.png)

This will describe all tasks that had to run in order to complete the pipeline. Depending on output file presence, some will be listed as “completed” while others as “ran”. If tasks fail due to various reasons they will also be specified here. Lastly, if the progress looks “: )” the workflow completed successfully while a “: (“ will denote a failure.

## Running a subset of the pipeline
If certain tasks should be run individually, you can add the parameter `--task TASK` specifying the desired task to be run. Additionally, the parameter `--force` deletes the typical dependency graph and reruns the task or workflow forcefully. This is useful if parameters change and you only want to rerun a certain task.

## Visualization and feedback
After running the pipeline, everything can be visualized in [napari](https://napari.org/stable/). Open up napari from your environment where `koopa-viz` has been installed by running napari.

In napari’s menu under “Plugins” open up “koopa-viz: Koopa”. This will open up a widget to allow for simple visualization:
1. Select the analysis directory of a successful run
1. Select the file to be visualized under “Current File” and press “Load” to open the files. This might take a while if your images are large and you aren’t connected via Ethernet cable!
1. Inspect the image, segmentation maps, spot detection using the tools provided by napari. An overview of the functionality can be found [here](https://napari.org/stable/tutorials/fundamentals/quick_start.html).
1. Edit segmentation maps and spot detections in case of bad performance.
1. Save the edits to the analysis folder using “Save Edits”.
1. Change between images using the previous/next navigation or the file list dropdown.
1. Use the “Viewing Options” to your advantage by remembering the same contrast settings between images or hiding all layers.
1. **Important**: If changes have been made using “Save Edits” make sure to rerun the summary creation step of the analysis using:
    * `koopa --config CONFIG --task MERGE --force`

If the analysis checks out, you can continue with all subsequent analyses.

## Currently available models

### deepBlink
Name | Data | What for?
-- | -- | --
model_fish |   |  
model_ms2 |   |  
model_suntag |   |  
210910_141210_jess_hr38 | 20210910_tsites_hr38.npz | Not pre-trained on combination of previous labels and new hr38 -> hr38 (Flies)
210503_103022_JM_FISH_4 | 20210503_tsites_clean.npz | Not pre-trained -> kay, best (Flies)
  |   |  

### Segmentation
Name | Data | What for?
-- | -- | --
20210914_inceptionv3_aug | 20210913_seg_hr38.npz | imagenet pretrained inceptionv3 with data augmentation and labels from hr38 -> hr38 (Flies)
20210922_inceptionv3_aug | 20210922_seg_hr38_kay.npz | imagenet pretrained inceptionv3 with data augmentation and labels from hr38 and new kay -> kay (Flies)
  |   |  


## Model training
Disclaimer: this section isn’t as dummy-proof as the ones above and expects some additional python / Fiji macro coding knowledge.

After training a new model, please upload it together with the corresponding dataset npz file to the folder on tungsten and add a new row above describing what it is for. In general, you’ll have to start with creating a set of images to be labeled (using Fiji, python, etc.). A good starting point is usually 100 images à 1024px by 1024px.

### deepBlink models
* Follow the labeling procedure described [here](https://github.com/BBQuercus/deepBlink/wiki/Datasets), under Section “TrackMate based labeling and export”. In case TrackMate changed things once again, [create an issue on GitHub](https://github.com/BBQuercus/deepBlink/issues) so the wiki get’s updated.
* Follow the training and guidelines [here](https://github.com/BBQuercus/deepBlink/wiki/Usage).
* Check your models performance using the `deepblink visualize` submodule.
* Add the new model together with the corresponding dataset npz file to the folder on tungsten and add a new row above describing what it is for.

### Cellpose segmentation models
* Follow the latest docs on their [website](https://cellpose.readthedocs.io/en/latest/index.html).
* TODO add option to pass path as parameter.

### Other segmentation models
* Label images using the ROI manager and freehand/polygon selection tools. Add regions using [T].
* Export the maps using the `save_segmaps.ijm` script.
* Follow [this notebook](https://github.com/BBQuercus/koopa/blob/main/notebooks/segmentation.ipynb) as a helping example to train a new `segmentation_models` model trying out different types of preprocessing, data augmentation, and network architectures if necessary.