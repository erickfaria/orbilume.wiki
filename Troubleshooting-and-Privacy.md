# Troubleshooting

| Symptom | What to check |
| --- | --- |
| The menu entry is missing | Confirm **orbilume** is enabled, check JOSM and Java versions, then restart. |
| Search returns no scenes | Expand the date range, raise the scene cloud limit, or try Earth Search. |
| Earth Search crop is too large | Zoom in and click **Use map view**, or enter a smaller box. |
| Earth Search layer is blank | Use Web Mercator (EPSG:3857) and check that the scene covers the AOI. |
| AOI cloud estimate is unavailable | The scene may have no readable classification band or no valid samples in the AOI. Try another Earth Search scene. |
| EOPF shows tile errors | Check provider availability and try Earth Search if needed. |
| A provider is limiting requests | Wait before trying again. |

See [Sources, licenses, and privacy](Sources-and-Licenses) for the original terms and a description of the data sent to each provider.

When reporting an issue, include the Orbilume version, JOSM revision, Java version, imagery provider, and the error text. Share a public example AOI if it helps reproduce the problem.

[Report an issue](https://github.com/erickfaria/orbilume/issues) · [Earth Search](https://github.com/Element84/earth-search) · [Copernicus EOPF Explorer](https://explorer.eopf.copernicus.eu/)
