In our modified framework version of MCEdit, we added a few utility libraries to make it easier to query information from the Minecraft world. On this page, we will describe these functions in detail.

## Manipulating Block Methods
The methods are primarily concerned with the changing of minecraft blocks

**def setBlock(level, (block, data), x, y, z):**

Sets the block at the given x y z coordinate to the input block type and subtype ID's
For example

`setBlock(level, (4, 0), 0, 0, 0)`

will set the block located at the coordinate (0,0,0) to cobblestone. 

**def setBlockIfEmpty(level, (block, data), x, y, z):**

Sets the block given at the given x y z coordinate to the input block type and subtype ID's if the block at x y z is empty

**def setBlockToGround(level, (block, data), x, y, z, ymin):**


**def getBoxSize(box):**

**def raytrace((x1, y1, z1), (x2, y2, z2)):**
