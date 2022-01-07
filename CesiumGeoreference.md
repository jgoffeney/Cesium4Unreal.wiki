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

