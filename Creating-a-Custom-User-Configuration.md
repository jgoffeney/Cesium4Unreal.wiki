[[Back|Unreal Topics]]

## Description

Unreal Engine has a built in system for reading configuration / settings files.  Default _.ini_ files are generated automatically with a new project in the <_Your Project_>/Config directory.  Variable values can be added to these files and then loaded directly to a class at runtime. However these files are not accessible when a package is generated (I think).  But custom files can be created. 

## References

* [HOW TO CREATE A CUSTOM SETTINGS.INI IN UNREAL ENGINE 4](https://pixelsapiens.com/how-to-create-a-custom-settings-ini-in-unreal-engine-4/)
* [UE4 and C++, UPROPERTY (Config, GlobalConfig)](https://www.youtube.com/watch?v=QQH0y_5NU3Y)
* [UE4 Configuration Files](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/ConfigurationFiles/)

## Example

For my use case I wanted to load the base 

### Class Header

To use the automatic system then the class needs to be derived from a Unity class with the UCLASS macro.  To identify the 

```cpp
UCLASS(Config=CesiumStarter)  
class CESIUMCPPSTARTER_API ATileLoader : public AActor
{
	GENERATED_BODY()
	
public:	
	/// <summary>
	/// The base directory containing directories of different tile3d tilesets. 
	/// </summary>
	UPROPERTY(Config)
	FString baseDirectory;  

	/// <summary>
	/// Constructor
	/// </summary>
	ATileLoader();
```

### .ini







## Deployment