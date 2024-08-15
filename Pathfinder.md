# Pathfinder
The pathfinder program (also referred to as the search program or BFS program) is responsible for finding the shortest path between an initial configuration of modules to a final desired configuration, given a set of moves that individual modules can make. The initial and desired states can be set up in the [3D Tiler](https://github.com/gShahr/modular-robotics/wiki/3D-Tiler), and once a path has been found the route can be exported to a .scen file to be used in the [Visualizer](https://github.com/gShahr/modular-robotics/wiki/Visualization-Tool).

## Dependencies
* [Nlohmann's JSON library](https://github.com/nlohmann/json) (JSON Handling)
* [Boost](https://www.boost.org/users/download/) (Used for hashing collections)

## Usage
Prior to running the program, JSON files will be needed to define moves that modules can make and the initial and final states.

### Move Definitions
Movesets are defined in JSON files using the following format:
```JSON
{
  "moves": [
    {
      "name": "Corner Pivot",
      "order": 2,
      "def": [[
        "xx",
        "?xx",
        "#!x"
      ]],
      "permGen": true,
      "animSeq": [
        ["pivot+y", [1, 1, 0]]
      ]
    },
    {
      "name": "Pivot",
      "order": 2,
      "def": [[
        "xx",
        "?!",
        "##"
      ]],
      "permGen": true,
      "animSeq": [
        ["pivot+y", [1, 0, 0]]
      ]
    }
  ]
}
```
Every moveset included in the Moves directory can be used by the search program. The Moves-Disabled directory exists as a way to conveniently disable movesets. The example shown above enables the pathfinder to use a basic pivot move and a corner pivot move. For more details on move definitions see [Move Definitions](https://github.com/gShahr/modular-robotics/wiki/Move-Definitions).

### State definitions
The initial and final states of a configuration of module are defined in terms of modules, their positions, their properties, and whether or not they are static. Examples of initial and final state definitions can be found in docs/examples, the following examples are very simple but should be sufficient to explain how the definitions work. The recommended way to set up an initial and final state is to use the [3D Tiler](https://github.com/gShahr/modular-robotics/wiki/3D-Tiler)'s export to JSON feature.
***
Initial State Definition:
```JSON
{
  "order": 3,
  "axisSize": 5,
  "modules": [
    {
      "position": [2, 2, 2],
      "static": true,
      "properties": {
        "colorProperty": {
          "color": "blue"
        }
      }
    },
    {
      "position": [2, 2, 3],
      "static": false,
      "properties": {
        "colorProperty": {
          "color": "black"
        }
      }
    }
  ]
}
```
The `order` and `axisSize` variables are used to set the size of the lattice in the search, it's important to make sure that the axis size is large enough to allow modules to move around. The `modules` array holds data corresponding to modules in a configuration, including their position, whether or not they are static ("static" modules may not move during the course of the search), and their properties (currently "colorProperty" is the only implemented property, but in future this could include things like orientation).
***
Final State Definition:
```JSON
{
  "order": 3,
  "axisSize": 5,
  "modules": [
    {
      "position": [3, 2, 2],
      "static": false,
      "properties": {
        "colorProperty": {
          "color": "black"
        }
      }
    }
  ]
}
```
The final state definition doesn't need to specify any static modules that were present in the initial definition since it's given that those modules will not move, although if they are specified in the final state it won't cause any issues.