### QodotMap

QodotMap is the main user-facing element of Qodot- it takes a QuakeMapFile object imported from a *.map* file and turns it into usable level geometry and entity nodes.

#### Properties

##### Reload

Regenerates the map when clicked.

##### Mode

Decides how the *.map* file should be rendered.

- *Plane Axes* - Debug visualization of raw plane data
- *Face Point*s - Debug visualization of intersecting plane vertices
- *Brush Meshes* - Full mesh representation with collision

##### Inverse Scale Factor

Used to convert from Quake units to arbitrary scene units; map coordinates are divided by this value during conversion into meshes.

The default of *16* is a best-effort mapping from Quake 3's *1 Unit = ~1 Inch* coordinates to Godot's preferred metric measurement.

##### Autoload Map Path

The file path to your map.

ex. *res://Maps/MyMap.map*

##### Base Texture Path

The base search path for textures defined in the map file.

Quake maps use an extensionless '[package]/[texture]' format, so textures should be grouped into subdirectories.

ex. *res://Textures/base/my-texture.png*

##### Texture Extension

The file extension appended to quake-format texture names. Plain image formats are recommended for easy interoperation with map editors.

ex: *.png*, *.jpg* or *.tres*

##### Entity Mapper

A script reference to the QodotEntityMapper-derived class used to spawn custom nodes.

### QodotEntityMapper

QodotEntityMapper is assigned to QodotMap as a Script reference, and used to spawn custom nodes for map entities.

The default behaviour returns a Position3D node for anything that isn't the worldspawn or a classname containing 'trigger'.
