Authored by hand by Ari.
# Style Guide
## Source Files
Should use flatcase  
Examples:  
`sourcefile.cpp`  

## External Data
Should use snake_case.  
Examples:
`"SceneName" = "scene_name"`  
`json.at("light_type")`  

## Shaders
Should also use snake case.  
I like to prefix these by primitive type. I consider shader source files to be distinct from source files. This might change.  
Example:  
`primitive_blinnphong.metal`
`billboard_default.frag`

## Variables
Should use camelCase.  
Examples:  
`int number`  
`int anotherNumber`  

## Classes and Functions
Should use PascalCase.  
Examples:  
`class Example`  
`class AnotherExample`  
`void Function()`  
`void AnotherFunction()`  

### Setter Functions
Should be prefixed with 'Set'.  
Examples:  
`void SetMemberVar()`  

### Getter Functions
Should *not* be prefixed unless the returned object is the object's pointer
Example:  
`ExampleClass.MemberVar()`  
Example:  
`ExampleClass* ExampleClass.Get()`  