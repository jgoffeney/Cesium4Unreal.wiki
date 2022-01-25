[[Back|Unreal Topics]]

## Ryan Laley Videos

* [[Part I|Ryan Laley Minimap Part I]]


## Part I

## Reference 

* [Minimap (Advanced) Part 1, Ryan Laley](https://www.youtube.com/watch?v=Z6qzaT4ZOh0)

## Description

The goal is to use a texture and update it based on the player's position.   

### Camera Capture

This tutorial uses an in-game screen capture to take a picture of the level as the base for the minimap.  I am not doing this but it could be useful in the future.

* Add a _Screen Capture 2D_ object to the scene. 
  * Edit it to be at the X/Y origin and point downwards.
  * Also under _Projection->Projection Type_ set it to _Orthographic_.
* Add a _Render Target_ object from _Materials and Textures_.
* In the _Screen Capture 2D_ details under _Screen Capture->Texture Target_ drag the _Render Target_ to it.
  * Under _Projection->Ortho Width_ adjust the value under the value until the _Screen Capture->Texture Target_ thumbnail displays the entire level. 
* Go to your _Render Target_ object in the Content browser and right click to select _Asset Actions->Export_ which will bring up a file browser to save the image.
* In a Third Party application edit the image to how you want the map to appear. 



### Creating Minimap Material

* First take the base image and convert it into a material. 
  * Right click on image and select _Create Material_.
* Open up the material in the Material editor.
  * Under details set _Material->Material Domain_ to _User Interface_. This breaks the graph so just connect the _RGB_ pin to _Final Color_.
* Go back to the main window and add a _Material Parameter Collection_.
  * Select _Add/Import->Materials & Textures/Material Parameter Collection_.  This is a collection of parameters that can be used across a game.
  * Open the _Material Parameter Collection_ and create the following parameters.
    * Scalar Parameters
      * X, default 0
      * Y, default 0
      * Zoom, default 0.5
      * Dimensions, default 0
* Return to the material editor
  * Add a node as _Parameters->CollectionParameter_
  * Under the node details _General->Collection_ select the name of the _Material Parameter Collection_ (Minimap_Parameters).
  * Under  _General->Parameter Name_ select _Zoom_ (the label of the _Collection_ node will display _Zoom_).
    * In the graph add a _Texture Coordinate_ node.
    * Add a _Multiply_ node and connect the outputs of the _Texture Coordinate_ and the _Collection_ node to A and B.  This scales the uv coordinates from a range of 0 to 1 to 0 to 0.5.   
    * Add another node to the output of the _Zoom_ collection as a _Divide_ which by default divides by 2.
    * Then from the _Divide_ node add a _Subtract_ but plug the output into B.  Under details set _Const A_ to 0.5.
  * Add _CollectionParameter_ nodes for the minimap _X_, _Y_ and _Dimensions_ parameter.  The purpose of this is to convert player coordinates to texture and position the texture so the minimap is centered on wherever the player is.
    * For the _X_ and _Y_ nodes create _Divide_ nodes connected to input A and then connect the _Dimensions_ output as _B_ for each.
    * From the _Subtract_ node create two _Add_ nodes to connect the outputs of the _Divide_ nodes. 
    * Create a vector by adding an _Append Vector_ node with the graph path from _Y_ connected to the A input and _X_ to the B input.  This is the new UV coordinate.  
 * From the _Multiply_ node create an _Add_ node and add the _Append Vector_ node output.  
   * Then create a _Clamp_ node to ensure the UV values are between 0 and 1. 

![MinmapUV](https://user-images.githubusercontent.com/10659547/150398642-d09f3f75-7723-4de7-8c85-77984c7bb8a4.png)

### Creating Minimap Widget

* Go back to the main window, select the minimap material and right click to select _Create Material Instance_.  
* Go back to the main window and create a _User Interface->Widget Blueprint_.
  * Delete the _Canvas_ component since this will be a subwidget.
  * Add an _Image_ component.
    * Under _Appearance->Brush->Image_ select the minimap material instance. 
  * Open the editor and graph for the widget 
    * Delete the default events.
    * Add the following variables all set to _Instance Editable_ and _Expose on Spawn_:
      * Dimension, type float
      * Zoom, type float, default 0.5
      * Image, type Texture
    * Add an _Event Construct_ node to the graph.  
      * Create a _Set Scalar Parameter Value_ node for Dimensions
        * Set _Collection_ to the minimap parameter collection
        * Set _Parameter Name_ to Dimensions
        * Drag in _Dimensions_ variable and connect to _Parameter Value_
      * From the node output create another _Set Scalar Parameter Value_ node for Zoom and repeat the setting for Zoom.   
    * Add an _Event Tick_ node to the graph
      * Create and connect _Set Scalar Parameter Value_ nodes as above for X, Y and Zoom.  

### Update HUD

### Updates For Cesium

As a source I am using a copy of the [Blue Marble](https://www.h-schmidt.net/map/download/world_shaded_43k.jpg) dataset to which added black bands to the top and bottom to make it square.   As the geospatial location is updated the world image is moved to keep the "player" location at the center of the minimap.

![MinimapExample](https://user-images.githubusercontent.com/10659547/150992866-fbe0d5c2-428e-4431-9c3f-24e94bccf512.png)

Rather than player coordinates the map needs to update from geospatial coordinates.  The lon / lat divided by 360.0 and 180.0 puts them into UV space.

The general idea is the TexCoord[0] node is generating UV coordinates with values 0 to 1 mapping to the region of the source texture to read. Since my widget and the region of interest on my image have an aspect ratio of 2:1 then I need my V coordinates to have a range size of 0.5 to read the section I need.  The image below shows the UV coordinates to compute for different latitude values.  I flipped the V coordinates below to match the upper left image source origin.              

![MinimapDesc](https://user-images.githubusercontent.com/10659547/151006916-6890ea9c-8c62-44b7-801c-3dce4b7cc54a.png)

The general formulas for transforming the coordinates are as follows where _aspect_ = 2:

_U<sub>T</sub> = U<sub>0</sub> + ((Longitude + 180)/360) + 0.5_

_V<sub>T</sub> = (V<sub>0</sub> / aspect) + ((-Latitude + 180)/360) - (0.5 / aspect)_

The general transformation involves scaling the original coordinates and then translating them.  The formulas are similar but for latitude the geospatial input is flipped and scaled by the aspect ratio.  

![MinimapMaterial](https://user-images.githubusercontent.com/10659547/150990631-ab808e41-5aff-4da7-99f1-7695969307b0.png)

### Accessing the Minimap Image

The section below allows the minimap image to be changed outside of the widget.   

* Open the Minimap Widget and we are going to replace the _Image_ component. 
* Go back to the Minimap Material event graph:
  * Delete the _Texture Sample_ node and replace it with a _TextureSampleParameter2D_ and give it a name like MapMaterial.
  * Open the Material Instance we created earlier and now under _Parameter Groups->Global Texture Parameter Values_ the _TextureSampleParameter2D_ is accessible. 
* Go to the Minimap Widget event graph 
  * In the _Event Construct_ graph, drag in your _Image Widget_ variable and create a _GetDynamicMaterial_ node (hook it to the previous exec pin).
  * From the Return Value pin create a node by dragging and selecting _Promote To Variable_.  This creates a new _Set_ node and you can give the variable a name like _Map Instance_.
  * From the return pin create a _SetTextureParameterValue_ node. 
    * For the Parameter Name set the name supplied to the _TextureSampleParameter2D_ above.
    * For the Value drag in the _Image_ texture variable and connect it. 
 
The following graph is from the Minimap Widget from my project.  The _Event Construct_ path sets the initial value of the parameter _Zoom_ and then sets the _Map_ material texture parameter is set to the _Image_ value.     The _Event Tick_ path gets the current Longitude, Latitude and Zoom values.   

![MinimapGraph](https://user-images.githubusercontent.com/10659547/151056236-15450fbb-6481-4bc4-b882-8495d1ed368e.png)  

### Circular Mask

The next section describes how to make a circular minimap with a colored border.

  
