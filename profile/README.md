# Matrix Runout

Plugins for [Lidarr](https://lidarr.audio). Each one installs from **System > Plugins** in a Lidarr build with plugin support (the nightly/plugins branch). Paste the repository URL, select **Install**, then restart Lidarr.

| Plugin | What it does | Install URL |
|---|---|---|
| [Deezer](https://github.com/matrix-runout/Lidarr.Plugin.Deezer) | Adds Deezer as an indexer and download client without Deemix, with ARL protection and request pacing. A maintained fork of TrevTV's plugin. | `https://github.com/matrix-runout/Lidarr.Plugin.Deezer` |
| [Unique Singles](https://github.com/matrix-runout/lidarr-plugin-uniquesingles) | Finds singles whose tracks already appear on monitored albums and unmonitors them. A maintained fork of jtstothard's plugin with a Lidarr 4.x build. | `https://github.com/matrix-runout/lidarr-plugin-uniquesingles` |
| [Match Threshold](https://github.com/matrix-runout/lidarr-plugin-matchthreshold) | Makes Lidarr's hardcoded 80% album match and 60% track match thresholds configurable. | `https://github.com/matrix-runout/lidarr-plugin-matchthreshold` |

Every plugin ships a `net8.0` build for Lidarr 3.x and a `net10.0` build for Lidarr 4.x. Lidarr installs the one that matches its own .NET version.

The [Lidarr plugins page](https://wiki.servarr.com/en/lidarr/plugins) on the Servarr wiki covers these and other community plugins.

## Installed before the move?

These repositories moved here from a personal GitHub account in November 2026. Lidarr keeps each plugin in a folder named after the repository owner, so an update from the new location can leave a second copy behind.

- **Deezer** removes the old copy on its own. Restart Lidarr once after the update.
- **Unique Singles** and **Match Threshold**: uninstall the plugin in **System > Plugins**, install it again from the URL above, and restart Lidarr. Lidarr keeps your settings.

## Reporting problems

Open an issue in the plugin's repository and include your Lidarr version and the relevant lines from **System > Logs**.
