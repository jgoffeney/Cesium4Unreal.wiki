[[Back|OpenGL]]

The ping pong method is used in OpenGL for post processing to take a rendered output and the further applying an effect by using one texture as an input and a second texture as a rendering target.  To perform multiple rendering passes the role of the textures are flipped with the original input now the target texture.        

## Resources

* [LearnOpenGL.com: Advanced: Lighting Bloom Article](https://learnopengl.com/Advanced-Lighting/Bloom)
* [LearnOpenGL.com: Advanced: Lighting Bloom Code](https://learnopengl.com/code_viewer_gh.php?code=src/5.advanced_lighting/7.bloom/bloom.cpp)

## Method

* Set up  a pair of [framebuffers and textures](https://github.com/jgoffeney/Cesium4Unreal/wiki/Framebuffers#setup-framebuffer).
* Declare a variable to toggle between the value of 0 and 1 for each loop.  The _current value_ is the source and _current value mod 2_ is the target.  
* Within the loop:
  * Bind the target framebuffer (_glBindFramebuffer_).
  * Bind the source texture (_glBindTexture_).
  * Render the scene
  * Toggle the source/target index. 
* For multiple source textures see [this](https://github.com/jgoffeney/Cesium4Unreal/wiki/Textures#pass-multiple-textures-as-shader-inputs).

