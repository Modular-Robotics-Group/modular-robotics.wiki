# Overview
WebVis is an interactive graphics tool for viewing reconfiguration sequences of modular robots entirely within the browser. The public version of the tool can be [accessed here](https://gshahr.github.io/modular-robotics/WebVis/index.html).

# Usage and Controls
The 3D environment is navigable using "Orbit" controls:
* **Rotate** the scene by **left-clicking** and dragging.
* **Move** around the scene by **right-clicking** and dragging.
* **Zoom** in and out of the scene by **scrolling** up or down.

Additional controls are provided in the GUI:
![WEBVIS_CONTROLS](https://github.com/user-attachments/assets/9ec631fe-ea1f-4b75-a7dd-a2cac5640a8e)

1. Scenario Loader - Opens a file browser for the user to upload their own Scenario file.
2. Move Counter - Displays the current move of the active Scenario, out of the total number of moves.
3. Animation Settings - Settings for the speed of animation and whether or not animation should automatically continue after a move is completed.
4. Graphics Controls - Toggles for camera style (perspective vs. orthographic), background color, and lighting ("Fullbright").
5. Animation Controls - Buttons to move forward or backwards through the move sequence defined in the Scenario file.
6. Example Scenario Loaders - Buttons to load example Scenarios to demonstrate the tool's functionality.

# Scenarios
"Scenarios" are pre-specified configurations of modular robots and their moves. They are ordinary text files which follow a strict specification.

## Scenario File Specification
Scenario files are separated into 4 "blocks". Blocks are separated by a single blank line. Each block has one "entry" per line.
1. Block 1 contains metadata about the Scenario. It is exactly 3 entries (lines) long. Line 1 and 2 contain, respectively, a name and description for the Scenario; these can be any non-empty string. Line 3 must be either the text **CUBE** or **RHOMBIC_DODECAHEDRON**: this declares what type of module will be used for the Scenario.
2. Block 2 contains "Group" definitions. Each module must be a part of exactly one Group, which defines the module's color and size. A Group definition consists of 5 comma-separated integer values in the following format:

{Group ID}, {Red value 0-255}, {Green value 0-255}, {Blue value 0-255}, {Size 0-100}

3. Block 3 defines the starting location of each module, as well as the group to which each module belongs. A module entry consists of 5 comma-separated integer values in the following format:

{Module ID}, {Group ID}, {X location}, {Y location}, {Z location}

4. Block 4 defines the sequence of moves the modules will follow when animating the Scenario. A move entry consists of 5 comma-separated integer values in the following format:

{Mover ID}, {Anchor Direction Code}, {Delta X}, {Delta X}, {Delta Z}

'Mover ID' refers to which module should move. 'Anchor Direction Code' is an important specifier which determines *how* the module will move. 

### Anchor Direction Codes
asdf