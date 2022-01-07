[[Back|Cesium Unreal Examples]]

## Description

## Reading JSON File

### <ProjectName>.Build.cs

To add JSON support add the _Json_ and _JsonUtilities_ modules to the project build file. 

```cs
using UnrealBuildTool;

public class CesiumCppStarter : ModuleRules
{
	public CesiumCppStarter(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
	
		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", 
			"CesiumRuntime", "Json", "JsonUtilities", "HTTP" });

		PrivateDependencyModuleNames.AddRange(new string[] {  });

		CppStandard = CppStandardVersion.Cpp17;
	}
}
```

