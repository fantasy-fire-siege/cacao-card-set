# Cacao — wave one: the manifest (the five Conquerors)

Five cards (the first batch): one per faction, all rare creatures at
cost FOUR — the last common slot, and the exception with a reason (a
rare, a finisher; card-design.md rule 7). 3/3 bodies, one printed-only
keyword each (card-script.md 0.65's monsters), War Drum, Red the
raider's pair — competitively priced, strong, playable regardless of
the week. The set stands alone: no card asks for a second colour.

The whole brief for the image model is the ONE block below — written
for a fresh session that knows nothing about the set. Paste it whole;
every card entry carries its guid (the filename), its description text
and its own palette and scene.

## The brief — paste this once

```text
You generate card artwork for a print-and-play card game: the set
"Cacao — the New World" (Fantasy Fire Siege). Five cards follow.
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

--- 1 · guid 5697fccd-dabd-417f-8777-f0ba0dfd2863 ---
Card: War Drum, Tiponi. Creature — Conqueror, faction Red
Banner (the nations of the plains). Cost 3, attack 2, defence 3, rare.
Rules text: "Swarm, infiltrate." (gains +1 attack for each other
creature in the host; moats, palisades, passes and thorns do not stop
it).
Flavour: "She does not count her warriors. The drums do it for her."
Palette: buckskin, copper, turquoise, war paint, feathered banners,
prairie dust and dusk fires.
Scene: a plains war leader lands before a shield line at dusk —
feathered war bonnet, copper breastplate, one raised lance splitting a
storm sky, war drums and embers in the rain.
Save as 5697fccd-dabd-417f-8777-f0ba0dfd2863.webp

--- 2 · guid 149e8543-5e9b-48fe-91d9-30dd7924900b ---
Card: Falling Eagle, Shadow. Creature — Conqueror, faction Dark
Legion (the Mexica death court on its lake). Cost 4, attack 3, defence
3, rare.
Rules text: "Afterlife. Mourn." (the first time it dies each week, it
returns to the board at dawn; each time another of its owner's
creatures dies, it gains +1/+0 for good — the dead feed the dead).
Flavour: "They built their city on his lake. The lake still answers."
Palette: obsidian black, jade green, bone white, marigold light on
volcanic stone.
Scene: a fallen emperor in jade and quetzal feathers stands on the
flooded temple step of his sunken capital at night, marigold light on
obsidian, two skeleton courtiers rising from the black water beside
him.
Save as 149e8543-5e9b-48fe-91d9-30dd7924900b.webp

--- 3 · guid 47a3a512-a678-407c-bd38-804287f45dae ---
Card: Jade Collar, Beast. Creature — Conqueror, faction Gaian
(the Maya forest cities). Cost 4, attack 3, defence 3, rare.
Rules text: "Tide." (at each dawn it gains +1/+0 — the forest grows as
the week turns).
Flavour: "The stone cities sleep under the green. The green is not
asleep."
Palette: limestone grey under jungle green, mist, mossy causeways,
quetzal-feather green.
Scene: a giant jaguar wearing a jade collar walks a mossy stone
causeway out of the jungle toward a limestone pyramid gate, mist and
the smoke of one torch.
Save as 47a3a512-a678-407c-bd38-804287f45dae.webp

--- 4 · guid 82350690-c475-4d06-92b0-7fb93e82b385 ---
Card: No Flag, Red. Creature — Conqueror, faction House
of Nobles (the Brethren of the Coast — the pirates). Cost 3, attack 2,
defence 2, rare.
Rules text: "Plunder." (each dusk its hit lands, it gains +1/+0 for
good — richer with every raid).
Flavour: "No flag flies over his deck but his own, and every port has
paid for it."
Palette: weathered oak, salt-stained canvas, teal water, pearl sky,
cannon smoke.
Scene: a privateer on the quarterdeck of a brigantine under his
own black flag, two crew at the rail behind him, teal sea and cannon
smoke at first light.
Save as 82350690-c475-4d06-92b0-7fb93e82b385.webp

--- 5 · guid ab3fe4b8-0695-46fb-af4c-aa87f026ff8d ---
Card: Shooting Star, White. Creature — Conqueror, faction Empire
(the law of the West). Cost 4, attack 3, defence 3, rare.
Rules text: "Bodyguard." (while it stands, enemy spells can only
target creatures with bodyguard — the host walks behind the law).
Flavour: "Where her warrant is nailed, the town is already quiet."
Palette: dusty ivory, brass, a badge-star's silver, noon heat on a
dirt street.
Scene: a frontier marshal in a dusty ivory coat stands alone in an
empty dirt street at noon, a brass star on her coat, two deputies
waiting in the far doorways, heat shimmer.
Save as ab3fe4b8-0695-46fb-af4c-aa87f026ff8d.webp
```

## Landing a row (when its image comes back)

`art/<guid>.webp` (800 × 600 WEBP, opaque — convert if it arrived as
PNG/JPEG), an original copy to `originals/<guid>.png` when one exists,
credits into `cards.json` (`artist`, `artworkLicensor`), then
`npm run render -- --all` and commit — CI fails on a stale print.
