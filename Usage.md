### In-Editor

Qodot's primary use case is as a bridge to an external map editor, allowing the user to iterate on a *.map* file outside of Godot, then come back and see the changes immediately.

To bring a *.map* file into the editor, add it to your Godot project and it will be imported automatically. Then, add a `QodotMap` (or derived class) to a scene and and point it to your *.map* file and texture directory:

![](https://i.ibb.co/mcj1Jtx/qodot-map-setup.png)

After that, click on the Reload property any time you wish to update the map geometry.

Any Quake-compatible map editor can be used to generate *.map* files, but [TrenchBroom](https://github.com/ShiftyAxel/Qodot/wiki/TrenchBroom) is recommended and directly supported.

### Runtime

Qodot can also be used to generate maps at runtime, allowing an exported game to load levels prepared without need of the Godot editor.

To load a map at runtime, create an instance of the `QuakeMapReader` class from GDScript and call its `QuakeMapReader::read_map_file(file: File) -> QuakeMap` method.

To convert the QuakeMap instance into usable level geometry, pass it into `QodotMap::set_map(map: QuakeMap)`.
