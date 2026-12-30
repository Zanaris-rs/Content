# Content plugins

Optional content kept self-contained, so that adding or deleting a plugin's directories adds or
removes the feature, and syncing with `upstream/LostCityRS/Content` stays trivial.

Tooling lives in the engine fork under `engine/tools/plugins/`.

## A plugin is two directories

Models must live under `content/models/` — both `PackFile.ts` and `graphics/pack.ts` hard-code that
scan root, and a symlink does not work because the directory walk is lstat-based. So a plugin is
split, tied together by its `plugin.pack` manifest. This is the one unavoidable wart.

```
content/
├─ models/plugins/<name>/*.ob2              ← assets
├─ sprites/plugins/<name>/                  ← API 1.4, optional
│   ├─ plugin_<name>_*.png
│   └─ meta/plugin_<name>_*.opt             ← tile size of a sprite sheet, e.g. 30x30
└─ scripts/plugins/<name>/
    ├─ plugin.pack                          ← id manifest (source of truth)
    ├─ configs/<name>.{obj,npc,loc}
    ├─ scripts/<name>.rs2
    ├─ interfaces/                          ← API 1.4, optional
    │   ├─ <upstream name>.if               ← replaces upstream's, listed under "interfaces"
    │   └─ <new name>.if                    ← an interface of the plugin's own
    └─ maps/                                ← API 1.3, optional
        ├─ m{X}_{Z}.jm2                     ← a whole square upstream does not have
        └─ m{X}_{Z}.patch                   ← changes to one of upstream's squares
```

The packer's folder validator requires `.rs2` in a directory named `scripts` (or whose parent is),
`.if` in `interfaces`, and other configs in `configs`, which allows exactly the one extra nesting
level used above. Sprites, like models, are read only from their own root, `content/sprites/`.

## plugin.json

