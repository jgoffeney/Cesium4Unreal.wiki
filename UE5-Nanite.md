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
  * _HasValidNaniteData_  
 

#### FStaticMeshRenderData

### NaniteResources.h

