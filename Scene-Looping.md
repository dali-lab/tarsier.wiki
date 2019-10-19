# Chunk Controller
This GameObject should be added to any scene that you wish to loop. It performs initial setup for the scene grid, and ensures that the Camera Rig loops.
Make sure it has a component for the **LoopScene** script.

# LoopScene.cs
This script creates a looping world by creating a grid out of a single prefab, and keeping a GameObject within its central square.
The script takes three public variables: Camera Rig, Chunk, and Grid Size.
### Camera Rig
This is the GameObject that the script will keep within the grid's central square. If its transform's position exceeds the bounds of the central square, Camera Rig will be teleported to the opposite side.
When building for the Oculus Quest using VRTK, Camera Rig should be set to **OVRCameraRig**, a child of VRTK_SDKManager.
However, when testing a scene using the simulator, it should be set to **VRSimulator_CameraRig**
### Chunk
This GameObject is what to build the grid out of. It should be set to a prefab that contains the whole scene.
The first child of Chunk **must** be the floor of the scene, as this is what's used to determine Chunk's length and width. Make sure that Chunk's prefab has lighting directly baked onto it, so that the grid is lit when instantiated. ([See instructions here](https://github.com/dali-lab/tarsier/wiki/Baking-Light-onto-Prefabs))
### Grid Size
This integer is the number of rows and columns of the grid. If odd, Camera Rig will be kept within the central tile. If even, Camera Rig will be kept within the center of the central four tiles.