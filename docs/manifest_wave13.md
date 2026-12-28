# Cacao — wave thirteen: the manifest (the fire)

Ten cards, ZERO rares: five BURN-BEARERS, one per faction, one plain
line — the game's newest evergreen rides its first wave (card-script.md
0.96) — and five FIRE CARDS: two burn spells, two extinguishes, one
drill. BURN — "Each time I hit the castle, half the time the city
catches fire — a burning city takes 1 damage at each dusk." — the
script's first printed CHANCE, and the roll is the seed's hash: the
same week replays the same fire. Fire is a state, not a stack; the
burning city eats 1 at each dusk's end, after the heals and the
rebuild, and nothing that answers an attack answers it — the fire is
inside the walls. THE FIREPROOF TRAIT lands in the same wave:
`This city can't burn.` on all six blue and red cities — the Cove, the
Market, the Council of the Free Flag, the Quiet Anchorage, the Council
of the Talking Grass and the Signal Fires keep their lines and gain the
immunity (card-script.md 0.96: the trait sits beside the one bonus; a
suppress opens the window for its day). Half the wave's own market
cannot burn what it sells — the set reads both sides of the torch.

## The wave's shape

- **The bearers** price mid (card-design.md "BURN prices the CHANCE"):
  the Runner 2·2/1 common carries the keyword into the swarm slot; the
  Smoke Dancer 3·1/3, the Cane-Fire Keeper 3·2/2, the Torch Galleon
  4·3/3 and the Scorch Line 4·2/4 hold the uncommon bands.
- **The spells** — the Canebrake Fire 2 is the pure chance; Ember of
  the Old Gods 4 rides the fire on a certain ram of 2; the Wet Season 1
  is the cleanse bare (dead weight while the city is clean — that is
  the price of the answer); the Salt-Rain Squall 2 pairs the cleanse
  with a ward of 2.
- **The Fire-Drill** 4·Use is the Burning Glass's sister (Use: deal 1):
  once a day, half the time — a relic is Neutral, any mana pays.

## Landing

Data landed first (0.14.0; the burn wording reads the BURNING
CONDITION since 0.15.9 — ffs-rules 18d16f4); batch thirteen's artwork
LANDED WITH THE
PRINTS at 0.15.8 — five QA rounds on the generator's side (the Buddha
effigy caught and redone as a blocky Mexica idol; bare-breasted dancer
redone clothed; crew silhouettes zoom-verified off the galleon; the
Scorch Line's moon removed with an image edit, column verified to
specks; a smoke-first prompt with zero fire words finally gave the
Dancer its coil). `npm run check` — 147 cards, 146 ok, 1 warning, 0
rejected. The ten faces rendered, CARDS.md and the browsable PDF
rebuilt (14 pages, 7.0 MB — every face in the repo at last), and the
set preview ships complete. Set 0.14.0 → 0.15.8.

| guid | Card | Faction · type | Cost · body | Rarity | Rules text |
|---|---|---|---|---|---|
| `6b43e35f-5b6f-4804-aeec-2c9aaa471c08` | Fire-Drive Runner | Red Banner · Creature — Raider | 2 · 2/1 | common | `Burn.` |
| `28394db8-2d92-430c-ab9e-00d948914a58` | The Smoke Dancer | Dark Legion · Creature — Ancestor | 3 · 1/3 | uncommon | `Burn.` |
| `3a7cd476-092f-40a4-8873-b377773f797e` | Cane-Fire Keeper | Gaian · Creature — Greenwalker | 3 · 2/2 | uncommon | `Burn.` |
| `62598a57-4713-4d1e-a6c8-d0bbaaa3a723` | The Torch Galleon | House of Nobles · Creature — Privateer | 4 · 3/3 | uncommon | `Burn.` |
| `56dce708-1a2d-4636-b05c-a4825311a3f1` | The Scorch Line | Empire · Creature — Marshal | 4 · 2/4 | uncommon | `Burn.` |
| `4fac4918-bf94-46e3-b479-cfab546d0506` | The Canebrake Fire | Red Banner · Spell | 2 | common | `The enemy city catches fire — 50% chance of inflicting the burning condition.` |
| `54a95224-27a6-44c8-81ae-4bff01b4d504` | Ember of the Old Gods | Dark Legion · Spell | 4 | uncommon | `The enemy city catches fire — 50% chance of inflicting the burning condition. / Deal 2 damage to the enemy castle.` |
| `230d87d3-fb01-4c55-82ad-9e4f5324a40c` | The Wet Season | Gaian · Spell | 1 | common | `Cleanse your city.` |
| `4e80f019-b561-4daa-8b17-f6ad2e3ae17e` | The Salt-Rain Squall | House of Nobles · Spell | 2 | common | `Cleanse your city. / Your castle takes 2 less damage today.` |
| `23527888-c5a9-4610-b28e-6b8eeae90a21` | The Fire-Drill | Empire · Relic | 4 | uncommon | `Use: The enemy city catches fire — 50% chance of inflicting the burning condition.` |

