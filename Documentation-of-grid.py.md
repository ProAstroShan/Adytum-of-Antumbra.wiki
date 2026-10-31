**This page will be about the functions in grid.py which likely may be used externally:**

### legal_movement(self, yx_position, demo_mode)
**Parameters:**
yx_position -> Usually a tuple of the row, column coordinates of the position
demo_mode -> A Boolean where if true, ignores the floor requirement making walls a legal position. Meant for the agents to destroy walls using the drunkard walk algorithm

**Returns:**
A list of legal moves that can include W,A,S,D

**About:**
This function takes the position given and decides on the allowed moves you can take, meant for checking before entity movement

### radial_coordinates(self, auto_calc, position=(0, 0))
**Parameters:**
auto_calc -> Either True of False that decides the outcome of what is returned
position -> Assumed to not be needed, but if provided, it is expected auto_calc to be True to apply math on the position

**Returns:**
If auto_calc is False, a list of 8 tuples of the 'math' (think of them as translation vectors) that can be applied to a position. Else if auto_calc is True, a list of 8 tuples of the coordinates in the radial surrounding of the given position

**About:**
This functions either calculates the necessary translation coordinates or calculates the surrounding coordinates of a given position if needed. Meant for apply the 'mega' random radial destruction an agent can carry out, and potentially to check the immediate surroundings of an entity

### random_spawn(self, entity)
**Parameters:**
entity -> The type of entity (usually player of monster, perhaps items too) that needs to be spawned. Take note the string of this entity parameter is not the one that will appear in the grid, instead it references the tileset to find the corresponding character

**Returns:**
None

**About:**
This function randomly spawns an entity in the grid. It is meant for random successful spawning of the player and other entities

### set_tile(self, position, tile_type):
**Parameters:**
position -> Usually a tuple of the row, column coordinates of the position
tile_type -> The type of tile that represents a character in the tileset, to replace a tile in the given position

**Returns:**
None

**About:**
Replaces a tile in a given position with the tile provided. Meant for perhaps when the player destroys / creates walls or interacts with items.

### def calc_distance(self, position1, position2)
**Parameters:**
position1 -> A tuple of row, column coordinates
position2 -> Another tuple of row, column coordinates

**Returns:**
A float of the Euclidean distance between 2 points

**About:**
Calculates Euclidean distance between 2 points, meant for perhaps enemy AI to find the shortest path to move towards the player in the general direction. However it will not be as easy as that as wall may be in the way which increases distance required

### generate_final_grid(self)
**Parameters:**
None

**Returns:**
None

**About:**
Core function of this file; to generate the final grid after terrain generation, stored in the grid attributes tiles. May need to adjust this to make use of SQLite3 to store multiple grids once multiple grids are to be created and stored when there are new levels and you can go up and down a level

### display(self)
**Parameters:**
None

**Returns:**
None

**About:**
Outputs the grid in a form meant for the player to view, with horizontal spaces to make use of the natural rectangular console space. Should be used each time after generate_final_grid(self) to show the player