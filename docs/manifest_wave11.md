# Cacao — wave eleven: the manifest (the treasury and the wards)

Ten cards, one rare — the wave that fills the set's three thin card
types: its first EQUIPMENT and first `Use:` relics, an enchantment for
every faction, and the set's (and the game's) first LEGENDARY
EFFECTS — one per shape: the income (the Tide), the blessing (the
Court Rises), the silt (the Green Swallows the Road) and the flicker
(the Case Is Adjourned — a legendary TRIGGER, so the card stays a
plain Spell; the engine parks it in the caster's one slot). The
Letter of Marque makes any creature a musket; War Paint gives the
raid its overrun; the Long Descent is the death court's lasting
curse; the Sunken Hoard is the wave's fast mana and its one rare —
the power table runs before the batch closes (card-design.md 8.5).

## Landing

Batch nine artwork (ten images, all guids unchanged). The ten landed:
`art/<guid>.webp`, the entries in `cards.json`, `npm run check` — 119
cards, all ok, zero warnings — and the prints re-rendered per card.
The batch manifest names no artist, so the `artist` /
`artworkLicensor` credits stay empty for now.

| guid | Card | Faction · type | Cost | Rarity | Rules text |
|---|---|---|---|---|---|
| `7be49e42-5480-43d6-ad28-53358d05815a` | The Atlatl | none · Relic — Equipment | 2 | common | `Equip: Bearer gets +1/+0.` · `Bearer has ranged.` |
| `b4bf6603-5c5f-4d69-ab92-d613c7f53090` | The Burning Glass | none · Relic | 4 | uncommon | `Use: Deal 1 damage to the enemy castle.` |
| `61e9e74f-8b28-4859-bd7c-d4137586073d` | The Sunken Hoard | none · Relic | 6 | rare | `Use: Gain 2 mana of the battlefield's faction today.` |
| `c35b4790-da2d-4ea4-8d1d-a48ee62346cc` | War Paint of the Plains | Red Banner · Enchantment | 3 | uncommon | `Enchanted creature gets +1/+0.` · `Enchanted creature has overrun.` |
| `2cadef52-d872-4043-a872-5c5de2c590a7` | The Letter of Marque | House of Nobles · Enchantment | 3 | uncommon | `Enchanted creature gets +1/+1.` · `Enchanted creature has ranged.` |
| `b1f03007-fe4e-43e3-826c-b19e74cd0210` | The Long Descent | Dark Legion · Enchantment | 2 | uncommon | `Enchanted creature gets -1/-1.` |
| `5aa33d27-7441-4604-8f61-d037501ae909` | The Smuggler's Tide | House of Nobles · Spell — Legendary Effect | 2 | common | `Your city gives 1 more mana each day.` |
| `85cd68c6-68bd-4bd9-8cc6-2dcb95cc5437` | The Court Rises | Dark Legion · Spell — Legendary Effect | 4 | uncommon | `Creatures you cast arrive with a +1/+1 counter.` |
| `b28b4620-4b73-4cc7-904b-0bbaebada3a5` | The Green Swallows the Road | Gaian · Spell — Legendary Effect | 3 | uncommon | `Each creature attacking your castle deals 1 less damage.` |
| `ca486cdf-fb4f-45db-ba86-2560ba2c6ad0` | The Case Is Adjourned | Empire · Spell | 2 | uncommon | `Flicker the next creature your opponent casts.` |

The Atlatl is the set's first EQUIPMENT (`Equip: Bearer …`, boons
only, moves free once a day when its bearer dies). The Case Is
Adjourned is typed a plain Spell on purpose: a flicker is a
LEGENDARY TRIGGER (siege.ts — `SiegeCounterspell.trigger:
'flicker'`) — it holds the caster's one slot without carrying the
sub-type, the same way no trap is a Legendary Effect
(card-script.md 0.90).

## Batch ten — the cities landed, the set's art complete

Batch ten (16 images, all guids unchanged) landed 2026-12-27: the five
tribal cities' ENTRIES with their artwork — one city per faction, the
bonus defending the way the tribe fights (a city's line belongs to its
DEFENDER, siege.md 14, so there is no host line on a city) — and the
artwork for the eleven cards that had waited artless since their
waves: the five chiefs and two band bodies of wave five and the four
bridges of wave ten. 124 cards, `npm run check` all ok, zero warnings;
the sixteen prints re-rendered. Set 0.12.1.

The generator needed rework rounds (QA notes in the batch manifest):
period slips read and re-rolled — fur mantles and European faces, a
bearded king, a pagoda on the causeway, a madonna where the moss-keeper
stands (the final take is an Olmec-style carved stone head overgrown
with moss — the stone itself keeps the watches), grass fire read as
wildfire, ships that would not furl (six rolls; the anchor keeps
bare-masted sloops under plain black pennants, knowingly). All guids
unchanged throughout.

