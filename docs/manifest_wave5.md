# Cacao — wave five: the manifest (the chiefs and the band)

Seven cards, all creatures, all tribal — the set's first CHIEFs (the
lords: "My tribe-mates get +1/+1 while I stand.") and its first BAND
bodies ("I get +1/+0 for each other creature of my tribe.") — the two
new evergreen keywords of card-script.md 0.94. Five chiefs, one per
tribe; two band bodies (the Red Banner's shield line and the death
court's drummers). No rare: lords are uncommon by design.

The data is landed (`cards.json`); the artwork is the only thing
pending. The whole brief for the image model is the ONE block below —
written for a fresh session that knows nothing about the set. Paste it
whole; every card entry carries its guid (the filename).

## The brief — paste this once

```text
You generate card artwork for a print-and-play card game: the set
"Cacao — the New World" (Fantasy Fire Siege). Seven cards follow.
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

--- 1 · guid 15a53b09-d110-418e-b661-d9f0960a8bd0 ---
Card: War-Chief of the Plains. Creature, faction Red Banner (the
nations of the plains). Cost 3, attack 2, defence 2, uncommon.
Flavour: "The band is a lance; it is the point."
Palette: buckskin, copper, turquoise, war paint, prairie dust, dawn.
Scene: a plains war chief stands at the point of a long shield line
at first light — feathered banner, painted shield, the whole band
arrayed behind in ranks that fade into the prairie.
Save as 15a53b09-d110-418e-b661-d9f0960a8bd0.webp

--- 2 · guid bdf0788a-82b0-451a-b877-590057361e2f ---
Card: Steward of the Sunken Court. Creature, faction Dark Legion (the
Mexica death court on its lake). Cost 3, attack 2, defence 2, uncommon.
Flavour: "The court drowned; its manners did not."
Palette: obsidian black, jade green, bone white, marigold light on
volcanic stone.
Scene: a grave steward in jade and feathered regality receives two
bowing skeleton courtiers on a flooded temple stair, marigold light on
black water.
Save as bdf0788a-82b0-451a-b877-590057361e2f.webp

--- 3 · guid 2e0b0400-ba35-4e73-b0b2-8a9e60cffd67 ---
Card: Rootmother of the Grove. Creature, faction Gaian (the Maya
forest cities). Cost 3, attack 2, defence 2, uncommon.
Flavour: "Every greenwalker is a seed she remembers planting."
Palette: limestone grey under jungle green, moss, mist, orchid light.
Scene: an ancient root-mother of stone and moss stands in a grove with
young green creatures gathered at her roots like seedlings at a
hearth, mist and one shaft of light.
Save as 2e0b0400-ba35-4e73-b0b2-8a9e60cffd67.webp

--- 4 · guid 627e2868-2c14-4372-8d2f-bdd31634f4a4 ---
Card: Captain of the Free Flag. Creature, faction House of Nobles
(the Brethren of the Coast — the pirates). Cost 3, attack 2, defence 2,
uncommon.
Flavour: "No flag but the crew it gathers."
Palette: weathered oak, salt-stained canvas, teal water, pearl sky.
Scene: a privateer captain at the quarterdeck rail of a brigantine
under a black flag, the whole crew gathered at the rails below, teal
sea at first light.
Save as 627e2868-2c14-4372-8d2f-bdd31634f4a4.webp

--- 5 · guid 77f7cddf-d211-4ac9-b047-0896cbb6a6e6 ---
Card: The Marshal's Major. Creature, faction Empire (the law of the
West). Cost 3, attack 2, defence 2, uncommon.
Flavour: "The law rides taller when it rides together."
Palette: dusty ivory, brass, a badge-star's silver, noon heat.
Scene: a frontier major on horseback in a dusty ivory coat with a
brass star, marshals mounted in ranks behind, an empty dirt street at
noon, heat shimmer.
Save as 77f7cddf-d211-4ac9-b047-0896cbb6a6e6.webp

--- 6 · guid a53a6119-f243-40e6-ab58-815e7f529b07 ---
Card: Shield-Bearers of the Plains. Creature, faction Red Banner (the
nations of the plains). Cost 3, attack 2, defence 3, uncommon.
Flavour: "Each shield borrows the band behind it."
Palette: buckskin, copper, turquoise, painted hide shields, prairie
dusk.
Scene: a line of warriors with great painted hide shields advancing
together across the prairie at dusk, each shield painted with a
different storm sign.
Save as a53a6119-f243-40e6-ab58-815e7f529b07.webp

--- 7 · guid bb53deba-1741-414b-b0e7-69d5e734d8c4 ---
Card: Bone-Drummers of the Lake. Creature, faction Dark Legion (the
Mexica death court on its lake). Cost 3, attack 2, defence 3, uncommon.
Flavour: "Every drumbeat is a name the court still answers to."
Palette: obsidian black, bone white, marigold light, black water.
Scene: drummers with tall bone-white drums playing on a lake causeway
at night, marigold light rising from the water with each beat.
Save as bb53deba-1741-414b-b0e7-69d5e734d8c4.webp
```

## Landing a row (when its image comes back)

`art/<guid>.webp` (800 × 600 WEBP, opaque — convert if it arrived as
PNG/JPEG), credits into `cards.json` if the batch names an artist,
then `npm run render` and commit — CI fails on a stale print. The
seven prints already exist without artwork; a landing re-renders them.
