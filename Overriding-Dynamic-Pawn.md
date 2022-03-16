[[Back|Cesium Topics]]

This describes some the steps required for created your own Dynamic Pawn.

## Cesium Dynamic Pawn

The original Dynamic Pawn is based on the _GlobeAwareDefaultPawn_ class but also has an associated blueprint with additional functionality.  

### Components

The Dynamic Pawn starts with several components inherited from _GlobeAwareDefaultPawn_ with the parent/child structure as shown below.

* _Collision Component_
  * _Mesh Component_
* _Movement Component_
* _Globe Anchor_

When created a new version of the Dynamic Pawn a camera will have to be added to the _Collision Component_ as described [here](https://github.com/jgoffeney/Cesium4Unreal/wiki/Overriding-Dynamic-Pawn#components-1). 

### Blueprints

#### Event Graph

##### Set Floating Pawn Ref

When the _Pawn_ _BeginPlay()_ is called it casts the _Pawn_ _MovementComponent_ to _FloatingPawnMovement_ and sets it as the variable _FloatingPawnMovementRef_. 

##### Scroll to Change Movement Speed

Reads user events for gamepad shoulder buttons, mouse wheel and mouse center buttons to increment or decrement the _SpeedMultiplier_ value.

##### Toggle Time of Day Widget

Reads _T_ key presses to create a Time Of Day widget and adds it to the viewport if it does not exist.  Otherwise it removes it.  

##### Toggle Profiling Widget

Reads _P_ key presses to create a Profiling widget and adds it to the viewport if it does not exist.  Otherwise it removes it.  

##### Bind Gamepad Trigger Axes

Bind the gamepad right and lift triggers to the _GlobeAwareDefaultPawn_ _Move Up World_ function to move up and down. 

##### Toggle Dynamic Speed at Runtime

A _G_ key press or gamepad right face button press toggles the value of the variable _bEnableDynamicSpeed_.

##### Set Movement Speed

On each _Tick_ it checks if the variable _bEnableDynamicSpeed_ is set and calls the blueprint functions _Update Pawn Speed_ or _Set Max Move Speed_ (which passes in a _Speed_ value of 10000.0). 


#### Update Pawn Speed

* Gets the last movement vector and if it is near 0 then reset the _SpeedMultiplier_ to 1.
* Otherwise call _SpeedLineTrace_ to get the _ValidSpeedFound_, _OverrideSpeed_ and _PawnSpeed_.  Then after some boolean ops set _MaxSpeedPreMultiplier_ on true.  Then call _SetMaxMoveSpeed_ with input _Speed_ passed from _MaxSpeedPreMultiplier_.   

#### Set Max Move Speed

Sets the _Pawn_ _Max Speed_ and _Acceleration_ variables for the _FloatingPawnMovementRef_.  Based on the input speed it reads a value from the _Movement Curve_ and multiplies it by the _SpeedMultiplier_ to set _Max Speed_.  The _Max Speed_ is then multiplied by 5 and clamped to set the _Acceleration_.    

#### Speed Line Trace

This function is called with the camera location vector and camera rotation rotator as inputs that feed directly into a _Sequence_ node with three outputs that calls each of the following code blocks. 

##### Sequence 0

Casts a trace from the camera location to the center of the earth, finds the first collision and computes the height as the difference from the camera to the collision (but only if there was a collision).

##### Sequence 1

Casts a trace from the camera location to its next potential location to see if it is going to collide with something in the next step.  The _CameraTraceDistance_ local variable is set based on the height difference between the next collision location (but only if there was a collision).   

##### Sequence 2

Sequence 2 contains several steps based on the previously computed values.

* If the _Height_ is almost 0 then return the _Pawn Speed_ as 0.
* If _Height_ divided by _MaxSpeedPreMultiplier_ is greater or equal to 100 then return the _Pawn Speed_ as 0. 
* If _CameraTraceDistance_ is almost 0 (no future collision) then:
  * Return _ValidSpeedFound_ as true
  * Return _OverrideSpeed_ as true if _Height_ is greater than equal to _DynamicSpeedMinHeight_.
  * Return _PawnSpeed_  as _Height_
* If the _Height_ and _CameraTraceDistance_ are greater than 0 (each hit):
  * Return _ValidSpeedFound_ as true
  * Return _OverrideSpeed_ as true 
  * Return _PawnSpeed_  as _Height_

## New Dynamic Pawn

Create a new C++ class based on _GlobeAwareDefaultPawn_. The following functions are the overrides of the Unreal _DefaultPawn_ class where you will probably want to update to make it do something different.  

**Note:** you will likely want to call the _Super_ version of the functions.  For example, if you do not call _GlobeAwareDefaultPawn::Tick_ then the pawn will not fly between points. 

* Motion Functions
  * _MoveForward_
    * Handles back and forth motion and transforms it with regard to the ellipsoid.
  * _MoveRight_
    * Handles left and right motion and transforms it with regard to the ellipsoid.
  * _MoveUp_World_
    * Handles up and down motion and transforms it with regard to the ellipsoid. 
  * _GetViewRotation_
    * Gets the camera rotation
  * _GetBaseAimRotation_
    * Gets the same value as _GetBaseAimRotation_
* General Functions
  * _ShouldTickIfViewportsOnly_
  * _Tick_
  * _PostLoad_  

## Blueprints

### Components

* Add a _CameraComponent_ as a child to the _CollisionComponent_.
  * Set _Camera Options->Use Pawn Control_ to True.   
    * If this is not enabled then you will not be able to use the mouse to move around.
  * **Note:** the _CollisionComponent_ is defined as private in the _DefaultPawn_ class.  Therefore it is not possible to add the Camera directly within code. 
* Open the _Movement Component_
  * Floating Pawn Movement
    * These values keep the pawn from floating around / bouncing off terrain.
    * _Max Speed_
      * Set to 100000
    * _Acceleration_
      * Set to 2000000
    * _Deceleration_
      * Set to 999999999999 (or something big)

### Variables

Add the following variables:

* _MaxSpeedPreMultiplier_
  * Type: Float
  * Default Value: 0.0
* _SpeedMultiplier_
  * Type: Float
  * Default Value: 1.0
* _Increment_
  * Type: Float
  * Default Value: 1.5
* _Decrement_
  * Type: Float
  * Default Value: 1.5
* _MovementCurve_
  * Type: Curve Float
  * Default Value: Curve_PawnMovement_Float
* _bEnableDynamicSpeed_
  * Type: Boolean
  * Default Value: True
  * Visibility: Public
* _DynamicSpeedMinHeight_
  * Type: Float
  * Default Value: 2000.0
  * Visibility: Public
* _FloatingPawnMovementRef_
  * Type: FloatingPawnMovement
* _TimeOfDayRef_
  * Type: WBP Time of Day
* _ProfilingRef_
  * Type: WBP Profiling

### Functions

**Note:** when adding function _Inputs_ if you have an instance of _DynamicPawn_ loaded you may need to use a different parameter name.  For example in _SpeedLineTrace_ when trying to add _CameraLocation_ and _CameraRotation_ parameters Unreal would not allow it so I used _CameraLoc_ and _CameraRot_.  

Add the following functions:  

#### _SpeedLineTrace_

* Inputs:
  * _CameraLocation_
    * Type: Vector
  * _CameraRotation_
    * Type: Rotator 
* Local Variables
  * _ActorLocation_
    * Type: Vector
  * _Height_
    * Type: Float
  * _CameraTraceDistance_
    * Type: Float

Copy the function body from _DynamicPawn_ to your function.  Connect the _Speed Line Trace_ node's exec pin to the _Sequence_ node. 

All of the previous references to _CameraLocation_ and _CameraRotation_ inputs have to be updated as they are now broken.    

#### _SetMaxMoveSpeed_

* Inputs 
  * _Speed_ 
    * Type: Float

Copy the function body from _DynamicPawn_ to your function.  Connect the _Set Max Move Speed_ node's exec pin to the _Is Valid_ node and the _Speed_ input to _Get Float Value_ parameter _In Time_. 

#### _UpdatePawnSpeed_

Copy the function body from _DynamicPawn_ to your function. Connect the _Update Pawn Speed_ node's exec pin to the _Branch_ node. 

Fix the input parameters from the _BreakMinimalViewInfo_ node to the _Speed Line Trace_ node.  The _Location_ and _Rotation_ outputs need to be hooked up to the _Speed Line Trace_ input parameters. 

#### Event Graph

Copy the event graph from _Dynamic Pawn_ to your blueprint.  For the error on _Toggle Dynamic Speed_ pick the option _Do nothing_.  Within the blueprint select the _ToggleDynamicSpeed_ event and select _Refresh Node_. At this point everything should compile. 

### Update Details

Update values in the blueprint _Details_ tab.  

* _Cesium_
  * _Fly to Altitude Profile_ 
    * Set to _Curve_AltitudeProfile_Float_
  * _Fly to Progress Curve_
    * Set to _Curve_Progress_Float_
  * _Fly to Maximum Altitude_
    * Set to _Curve_MaxAltitude_Float_
* _Pawn_
  * _Auto Possess Player_
    * Set to _Player 0_


## World Component

Drag the blueprint onto your level. 

