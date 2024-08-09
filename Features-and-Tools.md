This page describes the basic usage and relevant parameters of our three main tools: `Data Preprocessing Widget`, `Shipwreck Segmentation Widget`, `Model Thresholding Widget`, and `Non-maximum Suppression (NMS) Widget`.

# Data Collection & Preprocessing Widget

![Prep](https://github.com/user-attachments/assets/38f23f5c-2abf-42cd-b455-87aee3b32524)

To properly preprocess your input bathymetry data for the segmentation algorithm please following the corresponding instructions.

<details>
  <summary><b>I am working with a raw GeoTiff File</b></summary>
  
_Shipwreck Seeker_ requires the input raster layer to be a GeoTiff format and contain Red, Green, and Blue channels (see the _Mesa_ layer on the left side of the figure). If the desired raster layer has a different number of channels or is a different format do the following:
* Right-click on the raster layer and select `Export` -> `Save As`
* Select the output mode to be `Rendered Image` and enter a new file name
* Ensure that the Format is `GeoTiff`
* Select `OK` in the bottom right and use the newly created Raster Layer instead of the original as an input to _Shipwreck Seeker_

Finally, ensure that the GeoTiff is associated with a valid Coordinate Reference System (CRS) by right clicking on the layer and inspecting the `Layer CRS` category
</details>

<details>
  <summary><b>I am working with a Variable Resolution *.BAG File</b></summary>
  
  The first important step with VR *.BAG files is to make sure that they are loaded in to QGIS properly. Select `Layer` -> `Add Layer` -> `Add Raster Layer` to open the loading widget. Select your BAG file. Then, set the `MODE` to `INTERPOLATED`. This should render the raster layer at the highest resolution possible. 

Typically, this process ends up with a high resolution Raster image with two bands: 1) Elevation, and 2) Uncertainty. To convert this raster format into an image format that the algorithm can process, we need to use the Preprocessing Widget located under `Raster` -> `Shipwreck Seeker Menu` -> `Preprocess Raster Layer`. 

![preprocess](https://github.com/user-attachments/assets/f44dc664-dbf5-48d1-9630-1bddca28dd02)\

Use this widget to select the Raster that you would like to preprocess and select a local mean and infill radius for the preprocessed image. This algorithm works by taking local means and std devations in the neighborhood of pixels, and highlights pixels with values with elevation values further from the mean. This gives the nice property of "coloring" the image in a consistent way across the entire raster, even if the average depth gradually changes. 

After running this widget, the output file can be viewed in QGIS and should have three color channels: Red, Green, and Blue!

</details>


# Shipwreck Segmentation Widget

![seek](https://github.com/user-attachments/assets/157d9eb8-4d25-4790-9ccd-33eb07b5a157)


The main tool of this plugin provides the ability to process various raster layers in QGIS using a pytorch model. After installing the plugin access the main widget by clicking `Raster` -> `Shipwreck Seeker Menu` -> `Shipwreck Seeker`. 

<details>
  <summary><b>Usage Description</b></summary>

![view1](https://github.com/umfieldrobotics/ShipwreckSeekerQGISPlugin/assets/54146662/98175072-2113-4599-96e1-c46973d98025)

To use the _Shipwreck Seeker_, walk through the diagram in order. 

### Step 1: Create a Valid GeoTiff Raster Layer
_Shipwreck Seeker_ requires the input raster layer to be a GeoTiff format and contain Red, Green, and Blue channels (see the _Mesa_ layer on the left side of the figure). If the desired raster layer has a different number of channels please revisit the above section.

### Step 2: Select a GeoTiff Raster Layer

### Step 3: Select a Clipping Extent
The clipping extent specifies the section of the raster to pass to the model to find shipwrecks. By selecting the `...` button you will see 3 ways to select the clipping extent: 

1. `Use Canvas Extent` - Will clip the selected raster to what is currently visible in the viewing window
2. `Use Layer Extent` - Will clip the raster to the bounds of any specified layer. If you select the same layer, it will simply input the whole raster layer to the model. 
3. `Select Extent on Canvas` - Will open the main window and the user can click-and-drag to select a bounding region 

### Step 4: Modify Advanced Parameters
Expand the drop-down to gain access to more advanced parameters. There are three categories of advanced parameters that are explained in detail below: 

**GPU Parameters**

These specify GPU settings via PyTorch that can speed up model inference times. If your computer has a PyTorch-compatable GPU, it should be listed in the dropdown. 

**Thresholding Parameters**

These parameters specify the "confidence threshold" of the model classifying pixels as archeological objects of interest (displayed as red) or background (displayed as blue). 

**Image Patches Overlap Parameters**

As a bit of background, the _Shipwreck Seeker_ UNet model takes as input 501x501x3 images patches of multibeam sonar imagery. To allow this model to run on raster data larger than 501x501 pixels we chop up the input raster into many chunks square image chunks, pass each of them through the model to generate predictions, and recombine the predictions at the end of processing. A common way of ensuring that transitions between each chunk in the final image is smooth is to have chunks overlap and apply some gaussian smoothing. 

This final set of parameters specifies the amount of overlap between each chunk. The more overlap, the smoother (and less error prone) the final image will appear. However, more overlap increases the amount of total chunks and drastically may increase runtime. 

### Step 5: Specify Output Options
First, select the output file destination. Ensure that the output file is unique. The user also has the option to output the prediction numpy array (without thresholding) and the option to open the generated segmented GeoTiff in QGIS directly after inference.   

### Step 6: Hit OK to Begin Inference

</details>

# Model Prediction Thresholding Widget

![thre](https://github.com/user-attachments/assets/58c34171-71a6-43b5-b90d-e216ceb5f12d)


A useful "debugging" tool that we provide gives the ability to take in raw model segmentation output (as a numpy array) and output a final segmentation image by using different thresholding values. To access this tool, click `Raster` -> `Shipwreck Seeker Menu` -> `Threshold Model Output`. 

<details>
  <summary><b>Usage Description</b></summary>

![thresholding_widget](https://github.com/user-attachments/assets/c114349a-000e-4741-9800-1afb94d675e7)



### Step 1: Select a Valid Shipwreck Segmentation Numpy Data Product and Initial Tiff Segmentation

### Step 2: Preview the Image

### Step 3: Specify output tiff file and open result in QGIS

</details>

# Bounding Box Extraction

![bbox](https://github.com/user-attachments/assets/f22a5ea8-1676-4504-9ef8-612f8f4c5715)

A simple widget that operates in a semgneted raster and outputs bounding boxes as Vector Layer Polygons in QGIS.

<details>
  <summary><b>Usage Description</b></summary>

![bbox_widget](https://github.com/user-attachments/assets/8fd1c5d3-0651-4bfc-82f5-05143589246f)




</details>
