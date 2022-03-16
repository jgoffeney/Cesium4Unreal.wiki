[[Back|Unreal Topics]]

## Enabling C++17

The Cesium plugin uses C++17 features  

* [Source](https://skypjack.github.io/entt/md_docs_md_unreal.html)

### Example

For project _GdalPlugin_ update  the constructor within _GdalPlugin.Build.cs_ by replacing the existing _PCHUsage_ line with the following: 

```cpp
PCHUsage = PCHUsageMode.NoSharedPCHs;
PrivatePCHHeaderFile = "GdalPlugin.h";
CppStandard = CppStandardVersion.Cpp17;
```

## Pure Virtual Functions

Pure virtual functions in C++ seem to cause problems with the Unreal build system.  Provide a default implementation in a base class and override in your child class. 