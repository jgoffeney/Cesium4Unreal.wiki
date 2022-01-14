[[Back|Unreal Topics]]

## C++

To setup an event in C++:
 
* Use an Unreal macro to declare a delegate function
* Define a variable of the declared delegate function type
* Call the _Broadcast_ method of the variable

### Declaring a Delegate Function

* [Unreal Delegates](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/Delegates/)

Unreal has a set of macros to declare a delegate function. A separate macro exists for the number of variables in the signature of the function (up to 8). The first parameter is the delegate function name which has to start with an _F_. Then for each function variable add the parameter data type followed by the variable name. 

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE(FDelegateFunctionName0);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FDelegateFunctionName1, <dataType>, <variableName>);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FDelegateFunctionName2, <dataType>, <variableName>, <dataType>, <variableName>);
```

#### Example

The macros have to added after the final _#include_ and before the class definition.  

```cpp
#include "MainActor.generated.h"

DECLARE_DYNAMIC_MULTICAST_DELEGATE(FMyDelegateFunction0);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FMyDelegateFunction1, int, variableA);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FMyDelegateFunction1, int, variableA, bool, variableB);

UCLASS(Config = CesiumStarter)
class UNREALGEOSPATIAL_API AMainActor : public AActor
{
	GENERATED_BODY()
	
public:	
```

### Defining a Variable

The "event" functions are declared like variables with the _UPROPERTY_ macro with the _BlueprintCallable_ and _BlueprintAssignable_ to access them in the blueprint.  

```cpp
UCLASS(Config = CesiumStarter)
class UNREALGEOSPATIAL_API AMainActor : public AActor
{
	GENERATED_BODY()
	
public:	
    UPROPERTY(BlueprintCallable, BlueprintAssignable, Category = "Event Dispatchers")
    FMyDelegateFunction0 OnDelegateFunction0;

    UPROPERTY(BlueprintCallable, BlueprintAssignable, Category = "Event Dispatchers")
    FMyDelegateFunction1 OnDelegateFunction1;

    UPROPERTY(BlueprintCallable, BlueprintAssignable, Category = "Event Dispatchers")
    FMyDelegateFunction2 OnDelegateFunction2;
```

### Fire the Event



```cpp
// Unreal Includes
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"

// Cesium Includes
#include "GlobeAwareDefaultPawn.h"
#include "CesiumGeoreference.h"

#include "Tile3DSources.h"

#include "MainActor.generated.h"

DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnTimeZoneUpdate, int, timeZone);

UCLASS(Config = CesiumStarter)
class UNREALGEOSPATIAL_API AMainActor : public AActor
{
	GENERATED_BODY()
	
public:	
```

