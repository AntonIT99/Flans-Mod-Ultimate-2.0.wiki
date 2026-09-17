## Pages

- [Commands](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Commands): complete in-game command syntax for ammo, particles, teams gameplay, shoot point debugging, and server administration.
- [Packs Manager](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Packs-Manager): how the optional companion mod distributes and extracts bundled content packs, where files are installed, and how backups work.
- [Mod Config](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Mod-Config): user-facing guide to the generated TOML and properties files for gameplay, client options, content loading, and common setup choices.
- [Encrypted Optional Content](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Encrypted-Optional-Content): authoring and packaging optional encrypted translation and texture replacements.
- [Category System](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Category-System): how to use JSON category files to apply or override content-pack settings for groups of items.
- [Config Reference](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/ConfigReference): legacy content-pack `.txt` type parameters, inherited type behavior, expected formats, defaults, and parser notes.
- [Realistic Vehicle Physics](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Realistic-Vehicle-Physics): optional real-world vehicle data, how it activates, what it replaces, the speed scales and enforced ceilings, and how legacy packs stay unchanged.
- [Helicopter Flight](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Helicopter-Flight): collective, rotorcraft physics, historical performance inputs, legacy fallbacks, and rotor animation.
- [Vehicle Armour and Damage](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Vehicle-Armour-and-Damage): physical armour in millimetres, virtual slopes, P100 penetration, normalized vehicle health, and armour-aware explosions.
- [Penetration System](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Penetration-System): the abstract penetrating-power budget, kinetic derivation from mass and muzzle velocity, what spends it, player armour resistance, and which parts are gated by config.
- [Apocalypse](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Apocalypse): the wasteland dimension, its biomes and generation, the AI-chip trigger and what it costs you, the things that live there, and the full config reference.

## Driveable Controls

Press **Numpad 0** while riding any plane, vehicle, or mecha to move to the next
free, intact seat. Seats are visited in order and wrap from the last passenger
back to the driver; occupied or destroyed seats are skipped. The binding appears
as **Change Seat** in Minecraft's Controls screen and can be rebound.

When an operator enables `/teams vehiclesCanZoom true`, the driver of a ground
vehicle can press **C** to toggle a magnified view. The dedicated **Toggle Driver
Zoom** binding can be rebound. Zoom closes automatically on dismount or when the
server disables it, restoring the player's previous mouse sensitivity.

## Standing on Driveables

Players, mobs, dropped items and AA guns can stand and walk on planes, vehicles
and mecha. The solid shape is the driveable's collision geometry: its collision
meshes when `FancyCollision` is enabled, otherwise its part hitboxes. Destroyed
parts stop being solid.

A hull behaves like terrain. You can step up onto low edges, jump from it, sneak
up to its edge without falling off, and landing on it from a height causes the
same fall damage as landing on the ground. Standing on a deck does not count as
flying for the server's anti-flight check. Anything standing on a moving or
turning driveable is carried and turned with it, and a hull that drives into an
entity pushes it aside.
