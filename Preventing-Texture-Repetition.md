[[Back|Unreal Topics]]

This section describes how to keep textures used over large areas from appearing to repeat over and over.

## How to HIDE Texture REPETITION in Unreal Engine - UE4 Tutorial

* [Unreal Sensei](https://www.youtube.com/watch?v=yCRzOdo4b68)

### Steps

#### Use Good Textures. 
 
* A good texture does not have clear edges or unique internal features (like a rock on grass).
* The recommendation is to use textures from Quixel Megascans.

#### Add Macro Variation

This adds shading variations over the region of interest by creating a pseudo random combination of noise textures and scaling the intensity of the color.


* Open the Gold material from the Unreal starter material.
* Copy the section labelled as _Macro Texture Variation_ with the nodes connected through to _Reduce Macro Contrast_ into your material. 
  * The graph contains three different "noise" textures at low, medium and high frequency which are sampled irregularly, combined and then used as the interpolation parameter to Lerp a vector filled with 0.5.   
  * Take your prior input to the material _Base Color_ and instead multiply it with the _Lerp_ output and then connect.

![GoldMacro](https://user-images.githubusercontent.com/10659547/159933899-b1983109-e41d-4ae6-8fad-c0315ea4062d.png)

Before Macro Variation| After Macro Variation
:----:|:----:
![TextureMacroBefore](https://user-images.githubusercontent.com/10659547/159938804-13d586da-bcef-4a44-848e-f4e20d45e591.png)|![TextureMacroAfter](https://user-images.githubusercontent.com/10659547/159938815-9e2e54c1-4962-4bbb-9a61-59ca125f2073.png)

#### Use Distance Blend

This approach samples each texture for high and low tiling and then interpolates between the two based on the distance and direction of the camera.  The result is close the player has the expected high resolution of the texture and then blends with the lower resolution the farther out.  This disrupts the edges resulting from basic tiling.


* Distance Blend
  * Create a _Distance Blend_ node.
  * Parameters 
    * _Blend Range Result_: the range (starting at _Start Offset_) to perform the blending between the high and low tiled textures  
    * _Start Offset_: the distance from the camera to start blending
  * The output value is used as alpha value for linear interpolation between the textures.

![DistanceBlend](https://user-images.githubusercontent.com/10659547/159984055-0feb3932-a7d0-47fa-babb-b315b9815ab4.png)

* Texture Coords
  * Add a _Tex Coords_ node if it does not exist. 
  * Create two _Multiply_ nodes to scale the texture coordinates.
  * I used values of 100 which is appropriate for my example as the high tiling value and 30 for the low tiling.  It seems like a pretty good ratio.    
 
![TexCoords](https://user-images.githubusercontent.com/10659547/159984392-304297a2-0865-4fd2-b45a-4ee7252b3006.png)

* Texture Interpolation
  * Add two copies of the texture with one using the high and low tiling texture coordinates as _UVs_ inputs for each.
  * Add a _Linear Interpolation_ node. as _A_ and _B_ inputs using the outputs of the high and low tiling _Texture Sample_ nodes, respectively.
    * _A_: the high tiled _Texture Sample_ node output
    * _B_: the low tiled _Texture Sample_ node output
    * _Alpha_: the _Distance Blend_ node output.
  * The output is the new texture output.

![TexInterpolation](https://user-images.githubusercontent.com/10659547/159988529-470a0564-25df-4cf4-a0a7-723a8d030014.png)

#### Vary Materials

Rather than use a single material for a ground type use a couple such as one for grass and one for dirt.  Then use a noise texture to blend them in a semi-random manner.  

* Select two similar materials and add as _Texture Samples_.
  * Connect the _Tex Coord_ to the UVs parameter for each.
* From the _Starter Content_ add the texture _T_Perlin_Noise_M_.
  * Add a _Multiply_ node to scale the _Tex Coord_ for the noise UV inputs to offset the noise application. I used a value of 0.8.
* Add a _Linear Interpolation_ node.
  * Connect the materials' _Texture Samples_ RGB outputs to the _A_ and _B_ inputs.
  * Connect the noise _Texture Sample_ RGB output to the _Alpha_ output.
  * The output of the _Linear Interpolation_ node is the blended value.  
* Notes
  * I added _Multiply_ nodes prior to the _UVs_ inputs for the second texture to use a slightly different tiling and further remove edges.  I used a value of 1.1. 

This example expands on the above concepts by doubling the textures to allow for distance blending. 

![VaryMaterials](https://user-images.githubusercontent.com/10659547/160136186-9e0dacc4-4dcc-4e65-85cd-290bc69203b6.png)

### Final 

The result of applying all the techniques does a good job of removing the appearance of tiling. 

![FinalTexture](https://user-images.githubusercontent.com/10659547/160142243-8f7ad2e2-0630-4a14-821e-c05ae9e7d242.png)