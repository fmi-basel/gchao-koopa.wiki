## Currently available models

### deepBlink
Name | Data | What for?
-- | -- | --
model_fish | esther_fish.npz | Primary FISH spot detection model for most use cases encountered on Johnson
model_ms2 | esther_ms2.npz | MS2 mRNA spot detection model only detecting cytoplasmic spots
model_suntag | esther_suntag.npz | SunTag spot detection model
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
* Follow the labeling procedure described [here](https://github.com/BBQuercus/deepBlink/wiki/Datasets), under Section `TrackMate based labeling and export`. In case TrackMate changed things once again, [create an issue on GitHub](https://github.com/BBQuercus/deepBlink/issues) so the wiki get’s updated.
* Follow the training and guidelines [here](https://github.com/BBQuercus/deepBlink/wiki/Usage).
* Check your models performance using the `deepblink visualize` submodule.
* Add the new model together with the corresponding dataset npz file to the folder on tungsten and add a new row above describing what it is for.

### Cellpose segmentation models
* Follow the latest docs on their [website](https://cellpose.readthedocs.io/en/latest/index.html).
* Once trained, the model files can be passed to the `cellpose_models` argument in the configuration file.

### Other segmentation models
* Label images using the ROI manager and freehand/polygon selection tools. Add regions using [T].
* Export the maps using the `save_segmaps.ijm` script.
* Follow [this notebook](https://github.com/BBQuercus/koopa/blob/main/notebooks/segmentation.ipynb) as a helping example to train a new `segmentation_models` model trying out different types of preprocessing, data augmentation, and network architectures if necessary.