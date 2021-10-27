[[Back|Udemy: Unreal Engine C   The Ultimate Game Developer Course]]

## The Pawn Class

A _Pawn_ is an _Actor_ that can be possessed and receive control input.  

For this project an object Critter of type _Pawn_ is created. 

### Constructor

Within the constructor the _RootComponent_ is initialized as a _USceneComponent_. Then a _UStaticMeshComponent_ is instantiated and attached to the root component. 

```cpp
// Sets default values
ACritter::ACritter()
{
 	// Set this pawn to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

	RootComponent = CreateDefaultSubobject<USceneComponent>(TEXT("RootComponent"));
	meshComponent = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComponent"));
	meshComponent->SetupAttachment(GetRootComponent());

	cameraComponent = CreateDefaultSubobject<UCameraComponent>(TEXT("CameraComponent"));
	cameraComponent->SetupAttachment(GetRootComponent());

}
```

## Pawn Movement Input

## Pawn Movement Component

## Pawn Camera Rotation

## Environmental Assets