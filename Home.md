# Welcome to the WorldRegion Wiki! 

## API Methods `v1.5`
***

> ## Add Regions

* `void addRegion(String region, String world)`
* `void addRegion(String region, String world, Double ax, Double ay, Double az, Double bx, Double by, Double bz)`
* `addRegion(String region, Location A, Location B)`


> ## Remove Regions

* `void deleteRegion(String name)`


> ## Set Points

* `void setPointA(String name, Location l)`
* `void setPointB(String name, Location l)`

## Status

* `void changeStatus(String name)`
* `boolean isActive(String name) `
  * Active: True, Non Active: False

## Regions List

* `ArrayList<String> getRegionList()`
* `List<String> getRegionsInRange(Block l, int range)`

## Region Dimension
* `boolean isRegion3D(Location l)`
* `boolean isRegion2D(Location l)`

## Distances

* `double getDistanceBetween3DPoints( double aX, double aY, double aZ, double bX, double bY, double bZ) `
* `double getDistanceBetween2DPoints( double aX, double aZ, double bX, double bZ)`

***

## Thank you for using my API
### Meerkap | World Region `v1.5`

