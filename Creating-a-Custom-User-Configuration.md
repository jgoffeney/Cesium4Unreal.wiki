[[Back|Unreal Topics]]

## Description

Unreal Engine has a built in system for reading configuration / settings files.  Default _.ini_ files are generated automatically with a new project in the <_Your Project_>/Config directory.  Variable values can be added to these files and then loaded directly to a class at runtime. However these files are not accessible when a package is generated (I think).  But custom files can be created. 

## References

* [HOW TO CREATE A CUSTOM SETTINGS.INI IN UNREAL ENGINE 4](https://pixelsapiens.com/how-to-create-a-custom-settings-ini-in-unreal-engine-4/)
* [UE4 and C++, UPROPERTY (Config, GlobalConfig)](https://www.youtube.com/watch?v=QQH0y_5NU3Y)
* [UE4 Configuration Files](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/ConfigurationFiles/)

## Example

For my use case I wanted to load the base 

### Ini File Locations

#### Default Files

The project's default setting file are located in the directory <_Project Name_>/Config/ as:

* DefaultEditor.ini
* DefaultEngine.ini
* DefaultGame.ini
* DefaultInput.ini 

Changes to these files are done during development and are baked into the final package. 

#### Custom Files

Custom settings files can be created and are located in similar locations for the project and the package. 

* Project Custom Settings
  * <_Project Name_>/Saved/Config/<_Platform_>/
* Package Custom Settings
  * <_Package Name_>/<_Platform_NoEditor>/<_Project Name_>/Saved/Config/<_Platform_NoEditor>

### Class Header

#### Class Macro

To use the automatic system then the class needs to be derived from a Unity class with the UCLASS macro.  To specify the file name the _Config_ parameter is used.  For the default files you discard the _Default_ from the file name.  For example to access the _DefaultGame.ini_ settings use the macro _UCLASS(Config=Game)_.  For a custom file use the name of the file.  In the example below my custom file is _CesiumStarter.ini_.     

#### Variables

To automatically load a variable value the variable has to be declared with a __UPROPERTY_ macro  with the parameter _Config_ (the other UPROPERTY_ parameters can also be included as well). 

#### Example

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

```
[/Script/CesiumCppStarter.TileLoader]
baseDirectory=K:/jason.goffeney/Data/3dTiles
```





## Deployment