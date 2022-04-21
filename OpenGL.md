[[Back|Home]]

## [[API|OpenGL API]]

## Topics

* [[Framebuffers]]

## Resource Types

### Texture

* [LearnOpenGL.com Texture](https://learnopengl.com/Getting-started/Textures)

A typical texture is a 2D image which is applied to geometry to give it an appearance.  An example is using an image of bricks on a rectangle to create a wall.       



### Framebuffer

### Renderbuffer

## Usage Patterns

### Resource Allocation

When allocating a resource in OpenGL two type of functions are invoked (usually together) as _glGenXs_ and _glBindX_ where _X_ is the name of the OpenGL resource. _X_ can be _Texture_, _Framebuffer_, _RenderBuffer_, etc.     

#### Generate Resource Names

The _glGenXs_ functions generate unallocated "names" for the resource _X_.  OpenGL documentation uses "name" to refer to an integer value which maps to a resource instance.  

Example:

```cpp
// Allocate a single texture name
GLuint texId;
glGenTextures(1, &texId);

// Allocate multiple texture names
GLuint texIdsArray[3];
glGenTextures(3, &texIdsArray);
```

#### Bind Resource

The _glBindX_ functions creates or uses a "named" resource.  Its first parameter defines the target of the resource and only one resource can be bound to a target. If another resource is already bound to the target then binding a new resource will break the previous binding.       

Example:

```cpp
// Bind an allocated texture name to GL_TEXTURE_2D
GLuint texId;
glGenTextures(1, &texId);
glBindTexture(GL_TEXTURE_2D, texId);

// Bind an allocated framebuffer to GL_FRAMEBUFFFER
GLuint framebufferId;
glGenFramebuffers(1, &framebufferId);
glBindFramebuffer(GL_FRAMEBUFFER, framebufferId); 
```
   

