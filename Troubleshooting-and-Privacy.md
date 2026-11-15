# Troubleshooting and privacy

| Symptom | What to check |
| --- | --- |
| The menu entry is missing | Confirm **orbilume** is enabled, check JOSM and Java versions, then restart. |
| Search returns no scenes | Expand the date range, raise the scene cloud limit, or try Earth Search. |
| Earth Search crop is too large | Zoom in and click **Use map view**, or enter a smaller box. |
| Earth Search layer is blank | Use Web Mercator (EPSG:3857) and check that the scene covers the AOI. |
| AOI cloud estimate is unavailable | The scene may have no readable classification band or no valid samples in the AOI. Try another Earth Search scene. |
| EOPF shows tile errors | Check provider availability and try Earth Search if needed. |

Search sends the bounding rectangle, dates, and scene cloud limit to the selected imagery provider. Earth Search also receives HTTPS requests for public imagery byte ranges. The plugin decodes crops in memory. EOPF tiles use JOSM's normal cache and proxy settings. Object IDs, tags and edit contents stay in JOSM. Orbilume has no accounts, telemetry, or OSM upload feature.

When reporting an issue, include the Orbilume version, JOSM revision, Java version, imagery provider, and the error text. Share a public example AOI if it helps reproduce the problem.

[Report an issue](https://github.com/erickfaria/orbilume/issues) · [Earth Search](https://github.com/Element84/earth-search) · [Copernicus EOPF Explorer](https://explorer.eopf.copernicus.eu/)
