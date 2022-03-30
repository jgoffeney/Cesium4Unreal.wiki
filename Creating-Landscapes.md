[[Back|Unreal Topics]]

## World Partition

**NOTE:** for the current instructions I recommend first creating the landscape with a height map file and then enabling world partition.  There is a different expectation for the format when adding a landscape to a level with world partition already enabled.   

To enable World Partition (as of UE5 Preview 2) for a current map:

* Go to _Tools->Convert Level_ 
* Browse to select the current map file and press _Open_
* When you press _Ok_ a command window will launch to run the conversion application. 

![ConvertSettings](https://user-images.githubusercontent.com/10659547/160843680-acfe95dc-a7cd-4daf-8092-b425d5f3c960.png)



## Creating a Landscape

Within Unreal change the mode to _Landscape_ mode.

![SelectLandscape](https://user-images.githubusercontent.com/10659547/160483452-1f520891-0a9c-49c0-b27c-05c83ddd47ef.png)

### Importing Terrain

To generate a landscape based a [[height map|Height Maps]].

* Select the _Import From File_ tab.
* Under _Heightmap File_ use the browser button to find the source height map PNG file. 
  * For a supported resolution it will automatically fill other fields with related values.
* Set Scale
  * The default for Unreal is 100 cm resolution. 
  * For scale _X_ and _Y_ set it to the actual resolution in centimeters.  For this example I used 1/2 meter data so they are set to 50.
  * For _Z_ scale you have to use the following formula for the correct value.  It transforms the PNG values for the elevation to Unreal scape.
    * _range(cm) = maxHeight(cm) - minHeight(cm)_
    * _ZScale = range(cm) * 0.001953125_
* Press _Import_ and return to _Select Mode_.

![ImportLandscape](https://user-images.githubusercontent.com/10659547/160484956-8768209c-5bf5-4454-8611-18effa406d4a.png)

## Landscape Materials

### References

* [Landscape Slope Blending Material - Building Worlds In Unreal - Episode 17](https://www.youtube.com/watch?v=scjxKW_imEo)
* [Advanced Landscape Auto Material - Building Worlds In Unreal - Episode 18](https://www.youtube.com/watch?v=TJa-v5yDybI)

### Resize Sections

Larger section sizes increase the density of the terrain near the camera and is done by:

* Select _Landscape Mode_ with an existing landscape.
* Select the _Manage_ tab
* Select the _Resize_ button 
* Under _Change Component Size->Section Size_ select the option _255x255 Quads_.

### Mask On Slope

The inputs _VertexNormalWS_ and _PixelNormalWS_ finds the corresponding normals for a given position.  By masking on the _B_ channel you get the upward _Z_ component.  Flat areas will have larger values than upward slopes.  One of its uses is to blend between different textures so something like a mountain path will be mainly dirt while the hill is rocky.  

### Mask On Height

* Get an input _Absolute World Position_ which provides the world coordinate of the pixel currently being processed.
  * Under _UMaterial Expression World Position->Shader Offsets_ select _Absolute World Position (Excluding Material Shader Offsets)_
    * Prevents the position from being altered by any shader operations. 
* Get a _Component Mask_ node and select the _B_ channel to get the _Z_ coordinate. 
* Add a _SmoothStep_ node which transforms an input value from 0 to 1.0 based on a supplied range.  
  * Connect the _Z_ coordinate and the Unreal height range and you get a value useful for an interpolation alpha.  

