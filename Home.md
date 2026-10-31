**Welcome to the Adytum-of-Antumbra wiki!**

**Here lies my development stages:**

**Day 1: 30 October**
- Grid design, I decided to try to make a ASCII grid based game this time, a step up from by text-based rougelike adventure previously
- Floors, walls, boundaries are all established
- Checks and movements to ensure legal movement for agents later on
- Procedural generation through drunkard mechanism, where the entire grid where its non boundaries are filled with walls, and 5 agents (center, upper left, upper right, lower left, lower right) destroy walls randomly in single spots and radial 3x3 spots to generate a natural terrain like map
- Horizontal distance much larger than vertical (80 by 25), so horizontal stamina of agents should be increased by 3x roughly from this ratio

**Day 2: 31 October**
- Grid optimization, cleaning up grid and putting in final optimizations
- Removed effect of horizontal distance boost as it was complicated and square grid was more viable
- Changed to a square grid and a space between horizontal tiles to achieve console size ratio
- Using 'Union-Find data structure' to check if the grid is continuous, allowing entities to travel the entire map without walls blocking an area behind
- Added a few helper functions and documentation on functions I potentially will use in other files, as documented in the wiki page for this file
- Finished grid.py, allowing for smooth procedural generation of the grid and useful functions that can be made use of later
