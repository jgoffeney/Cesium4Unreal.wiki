[[Back|Reference Links]]

## Source

* [Best Practices for Creating and Using Plugins](https://www.unrealengine.com/en-US/onlinelearning-courses/best-practices-for-creating-and-using-plugins)

## Prerequisites & Creating Code Projects

Goal of source is to create plugins for extending the editor. 

### Prerequisites

#### Required

* Unreal Engine 4
* Visual Studio or other IDE

#### Recommended

* Unreal Engine 4 Source Code
  * [Github](https://github.com/SuperHellCat/https-github.com-EpicGames-UnrealEngine)
* Refactoring Tools
* UnrealVS Extension

### Creating a Code Project

The course was designed around the 4.15 version of the engine so creating a project is a little different.  The gist is to create a blank C++ project without starter content.

### Project Structure

#### Directories

* Binaries
  * Compiled game libraries and debug database
* Config
  * Default configuration files (.ini)
* Content
 * Content asset packages
* Intermediate
  * Temporary files
* Saved
  * Runtime configuration files & log files
* Source  
  * C++ source code

#### Files

* {ProjectName}.uproject
  * Project descriptor file
  * JSON formatted file 
* {ProjectName}.sln
  * Visual Studio solution file
* {ProjectName}.Target.cs
  * Build target configuration for the game
* {ProjectName}.Editor.Target.cs 
  * Build target configuration for the editor
* {ProjectName}.Build.cs
  * Build rules and configuration
* {ProjectName}.cpp/.h
  * Main project module implementation

## Adding Code Plug-ins to Projects

Create a new blank plugin via the Plugin Wizard. The plugin will show up in the Plugin menu under _Project->Other_.  The code is within the _Plugins_ directory of the project. 

The file structure for the plugin and it has a similar structure to the overall project.  

### Directories

* Binaries 
  * Contains the compiled .dll file for the plugin.  
* Resources
  * Contains the pluging menu icon image

### Files

* {PluginName}.uplugin
  * The equivalent of the {ProjectName}.uproject file to describe the plugin. 

## Modules & Engine Structure

### Files Continued

Under {ProjectName}->Source is another directory called {ProjectName}.  That is because the project itself is generated as a module. The module format is repeated throughout Unreal Engine.  This structure was added for UE4.  

Under {ProjectName}->Plugins->{PluginName}->Source is similarly a directory named {PluginName} which contains _Public_ and _Private_ directories.  These are used to store code to expose the API for use by other modules and hide the implementation, respectively for the plugin. It is not necessary to expose any functionality.  

### Engine Structure

#### Module Types

Within the engine the modules are divided into the following types:

* Developer
  * For any application but only used during development
* Editor
  * For use in the Unreal Editor
* Runtime
  * For any application at any time
* ThirdParty
  * Code and libraries from external third parties

The editor modules are prohibited by the EULA to be included in any shipped games or apps. 

General bottom line is there is not a plugin API. Instead it is the same structure as the rest of Unreal. 

## Cloning GitHub Plugins & Text Asset Demo

Clone the example plugin from github into your projects plugins directory. After cloning the plugin then from within the Unreal editor go to _File->Refresh Visual Studio Project_ to update the solution.  Basically everything within the project folder will be included in the project if possible. 

A _TextAsset_ folder is now within the _Plugins_ folder of your project. 

* [Github](https://github.com/ue4plugins/TextAsset.git)

From Unreal compile the project. **NOTE:** in Unreal 4.6.2 I had an error in which _IPluginManager.h_ was not found within a file.  Replace the include with _#include "Interfaces/IPluginManager.h"_ and compile again. Also the Unreal Editor will not automatically detect a plugin loaded this way and instead requires a restart.

After restarting the plugin appears in the Plugin menu under _Project->Editor_.  From within the _Content Browser_ open the _Add/Import_ menu, scroll to _Miscellaneous_ and select _Text Asset_ to create a new TextAsset object which when you open you can save some text into it.  So this plugin as added new functionality to the editor. 

## Creating New Asset Types & Factories

Continuing with the TextAsset example, when looking at the code the TextAsset plugin contains two modules within its _Source_ directory as _TextAsset_ and _TextAssetEditor_. 

### Asset Types Overview

#### Common Tasks

* Declare the asset type's C++ class
  * This is the asset 
* Implement asset factories
  * This is how users create an instance of the asset
* Customize asset appearance in the Editor
  * Thumbnails, colors, detail customizations, filtering, categorization, etc.
* Asset-specific Content Browser
  * Right-click behavior
* Advanced: Custom asset editor UI
  * For complex asset types 

### Declaring Asset Type

Looking at _TextAsset.h_ the class is of type _UObject_.   Unreal has a C++ framework for reflection, introspection and garbage collection called the UObject Subsystem.   

By naming convention all UObject derived classes start with the letter _U_.  This is required.  If it is derived from Actor then it should start with an _A_ and all others start with _F_.

Things of interest in the code snippet:

* #include "UObject/Object.h"
  * Allows access to _UObject_
* TEXTASSET_API
  * Generated automatically to export the type _UTextAsset_ out of the module so it can be used in other modules
* UTextAsset
  * The class name with _U_ prepended to indicate it is from UObject
* UCLASS
  * A macro to tell the Unreal Build Tool (UBT) this is a UObject class that needs to be parsed to generate reflection code
  * The _BlueprintType_ parameter will cause the UBT to generate the code to expose it to the Blueprint system
* UPROPERTY
  * A macro to tell the UBT this is a variable that needs to be parsed to generate reflection code
  * The _BlueprintReadOnly_ parameter tells the UBT to expose the variable to Blueprint but only for reading (codewise). _EditAnywhere_ indicates the value is exposed for editing anywhere in the editor.   
* #include "TextAsset.generated.h"
  * When the Unreal Build Tool completes parsing the header then when it generates the reflection code it adds it to the header file. 
  * This has to be the final included file in the header 

```cpp
#include "Internationalization/Text.h"
#include "UObject/Object.h"
#include "UObject/ObjectMacros.h"

#include "TextAsset.generated.h"

/**
 * Implements an asset that can be used to store arbitrary text, such as notes
 * or documentation.
 */
UCLASS(BlueprintType, hidecategories=(Object))
class TEXTASSET_API UTextAsset
	: public UObject
{
	GENERATED_BODY()

public:

	/** Holds the stored text. */
	UPROPERTY(BlueprintReadOnly, EditAnywhere, Category="TextAsset")
	FText Text;
};
```

## Customizing Assets with Asset Actions

## Anatomy and Life Cycle of Modules

## Slate UI Framework & Widget Reflector

## Custom Asset Editors Code Exploration

