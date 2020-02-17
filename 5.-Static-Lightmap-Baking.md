Qodot supports Godot's static lighting pipeline with a UV2 Unwrap option as of 1.5.0.

## Lightmap Volumes

In order to bake static lighting for a map, it must be covered with a set of BakedLightmap volumes in the editor. How many are necessary will depend on the side of your map and number of lights- if you try to bake too much at once the editor will crash, so larger maps will need to be split into multiple volumes.

There are some limitations to be mindful of when doing this:
- Each mesh will generate one lightmap texture per volume, but can only be affected by a single lightmap volume
  - Meshes overlapping multiple BakedLightmap volumes will draw from whichever one is lower in the scene tree
  - This means large maps are infeasible to bake lighting for using the single-mesh visual pipelines.
    - Grouping rooms into entities and using a per-entity visual pipeline is the recommended structure for large maps

- BakedLightmap volumes need to have their Image Path property manually set to separate folders
  - Lightmaps are saved alongside the scene file by default, which causes overwrites

- The editor will only update multiple lightmap volumes on scene reload
  - Be sure to save and reload your scene after baking multiple volumes in order to see correct results

## Lighting Behaviours
- Energy vs Indirect Energy
  - Energy is used for dynamic lighting
  - Indirect energy is used for static lighting

- Light Settings
  - Bake Indirect is used to supplement dynamic direct lighting with baked indirect lighting
    - Results in a hybrid baked + dynamic light
  - Bake All is used to bake both direct and indirect lighting
    - Dynamic lights set to Bake All must be hidden in the editor post-bake for correct results

- ConeTrace vs RayTrace
  - ConeTrace
    - More accurate to dynamic lighting system
    - Similar metrics, so light settings are easily transferable
    - Shorter bake times on account of a simpler algorithm
    - Global illumination / sky lighting
      - Activated by setting `Propagation` to 1
      - Controlled by baked directional lights
  - RayTrace
    - Better quality overall
    - More accurate to real-world light behavior
    - Metrics are incompatible with dynamic lighting system
      - Requires more art time to refine
    - Some unexpected behavior with certain light types
      - SpotLight uses both Energy and Indirect energy for baked lighting in RayTrace mode

- Using a Node as the parent of a BakedLightmap will break it out of the scene hierarchy
  - This allows the user to group meshes and lights together for baking in isolation

## General Tips
- The lightmap baking process is crash prone, particularly when using multiple BakedLightmap volumes
  - Make sure to save before and after every bake

- Larger maps should be saved as .scn instead of .tscn in order to minimize saving and loading overhead
