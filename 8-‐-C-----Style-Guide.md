# Variables should use camelCase.
Examples:
`int number`
`int anotherNumber`
# Classes and functions use PascalCase.
Examples:
`class Example`
`class AnotherExample`
`void Function()`
`void AnotherFunction()`
## Setter functions should be prefixed with 'Set'. 
Examples:
`void SetMemberVar()`
## Getter function should not be prefixed unless it is returning itself or an underlying pointer.
Example:
`ExampleClass.MemberVar()`
`ExampleClass* ExampleClass.Get()`
# External data should use snake_case.
`json.at("shader_name")`