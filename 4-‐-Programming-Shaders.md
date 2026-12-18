# Outdated Information! Will update when finalized! 

## Global Uniforms Available

### Primary viewport uniforms
 - ```mat4 viewportMatrix```
 - ```mat4 viewportOrientation```
 - ```vec3 viewportPosition```

### Scene light uniforms
As of v0.7.0, only 4 lights are supported. 
Lights are stored as a struct defined like this:
 - ```vec4 color```
 - ```vec3 position```
 - ```int padding```
 - ```vec3 direction```
 - ```int type``` (I regret this one)

You would access a light's members by doing Light[n] where n >= 0 and n < 4.

### Misc uniforms
 - ```int time``` (milliseconds in integers since program epoch)

## Mesh Material Bindings

### Blinn-Phong
 - ```sampler2D baseColor```

### PBR
 - ```sampler2D baseColor```
 - ```sampler2D orm```
 - ```sampler2D normal```

### Depth Map
 - ```(none)```

## Billboard Bindings

### Default
- ```sampler2D baseColor```