Qodot's build system is driven by `QodotMap`, and uses subclasses of `QodotBuildPipeline` and `QodotBuildStep` to govern the series of actions that needs to be undertaken in order to convert a `.map` file into usable scene geometry.

## QodotBuildPipeline

`static func get_build_steps() -> Array`

Returns an array of `QodotBuildStep` instances that define the build order for this pipeline.

This class can be subclassed in order to implement a custom build pipeline, then used with the `Custom Build Pipeline` property in `QodotMapNode`.

## QodotBuildStep

`func get_name() -> String`

Returns a string name that will be printed to the log by `QodotMap` if its `Print to Log` property is true.

`func get_type() -> int`

Returns a value from the `QodotBuildStep::Type` enum to define how this build step should run.

- SINGLE
  - `_run` will be invoked once, with `entity_properties_array` and `brush_data_dict` available in `context`.
- PER_ENTITY
  - `_run` will be invoked once per entity, with the properties from `SINGLE`, `entity_properties` and `brush_data` available in `context`.
- PER_BRUSH
  - `_run` will be invoked once per brush, with the properties from PER_ENTITY, `brush_idx` and `brush_data` available in `context`.

`func get_build_params() -> Array`

Returns an array of string names representing the variable dependencies required to be in `context` when `_run` is invoked. If these cannot be satisfied, an error will be printed to the log and the build will be aborted.

`func get_finalize_params() -> Array`

Returns an array of string names representing the variable dependencies required to be in `context` when `_finalize` is invoked. If these cannot be satisfied, an error will be printed to the log and the build will be aborted.

`func get_wants_finalize() -> bool`

If `true` is returned, `_finalize` will be invoked for this build step once all steps have had their `_run` methods invoked.

`func _run(context: Dictionary) -> Dictionary`

Runs the business logic for this build step in the build system's thread pool. Parameters requested in `get_build_params()` will be available in `context`.

Any keys in the returned Dictionary will be recursively added to the build context for usage by future build steps.
If the returned Dictionary contains a `nodes` key, that key's value will be treated as an 'attach path' and used to programmatically attach nodes to the QodotMap editor tree.

`func _finalize(context: Dictionary) -> Dictionary`

Runs the finalization for this build step on the main thread. Parameters requested in `get_build_params()` will be available in `context`. Primarily used for thread-unsafe actions, such as instantiating visual or physics resources.

Any keys in the returned Dictionary will be recursively added to the build context for usage by future build steps.
If the returned Dictionary contains a `nodes` key, that key's value will be treated as an 'attach path' and used to programmatically attach nodes to the QodotMap editor tree.

### Attach Paths

A basic path to attach a single node to the QodotMap instance would look like this:

`return {
    'nodes': {
        'my_unique_node_key': node_instance
    }
}`

This would cause `node_instance` to be attached to QodotMap on build step completion, and makes it available as a parent for nodes returned by future pipeline steps.

Attaching a node to a parent generated in a previous step would look like this:

`return {
    'nodes': {
        'my_unique_node_key': {
            'my_unique_child_key': child_instance
        }
    }
}`

This would cause `child_instance` to be attached to the `node_instance` created above using its `my_unique_node_key` key in the `nodes` Dictionary.

By using the entity and brush keys made available to build steps, many nodes can be attached to one parent in parallel:

`return {
    'nodes': {
        'my_unique_node_key': {
            get_entity_brush_key(entity_idx, brush_idx): node_created_per_brush
        }
    }
}`

## Spawning game-specific entities

The most common use-case for extending Qodot's build system is to spawn game-specific nodes based on the `classname` property of entities in a `.map` file. Examples include enemies, weapon pickups, doors, moving platforms, among many other possibilities depending on the type of game you're building.

A working example of this can be found in `addons/qodot/src/build/step/build_nodes/build_entity_spawns.gd`, and inherited or copied as appropriate to create a game-specific entity spawning build step, that would be integrated into Qodot via a custom build step.

The `debug_pipeline.gd` custom build pipeline that ships as the default setting for `QodotMap` is a good starting point to base your own build pipelines on.