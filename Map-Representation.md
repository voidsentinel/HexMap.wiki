The map generated in the previous step is to be displayed. In the same spirit than the map, accent is put on the ability to test several representation. 

# Chunk
A few very simple remarks that you will find every where, but bear repeating. 
* First thing, it is _**NOT**_ a good idea to generate a mesh by cell. There is a cost to the number of object in a scene, far greater than the cost for the number of points/triangles in a mesh. So you have to create a mesh for several cells, and find a way to get the cell from click on a general mesh.
* Second, you have to limit the number of data. If you're doing a flat hex cell look (see lower), do not create the mesh for side of a cell when the cell is at the same height than the neighbor. in other therm a cell is not a top mesh with 6 side mesh, but a top with n side, where n is the number of neighbor lower than you. This is akin of what minecraft is doing : each world cube is associated only with the faces that fac air. 
* Last, since we didn't specify a size for our map, we can not know how many cells will be present, and thus how many points/triangles. Our map representation (`HexGrid`) must thus be separated into several chunk, each one containing the representation of a part of the map. Any operation on the whole grid (such as changing the color filter) will be reported to all chunks composing the grid.

Each chunk representation contains several parts that are linked: 
- first is a mesh.  it mesh will be generated on the fly, as the map is also generated.
- a material that indicate the texture to be used and the way it use light

# Mesh
There are several way to present a hex cell on a screen

## Simple version (Very Low Quality)
This representation is the simplest that we can get. The idea is, for each cell, to create 7 points so as to form the flat part of the hex (1 point at the centre, and 6 on the periphery). Then, for each direction we will add a vertical wall if the source cell is higher than the cell in this direction. The color of the cell is used for the top, and a darker shade for the wall, with possible variation depending on the direction to simulate lightning (FPS goes from 3400 to 2050 if we use "real" light...) 

![Flat Hex](https://i.imgur.com/7elrgBU.png)
* advantage : pretty low on the graphic cost.
* disavantage : pretty low on the graphic possibilities. We can get a texture (& eventually light) using the material, but that's all. 

We can also perturbate the external points to disrupt a little bit the regular aspect of the map.
To simplify this, the perturbation must be based on the position of the perturbed vertice, so that the use of the same coordinate return the smae perturbation. For example a Perlin noise based on the X/Z coordinates is easy and efficace.

![A Regular version of the map](https://i.imgur.com/W68Fd6W.png)
![A perturbed version of the same map.](https://i.imgur.com/8W5IRoZ.png)

## Simple version (Low Quality)
This representation is a variation on the first one, with more vertices. If the cell in a given direction if of a different height than the source cell, then we will color a little bit darker the two vertices for this direction.

![Cell representation](https://i.imgur.com/31HoPdr.png)

We need more point, because a side could be at the same height between 2 hex, but the two direction around this side are at another level. In this case, the rule described would make the two point our (same-level) direction share with the two other (non-same-level) directions darker (since those point belongs to direction at a different level), meaning the direction would be darker .

![Low quality Hex](https://i.imgur.com/V7cWmMq.png)

While this may seem nothing, at the map level this gives a real impression :

![Very Low Map](https://i.imgur.com/7M4Ci8T.png)
![Low Map](https://i.imgur.com/eGzTrYO.png)

# Colors
The map use a colorExtractor on each cell to get the cell's color. Depending on the mesh used (see above), the color is used differently (for example, the Low version of the map the color for the hex, with a darker version on the edges where height change). However The colorExtractor can get any data of the cell, as long as it returns a color. It can get the biome, the height, the tempertaure, the humidity...

Which mean that for a given mesh, we can regenerate the colors (and only the colors) to get a different visualisation. All the images in the "Generation" part of theis wiki use such extractors. For example, the following map use the humidity and temperrature extractors : 
![Humidity map](https://i.imgur.com/NgzpDgx.png)
![Temperature map](https://i.imgur.com/WhGpXQD.png)
  
Those extractor get a value between 0 and 1 for each of the data, and use this as a % of the length of an image. This give a pixel, whose color is returned by the extractor. By changing the file/image we can get different feeling for a data, and by changing the data extracted and the file we can get a new representation. The base class for this is [FileMappedColorExtractor.java](https://github.com/voidsentinel/HexMap/blob/master/HexMap/src/org/voidsentinel/hexmap/view/mapColor/FileMappedColorExtractor.java)

![Temperature scale](https://i.imgur.com/yDxRbPR.png)