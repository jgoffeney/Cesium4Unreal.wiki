[[Back|Udemy: Unreal Engine C   The Ultimate Game Developer Course]]

## The Pawn Class

A _Pawn_ is an _Actor_ that can be possessed and receive control input.  

For this project an object Critter of type _Pawn_ is created. Within the constructor the _RootComponent_ is initialized as a _USceneComponent_. Then a _UStaticMeshComponent_ is instantiated and attached to the root component.  Then a camera component is added with location and rotation set relative to the root. 

The Critter class is converted into a blueprint but when added to the scene it doesn't do anything because the player is still attached to the default scene camera. The GameModeBase class is converted into the blueprint _CritterGameMode_BP_ and within it is the property _Default Pawn Class_ which is use to select which _Pawn_ the player is attached to.  By setting the value to to _Critter_BP_ it still does not work correctly. Within the Critter constructor set _AutoPossessPlayer_ to the value of _EAutoReceiveInput::Player0_.  Finally within the editor in _Settings->World Settings->DefaultGameMode_ change it to _CritterGameMode_BP_.  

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

## Pawn Movement Component

## Pawn Camera Rotation

## Environmental Assets