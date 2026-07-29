# Cats Blender Plugin for Blender 5.x
#### Note Cats is basically on life Support unto Avatar Toolkit is more stable, we will stop pushing updates to Cats once Avatar Toolkit is stable.

The non official version of Cats Blender Plugin which is maintained by Yusarina, Cats is an tool designed to shorten steps needed to import and optimize models into VRChat. Compatible models are: MMD, XNALara, Mixamo, Source Engine, Unreal Engine, DAZ/Poser, Blender Rigify, Sims 2, Motion Builder, 3DS Max and potentially more.

### Please view the readme [here](https://github.com/unofficalcats/Cats-Blender-Plugin-Unofficial-/tree/Welcome)

#### Warning, Cats has changed UI wise, please [click here](https://github.com/unofficalcats/Cats-Blender-Plugin-Unofficial-/wiki/Features) to see the new UI features.

## Blender 5.2 maintenance

The Blender 5.2 version is maintained by **yequ_flac**. The maintained fork is available here:

- [Cats-Blender-Plugin-blender5.2](https://github.com/yequ172672/Cats-Blender-Plugin-blender5.2)

This fork has been tested with Blender 5.2.0 LTS and includes compatibility updates for Blender 5.x Action, material, vertex color, registration, and importer APIs. Blender 5.2 no longer includes the Collada importer in the core build, so importing `.dae` files requires an external Collada importer add-on.

In Blender 5.2, dropping an individual `.pmx` or `.pmd` file into the 3D Viewport routes it through CATS' complete import and armature-fix flow. Blender's FileHandler API matches file extensions, not directory contents; to import a model from a folder, select the model file with CATS' **Import Any Model** button.

For older Blender releases, use the corresponding upstream release from the [official releases page](https://github.com/unofficalcats/Cats-Blender-Plugin-Unofficial-/releases).
