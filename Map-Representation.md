So we got a map with hexgonal cell. All we need to do now is to represent it.
Each representation contains two parts : a mesh and a material definition. The mesh will be generated on the fly, as the map is also generated.

## Simple version (Very Low Quality)
This representation is the simplest that we can get.

++ image

The idea is, for each cell, to create 7 points so as to form the flat part of the hex. Then, for each direction we will add a vertical wall if the source cell is higher than the cell in this direction.
* advantage : pretty low on the graphic cost.
* disavantage : pretty low on the graphic possibilities. We can get a texture (& eventually light) using the material, but that's all.

## Simple version (Low Quality)
This representation is a variation on the first one, with more vertices. If the cell in a given direction if of a different height than the source cell, then we will color a little bit darker the two vertices for this direction.

++image


  