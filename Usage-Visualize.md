## Visualization and feedback
After running the pipeline, everything can be visualized in [napari](https://napari.org/stable/). Open up napari from your environment where `koopa-viz` has been installed by running `napari` in the command line.

In napari’s menu under `Plugins` open up `koopa-viz: Koopa`. This will open up a widget to allow for simple visualization:
1. Select the analysis directory of a successful run
1. Select the file to be visualized under `Current File` and press `Load` to open the files. This might take a while if your images are large and you aren’t connected via Ethernet cable!
1. Inspect the image, segmentation maps, spot detection using the tools provided by napari. An overview of the functionality can be found [here](https://napari.org/stable/tutorials/fundamentals/quick_start.html).
1. Edit segmentation maps and spot detections in case of bad performance.
1. Save the edits to the analysis folder using `Save Edits`.
1. Change between images using the previous/next navigation or the file list dropdown.
1. Use the `Viewing Options` to your advantage by remembering the same contrast settings between images or hiding all layers.
1. **Important**: If changes have been made using `Save Edits` make sure to rerun the summary creation step of the analysis using the unticked `force` option!

If the analysis checks out, you can continue with all subsequent analyses.