## The brief — batch thirteen, as sent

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
  nobody is hurt; death only as symbol or rite. The scene is the whole
  picture. Painterly brushwork, never photographic.
- Material culture, always Mesoamerican, Caribbean-colonial or
  American-frontier: no European dress or armour, no Asian
  architecture, no religious iconography, no steel plate, no modern
  elements (no motorboats, no docks, no towers, no fences, no buildings
  beyond colonial-colonial stone or timber).
- Fire is these cards' subject and is fine; flames are the point of
  the wave. Keep fire warm orange-gold, never supernatural green or
  blue.

--- 1 · guid 6b43e35f-5b6f-4804-aeec-2c9aaa471c08 ---
Card: Fire-Drive Runner. Creature, faction Red Banner (the nations of
the plains). Cost 2, attack 2, defence 1, common.
Flavour: "The grass burns ahead of the herd, and the herd runs where
it is driven."
Palette: tall-grass gold, ember orange, smoke grey, dusk red cloth,
warm bronze skin.
Scene: one raider sprinting low through tall prairie grass, holding a
burning brand low to set the grass alight, a line of low fire curling
behind them, far-off bison silhouettes running the same direction,
pure motion, dusk light.
Save as 6b43e35f-5b6f-4804-aeec-2c9aaa471c08.webp

--- 2 · guid 28394db8-2d92-430c-ab9e-00d948914a58 ---
Card: The Smoke Dancer. Creature, faction Dark Legion (the Mexica
death court). Cost 3, attack 1, defence 3, uncommon.
Flavour: "The smoke goes up. What it says when it gets there is
between them."
Palette: night indigo, thick charcoal smoke, marigold light, feather
green, clay red.
Scene: a single Ancestor dancer mid-spin at night, clay rattle in
hand, wrapped in one great slow coil of thick black smoke spiralling
up from a small fire bowl, painted skin, feather mantel, the smoke the
brightest thing in the picture.
Save as 28394db8-2d92-430c-ab9e-00d948914a58.webp

--- 3 · guid 3a7cd476-092f-40a4-8873-b377773f797e ---
Card: Cane-Fire Keeper. Creature, faction Gaian (the Maya forest
cities). Cost 3, attack 2, defence 2, uncommon.
Flavour: "The cane must burn before it can be walked again."
Palette: cane gold, fire-line orange, ash grey, new-green shoots, warm
dawn light.
Scene: a greenwalker standing calm at the edge of a controlled
canebrake burn, dry cane burning in a neat line before them, young
green shoots already pushing through the black ash at their feet, one
hand raised, dawn light.
Save as 3a7cd476-092f-40a4-8873-b377773f797e.webp

--- 4 · guid 62598a57-4713-4d1e-a6c8-d0bbaaa3a723 ---
Card: The Torch Galleon. Creature, faction House of Nobles (the
Brethren of the Coast — the pirates). Cost 4, attack 3, defence 3,
uncommon.
Flavour: "She does not board. She does not need to."
Palette: midnight sea, sail canvas cream, fire orange and gold, hull
timber brown, spray white.
Scene: a period sailing galleon with her sails FULLY SET crossing a
dark cove headland with her own hull alight, calm and deliberate,
firelight on the water, no crew visible, no other boats. (Sails fully
set, never furled or half-furled.)
Save as 62598a57-4713-4d1e-a6c8-d0bbaaa3a723.webp

