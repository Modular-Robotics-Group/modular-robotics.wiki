# Move Definitions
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
## Values
Move definitions are done in sets, and involve many values to store info about what checks need to be made and how to animate the move when it's exported to the [Visualizer](https://github.com/gShahr/modular-robotics/wiki/Visualization-Tool#block-3-move-definitions).

### moves:
The `moves` array contains all the moves defined in the moveset.

### move/name:
The `name` value contains a name given to a move, which is used during debug output to ensure the move is loaded properly.

### move/order:
The `order` value contains the order of the move, an order 2 move takes place on a 2d plane and may be promoted to an order 3 move, high order moves cannot be demoted.

### move/def:
The `def` array contains all the info needed to tell the [Pathfinder](https://github.com/gShahr/modular-robotics/wiki/Pathfinder) what checks need to be passed in order to make the move. The following symbols are used to set up the def:
* `#` A non-moving module
* `?` Moving module initial position
* `!` Moving module desired position
* `x` Space with no module
* ` ` Space that doesn't need to be checked

### move/permGen:
The `permGen` value will generate $n!*2^n$ moves from a single definition if set to true, where $n$ is the (possibly promoted) order of the move. This way you don't have to have a separate definition for every different orientation of a move.

### move/animSeq:
The `animSeq` array contains a sequence of animation definitions to make exporting to the [Visualizer](https://github.com/gShahr/modular-robotics/wiki/Visualization-Tool) easy. Something worth noting is that in move definitions, the origin is in the top left, not the bottom left, so positive-y is downwards.

# Animation Strings
When filling out the `animSeq` array, strings are used to describe which animation to use for the move alongside an offset. This section exists to keep track of which strings correspond to each animation.
- `"slide"`: A general slide move. This animation simply slides the module to the offset position.
- Corner slide moves. These moves function as if they were split into two general slide moves, moving along a prioritized axis first before continuing to slide the their desired position.
  - `"x-slide"`: X-Slide: Prioritizes sliding along the x-axis
  - `"y-slide"`: Y-Slide: Prioritizes sliding along the y-axis
  - `"z-slide"`: Z-Slide: Prioritizes sliding along the z-axis
- Pivot moves. These moves are described by the direction the pivoting module treats as an "anchor"; To get a feel for how it works, imagine if a module was pivoting from the module below it, this would be a `"pivot-y"` move.
  - `"pivot+x"`
  - `"pivot+y"`
  - `"pivot+z"`
  - `"pivot-x"`
  - `"pivot-y"`
  - `"pivot-z"`
- Rhombic dodecahedron moves. These moves are described in a similar manner to pivot moves, but using the checkerboard lattice for rhombic dodecahedra, which makes things a bit more complicated since there are 12 different positions which a module can treat as an anchor.
  - `"rd+x+y"`
  - `"rd+x-y"`
  - `"rd-x+y"`
  - `"rd-x-y"`
  - `"rd+x+z"`
  - `"rd+x-z"`
  - `"rd-x+z"`
  - `"rd-x-z"`
  - `"rd+y+z"`
  - `"rd+y-z"`
  - `"rd-y+z"`
  - `"rd-y-z"`