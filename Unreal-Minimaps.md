[[Back|Unreal Topics]]

## Reference 

* [Minimap (Advanced), Ryan Laley](https://www.youtube.com/watch?v=Z6qzaT4ZOh0)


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

* I am using a copy of the [Blue Marble](https://www.h-schmidt.net/map/download/world_shaded_43k.jpg) dataset.
