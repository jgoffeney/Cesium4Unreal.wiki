[[Back|OpenGL]]

## General 

* [OpenGL Textures](https://open.gl/textures)

### Creating and Using Textures

Resources in OpenGL are created by generating an object and then bound to make them the currently active resource of a type.  

_glGenTextures(GLsizei n, GLuint * textureIds)_

Generates new texture objects

* Parameters
  * _n_: the number of texture object to generate
  * _textureIds_: returns the ids for each generated texture object

_glBindTexture(GLenum target, GLuint textureId)_

Makes the texture active for applying operations and specifies the kind of texture it is.

* Parameters 
  * _target_: the type of texture to set it to (ex. GL_TEXTURE_1D, GL_TEXTURE_2D, GL_TEXTURE_3D, ...)
  * _textureId_: the id of the texture object to bind 

```c++
// Allocates a texture resource object and returns an id (pass an array for multiple textures)
GLuint texId;
glGenTextures(1, &texId);

// Bind the texture to apply operations to it 
glBindTexture(GL_TEXTURE_2D, texId);
```

Coordinates within a texture range in values from 0.0 to 1.0 where the origin is the bottom-left corner.  The two dimensional coordinate pair are referred to as UV coordinates. This allows something like a shader or texture mapping to not have to be aware of the dimensions or resolution of a source image to use it. 

### Texture Parameters

The function _glTexParameter_ (or _glTextureParameter_) is used to set properties of the texture. There are vector forms of the function to set multiple values.

_glTexParameter{f i}(GLenum target, GLenum paramName, {GLfloat GLint} paramValue)_

* Parameters
  * _target_: the current texture's target type
  * _paramName_: the enum for the texture parameter
  * _paramValue_: the value for the texture parameter  

#### Wrapping

Wrapping indicates how a texture will be treated at and past its edges as UV coordinates can be outside of the range of 0.0 and 1.0. For example it is common to use values greater than 1.0 to tile a texture on an surface.    

The parameters indicate which dimensions wrapping to use.  Note that it uses S and T indicate dimensions rather than U and V because the former is the notation for the normalized surface coordinates (the thing having a texture applied to it) and the latter are the normalized coordinates for the texture image.

* _paramName_
  * _GL_TEXTURE_WRAP_S_: set the value for texture wrapping in the surface _S_ dimension 
  * _GL_TEXTURE_WRAP_T_: set the value for texture wrapping in the surface _T_ dimension 
* _paramValue_
  * _GL_REPEAT_ : 
  * _GL_MIRRORED_WRAP_: 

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