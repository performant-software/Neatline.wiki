You can also create features by entering [Well-Known Text (WKT)][wkt] directly. WKT is a text format for describing features. This document describes how to enter WKT directly into Neatline.

## Converting to [EPSG 900913 / EPSG 3857][epsg3857]

Probably the biggest sticking point for entering WKT is making sure that you use the correct projection. This needs to be [EPSG 3857][epsg3857]. Of course, if your data already uses EPSG 3857, you can skip this section.

You can convert many coordinate systems, including WGS 84, to EPSG 3857 at the [Coordinates transformation online][cs2cs] site.

In the left-hand panel, paste in the coordinates that you want to transform. If you're using WGS 84, you may need to check "Switch X <-> Y." Then click the "Transform" button to get the results.

![Coordinates transformation online](http://neatline.org/wp-content/uploads/2014/06/transform.png)

Copy the results from the "Output - transform pairs" panel, and change to the window containing your Neatline editor.

## Entering WKT

In the Neatline editor, select the item that you want to add WKT for and choose the "Map" tab. At the bottom of this pane, enter the WKT in the box labelled "Geometry (Well-Known Text)," wrapping the whole thing in a `GEOMETRYCOLLECTION`.

If necessary, make sure you're using the re-projected data from the previous section.

Click "Save."

For example, this places a point on Charlottesville, VA.

![Charlottesville, VA](http://neatline.org/wp-content/uploads/2014/06/charlottesville-neatline.png)


[cs2cs]: http://cs2cs.mygeodata.eu/
[epsg3857]: http://wiki.openstreetmap.org/wiki/EPSG:3857
[wkt]: http://en.wikipedia.org/wiki/Well-known_text