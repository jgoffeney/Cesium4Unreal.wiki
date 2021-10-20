[[Back|Reference Links]]

## Introduction

* The content used is from:
  * [Quixel Megascans](https://quixel.com/megascans)
  * [Spherical Shader](https://www.nightshiftstudios.com/spherical-shader-guide)
  * [Tropical Jungle Pack](https://www.unrealengine.com/marketplace/en-US/product/tropical-jungle-pack)
  * [Fictional Aircraft Pack](https://www.unrealengine.com/marketplace/en-US/product/fictional-aircraft-pack)

## Basics

To add a new sky to a level you have to play with directional light settings and then add a Sky and Atmosphere Actor.

* Directional Light Settings
  * Starting with a basic world scene (terrain, vegetation, no sky)
  * Add a directional light to the scene (Place Actors->Lights->Directional Light)
  * Switch to Lit mode (View Mode menu within the viewport) to see the results in the editor
  * Within the light settings:
    * Set the light _Intensity_ to 12 lux (to make it look nice). 
    * Under advanced setting enable _Atmosphere Sun Light_ 

* Sky Atmosphere
  * Add Sky Atmosphere actor to scene (Place Actors->Visual Effects->Sky Atmosphere)
