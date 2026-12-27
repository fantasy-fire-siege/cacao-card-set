# Cacao — wave seven: the manifest (the gods by their claims)

Ten cards: the set's mythic capstone — the three god-claims of
`docs/set.md` become cards ("The gods go by their claims — a feathered
serpent, a smoking mirror, a lord of one dark house"; the set never
points and says) — beside the five tribal peaces and the two heavies
the factions were missing. Three rares: the claims themselves.

## The three claims (rares)

| guid | Card | Faction · type | Cost · body | Rules text |
|---|---|---|---|---|
| `959253ac-936b-4efa-b886-0b8d10f8a8d6` | The Feathered Serpent | Gaian · Creature — Greenwalker Spirit | 6 · 4/4 | `Flying.` |
| `490a4156-3405-4b51-93a1-c33879e5d36e` | The Smoking Mirror | Dark Legion · Spell | 3 | `Draw one random card from your faction's pool.` · `Freeze target creature.` |
| `127457c7-f603-4370-bd06-0cda2d01dee7` | The Lord of One Dark House | Dark Legion · Creature — Ancestor | 6 · 4/4 | `Indestructible.` |

The mirror is a relic again — a relic cannot target, so its speech
carries the whole host instead (the sight flies them past every
freeze). It is a draw, so it is rare.

## The five tribal peaces (the defender's tech)

A peace with a tribal hole — the tribe walks where strangers cannot.
All five cost 3, the pure peace's price: the hole is character, not a
discount.

| guid | Card | Faction | Cost | Rules text |
|---|---|---|---|---|
| `03344170-a864-421e-8d04-52adb4bdbeb3` | The Tall Grass Roads | Red Banner | 3 | `Non-Raider creatures deal no damage to your castle today.` |
| `2ebd748c-252f-4789-9ab0-5b651b1fc53e` | The Flower War | Dark Legion | 3 | `Non-Ancestor creatures deal no damage to your castle today.` |
| `c2a6371b-739c-4eda-a8be-d03f0703d74e` | The Causeway Sleeps | Gaian | 3 | `Non-Greenwalker creatures deal no damage to your castle today.` |
| `a349d315-859d-4181-ade3-532ec42a2af1` | The Harbour Answers No Flags | House of Nobles | 3 | `Non-Privateer creatures deal no damage to your castle today.` |
| `eed00da1-152f-469e-b177-004cf64976d9` | The Warrant Reads True | Empire | 3 | `Non-Marshal creatures deal no damage to your castle today.` |

## The two heavies

| guid | Card | Faction · type | Cost · body | Rarity | Rules text |
|---|---|---|---|---|---|
| `abcf4fc0-d08e-4166-b9fd-bdb74874f68a` | The Prize Galleon | House of Nobles · Creature — Privateer Ship | 5 · 3/4 | uncommon | `Plunder.` |
| `815730a8-7592-474e-847b-e7b31849bfab` | The Posse's Ring | Empire · Creature — Marshal | 5 · 3/4 | uncommon | `Bodyguard.` |

## Landing

All ten landed: the entries in `cards.json`, and `npm run render` for
the faces — the gate checked all eighty cards of the set, eighty ok.
The ten prints render without artwork until the batch above lands; the
brief below is the paste block for the image model.

## The brief — paste this once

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

--- 1 · guid 959253ac-936b-4efa-b886-0b8d10f8a8d6 ---
Card: The Feathered Serpent. Creature, faction Gaian (the Maya forest
cities). Cost 6, attack 4, defence 4, rare.
Flavour: "Where it flies, the year begins on time."
Palette: jungle green, jade, limestone white, storm silver, feather
sheen.
Scene: an enormous serpent dressed in green feathers spirals down out
of a storm sky toward a limestone court in the jungle, mist parting
under it, one shaft of warm light.
Save as 959253ac-936b-4efa-b886-0b8d10f8a8d6.webp

--- 2 · guid 490a4156-3405-4b51-93a1-c33879e5d36e ---
Card: The Smoking Mirror. Relic, belonging to no faction. Cost 3,
rare.
Flavour: "It shows every road; the smoke chooses which."
Palette: obsidian black, reed-mat tan, smoke grey, one ember-orange
glow.
Scene: a round obsidian mirror resting on a reed mat, thin smoke
curling up from its centre; inside the smoke, faint glowing roads fork
into the dark.
Save as 490a4156-3405-4b51-93a1-c33879e5d36e.webp

