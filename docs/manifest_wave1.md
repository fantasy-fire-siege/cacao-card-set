# Cacao — wave one: the manifest (the five Legendary Conquerors)

Five cards (the first batch): one per faction, all rare creatures at
cost 5, no pact (the Power Creep conquerors' pact was the price that
let them sit ABOVE the 5-drop band — these sit IN it: 4/1, 4/3, 3/4,
3/4, 3/4). The set stands alone: no card asks for a second colour.

This manifest is written to be used in a FRESH session that knows
nothing about the set: the initial prompt sets the rules, and every
card prompt below is self-contained — it begins with the card's guid,
names the file to save, and carries its own style and palette.

## The initial prompt (paste this first)

```text
You generate card artwork for a print-and-play card game. You will
receive five prompts, one at a time. For each prompt:

- Generate exactly ONE image.
- The prompt begins with an id (a guid). That id is the filename:
  save the image as <id>.webp — PNG or JPEG is also fine, it is
  converted on landing. Nothing else goes in the name.
- Landscape 800 × 600, opaque (no transparency).
- Follow the prompt's style and palette exactly; the scene is the
  whole picture — no card frame, no text anywhere in the image.
```

## The five prompts

### 1 · Legendary Conqueror, Red — Red Banner · 5 mana · 4/1 · rare

```text
5697fccd-dabd-417f-8777-f0ba0dfd2863 — Painterly fantasy card art in the style of classical historical illustration: oil-painting brushwork, muted earth tones, one strong warm light source, cinematic composition, quiet and epic. No text, no letters, no numbers, no border, no frame, no signature. Landscape 800 × 600. Faction: Red Banner — buckskin, copper, turquoise, war paint, feathered banners, prairie dust and dusk fires. Scene: a plains war leader lands before a shield line at dusk — feathered war bonnet, copper breastplate, one raised lance splitting a storm sky, war drums and embers in the rain. Save as 5697fccd-dabd-417f-8777-f0ba0dfd2863.webp.
```

### 2 · Legendary Conqueror, Shadow — Dark Legion · 5 mana · 4/3 · rare

```text
149e8543-5e9b-48fe-91d9-30dd7924900b — Painterly fantasy card art in the style of classical historical illustration: oil-painting brushwork, muted earth tones, one strong warm light source, cinematic composition, quiet and epic. No text, no letters, no numbers, no border, no frame, no signature. Landscape 800 × 600. Faction: Dark Legion — obsidian black, jade green, bone white, marigold light on volcanic stone. Scene: a fallen emperor in jade and quetzal feathers stands on the flooded temple step of his sunken capital at night, marigold light on obsidian, two skeleton courtiers rising from the black water beside him. Save as 149e8543-5e9b-48fe-91d9-30dd7924900b.webp.
```

### 3 · Legendary Conqueror, Beast — Gaian · 5 mana · 3/4 · rare

```text
47a3a512-a678-407c-bd38-804287f45dae — Painterly fantasy card art in the style of classical historical illustration: oil-painting brushwork, muted earth tones, one strong warm light source, cinematic composition, quiet and epic. No text, no letters, no numbers, no border, no frame, no signature. Landscape 800 × 600. Faction: Gaian — limestone grey under jungle green, mist, mossy causeways, quetzal-feather green. Scene: a giant jaguar wearing a jade collar walks a mossy stone causeway out of the jungle toward a limestone pyramid gate, mist and the smoke of one torch. Save as 47a3a512-a678-407c-bd38-804287f45dae.webp.
```

### 4 · Legendary Conqueror, Blue — House of Nobles · 5 mana · 3/4 · rare

```text
82350690-c475-4d06-92b0-7fb93e82b385 — Painterly fantasy card art in the style of classical historical illustration: oil-painting brushwork, muted earth tones, one strong warm light source, cinematic composition, quiet and epic. No text, no letters, no numbers, no border, no frame, no signature. Landscape 800 × 600. Faction: House of Nobles — weathered oak, salt-stained canvas, teal water, pearl sky, cannon smoke. Scene: a woman privateer on the quarterdeck of a brigantine under her own black flag, two crew at the rail behind her, teal sea and cannon smoke at first light. Save as 82350690-c475-4d06-92b0-7fb93e82b385.webp.
```

### 5 · Legendary Conqueror, White — Empire · 5 mana · 3/4 · rare

```text
ab3fe4b8-0695-46fb-af4c-aa87f026ff8d — Painterly fantasy card art in the style of classical historical illustration: oil-painting brushwork, muted earth tones, one strong warm light source, cinematic composition, quiet and epic. No text, no letters, no numbers, no border, no frame, no signature. Landscape 800 × 600. Faction: Empire — dusty ivory, brass, a badge-star's silver, noon heat on a dirt street. Scene: a frontier marshal in a dusty ivory coat stands alone in an empty dirt street at noon, a brass star on her coat, two deputies waiting in the far doorways, heat shimmer. Save as ab3fe4b8-0695-46fb-af4c-aa87f026ff8d.webp.
```

## Landing a row (when its image comes back)

`art/<guid>.webp` (800 × 600 WEBP, opaque — convert if it arrived as
PNG/JPEG), an original copy to `originals/<guid>.png` when one exists,
credits into `cards.json` (`artist`, `artworkLicensor`), then
`npm run render` and commit — CI fails on a stale print.
