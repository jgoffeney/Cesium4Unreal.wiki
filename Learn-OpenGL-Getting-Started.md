[[Back|Learn OpenGL]]

## OpenGL

The site is developed for the 3.3 version of OpenGL which represented a change in how OpenGL was used. 

### Core-profile vs. Immediate Mode

Immediate mode was the classic version of OpenGL in which important parts of the functionality / calculations were hidden in the library.  After version 3.3 the API was changed to be more flexible and give developers more control at the cost of ease of use.   

## Hello Window

OpenGL requires a window to function. The GLFW library can be used for device independent window generation.  The code below is to instantiate a basic window. The _glfwWindowHint_ function is used to pass parameters to GLFW and in the example tells GLFW to expect OpenGL 3.3 and to use the core profile which disables the deprecated immediate mode functions.  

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
  
    return 0;
}

```