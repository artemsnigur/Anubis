# Replacing the placeholder models

Every character has a node `Visual/Rig`. It is a placeholder built in code (`HeroRig`,
`MummyRig` and so on). `ModelRig` ([scripts/rigs/model_rig.gd](../scripts/rigs/model_rig.gd))
plays any imported model in its place.

1. **Import the model.** Copy a `.glb` or `.fbx` file to `assets/models/`, open *Advanced
   Import Settings*, select the `Skeleton3D` and create a `BoneMap` with the profile
   `SkeletonProfileHumanoid`. Turn on *Overwrite Axis* and *Fix Silhouette*, then reimport.
2. **Swap the rig.** In `scenes/player/player.tscn` delete `Visual/Rig` and add a `Node3D`
   named `Rig` with the script `model_rig.gd`.
3. **Set it up** in the inspector: `model_scene`, `model_rotation_y_deg` (180 for glTF),
   `model_scale`, `weapon_scene` and `socket_bones`, which says where the weapon goes.
4. **Name the animations** in an `AnimationMap` resource, for example `idle` → `Idle`,
   `light_1` → `Sword_Slash_1`, `dodge` → `Roll`. `fallbacks` covers missing clips.
5. **Adjust the timings** in `resources/attacks/player_*.tres` to the new clips. Events
   such as "hitbox on" and footsteps are inserted into the clips automatically.

Enemies work the same way (`scenes/enemies/*.tscn`). For models that are not human, give
the real bone names in `socket_bones`.

`tests/model_rig_test.gd` runs through all of this with a model built in code.

Check the licence of every model you add and list it in [CREDITS.md](../CREDITS.md).
