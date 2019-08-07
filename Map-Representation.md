So we got a map with hexgonal cell. All we need to do now is to represent it.
Each representation contains several parts that are linked: 
- first is a mesh.  it mesh will be generated on the fly, as the map is also generated.
- a material that indicate the texture to be used and the way it use light

# Mesh
There are several way to present a hex cell on a screen

## Simple version (Very Low Quality)
This representation is the simplest that we can get. The idea is, for each cell, to create 7 points so as to form the flat part of the hex (1 point at the centre, and 6 on the periphery). Then, for each direction we will add a vertical wall if the source cell is higher than the cell in this direction. The color of the cell is used for the top, and a darker shade for the wall

![Flat Hex](https://i.imgur.com/7elrgBU.png)
* advantage : pretty low on the graphic cost.
* disavantage : pretty low on the graphic possibilities. We can get a texture (& eventually light) using the material, but that's all. For example, here is the same mesh without and with the light used

![Extra low quality hex](https://i.imgur.com/QsDij2O.png) ![Very low quality Hex](https://i.imgur.com/c0Z9EIQ.png)

The reason I get so few difference is that In the case of the non-light-using mesh, I'm simulating the shadow by changing the color based on the direction, and adding a litle bit of color (RGB multiplied by 1.1) to simulated the light arriving. Please note that FPS goes from 3400 to 2050 if we use the light... 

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