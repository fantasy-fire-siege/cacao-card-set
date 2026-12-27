# Cacao — wave eight: the manifest (the defender's answers)

Thirteen cards, ALL spells — the ANSWERS (card-script.md's defender
keywords, one form per card, priced by the scale: freeze and the
conditional destroys at 1–3, the edict at 3, destroy and the blast
and the wipe at 4). Creatures march for the attacker; the defence is
paper. One rare: the wipe. Every faction gets at least two answers;
every card answers.

| guid | Card | Faction · type | Cost | Rarity | Rules text |
|---|---|---|---|---|---|
| `73a09e0d-6155-49c8-85ca-51d9bfeb803a` | The Roots Take Hold | Gaian · Spell | 2 | common | `Freeze target creature.` |
| `4159d541-a1b5-4adf-95bd-bcc4df5e2637` | The Snare in the Green | Gaian · Spell | 1 | common | `Freeze target creature with attack 2 or less.` |
| `c121e5c8-6c5d-4842-bc98-b5b59676f338` | The Orchid's Answer | Gaian · Spell | 2 | common | `Deal 2 damage to target creature.` |
| `e77768a5-b355-470d-a8ed-8007bc17cb8a` | The Shield Line Holds | Red Banner · Spell | 2 | common | `Target creature gets -2/-0 today.` |
| `1426c822-5c3e-4146-a17d-409657099184` | Stakes in the Ground | Red Banner · Spell | 2 | common | `Your castle gains 3 defence.` |
| `31a83683-b66a-45ba-8187-cdb2b322dff3` | The Court Calls the Roll | Dark Legion · Spell | 4 | uncommon | `Destroy target creature.` |
| `e0c6279f-b975-4676-8833-4f8d6ea09194` | Smoke on the Road | Dark Legion · Spell | 2 | common | `Target creature gets -3/-0 today.` |
| `7ce31381-38f3-41a9-b30c-8f2083d7bda2` | The Marigold Tithe | Dark Legion · Spell | 3 | uncommon | `Destroy target creature with a +1/+1 counter.` |
| `1c466df0-224f-49e7-bf4e-979b7571b7b4` | The Broadside | House of Nobles · Spell | 4 | uncommon | `Deal 2 damage to every creature.` |
| `6e9df21f-6fd8-4524-8e45-51c76196ce14` | The Chain Is Up | House of Nobles · Spell | 2 | common | `Your castle takes 2 less damage today.` |
| `3970e283-36e8-4b0a-bd07-83ffb0be97e4` | The First Arrest | Empire · Spell | 3 | uncommon | `The attacker's weakest creature dies.` |
| `e4ed574f-43f0-4985-a56e-28d13702b947` | Struck From the Ledger | Empire · Spell | 2 | common | `Destroy target creature with attack 2 or less.` |
| `902fdf49-994d-4595-a1e7-f7d01506f498` | The Road Is Cleared | Empire · Enchantment | 2 | rare | `Enchanted creature cannot attack.` (was the wipe — changed entirely, 1.13) |

## Landing

All thirteen landed: the entries in `cards.json`, and `npm run render`
for the faces — the gate checked all ninety-three cards of the set,
ninety-three ok. The thirteen prints render without artwork until the
batch lands; the brief below is the paste block for the image model.

## The brief — paste this once

