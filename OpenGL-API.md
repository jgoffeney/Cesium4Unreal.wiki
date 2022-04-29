[[Back|OpenGL]]

## Data Types

### GLenum

### GLsizei

A platform independent 32 bit unsigned integer for sizes.

### GLuint

A platform independent 32 bit unsigned integer.

## Functions

### glBindBuffer

Binds a buffer object to a specified buffer id. 

* void glBindBuffer(GLenum target, GLuint bufferId)
  * _target_: an enum for the buffer type to bind the buffer id
  * _bufferId_: an id for the buffer object of interest (if is does not exist via [glGenBuffers](#glGenBuffers) then it is created. If _bufferId_ is set to 0 then it unbinds any previously bound buffers.  

```cpp
GLuint bufferId;
glGenBuffers(1, &bufferId);
glBindBuffer(GL_ARRAY_BUFFER, bufferId);
```

### glBindTexture

Binds a texture object to a specified texture id. 

* void glBindTexture(GLenum target, GLuint textureId)
  * _target_: an enum for the texture type to bind the texture id 
  * _textureId_: an id for the texture object of interest (if is does not exist via [glGenTextures](#glGenTextures) then it is created. 

```cpp
GLuint texId;
glGenTextures(1, &texid);
glBindTexture(GL_TEXTURE_2D, texId);
```
### glBufferData

Creates and initializes a buffer object's data store for the buffer object bound to the _target_.

* void glBufferData(GLenum target, GLsizeiptr size, const void * data, GLenum usage);
  * _target_: an enum for the buffer type
  * _size_: the size in bytes of the buffer's data store
  * _data_: either a pointer to an array to copy into the data store or NULL to leave it empty 
  * _usage_: an enum for the expected usage pattern for the data depending on how often the data will be modified, read and how it will be accessed by the application (read, write, or update). 

### glCreateShader

* Definition
  *  GLuint glCreateShader(GLenum shaderType);
* Creates a shader object of the specified type and returns a value greater then 0 to reference it. 
* The parameter _shaderType_ takes a value of GL_COMPUTE_SHADER, GL_VERTEX_SHADER, GL_TESS_CONTROL_SHADER, GL_TESS_EVALUATION_SHADER, GL_GEOMETRY_SHADER or GL_FRAGMENT_SHADER.

### glDeleteTextures

* Definition
  * void glDeleteTextures(GLsizei n, GLuint * textures)
* Deletes _n_ texture names within the texture array _textures_.

```cpp
GLuint texId;
glGenTextures(1, &texid);
glDeleteTextures(1, &texId);
```
### glDrawBuffers / glNamedFramebufferDrawBuffers

Used to define an array of buffers to write the outputs from the fragment shader. 

The function _glDrawBuffers_ will automatically use a framebuffer bound to _GL_DRAW_FRAMEBUFFER_ while _glNamedFramebufferDrawBuffers_ uses a specified framebuffer. 

* void glDrawBuffers(GLsizei n, const GLenum *bufs);
* void glNamedFramebufferDrawBuffers(GLuint framebuffer, GLsizei n, const GLenum *bufs); 
* Parameters
  * _framebuffer_: a specific framebuffer to use 
  * _n_: the number of buffers to target with the maximum values as _GL_MAX_DRAW_BUFFERS_.
  * _bufs_: the array of buffers as below.  Aside from _GL_NONE_ they can only be used once.
    * _GL_NONE_: don't write to any color buffer
    * _GL_FRONT_LEFT_: write to front left color buffer
    * _GL_FRONT_RIGHT_: write to front right color buffer
    * _GL_BACK_LEFT_: write to back left color buffer
    * _GL_BACK_RIGHT_: write to back right color buffer
    * _GL_COLOR_ATTACHMENT n_: the <i>n</i>th color attachment of the current framebuffer where _n_ is 0 to _GL_MAX_COLOR_ATTACHMENTS_.     

### glDrawElements

Render primitives from array data

* void glDrawElements(GLenum mode, GLsizei count, GLenum type, const void * indices)
  * _mode_: specifies the type of GL primitives to render
  * _count_: the number of elements to render
  * _type_: the enum type of values in _indices_ (_GL_UNSIGNED_BYTE_, _GL_UNSIGNED_SHORT_, or _GL_UNSIGNED_INT_).
  * _indices_: the pointer to where the indices are stored

### glEnableVertexAttribArray

Enables a vertex shader attribute for the currently bound vertex array object

* void glEnableVertexAttribArray(GLuint index)
  * Parameters
    * _index_:  the index of the attribute to enable for the currently bound vertex array object
  

### glGenBuffers

Allocates a set of buffer object ids. The ids are not associated with buffer objects until [glBindBuffer](#glBindBuffer) is called.    

* void glGenBuffers(GLsizei n, GLuint * bufferIds)
  * _n_: the number of buffer ids
  * _bufferIds_: an array to hold the _n_ ids which map to allocated buffer objects 

```cpp
GLuint bufferId;
glGenBuffers(1, &bufferId);
``` 

### glGenFramebuffers



### glGenTextures

Allocates a set of texture objects. The ids are not associated with texture objects until [glBindTexture](#glBindTexture) is called. 

* void glGenTextures(GLsizei n, GLuint * textureIds)
    * _n_: the number of texture object ids to allocate
    * _textureIds_: an array to hold the _n_ ids

```cpp
GLuint texId;
glGenTextures(1, &texId);
``` 

### glGetAttribLocation

A form of shader reflection to get an index for a given attribute within a shader program. 

* Definition
  * GLint glGetAttribLocation(GLuint program, const GLchar * name)
    * _program_ : the id of the shader program of interest
    * _name_: the name of the attribute of interest within the shader program
    * returns the index of the attribute location    
 
### glMapBuffer

Writes the contents of a buffer to a host array

* void *glMapBuffer(GLenum target, GLenum access)
  * _target_: 
  * _access_:

```cpp

```

### glOrtho

Creates a parallel projection by multiplying the current matrix by the matrix generated by this function.  

Note that the OpenGL coordinates 

* void glOrtho(	GLdouble left, GLdouble right, GLdouble bottom, GLdouble top, GLdouble nearVal, GLdouble farVal)
* Parameters
  * _left_: the coordinate for the left vertical clipping plane
  * _right_: the coordinate for the right vertical clipping plane
  * _bottom_: the coordinate for the bottom horizontal clipping plane 
  * _top_: the coordinate for the top horizontal clipping plane 
  * _nearVal_: the coordinate for the near depth clipping plane 
  * _farVal_: the coordinate for the far depth clipping plane 

### glPixelStorei

* Definition
  * void glPixelStorei(GLenum storageMode, GLint alignmentSize)
* Sets the pixel storage mode that affects [_glReadPixels_](#glReadPixels)
* _storageMode_ can be packed or unpacked using _GL_PACK_ALIGNMENT_ or _GL_UNPACK_ALIGNMENT_
* _alignment_ can be 1 (byte), 2 (even bytes), 4 (word) or 8 (double)

```cpp
glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
```

### glReadPixels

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
### glShaderSource

* Definition
  * void glShaderSource(GLuint shader, GLsizei count, const GLchar **string, const GLint *length);
  * Parameters
    * shader: the shader reference value
    * count: the number of elements in the _string_ and _length_ arrays
    * string: 

### glTexImage2D

This method essentially loads a host array into GPU memory.  It can be thought of like a malloc for the GPU to define a device array.  

The _target_ enums containing _PROXY_ do not load data to the GPU but instead check to see if the GPU is capable of handling the parameters. 

The _format_ and _internalFormat_ parameters specify how the pixel data is represented in the host memory and will be stored in device memory.  If they are different then a conversion will occur.    

* Definition
  * void glTexImage2D(	GLenum target, GLint level, GLint internalformat, GLsizei width, GLsizei height, GLint border, GLenum format, GLenum type, const void * data)
  * Parameters
    * _target_: the texture target. This operation will affect the currently bound texture to this target.   
    * _level_: specifies the mipmap level of the texture.  For texture targets containing _RECTANGLE_ 
    * _internalFormat_: the internal format of the color data to tell the shader how to access the data. It defines the format of each pixel on the GPU. 
    * _width_: the width of the data in pixels.  
    * _height_: the height of the data in pixels
    * _border_: required to be 0.  Does nothing currently.
    * _format_: the format of the host pixel data in terms of color channels and ordering.
    * _type_: the data type of the pixel data.  It allows for data channels to split a byte, short or int.  
    * _data_: the host array to load to the GPU. Set to 0 to create an empty texture. 

### glTexParameter

Sets a filter or function on a texture target. Use a series of these after _glTexImage2D_ to specify a transformation to the data as it is read from the bound texture. 

Examples of the filters/functions are:

*  GL_TEXTURE_WRAP_S, GL_TEXTURE_WRAP_T or GL_TEXTURE_WRAP_R
  * Defines how to handle texture coordinates outside of the array by wrapping, mirroring or clamping. 
* GL_TEXTURE_MIN_FILTER or GL_TEXTURE_MAG_FILTER
  * Defines how textures are read as nearest neighbor or linear interpolation. 

There are several different versions depending on the target's data type.    

* void glTexParameterf(GLenum target, GLenum pname, GLfloat param);
  * Parameters
    * _target_: the texture target
    * _pname_: an enum value for a specific filter/function
    * _param_: an enum value that supplies a parameter to the _pname_. Multiple parameters can be specified by the vector form (has a _v_ at the end) of the _glTexParameter_ or by calling the scalar form multiple times.  

```cpp
// Create an empty texture
glTexImage2D(GL_TEXTURE_2D, 0,GL_RGB, 1024, 768, 0, GL_RGB, GL_UNSIGNED_BYTE, 0);

// Read from the nearest neighbor when sampling from the texture
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_NEAREST);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_NEAREST);
```   

### glVertexAttribPointer

Defines an array of generic vertex attribute data

* void glVertexAttribPointer(GLuint index, GLint size, GLenum type, GLboolean normalized, GLsizei stride, const void * pointer)
  * Parameters
    * _index_: the index of the generic vertex attribute to be modified.   
    * _size_: the number of components per vertex attribute (must be 1, 2, 3 or 4).  
    * _type_: the data type each component 
    * _normalized_: set to _GL_TRUE_ to normalize fixed point data values when accessed 
    * _stride_: the byte offset between vertex attributes 
    * _pointer_: the offset of the first component of the vertex attribute in the array in the data store of the buffer currently bound to _GL_ARRAY_BUFFER_.

### glViewport

Sets the viewport as the affine transform from normalized device coordinates (ex. _x<sub>dn</sub>_) to window coordinates (ex. _x<sub>w</sub>_) based on the lower-left corner coordinates (ex. _x<sub>p</sub>_) and the _width_ and _height_.   

_x<sub>w</sub> = (x<sub>nd</sub> + 1)(width/2) + x<sub>p</sub>_ 

_y<sub>w</sub> = (y<sub>nd</sub> + 1)(height/2) + y<sub>p</sub>_   

If _glViewport_ is not called explicitly then it is equivalent to  

* void glViewport(GLint x, GLint y, GLsizei width, GLsizei height)
  * Parameters
    * _x_: the left corner of the viewport rectangle in pixels
    * _y_: the lower corner of the viewport rectangle in pixels
    * _width_: the width of the viewport in pixels
    * _height_: the height of the viewpoint in pixels