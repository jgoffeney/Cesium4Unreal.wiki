[[Back|Home]]

## Cesium For Unreal

* [[Cesium For Unreal: Quickstart]]

## Quickstart 

* [Cesium Link](https://cesium.com/learn/unreal/unreal-quickstart/)

### Create Project

* Open Unreal Engine
* From _New Project Categories_: 
  * Select _Games_ and Next
* From _Select Template_: 
  * Select _Blank_ and Next
* From _Project Settings_:
  * Select _No Starter Content_
  * Select the project _location_ and _name_
  * _Create Project_

### Enable Cesium

Assumes the Cesium plugin has been installed via the Unreal Marketplace

* Go to _Edit->Plugins_
* Under _Installed->Geospatial_ enable _Cesium for Unreal_.

### Disable VR Plugins (Optional)

Just used to stop SteamVR from opening every time if you are not doing VR development. 

* Go to _Edit->Plugins->Virtual Reality_
* Disable the virtual reality options such as OpenXR and StreamVR.  

### Remove Default Objects

The default _Games_ project has extra objects you don't need. 
 
* Within the _World Outliner_ select and delete everything under _Untitled_.

### Add Base Objects

* Select the _Cesium_ button in the bar above the view.  
* To use Cesium Ion press _Connect to Cesium_ and it opens a webpage to allow the project access.
  * You may need to create a Cesium Ion account linked to your Epic Games account.

#### Add Cesium World Terrain + Bing Maps Aerial Imagery
  
Adds a Cesium World Terrain and CesiumGeoreference objects

* Cesium World Terrain
  * Is a [[Cesium3DTileset]]
    * **Source:** data from Cesium Ion
* Cesium Georeference
  *  

