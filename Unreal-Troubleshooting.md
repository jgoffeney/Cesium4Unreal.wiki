[[Back|Unreal Topics]]

## C++

### FindComponent

If you are trying to find a child component of an object it cannot be done within the object's constructor.  Instead put it in _BeginPlay()_ or _PostInitializeComponents()_.

### Adding Header Libraries and Angle Brackets

Unreal does not like it when you drop a header library into your source directory if it has angled brackets.  So separate them into their own directory and tell the _Build_ file how to find them.

* Create a directory _ThirdParty/include_ within the _Source_ directory.  Within the _include" directory copy your libraries as directories and/or files.  
* Within your _Source_ directory edit your project's _*.Build.cs_ file and add the following.  
    * Note that it assumes the _ThirdParty_ directory is a level above your _*.Build.cs_ file.  
    * To use _Path_ you will need to add _using System.IO;_.

```cs
PublicIncludePaths.AddRange(
    new string[] {
        Path.Combine(ModuleDirectory, "../ThirdParty/include")
    }
);
```

## Editor

### My Actor classes are not in my level when loaded in Unreal Editor

This apparently as of 8/18/2022 is an error with the Live Coding system.  Go to the _compile options menu_ and select _disable live coding_.     

## Materials

### [SM5] Error x4510: maximum ps_5_0 sampler register index (16) exceeded

This is a legacy error for the max number of texture samplers allowed which is actually 14 due to 2 being used by default.  The solution: 

* Select each texture sampler node.
* Under _Material Expression Texture Sample->Sampler Source_ change from _From texture asset_ to one of the shared options.  
* Repeat for to free up as many as you need. 

### _If_ node fails to compile for branch inputs

I encountered this when trying to pass Material nodes as the _A < B_ or _A > B_ inputs of the _If_ node.  I do not know the cause and instead had to make multiple _If_ nodes to do the same value check for each parameter like _BaseColor_ and _Normals_.  