| guid | Card | Faction · wall | Rarity | Bonus |
|---|---|---|---|---|
| `c3791f9d-2f4a-4b52-8a9a-8a15dcde6adc` | The Hedge That Wakes | Gaian · 7 | uncommon | `A creature that hits your castle takes 1 damage.` |
| `1d72b0f9-1422-4e6b-b7bc-e66ec2fff5d6` | The Gate Ledger | Empire · 6 | uncommon | `The first creature the attacker casts each day costs 1 more.` |
| `2660cc08-72e0-4a67-8dcc-bf44c43f58f1` | The Signal Fires | Red Banner · 7 | common | `Your spells deal 1 more damage.` |
| `821b8326-cb15-425a-9537-2d92a6ba7233` | The Quiet Anchorage | House of Nobles · 7 | uncommon | `Your castle takes no damage on Wednesday.` |
| `0e03343b-f4ac-48d3-b4cb-1b11050e3f34` | The Sunken Court | Dark Legion · 8 | uncommon | `Your city gives 1 less mana each day.` |

`no two of a faction alike` holds (Gaian rebuild/warded/thorns, Dark
Legion income/tax, Empire discount/none/tax, Red Banner pass/sharpen,
House of Nobles moat/income/palisade/calm); every wall of 8 or less
carries its line. With art on every card, the set is complete at 124.

## The re-design — the Green Over the Sunken Court keeps the watches

