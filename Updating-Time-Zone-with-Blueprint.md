[[Back|Cpp Project]]

## Description

The _CesiumSunSky_ is mainly accessible as a blueprint class and this describes how to update the time zone based on the longitude position of the camera.  It relies on using Unreal [[events and delegates]].  

## Cpp 

In the _MainActor_ C++ class define the macro and declare the event.  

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

### Broadcast

During the _Tick_ function the time zone is computed from the Longitude value and if is different than the previous value the new value is broadcast out. 

```cpp
OnTimeZoneChanged.Broadcast(timeZone);
```

## Blueprint

This blueprint shows the binding of the delegate function _OnTimeZoneChanged_ and updates the _CesiumSunSky_ instance time zone.  

* From the _MainActor_ class object create a blueprint object as _MainActor_BP_ and add it to the scene. 
* Make the _CesiumSunSky_ accessible to the _MainActor_BP_.
  * Open the _MainActor_ blueprint and under _MyBlueprint->Variables_ add a new variable called _SunSky_ of type _Cesium Sun Sky_ and click the eye open to make it public.
  * Go back to the main editor and select the _MainActor_BP_.  Under _Details->Default->Sun Sky_ and set the _CesiumSunSky_ instance for its value.  
* Create the time zone update graph
  * Back in the blueprint from the _Event BeginPlay_ create a _Bind Event On Time Zone Changed _ node and from its _Event_ input create a _Custom Event_.
  * Create a _Get Sun Sky_ node by right clicking on the graph.             
    * From the _SunSky_ output create a _Set Time Zone_ node and connect the _Custom Event_ exec and _Time Zone_ pins.
    * Also from the _SunSky_ output create an _UpdateSun_ node and connect its input exec pin to the output pin of the _Set Time Zone_ node.  Calling _UpdateSun_ is required to change the position of the sun.
      
![UpdateSunSkyTimeZone](https://user-images.githubusercontent.com/10659547/149591628-791e71db-d881-4ab4-972c-e594efe9526a.png)