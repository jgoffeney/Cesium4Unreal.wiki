[[Back|Cesium Unreal Examples]]

## Description

The _CesiumSunSky_ is an Unreal Actor is that adds a Sun as a directional light and it is geospatially aware. In the C++ class the variables and functions are currently protected so to adjust them in code you will need to create a subclass and create your own public accessor functions.

## Setting Sun Light

### UpdateSun

The _CesiumSunSky::UpdateSun()_ function is required whenever you update any of the class's properties to actually update the sun's position.     

### TimeZone

Setting the time zone moves the sun to the corresponding longitude. In the editor the acceptable value ranges from -12 to 14.  The function below computes the time zone for a given longitude.   

```cpp
int timeZone = (int)floor((targetLongitudeDegrees + 7.5) / 15.0);
```

As mentioned above the time zone variable is protected in the class therefore 

### Direction

The sun by default points at the Unreal origin.        