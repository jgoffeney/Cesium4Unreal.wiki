[[Back|Creating Landscapes]]

## References

* [Using Real-World Heightmap Data in Unreal - Building Worlds In Unreal - Episode 15](https://www.youtube.com/watch?v=r8x4tdqujwI)
* [High Resolution Heightmap Data - Building Worlds In Unreal - Episode 16](https://www.youtube.com/watch?v=RjwyFIUo5p8)
* [Real World Terrains in Unreal Engine](https://www.youtube.com/watch?v=htphx1UEct8)

## Formats

The default format is a 16 bit PNG.  

### TerreSculptor

[TerreSculptor](http://www.demenzunmedia.com/home/terresculptor/) is a free tool to convert elevation data to the Unreal Engine heightmap format.  

#### Creating 16 bit PNG

* Import the Geotiff
  * _File->Import Terrain_
  * Select geotiff format
* (Optional) Open Terrain Properties
  * Fiddle with settings to get an idea of how it will look in Unreal (does not alter actual data)
  * Set _XZ_ and _Y_ _spacing_ to 100.

![TerrainProperties](https://user-images.githubusercontent.com/10659547/160469175-f09a4276-6de1-4562-aa19-ed4536bee0a9.png)

* Export to PNG
  * _File->Export Terrain_
  * Select _PNG image_ format (not the _old codec_ version).

### Geotiffs and GIMP

The version of GIMP (at this time) supports the loading of 16 bit elevation data from geotiffs (it just loads its as a single channel TIFF) and then exporting as a supported PNG. The file name needs to contain _xN_yN_ where _N_ is a tile index.  The PNG export settings below works for me.  

![GIMP](https://user-images.githubusercontent.com/10659547/160413777-17be3c48-2eee-4edf-90e7-58426861a431.png)

## Landscape Sizes

The [Unreal documentation](https://docs.unrealengine.com/4.27/en-US/BuildingWorlds/Landscape/TechnicalGuide/) gives suggestions for landscape sizes. It performs an automatic division of the data into sections and components and certain image dimensions maximize the are while minimizing the Landscape components. The default expectation is a resolution of 1 meter per pixel and a maximum size of 8129x8129.  Larger landscapes can be created using _[[World Composition]]_.  If you use one of the recommended dimensions for the height maps then it will automatically know the correct number of sections and components.   

### Z Scale

When importing the 16 bit PNG height map you need to do the following:

* _range(cm) = maxHeight(cm) - minHeight(cm)_
* _ZScale = range(cm) * 0.001953125_

My elevation data had a range of 6817 cm so it requires a _Z_ scale value of 13.31445. For 1 meter data you only need to alter the _Z_ scale value. Other with you would alter the _X_ and _Y_ scale values to match the resolution in cm.  For example half meter resolution data would have _X_ and _Y_ scale values of 50.    

![ImportHeightMap](https://user-images.githubusercontent.com/10659547/160473266-42218b6b-9683-4f1c-98f9-1fda248494ea.png)

