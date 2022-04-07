[[Back|Unreal Topics]]

## World Partition

**NOTE 1:** for the current instructions I recommend first creating the landscape with a height map file and then enabling world partition.  There is a different expectation for the format when adding a landscape to a level with world partition already enabled.   

**NOTE 2:** set the material for your landscape prior to converting the map.  This will automatically apply the material to each partition.  The material does not have to be completed but otherwise you will have to apply the material to each partition yourself.  

To enable World Partition (as of UE5 Preview 2) for a current map:

* Go to _Tools->Convert Level_ 
* Browse to select the current map file and press _Open_
* When you press _Ok_ a command window will launch to run the conversion application. 

![ConvertSettings](https://user-images.githubusercontent.com/10659547/160843680-acfe95dc-a7cd-4daf-8092-b425d5f3c960.png)

### Issues

* When starting the level I get the message "Landscape Physical Material Needs to be Rebuilt".
  * Problem: no idea what issue this causes.
  * Solution: In the world partition window select and then load all the cells and then run _Build->BuildAllLevels_.  
* After running _Build->BuildAllLevels_ I get the message "Static Lights are not supported" 
   * Problem: Lumen is enabled by default and it does not support static lights.  
   * Solution: this appears to be a bug as of Preview 2.  Don't use static lights.  

## Creating a Landscape

Within Unreal change the mode to _Landscape_ mode.

![SelectLandscape](https://user-images.githubusercontent.com/10659547/160483452-1f520891-0a9c-49c0-b27c-05c83ddd47ef.png)

### Importing Terrain

To generate a landscape based on a [[height map|Height Maps]].

* Select the _Import From File_ tab.
* Under _Heightmap File_ use the browser button to find the source height map PNG file. 
  * For a supported resolution it will automatically fill other fields with related values.
* Set Scale
  * The default for Unreal is 100 cm resolution. 
  * For scale _X_ and _Y_ set it to the actual resolution in centimeters.  For this example I used 1/2 meter data so they are set to 50.
  * For _Z_ scale you have to use the following formula for the correct value.  It transforms the PNG values for the elevation to Unreal space.
    * When you create the heightmap it is scaling and storing the elevation values in 9 bits (or 512 values) so you have to convert them back by computing the elevation range and dividing by 512 to get the correct elevation scaling for the landscape.    
    * _range(cm) = maxHeight(cm) - minHeight(cm)_
    * _ZScale = range(cm) / 512.0_
* Press _Import_ and return to _Select Mode_.

![ImportLandscape](https://user-images.githubusercontent.com/10659547/160484956-8768209c-5bf5-4454-8611-18effa406d4a.png)

### Multiple Heightmaps

Unreal supports automatic mosaicing of heightmap tiles with a single landscape or individual tiles in multiple landscapes or a mix of both. 

#### Landscape Mosaics

* When converting elevation data to heightmaps use the overall minimum and maximum elevation values to scale the data when creating heightmap PNG files. 
* End the files with _xM_yN.png_ where _M_ and _N_ are the tile indices starting at the upper left of the region
* Place the PNG files within their own directory.  When Unreal finds multiple PNG files in a single directory it will attempt to load them together in a single landscape (which probably has the same resolution limitation).  If the files do not have the _xM_yN.png_ naming convention then it will cause an error.  

#### Multiple Landscape

You can add multiple landscapes to a level.  You will need to have each heightmap (or set of heightmaps to mosaic) within its own directory.  If your material requires specific parameters for the landscape then you will need to create a material instance before creating the landscape.  

When a new landscape is created it will be placed in the center of the scene and you will need to move it. I found the X and Y coordinated are flipped from what I expected based on the source image dimensions.    

## Landscape Materials

### References

* [Landscape Slope Blending Material - Building Worlds In Unreal - Episode 17](https://www.youtube.com/watch?v=scjxKW_imEo)
* [Advanced Landscape Auto Material - Building Worlds In Unreal - Episode 18](https://www.youtube.com/watch?v=TJa-v5yDybI)

### Material Sources

When you load your height map it will display the actual dimensions of the final landscape near the bottom of its details.  If you use the same dimensions as your height map for source images (such as satellite or classification images) then it you will have not have enough to cover the entire surface. Use the correct value provided by Unreal.   

![LandscapeResolution](https://user-images.githubusercontent.com/10659547/160857204-2c1cdad6-d2f0-4fa4-864b-f3aa3ab7df34.png)

### Texture Formats

Unreal textures derived from images can be RGB or greyscale. The data is automatically scales from 0 to 1.0 based on a max size byte value of 255.  If you need the original values when scale it back up.

**NOTE:** if you are working with single band geotiffs and they are paletted then the values will be read based on the mapped colors and not the original greyscale values.  The following code will open the geotiff and remove the color table.

```python 
ds = gdal.Open(sourceFilePath, gdal.GA_Update)
ct = gdal.ColorTable()
ds.GetRasterBand(1).SetRasterColorTable(ct)
ct = None
ds = None
```     

#### LandscapeCoords

In your material when you use _LandscapeCoords_ its _Mapping Scale_ is set to the resolution of the heightmap by default.  Set it to actual landscape resolution to sample textures over the entire landscape.  For example the default for my landscape was 4033 which caused the textures to stop before completing the entire landscape.  Setting it to 4081 corrected the issue.

![LandscapeCoords](https://user-images.githubusercontent.com/10659547/160884996-3fbc2a20-cb40-4578-bb13-2c4a09c01688.png)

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

### Procedural Vegetation

To automatically apply vegetation to a landscape first add a _LandscapeGrassOutput_ node to your material. Contrary to its name it is not specifically for grass.  Instead it can apply other vegetation types (and even just other meshes).    

#### Adding Vegetation Types

Only a single _LandscapeGrassOutput_ node can be added to a material but it can support multiple vegetation types.  In the node's Details _Grass Types_ is an array and you can add extra entries at adding elements to the array.   

![GrassTypes](https://user-images.githubusercontent.com/10659547/160895061-80fc123e-7170-4091-a0ed-b5dc1242bb2a.png)

The _Grass Type_ for each element requires a _Landscape Grass Type_ which is created by creating a new component as _Foilage->Landscape Grass Type_.   Create a folder such as _Vegetation_ and create a  _Landscape Grass Type_ component for each type.  Opening the component shows that _Grass Varieties_ is an array type so you can add an element for each plant you want to add to the mix.  This allows you to create a heterogenous mix of plants nearby but also by playing with the culling distances you can set up lower resolution meshes for plants farther from the camera.  

Some important parameters:

* _Grass Mesh:_ the mesh model
* _Grass Density:_  the density of spawned plants.  Lower to improve performance.
* _Start Cull Distance:_ the distance in centimeters to start culling vegetation 
* _End Cull Distance:_ the distance in centimeters to end culling
* _Scale:_  a cheap way to improve performance is to lower density while scaling up the plants. 

![LandscapeGrassType](https://user-images.githubusercontent.com/10659547/160898147-448497dd-9e52-47bd-8b3c-4eb6987c813d.png)

## Landscape Layers

Landscape layers provide a way to pass inputs to a landscape material from the landscape object.  Internally you can use the layer inputs as weights for blending layers based on precomputation.  For instance you can compute the slope within a shader or you can just generate a slope texture outside of Unreal and pass it in.   

A couple caveats:

* The _LandscapeLayerSample_ needs to be included in the material prior to creating the landscape. 
* The inputs have to be in the heightmap format like PNG or RAW. I have TIFF inputs so that would be an extra conversion step.      
 
### References

* [Part 2: Biomes - Procedurally Generate Masks from Real Terrain Data using LIDAR and Houdini](https://www.youtube.com/watch?v=vvi9P6SNiFM)

### Creating

Within a material you can add a _LandscapeLayerSample_ node which will output a value from 0 to 1.0 for the current pixel location.  Each node will appear in your landscape under the _Paint_ tab.  Beside each layer entry is a _+_ symbol to add a _Weight-Blended Layer_ or _Non Weight-Blended Layer_ which will be created as components.  Once a component is added for each layer you can right click on the layer and select _Import from file_ to import the texture of interest for the layer. 

The example usage of the layers is to use different textures that were created in Houdini such as water flow and curvature as alpha channels for blending materials. 

## Optimizing and Runtime Virtual Textures

### References

* [Landscape Optimization Using Runtime Virtual Textures - Building Worlds In Unreal - Episode 22](https://www.youtube.com/watch?v=SxQ1oOaaoT8)

### Optimizing

To see your bottlenecks from the viewport menu enable _Show FPS_ and then from the command line (press '~' to open) enter _stat unit_ to display an expanded FPS display in the viewport.   

For an even more detailed analysis from the viewport menu go to _Stat_ and then pick a category such as GPU.  For my project the main GPU bottleneck is _Shadow Depths_.  

![FPSStats](https://user-images.githubusercontent.com/10659547/161588532-7e7d4711-7413-41a0-b8f0-ff15bfb85583.png)

To visualize what is expensive to the viewport _Lit_ menu and select _Optimization Viewmodes->Shader Complexity_.  The scale at the bottom goes from good green to bad white.  In my scene everything appears good but the ground itself is taking more time than the vegetation models. 

![ShaderComplexity](https://user-images.githubusercontent.com/10659547/161590040-8c25d486-9574-4ca3-ae6d-51cb43f7dd80.png)

### Runtime Virtual Textures

**Note:** Runtime virtual textures do not support updating based on distance such as when using a _PixelDepth_ input to vary textures at a distance.  For this reason I disabled it in my project as I wanted to use materials close to the player and satellite imagery in the distance.  

A runtime virtual texture is used to take a material graph and rather than recomputing values at runtime every frame for every pixel, instead the values are rendered to the virtual texture and are only updated as needed.  This is a tradeoff of computation vs. GPU memory.  

* Under _Project Settings->Engine->Rendering_ go to _Virtual Textures_ and check _Enable Virtual Texture Support_.  
* Restart Unreal. It will take time (up to hours) for the shaders to recompile. 
* Go to your landscape and under _Details_ find _Virtual Texture_.  
  * For the array parameter _Draw in Virtual Texture_ add an element.
  * For the new element in the drop down menu select _Create New Asset->Runtime Virtual Texture_.
* A new actor in the scene as type _Runtime Virtual Texture Volume_ under _Volumes_.  The placement does not matter.
  * Under its _Details_ go to _Transform from Bounds_ and set _Bounds Align Actor_ to the scene landscape component.
    * In UE4 there are buttons to _Copy Rotation_ and _Copy Bounds_ which are missing in UE5.  Instead press the _Set Bounds_ button.
  * Under _Virtual Texture->Virtual Texture_ set the _Runtime Virtual Texture_ you previously created. 
* From the landscape open its _Material Instance_ and then open the instance parent (or just open the parent directly). 
  * Within the material rather than sending the final results to the material node they will be sent to a _Runtime Virtual Texture Output_ node.
  * Add a _Runtime Virtual Texture Output_ node.  
    * Connect the outputs for _BaseColor_, _Specular_, _Roughness_ and _Normal_.  
    * For the _WorldHeight_ output add a _WorldPosition_ node followed by a _ComponentMask_ node set to mask the _B_ channel (which is the height _Z_).
    * **Note**: _Ambient Occlusion_ and _Pixel Depth Offset_ are not available as inputs to the node.  They are not currently supported.
  * Add a _Runtime Virtual Texture Sample_ node and connect its outputs (_BaseColor_, _Specular_, _Roughness_ and _Normal_) to the material output nodes inputs. This reads from the virtual texture and the material works are normal. 
    * Under _Details_ _Virtual Texture->Virtual Texture_ set the virtual texture you created.

![VirtualTexture](https://user-images.githubusercontent.com/10659547/161614104-8e13deff-57b2-4e0b-9dec-db87342978de.png)