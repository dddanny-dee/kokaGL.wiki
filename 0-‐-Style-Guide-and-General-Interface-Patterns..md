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



# Interface Patterns
## Member Variables
Should never be exposed if the class's functionality relies on it.  
Generally should only be used for debugging, prototyping, or passive structs.  

## Member Functions
### Setter Functions
Almost always where assignment should happen, since it enforces error checking and optimization.  

### Getter Functions
Returns read only value or reference for objects >32 bytes.   
Do not optimize return values. Apparently compilers do this for you where trying messes it up.

## Function parameters
Should be passed by reference >32 bytes.  
Example:  
`void func(float3 vec)`  
`void func(float4x4& mat)`  
Should be passed by value <32 bytes.  

## Memory
### Raw Pointers
1. Should be used if
* Invoking a function whose return object points to memory outside of C++
* An underlying object's usage remains within the scope of its declaration

2. Must The underlying object should typically be wrapped in a class that define:
* Allocation and invariants (through construction)
* Copy and move behavior (through class overloads)
* Mutability (through class member functions)
* Return Values (through class member functions)
* Deallocation (through destruction)

### Smart Pointers
Should be used for C++ objects and if all qualifiers in Raw Pointers #2 are met.  

## Polymorphism
This is the only pattern actually used in kokaGL right now. Generally speaking, derived classes should serve as extensions.
Example:  
`Class Window` Abstract class contains shared SDL initialization.  
`Class WindowMetal` Inherits from `Class Window`  
`WindowMetal()` passes applicable parameters to `Window()`  
`virtual ~Window()` runs after ~WindowMetal() is called.  