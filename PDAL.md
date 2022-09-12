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
pdal merge 0762358w_370539n_buildings.las 0762357w_370450n_buildings.las 0762257w_370539n_buildings.las 0762256w_370451n_buildings.las buildings.laz
```

### Pipeline

The _pipeline_ tool allows you to create a graph of commands in a JSON file.

#### Usage

* _pdal pipeline commands.json_

#### Examples

##### Assign Classification Value

Assigns a ground classification value to all points in in the input.

```json
{
	"pipeline": [
		{
    			"type":"readers.las",
    			"filename":"ground.laz"
    		},
    		{
    			"type": "filters.assign",
    			"value": "Classification = 2"
    		},
    		{
			"type":"writers.las",
			"filename":"ground_class.laz"
        	}
	]
}

```

##### Clipping To Shapefile

This is the roundabout way of clipping LAS files to a mask supported by PDAL as described [here](https://pdal.io/en/2.4.3/workshop/exercises/analysis/clipping/clipping.html). In the _filter.overlay_ section it looks for a field in the shapefile named _CLS_ and for any point under the shape it writes the shape's value to the points _Classification_ field.  In the _filters.range_ section it filters out any points with a _Classification+ value outside of the range.

Without a spatial index I assume this is a brute force operation for each point to each shape.
 
* Clipping Forests From LAS

```json
{
    "pipeline": [
    	{
    		"type":"readers.las",
    		"filename":"source.laz"
    	},
    	{
    		"type": "filters.overlay",
            	"datasource": "forest.shp",
            	"dimension":"Classification",
            	"column":"CLS"
    	},
    	{
            "limits": "Classification[5:5]",
            "type": "filters.range"
        },
        {
		"type":"writers.las",
		"filename":"target.laz"
        }
    ]
}

```

* Masking Out Buildings and Forests to Leave Ground 

This takes unclassified LAS data, applies buildings and forest classifications from the shapefiles and keeps the remaining unclassified points as ground.    

```json
{
    "pipeline": [
    	{
    		"type":"readers.las",
    		"filename":"ptcld.laz"
    	},
    	{
    		"type": "filters.overlay",
            	"datasource": "building.shp",
            	"dimension":"Classification",
            	"column":"CLS"
    	},
    	{
    		"type": "filters.overlay",
            	"datasource": "forest.shp",
            	"dimension":"Classification",
            	"column":"CLS"
    	},
    	{
            "type": "filters.range",
            "limits": "Classification[0:0]"
            
        },
        {
		"type":"writers.las",
		"filename":"ground.laz"
        }
    ]
}
```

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


