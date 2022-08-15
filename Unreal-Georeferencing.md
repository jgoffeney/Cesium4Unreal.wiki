[[Back|Unreal Topics]]

## References

* [UE5: Georeferencing a Level](https://docs.unrealengine.com/5.0/en-US/georeferencing-a-level-in-unreal-engine/)


## Georeferencing a Level

Georeferencing is providing a translation from a geospatial coordinate system to some other system (like converting latitude, longitude and altitude to Unreal Engine x, y and z coordinates).  Unreal provides a plugin called _Georeferencing_ with functions to perform this action.


### Theoretical Background

#### Coordinate Reference Systems (CRS) and Ellipsoids

The CRS is the coordinate system used to provide a location on a planet.  Planets are not perfect spheres and thus are more closely approximated with an ellipsoid. 

The common Earth ellipsoid model is WGS84 and has specified major and minor axes lengths of 6,378,137.0 m and 6,356,752.314245 m, respectively.

#### Geographic CRS

A geographic CRS uses polar coordinates to express the location as latitude, longitude and altitude.  Latitude is the angle above or below the equator, longitude is the angle to the east and west of the prime meridian and altitude is the distance to the ellipsoid.  Each different geographic CRS uses a different ellipsoid.

#### Geocentric CRS

A geocentric CRS uses a Cartesian x, y and z grid with the origin at the planet center.  The x axis is along the intersections of the Equator and Prime Meridian while the z axis is along the poles.  The y axis is orthogonal to both.

#### Projected CRS

A projected CRS is a geographic CRS which has been converted to two dimensions.  A common projected CRS is Universal Transverse Mercator which is a cylindrical projection that is then divided into 60 zones with north and south sections.  So it has XYZ coordinates but also zone and hemisphere.  Each zone is 6 degrees of the equator and the center of each zone, with regard to x, is 500,000 meters with west and east values being less than or greater than. For the y coordinate the equator is 10,000,000 meters with north being greater than and south being less than.  All value remain positive.   

### Georeferencing Plugin

![GeoreferencePlugin](https://user-images.githubusercontent.com/10659547/184700422-ebe534b2-fb5e-4030-85dc-c7e0e3465a7d.png)
  
The Unreal Engine Georeferencing Plugin provides a _GeoReferencingSystem_ actor to define the CRS and has functions to convert coordinates. 

* Geo Referencing
    * _Planet Shape_
        * For a small region then _Flat Planet_ is appropriate and the coordinates are projected while _Round Planet_ is for large, planet scale areas the coordinates are not projected and the geometry is rounded.      
        * When this is changed it will change the available options under the _Origin Location_ section. 
    * _Projected CRS_
        * The EPSG code for the projection like _EPSG:32631_.
    * _Geographic CRS_
        * The EPSG code for the geographic CRS. For ECEF it is defined as _EPEG:4978_ (the 3d Tile reference value 4979 is defined in the reference but was corrected.). 
* Origin Location
    * _Origin at Planet Center_
        * For round planets, set to true to just set the origin to the planet center.
        * If true then it disables the remaining options. 
    * _Origin Location in Projected CRS_
        * Set to true to represent the origin in projected CRS else it will be in the geographic CRS.
    * _Origin Latitude, Longitude and Altitude_
        * The origin coordinates in the geographic CRS when _Origin Location in Projected CRS_ is false.
    * _Origin Projected Coordinates Easting, Northing and Up_     
        * The origin coordinates in the projected CRS when _Origin Location in Projected CRS_ is true.

![GeoreferencePluginRound](https://user-images.githubusercontent.com/10659547/184705221-6c69d1e7-93a3-4ebd-8509-8aa796a3d9f8.png)

For the ECEF case the origin is the planet center.  

Unreal uses a left handed coordinate system while geospatial coordinates are right handed.  When the plugin converts from geospatial to Unreal it will flip the Y axis automatically.   

#### Converting Coordinates

Functions

* _GetGeoReferencingSystem_ 
    * Gets the actor object