Every plugin declares itself. Missing or invalid manifests fail verification. The full field list,
including `api`, `settings` and `spawns`, is in [`engine/PLUGIN_API.md`](https://github.com/Zanaris-rs/Engine-TS/blob/289-plugin/PLUGIN_API.md).

```json
{
    "name": "dragon_scimitar",
    "version": "1.0.0",
    "description": "The dragon scimitar, absent from the 289 cache.",
    "revision": 289,
    "api": "^1.0",
    "license": "MIT",
    "requires": { "some_other_plugin": ">=1.2.0" },
    "assets": [
        { "from": "377-wip", "model": "models/obj/obj_dragon_scimitar.ob2", "as": "plugin_dragon_scimitar" }
    ]
}
```

`name` must match the directory, because it addresses the plugin in config and in the generated
`^plugin_<name>_enabled` constant.

**`revision` is the field that earns its keep.** Ids are per-revision - npc and loc both have to
move between 289 and 377 - so a plugin built for one would not fail on the other, it would
*half-work*, with content resolving to whatever now occupies those ids. Installing across
revisions is refused rather than attempted.

**`assets` makes a plugin a recipe rather than a copy.** Instead of shipping extracted `.ob2`
files, a plugin says where they come from and the installing server imports them from its own
content checkout:

```sh
npx tsx tools/plugins/import/FromLostCityRev.ts --plugin dragon_scimitar --from-manifest
```

Verification reports a declared asset that is missing, and tells you that command.

## Ids

`content/pack/*.pack` is **derived — never hand-edit it.** Each plugin declares its ids in its own
fragment, and `SyncPluginPacks.ts` regenerates the pack files from all fragments.

```
# <type> <id|auto> <name>
model auto plugin_dragon_scimitar
obj   auto dragon_scimitar
```

**Use `auto`.** A fixed number is a fact about one server, not about the plugin, so a shared
plugin that hardcodes ids collides with whatever else the installer has. With `auto` the
installing server assigns from the reserved range and pins the choice in
`content/pack/plugin-ids.lock.json`, so two plugins can never collide however they were authored.

Three rules make that safe:

- **An id never moves once assigned.** Ids leak into player saves - an obj in a bank, a varp
  holding quest progress - so a reshuffle silently rewrites what people own.
- **A removed symbol is tombstoned, not freed.** Reusing its id would alias a deleted item onto a
  new one in existing saves.
- **Running out is an error**, not an overflow. `npc` is 11 bits and masks silently, so the
  alternative is content quietly appearing as a different npc.

The lockfile is **not** derived. Losing it reshuffles every auto id, so commit it.

Ids come from a reserved range so they can never collide with upstream, which allocates densely
from 0. See `engine/tools/plugins/PluginIds.ts`.

| type | plugin base | ceiling | ceiling comes from |
| --- | --- | --- | --- |
| `obj` `model` `seq` `spotanim` | 20000 | 50000 | packer index buffer |
| `varbit` | 4000 | 50000 | packer index buffer |
| `loc` | **12000** | **16384** | `Loc` packs the type into 14 bits |
| `varp` | **1200** | **2000** | the client stores values in a fixed `int[2000]` |
| `npc` | **1792** | **2048** | 11-bit field in the info encoder |
| `interface` | 40000 | 65280 | the client reads ids as u16; 65535 marks a root layer and an overlayer is written as id + 0x100 |

**`loc` and `npc` have their own ceilings, and both fail silently.** `Loc` packs type, shape,
angle and layer into one int and gives the type 14 bits (`src/engine/entity/Loc.ts`:
`(type & 0x3fff) | ...`), and the getter masks again on the way out. A loc id above 16383 is
therefore placed as `id & 0x3fff` - a completely different loc - with no error anywhere. It looks
exactly like "the loc did not spawn": something appears at the tile, it is not yours, and
`loc_find` never sees it. Id 20000 lands on 3616.

Npc type ids are packed into 11 bits by the info encoder
(`src/network/rsbuf/info.ts` → `pbit(11, ntype)`) and `pbit` masks *silently*, so an id of 2048 or
above renders as a different npc with no error at all. The 50000 ceiling on the others comes from
the packers' fixed `Packet.alloc(3)` index buffers at 2 bytes per entry.

Sparse ids are safe — the packers write empty entries across gaps and the client never requests a
version-0 file. The cost is memory for default config objects, roughly 13-15 MB at these bases.

**Interface ids are not declared.** `map` ids come from a plugin's `maps/*.jm2`, and interface ids
from its `.if` files: the sync gives a plugin's own interface and each of its components an id,
and gives a replacement of an upstream interface ids only for the components upstream does not
have, so upstream's keep theirs. They are pinned in the lock file like any other id and written to
both `interface.pack` and `interface.order`, the order the packer writes components in, which is
derived the same way. Interfaces are one file rather than an indexed pack, so the 50000 index
limit does not apply; the client sizes its interface list from the highest id, and every loop over
it skips the empty slots a sparse range leaves.

**Naming:** game-facing names stay natural (`dragon_scimitar`, so `::give dragon_scimitar` and the
automatic `cert_` link work). Asset names take a `plugin_` prefix, because upstream renames
placeholder model names and `PackFile.register` silently rebinds a duplicate name to the new id.

## Revision bumps

The bases are only safe while they sit above everything upstream uses, because `SyncPluginPacks`
rebuilds a pack by deleting every id at or above the base. A revision bump can quietly break that,
so both tools check it against the upstream branch for the revision being built
(`upstream/<engine.revision>`) and refuse rather than write:

```
REFUSING  loc: upstream reaches 5115 at upstream/289, at or above the plugin base 5000
          syncing would delete upstream entries between 5000 and 5115
```

Measured against the 377 branch, which is the likely next step:

| pack | base | 377 upstream max | 377 ceiling | verdict |
| --- | --- | --- | --- | --- |
| `obj` | 20000 | 7955 | 50000 | unaffected |
| `model` | 20000 | 14926 | 50000 | unaffected |
| `seq` | 20000 | 3996 | 50000 | unaffected |
| `spotanim` | 20000 | 665 | 50000 | unaffected |
| `npc` | 1792 | **3851** | 8192 | **must move** - but the field widens to 13 bits at 377, so there is far more room than the 256 slots here |
| `loc` | 12000 | **14973** | 16384 | **must move**, and this is the tight one: `Loc` still masks to 14 bits at 377, so upstream's 14973 leaves roughly 1,400 ids |
| `interface` | 40000 | 18785 (`377-wip`) | 65280 | unaffected |

So an obj-shaped plugin survives a bump untouched, while `npc` and `loc` need re-numbering - `loc`
being the one to watch, since upstream grows into a ceiling that does not.

## Flags and hooks

Two things a content plugin cannot express for itself are generated into
`scripts/plugins/_generated/` by the sync. Both are derived - never edit them.

**Flags.** RuneScript cannot read server config (only `map_members` and `map_live` are exposed as
ops), so the enabled state is compiled in as a constant:

```
^plugin_ghost_chest_enabled = 1
```

A plugin is on unless listed under `disabled` in `engine/data/config/plugins.json`:

```json
{ "disabled": ["ghost_chest"] }
```

Toggling needs a repack, which is the same cost as editing any other content. The data stays in the
cache either way - the flag gates behaviour, not existence.

**Hooks.** RuneScript triggers are single-owner: there is exactly one `[login,_]` in the game, so
plugins cannot each own it and none can react to login without editing core content. A plugin opts
in by defining a proc:

```
[proc,ghost_chest_login]
mes("...");
```

and the generated dispatcher fans core's single call out to whichever plugins implement it, guarded
by the flag. Hooks available: `login`, `logout`, `npc_death`. The list lives in
`CONTENT_HOOKS` in `engine/src/plugins/ApiVersion.ts`. A new hook needs a core seam and a minor
API version bump.

**Settings.** A setting declared in `plugin.json` is compiled in as a constant beside the flag:

```
^kharzul_cape_drop_rate = 24
```

The operator overrides it under `settings` in `engine/data/config/plugins.json`. Like the flag,
a change takes a resync and a repack.

> The login dispatcher is called **above** the tutorial branch, not at the end of the trigger.
> That branch ends in `@start_tutorial`, which is a tail jump rather than a call, so anything after
> it never runs for a new player - and new players are exactly who a login hook tends to care about.

## Commands

```sh
cd engine
npx tsx --test "tools/plugins/**/*.test.ts"        # tooling tests
npx tsx tools/plugins/VerifySeams.ts                # seams still present in engine and content
npx tsx tools/plugins/SyncPluginPacks.ts            # regenerate content/pack and _generated/
npx tsx tools/plugins/SyncPluginPacks.ts --check    # exit 1 on drift, write nothing
npx tsx tools/plugins/VerifyPluginPacks.ts          # invariants
npx tsx tools/plugins/MapPatch.ts check             # every map patch and plugin square applies
npx tsx tools/plugins/Overrides.ts hash --interface prayer   # the hash an interface override pins
npm run build                                       # repack the cache
```

## Editing the map

Run any `.jm2` map editor (the clones in the project's `_tools/`) against a workspace checkout,
never the main `Content/`. For one of upstream's squares:

```sh
cd engine
npx tsx tools/plugins/MapPatch.ts edit <plugin> m47_50          # upstream + that plugin's patch
# ...edit and save content/maps/m47_50.jm2 in the editor...
npx tsx tools/plugins/MapPatch.ts capture <plugin> --restore    # changed squares become patches
npx tsx tools/plugins/SyncPluginPacks.ts && npm run build
```

`capture` writes each changed square to `<plugin>/maps/<square>.patch` and puts upstream's file
back, so `content/maps` never carries a plugin's edit. A plugin's own square goes the same way:
`edit` puts it in `content/maps` with ids for the editor, and `capture` writes it back with the
plugin's configs as names (their ids differ per server, so the sync refuses them as numbers). A
square made from scratch in the editor is captured into the plugin too. Squares from x 100 up are clear of upstream (the 289 world
ends at x 56); the sync gives each one map ids from 4000. Plugin squares are members-only.

All of this runs in CI (`.github/workflows/plugins.yml`) on every push and pull request, so a
dropped seam or a drifted pack fails there rather than in game.

After an upstream sync, a conflict in `content/pack/*.pack` is resolved by one deterministic
command rather than by judgement:

```sh
git checkout --theirs content/pack
npx tsx tools/plugins/SyncPluginPacks.ts
```

## Getting assets in

**Across Lost City revisions the `.ob2` and `.anim` file formats are unchanged, so an *unrigged*
model ports as a plain file copy.** Verified: model id 2373 is `inv_scimitar` on 289 and
`obj_bronze_scimitar` on 377-wip and the two files are byte-identical.

**Rigged models need a `rig` - see the next section before importing a worn item, a chathead, an
npc or any animated model.**

```sh
npx tsx tools/plugins/import/FromLostCityRev.ts \
  --plugin dragon_scimitar --branch 377-wip \
  --model models/obj/obj_dragon_scimitar.ob2 --as plugin_dragon_scimitar
```

That copies the blob out of the other branch and allocates it an id in the plugin's fragment.

### Rigged models need relabelling, and the importer does it

A model carrying face labels (TSKIN) or vertex labels (VSKIN) is *rigged* - those labels bind its
vertices to animation groups. **Jagex renumbered the label groups between revisions**, so a rigged
model copied across as it is gets animated by the wrong groups and deforms.

Measured on `npc_1279`, which exists in both revisions at identical length:

| segment | bytes differing (289 vs 377) |
| --- | --- |
| TSKIN (face labels) | 843 / 859 |
| VSKIN (vertex labels) | 425 / 500 |
| geometry (vertexX/Y/Z) | 1 / 1130 |
| face colours, indices, priority, alpha | 0 |

Same mesh, same colours - different skeleton. **The renumbering is a near-clean function within one
skeleton family**, though not across families. Since API 1.2 an asset can say which family it
belongs to:

```json
{ "from": "377-wip", "model": "models/obj/obj_ham_hood_manwear.ob2", "as": "plugin_river_troll_hood_manwear", "rig": "human" }
```

and the importer rewrites its label bytes onto this revision's numbering. Nothing else in the file
changes. The map is learned, not hand-written (`engine/tools/plugins/import/RigMap.ts`): it pairs
every model id that exists in both revisions within the family, matches vertices and faces by exact
coordinates, and gives each source label the target label most of its matches carry.

| `rig` | which 289 models it learns from | pairs | for |
| --- | --- | --- | --- |
| `human` | `man_*`, `woman_*`, `human_*` | 509 | worn items, held weapons, anything on the player's body |
| `chathead` | `chat_*` | 120 | `manhead` / `womanhead` dialogue heads |

Most labels agree in 92% or more of their matches. Where a label's support is thin the importer says
so, e.g. `49 -> 17 (50% of 20 votes)` on a hood; check that model in game. Two tests pin it:
relabelled 377 `obj_leather_cowl_manwear` and `obj_gauntlets_of_cooking_manwear` come out
byte-identical to 289's own coif and gloves.

`FromLostCityRev.ts --rig human|chathead` does the same for a one-off import. A rigged asset with no
`rig` still imports, with a warning, and `VerifyPluginPacks.ts` checks that a declared rig's model
carries only labels this revision's family uses. An npc's own skeleton is not a family here: its
labels pair with its own `base`, so an imported npc model still needs re-rigging by hand - copy the
assignment from a native 289 model of the same body plan, such as `npc_1279`.

### Making a model of your own

A model you made is not imported: put the `.ob2` files in `content/models/plugins/<name>/`,
declare each in `plugin.pack` (`model auto <name>`), and list them under `models` in `plugin.json`,
with a `rig` on worn ones and chatheads so verification checks their labels. A plugin published
on its own carries them in its `models/` folder, which `Install.ts` moves into place.

gull_isle's sou'wester is the worked example. It is made in code, not exported from an editor:
`engine/tools/plugins/examples/SouWester.ts` writes its four files with `encodeOb2`, and its header
lists the measurements a hat needs (where the head is, labels 16/12 worn and 5 on a chathead, face
winding, HSL colours). Rerun it after changing it; a test fails if the files fall behind.

For authoring or editing models in an editor, use the community tools rather than writing new ones:

- [AmVoidGuy/LostCityModelAndAnimEditor](https://github.com/AmVoidGuy/LostCityModelAndAnimEditor) —
  web model *and animation* editor built for Lost City; exports `.ob2` and `.Frame`.
- [stone-temple-pilot/ob2blender](https://github.com/stone-temple-pilot/ob2blender) — Blender 4.5
  add-on for `.ob2`/`.dat`, handling HSL16/RGB15 colour, face/vertex labels, priorities and alpha.
- [LostCityRS/ModelEditor](https://github.com/LostCityRS/ModelEditor) — VS Code `.ob2` previewer.

**Importing from OSRS is a different problem** and no importer here handles it: OSRS ships a JS5
container (`.dat2`/`.idx`) and a much later model encoding with per-face textures and per-vertex
alpha, none of which the 2004 renderer can express. Route it through a community converter such as
[scape-tools-osrs-data-converter](https://github.com/Rune-Status/scape-tools-osrs-data-converter),
or write a new importer that produces the same contract as `FromLostCityRev.ts` — a directory of
`.ob2` files plus fragment lines. Nothing else needs to change to accommodate one.

## Gotchas

- **`build.verify` must be `false`** in `engine/data/config/world.json`. `PackShared.ts:313` checks
  packed configs against hard-coded CRCs of the authentic 289 data, so adding *any* obj/npc/loc is
  otherwise a hard build failure. This is also why upstream's own packs are frozen.
- **Rigged imports animate wrongly** unless the asset declares its `rig` - see above. Unrigged
  models (inventory icons, static scenery) are unaffected.
- **`recol` values are 15-bit RGB, not the model's colours.** A model stores 16-bit HSL face
  colours, and the packer runs every `recolNs`/`recolNd` through `rgb15toHsl16` first. Writing a
  model's own HSL value as `recol1s` matches nothing and the recolour silently does nothing. Find
  the RGB15 value that converts to the face colour you want (the river troll hood's HSL 8741 is
  RGB15 14724).
- **Centrepiece loc models use the bare name.** `LocConfig.ts` looks a centrepiece model up under
  the exact config name and the shape-suffix loop explicitly *skips* `_8`. Importing a `_8`-suffixed
  file from a later revision and keeping that name fails with `Failed to find suitable loc models` —
  register it without the suffix. Other shapes (`_1`, `_q`, `_9`, …) do use their suffix.
- **`::give` and debugprocs need `node.production: false`**, which also grants *every* login
  `staffmodlevel = 4` (`LoginThread.ts:50`). Only do this on a server that isn't reachable.
- **`PruneIds.ts` does not know about plugins.** Running it would drop plugin squares and plugin
  configs from the packs. Don't run it on a tree with plugins installed.
- **A map patch is pinned to upstream.** Each line records what the tile held, so when upstream
  changes a patched tile the sync stops and names the line. Re-run `MapPatch.ts edit` and `capture`.
- **Removing an obj id that players already hold voids those items** on their next load. Inherent to
  deleting content, not something tooling can fix.

## Installed plugins

| plugin | proves | ids |
| --- | --- | --- |
| `dragon_scimitar` | obj + inventory/worn models + `iop2` wield + level gate | obj 20000-20001, model 20000-20001 |
| `barrows_karil` | npc + model, reusing existing 289 seqs | npc 1792, model 20002 |
| `ghost_chest` | loc + two-state `oploc`/`loc_change` + centrepiece model naming | loc 20000-20001, model 20003-20004 |
| `kharzul` | a boss: declared spawn, settings, the `npc_death` hook, phases, minions, varn state, a perm varp | npc 1794-1795, obj 20003-20005, model 20009, varp 1200 |
| `gurgle` | a boss whose unique hood is imported from 377 with `rig`: inventory, worn and chathead models | npc 1799, obj 20014-20015, model 20002 + 20005-20008 |
| `mossgrave` | a boss whose unique body is imported from 377 with `rig`, sleeves included (`wearpos2=arms`) | npc 1800-1801, obj 20016-20019, model 20010-20014 |
| `gull_isle` | API 1.3: nine new map squares (an island at x 100-102) and a patch on Port Sarim that adds a rowing boat, a beach and a man; a sou'wester made from scratch lies on the island | loc 12002-12003, map 4000-4017, obj 20020, model 20015-20018 |
| `testkit` | debug commands for bots and QA: `~tp`, `~invcount`, `~npchurt`, `~heal` | none |

Spawn them with `::give dragon_scimitar 1`, `::~npc barrows_karil`, `::~loc ghost_chest_closed`.
Gull Isle's boat is on the beach south of the Port Sarim jetty (`::tele 0,47,50,10,16`).
Kharzul stands in the Demonic Ruins on his own, or `::~kharzul_summon` puts one beside you.
