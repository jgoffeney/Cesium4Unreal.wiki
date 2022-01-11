[[Back|Unreal Topics]]

## Description

This page describes setting up a HUD and updating text boxes with variable values.  

## Creating HUD 

A HUD is generated as a user interface blueprint by adding a new component as _UserInterface->WidgetBlueprint_.  Double clicking on the created component will open the editor with _Designer_ and _Graph_ tabs.   

<img src="https://user-images.githubusercontent.com/10659547/148966577-033b69f9-673f-45c9-8ef0-a9a0b98839eb.png" alt="Create Blueprint" width="600"/>

For my use case I want to display the current longitude, latitude and altitude for the camera so I opened the editor and _Designer_ tab. I created 6 _Text_ elements of which half are used for the labels and the other half are used to display the values.   

<img src="https://user-images.githubusercontent.com/10659547/148968613-1126c335-deb6-4ab9-bc07-91488936869c.png" alt="HUD Layout" width="800"/>

### Source Variable

My source variable is an _FVector_ with the geospatial coordinates updated via the _Tick_ method.  

``` cpp
UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = Cesium)
FVector currentGeoLocation;
```

## Enabling HUD

The HUD object has to be instantiated.

<img src="https://user-images.githubusercontent.com/10659547/148972678-03b4e01a-e669-477e-a96f-755cbb3b8343.png" alt="HUD Layout" width="800"/>

