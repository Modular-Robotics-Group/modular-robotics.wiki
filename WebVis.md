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
![bzCTPjS](https://github.com/user-attachments/assets/d7459b03-1998-4a66-b1f4-2bce85069fca)
"Scenarios" are pre-specified configurations of modular robots and their moves. They are stored in "Scenario Files" typically suffixed with .scen. 