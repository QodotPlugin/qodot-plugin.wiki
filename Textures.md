### Format

.map files store textures as per-face string names in the format `texture-group/texture-name`

These are used to look up actual texture assets at runtime and apply them to mesh geometry during generation.

### Qodot

#### Basic Texturing

Qodot uses the string names stored in a .map file to look up textures from the project's `res://` directory and apply them to the appropriate faces during build-time. This is controlled by the `Base Texture Path` property on the QodotMap node; when looking up a texture, QodotMap will scan the specified folder for texture group subdirectories, then look inside them for a texture file with the extension specified in the `Texture Extension` property.

#### Default Material

As textures need to be applied to a material in order to be displayed on a mesh, Qodot generates the appropriate materials for any found textures. By default, this is a raw `SpatialMaterial` instance created with `SpatialMaterial.new()`, but can be overridden with the `Default Material` property. If set, Qodot will plug the texture into its Albedo slot before applying it to the appropriate face.

#### Override Materials

The default material can be overridden per-texture by creating a SpatialMaterial resource and saving it next to the texture in question with the same name. The extension used for material resource files is controlled with the `Material Extension` property on QodotMap.

#### Automatic PBR Texturing

Qodot supports automatic application of PBR materials provided as sets of loose texture files. In order to use the automatic PBR workflow, create a folder of the same name next to your texture file and populate it with the following PBR channel textures:

* `[texture]_normal[.extension]`
* `[texture]_metallic[.extension]`
* `[texture]_roughness[.extension]`
* `[texture]_emissive[.extension]`
* `[texture]_ao[.extension]`
* `[texture]_depth[.extension]`

If present, Qodot will automatically detect them and slot them into the appropriate texture property of the default `SpatialMaterial` at build time.

This workflow is intended to be used for quick pre-visualization of PBR textures. While it lacks the fine-grained control that comes with defining an override material for each one, it shortens the time between importing a new set of PBR textures and being able to see them applied to your map geometry.