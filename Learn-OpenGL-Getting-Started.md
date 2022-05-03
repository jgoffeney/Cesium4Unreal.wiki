[[Back|Learn OpenGL]]

## OpenGL

The site is developed for the 3.3 version of OpenGL which represented a change in how OpenGL was used. 

### Core-profile vs. Immediate Mode

Immediate mode was the classic version of OpenGL in which important parts of the functionality / calculations were hidden in the library.  After version 3.3 the API was changed to be more flexible and give developers more control at the cost of ease of use.   

## Hello Window

OpenGL requires a window to function. The GLFW library can be used for device independent window generation.  The code below is to instantiate a basic window with an event loop. The _glfwWindowHint_ function is used to pass parameters to GLFW and in the example tells GLFW to expect OpenGL 3.3 and to use the core profile which disables the deprecated immediate mode functions.  

```cpp

#include <GLFW/glfw3.h>

int main()
{
    glfwInit();
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
    //glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);  //Required for Mac

    GLFWwindow* window = glfwCreateWindow(800, 600, "LearnOpenGL", NULL, NULL);
    if (window == NULL)
    {
        std::cout << "Failed to create GLFW window" << std::endl;
        glfwTerminate();
        return -1;
    }
    glfwMakeContextCurrent(window);
  
    // Run until a callback function tell it to quit
    while(!glfwWindowShouldClose(window))
    {
        glfwSwapBuffers(window);
        glfwPollEvents();    
    }

    glfwTerminate();
    return 0;
}

```

### Viewport

The _glViewport_ function is used to set the OpenGL rendering window (which can be smaller then the GLFW window).  The parameters are used to map the device coordinates from (-1 to 1) to the window region.  

_x<sub>w</sub> = (x<sub>nd</sub> + 1)(width/2) + x<sub>left</sub>_ 

_y<sub>w</sub> = (y<sub>nd</sub> + 1)(height/2) + y<sub>bottom</sub>_   

* glViewport(int left, int bottom, int width, int height);
  * Parameters
    * _left_: the x coordinate for the lower left corner
    * _bottom_: the y coordinate for the lower left corner
    * _width_: the window width in pixels
    * _height_: the window height in pixels


