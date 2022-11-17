[[Back|Vehicles]]


## Description

Notes from the YouTube video from LeafBranchGames.  It takes a military vehicle by _Vigilante_, converts it to UE5 and makes it player drivable.  

## References

* [Setup drivable vigilante chaos vehicle - Tutorial Unreal Engine 5](https://www.youtube.com/watch?v=tR3sSMD-D0E)

## Notes

### Importing Vigilante Vehicles to UE5_

_Vigilante_ has a series of detailed military vehicles in the Unreal Marketplace which support UE 4.26-4.27. The first step is to add the vehicle to a supported UE4 project (using the ThirdParty template will automatically provide movement controls the project _Input_ settings).  I used the _West_MRAP_Oshkosh_ like the video.  Then just launch UE5 and select the UE4 project you created.  Open it as a copy when prompted and the content will be converted to UE5.  

This may not be necessary as you can import UE4 assets directly into UE5 if you disable the version checking.  But I have not confirmed this.

### Setting Up the Chaos Vehicle

* Enable the _ChaosVehiclesPlugin_ which handle vehicle integration with the Chaos Physics system.
* Create a new Blueprint based on class WheeledVehiclePawn to represent the vehicle (BP_Oshkosh).
  * The original vehicle Blueprint does not inherit from _Pawn_ so the player can not possess it.  It also contains extra elements that would have to be updated.
* Open the Blueprint
  * Add the Skeletal Mesh
    * Select the _Mesh_ component and then under _Mesh->Skeletal Mesh_ select the existing _Skeletal Mesh_ for the Vigilante vehicle. 
    * Set _Physics->Simulate Physics_ to true 
  * Add the Throttle and Steering
    * Open the _event Graph_ and drag the _Vehicle Movement Component_ onto it.
    * From the node's output drag and add _Set Throttle Input_ and _Set Steering Input_ nodes in parallel. 
    * Add an _InputAxis MoveForward_ event and wire it to the _Set Throttle Input_ execution pin and _Throttle_ input.
    * Add an _InputAxis MoveRight_ event and wire it to the _Set Steering Input_ execution pin and _Steering_ input.
  * Save and Compile
* Add the Skeletal Animation
  * In the Content Brower find the Vigilante _Skeletal Mesh_ that you selected earlier, right click and selected _Create->Animation Blueprint_.   
  * Name and open the Blueprint
  * Select from the main menu _File->Reparent Blueprint_ and select _VehicleAnimationInstance_. 
  * Setup the Animation Graph
    * Under the Blueprint _AnimGraph_ add:
      * _Mesh Space Ref Pose_ 
      * From the _Component Pose_ output drag and add a _Wheel Controller For Wheeled Vehicle_ node. 
      * Select the output node to the _Result_ input of the _Output Pose_ node.
* Add the Chase Camera
  * This provides the third person view then controlling the vehicle. 
  * Return to the _BP_Oshkosh_ Blueprint.
  * Select the _Mesh_ component and add a _Spring Arm_ component.
    * Set the _Camera->Target Arm Length_ to 800
    * Set the _Camera->Target Offset->Z_ to 300.0 
  * Select the _SpringArm_ component add a _Camera_ component.
* Add Wheels
  * The wheels are the components that actually do the physics work and drag the rest of the skeleton along. 
  * Within the _BP_Oshkosh_ Blueprint select the _Vehicle Movement Component_.  
  * Under _Wheel Setup->Wheel Setups_ add an array element for each wheel on the vehicle.    
  * Create Wheel Blueprints.
    * The first two wheels are for the front as left and right and the next two are for the back.  
    * Each _WheelClass_ is _ChaosVehicleWheel_ by default but we want to make front and back blueprints.
    * Press the '+' next to the _WheelClass_ for the first wheel and it will create a new blueprint and you will save it (_BP_OshkoshWheelFront_). 
      * In the blueprint editor set the _Axis Type_ to _Front_.
      * Set _Wheel->Wheel Radius_ to 65.0 and _Wheel->Wheel Width_ to 40.  (This depends on your actual vehicle model).
      * Set _Wheels Setup->Affected by Steering _ to true to turn with the "steering wheel".
    * Repeat for the third wheel to make a rear wheel blueprint (_BP_OshkoshWheelRear_). 
       * In the blueprint editor set the _Axis Type_ to _Rear_ and the same wheel dimensions as _Front_. 
       * To make this a rear wheel drive vehicle set _Wheel->Affected by Handbrake_ and _Wheel->Affected by Engine_ to true.
    * Set the second and fourth wheels to use the front and rear blueprints, respectively.
  * Set Bones
    * Each wheel under _Wheel Setup->Wheel Setups_ has a field _Bone Name_ that needs to match its bone within the skeletal mesh.
    * Open the skeletal mesh editor (_SK_West_MRAP_Oshkosh_) and the wheel bones are named like _lf_front_wheel_jnt_ and _rt_rear_wheel_jnt_ where _lf_ is left and _rt_ is right.  The use of _front_ or _rear_ should be obvious.     
    * Return to the vehicle blueprint's _Vehicle Movement Component_ and fill in the _Bone Name_ fields in the order of left/right front and left/right rear.      
* Setup Torque Graph 
  * The torque graph provides the information for the physics system to react with the terrain at a given throttle RPM. 

   
