# HeightMap Operation
Those operation change the height of the heightmap
- **Seamless** ([`TorusOperation`](https://github.com/voidsentinel/HexMap/blob/master/HexMap/src/org/voidsentinel/hexmap/model/mapgenerator/heightmap/operation/TorusOperation.java))
This operation try to take the map and make it seamless on one or two axis. To perform this, each cell is mixed with its 4 opposite (x, y, and x-y), the coefficient going from 1 (each cell has the same coefficient) to 0 (the cell has no impact) depending on the distance relative to the medium position on x or y : for the y axis, if you are at the border the y coeff is 1, if you are near the middle, the coeff is 0. In the first case, the other cell (on the y axis) has the same importance than the source cell, in the latest, it has no influence.

Before :![Map before operation](https://i.imgur.com/0xYNduS.png)
After, on both axis : ![Map after the operation](https://i.imgur.com/D9DwSzM.png)
After, on vertical axis only : ![Map after the operation](https://i.imgur.com/6QYSFnm.png)
- **HexBlur** (HexBlurOperation)
 change the height of any point to the mean value of the neighbours, with varying coefficient. This allow for map that have less variation from a point to another. Here is the before / after result of a blur operation on the form
`heightmap.addOperation(new HexBlurOperation(3, 1));` ( the 3 being the radius of the blur, and the 1 the relative coeffcient of the center to any other point in the radius : here the center is used as any other point)

before :
![Image of FaultCircle generation](https://i.imgur.com/fRs1peN.png)
After : 
![FaultCircle generation after Blur](https://i.imgur.com/jiv1heJ.png?1)
- **Erosion** (FastErosionOperation)
perform a fast erosion of the map. This is done by moving a part of the dirt on a case to the lowest neighbour if the sloppe is steep enough. This is done for all points of the heightmap, a number of time.
- Island Operation (IslandOperation)
use the sinus of the distance to the center (0.0 - 1.0)*PI/4 as a coefficient for the height in each point. This transform the map into an island. It is possible to use a coefficient to get ring effects. The default value (1.5) mean that the center of the island will not be the highest point.
Before : 
![Map before Island Operation](https://i.imgur.com/EGMb675.png)
After : 
![Map after Island Operation](https://i.imgur.com/5DYprn1.png)
You may notice that the emerged terrain not the same. This is because the waterLevelOperation (a map operation, not a heightmap one) is done after the height modification. Since there is more low level cell (à height) on the border, the general waterlevel is lower, thus more cells are emerged. If we calculate the waterlevel before performing the IslandOperation, the some element are conserved but much more celles are underwater (since we multiply each cell height between 0 and 1, most are lower than initially, and much of the border are underwater)
![Island Operation after the waterLevel determination](https://i.imgur.com/XTcY0hV.png)
- Power (PowerOperation)
Change the height of each point of the map to its nth power. The higher the power, the steeper the map will become.
- Contrast (ContrastOperation) Change the height of each point of the map so that contrast ( a value between -1 and 1)  is decreased / increased. The more a point is from the median (0.5f), the more it is pushed in the direction (increase contrast) or in the reverse direction.
