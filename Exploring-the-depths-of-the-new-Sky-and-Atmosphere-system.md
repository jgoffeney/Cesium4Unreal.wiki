[[Back|Reference Links]]

## Introduction

* The content used is from:
  * [Quixel Megascans](https://quixel.com/megascans)
  * [Spherical Shader](https://www.nightshiftstudios.com/spherical-shader-guide)
  * [Tropical Jungle Pack](https://www.unrealengine.com/marketplace/en-US/product/tropical-jungle-pack)
  * [Fictional Aircraft Pack](https://www.unrealengine.com/marketplace/en-US/product/fictional-aircraft-pack)

## Basics

To add a new sky to a level you have to play with directional light settings and then add a Sky and Atmosphere Actor.  This is all that is necessary for adding a sky.

* Directional Light Settings
  * Starting with a basic world scene (terrain, vegetation, no sky)
  * Add a directional light to the scene (Place Actors->Lights->Directional Light)
  * Switch to Lit mode (View Mode menu within the viewport) to see the results in the editor
  * Within the light settings:
    * Set the light _Intensity_ to 12 lux (to make it look nice). 
    * Under advanced setting enable _Atmosphere Sun Light_ 

* Sky Atmosphere
  * Add Sky Atmosphere actor to scene (Place Actors->Visual Effects->Sky Atmosphere)
    * Automatically provides atmosphere shading and renders the sun 
    * The sun's location can be adjusted with the _SkyAtmosphere_ actor selected by using ctrl-L and move the mouse. The time of day lighting updates automatically.

## Settings

The Sky Atmosphere Actor has additional settings for finer control.

* Planet 
  * The planet radius effects the the atmosphere and can be adjusted under _Planet_ subsettings.  
* Light Scattering
  * Rayleigh Scattering
    * Light scattering from atmospheric gases
    * If set to 0 then there is no scattering so the sky is black
    * With a thicker atmosphere the sky gets redder
  * Mie Scattering
    * Light scattering from dust, smoke and water droplets
    * As it increases you get more of a foggy appearance (as expected since that is what fog is)
  * Absorption
    * Light scattering from ozone
    * Effects the overall color of the sky especially around the sun
* Additional
  * The colors can be set to make more alien skies.

## Space View

The Sky and Atmosphere rendering is based on attitude so you can view the planet from space.  As you travel up the atmosphere will thin and darken. 

* Setting variables to effect view
  * Camera Speed in Viewer 
    * Increase to move around large areas
    * _Camera Speed_ set to 6 with _Camera Speed Scalar_ of 64. 
 * SkyAtmosphere Actor->Planet->Transform Mode
   * Sets how the SkyAtmosphere is positioned with respect to the planet 
   * By default it is attached to the top of the planet but can be changed and moved independently

* Moon
  * You can add properly scaled moons and they will automatically blend with the atmosphere.  You can go to them and have them at planetary scale.  

* Important Cvars
  * r.SkyAtmosphere.SampleCountMax 64
    * Quality of atmosphere rendering
  * r.SkyAtmosphere.FastSkyLUT 0
    * When enabled improves performance over quality (may add a hitch to transition from ground to space)
  * r.SkyAtmosphere.AerialPerspectiveLUT.FastApplyOnOpaque 0
    * When enabled improves performance over quality (may add a hitch to transition from ground to space)
  * r.SkyAtmosphere.AerialPerspectiveLUT.Depth 96
    
## Material Integration
  
This section is demonstrating how to alter the sky using materials.   The presenter dropped in a mesh called SM_SkySphere in the scene and then he dropped the unfinished material M_BasicSkyMaterial onto it. The sky in the scene updated with the unfinished material.  I am not sure how the connection works between the SkySphere and the original sky actor. 

When opening the material editor for M_BasicSkyMaterial 6 modes are available. 

* Aerial Perspective
* DistantLightScatteredLuminance
* LightDirection[0]
* LightDiskLuminance[0]
* LightIlluminance[0]
* ViewLuminance[0]