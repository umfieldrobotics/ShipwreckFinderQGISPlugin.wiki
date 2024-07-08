List of Features
* First


# Shipwreck Segmentation
The first, and main tool of this plugin provides the ability to process various raster layers in QGIS using a pytorch model. After installing the plugin access the main widget by clicking `Raster` -> `Shipwreck Seeker Menu` -> `Shipwreck Seeker`. 

![view1](https://github.com/umfieldrobotics/ShipwreckSeekerQGISPlugin/assets/54146662/98175072-2113-4599-96e1-c46973d98025)

To use the _Shipwreck Seeker_, walk through the diagram in order. 

### Step 1: Create a Valid GeoTiff Raster Layer
_Shipwreck Seeker_ requires the input raster layer to be a GeoTiff format and contain Red, Green, and Blue channels (see the _Mesa_ layer on the left side of the figure). If the desired raster layer has a different number of channels or is a different format do the following:
* Right-click on the raster layer and select `Export` -> `Save As`
* Select the output mode to be `Rendered Image` and enter a new file name
* Ensure that the Format is `GeoTiff`
* Select `OK` in the bottom right and use the newly created Raster Layer instead of the original as an input to _Shipwreck Seeker_

Finally, ensure that the GeoTiff is associated with a valid Coordinate Reference System (CRS) by right clicking on the layer and inspecting the `Layer CRS` category

### Step 2: Select a GeoTiff Raster Layer

### Step 3: Select a Clipping Extent
The clipping extent specifies the section of the raster to pass to the model to find shipwrecks. By selecting the `...` button you will see 3 ways to select the clipping extent: 

1. `Use Canvas Extent` - Will clip the selected raster to what is currently visible in the viewing window
2. `Use Layer Extent` - Will clip the raster to the bounds of any specified layer. If you select the same layer, it will simply input the whole raster layer to the model. 
3. `Select Extent on Canvas` - Will open the main window and the user can click-and-drag to select a bounding region 

### Step 4: Modify Advanced Parameters
Expand the drop-down to gain access to more advanced parameters. 

**Here we Are**



# Output Prediction Thresholding

# Non-maximum Suppression (NMS)