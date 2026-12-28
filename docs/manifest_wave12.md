# Cacao — wave twelve: the manifest (the heavies and the altars)

Nine cards, ZERO rares (a big animal is an uncommon body, however big
— card-design.md 7.2; lords are uncommon by design): five MYTHICAL
BODIES, one per faction, plain or one simple line — the set's heavies
were thin (5-cost: 5, 6-cost: 2) and the curve asked for exactly this
— and four CHEAP SACRIFICE OUTLETS, the set's first (`Sacrifice
another creature: …` — once a day, the bearer sits that day out, the
death is REAL: `Fallen:` fires, mourn feeds, afterlife returns at
dawn). The outlets' payoffs price by the feed rule (2 mana per body
at the small costs); three of the four are mana outlets, so the
POWER TABLE RUNS before the batch closes (card-design.md 8.5 — the
granary-year shape, the one case where "on demand" waits).

## The combos the altars open

- **Afterlife loops** — Falling Eagle, Shadow and the Deathless
  Champion die at dusk, stand up at dawn, pay out again daily.
- **The token mills** — Cargo of the Deep, Salt-Tattooed
  Coast-Brother, Marigold Ferry's Fallen token become mana or castle
  damage.
- **Mourn with a pump it controls** — Marigold Ember-Mouse finally
  grows on deaths somebody chose.
- **Relic ramp** — the Requisition feeds the dear relics the
  Workshop Hand's way, on bodies.

## Landing

Batch eleven artwork (nine images, all guids unchanged) landed with
the data: `art/<guid>.webp`, the entries in `cards.json`, `npm run
check` — 133 cards, 129 ok, 4 ok with warnings (the four plain
bodies: the warning is the wave's honest design), 0 rejected — and
the nine prints rendered. Set 0.13.0. The generator's QA rounds
(period slips read and re-rolled: old-world fruit on the tray,
colonnades behind the skeleton, a photographic clerk discarded; the
walking ceiba refused to move twice and the final take anchors the
stride in a ravine crossing) are in the batch manifest. The plank is
framed as the Brethren welcome-rite — walker grinning, crew amused,
plank at a mooring post — so the scene stays platform-safe.

| guid | Card | Faction · type | Cost · body | Rarity | Rules text |
|---|---|---|---|---|---|
| `925f85f0-9c06-44f7-967c-e9863e1d605a` | The Old Bull of the Tall Grass | Red Banner · Creature — Raider Beast | 5 · 3/4 | uncommon | *(none)* |
| `a8579201-cc78-44d1-8c09-560f56bc3b00` | The Bone Standard | Dark Legion · Creature — Ancestor | 6 · 3/4 | uncommon | *(none)* |
| `5c014afb-8d0d-4d5e-b00a-c0f3b969f92e` | The Ceiba That Walks | Gaian · Creature — Greenwalker | 6 · 4/4 | uncommon | *(none)* |
| `23af59cd-3bb4-4a95-a58f-f93e4e729cf3` | The Old One of the Shallows | House of Nobles · Creature — Privateer Beast | 6 · 3/4 | uncommon | *(none)* |
| `7c0f8e59-b809-4130-910c-2e730edcacd4` | The Brass Hawk | Empire · Creature — Marshal Beast | 5 · 3/3 | uncommon | `Flying.` |
| `90268644-ed21-4415-9706-7975f2ca98f6` | The Feast Before the Raid | Red Banner · Creature — Raider | 1 · 1/1 | common | `Sacrifice another creature: Gain 2 Red Banner mana today.` |
| `5e31f610-fac3-4b16-b5e2-ff9ac59f64de` | The Offering at the Stair | Dark Legion · Creature — Ancestor | 2 · 1/2 | uncommon | `Sacrifice another creature: Deal 2 damage to the enemy castle.` |
| `d299273e-9700-4ac7-bb39-4693d8813e02` | Walk the Plank | House of Nobles · Creature — Privateer | 2 · 1/2 | uncommon | `Sacrifice another creature: Gain 2 mana of the battlefield's faction today.` |
| `b681415c-422f-4ecb-beed-81d75913cc27` | The Requisition | Empire · Creature — Marshal | 1 · 1/1 | common | `Sacrifice another creature: Gain 2 relic mana today.` |

