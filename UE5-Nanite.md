[[Back|Unreal Topics]]

## C++

### EngineTypes.h

#### FMeshNaniteSettings

* UPROPERTY
  * _bEnabled_: if true, Nanite data will be generated
  * _PositionPrecision_: a power of 2 value to quantize the mesh vertex positions.  If you use the max of 64 cm then that is the "grid size" used to position / eliminate vertices.  It is a form of compression.    
  * _PercentTriangles_: the percentage of triangles to keep from the original mesh for the low resolution proxy.  It will always be at least 2000 triangles (unless the original mesh has less than 2000 triangles).  

### StaticMesh.h

#### UStaticMesh

* UPROPERTY
  * _NaniteSettings_: an instance of _FMeshNaniteSettings_
* Functions
  * _HasValidNaniteData_: checks the render data for its number of nanite resources page streaming states. If at least one then it is true.
 
### NaniteResources.h

Contains a variety of classes, structs and defines related to the Nanite system.

### MeshBuilder.h

#### FMeshBuilder

This is an abstract class for other MeshBuilder classes. 

### StaticMeshBuilder.cpp

#### FStaticMeshBuilder

* Functions
  * _BuildNaniteFromHiResSourceModel_: takes a _UStaticMesh_ with _FMeshNaniteSettings_ to apparently run the nanite build on the mesh
  * _Build_: this build function runs _BuildNaniteFromHiResSourceModel_.  The input _UStaticMesh_ needs to have its property _NaniteSettings.bEnabled_ set to true and its _IsHiResMeshDescriptionValid()_ return true.
  
