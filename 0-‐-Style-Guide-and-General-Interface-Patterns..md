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
Enforces no-copy on larger objects like matrices.  

## Memory  
### Raw Pointers  
Should be used if and only if:
* Invoking a function whose return object points to memory outside of C++.
* The underlying object's usage must be within the scope of it's declaration  

These type of objects should typically be wrapped in a class that define:  
* Allocation and invariants (through construction)
* Copy and move behavior (through class overloads)  
* Mutability (through class member functions)
* Return Values (through class member functions)  
* Deallocation (through destruction)

### Smart Pointers
Should be used for pure C++ objects or where the criteria specified in the Raw Pointer section is met. 