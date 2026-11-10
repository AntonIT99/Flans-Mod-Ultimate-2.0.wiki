# Era Restrictions

Servers can limit equipment to a period of history. Items carry an optional service period, from the
year they entered service to the year they left it, and a restriction lets through only the items
whose service fits its window: the server, a dimension, a Teams round or a skirmish can each have
one. A blocked item is never deleted: it cannot be used, obtained or boarded, and its class cannot
be chosen. Items without a date are never restricted unless a restriction asks for it.

## Dating items

Every content type reads two optional keys:

```text
IssueDate 1942-02
RetirementDate 1957
```

A date can be as precise as its source allows. An introduction counts from the first month its value
covers and a retirement until the last, so an imprecise date errs on the side of letting the item
through.

| Value | Meaning | As introduction | As retirement |
| --- | --- | --- | --- |
| `1944-06` | A month | June 1944 | June 1944 |
| `1944` | A year | January 1944 | December 1944 |
| `~1944` | An approximate year | January 1944 | December 1944 |
| `480BC`, `~480BC` | A year before Christ | January | December |
| `20C`, `5CBC` | A century, counted the popular way: the 20th is 1900 to 1999 | Its first year | Its last year |
| `WW2`, `Cold War` | An era from `eras.json` | The era's start | The era's end |
| `Future` | Science fiction: later than every dated window | — | Never retires |

Case, spaces, underscores and hyphens are ignored in era names, so `ColdWar`, `cold_war` and
`Cold War` are one era. A malformed value is reported as a content error and leaves the item
undated; an era that `eras.json` does not define is kept, and the item counts as undated until the
era exists. A retirement that ends before the introduction is dropped with a warning.

### Where dates come from

From highest precedence to lowest:

1. **Server overrides**, set with `/flansmodultimate era date set` or on the command centre's
   timeline, stored in `config/flansmodultimate/issue-dates.json`.
2. **Categories**, through `properties` as any other key. A category's date replaces the pack's own;
   with `"propertyModes": {"IssueDate": "ifAbsent"}` it only fills a missing one. See
   [Category System](Category-System).
3. **The content pack's `.txt` definition.**

```json
"M1 Garand": {
    "properties": {
        "IssueDate": "1936",
        "RetirementDate": "1963"
    },
    "items": ["m1garand"]
}
```

## Eras

`config/flansmodultimate/eras.json` is written with the defaults on first start and can be edited;
`/flansmodultimate era eras reload` reads it again. Eras may overlap. An era needs an `id`, may have
`aliases`, and takes `from` and `to` as a month, year or century; a missing `from` or `to` leaves
that end open.

| Era | Default span | Aliases |
| --- | --- | --- |
| Prehistory | until 3001 BC | |
| Antiquity | 3000 BC – 476 | |
| Medieval | 476 – 1492 | Middle Ages |
| EarlyModern | 1492 – 1800 | |
| Napoleonic | April 1792 – November 1815 | |
| WW1 | July 1914 – November 1918 | Great War |
| Interwar | November 1918 – August 1939 | |
| WW2 | September 1939 – September 1945 | |
| ColdWar | March 1947 – December 1991 | |
| DigitalAge | 1990 – open | Modern |

`Future` is built in and always later than every era.

## Windows

A restriction is written on one line: a boundary mode, its dates, then optional policies.

```text
equal WW2
between 1939 1945-05 match=introduction
until 1944-06
notbefore 20C undated=block
```

| Mode | Window |
| --- | --- |
| `equal <value>` | Every month the value covers |
| `between <value> <value>` | From the first month of the lower value to the last month of the upper, inclusive |
| `until <value>` | Up to the last month of the value |
| `notbefore <value>` | From the first month of the value on |

| Policy | Values | Default | Effect |
| --- | --- | --- | --- |
| `match` | `service`, `introduction` | `service` | Whole service passes an item in service at any time within the window, so a rifle of 1891 still in use in 1942 fits WW2. Introduction only passes items introduced within it. |
| `retirement` | `eraend`, `open` | `eraend` | For items with no retirement date: whether their service ends with the latest era containing their introduction, or never. |
| `undated` | `allow`, `block` | `allow` | Whether undated weapons, armour, vehicles and AA guns are blocked too. Undated parts, tools, teams and classes are never blocked. |
| `ammo` | `on`, `off` | `off` | Whether bullets and shells are restricted as well. Off keeps every gun loadable. |
| `despawn` | `on`, `off` | `off` | Server and dimension restrictions only: whether blocked vehicles and guns are removed instead of disabled. |

