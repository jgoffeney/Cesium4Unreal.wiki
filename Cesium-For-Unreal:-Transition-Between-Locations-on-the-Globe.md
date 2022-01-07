[[Back|Cesium Unreal Examples]]

## Transition Between Locations on the Globe

Tutorial for smoothly flying between two locations. 

### Source

* [Transition Between Locations on the Globe](https://cesium.com/learn/unreal/unreal-flyto/)

### Description

#### Create A Level

* Create a default level: [[Quickstart|Cesium For Unreal: Quickstart]].
  * It should have a _CesiumGeoReference_ and a _DynamicPawn_.  
  
#### CesiumSunSky

The _CesiumSunSky_ object creates a light (the sun) and controls its position via the time zone and time of day.  However, at the time of this writing, within C++ the accessor functions / variables are not directly accessible.  So you need to create a sub class to expose the variable of interest.  Whenever the properties of the CesiumSunSky are changed then follow it by calling its _UpdateSun()_ function. 

* **MyCesiumSunSky.h**

```cpp
#pragma once

#include "CoreMinimal.h"
#include "CesiumSunSky.h"
#include "MyCesiumSunSky.generated.h"

/**
 * 
 */
UCLASS()
class CESIUMCPPSTARTER_API AMyCesiumSunSky : public ACesiumSunSky
{
	GENERATED_BODY()

public:
	
	AMyCesiumSunSky();
	
	void SetTimeZone(int timeZone);
};

```

* **MyCesiumSunSky.cpp**

```cpp
#include "MyCesiumSunSky.h"

AMyCesiumSunSky::AMyCesiumSunSky() {

}

void AMyCesiumSunSky::SetTimeZone(int timeZone) {
	TimeZone = timeZone;
}
```

* Updating Time Zone

```cpp
int timeZone = (int)floor((targetLonDegrees + 7.5) / 15.0);
_sunSky->SetTimeZone(timeZone);
_sunSky->UpdateSun();
```

#### FlyingToLocation

The 


 
