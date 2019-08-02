So we got a map with hexgonal cell. All we need to do now is to represent it.
Each representation contains several parts that are linked: 
- first is a mesh.  it mesh will be generated on the fly, as the map is also generated.
- a material that indicate the texture to be used and the way it use light

Mesh
There are several way to present a hex cell on a screen

## Simple version (Very Low to Low Quality)
This representation is the simplest that we can get. The idea is, for each cell, to create 7 points so as to form the flat part of the hex (1 point at the centre, and 6 on the periphery). Then, for each direction we will add a vertical wall if the source cell is higher than the cell in this direction. The color of the cell is used for the top, and a darker shade for the wall
![Flat Hex](https://i.imgur.com/7elrgBU.png)
* advantage : pretty low on the graphic cost.
* disavantage : pretty low on the graphic possibilities. We can get a texture (& eventually light) using the material, but that's all.
For example, here is the same mesh without and with the light used
![very low quality hex](https://i.imgur.com/WAVSDsn.png) ![Low Quality Hex](https://i.imgur.com/c0Z9EIQ.png)
## Simple version (Low Quality)
This representation is a variation on the first one, with more vertices. If the cell in a given direction if of a different height than the source cell, then we will color a little bit darker the two vertices for this direction.

++image


  