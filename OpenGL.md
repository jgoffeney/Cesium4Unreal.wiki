[[Back|Home]]

## API

### Data Types

#### GLenum


#### GLsizei

A platform independent 32 bit unsigned integer for sizes.

#### GLuint

A platform independent 32 bit unsigned integer.

### Functions

#### glBindTexture

* Definition
  * void glBindTexture(GLenum target, GLuint texture)
* Binds the name _texture_ to the OpenGL texture type _target_. Subsequent OpenGL texture calls affect the bound the texture until a different texture is bound. 
* The texture binding remains until _glBindTexture_ is used again for the same _texture_ name or [_glDeleteTextures_](#glDeleteTexture).

```cpp
GLuint texId;
glGenTextures(1, &texid);
glBindTexture(GL_TEXTURE_2D, texId);
```

#### glCreateShader

* Definition
  *  GLuint glCreateShader(GLenum shaderType);
* Creates a shader object of the specified type and returns a value greater then 0 to reference it. 
* The parameter _shaderType_ takes a value of GL_COMPUTE_SHADER, GL_VERTEX_SHADER, GL_TESS_CONTROL_SHADER, GL_TESS_EVALUATION_SHADER, GL_GEOMETRY_SHADER or GL_FRAGMENT_SHADER.

#### glDeleteTextures

* Definition
  * void glDeleteTextures(GLsizei n, GLuint * textures)
* Deletes _n_ texture names within the texture array _textures_.

```cpp
GLuint texId;
glGenTextures(1, &texid);
glDeleteTextures(1, &texId);
```

#### glGenTextures

* Definition
  * void glGenTextures(GLsizei n, GLuint * textures)
* Generates _n_ texture names and stores them in _textures_ array.  
* Texture "names" are just integer values that may or may not be contiguous.    

```cpp
GLuint texId;
glGenTextures(1, &texid);
``` 

#### glGetAttribLocation

A form of shader reflection to get an index for a given attribute within a shader program. 

* Definition
  * GLint glGetAttribLocation(GLuint program, const GLchar * name)
    * _program_ : the id of the shader program of interest
    * _name_: the name of the attribute of interest within the shader program
    * returns the index of the attribute location    
 

#### glPixelStorei

* Definition
  * void glPixelStorei(GLenum storageMode, GLint alignmentSize)
* Sets the pixel storage mode that affects [_glReadPixels_](#glReadPixels)
* _storageMode_ can be packed or unpacked using _GL_PACK_ALIGNMENT_ or _GL_UNPACK_ALIGNMENT_
* _alignment_ can be 1 (byte), 2 (even bytes), 4 (word) or 8 (double)

```cpp
glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
```

#### glReadPixels

* Definition
  * void glReadPixels(GLint x, GLint y, GLsizei width, GLsizei height, GLenum format, GLenum type, viod * data)
* Reads a block of pixels from a buffer
* The parameters _x_ and _y_ define the origin offsets to start reading the pixel block while _width_ and _height_ are the dimensions of the block in pixels.
* The _format_ defines the format of the pixels (GL_STENCIL_INDEX, GL_DEPTH_COMPONENT, GL_DEPTH_STENCIL, GL_RED, GL_GREEN, GL_BLUE, GL_RGB, GL_BGR, GL_RGBA, and GL_BGRA).
* The _type_ defines the data type of the pixel data (GL_UNSIGNED_BYTE, GL_BYTE, GL_UNSIGNED_SHORT, GL_SHORT, GL_UNSIGNED_INT, GL_INT, GL_HALF_FLOAT, GL_FLOAT, GL_UNSIGNED_BYTE_3_3_2, GL_UNSIGNED_BYTE_2_3_3_REV, GL_UNSIGNED_SHORT_5_6_5, GL_UNSIGNED_SHORT_5_6_5_REV, GL_UNSIGNED_SHORT_4_4_4_4, GL_UNSIGNED_SHORT_4_4_4_4_REV, GL_UNSIGNED_SHORT_5_5_5_1, GL_UNSIGNED_SHORT_1_5_5_5_REV, GL_UNSIGNED_INT_8_8_8_8, GL_UNSIGNED_INT_8_8_8_8_REV, GL_UNSIGNED_INT_10_10_10_2, GL_UNSIGNED_INT_2_10_10_10_REV, GL_UNSIGNED_INT_24_8, GL_UNSIGNED_INT_10F_11F_11F_REV, GL_UNSIGNED_INT_5_9_9_9_REV, or GL_FLOAT_32_UNSIGNED_INT_24_8_REV).
* The _data_ is the array to write the output pixel data. 

```cpp
glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
```
#### glShaderSource

* Definition
  * void glShaderSource(GLuint shader, GLsizei count, const GLchar **string, const GLint *length);
  * Parameters
    * shader: the shader reference value
    * count: the number of elements in the _string_ and _length_ arrays
    * string: 

#### glTexImage2D

* Definition
  * void glTexImage2D(	GLenum target, GLint level, GLint internalformat, GLsizei width, GLsizei height, GLint border, GLenum format, GLenum type, const void * data)
* Allows the currently bound texture of an image array to be read by shaders.

#### glTexParameterf
