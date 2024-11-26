# Pathfinder
The pathfinder program (also referred to as the search program or BFS program) is responsible for finding the shortest path between an initial configuration of modules to a final desired configuration, given a set of moves that individual modules can make. The initial and desired states can be set up in the [3D Tiler](https://github.com/gShahr/modular-robotics/wiki/3D-Tiler), and once a path has been found the route can be exported to a .scen file to be used in the [Visualizer](https://github.com/Modular-Robotics-Group/modular-robotics/wiki/WebVis).

## Features
* Find the shortest path between two configurations in either 2D or 3D space
  * Can also be used to determine if such a path even exists.
* Custom move definitions
* Module properties
  * Properties such as color can be applied to modules, allowing for cases with more complex restrictions to be examined.
* Support for cube and rhombic dodecahedron modules

## Dependencies
* [Nlohmann's JSON library](https://github.com/nlohmann/json) (JSON Handling)
* [Boost](https://www.boost.org/users/download/) (Used for dynamically linking properties)

When installing dependencies, it is best to use a package manager to ensure that CMake can properly find them. The recommended managers are as follows:
* MacOS: `brew`
* Linux: `apt`
* Windows: `vcpkg`

Other managers may also work but haven't been tested. 

On Windows an additional dependency is required in order for the command-line arguments to work; This dependency can be installed with `$ vcpkg install getopt-win32`.

## Usage
Prior to running the program, JSON files will be needed to define moves that modules can make and the initial and final states. A couple move definitions are included in the repository and can be found in the Moves and Moves-Disabled directories.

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
#### Initial State Definition:
```JSON
{
  "name": "Blue Corner Move"
  "description": "Attempts to move the blue module around a corner of the black module."
  "order": 3,
  "axisSize": 5,
  "tensorPadding": 5,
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
  ],
  "boundaries": [
    [2, 3, 2]
  ]
}
```
The `order` and `axisSize` variables are used to set the size of the lattice in the search, it's important to make sure that the axis size is large enough to allow modules to move around. The `modules` array holds data corresponding to modules in a configuration, including their position, whether or not they are static ("static" modules may not move during the course of the search), and their properties (currently "colorProperty" is the only implemented property, but in future this could include things like orientation). The `name` and `description` variables are optional, but if defined will be used in the generation of an output scenario (.scen) file. The `boundaries` array holds coordinates which modules are forbidden from entering, while the `tensorPadding` variable determines how much padding should surround the lattice. `tensorPadding` should be set to the maximum distance a module can move in a single step, as this will allow bounds-checking to be skipped which improves search performance greatly. Both the `boundaries` and `tensorPadding` elements are optional, in their absence a default padding of 5 will be used.
***
#### Final State Definition:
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

### Compiling
#### CMake
To compile using CMake, first make sure that you have installed the [dependencies](https://github.com/gShahr/modular-robotics/wiki/Pathfinder/#dependencies). Once the dependencies are installed, navigate to the root directory of the project; The CMakeLists.txt file should be present here. To keep things tidy, it is recommended that you create a separate build directory.
```bash
$ mkdir ./cmake-build
```
Once a build directory has been created, specify the current working directory as the source directory and the newly created directory as the build directory. **If dependencies were installed using vcpkg**, you will also need to set the toolchain to vcpkg by adding `-DCMAKE_TOOLCHAIN_FILE="C:/vcpkg/scripts/buildsystems/vcpkg.cmake"` after `-B`. (note: The path to `vcpkg.cmake` may be different on your system)
```bash
$ cmake -S . -B ./cmake-build
```
The executable can now be built like so:
```bash
$ cmake --build ./cmake-build --target Pathfinder
```
#### Makefile
If you are on Windows, it may be possible to utilize the provided makefile to build an executable. To do so simply run `make` in the pathfinder directory.

### Compiling Properties
Module properties are compiled separately as shared libraries and dynamically linked at runtime. This section will describe how to build the color property. For instructions on how to build your own custom properties, see the associated [wiki page](https://github.com/Modular-Robotics-Group/modular-robotics/wiki/Custom-Properties).
#### CMake
After CMake is set up as described in the [previous section](https://github.com/gShahr/modular-robotics/wiki/Pathfinder/#Compiling), the color property can be built:
```bash
$ cmake --build ./cmake-build --target ColorPropertyLib
```

### Running
#### Command Line Arguments
The pathfinder can utilize several command line arguments. Though no arguments are technically required, it is recommended to at least use `-I` and `-F` as otherwise the program itself will prompt you for paths to the state definitions, and you can't use tab to auto-complete path names at that point. The command line arguments are as follows:
 - `-i` Force ignore properties
 - `-I <Path>` Specify the file to use for the initial state definition
 - `-F <Path>` Specify the file to use for the final state definition
 - `-e <Path>` Specify the scenario file to be exported
 - `-a <Path>` Specify the analysis file to be exported
 - `-m <Path>` Specify the directory to load moves from
 - `-s <Search Method>` Specify the search method to be used
 - `-h <Heuristic>` Specify the heuristic to be used (if applicable)
##### Search Methods
The `-s` command line argument requires you to specify a search method, of which there are three available.
- `BFS` or `bfs` for basic breadth-first search
- `BDBFS` or `bdbfs` for bi-directional breadth-first search
- `A*` or `a*` for A* search
In the absence of the `-s` argument Pathfinder will use A* by default.
##### Heuristics
If you are using A*, there are a variety of heuristics to choose from. To select a heuristic you will need to use the `-h` command line argument, with one of the following arguments:
- "Symmetric Difference" or SymDiff, heuristic is based on the number of modules not in a desired position. Not super effective as a heuristic but very easy to prove admissibility.
- Manhattan, heuristic is based on the Manhattan distance between the current configuration's center of mass and the desired configuration's center of mass.
- Chebyshev, heuristic works the same way as the Manhattan heuristic except it uses Chebyshev distance instead.
- "Nearest Chebyshev", heuristic is the sum of the Chebyshev distance of each module to the nearest desired position.
- MRSH-1, this heuristic uses move data to create a cache which allows each module to get very good information about their best-case distance from the nearest desired position. MRSH stands for Modular Robotic System Heuristic.
#### Execution
To run the program, simply navigate to your build directory and run `./Pathfinder`, with as many command line arguments as necessary. At this point the program is fairly hands-off, it'll perform a search of adjacent configurations until it either reaches the desired state as defined by the final state file or exhausts the search tree (meaning the desired state cannot be reached given the defined moves). If a path to the desired state was found, a scenario file will be produced to be displayed by the [Visualizer](https://github.com/Modular-Robotics-Group/modular-robotics/wiki/WebVis).