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

* [MathWorks](https://www.mathworks.com/help/map/choose-a-3-d-coordinate-system.html)

##### East-North-Up (ENU) Coordinates

The ENU coordinate system uses Cartesian coordinates where the origin is defined by geodetic coordinates (latitude, longitude, height).  The geodetic height is the distance from the point to the surface of the ellipsoid. The east and north axes are aligned with the latitude parallel and longitude meridian and Up is in meters along a normal on the ellipsoid. 

##### Earth-Centered Earth-Fixed (ECEF) Coordinates

The ECEF coordinate system is a Cartesian system in meters where the origin is the center of the ellipsoid.  The X axis passes through latitude and longitude coords of (0,0) and the Y coords of (0, 90).  The Z axis passes through the north pole.  

##### Unreal Coordinates

The [Unreal coordinate system](https://www.techarthub.com/a-practical-guide-to-unreal-engine-4s-coordinate-system/) is a Cartesian system that is unique among 3D systems in that it is a left hand / Z up system. It uses centimeters as the unit. 
 

### Functions

#### _ComputeEastNorthUpToUnreal_

Creates a rotation matrix to transform from the East-North-Up to Unreal     

#### _PlaceGeoreferenceOriginHere_

Places the georeference origin at the camera's current location.  

## CesiumSunSky

### Description
  
The general light model for the sun.  

## Cesium3DTileset
  
### Description


