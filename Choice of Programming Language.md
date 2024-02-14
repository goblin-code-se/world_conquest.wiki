# Choice of programming languages

## Available programming languages
- GDScript
- C#
- C
- C++

### GDScript
An imperative object-oriented programming language with syntax akin to Python.
- direct integration into Godot script editor
- interpreted rather than compiled, making it slightly slower
- full syntax highlighting
- autocomplete
- built-in vector data structure
- no manual garbage collection

### C#
A statically typed object-oriented programming language much older than GDScript.
- manual garbage collection
- requires separate edition of Godot editor with .NET support
- compiled rather than interpreted, making it faster than GDScript
- harder to write scripts in Godot editor: no real syntax highlighting or autocomplete

# Conclusive decision
***Neither C nor C++ are being seriously considered for use in this project.***

The group is heavily leaning toward primary use of GDScript for all game logic in this project.
This is due to the fact that GDScript has been fundamentally built from the ground up to directly integrate with the Godot editor, allowing us to make use of full syntax highlighting, as well as autocomplete for all variables and functions, both built-in and created manually. It is also much easier to keep track of game state with GDScript, as it is much easier to refer to scenes and game objects within scripts. This is noticeably harder to do in the Godot script editor if C# is being used. 

Additionally, Godot is unique in that it has its own built-in script editor, eliminating the need for an external development environment, meaning that more of the work can be done solely in one place if GDScript is used. When C# is primarily used in other game engines, such as Unity, it is expected that programmers will use a completely separate IDE for scripting in their projects. This is the most likely reason why there is a considerable lack of basic features when C# is directly used in the Godot editor. If the team uses GDScript for this project, then we could sidestep this need for an external IDE, and consolidate all of our technical efforts into one place.