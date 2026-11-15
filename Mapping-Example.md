# Walkthrough · Compare two dates in Vienna

This example uses a small public area in Vienna, Austria. It demonstrates how to compare imagery at a fixed map position before making an editing decision.

## Search the example area

1. Open **Imagery → Orbilume** and choose **Earth Search (Element 84)**.
2. Paste the bounding box below into **Area of interest**, in west, south, east, north order.

   ```text
   16.4100,48.1950,16.4300,48.2050
   ```

3. Use **Start date** `2026-08-01`, **End date** `2026-10-31`, and a **Maximum scene cloud cover** of `30`. Click **Search**.
4. Select one result and click **Preview AOI**. Check valid coverage and look at the crop before choosing a date. A low cloud percentage is less useful when the scene covers only part of the rectangle.

## Load and switch dates

1. Select the results dated **2026-08-09** and **2026-09-28** for tile **T33UWP**. Use Ctrl-click (Cmd-click on macOS). Run **Preview AOI** with each row selected individually if you want to verify both crops first.
2. Choose **Natural color** and click **Compare dates**. Use **Web Mercator (EPSG:3857)** for the comparison layer.
3. In the Layers panel, right-click the comparison layer and choose **Switch to [date]**. The acquisition date in the layer name changes while the map stays at the same position and zoom.

The scene IDs checked for this example are `S2C_T33UWP_20260809T095512_L2A` and `S2C_T33UWP_20260928T095029_L2A`. Catalog results can change. If either scene is unavailable, use two distinct dates whose previews cover the same rectangle.

Compare the position of a visible boundary in both dates. A change in color alone can come from vegetation, shadows, or image rendering. Use JOSM's normal tools if you make an edit.

[Imagery workflow](Imagery-Workflow) · [Troubleshooting](Troubleshooting-and-Privacy)
