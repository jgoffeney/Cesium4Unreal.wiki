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

|Parameter|Description|Options|
|---|---|---|
|_-mode_|Sets the mode for app||
|_-vs_|the path to the vertex shader file||
|_-fs_|the path to the framebuffer shader file||
|_-targetDims_|the target raster pixel dimensions as _width_ and _height_||
|_-modelListFile_|the path to the model file||
|_sourceModelPath_|the single GLB model file path for _WINDOW_, _FRAMEBUFFER_ and _PRINT_ mode||
|_targetRasterPath_|the target raster for _FRAMEBUFFER_ and _MOSAIC_ mode||

## Usage

```
.\glb2raster.exe -mode mosaic -vs ..\..\..\shaders\ECEF2LLAVertexShader.txt  -fs ..\..\..\shaders\ECEF2LLAFramebufferFragmentShader.txt -targetdims 1000 1000 -modelListFile H:\Terracotta\glb2raster\data\GLBOverlap\glbtiles2x.txt "C:\Users\Jason Goffeney\Downloads\Glb2RasterOutput\mosiac2x_4.asc"
```