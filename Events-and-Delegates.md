[[Back|Unreal Topics]]

## C++

To setup an event in C++:
 
* Use an Unreal macro to declare a delegate function
* Define a variable of the declared delegate function type
* Call the _Broadcast_ method of the variable

### Declaring a Delegate Function

* [Unreal Delegates](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/Delegates/)

Unreal has a set of macros to declare a delegate function. A separate macro exists for the number of variables in the signature of the function (up to 8). The first parameter is the delegate function name which has to start with an _F_. Then for each function variable add the parameter data type followed by the variable name.  The variable names are what will appear in the blueprint for the event when it is listened for. 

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
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FMyDelegateFunction2, int, variableA, bool, variableB);

UCLASS(Config = CesiumStarter)
class UNREALGEOSPATIAL_API AMainActor : public AActor
{
	GENERATED_BODY()
	
public:	
```

### Defining a Variable

The "event" functions are declared like variables with the _UPROPERTY_ macro with the _BlueprintCallable_ and _BlueprintAssignable_ to access them in the blueprint.  

#### Example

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

Events defined by Unreal delegates have a _Broadcast_ method which takes the delegate variable values as parameters. 

#### Example

These sample functions contain the sample event functions and calling them fire the event to broadcast the values.  

```cpp
void AMainActor::FireEvent0(){
  OnDelegateFunction0.Broadcast();
}

void AMainActor::FireEvent1(){
  int value1 = 255;
  OnDelegateFunction0.Broadcast(value1);
}

void AMainActor::FireEvent2(){
  int value1 = 300;
  bool value2 = false;
  OnDelegateFunction0.Broadcast(value1, value2);
}
```

## Blueprint

Like any event you have to first bind it which you can do within the blueprint. On the class's blueprint _Event Graph_ you can drag from the _Event BeginPlay_ exec pin and add search on the event function name and select the version with _Bind Event to_ included (for _OnDelegateFunction0_ add _Bind To On Delegate Function 0_).  From the _Event_ input add a _Custom Event_ node which will automatically create output pins for the event variables. Use the _Custom Event_ exec pin to create the event handler nodes. 

### Example

This example shows the three events bound with the _BeginPlay_ event in turn and printing the values passed into each to the screen. 

![BlueprintDelegateEventExample](https://user-images.githubusercontent.com/10659547/149588198-af4f0e94-c12d-44e7-8664-ab9ff14db968.png)
