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