# NPC Vehicles & Soldiers

The separate NPC Vehicles & Soldiers mod requires Flan's Mod Ultimate and Custom
NPCs. It makes AA guns, mechas, planes and vehicles from loaded content packs
available as Custom NPC models.

## Choosing a model

On Forge 1.20.1 and NeoForge 1.21.1, the Custom NPCs entity model picker groups
Flan models into four folders at the top of the list:

- Flan AA Gun
- Flan Mecha
- Flan Plane
- Flan Vehicle

Click a folder to see the content packs containing that kind of model, then click
a pack to see its models. Click a model to select it and update the preview. The
first row, `..`, goes back one level without changing the selected model.

Models with additional paintjobs open one more level containing `Default` first,
followed by all paintjobs in ID order. Opening that level previews the
default variant; choosing a paintjob updates the skin and saves the variant with
the NPC and its presets. Paintjobs work with both ordinary and simple rendering.
Models with only their default appearance are selected directly.

Flan previews are centered and fitted to the available preview area with a margin,
using the model's rendered geometry, entity dimensions and all driveable part
collision boxes. The rotation slider remains available. Large ships, wide wings
and tall mechas no longer share the fixed zoom of ordinary NPC previews. Preview
framing does not change the NPC's saved size or world collision.

Flan NPC name holograms are raised above the estimated model top, using the same
geometry and collision bounds, plus the NPC's entity height. NPC size and renderer
offsets are included; simple rendering uses the model's own scale. The usual name
visibility, faction colour, title layout and text size remain controlled by Custom
NPCs. This changes the label's rendering position, not the NPC's hitbox.

Search applies to the current list and clears when navigating between folders.
Other Custom NPCs entity models remain available in the top-level list.

This changes how models are listed; existing NPCs and presets keep their model
IDs. Skin selection, model settings and saving continue to use Custom NPCs.

For Forge 1.20.1 repository development runs in IntelliJ, regenerate the launch
configurations with `gradlew genIntellijRuns` after updating the NPC module. The
launch arguments must include `--mixin.config wolffsmodnpcs.mixins.json` as well as
the main mod's mixin configuration; otherwise the picker shows the original flat
model list. NeoForge 1.21.1 loads the NPC mixin configuration from the module's
`neoforge.mods.toml`, so its development runs need no extra launch argument.
