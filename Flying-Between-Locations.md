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

### Initial Location

Within _BeginPlay()_ I set the initial location from my first tile set with the top center point of the geospatial bounding volume with 500 meters added to the height.  The geospatial coordinates are converted to Unreal coordinates using the [[CesiumGeoreference]] object which can then be passed into th _SetActorLocationAndRotation_ method for the _DynamicPawn_ object.  **Note:** I have not gotten the initial pawn rotation to work correctly.

```cpp
_currentSourceIndex = 0;
glm::dvec3 sourceGeoLocation = _sources->GetSourceInfo(0)->GetUpperCenterGeoPoint();
currentGeoLocation = FVector(sourceGeoLocation.x, sourceGeoLocation.y, sourceGeoLocation.z);
		
sourceGeoLocation.z += 500.0;

glm::dvec3 startGridLocation = 
	geoReference->TransformLongitudeLatitudeHeightToUnreal(sourceGeoLocation);

FVector gridLocation(startGridLocation.x, startGridLocation.y, startGridLocation.z);
FRotator pawnRotation(0, -90, 0);
bool rotationSet = dynamicPawn->SetActorLocationAndRotation(gridLocation, pawnRotation);
geoReference->SetGeoreferenceOrigin(sourceGeoLocation);
```  

### MoveToSource

When the _Enter_ key is pressed the _MoveToSource_ function is called. I get the geospatial coordinates for the next source and then compute the bearing angle between the two just to move the camera direction to face the next source in transit.   The _FlyToLocationLongitudeLatitudeHeight_ method of the pawn will automatically start moving the camera along the path.

``` cpp
void ACesium3dTileApplication::MoveToSource(int sourceIndex) {
	if (sourceIndex < 0 || sourceIndex >= (int)_sources->Count()) {
		return;
	}

	glm::dvec3 targetGeoPoint = _sources->GetSourceInfo(sourceIndex)->GetUpperCenterGeoPoint();
	
	double bearing, distance;
	GeospatialFunctions::ComputeDistanceAndBearing(currentGeoLocation.X,
		currentGeoLocation.Y, targetGeoPoint.x, targetGeoPoint.y, distance, bearing);
	
	targetGeoPoint.z += 500;
	
	dynamicPawn->FlyToLocationLongitudeLatitudeHeight(targetGeoPoint, bearing, -30, false);
	geoReference->SetGeoreferenceOrigin(targetGeoPoint);
	
}
```

### Updating the Sun

To keep the [[CesiumSunSky]] illuminating the camera location then it is updated via the _Tick()_ function.  The Unreal location is read from the pawn and if converted to geospatial with the longitude used to compute the time zone.  If the time zone value has changed then it is the sun is updated.  This will keep the camera location illuminated during flight.    

```cpp
void ACesium3dTileApplication::Tick(float DeltaTime)
{
	Super::Tick(DeltaTime);

	FVector currentPawnLocation = dynamicPawn->GetActorLocation();
	glm::dvec3 gridLocation(currentPawnLocation.X, currentPawnLocation.Y, currentPawnLocation.Z);

	glm::dvec3 currentGeoLocationDvec3 = 
		geoReference->TransformUnrealToLongitudeLatitudeHeight(gridLocation);

	currentGeoLocation = FVector(currentGeoLocationDvec3.x, currentGeoLocationDvec3.y, 
		currentGeoLocationDvec3.z);

	int timeZone = (int)floor((currentGeoLocationDvec3.x + 7.5) / 15.0);

	if (timeZone != _currentTimeZone) {
		_sunSky->SetTimeZone(timeZone);
		_sunSky->UpdateSun();
	}
}
```