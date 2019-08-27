# Map generation
The full map generation is performed by a sequential set of *map operations* that modify the cells attributes
![Map generation example](https://i.imgur.com/QjVkf2Z.png)
## Map operation
Map operations are used to set one of the value for each cell of the map. One operation may set the humidity, another one the temperature and so on...Map operation are sometime order-specific : Biome determination for example needs the temperature and humidity to be set by such operation before beeing able to get called.
- **Height** (`HeightMapOperation`)
This operation generate a heightfield and use if to set the height attribute of the cells. This is the first operation that should be performed. 
HeightMapOperation take a set of [heightmap generation objects](https://github.com/voidsentinel/HexMap/wiki/Map-generation#heightmap-generation) (see later), add the result of the generation for each element of the set. The heightmap is then normalized : DiamondSquare  and Cellular result in a heightmap coming half from the first method and half the second. A set of [heightmap operations](https://github.com/voidsentinel/HexMap/wiki/Map-generation#heightmap-operation) (see later) can be added to change the values using different methods.
- **WaterLevel** (`WaterLevelMapOperation`)
Determine which height form the limit between water and ground, depending on a % of water cells. Define for each cell of the map the distance to the nearest water cell.
- **Elevation** (`ElevationMapOperation`)
Transform the height into a elevation (stepped height)
- **Temperature** (`TemperatureMapOperation`)
set the temperature of each cell depending on the latitude (hotter in center of the map, colder at the top and bottom) (from 45° to -20°), altitude (-0.4°/ 100m) and slight variation from a simplex map (-5 to 5°).
![Temperature operation exmaple](https://i.imgur.com/WhGpXQD.png)
- **Humidity** (`HumidityMapOperation`)
Set the humidity of each cell depending one the distance to water. (0.98^distance)*75% and a simplex map (25%). This does not take into account the height, wind and so on... (but should, since any part of a map without water become dry rapidly)
![Humidity operation example](https://i.imgur.com/NgzpDgx.png)
- **Fertility** (`FertilityMapOperation`)
set the Soil Fertility base on a simplex map. Should use the biome to get a bas evalue, with the simplex indicating small variations)
![Fertility operation example](https://i.imgur.com/7Goj7Xg.png)
- **Path** (`PathMapOperation`)
A technical operation whose result should not be directly used by the end user. Perform a set of Path calculation from each point on the periphery to its opposite. Each traversed cell see its value slightly increased. This allow to see the most used path, which is useful to generate cities/empire. In the following image, the darker the cell is, the highest the number of path that goes by it.
![Path operation example](https://i.imgur.com/t2HlFnK.png)
- **City** (`CityMapOperation`) 
Using the fertility, Path informlation, humidity & temperature, find the best place for a city in the map. No city can be placed too near another one (radius depding one the size of the city). 4 'Big' cities are placed at the 4 best pace, each with an exclusion radius of 1/8 of the map width, and 2 smaller cities are placed in each quarter of the map with an exclusion radius of 1/16 of the map (ie 8 small cities).

## HeightMap generation
This operation generate the height at any point of the map (ie a height map). 
The result is a table of float with values between 0 and 1. 
Several method exist for genering a such a heightmap (_all examples are 256*128 cells_). 
- **Flat** (`FlatGeneration`)
The map is flat with a given value. Not really useful except to initialize the map.
- **DiamondSquare** (`DiamondSquareGeneration`)
This use the common DiamlondSquare algoritm to generate the heightmap. Since our map can be non-square, the method is used for a square whose size is the biggest side of the original map, and then clipped to the original size.
![DiamondSquare generation example](https://i.imgur.com/cqy41G5.png)
- **Perlin** (`PerlinGeneration`)
This use a simple perlin noise. The x and y position are scaled down by a coefficent and moved by an offset (both beeing set in the constructor)
![Perlin generation example](https://i.imgur.com/fPF5Mlk.png)
- **Cellular**
![Cellular generation example](https://i.imgur.com/wioe9Am.png)
- **Particle Deposition** (`HexParticleDeopositionGeneration`)
a/ You set a random cell as the current one. b/ You elevate the terrain on the current cell. c/ Then you choose a random neigbor and move to it. d / Repeat a given number of time operation b/ to c/. e/ repeat from a/ a number of time.
![Deposition generation example](https://i.imgur.com/4cr98Z0.png)
- **Fault Line** (`FaultLinesGeneration`)
Split the map in two part along a random line, move one side up, and the other one down. This is performed a number of time. This works quite well, but the last lines are pretty visible on the map, as there are no subsequent lines to break them. 
![FaultLine generation example](https://i.imgur.com/Fkr3D1P.png)
- **FaultCircle**(`FaultCirclesGeneration`)
In the same way as the FaultLine, we create a number of random circle on the map and randomly move the content up or down. In the following screenshot, we used a square distance (meaning that we work on x/z coordinate), not on a hex one. This is because in hex dsiatnce we have a more "square" circle, leading to very visible artefact. Not to say that therer are no artefact here, but for a single method, the result is OK
![FaultCircle generation example](https://i.imgur.com/fRs1peN.png)

As noted before, the HeightMapOperation can combine several generation method, with coefficient. This allow for one method to limit the disavantage of the others. 
- For example a Perlin noise can rmeove the visibles lines problem of the FaultLine method.
![combined method example 1](https://i.imgur.com/QjVkf2Z.png)
- another map, generated with DiamondSquare (0.5f), Perlin (0.25f) FaultLine (0.25f)
![Combined generation example 2](https://i.imgur.com/X5e6fya.png)
- and last a map with cellular (0.33f) and DiamondSquare (0.66f)
![Combined generation example 3](https://i.imgur.com/19TUy7a.png)
## HeightMap Operation
Those operation change the height of the heightmap
- **Seamless** (TorizeOperation)
This operation try to take the map and make it seamless on one or two axis. To do this, each cell on one side is changed to a mean from itself (55%) and the corresponding cell on the oposite side, as if the two were close (ie the map was a torus)

Before :![Map before operation](https://i.imgur.com/LL9Wrau.png)
After : ![Map after the operation](https://i.imgur.com/Jflp2CX.png)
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
- Power (PowerOperation)
Change the height of each point of the map to its nth power. The higher the power, the steeper the map will become.
- Contrast (ContrastOperation) Change the height of each point of the map so that contrast ( a value between -1 and 1)  is decreased / increased. The more a point is from the median (0.5f), the more it is pushed in the direction (increase contrast) or in the reverse direction.
