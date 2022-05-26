[[Back|Applications]]

The _Gltf2Raster_ application converts data in the 3d tile format to a raster format. 

## Parameters

|Parameter|Description|Options|
|---|---|---|
|-mode|Sets the mode for app||
|-vs|the path to the vertex shader file||
|-fs|the path to the framebuffer shader file||
|-targetdims|the target raster pixel dimensions as _width_ and _height_||

## Usage

```
.\glb2raster.exe -mode mosaic -vs ..\..\..\shaders\ECEF2LLAVertexShader.txt  -fs ..\..\..\shaders\ECEF2LLAFramebufferFragmentShader.txt -targetdims 1000 1000 -modelListFile H:\Terracotta\glb2raster\data\GLBOverlap\glbtiles2x.txt "C:\Users\Jason Goffeney\Downloads\Glb2RasterOutput\mosiac2x_4.asc"
```