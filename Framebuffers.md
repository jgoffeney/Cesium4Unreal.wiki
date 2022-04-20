[[Back|OpenGL]]

## Framebuffers

### References

* [Framebuffers](https://learnopengl.com/Advanced-OpenGL/Framebuffers)

## Render To Texture

This describes rendering to a texture rather than a window.

### References

* [Tutorial 14 : Render To Texture](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-14-render-to-texture/)

#### Create Framebuffer Render Target

```cpp
GLuint framebufferId = 0;
glGenFramebuffers(1, &framebufferId);  
glBindFramebuffer(GL_FRAMEBUFFER, framebufferId);
```



