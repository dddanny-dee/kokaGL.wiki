# Style Guide
## Variables  
Should use camelCase.  
Examples:  
`int number`  
`int anotherNumber`  

## Classes and functions use PascalCase.  
Examples:  
`class Example`  
`class AnotherExample`  
`void Function()`  
`void AnotherFunction()`  
### Setter functions should be prefixed with 'Set'. 
  
Examples:  
`void SetMemberVar()`  

### Getter function should *not* be prefixed.
Example:  
`ExampleClass.MemberVar()`  
#### Unless the return type is a pointer or an underlying object.  
Example:  
`ExampleClass* ExampleClass.Get()`  
## External data should use snake_case.  
`json.at("shader_name")`  


# Interface Patterns  
## Member variables.  
Should never be exposed if the class's functionality relies on it.  
Generally should only be used for debugging, prototyping, or passive structs.  
## Member functions  
### Setter functions  

Almost always where assignment should happen, since it enforces error checking and optimization.  
### Getter Functions  

Enforces no-copy on larger objects like matrices.  
## Memory  
### Raw Pointers  

Should be used if and only if:
* Invoking a function whose return type points to memory outside of C++.
* This object's usage must be within the scope of it's declaration

These type of objects should typically be wrapped in a class that define:  
* Allocation and invariants (through construction)
* Copy and move behavior (through class overloads)  
* Mutability (through class member functions)
* Return Values (through class member functions)  
* Deallocation (through destruction)

### Smart Pointers
Should be used for pure C++ objects or where the above list is accounted for. 