[[Back|Home]]

## [[API|OpenGL API]]

## Topics

* [[Framebuffers]]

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

The _glBindX_


   

