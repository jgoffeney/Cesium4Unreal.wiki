[[Back|OpenGL]]

## Pass Multiple Textures as Shader Inputs

* [Reference](https://community.khronos.org/t/how-to-bind-the-shaders-with-two-or-more-textures-opengl-es/76881/2)

```cpp
// Get the shader program's texture variable location  
GLint location1  = glGetUniformLocation(programId, "u_Texture1");
GLint location2  = glGetUniformLocation(programId, "u_Texture2");

// Set the shader variances as the texture id
glProgramUniform1i(programId, location1, textureId1);
glProgramUniform1i(programId, location2, textureId2);

// Activate and bind each texture prior to rendering
glActiveTexture(GL_TEXTURE0 + textureunit1);
glBindTexture(GL_TEXTURE_2D, mTexture1);
glActiveTexture(GL_TEXTURE0 + textureunit2);
glBindTexture(GL_TEXTURE_2D, mTexture2);
```