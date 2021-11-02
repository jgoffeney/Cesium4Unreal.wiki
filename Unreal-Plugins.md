[[Back|Unreal Topics]]

## Third Party

### Third Party References

* [[UNREAL ENGINE: INCLUDING A THIRD-PARTY LIBRARY]]

A new plugin can be created for a third party library by going to _Edit->Plugins_ pressing _New Plugin_ and then scrolling down and selecting _Third Party Library_.  This automatically adds a _Plugins_ directory to your project with a folder containing the name of your plugin.  Unreal automatically generates a set of example folders and files which compile into a plugin. The list below describes the file structure where _YourPluginName_ is the name supplied for the plugin.

### Third Party Plugin Structure 

* Plugins
  * YourPluginName 
    * Resources
      * Icon128.png: an image icon file for a generic plugin
    * Source
      * YourPluginName 
        * Private
          * [YourPluginName.cpp](#YourPluginName.cpp) 
        * Public
          * [YourPluginName.h](#YourPluginName.h)
    * ThirdParty
      * YourPluginNameLibrary
        * ExampleLibrary
          * ExampleLibrary.xcodeproj
            * project.pbx.proj
        * ExampleLibrary.xcworkplace
          * contents.xcworkplacedata
        * Mac
          * Release
            * libExampleLibrary.dylib
        * x64
          * Release
            * ExampleLibrary.dll
            * ExampleLibrary.lib
        * ExampleLibrary.cpp
        * ExampleLibrary.h
        * YourPluginNameLibrary.Build.cs
        * YourPluginNameLibrary.tps
    * GDAL.uplugin
    
#### YourPluginName.cpp 

* **StartupModule()**
  * Finds the base directory for the plugin of name _YourPluginName_.
  * Based on the platform combines the base directory with the path to the library file.      
  * Gets the DLL handle for the plugin library
  * If the handle exists it calls the function defined in _ExampleLibrary.cpp_.

#### YourPluginName.h

Contains the class definition of type _IModuleInterface_ with definitions of _StartupModule()_ and _ShutdownModule()_ for loading and unloading the plugin into memory.  

 