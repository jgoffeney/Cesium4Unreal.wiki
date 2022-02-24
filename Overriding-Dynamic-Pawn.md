[[Back|Cesium Topics]]

This describes some the steps required for created your own Dynamic Pawn.

## Cesium Dynamic Pawn

The original Dynamic Pawn is based on the _GlobeAwareDefaultPawn_ class but also has an associated blueprint with additional functionality.

## New Dynamic Pawn

Create a new C++ class based on _GlobeAwareDefaultPawn_. The following functions are the overrides of the Unreal _DefaultPawn_ class:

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

I filled in the 

### Components

Add a _Camera_ component as a parent to the _CollisionComponent_.

### Functions

The following functions:  

* _SetMaxMoveSpeed_
* _SpeedLineTrace_
* _UpdatePawnSpeed_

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
  * Default Value: Curve_PawnMovement
* _bEnableDynamicSpeed_
  * Type: Boolean
  * Default Value: True
* _DynamicSpeedMinHeight_
  * Type: Float
  * Default Value: 2000.0

### Event Graph

Copy the event graph 

