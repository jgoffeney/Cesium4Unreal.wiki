[[Back|Home]]

## API

### Data Types

#### _GLenum_


#### _GLsizei_

A platform independent 32 bit unsigned integer for sizes.

#### _GLuint_

A platform independent 32 bit unsigned integer.

### Functions

#### _glBindTexture(GLenum target, GLuint texture) void_

* Binds the name _texture_ to the OpenGL texture type _target_.
* The texture binding remains until _glBindTexture_ is used again for the same _texture_ name or [_glDeleteTextures_](#glDeleteTexture)

#####

```cpp
glBindTexture(GL_TEXTURE_2D, texId) void
```

#### glDeleteTextures

* Definition
  * void glDeleteTextures(GLsizei n, GLuint * textures)
* Deletes _n_ texture names within the texture array _textures_.

#### _glGenTextures(GLsizei n, GLuint * textures) void_

* Generates _n_ texture names and stores them in _textures_ array.  
* Texture "names" are just integer values that may or may not be contiguous.    

##### Example

```cpp
GLuint texId;
glGenTextures(1, &texid);
``` 

