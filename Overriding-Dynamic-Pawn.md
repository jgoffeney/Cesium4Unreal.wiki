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



