[[Back|Unreal Topics]]

## References

* [Creating Procedural Meshes](https://www.orfeasel.com/creating-procedural-meshes/)

## Raster Mesh Generation

### _project.build.cs_

For my project build file I enabled C++ 17 and to the project _PublicDependencyModuleNames_ I added my GDAL plugin, the Cesium plugin and the ProceduralMeshComponent module.

``` c++
// Copyright Epic Games, Inc. All Rights Reserved.

using UnrealBuildTool;

public class GdalPlugin : ModuleRules
{
	public GdalPlugin(ReadOnlyTargetRules Target) : base(Target)
	{
		//Previous
		//PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

		PCHUsage = PCHUsageMode.NoSharedPCHs;
		PrivatePCHHeaderFile = "GdalPlugin.h";
		CppStandard = CppStandardVersion.Cpp17;

		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", 
			"LibGDAL", "CesiumRuntime", "ProceduralMeshComponent" });

		PrivateDependencyModuleNames.AddRange(new string[] { });

		PrivateIncludePaths.AddRange(
			new string[] {
				"GdalPlugin",
				// ... add other private include paths required here ...
			}
		);
		
	}
}
```

