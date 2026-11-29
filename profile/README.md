# Matrix Runout

Plugins for [Lidarr](https://lidarr.audio). Each one installs from **System > Plugins** in a Lidarr build with plugin support (the nightly/plugins branch). Paste the repository URL, select **Install**, then restart Lidarr.

| Plugin | What it does | Install URL |
|---|---|---|
| [Deezer](https://github.com/matrix-runout/Lidarr.Plugin.Deezer) | Adds Deezer as an indexer and download client without Deemix, with ARL protection and request pacing. A maintained fork of TrevTV's plugin. | `https://github.com/matrix-runout/Lidarr.Plugin.Deezer` |
| [Match Threshold](https://github.com/matrix-runout/lidarr-plugin-matchthreshold) | Makes Lidarr's hardcoded 80% album match and 60% track match thresholds configurable. | `https://github.com/matrix-runout/lidarr-plugin-matchthreshold` |

Each plugin ships a `net8.0` build for Lidarr 3.x and a `net10.0` build for Lidarr 4.x. Lidarr installs the one that matches its own .NET version.

**Unique Singles** now installs from the original, [jtstothard/lidarr-plugin-uniquesingles](https://github.com/jtstothard/lidarr-plugin-uniquesingles). The fork here is retired and only tests pull requests for it. If you installed Unique Singles from this org, its last release shows a warning on **System > Status**, and [the fork's README](https://github.com/matrix-runout/lidarr-plugin-uniquesingles#this-fork-is-retired) lists the steps to switch.

The [Lidarr plugins page](https://wiki.servarr.com/en/lidarr/plugins) on the Servarr wiki covers these and other community plugins.

## Installed before the move?

These repositories moved here from a personal GitHub account in November 2026. Lidarr keeps each plugin in a folder named after the repository owner, so the first update from the new location lands in a new folder next to the old one. Existing installs keep working, and Lidarr still finds updates because GitHub redirects the old addresses.

Deezer and Match Threshold each remove the old copy on the first start after the update and log a warning asking you to restart Lidarr. Restart once and a single copy loads, with your settings intact.

If **System > Plugins** still lists a plugin twice after the restart, uninstall both copies, install it again from the URL above, and restart Lidarr.

## Reporting problems

Open an issue in the plugin's repository and include your Lidarr version and the relevant lines from **System > Logs**.
