[[Back|Udemy: Unreal Engine C   The Ultimate Game Developer Course]]

## Actors and Actor Components

### Issue

The first step is trying to create a new C++ Actor class.  If you try to add a new directory to the path and then create the class then the files will be inside the new directory but the rather than the .cpp file having _#include "MyHeader.h"_ it has _#include "NewDirectory/MyHeader.h"_ and a compile error occurs.  Remove the extra directory and then it is fine. 

### Actor

An Actor object has _BeginPlay()_ and _Tick()_ functions.  It is also automatically blueprintable because it inherits it from the _Actor_ class.


## Position Vectors

## The FVector

## Intro to Collision

## Sweeping

## Local vs World Offset

## Force and Torque

## Random Numbers

## The Sine Function

## Deleting Classes