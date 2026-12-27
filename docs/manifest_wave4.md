# Cacao — wave four: the manifest (creatures and warriors)

Fourteen cards, all creatures, all tribal — one batch of artwork
(batch four), landed one image per guid below as `art/<guid>.webp`
(800 × 600, opaque). The wave fills the low mana: five weenies at one
mana, a warrior cycle at three, and the mythical beasts. One rare: the
Deathless Champion of the Lake Court.

## The warriors — one per tribe, one cycle

Four warriors share a kit: cost 3, a 2/2 body, and an arrival grant of
one of the four grantable keywords to their tribe (card-script.md:
flying, ranged, deadly, overrun — never a printed-only one):

| Faction | Warrior | The grant |
|---|---|---|
| Red Banner | Thunder-Lance War-Painter | `Arrival: Your Raiders gain ranged today.` |
| Gaian | Masked Lord of the Green Court | `Arrival: Your Greenwalkers gain flying today.` |
| House of Nobles | Boarding-Lieutenant of the Brethren | `Arrival: Your Privateers gain overrun today.` |
| Empire | The Marshal's Sergeant | `Arrival: Your Marshals gain deadly today.` |

The Dark Legion's warrior is the cycle's fifth and stands apart: the
Deathless Champion, the wave's rare — the court's protector who dies
for its own and comes back.

## Batch four

| guid | Card | Faction · type | Cost · body | Rarity | Rules text |
|---|---|---|---|---|---|
| `84c46bed-7896-4f91-a993-bcd1788a62ab` | Thunder-Lance War-Painter | Red Banner · Creature — Raider | 3 · 2/2 | uncommon | `Arrival: Your Raiders gain ranged today.` |
| `22d9cd42-2ea0-4f55-b3de-229670a3b372` | Masked Lord of the Green Court | Gaian · Creature — Greenwalker | 3 · 2/2 | common | `Arrival: Your Greenwalkers gain flying today.` |
| `5f43feaf-ddcb-437b-8ed4-bc8f2e573bd0` | Boarding-Lieutenant of the Brethren | House of Nobles · Creature — Privateer | 3 · 2/2 | uncommon | `Arrival: Your Privateers gain overrun today.` |
| `4c3bd149-c63c-49e3-99f7-8bb49699d449` | The Marshal's Sergeant | Empire · Creature — Marshal | 3 · 2/2 | common | `Arrival: Your Marshals gain deadly today.` |
| `158b0150-130a-49cb-8656-6b31a1b67350` | Deathless Champion of the Lake Court | Dark Legion · Creature — Ancestor | 5 · 3/3 | rare | `Servant.` · `Afterlife.` |
| `aa567829-f90e-4b1c-81e5-b86473d7e30e` | River-Horn Serpent | Red Banner · Creature — Raider Beast | 4 · 3/3 | uncommon | `Tide.` |
| `86abd593-fb47-42b9-b1b5-dd71dd5b7140` | Night-Road Xolo | Dark Legion · Creature — Ancestor Beast | 3 · 2/2 | uncommon | `Infiltrate.` |
| `a27c77f7-1d28-44d8-a627-6f1ca78e5bfe` | Dusk-Wing Bat Spirit | Gaian · Creature — Greenwalker Spirit | 2 · 2/2 | uncommon | `Flying, fatigue.` |
| `dd856385-dd40-470d-9ac8-91660b04619c` | The Oracle Macaw | House of Nobles · Creature — Privateer Beast | 3 · 1/3 | uncommon | `Use: Draw one random card from your faction's pool.` |
| `d5cb3ea9-4325-44e3-9f01-4538618c0475` | Tallgrass Gopher Scout | Red Banner · Creature — Raider Beast | 1 · 1/1 | common | `Infiltrate.` |
| `578676ad-1650-4f63-847d-2a221dfbaa12` | Marigold Ember-Mouse | Dark Legion · Creature — Ancestor Beast | 1 · 1/1 | common | `Mourn.` |
| `59eb7ae2-aa73-4bda-92e5-9d1b1d257495` | Orchid Tree-Frog | Gaian · Creature — Greenwalker Beast | 1 · 1/1 | common | `Swarm.` |
| `fcff408a-e69d-417f-ae4a-75ee784dc368` | Cacao-Pod Crab | House of Nobles · Creature — Privateer Beast | 1 · 1/2 | common | `Charge.` |
| `5c94bb91-2b06-4708-a32c-5cac2e83dc43` | Prairie-Dog Deputy | Empire · Creature — Marshal Beast | 1 · 1/1 | common | `Ranged.` |

## Landing

All fourteen landed: `art/<guid>.webp`, the entries in `cards.json`,
and `npm run render` for the faces — the gate checked all fifty-one
cards of the set, fifty-one ok. The batch manifest names no artist, so
the `artist` / `artworkLicensor` credits stay empty for now.

## What the wave is for

The curve: the set's creatures now skew to 1–3 the way the design
rule wants (six at one mana, four at two), the tribes each gained a
weenie and a warrior, and the grant lines (`Your Raiders gain ranged
today.`) give the tribal decks their combat trick. Still to come: the
tribal cost cut, the peace that leaves a tribe out, and the relics.
