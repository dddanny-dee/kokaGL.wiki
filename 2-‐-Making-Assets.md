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

(Authors note: I think this hassle is because most of Blender's shaders try to model physical light and most AO map implementations break the PBR model they adhere to.)

Below is an example of a material in Blender that is compatible kokaGL. (Though, this doesn't let you preview the AO Map)
<img src="https://private-user-images.githubusercontent.com/79033264/639970596-78672345-f96a-4556-96f8-15b3381607f6.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODc0NzQ1NzgsIm5iZiI6MTc4NzQ3NDI3OCwicGF0aCI6Ii83OTAzMzI2NC82Mzk5NzA1OTYtNzg2NzIzNDUtZjk2YS00NTU2LTk2ZjgtMTViMzM4MTYwN2Y2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjA4MjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwODIzVDA4Mzc1OFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTQyNTNiNmQ0M2E1ZDk5ZmU4MjZmMWQ0NTM5ZWQxNGIxYTE3ZDZkNmM2NzU1ZjQ2ODU3ODgxNWIzZjNhNDg1NGImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.Lfcc4ATSPwSCvjPIE5Pvfvgq286j8_m9NaGpddIFnL8"/>