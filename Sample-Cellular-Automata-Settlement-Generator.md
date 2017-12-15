This generator can be found within the folder titled "stock-filters" and is called ["**CASG_Example.py**"](https://github.com/mcgreentn/MCAI/blob/master/stock-filters/CASG_Example.py)

## Binary Space Partioning
The cellular automata generator is a relatively simple generator. Given a cubic space, it uses binary partitioning to recursively create subspaces until it reaches a set minimum area size. It then creates fences around these subspaces, designating them as **yards**.

**Yards** determine the area within which a single structure may be built. A structure may be built anywhere in its yard, but it may not have any part be built outside of its yard or on the yard boundary.

## Structure Generation
**Structures** are built following a simple constructive approach. First, a **Floor** space is selected, which determines the overall x and z dimensions of the house (width and depth). Next, **Pillars** are built at the corners of this dimensional space. These pillars are given a random height between 5 and 10.

**Walls** are generated using a simple Cellular Automata generative technique. Wall height is found by averaging the pillar heights. The technique's rules are as follows:
for every block in a single wall:
- if the block above and below are both walls, then this block has an 80% chance to be a wall
- if the block above and below are both windows, then this block has a 90% chance to be a wall
- if only one of the blocks above and below is a wall, then this block has a 50% chance to be a wall

After running for several generations, the generator then places a wall in the world based on the generated matrix.

**Ceilings** are created by finding the wall height and placing a "shelf" of blocks on top of it, completely filling in space between all pillars.

## Limitations
It is important for us to note that this generator does not take terrain height differences into account. In fact, when used on an uneven surface, the resulting settlement looks wacky at best, if not downright uninhabitable. Another important note is the complete lack of narrative design, aesthetic appeal, or even doorways (...) We recommend only using this as a starting point and a way to learn the framework. It is most certainly not the best/only way to generate settlements.