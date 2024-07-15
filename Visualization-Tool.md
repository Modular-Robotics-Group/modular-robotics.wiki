# Overview
The Visualization program/"vistool" is an interactive graphics tool for viewing reconfiguration sequences of modular robots.

[Brief demonstration video](https://www.youtube.com/watch?v=TnAOVXU0Boo)

# Compiling
The vistool is compiled using Make. Simply run the 'make' command from the /Visualization/ directory. Windows x64 compilation uses MinGW-g++, which can be obtained using Cygwin. ARM compilation uses clang++ and is currently only tested on Mac M1 devices.

## Libraries/Dependencies
A number of static libraries are compiled directly into the vistool executable.
* GLFW3 -- For creating windows, establishing OpenGL contexts, and handling user input
* GLAD -- (header-only) For convenient loading of OpenGL function pointers
* GLM -- (header-only) Maths library designed for use with OpenGL

# Basic Usage
## Running the Program
After compilation, run the program ("main" or "main.exe") from the command-line. Specify a Scenario file to use by giving the program a command-line argument. (Scenario files must be located in the /Scenarios/ subfolder).

## Controls
* Spacebar -- Toggle animation
* Scroll up/Scroll down -- Zoom in/out
* W/A/S/D -- Navigate the world (forward/strafe-left/backward/strafe-right)
* E/D -- Navigate the world (up/down)
* Right-click -- Hold right-click and move the mouse to look around/change the camera's orientation
* R -- Reset the camera's orientation to the default location
* P -- Toggle between perspective (default) and orthographic projection

# Scenarios
![bzCTPjS](https://github.com/user-attachments/assets/d7459b03-1998-4a66-b1f4-2bce85069fca)
"Scenarios" are pre-specified configurations of modular robots and their moves. They are stored in "Scenario Files" typically suffixed with .scen. Scenario files should be located in the /Scenarios/ subfolder. A Scenario can be loaded by running the vistool with the name of the Scenario as a command-line argument. (E.g. a Scenario 'example_scenario.scen' can be loaded by running 'main.exe example_scenario"

## Coordinates
The vistool operates in a right-handed coordinate system. When the program is launched, the camera is initialized facing the negative-z direction, from a location of x=0, y=0, z>0. In this orientation, the positive-x is towards the right of the screen; positive-y is towards the top of the screen; and positive-z is facing away from the screen (towards you).

## Structure of a Scenario File
Scenario files are broken into 3 blocks. Each block contains one or more lines containing comma-separated integer values. Blocks are separated by a blank line. Any text after a double-backslash (//) will be treated as a comment.

### Block 1: Group Definitions
Each module in a Scenario file must be part of a "Group", which specifies the module's color and size. This block defines each of these groups. A group entry is structured as:

{Group ID}, {Red value 0-255}, {Green value 0-255}, {Blue value 0-255}, {Scale factor 0-100}

### Block 2: Module Definitions
This block defines the starting location of each module, as well as the group to which each module belongs. A module entry is structured as:

{Module ID}, {Group ID}, {X location}, {Y location}, {Z location}

### Block 3: Move Definitions
This block defines the sequence of moves the modules will follow when animating the Scenario. Every move specifies a "mover", and an "anchor direction code". The "mover" is simply the module ID of the module to move. The anchor direction code is an integer in the range [-3, 6]:

* -3: Sliding move, prioritizing motion along the z-axis
* -2: Sliding move, prioritizing motion along the y-axis
* -1: Sliding move, prioritizing motion along the x-axis
* 0: Sliding move, generic (module will slide in a straight line to its destination)
* 1: Pivot move which "pulls away" from the +x face of the module
* 2: Pivot move which "pulls away" from the +y face of the module
* 3: Pivot move which "pulls away" from the +z face of the module
* 4: Pivot move which "pulls away" from the -x face of the module
* 5: Pivot move which "pulls away" from the -y face of the module
* 6: Pivot move which "pulls away" from the -z face of the module

A move entry is structured as:

{Mover ID}, {Anchor Direction Code}, {Delta x}, {Delta y}, {Delta z}

#### Sliding moves
Sliding moves can be specified by giving a negative value for the anchor ID. For "combined"/"corner" sliding moves, the value corresponds to the axis of the first slide: -1 for the x-axis, -2 for the y-axis, and -3 for the z-axis. For example: an entry of '8 -3 0 1 -1' encodes a move which will translate module ID 8 +1 in the y direction and -1 in the z direction. Because the anchor ID is set to -3, the z-translation will occur first, followed by the y-translation. 