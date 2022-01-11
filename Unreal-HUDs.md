[[Back|Unreal Topics]]

## Description

This page describes setting up a HUD and updating text boxes with variable values.  This is the result of getting the base functionality to work and there are probably more correct ways to do this. 

## Creating HUD 

A HUD is generated as a user interface blueprint by adding a new component as _UserInterface->WidgetBlueprint_.  Double clicking on the created component will open the editor with _Designer_ and _Graph_ tabs.   

<img src="https://user-images.githubusercontent.com/10659547/148966577-033b69f9-673f-45c9-8ef0-a9a0b98839eb.png" alt="Create Blueprint" width="600"/>

For my use case I want to display the current longitude, latitude and altitude for the camera so I opened the editor and _Designer_ tab. I created 6 _Text_ elements of which half are used for the labels and the other half are used to display the values.  For each element I set the Anchor to be in the bottom right.  When the application resolution changes it maintains the positions relative to that corner.  

<img src="https://user-images.githubusercontent.com/10659547/148968613-1126c335-deb6-4ab9-bc07-91488936869c.png" alt="HUD Layout" width="800"/>

## Enabling HUD

The HUD object has to be enabled before it is displayed. Open the level blueprint from _Blueprints_ menu above the editor viewport and select the _Graph_.  Drag from the existing _Event BeginPlay_ node's Exec pin and add a _Create Widget_ node.  For the node's _Class_ set the HUD blueprint you created above.

From the _Create Widget_ node's output Exec pin and add an _Add To Viewport_ node and then connect the _Return_ pin to the _Target_ pin.  This is shown below.  Now when you run the project the widgets will show up.   

<img src="https://user-images.githubusercontent.com/10659547/148972678-03b4e01a-e669-477e-a96f-755cbb3b8343.png" alt="HUD Layout" width="800"/>

## Setting Element / Variable Bindings

### Source Variable

My source variable containing the values I want to display is an _FVector_ with the geospatial coordinates updated via the _Tick_ method.  

``` cpp
UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = Cesium)
FVector currentGeoLocation;
```

<img src="https://user-images.githubusercontent.com/10659547/148977800-f8ebc028-6e6e-4a32-ba33-1072db747fef.png" alt="HUD Layout" width="1000"/>
