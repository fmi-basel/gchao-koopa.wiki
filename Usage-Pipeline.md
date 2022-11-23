## Creating a configuration file
To run koopa, a configuration file is required where all parameters are kept. The default configuration file can be downloaded [here](). Just download it using your browser's `Save As`. Descriptions as to what the parameters do are described in the file directly. Some additional information is described in the [components chapter](https://github.com/BBQuercus/koopa/wiki/Components). Once you have this configuration file you can reuse it for all subsequent analyses.

### Configuration file conventions
Koopa has a central configuration file. There are a few key conventions that must be followed in order to make koopa happy:
* Channels are always `0-indexed` and are based on alphabetical order (ie. `w1` before `w2`).
* Paths should always be passed in their entirety. Remember to check the root name (as described in the [General chapter](https://github.com/BBQuercus/koopa/wiki/General))
* For list parameters, integers (channel indices) can be passed directly but strings have to be set in quotes (e.g. `[0, 1]`, `[“one”, “two”]`)
* Boolean parameters have to be written as `True` and `False` respectively.
> **IMPORTANT**. Since the workflow isn't run from a `gchao` account, read rights are limited to a single folder located here `/tungstenfs/scratch/gmicro_prefect/gchao`. All output paths must therefore be subdirectories thereof.

## Accessing the web interface
Log in to the prefect web interface at [http://app.prefect.cloud/](http://app.prefect.cloud/) with the credentials provided.

## Setting up Email-notifications
To get notified when a workflow finishes running you can enable Email notifications in the interface:
1. Navigate to `Notifications` in the sidebar
1. Click the `+`
1. Fill in the form
  1. Select `Completed`, `Cancelled`, `Crashed`, `Failed` under `Run states`
  1. Add a unique identifying tag (your FMI username)
  1. Add the Email
1. Select `create`


## Running the full pipeline
Once a suitable set of parameters have been determined, running koopa is nothing more than a few clicks:
1. Navigate to `Deployments` in the sidebar
1. Select the latest `koopa` version
1. In the top right select `Run>Custom`
1. Fill in the form
  1. Add your FMI username under tags to enable the Email notification from above
  1. Under parameters select `Custom`
  1. Provide the full path to the configuration file in a linux-compatible format (`/tungstenfs/...`)
  1. Select force dependent on re-run needs
1. Select `Run` and `koopa` will start running


## Looking at progress
Once `koopa` has started running, you can inspect the progress and troubleshoot errors in case something goes wrong.
1. Navigate to `Flow Runs` in the sidebar
1. Select your latest `Koopa >` run by clicking on the name (you can filter using the tags selection)
1. The logs from the run will appear in the `Logs` panel
1. The current status is shown on the top right
