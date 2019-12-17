Note: The following is out-of-date as of 1.4.0 and needs to be updated.

### Custom Entities

Qodot can be extended to spawn custom nodes for each entity in a `.map` file.

To do this, subclass `QodotEntityMapper` and override its `QodotEntityMapper::spawn_node_for_entity(entity: QuakeEntity) -> Node` method.

Actual spawning logic will vary on a game-by-game basis, but the typical use-case is to check that the entity's `.map` classname (`entity.properties['classname']`) exists, and then match it against a list of game-specific names that you define.

Case in point, if you have a `bad-guy` entity classname in your TrenchBroom definition file and want all instances of it to spawn an instance of BadGuyClass in Godot, you'd check that the entity classname was equal to `bad-guy` and return a `BadGuyClass.new()`. Qodot would then spawn `BadGuyClass` instances for every appropriate entity at build time.
