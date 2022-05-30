# Overview

The blender suite contains several tools for manipulating objects and exporting them to be used with the rest of the suite. Its primary function is to rename meshes to their materials and export a list of textures being used. For each of these functions, you'll need to be selecting a set of objects first.

### List Materials
Creates a list of materials and meshes to be used with LazyMat and img2nutexbGUI. This is stored as a text file, which you can choose where it saves to
### Rename to Material
Renames the given meshes to their material. It'll still have the .0n suffix but don't worry, the other programs in the suite will take that into account.
### Separate and Presevere Materials
Sometimes when you hit Edit>Mesh>Seperate By Material, the separated pieces lose their material info. It's really painful when you have objects that contain 5+ materials! No need to fear, this program will separate the mesh and keep its materials intact. Separate parts can be stored in an alternate collection or can replace the original mesh.
### Rename Maps
This renames all UV and Vertex maps to specific names:

<table><tbody><tr><td>&nbsp;</td><td>UV Map</td><td>Vertex Color Map</td></tr><tr><td>Active Map in Render</td><td>map1</td><td>colorSet1</td></tr><tr><td>First non-active map</td><td>bake1</td><td>colorSet2</td></tr><tr><td>Remaining maps</td><td>mapN</td><td>colorsetN</td></tr></tbody></table>