```text
You generate card artwork for a print-and-play card game: the set
"Cacao — the New World" (Fantasy Fire Siege). Thirteen cards follow.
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

--- 1 · guid 73a09e0d-6155-49c8-85ca-51d9bfeb803a ---
Card: The Roots Take Hold. Spell, faction Gaian (the Maya forest
cities). Cost 2, common.
Flavour: "The ground agrees with the roots: it stops."
Palette: deep jungle green, root brown, limestone, morning mist.
Scene: pale roots rising out of the earth and wrapping a marching
warrior's legs mid-step, the jungle closing in behind.
Save as 73a09e0d-6155-49c8-85ca-51d9bfeb803a.webp

--- 2 · guid 4159d541-a1b5-4adf-95bd-bcc4df5e2637 ---
Card: The Snare in the Green. Spell, faction Gaian (the Maya forest
cities). Cost 1, common.
Flavour: "The green is patient. The green is already tied."
Palette: moss green, vine dark, a single trap of woven vines, mist.
Scene: a snare of woven vines set into a mossy forest floor, half
closed around a warrior's ankle, the jungle utterly still.
Save as 4159d541-a1b5-4adf-95bd-bcc4df5e2637.webp

--- 3 · guid e77768a5-b355-470d-a8ed-8007bc17cb8a ---
Card: The Shield Line Holds. Spell, faction Red Banner (the nations
of the plains). Cost 2, common.
Flavour: "One line, and the line is patient."
Palette: painted hide shields, buckskin, copper, prairie dusk.
Scene: a shield line at rest — great painted shields interlocked, one
attacker's spear rebounding off them, the line unstepped.
Save as e77768a5-b355-470d-a8ed-8007bc17cb8a.webp

--- 4 · guid 1426c822-5c3e-4146-a17d-409657099184 ---
Card: Stakes in the Ground. Spell, faction Red Banner (the nations of
the plains). Cost 2, common.
Flavour: "One more line of stakes, one less day of worry."
Palette: fresh-cut wood, prairie gold, dusk fires, copper.
Scene: warriors driving a fresh row of sharpened stakes into the
prairie earth at dusk, campfires behind, the line half built.
Save as 1426c822-5c3e-4146-a17d-409657099184.webp

--- 5 · guid 31a83683-b66a-45ba-8187-cdb2b322dff3 ---
Card: The Court Calls the Roll. Spell, faction Dark Legion (the
Mexica death court). Cost 4, uncommon.
Flavour: "Every name is on the roll. It reached yours."
Palette: obsidian black, bone white, marigold light, temple stone.
Scene: a skeleton scribe unrolls a long paper roll down a temple
stair; where the roll's end points, a warrior stands still in the
marigold light.
Save as 31a83683-b66a-45ba-8187-cdb2b322dff3.webp

--- 6 · guid e0c6279f-b975-4676-8833-4f8d6ea09194 ---
Card: Smoke on the Road. Spell, faction Dark Legion (the Mexica death
court). Cost 2, common.
Flavour: "The road was there. Now the road is smoke."
Palette: smoke grey, causeway stone, marigold glow, black water.
Scene: a lake causeway vanishing into a drifting bank of sweet smoke;
a marching column stumbles somewhere inside it, only spears showing.
Save as e0c6279f-b975-4676-8833-4f8d6ea09194.webp

--- 7 · guid 1c466df0-224f-49e7-bf4e-979b7571b7b4 ---
Card: The Broadside. Spell, faction House of Nobles (the Brethren of
the Coast — the pirates). Cost 4, uncommon.
Flavour: "The ship answers all questions at once."
Palette: cannon smoke, teal sea, salt canvas, orange muzzle light.
Scene: a brigantine firing a full broadside at dawn — a line of
muzzle flashes through rolling smoke, oars and debris scattering on
the water below.
Save as 1c466df0-224f-49e7-bf4e-979b7571b7b4.webp

--- 8 · guid 6e9df21f-6fd8-4524-8e45-51c76196ce14 ---
Card: The Chain Is Up. Spell, faction House of Nobles (the Brethren
of the Coast). Cost 2, common.
Flavour: "The mouth of the harbour is closed today."
Palette: iron grey, harbour teal, stone towers, pearl dusk.
Scene: a massive harbour chain drawn taut between two stone towers at
dusk, waves breaking against it, an approaching ship's sails slack in
the distance.
Save as 6e9df21f-6fd8-4524-8e45-51c76196ce14.webp

--- 9 · guid 3970e283-36e8-4b0a-bd07-83ffb0be97e4 ---
Card: The First Arrest. Spell, faction Empire (the law of the West).
Cost 3, uncommon.
Flavour: "The law starts small, and it always starts."
Palette: dusty ivory, brass, prairie road dust, noon heat.
Scene: two marshals walking the smallest rider of an attacking band
off a dusty road by the arms, the rest of the band held back by a
drawn line in the dust.
Save as 3970e283-36e8-4b0a-bd07-83ffb0be97e4.webp

--- 10 · guid e4ed574f-43f0-4985-a56e-28d13702b947 ---
Card: Struck From the Ledger. Spell, faction Empire (the law of the
West). Cost 2, common.
Flavour: "The name came off the ledger, and the creature came off the
road."
Palette: ledger paper white, brass, ink black, road dust.
Scene: an open ledger on a road-agent's knee, one name struck through
with a single brass pen; behind, a rider turns their horse from the
road.
Save as e4ed574f-43f0-4985-a56e-28d13702b947.webp

--- 11 · guid 902fdf49-994d-4595-a1e7-f7d01506f498 ---
Card: The Road Is Cleared. Spell, faction Empire (the law of the
West). Cost 4, rare.
Flavour: "Nothing on the road. Nothing off it."
Palette: empty road white, heat shimmer, a single brass star, dusk.
Scene: a long dusty frontier road entirely empty to the horizon, one
fallen hat rolling in the wind, a lone marshal standing at the edge
with a drawn warrant.
Save as 902fdf49-994d-4595-a1e7-f7d01506f498.webp

--- 12 · guid 7ce31381-38f3-41a9-b30c-8f2083d7bda2 ---
Card: The Marigold Tithe. Spell, faction Dark Legion (the Mexica
death court). Cost 3, uncommon.
Flavour: "Whatever the chiefs raise, the court tithes."
Palette: marigold orange, obsidian black, jade, temple smoke.
Scene: skeleton hands collecting a share of marigold offerings from a
shrine heaped with green feathers and jade, one offering held up to
the smoke.
Save as 7ce31381-38f3-41a9-b30c-8f2083d7bda2.webp

--- 13 · guid c121e5c8-6c5d-4842-bc98-b5b59676f338 ---
Card: The Orchid's Answer. Spell, faction Gaian (the Maya forest
cities). Cost 2, common.
Flavour: "Beauty, kept at arm's length."
Palette: orchid white and violet, deep jungle green, limestone, mist.
Scene: a great orchid on a limestone wall snapping its stem toward a
reaching hand, the flower's thorn in sharp focus, mist beyond.
Save as c121e5c8-6c5d-4842-bc98-b5b59676f338.webp
```

## Landing a row (when its image comes back)

`art/<guid>.webp` (800 × 600 WEBP, opaque — convert if it arrived as
PNG/JPEG), credits into `cards.json` if the batch names an artist,
then `npm run render -- --card <guid>` per card and commit — CI fails
on a stale print. The thirteen prints already exist without artwork;
a landing re-renders them per card.
