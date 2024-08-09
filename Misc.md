# Uploading a Variable Resolution Bag File
Take this survey for example from [NOAA](https://www.ngdc.noaa.gov/nos/H12001-H14000/H12527.html). Download the Variable Resolution (VR) BAG file and load it into QGIS. Do this by going to `Layer` -> `Add Layer` -> `Add Raster Layer`. Set the downoaded VR bag file to `dataset` and set the `Mode` to `INTERPOLATED`.

# Random Crashes
There seems to be recurring crashes when trying to operate on very large raster files. If applicable, this could be a `ulimit` issue on the running device. The main issue is the way that the code currently does processing on the entire raster arrays by reading them in as extremely large numpy arrays (which likely exceeds process RAM limits in some cases). In the future, it may be useful to put effort into doing processing steps in chunks. 

For now, a decent workaround is to simply crop the rasters to be smaller for the segmentation algorithms to work properly. This can be done by going to `Raster` -> `Extraction` -> `Clip Raster By Extent`.

# Square Artifacts After Running Segmentation Algorithm
Square artifacts can show up using the current code because of the way that the algoirthm chunks the input raster and passes the chunks through the network. See [this issue](https://github.com/umfieldrobotics/ShipwreckSeekerQGISPlugin/issues/5) for a possible solution. 