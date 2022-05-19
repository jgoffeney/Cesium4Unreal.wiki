[[Back|General Topics]]

## Elevation Data

Within a 3d Tile the GLTF vertex data is stored in a transformed Earth Centered Earth Fixed format.

### Restore GLTF ECEF

Geospatial vertex data stored as a GTLF model has been transformed and has to be restored to the original format.  At a minimum GLTF expect the Y axis to be up while elevation data typically uses the Z axis.  Additionally the model root node may contain a transform matrix (or a rotation and translation) which is used to restore the data.  Finally there may be in the scene's "extensionsUsed" section the _CESIUM_RTC_ tag which indicates an additional field containing three values that were used to translate the original data.  

I have worked with data that contains a node matrix so the complete transform matrix is created by:

_fixECEFMat4x4 = yUpToZUpMat4x4 * nodeTransformMat4x4_  

To get the original ECEF vertices then multiply the transform matrix by the GLTF vertex expanded to 4 elements as (x, y, z, 1).   

_originECEFVec4 = fixECEFMat4x4 * gltfEVEFVec4_

#### Node Matrix 

The GLTF _Node_ JSON object may contain a _matrix_ field containing either 1 or 16 values. The 16 values are a 4x4 transformation matrix stored in column major format (every 4 values define a matrix column).  For example the values below generates the matrix.   

```
-0.441601 0.824768 0.353195 0 -0.624602 0 -0.780943 0 -0.644097 -0.565472 0.515152 0 4.11305e+06 3.5868e+06 -3.28964e+06 1
```

```
|-0.441601|-0.624602|-0.644097| 4.11305e+06|
| 0.824768|        0|-0.565472|  3.5868e+06|
| 0.353195|-0.780943| 0.515152|-3.28964e+06|
|        0|        0|        0|           1|
```

#### Y Up to Z Up

The matrix below is used to convert the data back to having the Z axis as "up" (or toward the camera in OpenGL).

```
| 1| 0| 0| 0|
| 0| 0|-1| 0|
| 0| 1| 0| 0|
| 0| 0| 0| 1|
```

### ECEF to LLA

