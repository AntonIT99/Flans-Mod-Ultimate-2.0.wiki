Updated for version 2.3.

See [Optional Mod Compatibility](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Optional-Mod-Compatibility) for external mod integrations, supported Minecraft versions, features and download/source links.

## Gameplay

- [Teams](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Teams): player guide to joining teams, classes, respawning, Deathmatch, Team Deathmatch, Capture the Flag, Zombies, voting, ranked loadouts, rewards, and in-game arena setup.
- [Teams Command Centre](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Teams-Command-Centre): the operators' screen (F7 or `/teams admin`) for maps, the rotation, rules, server settings, factions, skirmishes, wars and bots, without typing commands.
- [Apocalypse](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Apocalypse): the wasteland dimension, its biomes and generation, the AI-chip trigger and what it costs you, the things that live there, and the full config reference.

## Vehicles and Aircraft

The **FMU: Ships** creative tab follows **FMU: Vehicles**. Water-only boats and ships appear there instead of Vehicles, including legacy ships stored as planes with disabled pitch and roll controls. Amphibious ground vehicles remain in Vehicles, and seaplanes remain in Planes. Definitions marked `EpicShip` also qualify. Ship paintjobs follow the usual creative inventory setting.

- [Driveable Controls](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Driveable-Controls): detailed player controls for seats, weapons, ground vehicles, mechas, aircraft, optics, inventories, ammunition, and standing on moving driveables.
- [Vehicle Optics](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Vehicle-Optics): vehicle and seat scopes, middle-mouse controls, thermal/night sights, camera anchors, rangefinding and optics HUD configuration.
- [Helicopter Flight](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Helicopter-Flight): collective, rotorcraft physics, historical performance inputs, legacy fallbacks, and rotor animation.
- [Vehicle Armour and Damage](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Vehicle-Armour-and-Damage): physical armour in millimetres, virtual slopes, P100 penetration, normalized vehicle health, and armour-aware explosions.
- [Damage and Destruction Effects](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Damage-and-Destruction-Effects): smoke, fire, steam and sparks by part, how each kind of machine dies, pieces shot off, burning wrecks, and NPC vehicles.
- [Realistic Vehicle Physics](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Realistic-Vehicle-Physics): optional real-world vehicle data, how it activates, what it replaces, the speed scales and enforced ceilings, and how legacy packs stay unchanged.

## Weapons and Combat

- [Fire Rate and Reloading](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Fire-Rate-and-Reloading): how cadence and reload time resolve for guns, AA guns and driveable weapon banks, sub-tick rates, magazines and `ReloadRounds`, and which round a vehicle has chambered.
- [Penetration System](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Penetration-System): the abstract penetrating-power budget, kinetic derivation from mass and muzzle velocity, what spends it, player armour resistance, and which parts are gated by config.

## Setup and Server Administration

- [NPC Vehicles & Soldiers](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/NPC-Vehicles-and-Soldiers): selecting Flan NPC models by model kind and content pack.
- [Teams Bots](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Teams-Bots): NPC soldiers, squads and vehicles that fight Teams rounds, with force sizes, budgets, tickets, markers and commands.
- [NPC Factions and Skirmishes](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/NPC-Factions-and-Skirmishes): Custom NPCs factions served by Flan teams, battles between them outside Teams rounds, and wars over territory.
- [Era Restrictions](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Era-Restrictions): limiting equipment to a period of history for the server, a dimension, a round or a battle: dating items, eras, windows, what is blocked and the operator bypass.

- [Packs Manager](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Packs-Manager): how the optional companion mod distributes and extracts bundled content packs, where files are installed, and how backups work.
- [Mod Config](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Mod-Config): user-facing guide to the generated TOML and properties files for gameplay, client options, content loading, and common setup choices.
- [Commands](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Commands): complete in-game command syntax for ammo, particles, teams gameplay, shoot point debugging, and server administration.
- [Entity Permissions](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Entity-Permissions): Forge permission nodes for entering, attacking, and picking up driveables and placed guns.

## Rendering and Troubleshooting

- [Crafting](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Crafting): ingredient matching, vehicle crafting requirements, engine selection, and troubleshooting missing ingredients.

- [Logging](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Logging): main and debug log files and the shared logger used by the main module.
- [Distant Horizons Integration](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Distant-Horizons-Integration): what the optional Distant Horizons support adds: far-terrain rangefinding, distant driveables and explosions drawn on the far terrain, and its client and server settings.
- [Debug Rendering](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Debug-Rendering): what each coloured dot, vector and hitbox outline drawn in debug mode (F10) means, for driveables, AA guns, shots, impacts and melee.

## Content Pack Creation and Development

- [Creating a ZIP Content Pack](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Creating-a-ZIP-Content-Pack): beginner guide to standalone packs for the `flan` folder, with an armor example, compiled models, textures, item JSON, translations, ZIP layout, and installation.
- [CurseForge Releases](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/CurseForge-Releases): independent, opt-in Gradle uploads for the main mod and every module on Minecraft 1.20.1 and 1.21.1, with destination configuration and previews.
- [Creating a Content Pack Mod](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Creating-a-Content-Pack-Mod): step-by-step beginner guide to setting up the repository, creating a separate content pack mod, adding definitions and assets, building a JAR, testing, and distributing it.
- [Category System](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Category-System): how to use JSON category files to apply or override content-pack settings for groups of items.
- [Config Reference](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/ConfigReference): legacy content-pack `.txt` type parameters, inherited type behavior, expected formats, defaults, and parser notes.
- [Encrypted Optional Content](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Encrypted-Optional-Content): authoring and packaging optional encrypted translation and texture replacements.
- [API](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/API): the public `com.flansmodultimate.api` package for other mods: looking up content-pack definitions, driveable geometry, and client model previews.
