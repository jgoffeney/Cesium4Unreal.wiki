[[Back|Home]]

## API

### Data Types

#### _GLenum_




#### _GLuint_

A platform independent 32 bit unsigned integer.

### Functions

#### _glBindTexture(GLenum target, GLuint texture)_

* Binds the name _texture_ to the OpenGL texture type _target_.

#####

```cpp
glBindTexture(GL_TEXTURE_2D, texId);
```

#### _glGenTextures(GLSize n, GLuint * textures) void_

* Generates _n_ texture names and stores them in _textures_ array.  
* Texture "names" are just integer values that may or may not be contiguous.    

##### Example

```cpp
GLuint texId;
glGenTextures(1, &texid);
``` 

