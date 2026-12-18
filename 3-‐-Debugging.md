# Debugging
## Overview
I have configured this project to run with an -O2 level of optimization, since going lower than this makes file parsers very slow.  
`cmake --presets debug`  
`cmake --build build/debug`  
This works on Linux, MacOS, and Windows.

## Debug Flags
Classes with complex runtime behavior should have a flag that enables verbose logging.

## Logging
Please avoid std::cout and std::cerr. Instead use std::print and std::println.

## Asserts
Preferred when moving around and compiling source code. Public functions should use runtime error checking.

## Exceptions
Only throw runtime errors when state is non-recoverable. (eg. Failed to get a Metal Device)