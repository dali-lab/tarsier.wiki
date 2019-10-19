# Baking Lighting
To bake lighting onto a prefab, add the script **PrefabLightmapData** as a component of the desired prefab. ([This script was written by Alejandro Castedo, and provided by Intel](https://software.intel.com/en-us/articles/code-sample-lightmapping-code-for-prefabs-in-unity)). 
Once the script is attached, make sure there is an instance of the prefab in the scene, go to **Assets -> Bake Prefab Lightmaps**. This should save the lightmap data as a component of the prefab.
Now, whenever the prefab is instantiated, it should keep the lighting from the original scene.
### Things to keep in mind
Make sure the lights you wish to bake into a prefab have their type set to **Baked**.
Additionally, make sure the prefab is set to **Static**, so Unity knows it won't move and that light can be baked into it.
# Building with Baked Prefabs
If prefab lighting does not work properly in your baked scene, go to **Edit -> Project Settings -> Graphics** and scroll down to **Shader Stripping**. Change Lightmap Modes to Custom, and mess around with it until it works.