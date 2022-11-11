[[Back|Home]]

## Tips

### Discord

* The [Project Updates](https://tilt-five.backerkit.com/hosted_preorders/project_updates) page contains an invite link for Discord which contains a lot of useful information and resources. 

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
* Development
  * Editor
    * Play
       * The _Play_ button has a drop down menu next to it. Selecting _VR Preview_ will use standard VR head tracking with the glasses and enable the display with the Tilt Five board.    
  * General Settings
    * _World Setting -> World To Meters_
      * This setting scales the VR view.  Decrease the value to make everything appear larger and increase to make everything appear smaller (which is required to make content fit on a Tilt Five board).   
  * Camera Settings
    * The tutorial video uses the 3rd Person template for the project and the camera has an offset which places the _ThirdPersonCharacter_ too far away. 
      * From the scene contents open the editor for the ThirdPersonCharacter_.  Under the components select the _CameraBoom_ and set the _Camera->Target Arm Length_ to 0.
      * The presenter then creates a new _Scene_ component under the _CapsuleComponent_ and zeros out the _Transform_ values. This is used to represent the center of the board. He then drags the _CameraBoom_ component as a child of the new _Scene_ object.  
   * Adding the Wand
     * The wand can be added to blueprints by replacing the input events.
        * In the tutorial video the _InputAction Jump_ event is replaced with _Tile Five Wand (R) Trigger_ which has the exact same _Pressed_ and _Released_ actions.
          * **Note**: use the event with the _(R)_ for right. It also supports (or will) a left wand but right is the default.  
     * The wand can also be connected in a more general way through the input manager of the _Project Settings_.
       * Go to the _Input_ section and expand the _Action Mappings_ and _Axis Mappings_. 
       * Pressing the _+_ next to an action or axis allows you to add a new event such as _Tile Five Wand (R) Trigger_ to _Jump_.  
       * _Axis Mappings_
         * _MoveForward_: add the event _Tile Five Wand(R) Stick Y Axis_ 
         * _MoveRight_: add the event _Tile Five Wand(R) Stick X Axis_ 
     * Add a Motion Controller
       * Back in the blueprint, under _CameraBoom_ add a _TiltFiveWandController_ component.
         * Set the controller's _Motion Controller->Motion Sensor_ to _Right_ instead of _Left_.      
         * Under _TiltFiveWandController_ add a _Static Mesh_ and set its _Static Mesh_ value to _Wand_.
           * Under _Collision_ you can set _Collision Presets_ to _NoCollision_ to prevent the wand from interacting with the scene objects.
         * This creates an in game representation of the Tile Five Wand.  
      
             
* Cesium
  * Plugins
    * To use Tilt Five and Cesium together first load the Tilt Five plugin and then restart.  Then add the Cesium plugin and restart.  Trying to add them together results in a crash on load. 
         