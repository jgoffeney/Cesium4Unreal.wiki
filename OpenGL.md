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
* Binds the name _texture_ to the OpenGL texture type _target_.
* The texture binding remains until _glBindTexture_ is used again for the same _texture_ name or [_glDeleteTextures_](#glDeleteTexture).

```cpp
GLuint texId;
glGenTextures(1, &texid);
glBindTexture(GL_TEXTURE_2D, texId);
```

#### glDeleteTextures

* Definition
  * void glDeleteTextures(GLsizei n, GLuint * textures)
* Deletes _n_ texture names within the texture array _textures_.

```cpp
GLuint texId;
glGenTextures(1, &texid);
glDeleteTextures(1, &texId);
```

#### _glGenTextures(GLsizei n, GLuint * textures) void_

* Generates _n_ texture names and stores them in _textures_ array.  
* Texture "names" are just integer values that may or may not be contiguous.    

##### Example

```cpp
GLuint texId;
glGenTextures(1, &texid);
``` 

