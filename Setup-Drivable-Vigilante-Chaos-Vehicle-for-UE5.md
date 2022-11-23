[[Back|Vehicles]]


## Description

Notes from the YouTube video from **LeafBranchGames**.  It takes a military vehicle by _Vigilante_, converts it to UE5 and makes it player drivable.  

## References

* [Setup drivable vigilante chaos vehicle - Tutorial Unreal Engine 5](https://www.youtube.com/watch?v=tR3sSMD-D0E)

## Notes

### Importing Vigilante Vehicles to UE5

_Vigilante_ has a series of detailed military vehicles in the Unreal Marketplace which support UE 4.26-4.27. The first step is to add the vehicle to a supported UE4 project (using the ThirdParty template will automatically provide movement controls the project _Input_ settings).  I used the _West_MRAP_Oshkosh_ like the video.  Then just launch UE5 and select the UE4 project you created.  Open it as a copy when prompted and the content will be converted to UE5.  

This may not be necessary as you can import UE4 assets directly into UE5 if you disable the version checking.  But I have not confirmed this.

### Setting Up the Chaos Vehicle

#### Migration

If you want to migrate the completed vehicle to another project I recommend putting all the vehicle components in their own directory.

#### Enable Plugin

* Enable the _ChaosVehiclesPlugin_ which handle vehicle integration with the Chaos Physics system.

#### Create Blueprint

* Create a new Blueprint based on class WheeledVehiclePawn to represent the vehicle (BP_Oshkosh).
  * The original vehicle Blueprint does not inherit from _Pawn_ so the player can not possess it.  It also contains extra elements that would have to be updated.

#### Add Skeletal Mesh

* Open the Blueprint
  * Add the Skeletal Mesh
    * Select the _Mesh_ component and then under _Mesh->Skeletal Mesh_ select the existing _Skeletal Mesh_ for the Vigilante vehicle. 
    * Set _Physics->Simulate Physics_ to true 

![InitialBlueprint](https://user-images.githubusercontent.com/10659547/202861884-d971a356-e979-4035-bb6e-521f9acd23be.png)

#### Add Throttle and Steering

* Open the _Event Graph_ 
* Add Steering
  * Setup the _Steering_ blueprint as shown below. 
  * The _Set Steering Input_ node automatically handles left and right.
* Add Throttle and Braking
  * Setup the _Throttle and Brake_ blueprint as shown below (this was taken from the Unreal buggy vehicle).
  * The _Set Throttle Input_ node only handles forward motion so the _Set Brake Input_ is set up with it. A positive value enables the throttle and disables the brake while a negative value does the reverse. Also the _Set Brake Input_ does require a positive value so if the event value is negative the brakes are applied and then the event value is negated to make it positive. 
  
![SteeringAndThrottle](https://user-images.githubusercontent.com/10659547/202862774-eeaaf1e7-5d25-42ed-b881-d393366c612c.png)

#### Add Skeletal Animation

* In the Content Brower find the _Skeletal Mesh_ that you selected earlier for the vehicle blueprint and right click and select _Create->Animation Blueprint_.   
* Name and open the Blueprint

![CreateAnimationBlueprint](https://user-images.githubusercontent.com/10659547/202863676-c7f86cd4-1048-47ea-a9d9-4e2b1bbde6d4.png)

* Select from the main menu _File->Reparent Blueprint_ and select _VehicleAnimationInstance_. 

![CreateAnimationBlueprint](https://user-images.githubusercontent.com/10659547/202863893-b5df9649-ef3a-4c5b-9493-9d2051c6e21c.png)

* Setup the Animation Graph
  * Under the Blueprint _AnimGraph_ add:
    * _Mesh Space Ref Pose_ 
    * From the _Component Pose_ output drag and add a _Wheel Controller For Wheeled Vehicle_ node. 
    * Select the output node to the _Result_ input of the _Output Pose_ node.

![AnimGraph](https://user-images.githubusercontent.com/10659547/202864170-de643edd-a8c9-4058-9f66-48eecb9bde5e.png)

* Back in the main vehicle blueprint go to the _Mesh_ component and _Animation->Anim Class_ and select the animation blueprint we just created. 

![SetAnimClass](https://user-images.githubusercontent.com/10659547/202864292-1e28e286-c90b-4e77-84bc-1cd0c340b51b.png)

#### Add Third Person Camera

  * This provides the third person view then controlling the vehicle. 
  * Return to the _BP_Oshkosh_ Blueprint.
  * Select the _Mesh_ component and add a _Spring Arm_ component.
    * Set the _Camera->Target Arm Length_ to 800
    * Set the _Camera->Target Offset->Z_ to 300.0 
  * Select the _SpringArm_ component add a _Camera_ component.

![SpringArmAndCamera](https://user-images.githubusercontent.com/10659547/202864755-679d5cac-4054-486b-b43e-b62eefd01892.png)

#### Add Wheels

* The wheels are the components that actually do the physics work and drag the rest of the skeleton along. 
* Within the _BP_Oshkosh_ Blueprint select the _Vehicle Movement Component_.  
* Under _Wheel Setup->Wheel Setups_ add an array element for each wheel on the vehicle.    

![WheelSetup](https://user-images.githubusercontent.com/10659547/202865034-c081155d-41b9-45d5-aa8e-fa454dac6bbe.png)

* Create Wheel Blueprints.
  * The first two wheels are for the front as left and right and the next two are for the back.  
  * Each _WheelClass_ is _ChaosVehicleWheel_ by default but we want to make front and back blueprints.
  * Press the '+' next to the _WheelClass_ for the first wheel and it will create a new blueprint and you will save it (_BP_OshkoshWheelFront_). 
    * In the blueprint editor set the _Axis Type_ to _Front_.
    * Set _Wheel->Wheel Radius_ to 65.0 and _Wheel->Wheel Width_ to 40.  (This depends on your actual vehicle model).
    * Set _Wheels Setup->Affected by Steering _ to true to turn with the "steering wheel".
    * Adjusting other setup values is done to try to create the feel of the vehicle you are modeling. 
  * Repeat for the third wheel to make a rear wheel blueprint (_BP_OshkoshWheelRear_). 
     * In the blueprint editor set the _Axis Type_ to _Rear_ and the same wheel dimensions as _Front_. 
     * To make this a rear wheel drive vehicle set _Wheel->Affected by Handbrake_ and _Wheel->Affected by Engine_ to true.
     * Set _Wheels Setup->Affected by Steering _ to false.
  * Set the second and fourth wheels to use the front and rear blueprints, respectively.

|Front Wheel|Rear Wheel|
|---|---|
|![MRAP_Front_Wheel](https://user-images.githubusercontent.com/10659547/202865267-792fb761-0346-49f7-838c-c2366ca01695.png)|![MRAP_Rear_Wheel](https://user-images.githubusercontent.com/10659547/202865269-04da7524-e2e9-48fa-baa3-79266eb12938.png)|

* Set Bones
    * Each wheel under _Wheel Setup->Wheel Setups_ has a field _Bone Name_ that needs to match its bone within the skeletal mesh.
    * Open the skeletal mesh editor (_SK_West_MRAP_Oshkosh_) and the wheel bones are named like _lf_front_wheel_jnt_ and _rt_rear_wheel_jnt_ where _lf_ is left and _rt_ is right.  The use of _front_ or _rear_ should be obvious.     
    * Return to the vehicle blueprint's _Vehicle Movement Component_ and fill in the _Bone Name_ fields in the order of left/right front and left/right rear.

|Skeleton Bones|Full Wheel Setup|
|---|---|
|![SkeletonWheels](https://user-images.githubusercontent.com/10659547/202865778-92520a24-b923-4376-af95-1c5160c236cf.png)|![WheelSetupFull](https://user-images.githubusercontent.com/10659547/202865793-c4336e10-f864-4908-843c-d97bf4d53a60.png)|

#### Setup Torque Graph
 
* The torque graph provides the information for the physics system to react with the terrain at a given throttle RPM. 
* For the vehicle blueprint's _Vehicle Movement Component_ go to _Engine Setup->Torque Curve->External Curve_ and press _Create External Curve_ to make a new curve. Save it under a useful name.

![CreateTorqueCurve](https://user-images.githubusercontent.com/10659547/202866942-195ec33c-c60d-474e-8668-b66fc106b9b4.png)

* Double click on the _External Curve_ to open the editor. 
* Use the scroll wheel to zoom out (use Alt-Shift-RMB to change a single axis).  The X axis is RPM and the Y axis is torque scaled.
* Starting at 0 right click on the line and select _Add Key_.  This adds a vertex to the curve you can move up and down.  For a simple curve add keys at torque values around 0, 1800, 3600, 4500 and 5400.  Drag the keys along torque so the max is about 1 for 3600 RPM with 0 and 5400 remaining at 0. Use the others to make a kind of asymmetrical parabola.   

![TorqueCurve](https://user-images.githubusercontent.com/10659547/202866960-ac87534e-c8be-4b3a-8978-8eae1679e5f5.png)

* In the vehicle blueprint the value for _Max Torque_ is multiplied by the graph value.  This allows you to adjust the overall vehicle torque without readjusting the curve.   
* Under _Engine Setup_ are several fields to further refine the feel of the engine.

#### Setup Physics Asset

* In the Vigilante Content is a physics asset (_PHYS_West_MRAP_Oshkosh_).   Double click to open editor. 
* First we remove all the current physics bodies.  Then from the gear pulldown select _Show All Bones_. 
* Select the _root_ bone. 
  * Under the _Tools_ tab select the _Primitive Type_ as _Box_ which will create a general representation of the vehicle body.
  * Set _Auto Orient to Bone_ to false.  
  * Press _Add Bodies_.  
  * The created body will initially be very small so scale and position it to over the vehicle body. 



* Control select the wheel bones (same ones used to set up wheels). 
  * Set the _Primitive Type_ to _Sphere_.
  * Set _Auto Orient to Bone_ to true.  
  * Press _Add Bodies_.  
  * These should fit to the wheels fairly well. 
    * Set _Collision->Collsion Response_ to false to keep them from colliding and bouncing off the world. 
    * Set _Physics->Physics Type_ to _Kinematic_ to use the attached bones like suspension. 
    
## Migrating

To migrate the content you can select the folder containing the vehicle blueprint and Unreal will find the associated assets to copy to a different project.  It will additionally copy the _VigilanteContent_ folder with the assets used by the vehicle.

It is possible to copy the _VigilanteContent_ assets to the your own folder and then assign them in the meshes and materials, etc.   But when I missed something which results the animation / physics not working correctly. The tires don't turn and the vehicle slides around.

## Troubleshooting

* **Vehicle immediately tips over on start**
  * I when adding the left wheels to the _VehicleMovementComponent_ I misnamed the bone like _lt_front_wheel_jnt_ instead of _lf_front_wheel_jnt_.  Therefore there wasn't a physics component to hold the vehicle up on the left side so it just fell over on startup.
  * The log had an error with _LogAnimation: Warning: FBoneReference::Initialize BoneIndex for Bone lt_front_wheel_jnt_


   
