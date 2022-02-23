[[Back|Home]]

## DynamicPawn

### Description

The Dynamic Pawn is a _GlobeAwareDefaultPawn_ (which is a _DefaultPawn_) and it is an Unreal _Pawn_ which moves in relation to the globe rather than in Cartesian coordinates. 

### Functions

#### _GetViewRotation_ 

#### _GetBaseAimRotation_

#### _GetViewRotation_

#### _MoveForward_

#### _MoveRight_

#### _MoveUp_World_

## CesiumGeoreference

### Description

It is an Actor that handles mapping of the geospatial coordinates to the Unreal Engine level coordinates based on the ECEF coordinate system.  It is passed into other Cesium _Actor_ classes like _DynamicPawn_ and _Cesium3DTileset_. 

#### Coordinate Systems

##### East-North-Up (ENU) 

The ENU coordinate system uses Cartesian coordinates where the origin is defined by geodetic coordinates (latitude, longitude, height).  The east and north axes are aligned with the latitude parallel and longitude meridian and Up is along a normal on the ellipsoid. 

* [MathWorks](https://www.mathworks.com/help/map/choose-a-3-d-coordinate-system.html#:~:text=An%20east%2Dnorth%2Dup%20(,lat0%2Clon0%2Ch0).&text=The%20positive%20xEast%2Daxis%20points,parallel%20of%20latitude%20containing%20lat0.)

### Functions

#### _ComputeEastNorthUpToUnreal_

Creates a rotation matrix to transform from the East-North-Up to Unreal     


## CesiumSunSky

### Description
  
The general light model for the sun.  

## Cesium3DTileset
  
### Description


