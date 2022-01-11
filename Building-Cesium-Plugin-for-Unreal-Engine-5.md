[[Back|Cesium Topics]]


## Building the Plugin

As of 1/11/2022 the Cesium plugin does not have an Unreal Marketplace release for Unreal Engine 5 but [this Cesium Unreal github thread](https://github.com/CesiumGS/cesium-unreal/issues/463) provides instructions and a [video](https://courses.whiteowleducation.com/courses/data-visualization-in-the-metaverse/lectures/36836753) on how to build it. I used H:/Dev as my directory.

I have followed the instructions and it has built (beware of a funny dash before recursive for the final line of github instructions). The video is handy for extra clarity. I did not opt for the Riderlink stuff and it still worked. 

## Installing the Plugin

The instructions specify creating your project and then installing the plugin which works. You will go to the base project directory and create a _Plugins_ directory if it does not exist. Then copy the built plugin code (for me _H:/Dev/cesium-unreal-samples/Plugins/cesium-unreal_) into the project's _Plugins_ directory. When you reopen the project the Cesium plugins will already be available.

### Troubleshooting

* **Different Version**
  * I get a message the plugin was created for a different version.  Just agree the request to build it.  It will come up again but you can ignore it. 
  * During the building the first time Unreal shut down but when I repeated the build request it worked fine.  


