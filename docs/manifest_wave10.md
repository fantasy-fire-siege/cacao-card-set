# Cacao — wave ten: the manifest (the bridges)

Four bridge creatures — the cards that carry TWO tribes across a
faction line, so a tribal hand draws on more than one faction's
support (the Stallion lifts Raiders; the Scout of the Two Banners is
a Raider in the Empire's colours, and the Marshals' Ride lifts him
too) — and two re-prices from play: the Feathered Serpent descends a
mana and grows with the seasons (5 mana, 4/4, flying and tide), and
the Warrant Reads True costs 3 (the pure peace's price — the hole
stopped being a discount).

## The bridges

| guid | Card | Faction · type | Cost · body | Rarity | Rules text |
|---|---|---|---|---|---|
| `b4262270-f2e0-4c80-b1f5-3868ff610aff` | The Drowned Press-Gang | Dark Legion · Creature — Ancestor Privateer | 3 · 2/2 | uncommon | `Arrival: Put a 1/1 Ancestor token onto your board.` |
| `acd6ae32-3229-4359-9e17-e14d96c92537` | Scout of the Two Banners | Empire · Creature — Marshal Raider | 2 · 1/2 | common | `Charge.` |
| `428ba50a-2833-4d9f-9b6d-5946660ca9e5` | The Green Over the Sunken Court | Gaian · Creature — Greenwalker Ancestor | 2 · 1/2 | common | `Tide, standoff.` |
| `9a0660b2-41bc-4e60-b89d-3ea4730a2b21` | The Shore Salvagers | House of Nobles · Creature — Privateer Raider | 3 · 2/2 | uncommon | `Plunder.` |

The bridges write themselves out of the set's background: the
drowned Brethren answer the lake court's roll (Ancestor × Privateer),
the scout holds both reins of one land's two halves (Marshal ×
Raider), the moss keeps the sunken court's watches (Greenwalker ×
Ancestor), and the shore raiders call their salvage salvage
(Privateer × Raider).

## The two re-prices

| guid | Card | Was | Now |
|---|---|---|---|
| `959253ac-936b-4efa-b886-0b8d10f8a8d6` | The Feathered Serpent | 6 mana, 4/4, flying | **5 mana, 4/4, flying and tide** — where it flies, the year begins on time |
| `eed00da1-152f-469e-b177-004cf64976d9` | The Warrant Reads True | 2 mana | **3 mana** — the pure peace's price; the hole stopped being a discount |

## Landing

The re-prices re-rendered (the Serpent's print is current); the four
bridges landed with entries and artless prints — the brief below is
the paste block for the image model.

## The brief — paste this once

```text
You generate card artwork for a print-and-play card game: the set
"Cacao — the New World" (Fantasy Fire Siege). Four cards follow.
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

--- 1 · guid b4262270-f2e0-4c80-b1f5-3868ff610aff ---
Card: The Drowned Press-Gang. Creature, faction Dark Legion (the
Mexica death court) — and the Brethren's drowned crew, in its
colours. Cost 3, attack 2, defence 2, uncommon.
Flavour: "The drowned crew answers whichever roll is read loudest."
Palette: black lake water, salt-bleached canvas, marigold light, bone
white.
Scene: drowned sailors in tattered salt-stained pirate coats standing
in a line on the lake bed, marigold light from the temple stair
above, one of them holding the rolled call-sheet of names.
Save as b4262270-f2e0-4c80-b1f5-3868ff610aff.webp

--- 2 · guid acd6ae32-3229-4359-9e17-e14d96c92537 ---
Card: Scout of the Two Banners. Creature, faction Empire (the law of
the West) — riding for the nations' banner too. Cost 2, attack 1,
defence 2, common.
Flavour: "One land, two banners — and one rider holding both reins."
Palette: prairie gold, dusty ivory coat, one painted shield slung at
the saddle, noon heat.
Scene: a scout on horseback between two standards — a brass-star
pole and a painted banner — riding the ridge line, both flags in one
frame.
Save as acd6ae32-3229-4359-9e17-e14d96c92537.webp

--- 3 · guid 428ba50a-2833-4d9f-9b6d-5946660ca9e5 ---
Card: The Green Over the Sunken Court. Creature, faction Gaian (the
Maya forest cities) — the moss that keeps the drowned court's
watches. Cost 2, attack 1, defence 2, common.
Flavour: "The court slept. The moss kept the watches."
Palette: moss green on limestone white, still water, dusk rose.
Scene: a small figure of moss and stone standing sentry on a drowned
limestone lintel, green spreading in rings across the black water
around it.
Save as 428ba50a-2833-4d9f-9b6d-5946660ca9e5.webp

--- 4 · guid 9a0660b2-41bc-4e60-b89d-3ea4730a2b21 ---
Card: The Shore Salvagers. Creature, faction House of Nobles (the
Brethren of the Coast — the pirates) — the shore raiders who call it
salvage. Cost 3, attack 2, defence 2, uncommon.
Flavour: "They raid the shore and call it salvage."
Palette: wreck-timber grey, teal shallows, salt canvas, warm dusk.
Scene: privateers wading through teal shallows hauling salvage from a
broken hull at dusk — crates, rope, one chest — their ship waiting
beyond the surf.
Save as 9a0660b2-41bc-4e60-b89d-3ea4730a2b21.webp
```

## Landing a row (when its image comes back)

`art/<guid>.webp` (800 × 600 WEBP, opaque — convert if it arrived as
PNG/JPEG), credits into `cards.json` if the batch names an artist,
then `npm run render -- --card <guid>` per card and commit — CI fails
on a stale print. The four prints already exist without artwork; a
landing re-renders them per card.
