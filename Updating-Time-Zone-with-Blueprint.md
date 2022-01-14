[[Back|Cpp Project]]

## Description

The _CesiumSunSky_ is mainly accessible as a blueprint class and this describes how to update the time zone based on the longitude position of the camera.  It relies on using Unreal [[events and delegates]].  

## Cpp 

In the _MainActor_ C++ class define the macro and declare the event  

### Macro

Declare a one parameter delegate named _FOnTimeZoneUpdate_ with an integer variable named _timeZone_. 

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnTimeZoneUpdate, int, timeZone);
```

### Event

Declare the event for the delegate _FOnTimeZoneUpdate_.

```cpp
UPROPERTY(BlueprintCallable, BlueprintAssignable, Category = "Event Dispatchers")
    FOnTimeZoneUpdate OnTimeZoneChanged;
```

## Blueprint



This blueprint shows the binding of the delegate function _OnTimeZoneChanged_ and updates the _CesiumSunSky_ instance time zone.  


* From the _MainActor_ class object create a blueprint object as _MainActor_BP_ and add it to the scene. 
* Make the _CesiumSunSky_ accessible to the _MainActor_BP_.
  * Open the _MainActor_ blueprint and under _Components->Variables_ add a new variable called _SunSky_ of type _Cesium Sun Sky_ and click the eye open to make it public.
  * Go back to the main editor and select the _MainActor_BP_.  Under _Details->Default->Sun Sky_ and set the _CesiumSunSky_ instance for its value.  
      

![UpdateSunSkyTimeZone](https://user-images.githubusercontent.com/10659547/149591628-791e71db-d881-4ab4-972c-e594efe9526a.png)