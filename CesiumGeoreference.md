[[Back|Cesium Unreal Examples]]

## Description

The _CesiumGeoreference_ object controls how the global (WGS84 ellipsoid) geospatial coordinates (longitude, latitude and altitude) are converted to Unreal x,y and z coordinates.  Note the geospatial coordinates are absolute with respect to a global position while the Unreal origin (0,0,0) can be altered.     

## Usage

### _GetDefaultGeoreference_

Only a single instance is required for an application and the following statement will either get an existing instance of _CesiumGeoreference_ or create a new one if it does not exist.  The parameter is a _UObject_.   

```cpp
ACesiumGeoreference* geoReference = ACesiumGeoreference::GetDefaultGeoreference(this);
```

### _SetGeoreferenceOrigin_ 

Takes a geospatial coordinate and moves the globe to set the Unreal origin to its location.  It can be useful for accuracy to work near the Unreal origin rather than keeping the origin static and working millions of kilometers away. 

### _TransformLongitudeLatitudeHeightToUnreal_

Converts a vector of longitude, latitude and height to the Unreal x,y,z coordinates. 

### _TransformUnrealToLongitudeLatitudeHeight_

Converts a vector of Unreal x,y,z coordinates to longitude, latitude and height. 

## Description

It is an Actor that handles mapping of the geospatial coordinates to the Unreal Engine level coordinates based on the ECEF coordinate system.  It is passed into other Cesium _Actor_ classes like _DynamicPawn_ and _Cesium3DTileset_. 

### Coordinate Systems

* [MathWorks](https://www.mathworks.com/help/map/choose-a-3-d-coordinate-system.html)

#### East-North-Up (ENU) Coordinates

The ENU coordinate system uses Cartesian coordinates where the origin is defined by geodetic coordinates (latitude, longitude, height).  The geodetic height is the distance from the point to the surface of the ellipsoid. The east and north axes are aligned with the latitude parallel and longitude meridian and Up is in meters along a normal on the ellipsoid. 

#### Earth-Centered Earth-Fixed (ECEF) Coordinates

The ECEF coordinate system is a Cartesian system in meters where the origin is the center of the ellipsoid.  The X axis passes through latitude and longitude coords of (0,0) and the Y coords of (0, 90).  The Z axis passes through the north pole.  

#### Unreal Coordinates

The [Unreal coordinate system](https://www.techarthub.com/a-practical-guide-to-unreal-engine-4s-coordinate-system/) is a Cartesian system that is unique among 3D systems in that it is a left hand / Z up system. It uses centimeters as the unit. 
 
## Functions

### _ComputeEastNorthUpToUnreal_

Creates a rotation matrix to transform from the East-North-Up to Unreal     

### _PlaceGeoreferenceOriginHere_

Places the georeference origin at the camera's current location.  