--- 5 · guid 56dce708-1a2d-4636-b05c-a4825311a3f1 ---
Card: The Scorch Line. Creature, faction Empire (the law of the West).
Cost 4, attack 2, defence 4, uncommon.
Flavour: "The law keeps what it can hold, and holds what it has
burned."
Palette: plain dust gold, fire red line, slate blue-grey cloth,
heat-white sky, smoke grey.
Scene: a single-file column of Imperial marshals in the far distance
burning a straight line across an enormous empty plain, heat shimmer
lifting, the black burned line behind them, epic scale, tiny figures,
no town, no onlookers.
Save as 56dce708-1a2d-4636-b05c-a4825311a3f1.webp

--- 6 · guid 4fac4918-bf94-46e3-b479-cfab546d0506 ---
Card: The Canebrake Fire. Spell, faction Red Banner. Cost 2, common.
Flavour: "One spark, dry stalks, and the whole plain is a lamp."
Palette: night plain black-gold, lamp-orange fire wall, rising sparks,
star field, smoke grey.
Scene: a wide night shot of the whole plain burning as one low bright
line, a single small spark point in foreground dry stalks, sparks
rising toward the stars, no people anywhere.
Save as 4fac4918-bf94-46e3-b479-cfab546d0506.webp

--- 7 · guid 54a95224-27a6-44c8-81ae-4bff01b4d504 ---
Card: Ember of the Old Gods. Spell, faction Dark Legion. Cost 4,
uncommon.
Flavour: "The gods took the smoke and left the fire."
Palette: temple stone grey, ember red-gold, obsidian black, marigold
light, incense smoke.
Scene: deep inside a stone temple, one old carved god effigy with a
live ember glowing in its lap, thin incense smoke, a single shaft of
warm light finding it, no people.
Save as 54a95224-27a6-44c8-81ae-4bff01b4d504.webp

--- 8 · guid 230d87d3-fb01-4c55-82ad-9e4f5324a40c ---
Card: The Wet Season. Spell, faction Gaian. Cost 1, common.
Flavour: "The rains come, and even the fire goes quiet."
Palette: ash black field, rain blue-grey, steam white, first green,
soft silver light.
Scene: the season's first rain falling heavy on a burned field, thin
steam rising off the black stubble, one green shoot in the foreground,
quiet and relieved, no people.
Save as 230d87d3-fb01-4c55-82ad-9e4f5324a40c.webp

--- 9 · guid 4e80f019-b561-4daa-8b17-f6ad2e3ae17e ---
Card: The Salt-Rain Squall. Spell, faction House of Nobles. Cost 2,
common.
Flavour: "The sea answers a fire on the coast first."
Palette: cove teal, squall slate, salt spray white, mast timber, cold
gold light behind cloud.
Scene: a sea squall rolling across a small colonial cove, a heavy
salt-rain curtain sweeping the water, one sailing ship at anchor
running bare in the gusts, spray and rain mixed, palms on the shore,
no modern elements.
Save as 4e80f019-b561-4daa-8b17-f6ad2e3ae17e.webp

--- 10 · guid 23527888-c5a9-4610-b28e-6b8eeae90a21 ---
Card: The Fire-Drill. Relic, faction Empire (Neutral — the law of the
West). Cost 4, uncommon.
Flavour: "Stick, cord, and patience: the oldest law of light."
Palette: woven mat tan, hardwood brown, cord cream, ember red, soft
lamplight.
Scene: a fire-drill kit laid out on a woven mat — hearth board, long
spindle, cord coil, palm-sized stones, a tiny pile of fresh ember dust
catching the light — a still life on a wooden table, warm lamplight,
visible oil-painting strokes, absolutely not photographic.
Save as 23527888-c5a9-4610-b28e-6b8eeae90a21.webp
```

Landing notes for this batch: all ten guids are already in cards.json
(0.14.0) with prints pending; the ten webp files land in `art/`, the
prints render, and the set preview finally rebuilds (it needs every
face in the repo). The fire is these cards' subject — flames are fine
in this batch only; the spectral-patron caveat (ember words flipping
smoke to flames) does not apply here.
