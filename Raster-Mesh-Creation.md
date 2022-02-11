[[Back|General Topics]]

## Description

The goal is to create meshes from elevation raster tiles.  They need to be created to match imagery to use as textures.   

## Method

The raster meshes need to be converted to 3d vertices, uv texture coordinates, vertex normals and triangles.  

### Source Rasters

The source rasters for elevation and imagery are at the same resolution but to use the imagery as textures then the vertices need to be created from the intersections of the raster cells as shown below.      
   
![Raster](https://user-images.githubusercontent.com/10659547/153676266-41feaa50-9440-4230-9b98-9b38fad879ee.png)

### Vertices

Each vertex has an _x_, _y_ and _z_ component.  The _x_ and _y_ components can be computed from the raster's geospatial affine transform. 

The _z_ is the average of the values of the surrounding raster cells.  The edge vertex _z_ values should be identical between raster tiles so it is necessary to have an overlapping row of pixels between the adjacent rasters so the vertex averages are computed from the same values (to compute the vertex normals you need two overlapping rows and will be addressed below).  

The units in Unreal are in centimeters so to convert from meters the _x_, _y_ and _z_ values should be multiplied by 100.

   