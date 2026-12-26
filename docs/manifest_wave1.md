# Cacao — wave one: the manifest (the five Legendary Conquerors)

Five cards (the first batch): one per faction, all rare creatures at
cost 5, no pact (the Power Creep conquerors' pact was the price that
let them sit ABOVE the 5-drop band — these sit IN it: 4/1, 4/3, 3/4,
3/4, 3/4). The set stands alone: no card asks for a second colour.

## Style (every prompt starts from this)

> Painterly fantasy card art in the style of classical historical
> illustration — oil-painting brushwork, muted earth tones, one strong
> warm light source, cinematic composition, quiet and epic. No text,
> no letters, no numbers, no border, no frame, no signature. Landscape
> 800 × 600.

Faction palettes: **Red Banner** buckskin, copper, turquoise, war
paint, feathered banners, prairie dust and dusk fires; **Dark Legion**
obsidian black, jade green, bone white, marigold light on volcanic
stone; **Gaian** limestone grey under jungle green, mist, mossy
causeways, quetzal-feather green; **House of Nobles** weathered oak,
salt-stained canvas, teal water, pearl sky, cannon smoke; **Empire**
dusty ivory, brass, a badge-star's silver, noon heat on a dirt street.

## The batch

| # | File (`art/…`) | Card | Prompt (prepend the style block) |
|---|---|---|---|
| 1 | `5697fccd-dabd-417f-8777-f0ba0dfd2863.webp` | Legendary Conqueror, Red (Red Banner) | Red Banner: a plains war leader lands before a shield line at dusk — feathered war bonnet, copper breastplate, one raised lance splitting a storm sky, war drums and embers in the rain. |
| 2 | `149e8543-5e9b-48fe-91d9-30dd7924900b.webp` | Legendary Conqueror, Shadow (Dark Legion) | Dark Legion: a fallen emperor in jade and quetzal feathers stands on the flooded temple step of his sunken capital at night, marigold light on obsidian, two skeleton courtiers rising from the black water beside him. |
| 3 | `47a3a512-a678-407c-bd38-804287f45dae.webp` | Legendary Conqueror, Beast (Gaian) | Gaian: a giant jaguar wearing a jade collar walks a mossy stone causeway out of the jungle toward a limestone pyramid gate, mist and the smoke of one torch. |
| 4 | `82350690-c475-4d06-92b0-7fb93e82b385.webp` | Legendary Conqueror, Blue (House of Nobles) | House of Nobles: a woman privateer on the quarterdeck of a brigantine under her own black flag, two crew at the rail behind her, teal sea and cannon smoke at first light. |
| 5 | `ab3fe4b8-0695-46fb-af4c-aa87f026ff8d.webp` | Legendary Conqueror, White (Empire) | Empire: a frontier marshal in a dusty ivory coat stands alone in an empty dirt street at noon, a brass star on her coat, two deputies waiting in the far doorways, heat shimmer. |

When a row's artwork lands: `art/<guid>.webp` (800 × 600 WEBP,
opaque), an original PNG copy beside it if one exists, credits into
`cards.json` (`artist`, `artworkLicensor`), then `npm run render` and
commit — CI fails on a stale print.
