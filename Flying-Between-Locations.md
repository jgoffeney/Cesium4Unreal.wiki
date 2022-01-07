[[Back|Cesium Unreal Examples]]

## Description

This page describes the basics for moving the _DynamicPawn_ between locations on the globe.  On initialization I read the geospatial bounds for each tile set to use as the fly-to point. When pressing return the pawn flies to the next location.    

## Reading the Target Points

The geospatial target coordinates are [[read from the JSON source files|Reading Tile3d Attributes]] and are stored in an array.  

## Moving to Location

### Setting Up Inputs 

Go to _Edit->Settings->Engine->Input_ and add a new _ActionMapping_.  I set up one for the _Enter_ key and named it _NextSource_.  

![EngineInputs](https://user-images.githubusercontent.com/10659547/148582597-16d31c59-2d0a-4851-849c-4f76370325ac.png)

To listen for the keypress the _Actor_ method _SetupMyPlayerInputComponent_ is implemented and within the body the keypress action is mapped to the listener function.  

```cpp
// Called to bind functionality to input
void SetupMyPlayerInputComponent(UInputComponent* myInputComponent);
```

```cpp
void ACesium3dTileApplication::SetupMyPlayerInputComponent(UInputComponent* myInputComponent) {
    myInputComponent->BindAction("NextSource", IE_Pressed, this, &ACesium3dTileApplication::MoveToNextSource);
}
```