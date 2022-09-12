[[Back|Home]]

## Description

PDAL is a library and tools for working with point clouds.  

* [PDAL](https://pdal.io/en/stable/)

## Tools

### Merge

The _merge_ tool combines several point cloud files into a single file.

#### Usage

* _pdal merge input0 input1 input2 ... inputN output_

#### Example

```
pdal merge 0762358w_370539n_20220713T140656Z_ptcld_buildings.las 0762357w_370450n_20220713T140656Z_ptcld_buildings.las 0762257w_370539n_20220713T140656Z_ptcld_buildings.las 0762256w_370451n_20220713T140656Z_ptcld_buildings.las 20220713T140656Z_ptcld_buildings.laz
```

### Pipeline

The pipeline 


### Translate

The _translate_ tool is used to convert files.  

#### Reprojection

Translate can be used to reproject data.  See [LAS Reading and Writing with PDAL](https://pdal.io/en/stable/tutorial/las.html#assignment-example) for setting the scale when reprojecting LAS data.

##### Usage

* _pdal translate inputFile outputFile reprojection --filters.reprojection.out_srs="targetEPSG" --writers.las.scale_x=0.0000001 --writers.las.scale_y=0.0000001 --writers.las.offset_x="auto" --writers.las.offset_y="auto"_

##### Example

```
pdal translate buildings.laz buildings_lla.laz reprojection --filters.reprojection.out_srs="EPSG:4326" --writers.las.scale_x=0.0000001 --writers.las.scale_y=0.0000001 --writers.las.offset_x="auto" --writers.las.offset_y="auto"
```


