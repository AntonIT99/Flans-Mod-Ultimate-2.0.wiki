# Encrypted optional content

Flan packaged-content modules can provide optional uncensored translations and
textures. The client setting `enableUncensoredContent` is `false` by default.
Changing it while the game is running reloads client resources. At startup, the
saved setting is read directly from `config/flansmodultimate-client.toml` if
Forge has not loaded the client config yet. The encrypted overlay therefore joins
Minecraft's normal initial resource load without an additional reload or manual
`F3+T`.

## Authoring location

Plain authoring files belong below:

```text
src/<pack>/resources/encrypted/assets/<namespace>/
```

For an Example module, use:

```text
src/examplepack/resources/encrypted/
└── assets/
    └── flansmod/
        ├── lang/
        │   ├── en_us.json
        │   ├── de_de.json
        │   └── <other_locale>.json
        └── textures/
            ├── armor/
            ├── gui/
            ├── item/
            └── skins/
```

Every valid Minecraft locale filename is supported, not only `en_us.json`. Each
translation JSON may contain only the keys that should change for that locale.
Minecraft applies the encrypted file for the language selected by the player;
provide a matching file for every locale that needs uncensored names. Texture
files must use exactly the same path and filename as the normal texture they
replace. PNG animation metadata can be placed beside a texture as the matching
`.png.mcmeta` file.

Every pack's `resources/encrypted/` directory is gitignored and explicitly
excluded from normal resource processing, so its plaintext files are never
added to a module JAR. The module's encryption task writes
`flans_content/content.fmu` into a generated resources directory, and only that
authenticated encrypted bundle is packaged. An encryption task is registered
only when the pack's `resources/encrypted/` directory exists and contains at
least one file.

For an Example module, generate or package it with:

```text
gradlew encryptExamplepackUncensoredContent
gradlew examplePack
```

Encryption prevents casual reading of the distributed file. Because the client
must contain enough information to decrypt resources when the setting is on, it
cannot prevent a determined user from extracting them at runtime.

## Definition names

Every content definition inheriting `Name` uses that value as a runtime fallback
when its translation is missing. Existing item and block keys remain
`item.flansmod.<registered-shortname>` and
`block.flansmod.<registered-shortname>`; these include collision aliases so
existing translations keep working. This applies to inventory names, equipment,
weapons, ammunition, vehicles, crafting blocks and reward boxes. Custom names set
on item stacks continue to take precedence.

Itemless loadout pools use `loadout_pool.flansmod.<original-shortname>`.
Names sent by loadout and reward-box screens remain translatable components until
the viewing client displays them. None of these display rules change canonical
`Name` values, IDs or gameplay lookups.

Team and player-class display names use translation keys derived automatically
from their `ShortName`:

```text
Name Default Team Name
ShortName Example_Team
```

No additional definition parameter is needed. Teams use
`team.flansmod.<shortname>` and classes use `class.flansmod.<shortname>`, with the
original `ShortName` lowercased. Keep `Name` as the canonical fallback. Add the alternate text to the module's
`resources/encrypted/assets/<namespace>/lang/en_us.json` (and other supported
locales), using the derived key:

```json
{
  "team.flansmod.example_team": "Alternate Team Name"
}
```

The key uses the original definition `ShortName`, not a collision alias such as
`example_team_2`. Packs should use distinct, pack-prefixed shortnames to avoid
sharing translation keys. A missing key falls
back to `Name`. Normal language assets can also provide translations; the
uncensored overlay supplies its override while enabled. Changing the client
setting reloads resources, and `forceUncensoredContent` continues to enable the
same overlay for connected clients. Dedicated servers do not decrypt translations.

Teams screens, voting descriptions, command feedback and NPC pickers resolve
names on the viewing client. IDs, canonical names, saved associations and script
lookups do not depend on that client's language or uncensored-content preference.
A name actually changed in the Teams editor takes precedence over the pack's
translation; editing other fields preserves the translation key.

NPC **Use class name/title** actions create independent saved references to the
class. Automatically created class crew and team-name bot fallbacks also keep
references. Each viewer sees the translated label, while Custom NPCs' raw display
name/title fields retain canonical text. Changing a literal name or title clears
that field's reference; generated personal names stay literal. Existing NPC names
are not automatically converted by matching their text. Clones retain bindings
through ordinary display-data saves; explicit personal-name regeneration replaces
the name binding.

New factions created from teams retain a display reference and their canonical
faction name and ID. The remote NPC browser and the command-centre faction list
can show the translated label. Renaming a faction takes precedence; adopted
existing factions are not automatically bound. Canonical faction names remain the
arguments for commands and scripts, and the native faction editing fields show
those names.
