[[Back|Cesium Classes]]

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
 
### Conversions

#### _Cartographic_

A simple struct to hold:

* _longitude_ in radians
* _latitude_ in radians
* _height_ in meters

#### _Ellipsoid_

The WGS84 Cesium _Ellipsoid_ is defined with the radii (6378137.0, 6378137.0, 6356752.3142451793).  On construction it initializes the following:

* _double _radii_: the tuple of the initial radii
* _double _radiiSquared_: the tuple of the initial radii squared
* _double _oneOverRadii_: the tuple of the reciprocals of the radii
* _double _oneOverRadiiSquared_:  the tuple of the reciprocals of the radii squared
* _double _centerToleranceSquared_: the value of 0.1

#### _GeoTransforms_

A basic class to perform geospatial coordinate transforms.  

* Initial Values
  * _Ellipsoid _ellipsoid_: the WGS84 ellipsoid
  * _glm:dvec3 _center_: the center coordinate as (0.0, 0.0, 0.0) or the provided origin 
  * _glm::dmat4 _georeferencedToEcef_: an identity matrix
  * _glm::dmat4 _ecefToGeoreferenced_: an identity matrix
  * _glm::dmat4 _ueAbsToEcef_: an identity matrix
  * _glm::dmat4 _ecefToUeAbs_: an identity matrix
* Updated Transforms


#### _GeoTransforms.TransformLongitudeLatitudeHeightToEcef_

##### _Ellipsoid::geodeticSurfaceNormal_

Find the normal vector from the center of the earth through the surface geospatial coordinate

* Inputs
  * _Cartographic_
* Function
  * _cosLatitude_ = cos(_Cartographic.latitude_)
  * glm::vec3
    * X: _cosLatitude_ * cos(_Cartographic.longitude_)
    * Y: _cosLatitude_ * sin(_Cartographic.longitude_)
    * Z: sin(_Cartographic.latitude_)
* Return
  * glm::dvec3 normalize(_vector_)

##### _Ellipsoid::cartographicToCartesian_

Convert the geospatial coordinates in radians / meters to Cartesian values

* Inputs
  * _Cartographic_
* Function
  * glm::dvec3 _n_ = geodeticSurfaceNormal(_Cartographic.longitude_, _Cartographic.latitude_, _Cartographic.height_) 
  * glm::dvec3 _k_ = Ellisoid.__radiiSquared_ * _n_
  * double _gamma_ = sqrt(dot(n, k))
  * k /= gamma
  * n*= _Cartographic.height_
* Return
  * glm::dvec3 k + n

#### _GeoTransforms::TransformEcefToUnreal_

* Inputs
  * glm::dvec3 origin
  * glm::dvec3 ecef
* Function
* Return

## Functions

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

### _ComputeEastNorthUpToUnreal_

Creates a rotation matrix to transform from the East-North-Up to Unreal     

### _PlaceGeoreferenceOriginHere_

Places the georeference origin at the camera's current location.  
