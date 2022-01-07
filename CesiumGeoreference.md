[[Back|Cesium Unreal Examples]]

## Description

The _CesiumGeoreference_ object controls how the global (WGS84 ellipsoid) geospatial coordinates (longitude, latitude and altitude) are converted to Unreal x,y and z coordinates.  

## Usage

### _GetDefaultGeoreference_

Only a single instance is required for an application and the following statement will either get an existing instance of _CesiumGeoreference_ or create a new one if it does not exist.  The parameter is a _UObject_.   

```cpp
ACesiumGeoreference* geoReference = ACesiumGeoreference::GetDefaultGeoreference(this);
```