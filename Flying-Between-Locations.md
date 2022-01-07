[[Back|Cesium Unreal Examples]]

## Description

This page describes the basics for moving the _DynamicPawn_ between locations on the globe.  On initialization I read the geospatial bounds for each tile set to use as the fly-to point. When pressing return the pawn flies to the next location.    

## Reading the Target Points

 The target coordinates are [[read from the JSON source files|Reading Tile3d Attributes]].