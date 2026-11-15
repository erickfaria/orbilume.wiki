# Installation

Use **JOSM r19369 or later** and **Java 17 or later**.

## Install from the JOSM catalog

Orbilume is listed in the [JOSM plugin catalog](https://josm.openstreetmap.de/wiki/PluginsSource#Orbilume). Open **Preferences → Plugins**, download the current list, enable **orbilume**, and restart if prompted.

## Install manually

Download [orbilume.jar](https://github.com/erickfaria/orbilume/releases/latest/download/orbilume.jar) from GitHub. Copy it into the JOSM plugins directory and keep the filename unchanged. On Debian, the default location is `${XDG_DATA_HOME:-$HOME/.local/share}/JOSM/plugins`. Restart JOSM, enable the plugin under **Preferences → Plugins**, and restart again if prompted.

Open **Imagery → Orbilume**. The icon shows three colored imagery bands inside a crop frame.

## Verify and update

Download `SHA256SUMS` next to the JAR on the same [release page](https://github.com/erickfaria/orbilume/releases) and run `sha256sum -c SHA256SUMS` in the download directory. Use **Update plugins** for a catalog install, or replace the JAR and restart for a manual install.

To remove the plugin, disable it in **Preferences → Plugins** and restart JOSM. For a manual install, you can then remove `orbilume.jar`.
