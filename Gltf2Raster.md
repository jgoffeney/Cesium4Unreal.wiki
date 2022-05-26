[[Back|Applications]]

The _Gltf2Raster_ application converts data in the 3d tile format to a raster format. 

## Command Line

```
gltf2raster
  [-mode {PRINT/MOSAIC/FRAMEBUFFER/WINDOW}]
  [-vs vsfilepath]
  [-fs fsfilepath]
  [-targetdims xsize ysize]
  [-modellistfile modelsfilepath]
  sourcemodelpath targetrasterpath
```

## Desciption

|Parameter|Description|Options|Notes|
|---|---|---|---|
|_-mode_|Sets the mode for app|PRINT, MOSAIC, FRAMEBUFFER or WINDOW||
|_-vs_|the path to the vertex shader file|||
|_-fs_|the path to the framebuffer shader file|||
|_-targetDims_|the target raster pixel dimensions as _width_ and _height_|||
|_-modelListFile_|the path to the model list file||[See here](#modellistfile)|
|_-cartoBoundsDegrees_|the source model's cartographic bounds as minXDegrees maxXDegrees minYDegrees maxYDegrees minZMeters maxZMeters||Used for a single model using either degrees or radians version.|
|_-cartoBoundsRadians_|the source model's cartographic bounds as minXRadians maxXRadians minYRadians maxYRadians minZMeters maxZMeters||Used for a single model using either degrees or radians version.|
|_-noData_|the target raster NODATA value (default: -9999)|||
|_sourceModelPath_|the single GLB model file path for _WINDOW_, _FRAMEBUFFER_ and _PRINT_ mode|||
|_targetRasterPath_|the target raster for _FRAMEBUFFER_ and _MOSAIC_ mode|||

### ModelListFile

The format of the model list input file is one model per line as:

_minXDegrees_ _minYDegrees_ _maxXDegrees_ _maxYDegrees_ _modelFilePath_

Example:

```
-121.58122155442273 46.825995093357726 -121.5754930213787 46.82896363675754 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25769_30200.glb
-121.5869504318766 46.826920791100605 -121.58122145394506 46.829889407619774 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25770_30199.glb
-121.58362052327581 46.827942231838996 -121.57789162090754 46.830910898210284 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25769_30199.glb
-121.58029048280787 46.82896362219751 -121.57456167479263 46.83193234864885 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25768_30199.glb
-121.58601989603953 46.829889380571814 -121.58029052637251 46.83285820649909 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25769_30198.glb
-121.5826896397305 46.83091091872268 -121.57696033860898 46.83387976738601 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25768_30198.glb
-121.58841945278856 46.831836583654486 -121.58268973677383 46.834805545014866 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25769_30197.glb
-121.58601936474588 46.82794214343368 -121.5745613119192 46.83387968174998 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_14_12884_15099.glb 
-121.58508914179757 46.83285822503078 -121.57935941142709 46.835827211776994 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25768_30197.glb
-121.58175862396587 46.83387978347739 -121.57602897025046 46.83684879286695 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25767_30197.glb 
-121.58748872029715 46.83480552823109 -121.58175865289304 46.83777467718297 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25768_30196.glb
-121.58122155442273 46.825995093357726 -121.5754930213787 46.82896363675754 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25769_30200.glb
-121.5869504318766 46.826920791100605 -121.58122145394506 46.829889407619774 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25770_30199.glb
-121.58362052327581 46.827942231838996 -121.57789162090754 46.830910898210284 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25769_30199.glb
-121.58029048280787 46.82896362219751 -121.57456167479263 46.83193234864885 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25768_30199.glb
-121.58601989603953 46.829889380571814 -121.58029052637251 46.83285820649909 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25769_30198.glb
-121.5826896397305 46.83091091872268 -121.57696033860898 46.83387976738601 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25768_30198.glb
-121.58841945278856 46.831836583654486 -121.58268973677383 46.834805545014866 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25769_30197.glb
-121.58601936474588 46.82794214343368 -121.5745613119192 46.83387968174998 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_14_12884_15099.glb 
-121.58508914179757 46.83285822503078 -121.57935941142709 46.835827211776994 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25768_30197.glb
-121.58175862396587 46.83387978347739 -121.57602897025046 46.83684879286695 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25767_30197.glb 
-121.58748872029715 46.83480552823109 -121.58175865289304 46.83777467718297 H:\Terracotta\glb2raster\data\GLBOverlap\latest_dsm_data_0_189.3tz_2_15_25768_30196.glb
```

## Usage

Mosaic multiple GLB files 

```
.\glb2raster.exe -mode mosaic -vs ..\..\..\shaders\ECEF2LLAVertexShader.txt  -fs ..\..\..\shaders\ECEF2LLAFramebufferFragmentShader.txt -targetdims 1000 1000 -modelListFile glbtiles.txt mosiacRaster.asc
```