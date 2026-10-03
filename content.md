# Content types

Choose the narrowest supported definition for the job. Inheritance is currently the safest way to add content because the Core prefab retains its tested rig and mechanics while JSON changes published fields and artwork.

Unsupported Unity components and arbitrary class names cannot be selected from JSON.

Experimental authored stages can also use [stage scripts](content-stage-scripts) for bounded event sequences, state, notifications, signals, and object activation without loading executable mod code.

| Goal | Start here | Good first example |
| --- | --- | --- |
| Replace a published sprite or sound | [Asset patches](content-asset-patches) | `ExampleMods/simple-nerf-gun` |
| Add or change clothing | [Clothing](content-clothing) | `ExampleMods/authored-hairstyles` |
| Add an enemy | [Enemies](content-enemies) | `ExampleMods/zombie-1-template` |
| Add a weapon or usable | [Weapons and items](content-weapons-and-items) | `ExampleMods/additive-nerf-pistol` |
| Add a stage | [Stages and maps](content-stages-and-maps) | `ExampleMods/training-yard-stage` |
| Script a stage sequence | [Stage scripts](content-stage-scripts) | `ExampleMods/tiled-training-yard` |
| Add objectives or game rules | [Challenges, difficulties, and rules](content-rules) | `ExampleMods/survival-sprint-mode` |

For every available pack, see the [example pack index](reference-example-packs). Exact fields and numeric bounds are listed in the [schema index](reference-schemas).