Batch ten's final art — an Olmec-style carved stone head overgrown
with moss, eyes closed — is a monument that WAITS, not a fighter, so
the wave-ten bridge body retires and the card becomes the set's (and
the game pool's) first TRAP, keeping its name, flavour and artwork
untouched: **Gaian, 2 mana, common, `Neutralise a creature with cost
3 or less.`** — the creature-trap price (X one under the card's
natural cost, card-script.md 0.90's pricing note); it stays in play,
armed and seen, all week, until a cheap raider walks in, and the
opponent can bait it with a cheaper cast. The Greenwalker × Ancestor
bridge line shrinks to the Drowned Press-Gang, the Scout of the Two
Banners and the Shore Salvagers. The gate checked all 124 (0
issues); the print re-rendered; set 0.12.2.

## The brief — batch nine, as sent

```text
You generate card artwork for a print-and-play card game: the set
"Cacao — the New World" (Fantasy Fire Siege). Ten cards follow.
Generate exactly one image per card.

Rules for every image:
- Each card entry begins with "guid <uuid>". That guid is the filename:
  save the image as <guid>.webp — PNG or JPEG is also fine, it is
  converted on landing. Nothing else goes in the name.
- Landscape 800 x 600, opaque (no transparency).
- Style, always: painterly fantasy card art in the style of classical
  historical illustration — oil-painting brushwork, muted earth tones,
  one strong warm light source, cinematic composition, quiet and epic.
  No text, no letters, no numbers, no border, no frame, no signature.
  Platform-safe (the printed faces are uploaded to Roblox, whose
  Community Standards moderate uploaded images): no blood, no wounds,
  no bodies, no gore, no dismemberment, no cruelty to animals, no
  nudity, no sexual or romantic content, no alcohol, no gambling;
  violence only as period action at rest — a drawn weapon, a charge,
  nobody is hurt; death only as symbol or rite (skeletons, a gesture
  over stone, marigold light). The scene is the whole picture.

--- 1 · guid 7be49e42-5480-43d6-ad28-53358d05815a ---
Card: The Atlatl. Relic, belonging to no faction. Cost 2, common.
Flavour: "The dart flies farther than the arm that threw it."
Palette: pale hardwood, reed-mat tan, obsidian-grey dart points,
feather green and crimson, low amber sun.
Scene: a carved flat wooden spear-thrower with finger loops and a
bone hook resting on a woven reed mat, two feathered darts beside it,
late sun raking across the wood grain.
Save as 7be49e42-5480-43d6-ad28-53358d05815a.webp

--- 2 · guid b4bf6603-5c5f-4d69-ab92-d613c7f53090 ---
Card: The Burning Glass. Relic, belonging to no faction. Cost 4,
uncommon.
Flavour: "It waits for noon, and the wall does the rest."
Palette: crystal clear, warm white light, adobe gold, smoke grey,
limestone cream.
Scene: a polished crystal lens in a carved wooden frame on a stone
sill, noon sun focused through it to one bright point on a limestone
wall, a single thin wisp of smoke rising where it touches.
Save as b4bf6603-5c5f-4d69-ab92-d613c7f53090.webp

--- 3 · guid 61e9e74f-8b28-4859-bd7c-d4137586073d ---
Card: The Sunken Hoard. Relic, belonging to no faction. Cost 6, rare.
Flavour: "The court sank. The beans kept their worth."
Palette: deep lake green, gold-brown beans, aged wood, white
limestone, one green-gold shaft of light.
Scene: an open wooden chest on the floor of a flooded stone vault,
cacao beans spilling from it across the silt, still dark water
overhead, one shaft of green-gold light falling through a crack in
the stone above.
Save as 61e9e74f-8b28-4859-bd7c-d4137586073d.webp

--- 4 · guid c35b4790-da2d-4ea4-8d1d-a48ee62346cc ---
Card: War Paint of the Plains. Enchantment, faction Red Banner (the
nations of the plains). Cost 3, uncommon.
Flavour: "The paint dries facing the enemy."
Palette: buckskin, red ochre, tall golden grass, copper, dusk amber.
Scene: a painted hand pressing red ochre stripes onto a rawhide shield
laid out on the grass, a war lance resting at its side, last sun
across the tall prairie grass.
Save as c35b4790-da2d-4ea4-8d1d-a48ee62346cc.webp

--- 5 · guid 2cadef52-d872-4043-a872-5c5de2c590a7 ---
Card: The Letter of Marque. Enchantment, faction House of Nobles (the
Brethren of the Coast — the pirates). Cost 3, uncommon.
Flavour: "Paper, sealed, that makes the taking legal."
Palette: candle brass, dark oak, parchment cream, seal red, salt-grey
canvas.
Scene: a folded, unreadable parchment with a heavy red wax seal on a
captain's chart table, a brass compass and a quill beside it, a shaded
lantern swinging low over the wood.
Save as 2cadef52-d872-4043-a872-5c5de2c590a7.webp

--- 6 · guid b1f03007-fe4e-43e3-826c-b19e74cd0210 ---
Card: The Long Descent. Enchantment, faction Dark Legion (the Mexica
death court). Cost 2, uncommon.
Flavour: "Nine levels down, and each asks its toll."
Palette: charcoal stone, marigold flame, bone-dust grey, cold blue
depth.
Scene: a steep stone stair descending through nine shallow landings
into darkness, a single marigold lamp burning on each landing, the
lowest steps swallowed by black.
Save as b1f03007-fe4e-43e3-826c-b19e74cd0210.webp

--- 7 · guid 5aa33d27-7441-4604-8f61-d037501ae909 ---
Card: The Smuggler's Tide. Spell, faction House of Nobles (the
Brethren of the Coast — the pirates). Cost 2, common.
Flavour: "No ledger names what the night tide brings in."
Palette: night teal, lantern amber, wet silver sand, dark oak,
salt canvas.
Scene: a longboat grounded on a dark harbour beach at night, canvas
silhouettes hauling shapeless crates above the tide line, one shaded
lantern, the ship waiting far out beyond the surf.
Save as 5aa33d27-7441-4604-8f61-d037501ae909.webp

--- 8 · guid 85cd68c6-68bd-4bd9-8cc6-2dcb95cc5437 ---
Card: The Court Rises. Spell, faction Dark Legion (the Mexica death
court). Cost 4, uncommon.
Flavour: "Say the name at the stair, and someone answers wearing it."
Palette: obsidian, marigold light, feather green, bone white, night
stone.
Scene: rows of feathered mantles and painted masks laid out in rank on
a temple stair at night, marigold light climbing the steps through
thin smoke, the court assembling out of nothing.
Save as 85cd68c6-68bd-4bd9-8cc6-2dcb95cc5437.webp

--- 9 · guid b28b4620-4b73-4cc7-904b-0bbaebada3a5 ---
Card: The Green Swallows the Road. Spell, faction Gaian (the Maya
forest cities). Cost 3, uncommon.
Flavour: "The highway is a rumour the lianas do not honour."
Palette: limestone white, vine green, glass-water teal, orchid rose,
dusk gold.
Scene: a broad white limestone causeway half swallowed by lianas and
green glass water, orchids opening between the stones, one warm shaft
of dusk light down its remaining length.
Save as b28b4620-4b73-4cc7-904b-0bbaebada3a5.webp

--- 10 · guid ca486cdf-fb4f-45db-ba86-2560ba2c6ad0 ---
Card: The Case Is Adjourned. Spell, faction Empire (the law of the
West). Cost 2, uncommon.
Flavour: "The raid will be heard tomorrow, in a quieter court."
Palette: dusty ivory, brass, walnut brown, slatted amber light, paper
cream.
Scene: an empty frontier courtroom at dusk, a gavel resting on a
closed ledger, a brass star pinned to the desk, dust drifting in
slats of low sun between the window blinds, every chair vacant.
Save as ca486cdf-fb4f-45db-ba86-2560ba2c6ad0.webp
```
