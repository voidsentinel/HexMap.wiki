_**Currently under change to allow a sequence of operation/generation, eventually merging the two approach (using a generation as an operation)**_

# HeightMap generation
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