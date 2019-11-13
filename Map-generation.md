# Map generation

We will create a small hexagonal map (to be more precise, a map with hexagonal cells, not a map having an hexgonal shape). Several method for creating such a map will be explored. The main goal is to have a simple way of testing algo on map of different times.

Currently, the full map generation is performed by a sequential set of *map operations* that modify the cells attributes
![Map generation example](https://i.imgur.com/QjVkf2Z.png)
## Map operation
Map operations are used to set caracteristic the the map's cell.  They act on the content of each cell (ie the model), not on the epresentation (ie the visualisation).

Since I'm not sure of the way my maps will be used, I setted for a non-optimal (but easy to use) hashMap in each cell that contains key/values set. Each operation will set the value for one key for all the cells : one operation may set the humidity, another one the temperature and so on...

Map operation are sometime order-specific : Biome determination for example needs the temperature and humidity to be set by such operation before beeing able to get called.
- **Height** (`HeightMapOperation`)
This operation generate a heightfield and use if to set the height attribute of the cells. This is the first operation that should be performed. 
HeightMapOperation take a set of [heightmap generation objects](https://github.com/voidsentinel/HexMap/wiki/HeightMap-generation) (see later), add the result of the generation for each element of the set. The heightmap is then normalized : DiamondSquare  and Cellular result in a heightmap coming half from the first method and half the second. A set of [heightmap operations](https://github.com/voidsentinel/HexMap/wiki/HeighMap-operations) (see later) can be added to change the values using different methods, such as a Blur.

_**Currently under change to allow a sequence of operation/generation, eventually merging the two approach (using a generation as an operation)**_
- **WaterLevel** (`WaterLevelMapOperation`)
Determine which height form the limit between water and ground, depending on a % of water cells. 
    Also define for each cell of the map the distance to the nearest water cell. This last part is done by propagating the water. Difference in height is taken into account : if you are at 5 cell of the water and a neighbor is one elevation higher, it will be at considered 5 (source) + 1 (distance) + 1 (elevation) distance of the water. Except of course if it has a neighbor who is nearest of a water cell, taking into account the height. This mean that the higher you go, the less you are considered near water. The height difference is only taken into account if you are lower than the neighbor. If it is lower, only the distance (1) is taken.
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