--- 3 · guid 127457c7-f603-4370-bd06-0cda2d01dee7 ---
Card: The Lord of One Dark House. Creature, faction Dark Legion (the
Mexica death court). Cost 6, attack 4, defence 4, rare.
Flavour: "The house has one door, and it opens outward."
Palette: deep charcoal, bone white, marigold light, volcanic stone.
Scene: a tall figure in a feathered mantle stands in the single
doorway of a dark stone house at night, marigold lamps on either side,
the doorway's light falling outward.
Save as 127457c7-f603-4370-bd06-0cda2d01dee7.webp

--- 4 · guid 03344170-a864-421e-8d04-52adb4bdbeb3 ---
Card: The Tall Grass Roads. Spell, faction Red Banner (the nations of
the plains). Cost 2, uncommon.
Flavour: "Strangers march on the map. Raiders walk the grass."
Palette: golden grass, buckskin, copper, storm grey at the edges.
Scene: a raiding band wades chest-deep through tall prairie grass that
bends along their path; at the picture's edge, lost strangers stand
out in the open.
Save as 03344170-a864-421e-8d04-52adb4bdbeb3.webp

--- 5 · guid 2ebd748c-252f-4789-9ab0-5b651b1fc53e ---
Card: The Flower War. Spell, faction Dark Legion (the Mexica death
court). Cost 2, uncommon.
Flavour: "The battle is by invitation; the city is not a prize."
Palette: marigold and maize gold, obsidian, feather green, warm dusk.
Scene: two lines of warriors meet in a flower-strewn field at dawn —
drawn clubs, formal postures, marigold petals drifting like rain, no
city anywhere in sight.
Save as 2ebd748c-252f-4789-9ab0-5b651b1fc53e.webp

--- 6 · guid c2a6371b-739c-4eda-a8be-d03f0703d74e ---
Card: The Causeway Sleeps. Spell, faction Gaian (the Maya forest
cities). Cost 2, uncommon.
Flavour: "The road is under the lake, and the lake keeps the secret."
Palette: still teal water, white sand under green glass, jungle shade,
dusk rose.
Scene: a white sand causeway emerges from a still lake at dusk, half
already reclaimed by vines and green glass water; a single heron
stands where a gate once was.
Save as c2a6371b-739c-4eda-a8be-d03f0703d74e.webp

--- 7 · guid a349d315-859d-4181-ade3-532ec42a2af1 ---
Card: The Harbour Answers No Flags. Spell, faction House of Nobles
(the Brethren of the Coast — the pirates). Cost 2, uncommon.
Flavour: "Every flag has asked. The harbour keeps its own."
Palette: weathered oak, grey harbour water, one black flag, pearl dusk.
Scene: a fortified harbour mouth at dusk, its great chain raised
between two stone towers; several ships with foreign colours turn away
in the swell, while one black-flagged brigantine slips beneath the
chain.
Save as a349d315-859d-4181-ade3-532ec42a2af1.webp

--- 8 · guid eed00da1-152f-469e-b177-004cf64976d9 ---
Card: The Warrant Reads True. Spell, faction Empire (the law of the
West). Cost 2, uncommon.
Flavour: "At the gate the law counts what may pass, and it is not you."
Palette: dusty ivory, brass, ledger paper white, noon heat.
Scene: a frontier gate at noon — a clerk in a dusty coat reads a
warrant aloud to a turned-away rider, marshals posted at either side,
heat shimmer on the road.
Save as eed00da1-152f-469e-b177-004cf64976d9.webp

--- 9 · guid abcf4fc0-d08e-4166-b9fd-bdb74874f68a ---
Card: The Prize Galleon. Creature, faction House of Nobles (the
Brethren of the Coast). Cost 5, attack 3, defence 4, uncommon.
Flavour: "It sank full. It sails fuller."
Palette: teal deep water, sunlit canvas, gold glint, pearl sky.
Scene: a sunken galleon rises out of teal water under full sail, its
hull seams glinting with spilled coin, light breaking over the
forecastle.
Save as abcf4fc0-d08e-4166-b9fd-bdb74874f68a.webp

--- 10 · guid 815730a8-7592-474e-847b-e7b31849bfab ---
Card: The Posse's Ring. Creature, faction Empire (the law of the
West). Cost 5, attack 3, defence 4, uncommon.
Flavour: "The ring stands where the law says stand."
Palette: prairie dusk, lantern amber, dusty ivory coats, brass.
Scene: marshals and wagons drawn into a tight defensive ring on open
plains at dusk, lanterns lit at the gaps, one rider closing the last
side.
Save as 815730a8-7592-474e-847b-e7b31849bfab.webp
```

## Landing a row (when its image comes back)

`art/<guid>.webp` (800 × 600 WEBP, opaque — convert if it arrived as
PNG/JPEG), credits into `cards.json` if the batch names an artist,
then `npm run render` and commit — CI fails on a stale print. The ten
prints already exist without artwork; a landing re-renders them.
