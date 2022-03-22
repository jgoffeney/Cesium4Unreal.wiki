[[Back|Unreal Topics]]

For simple outdoor lighting add the following to the scene. 

* Add components
  * Add a directional light which will be the proxy for the sun
  * Add _SkyAtmosphere_ component
  * Add _SkyLight_ component
* Edit Directional Light
 * Set to _Moveable_ under _Transform->Mobility_.
 * Check under _Atmosphere and Cloud_ that _Atmosphere Sun Light_ is set. 
* Rotate the directional light to a good sun position. 
* Edit _SkyLight_
  * Set to _Moveable_ under _Transform->Mobility_.
  * Under _Light_ set _Real Time Capture_. 