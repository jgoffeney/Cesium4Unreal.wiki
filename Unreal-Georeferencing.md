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

A projected CRS is a geographic CRS which has been converted to two dimensions.  A common projected CRS is Universal Transverse Mercator which is a cylindrical projection that is then divided into 60 zones with north and south sections.  So it has XYZ coordinates but also zone and hemisphere.  Each zone is 6 degrees of the equator and the center of each zone, with regard to x, is 500,000 meters with west and east values being less than or greater than. For the y coordinate the equator is 10,000,000 meters with north being greater than south being less.  

#### Georeferencing Plugin

![GeoreferencePlugin](https://user-images.githubusercontent.com/10659547/184700422-ebe534b2-fb5e-4030-85dc-c7e0e3465a7d.png)
  


  