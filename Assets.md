## Model limitations

**glTF 2.0 is the only supported file format for model loading.**

As of v0.7.0, kokaGL's model parser does NOT support the following from the glTF 2.0 specification:
 - Skinning
 - Animation
 - Multiple Scenes [(deprecated in glTF 2.1, but worth mentioning)
 - Lights (extension, wip)
 - Camera (extension, wip)

It does, however, support the following features.
 - Scene node transformation
 - Multi-mesh loading
 - Multi-material mesh loading
 - PBR+ material texture components.

## Blender Configuration

kokaGL's model parser was designed with Blender's (.glb/.gltf) default export presets in mind.

However, there is a caveat related to Ambient Occlusion maps. The ```glTF 2.0 format``` add-on must be enabled in Blender's settings to enable the ```glTF Material Output``` node, which intakes an AO map. This tells the exporter to pack the AO map in the Occlusion channel, along with Roughness and Metallics.

Below is an example of a material in Blender that is compatible kokaGL. (Though, this doesn't let you preview the AO Map)
![A PBR Material that is compatible with kokaGL](<img width="1206" height="646" alt="image" src="https://github.com/user-attachments/assets/1478ff58-8768-45c6-b18c-f341ecd9cdff" />)

(Authors note: I think this hassle is because Blender's shaders try to model physical light. Most AO maps break the PBR model they adhere to.)