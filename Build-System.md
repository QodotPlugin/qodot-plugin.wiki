Qodot's build system is driven by QodotMap, and uses subclasses of QodotBuildPipeline and QodotBuildStep to govern the series of actions that needs to be undertaken in order to convert a `.map` file into usable scene geometry.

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

`func _finalize(context: Dictionary) -> Dictionary`

Runs the finalization for this build step on the main thread. Parameters requested in `get_build_params()` will be available in `context`. Primarily used for thread-unsafe actions, such as instantiating visual or physics resources.