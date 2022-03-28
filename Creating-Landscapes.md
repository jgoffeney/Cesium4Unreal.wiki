[[Back|Unreal Topics]]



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

### Resize Sections

Larger section sizes increase the density of the terrain near the camera and is done by:

* Select _Landscape Mode_ with an existing landscape.
* Select the _Manage_ tab
* Select the _Resize_ button 
* Under _Change Component Size->Section Size_ select the option _255x255 Quads_.
