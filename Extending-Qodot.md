##### Note: The following is out-of-date as of 1.4.0 and needs to be updated.

## Implementation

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

## Extending Qodot

By default, Qodot provides basic conversion of brushes into StaticBody and Area nodes based on the presence of 'trigger' in their *.map* classname.

All entities outside of triggers and the default *worldspawn* node used to hold static geometry will be spawned as simple Position3D placholders.

Lights are unsupported out of the box, and lighting levels using the Godot editor is recommended due to the disparity between its rendering model and that of a Quake level editor.

In order to extend Qodot with game-specific entities, you can extend its internal classes and override the functions that form their inheritance interface.

### QodotMap Inheritance Interface

QodotMap's inheritance interface governs whether visual and collision meshes should be generated for a given classname, and provides a way to customize the type of CollisionObject generated when the map is constructed.

#### Methods

##### *should_spawn_brush_mesh(classname: String) -> bool*

Controls the spawning of a MeshInstance for brushes with the given classname. Typically used to differentiate between geometry brushes, triggers and 'point entities' (a.k.a. entities with a position but no brush)

##### *should_spawn_brush_collision(classname: String) -> bool*

Controls the spawning of a CollisionObject for brushes with the given classname. Defaults to true, but can be overridden to implement visual brushes that can be clipped through by the player.

##### *spawn_brush_collision_object(classname: String) -> CollisionObject*

Controls the spawning of collision objects for brushes with the given classname. Typically used to differentiate between solid geometry and triggers.

### QodotEntityMapper Inheritance Interface

QodotEntityMapper's inheritance interface governs the type of node spawned for each entity processed by QodotMap.

#### Methods

##### *spawn_node_for_entity(entity: QuakeEntity) -> Node*

Controls the spawning of a custom node for a given entity. The returned node will be added as a child of the respective entity node during map construction.