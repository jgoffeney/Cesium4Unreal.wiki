[[Back|Udemy: Unreal Engine C   The Ultimate Game Developer Course]]

## Actors and Actor Components

### Issue

The first step is trying to create a new C++ Actor class.  If you try to add a new directory to the path and then create the class then the files will be inside the new directory but the rather than the .cpp file having _#include "MyHeader.h"_ it has _#include "NewDirectory/MyHeader.h"_ and a compile error occurs.  Remove the extra directory and then it is fine. 

### Actor

An Actor object has _BeginPlay()_ and _Tick()_ functions.  It is also automatically blueprintable because it inherits it from the _Actor_ class.

### Components

A Component is a UObject designed to be a sub-object within Actors. This allows parts of actors to be swapped to alter its functionality.  

#### Scene Component

Each actor starts with a _DefaultSceneRoot_ which is a scene component.  It has a transform but not much else.  The scene root is a container for the other components.  The _DefaultSceneRoot_ can't be deleted but it is easily replaced by dragging another component on to it (and not just another scene component). If the replacement component is deleted then it is replaced by a new _DefaultSceneRoot_.  Essentially an actor is required to have a component with a transform to set translation, rotation and scale.  

#### Primitive Component

Primitive components are actor components like meshes, colliders and audio. 

##### Adding a new Component via C++

To give an actor a static mesh you add the following to the header to make the mesh available within the various Unreal systems.  

```cpp
UPROPERTY(VisibleAnywhere, Category="ActorMeshComponents")
UStaticMeshComponent* staticMesh;
```

Then in the source class constructor:

```cpp
staticMesh = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("CustomStaticMesh"));
``` 

Note when constructing Unreal objects you need to use special creation methods and not just _new_.

## Position Vectors

## The FVector

## Intro to Collision

## Sweeping

## Local vs World Offset

## Force and Torque

## Random Numbers

## The Sine Function

## Deleting Classes