[[Back|General Topics]]

## Elevation Data

Within a 3d Tile the GLTF vertex data is stored in a transformed Earth Centered Earth Fixed format.

### Restore GLTF ECEF

Geospatial vertex data stored as a GTLF model has been transformed and has to be restored to the original format.  At a minimum GLTF expect the Y axis to be up while elevation data typically uses the Z axis.  Additionally the model root node may contain a transform matrix (or a rotation and translation) which is used to restore the data.

|0|0|0|

### ECEF to LLA

