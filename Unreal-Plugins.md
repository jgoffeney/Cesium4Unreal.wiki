[[Back|Unreal Topics]]

This is a description of the steps for creating an Unreal GDAL Plugin for Windows. I use _PluginExample_ as the project name and _LibGDAL_ as the plugin name. 

## Creating a GDAL Plugin

### Windows's GDAL Libraries

The site [GIS Internals](https://www.gisinternals.com/release.php) has releases of binaries and libraries.  For your version of Visual Studio and architecture download the zip's containing the binaries and libraries. 

![GISInternals](https://user-images.githubusercontent.com/10659547/140567073-9db45ac8-c444-4fab-b0de-1946a6acb4ad.png)

The file ending with libs.zip contains static GDAL .lib files and headers and the other file contains GDAL .dll files.  

### Unreal

#### Project

Create a new project using the _Games_ Project Categories with a _Blank_ template and project settings of _C++_ and _No Starter Content_.  

![BaseProject](https://user-images.githubusercontent.com/10659547/140569375-a1b6ef8a-9101-4501-9dc0-f4aa2ef3604f.png)

The file _PluginExample.Build.cs_ is used by the Unreal Build Tool to generate the project and we will add the plugin reference to it.  

#### Plugins

* Add a new blank plugin
  * _Edit->Plugins_ and press _New Plugin_
  * Create a blank plugin by selecting the _Blank_ template

![PluginProject](https://user-images.githubusercontent.com/10659547/140571619-4ab1dd44-0833-4e07-a63a-cbe9da3cb0fc.png)

##### Add GDAL Files

* Add GDAL Library Files to the Plugin
  * Add a _ThirdParty_ directory to the _Plugins/Source_. 
  * Unzip the downloaded file ending with _lib.zip_ 
  * Copy the _include_ and _lib_ directories into the _ThirdParty_ directory.

![GdalLib](https://user-images.githubusercontent.com/10659547/140573022-56b98b1d-c7e5-4bcc-9da4-f6494da43b57.png)

* Add GDAL Binary files to the Plugin   
  * Unzip the other downloaded file of binaries 
  * Copy the contents of the _bin_ folder and paste into the _Plugins/LibGDAL/Binaries/Win64_ directory.

![GdalBin](https://user-images.githubusercontent.com/10659547/140575562-6117fe18-56ef-487d-9b72-6fcc6ec37fe0.png)

**Note:** at this point Visual Studio will not reflect the added files.

##### Update _LibGDAL.Build.cs_

Update the plugin's build rules file to find the GDAL include and static library files.

```cs
// Copyright Epic Games, Inc. All Rights Reserved.

using UnrealBuildTool;
using System.IO;

public class LibGDAL : ModuleRules
{
	public LibGDAL(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = ModuleRules.PCHUsageMode.UseExplicitOrSharedPCHs;

		// Add the GDAL header files		
		PublicIncludePaths.AddRange(
			new string[] {
				Path.Combine(ModuleDirectory, "../ThirdParty/include")
			}
			);

		// Add the GDAL static libraries
		string staticLibPath = Path.Combine(ModuleDirectory, "../ThirdParty/lib");
		string[] libraryFiles = Directory.GetFiles(staticLibPath, "*.lib", SearchOption.TopDirectoryOnly);
		PublicAdditionalLibraries.AddRange(libraryFiles);

		PrivateIncludePaths.AddRange(
			new string[] {
				// ... add other private include paths required here ...
			}
			);
			
		
		PublicDependencyModuleNames.AddRange(
			new string[]
			{
				"Core",
				// ... add other public dependencies that you statically link with here ...
			}
			);
			
		
		PrivateDependencyModuleNames.AddRange(
			new string[]
			{
				"CoreUObject",
				"Engine",
				"Slate",
				"SlateCore",
				// ... add private dependencies that you statically link with here ...	
			}
			);
		
		
		DynamicallyLoadedModuleNames.AddRange(
			new string[]
			{
				// ... add any modules that your module loads dynamically here ...
			}
			);
	}
}
```

##### Update _PluginExample.Build.cs_

Update the Unreal project build file to add the _LibGDAL_ plugin. 

```cs
// Copyright Epic Games, Inc. All Rights Reserved.

using UnrealBuildTool;

public class PluginExample : ModuleRules
{
	public PluginExample(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
	
		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "LibGDAL" });

		PrivateDependencyModuleNames.AddRange(new string[] {  });

		// Uncomment if you are using Slate UI
		// PrivateDependencyModuleNames.AddRange(new string[] { "Slate", "SlateCore" });
		
		// Uncomment if you are using online features
		// PrivateDependencyModuleNames.Add("OnlineSubsystem");

		// To include OnlineSubsystemSteam, add it to the plugins section in your uproject file with the Enabled attribute set to true
	}
}
```
## Testing

Within the Unreal Editor create a C++ object based on Pawn to test.    

### Current Error

```
[2021.11.05-21.54.39:334][280]CompilerResultsLog: Error:   GdalPawn.cpp.obj : error LNK2019: unresolved external symbol GDALAllRegister referenced in function "protected: virtual void __cdecl AGdalPawn::BeginPlay(void)" (?BeginPlay@AGdalPawn@@MEAAXXZ)
[2021.11.05-21.54.39:334][280]CompilerResultsLog: Error:   GdalPawn.cpp.obj : error LNK2019: unresolved external symbol GDALGetDriverCount referenced in function "protected: virtual void __cdecl AGdalPawn::BeginPlay(void)" (?BeginPlay@AGdalPawn@@MEAAXXZ)
[2021.11.05-21.54.39:334][280]CompilerResultsLog: Error:   C:\Users\Jason Goffeney\OneDrive\Documents\Unreal Projects\GdalPluginTest\PluginExample\Binaries\Win64\UE4Editor-PluginExample-5531.dll : fatal error LNK1120: 2 unresolved externals
```

## Troubleshooting

### Loading Error

![LoadError](https://user-images.githubusercontent.com/10659547/140069855-e6dbdb11-5ba4-4142-96b1-06bd37d0fea8.png)

When loading the Unreal project sometimes the error occurs with the text:

```There may be an operating system error, the module may not be properly set up, or a plugin which has been included into the build has not been turned on.```

To find the actual problem go to your project directory and go into _Saved/Logs_ and open the most recent log file.  My error indicates a DLL is missing 
and then follows with each directory where the loader is looking for it.
```
LogWindows: Failed to load 'C:/Users/Jason Goffeney/OneDrive/Documents/Unreal Projects/GdalPluginTest/GdalBlank2/Binaries/Win64/UE4Editor-GdalBlank2.dll' (GetLastError=126)
LogWindows:   Missing import: gdal303.dll
```

### Can't Find Headers

If you try to add a header file to one of your Unreal files such as a Pawn or Actor derived class but on compile it is not found then make sure you added your plugin to the project build file.  For my project _GdalBlank2_ I opened the file _GdalBlank2.Build.cs_ and to the _PublicDependenciesModuleNames_ array I added the name of my plugin _LibGDAL_.  Now the project and Visual Studio's Intellisense can locate the library headers I added to my plugin. 

```cs
using UnrealBuildTool;

public class GdalBlank2 : ModuleRules
{
	public GdalBlank2(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
	
		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "LibGDAL" });

		PrivateDependencyModuleNames.AddRange(new string[] {  });

		// Uncomment if you are using Slate UI
		// PrivateDependencyModuleNames.AddRange(new string[] { "Slate", "SlateCore" });
		
		// Uncomment if you are using online features
		// PrivateDependencyModuleNames.Add("OnlineSubsystem");

		// To include OnlineSubsystemSteam, add it to the plugins section in your uproject file with the Enabled attribute set to true
	}
}
```

## Third Party

### Naming

I find it useful to make sure the plugin name is distinct from the library name.  If you name your plugin _GDAL_ then the project will have a _GDAL.h_ file for the plugin while the actual GDAL source will have a "gdal.h" file.  It can get confusing which is why the plugin above is named _LibGDAL_. 
 