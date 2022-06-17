[[Back|OpenGL]]

The ping pong method is used in OpenGL for post processing to take a rendered output and the further applying an effect by using one texture as an input and a second texture as a rendering target.  To perform multiple rendering passes the role of the textures are flipped with the original input now the target texture.        

## Resources

* [LearnOpenGL.com: Advanced: Lighting Bloom Article](https://learnopengl.com/Advanced-Lighting/Bloom)
* [LearnOpenGL.com: Advanced: Lighting Bloom Code](https://learnopengl.com/code_viewer_gh.php?code=src/5.advanced_lighting/7.bloom/bloom.cpp)

## Method

Two textures will have to be created and then either each bound to its own framebuffer object or both to a single framebuffer using different attachments like _GL_COLOR_ATTACHMENT0_ and _GL_COLOR_ATTACHMENT1_.  


