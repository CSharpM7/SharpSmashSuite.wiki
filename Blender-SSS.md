# Overview

The blender suite contains several tools for manipulating objects and exporting them to be used with the rest of the suite. Its primary function is to rename meshes to their materials and export a list of textures being used. For each of these functions, you'll need to be selecting a set of objects first.

### List Materials
Creates a list of materials and meshes to be used with LazyMat and img2nutexbGUI. This is stored as a text file, which you can choose where it saves to
### Rename to Material
Renames the given meshes to their material. It'll still have the .0n suffix but don't worry, the other programs in the suite will take that into account.
### Separate and Presevere Materials
Sometimes when you hit Edit>Mesh>Seperate By Material, the separated pieces lose their material info. It's really painful when you have objects that contain 5+ materials! No need to fear, this program will separate the mesh and keep its materials intact. Separate parts can be stored in an alternate collection or can replace the original mesh. This is a pretty intensive operation, so save beforehand!
### Rename Maps
This renames all UV and Vertex maps to names compatible with carlos' smash ultimate tools:
<table><tbody><tr><td>&nbsp;</td><td>UV Map</td><td>Vertex Color Map</td></tr><tr><td>Active Map in Render</td><td>map1</td><td>colorSet1</td></tr><tr><td>First non-active map</td><td>bake1</td><td>colorSet2</td></tr><tr><td>Remaining maps</td><td>mapN</td><td>colorsetN</td></tr></tbody></table>

### Join Like Objects
Tired of combing through 100+ meshes in StudioSB? This will combine ALL meshes that have the same material! This operation will rename Maps and Objects, so save beforehand!

### (Deprecated) Vertex Group From Materials
The planned method of separating objects, but was never finished due to bpy being a nightmare. If possible, this would shave several seconds off the compile time for Separate

### (Deprecated) Swap Materials
Swaps materials to their Smash Ultimate Tools counterpart. Only useful if you have used the Ultimate Tools to import a material, though it does let you skip the Matlab step if you get it to work.

# Suggested Workflow
After importing a mesh and assigning the proper materials, you first will want to separate everything by material. Some meshes contain multiple materials, but with StudioSB a mesh can only be assigned one material. Afterward, you can join like objects if you want to cut down on the number of meshes. This technically won't save too much space, but it helps for organization. Next, you'll want to rename each mesh to their material, if you used Join Like Objects, this step might not be necessary. Lastly, use List Materials to create a text file to use with LazyMat and img2nutexbGUI