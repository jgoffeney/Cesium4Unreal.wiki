[[Back|Home]]

## Tips

### Unreal 
* Resources
  * [Tilt Five Unreal Tutorial](https://www.youtube.com/watch?v=K24TNRMnc-k)

* Installation
  * Currently only UE 4.25, 4.26 and 4.27 are supported.
  * Download the Unreal SDK from the [Tile Five Developer Page](https://www.tiltfive.com/developers)
  * Within the SDK folder are folders for each supported Unreal version.
  * Assuming you have a supported version of the engine installed, copy the contents to its Engine/Plugins folder.  You can put it a subfolder if you wish.  Unreal scans everything in the Plugins folder.  
  * Create a new project and the plugin should be available to add. 
* Adding Plugin
  * Open the _Edit->Plugins_ and enable the _Tilt Five_ plugin **and** before restarting disable all VR plugins and then restart.  
  * Tilt Five does not work with OpenXR and the presence of those plugins in the project seems to create a crash on loading.     
* Cesium
  * Plugins
    * To use Tilt Five and Cesium together first load the Tilt Five plugin and then restart.  Then add the Cesium plugin and restart.  Trying to add them together results in a crash on load. 
         