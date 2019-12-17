![](https://i.ibb.co/S3n4j4b/header.png)

QodotMap is the main user-facing element of Qodot. It reads a *.map* file from disk and turns it into usable level geometry and entity nodes.

![](https://i.ibb.co/H288k6y/reload.png)

Regenerates the map when clicked.

![](https://i.ibb.co/zFkPD34/print-to-log.png)

If checked, prints additional profiling information to the log during build.

![](https://i.ibb.co/34FWbwd/map-header.png)

Section for properties that deal with the map file itself.

![](https://i.ibb.co/ZG606p2/map-file.png)

Path to the map file that should be parsed. Can be a resource path, or an absolute operating system path.

![](https://i.ibb.co/YXx10Xs/inverse-scale-factor.png)

Used to convert from Quake units to arbitrary scene units; map coordinates are divided by this value during parse.

The default of *16* is a best-effort mapping from Quake 3's *1 Unit = ~1 Inch* coordinates to Godot's preferred metric measurement.

![](https://i.ibb.co/mNQkD5c/build-header.png)

Section for properties that control how the map file is built.

![](https://i.ibb.co/JCRh3qT/visual-build-type.png)

Controls how the visual representation of the map will be built.

![](https://i.ibb.co/V2scT9P/visual-build-options.png)

- None
  - No visuals will be built
- Material Meshes
  - Build a single mesh with one surface per material
- Material Meshes Per Entity
  - Same as Material Meshes, but with one mesh per entity
- Material Meshes Per Brush
  - Same as Material Meshes, but with one mesh per brush
- Atlased Mesh
  - Build one mesh with a single surface, bake textures into an atlas, and bake atlas coordinates into vertices
- Atlased Mesh Per Entity
 - Same as Atlased Mesh, but with one mesh per entity
- Atlased Mesh Per Brush
 - Same as Atlased Mesh, but with one mesh per brush

Generally-speaking, single-mesh visual builds will be more performant, but less friendly to culling plugins that operate on the scene tree. Godot will cull out-of-frame geometry under the hood as of 3.1.x, and is planned to do the same for occluded geometry in 4.x, but any intermediary solutions will need a finer-grained tree structure in the meantime.

Atlased Mesh is more performant than Material Meshes, but does not support lightmap baking or PBR materials as of 1.5.0.

![](https://i.ibb.co/WnMSTfG/static-collision-build-type.png)

Controls how the static collision representation of the map will be built.

![](https://i.ibb.co/jZD7Npw/collision-build-options.png)

- None
  - No static collision will be built
- Convex Single
  - Builds a single convex hull encompassing the entire map
  - Best for non-mapping use cases such as prop modelling
- Convex Per Entity
  - Builds one convex hull for each entity
  - Best for non-mapping use-cases, or workflows that lean heavily onto fine-grained brush grouping
- Convex Per Brush
  - Builds one convex hull for each brush
  - Best runtime performance, but excessive node counts may impact editor performance for large maps
- Concave Single
  - Builds a single concave trimesh encompassing the entire map
  - Less performant than convex hulls at runtime, but packs all collision into a single node
- Concave Per Entity
  - Same as Concave Single, but creates one concave trimesh per entity
  - Less performant than Concave Single, useful for workflows that separate a map out into large room groups
- Concave Per Brush
  - Same as Concave Single, but creates one concave trimesh per brush
  - Least performant, no clear use case as brushes are guaranteed to be convex

![](https://i.ibb.co/31bVwvG/trigger-collision-build-type.png)

Controls how a map's trigger volumes are built

![](https://i.ibb.co/hMcM1jZ/area-build-options.png)

- None
  - No trigger collision will be built
- Area
  - Converts entities with 'trigger' in their name into Area nodes with an appropriate convex collision shape

![](https://i.ibb.co/0qHDWD9/entity-spawn-build-type.png)

Controls the spawning of game-specific entities.

![](https://i.ibb.co/LN0qyrS/entity-spawn-options.png)

- None
  - No entity spawns will be built
- Entity Spawns
  - Spawns OmniLight and SpotLight nodes for Quake-style light entities
    - Lighting values are an inaccurate approximation of Quake values as of 1.5.0
  - Spawns Position3D nodes for unrecognized entities

![](https://i.ibb.co/jJvSp7q/static-lighting-build-type.png)

Controls the building of static lighting.

![](https://i.ibb.co/1XR9y43/static-light-build-options.png)

- None
  - No static lighting will be built
- Unwrap UV2
  - Built meshes will have their UV2 unwrapped for lightmapping

![](https://i.ibb.co/T0s6QB2/use-custom-build-pipeline.png)

If checked, the build dropdowns will be ignored and build flow will be delegated to the script selected in the Custom Build Pipeline property.

![](https://i.ibb.co/bsJF4D4/custom-build-pipeline.png)

Points to a QodotBuildPipeline subclass defining a custom set of build steps.

![](https://i.ibb.co/FHQgwqf/textures-header.png)

Section for properties that deal with texture data.

![](https://i.ibb.co/qyPsnPJ/base-texture-path.png)

The base search path for texture files. Qodot will scan this for subdirectories when processing a map's texture list, and load textures and materials from them as appropriate.

![](https://i.ibb.co/2NnLXtX/texture-extension.png)

The file extension used to search for loose texture files.

![](https://i.ibb.co/Yb5p6Qv/texture-wads-example.png)

Controls the loading of textures from Quake-format texture WADs.

![](https://i.ibb.co/dWNGVCc/materials-header.png)

Section for properties that deal with material data.

![](https://i.ibb.co/JBWsWNG/default-material.png)

The default material applied to loose, non-overridden textures loaded during map generation.

![](https://i.ibb.co/hKG3n7g/material-extension.png)

The file extension used to search for material overrides.

![](https://i.ibb.co/W5XYCpH/threading-header.png)

Section for properties dealing with threaded building.

![](https://i.ibb.co/gZkj1HB/max-build-threads.png)

Max number of pooled threads to spawn during build.

Optimal value will vary system-by-system, higher means better paralellism and faster builds. Diminishing returns are introduced as the optimal thread count is exceeded, so it's recommended to profile build speed using the Print To Log property in order to determine the correct amount for your setup.

![](https://i.ibb.co/0FMYFB2/build-bucket-size.png)

The number of jobs each thread should process before returning their results to the build system and starting a new batch of jobs.

Optimal value is roughly `job count / max threads`, which would cause the entire map to be processed in one batch across the available threads with a minimal amount of time spent exchanging data with the build system. Job count can be roughly calculated by `max(entities in map, brushes in map)`.