## The brief — batch eleven, as sent

```text
You generate card artwork for a print-and-play card game: the set
"Cacao — the New World" (Fantasy Fire Siege). Nine cards follow.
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
- Material culture, always Mesoamerican, Caribbean-colonial or
  American-frontier: no European dress or armour, no Asian
  architecture, no religious iconography, no steel plate.

--- 1 · guid 925f85f0-9c06-44f7-967c-e9863e1d605a ---
Card: The Old Bull of the Tall Grass. Creature, faction Red Banner
(the nations of the plains). Cost 5, attack 3, defence 4, uncommon.
Flavour: "He has outlived every raid that found him."
Palette: golden grass, storm grey, hide brown, turquoise paint marks,
dusk amber.
Scene: an enormous ancient bison bull standing alone in tall prairie
grass, old painted marks on his hide, head low, utterly unbothered,
storm light behind him.
Save as 925f85f0-9c06-44f7-967c-e9863e1d605a.webp

--- 2 · guid a8579201-cc78-44d1-8c09-560f56bc3b00 ---
Card: The Bone Standard. Creature, faction Dark Legion (the Mexica
death court). Cost 6, attack 3, defence 4, uncommon.
Flavour: "Not raised. It walks."
Palette: obsidian black, bone white, marigold light, feather green,
night stone.
Scene: a towering standard of stacked bones and old banners walking
on its own across a dark plaza, marigold lamps burning at its base,
thin smoke, no bearer anywhere.
Save as a8579201-cc78-44d1-8c09-560f56bc3b00.webp

--- 3 · guid 5c014afb-8d0d-4d5e-b00a-c0f3b969f92e ---
Card: The Ceiba That Walks. Creature, faction Gaian (the Maya forest
cities). Cost 6, attack 4, defence 4, uncommon.
Flavour: "The forest does not march. This one does."
Palette: deep jungle green, limestone grey root-legs, orchid rose,
mist, one shaft of warm light.
Scene: a colossal ceiba tree on great root-legs mid-stride out of the
jungle, vines and orchids trailing off it, smaller green creatures
hurrying in its shade.
Save as 5c014afb-8d0d-4d5e-b00a-c0f3b969f92e.webp

--- 4 · guid 23af59cd-3bb4-4a95-a58f-f93e4e729cf3 ---
Card: The Old One of the Shallows. Creature, faction House of Nobles
(the Brethren of the Coast — the pirates). Cost 6, attack 3, defence
4, uncommon.
Flavour: "The charts mark it as a reef."
Palette: teal shallows, wreck-timber grey, pearl light, salt canvas,
dusk rose.
Scene: a vast slow sea-creature surfacing in teal shallows beside a
sailing ship, barnacled like a sunken wreck, gulls rising, warm dusk
light.
Save as 23af59cd-3bb4-4a95-a58f-f93e4e729cf3.webp

--- 5 · guid 7c0f8e59-b809-4130-910c-2e730edcacd4 ---
Card: The Brass Hawk. Creature, faction Empire (the law of the West).
Cost 5, attack 3, defence 3, uncommon.
Flavour: "Where it circles, the warrant is already served."
Palette: brass gold, dusty ivory, prairie blue sky, noon heat, leather
brown.
Scene: a great hawk of polished brass wings wide over a frontier
plain, sunlight flaring off one wing, riders far below looking up.
Save as 7c0f8e59-b809-4130-910c-2e730edcacd4.webp

--- 6 · guid 90268644-ed21-4415-9706-7975f2ca98f6 ---
Card: The Feast Before the Raid. Creature, faction Red Banner (the
nations of the plains). Cost 1, attack 1, defence 1, common.
Flavour: "Nobody rides on an empty stomach."
Palette: firelight amber, maize gold, hide brown, night prairie blue.
Scene: a small cook crouched over a fire pit at a night camp stirring
a great pot, war bands waiting in a circle behind, one drum, warm
firelight only.
Save as 90268644-ed21-4415-9706-7975f2ca98f6.webp

--- 7 · guid 5e31f610-fac3-4b16-b5e2-ff9ac59f64de ---
Card: The Offering at the Stair. Creature, faction Dark Legion (the
Mexica death court). Cost 2, attack 1, defence 2, uncommon.
Flavour: "What goes down the stair serves the court below."
Palette: obsidian black, marigold light, jade green, black water.
Scene: a hooded attendant at the top of a flooded temple stair
lowering a small laden tray into dark water, marigold light rising up
the steps.
Save as 5e31f610-fac3-4b16-b5e2-ff9ac59f64de.webp

--- 8 · guid d299273e-9700-4ac7-bb39-4693d8813e02 ---
Card: Walk the Plank. Creature, faction House of Nobles (the Brethren
of the Coast — the pirates). Cost 2, attack 1, defence 2, uncommon.
Flavour: "A short walk, a long welcome."
Palette: night teal, lantern amber, wet oak, salt canvas, moon pearl.
Scene: a plank run out over dark water from a brigantine's rail, a
figure halfway along it with arms out for balance, the crew watching
from the rigging, one lantern.
Save as d299273e-9700-4ac7-bb39-4693d8813e02.webp

--- 9 · guid b681415c-422f-4ecb-beed-81d75913cc27 ---
Card: The Requisition. Creature, faction Empire (the law of the
West). Cost 1, attack 1, defence 1, common.
Flavour: "Everything is counted. Some things twice."
Palette: dusty ivory, ledger paper cream, brass, noon heat, leather
brown.
Scene: a small federal clerk with a strap-backed ledger box marching
away from a stockade gate, leading one tied goat by a rope, dust and
heat shimmer, utterly official.
Save as b681415c-422f-4ecb-beed-81d75913cc27.webp
```

