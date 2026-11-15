# Imagery workflow

Follow the [Vienna walkthrough](Mapping-Example) for an example with two acquisitions and a bounding box you can paste.

1. Open **Imagery → Orbilume**. Use the viewport, selected objects, or a pasted bounding box in west, south, east, north order.
2. Choose a provider and set acquisition dates and a maximum scene cloud percentage. Click **Search**.
3. Select a scene and a composition, then click **Load imagery**. Hide or remove the imagery in the Layers panel.

| Composition | RGB channels | Use |
| --- | --- | --- |
| Natural color | B04, B03, B02 | Identify visible features |
| Vegetation | B08, B04, B03 | Separate vegetation from other surfaces |
| Soil and vegetation | B12, B8A, B04 | Compare exposed soil and vegetation |

## Earth Search preview and comparison (v0.4.0)

Choose a scene and click **Preview AOI** for a small natural-color crop. The preview estimates cloud and cloud shadow from the Sentinel-2 Scene Classification Layer. It also shows the share of the AOI with valid samples. The catalog filter still uses scene-wide cloud cover. Valid coverage measures how much of the selected rectangle has usable scene-classification samples. Cloud and shadow percentages are calculated within that valid portion.

![AOI preview with cloud, shadow, and valid coverage estimates](https://raw.githubusercontent.com/erickfaria/orbilume/v0.4.0/docs/images/orbilume-preview.png)

*Contains modified Copernicus Sentinel data 2026, accessed through Earth Search (Element 84).*

Select two scenes from different dates with Ctrl-click (Cmd-click on macOS), choose one composition, and click **Compare dates**. Right-click the resulting layer and choose **Switch to [date]**. The dates share one extent and pixel grid. Switching leaves the current map view in place.

Compare persistent features across dates before interpreting a land-use boundary.

When you use Sentinel-2 imagery to edit OpenStreetMap, record `source=Sentinel-2` in the changeset. [OpenStreetMap changeset guidance](https://wiki.openstreetmap.org/wiki/Sentinel-2#Changeset_Source)

[Sources, licenses, and privacy](Sources-and-Licenses)
