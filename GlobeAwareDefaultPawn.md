[[Back|Cesium Classes]]

## Description

The Dynamic Pawn is a _GlobeAwareDefaultPawn_ (which is a _DefaultPawn_) and it is an Unreal _Pawn_ which moves in relation to the globe rather than in Cartesian coordinates. 

An Unreal _Pawn_ does not have a default movement component but a _DefaultPawn_ adds a spherical collision and built-in flying movement.

## Public Functions

### _GetViewRotation_ 

Combines the current controller and pawn rotations and transforms the result to Unreal world angles (yaw, pitch, roll).

### _GetBaseAimRotation_

Just calls _GetViewRotation_.

### _MoveForward_

Moves the pawn along its local Y axis by calling __moveAlongViewAxis_.

### _MoveRight_

Moves the pawn along its local X axis by calling __moveAlongViewAxis_.

### _MoveUp_World_

This first finds the surface normal vector of the pawn's location projected onto the globe. It then converts it from ECEF coordinates to Unreal coordinates and calls __moveAlongVector_.

## Private Functions

### __moveAlongVector_

It is essentially a wrapper for the _Pawn_ function _AddMovementInput_ which moves the _Pawn_ in the world space based on the supplied vector and scale value.  

### __moveAlongViewAxis_

Gets the current world rotation direction for this object, extracts the vector along a local axis, and calls __moveAlongVector_ with the direction vector and the movement value.      

## Movement

The _DefaultPawn_ adds flight functionality to a _Pawn_.  When you press a movement button it uses the _Pawn's_   

Basic movement is done with key pressed via the _Move_ functions which calls __moveAlongViewAxis_ and then __moveAlongVector_.  

### _Pawn.AddMovementInput_

### _UPawnMovementComponent.AddInputVector_

### _Pawn.Internal_AddMovementInput_

Adds the input vector to _ControlInputVector_ which is then processed. It does not directly apply a new location. 
     