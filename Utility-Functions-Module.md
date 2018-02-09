In our modified framework version of MCEdit, we added a utilityFunctions module to make it easier to query information from the Minecraft world. On this page, we will describe functions from this module in detail.

## Manipulation and Query Block Functions
The methods are primarily concerned with the manipulation and query of Minecraft blocks, i.e. changing empty space into solid blocks or finding out what type of block is at a specified coordinate

### def setBlock(level, (block, data), x, y, z):

Sets the block at the given x y z coordinate to the input block type and subtype ID.

For example

`setBlock(level, (4, 0), 0, 0, 0)`

will set the block located at the coordinate (0,0,0) to cobblestone. 

### def setBlockIfEmpty(level, (block, data), x, y, z):

Sets the block given at the given x y z coordinate to the input block type and subtype ID's if the block at x y z is empty

### def setBlockToGround(level, (block, data), x, y, z, ymin):

At the given x y z coordinate, this function proceeds to iterate down the y dimension and set each block to the input block type ID and subtype ID if the block is empty until it reaches the given ymin value.

For example

`setBlockToGround(level, (4, 0), 0, 75, 0, 50)`

will set blocks located at (0, 75, 0) to (0, 50, 0) to cobblestone until it reaches y = 50 or a non-empty block.

### def drillDown(level, x, z, miny, maxy):

Given a box and an x z coordinate, this function proceeds to drill down a y-column from maxy to miny and return a list containing every block in the column

For example

`drillDown(level, 10, 5, 15, 25)` 

will return a list of blocks from (10, 25, 0) until (10, 15, 0)

## Mapping Functions
These functions are for squashing the 3D matrix representation of Minecraft into a 2D, top-down array. They include heightmap functions, tree and foliage map functions, and more

### def treeMap(level, box):

Returns a 2d matrix mapping the locations of any trees. Essentially squashes the 3d representation of a Minecraft box into a 2d map without a y dimension. Anywhere a wood block is detected, the respective x z coordinate in the matrix will reflect that.

## 3D Math Functions
These functions concern mathematical helper functions, like calculating 3D box dimensions and raycasting between 2 points
### def getBoxSize(box):

Calcluates the size of the box in each dimension, returning a tuple with this data.

### def raytrace((x1, y1, z1), (x2, y2, z2)):

Calculates the ray-trace line between two given coordinates (x1, y1, z1) and (x2, y2, z2) using the Bresenham 3D algorithm. Returns a list of points which intersected with the straight line between these two points.
