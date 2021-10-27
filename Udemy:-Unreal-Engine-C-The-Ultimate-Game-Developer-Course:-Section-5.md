[[Back|Udemy: Unreal Engine C   The Ultimate Game Developer Course]]

## The Pawn Class

A _Pawn_ is an _Actor_ that can be possessed and receive control input.  

For this project an object Critter of type _Pawn_ is created. Within the constructor the _RootComponent_ is initialized as a _USceneComponent_. Then a _UStaticMeshComponent_ is instantiated and attached to the root component.  Then a camera component is added with location and rotation set relative to the root. 

The Critter class is converted into a blueprint but when added to the scene it doesn't do anything because the player is still attached to the default scene camera. The GameModeBase class is converted into the blueprint _CritterGameMode_BP_ and within it is the property _Default Pawn Class_ which is use to select which _Pawn_ the player is attached to.  By setting the value to to _Critter_BP_ it still does not work correctly. Within the Critter constructor set _AutoPossessPlayer_ to the value of _EAutoReceiveInput::Player0_.  Finally within the editor in _Settings->World Settings->DefaultGameMode_ change it to _CritterGameMode_BP_.  **Note:** the new pawn object does not have any built in movement so when you hit play your view is within the camera but stuck in place. 

### Constructor

```cpp
ACritter::ACritter()
{
 	// Set this pawn to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

	RootComponent = CreateDefaultSubobject<USceneComponent>(TEXT("RootComponent"));
	meshComponent = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComponent"));
	meshComponent->SetupAttachment(GetRootComponent());

	cameraComponent = CreateDefaultSubobject<UCameraComponent>(TEXT("CameraComponent"));
	cameraComponent->SetupAttachment(GetRootComponent());
	cameraComponent->SetRelativeLocation(FVector(-300, 0, 300));
	cameraComponent->SetRelativeRotation(FRotator(-45, 0, 0));

        AutoPossessPlayer = EAutoReceiveInput::Player0;
}
``` 

## Pawn Movement Input

Go to _Project Settings->Engine->Input->Bindings_ to see _Action Mappings_ and _Axis Mappings_.  _Action Mappings_ define things like key presses and release. _Axis Mappings_ are more continuous and like Tick functions to monitor input status (like 1 for pressed and 0 when not pressed) but also things like a range of values for touch sensitivity or thumb stick positions. 

We are creating axis mappings and a new one is created by pressing the '+'.  You can set a name and then specify the input source (keyboard) and specific input (key).  This can be done multiple times. The scale value next to the input specifies how the value is applied.  This means you can use the same binding but with positive and negative scales to to map forward and backward movement (or left and right).  

Essentially the setting above defines a global event which can then be listened for and processed within our code.  The 'W' key gets pressed and a MoveForward event is generated.  It is up to the code to convert that into actual forward movement. 

The Pawn function _SetupPlayerInputComponent_ is where you take the mapping defined above and tell the class what to do with it. You have to define listener functions (regular functions to treat as delegates but really just passed as pointers). 

### First pass

This version has a velocity vector that is used to update the position based on the last position within _Tick_.  The value _DeltaTime_ is used to ensure the same amount of velocity change independent of framerate (low frame rate = high delta time and opposite is true).   

```cpp
// Called every frame
void ACritter::Tick(float DeltaTime)
{
	Super::Tick(DeltaTime);

	FVector updatedLocation = GetActorLocation() + currentVelocity * DeltaTime;

	SetActorLocation(updatedLocation);
}

// Called to bind functionality to input
void ACritter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
	Super::SetupPlayerInputComponent(PlayerInputComponent);

	PlayerInputComponent->BindAxis(TEXT("MoveForward"), this, &ACritter::_moveForward);
	PlayerInputComponent->BindAxis(TEXT("MoveRight"), this, &ACritter::_moveRight);
}

void ACritter::_moveForward(float value) {
	currentVelocity.X += FMath::Clamp(value, -1.0f, 1.0f) * maxSpeed;
}

void ACritter::_moveRight(float value) {
	currentVelocity.Y += FMath::Clamp(value, -1.0f, 1.0f) * maxSpeed;
}
```

## Pawn Movement Component

## Pawn Camera Rotation

## Environmental Assets