A dated item never counts as in service in the future, so `equal Future` lets science fiction alone
through, while any upper bound that is a date keeps it out.

## Who a restriction covers

An item must pass every restriction covering its holder.

| Restriction | Covers | Set with |
| --- | --- | --- |
| Server | Everyone and every Flan's entity | `/flansmodultimate era server set <window>` |
| Dimension | Everyone and everything in that dimension | `/flansmodultimate era dimension <dimension> set <window>` |
| Teams round | Players on a team or choosing one, the round's bots, and what the round's spawners create | The `eraWindow` round rule |
| Skirmish | Its bots and the players who are members of a faction fighting it | `/teams skirmish era <skirmish> <window>`, on drafts |
| War | Its engagements, from the next one on | `/teams war era <war> <window>` |

The round rule is fixed when the round starts, like the other round rules, and inherits from the
server's round defaults.

## What a restriction blocks

- **Using:** guns do not fire, throw or melee, grenades are not thrown, tools are not used, vehicles,
  planes, mechas and AA guns cannot be placed, and deployable guns cannot be set up. Blocked
  attachments cannot be fitted at the gun workbench. With `ammo=on`, blocked rounds are skipped when
  reloading. A player is told why on the action bar.
- **Wearing:** worn blocked armour is taken off within a second and goes back into the inventory, or
  drops at the player's feet when it is full.
- **Obtaining:** blocked items cannot be picked up, bought from gun and armour boxes or crafted at
  the vehicle table, and Teams spawners skip them. Items given by vanilla crafting or `/give` arrive
  disabled.
- **Seeing:** dated items show *In service* in their tooltip, and a blocked one also shows the window
  it falls outside and a darkened slot. Blocked items are hidden from the creative tabs and JEI.
- **Boarding:** blocked vehicles, AA guns and deployed guns refuse riders the restriction covers, so
  they cannot be driven or fired; riders already aboard are put down.
- **Despawning:** an entity a round or battle spawned is removed when its restriction blocks it, and
  so is any blocked entity under a server or dimension restriction with `despawn=on`. Riders are put
  down first and a vehicle's cargo is dropped. Despawning happens when a restriction, a date or the
  eras change, and when an entity loads; there is no scan every tick.

### Classes, rounds and bots

A class is available only when everything it grants passes: its starting items, the attachments
fitted to them and its armour. A blocked class is greyed out in the class menu with the blocked
items in its tooltip, and choosing it is refused. A player whose class becomes blocked respawns
without its kit. Blocked items in custom loadouts are left out.

A round one of whose teams is dated outside the window, or has classes of which none can be played,
does not start. The automatic rotation skips it; an operator can start it anyway with
`/teams admin start <index> force`. A skirmish with such a team refuses to start.

A bot whose class is blocked plays another allowed class of its team, and does not come when none is
left. Bot vehicles, planes, mechas and AA guns of a blocked type do not spawn.

## Operator bypass

`/flansmodultimate era bypass [on|off]` exempts an operator from every restriction until they turn it
off or log out. What they place meanwhile is marked and survives strict despawning after they leave;
`/flansmodultimate era untag` removes the mark from the entity they ride or look at. Bots are never
exempted.

## Commands

All need operator permission, except `check` for oneself.

| Command | Purpose |
| --- | --- |
| `era date set <item> <introduction> [retirement]` | Saves a date override |
| `era date clear <item>` | Removes it, going back to the category or pack date |
| `era date show <item>` | The item's dates and where they come from |
| `era date list [dated\|undated\|overrides] [page]` | Lists items |
| `era server set <window>` / `era server clear` | The server-wide restriction |
| `era dimension <dimension> set <window>` / `clear` | A dimension's restriction |
| `era check [player] [item]` | The restrictions on a player, and whether an item, by default the held one, passes |
| `era bypass [on\|off]` / `era untag` | Operator bypass |
| `era eras list` / `era eras reload` | The eras, and reloading `eras.json` and `issue-dates.json` |

Each is a subcommand of `/flansmodultimate`, for example `/flansmodultimate era server set equal WW2`.

## Command centre

The [Teams Command Centre](Teams-Command-Centre) has two pages for this:

- **Eras** gives the server, a dimension, the round defaults or a round its window: a boundary mode,
  the dates and the policies, with a live count of the dated items the window would block.
- **Timeline** draws the items by their service dates against the chosen window, under the era bands.
  Drag to pan, Shift and the mouse wheel to zoom, and drag a bracket to move the window. Filter by kind
  and name, list the undated items, and click an item to see its dates or set its override.

With the NPC module, the skirmish and war rules tabs have an era field as well.