## The power table (2026-12-28) — the wave closes as designed

Ran per card-design.md 8.5 (three mana outlets in one wave — the
granary shape). Verdict, per row:

- **The Old Bull of the Tall Grass** lands on the White Buffalo's
  row (rank 608 vs 609, power 5.42 vs 5.41) — 7.2's "a big animal is
  an uncommon body however big" made visible: same body, scarcity
  sets the rarity.
- **The 6-costs** (Bone Standard, Ceiba, Old One) measure near zero
  (ranks 797/878/873, castRate 0.12–0.15) — Mossbound Warden and the
  Lord of One Dark House territory: the auto-pilot never ramps, the
  known blind spot (8.1), and ramp players are who 6-drops are for.
- **The Offering at the Stair** is mid (507, 6.79) — the hot-worry
  was unfounded: 2 damage per body, once a day, is honest.
- **The mana outlets measure hot only against the sim's own
  fast-mana family**: the Requisition (166, 13.44) and the Feast
  (211, 12.59) sit beside Moonshine Ring (921, 0) and Workshop Hand
  (963, 0) — the pilot undervalues its own bodies and spends them
  freely, a human pays the real price. 8.1: believe the judgement.
  Walk the Plank is mid (424). Watch all three in league play; tune
  when play says so, not when the table does.
- **Cargo of the Deep** rose 101 → 94 — the token mill gained its
  payoffs, the loop the wave was built for.

## The re-speccing (0.14.1, card-script.md 0.97/0.98)

The wave's back half changed its shape after the fire shipped: the
THREE MANA GIVERS leave the body count and become RARE ARMED-BEARER
ENCHANTMENTS — `Enchanted creature has Sacrifice another creature: …`
(the Feast Before the Raid 2, Walk the Plank 3, the Requisition 2):
once a day the bearer buries another body for the payoff and sits its
attack out; the death is real. And THREE OF THE FIVE MYTHS stop being
creatures — the Bone Standard 4, the Ceiba That Walks 4 and the Old
One of the Shallows 5 are UNCOMMON ENCHANTMENT BOONS now (+3/+3;
+2/+2 with overrun; +2/+3 with deadly): the myth rides whoever bears
it. The Old Bull and the Brass Hawk stay creatures — one plain body
remains the wave's honest warning (gate 143: 142 ok, 1 warning, 0
rejected). Guids, names, flavour and artwork unchanged; the six faces
re-rendered. Wave thirteen's two answers say Cleanse now (0.98 — the
status ledger's one answer), and the fire wave's art brief is
unchanged.
