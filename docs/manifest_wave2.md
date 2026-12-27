# Cacao — wave two: the manifest (the homeland and the tribes)

Ten cards, the first batch of artwork after the five Conquerors. The
set becomes tribal: each faction dresses one creature type
([set.md](set.md), "the five tribes"). Six of these cards carry the
first three tribes on their bodies, and Cargo of the Deep puts the
first Privateer on a card — a token. Two rares: Marigold Ferry and The
Cacao Count.

The art arrived as batch one (`batch1_manifest.txt`), one image per
guid below, landed as `art/<guid>.webp` (800 × 600, opaque).

| guid | Card | Faction · type | Cost · body | Rarity | Rules text |
|---|---|---|---|---|---|
| `f76825f8-add8-4cd1-9e16-8458ab6fb9e2` | Storm-Herd Stallion | Red Banner · Creature — Raider Beast | 2 · 2/2 | uncommon | `Charge.` · `Arrival: Your Raiders get +1/+0 today.` |
| `8372b698-68b3-45fa-bcf4-93f6a8b7e98c` | Ember-Hawk of the Long Dusk | Red Banner · Creature — Raider Beast | 2 · 1/2 | common | `Flying.` · `Fallen: Deal 1 damage to the enemy castle.` |
| `dec49638-c2b9-4857-9e54-ee3ad83badc0` | Obsidian Smoke-Jaguar | Dark Legion · Creature — Ancestor Beast | 3 · 2/2 | uncommon | `Deadly.` · `Wounded: Deal 1 damage to the enemy castle.` |
| `a7b3bdea-c544-4838-af3b-a265fdaeb7ed` | Marigold Ferry | Dark Legion · Creature — Ancestor Spirit | 4 · 2/3 | rare | `Servant.` · `Fallen: Put a 1/1 Ancestor token onto your board.` |
| `254eb516-455c-417f-9295-88dad89cd955` | Mossbound Warden | Gaian · Creature — Greenwalker Beast | 6 · 1/7 | rare | `Sanctuary, bodyguard.` |
| `ff1dd114-7d16-4bfd-8f12-512ac5812cd1` | Jade-Plumed Quetzal | Gaian · Creature — Greenwalker Beast | 1 · 1/1 | common | `Tide.` |
| `1daf4beb-640f-4e2c-9227-22f1efe25fcf` | Cove of the Free Flag | House of Nobles · City | wall 6 | uncommon | `Creatures do not attack the day they arrive.` |
| `cea6e14f-5877-480f-98ef-ce5a4ca6fb14` | Cargo of the Deep | House of Nobles · Spell | 2 | common | `Put a 2/1 Privateer token onto your board.` |
| `2d4d3dcc-bfee-4612-ab2d-c5a3595fc2c4` | The Cacao Road | Empire · City | wall 8 | uncommon | `The first spell you cast each day costs 1 less.` |
| `a5422db3-a06f-4103-a8ab-2a0fc10cad5b` | The Cacao Count | Empire · Spell | 3 | rare | `Draw two random cards from your faction's pool.` |

## Landing

All ten landed: `art/<guid>.webp`, the entries in `cards.json`, and
`npm run render` for the faces — the gate checked all fifteen cards of
the set, fifteen ok. The batch manifest names no artist, so the
`artist` / `artworkLicensor` credits stay empty for now; the faces
print no credit line until one exists.

## What the wave is for

The tribes are the set's engine from here: every later wave brings
bodies to a tribe and cards that feed it. Still to come: the Empire's
Marshals, most Privateer bodies, and the tribal support for the Red
Banner, the Dark Legion and the Gaian (the tribe cost cut, the peace
that leaves a tribe out).
