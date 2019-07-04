# Map generation


## Map operation
The operations are used to set one of the value for each cell of the map. Map operation are sometime Order specific : Biome determination needs the temperature and humidity to be set (by such operation)
- **Height** (`HeightMapOperation`)
This operation generate a heightfield. This is the first operation that should be performed.
HeightOperation take a set of heightmap generation object (see later), add the result of the generation for each element of the set. The haightmap is then normalized : DiamondSquare  and Cellular result in a heightmap coming half from the firdst method and half the second. A set of heightmap operation (see later) can be added to change the values.
- **WaterLevel** (`WaterLevelMapOperation`)
Determine which height form the limit between water and ground. Define for each cell of the map the distance to the nearest water cell.
- **Elevation** (`ElevationMapOperation`)
Transform the height into a elevation (stepped height)
- **Temperature** (`TemperatureMapOperation`)
set the temperature of each cell depending on the latitude (hotter in center of the map, colder at the top and bottom) (from 45° to -20°), altitude (-0.4°/ 100m) and slight variation from a simplex map (0 to 2°).
- **Humidity** (`HumidityMapOperation`)
Set the humidity of each cell depending one the distance to water. (0.98^^distance). This does not take into account the height, wind and so on... (but should, since any part of a map without water become dry rapidly)
- **Fertility** (`FertilityMapOperation`)
set the Soil Fertility base on a simplex map. Should use the biome to get a bas evalue, with the simplex indicating small variations)
- **Path** (`PathMapOperation`)
A technical operation that the used would not see directly the result. Perform a set of Path calculation from each point on the periphery to its opposite. Each traversed cell see its value slightly increased. This allow to see the most used path
- **City** (`CityMapOperation`) 
Using the fertility, Path informlation, humidity & temperature, find the best place for a city in the map. No city can be placed too near another one (radius depding one the size of the city). 4 'Big' cities are placed at the 4 best pace, each with an exclusion radius of 1/8 of the map width, and 2 smaller cities are placed in each quarter of the map with an exclusion radius of 1/16 of the map (ie 8 small cities).

## HeightMap generation
This operation generate the height at any point of the map (ie a height map). 
The result is a table of float with values between 0 and 1. 
Several method exist for genering a such a heightmap. 
- **Flat** (FlatGeneration)
The map is flat with a given value. Not really useful except to initialize the map.
- DiamondSquare 
- Simplex (SimplexGeneration)
- Cellular
- **Particle Deposition** (HexParticleDeopositionGeneration)
a/ You set a random cell as the current one. b/ You elevate the terrain on the current cell. c/ Then you choose a random neigbor and move to it. d / Repeat a given number of time operation b/ to c/. e/ repeat from a/ a number of time.
- **Fault Line** (FaultLinesGeneration)
Something that I tried : You split the map in two part along a random line, and move one side up, and another one down. You do this a number of time. 

Those class internally should return a float[][] with values from 0 to 1. 

## HeightMap Operation
Those operation change the height of the heightmap
- HexBlur (HexBlurOperation)
 change the height of any point to the mean value of the neighbours, with varying coefficient
- Erosion (FastErosionOperation)
perform a fast erosion of the map. This is done by moving a part of the dirt on a case to the lowest neighbour is the step is steep enough. This is done for all points of the heightmap, a number of time.
- Island Operation (IslandOperation)
- Power (PowerOperation)
Change the height of each point of the map to its nth power. The higher the power, the steeper the map will become.
- Contrast (ContrastOperation) Change the height of each point of the map so that contrast ( a value between -1 and 1)  is decreased / increased.
