# Cacao — the Americas, a Fantasy Fire Siege card set

The Americas before and after the sail: the nations of the plains, the
Mexica death court on its lake, the Maya cities asleep under the
jungle, the Brethren of the Coast, and the law of the West that came
behind them. Cacao is the bean they all counted — the money of the old
empires, the treasure the ships went down with.

## What's inside — wave one: the five Legendary Conquerors

Power Creep's heroes as single-colour versions of themselves — no
pact, one per faction, cost 5, all rare:

| Card | Faction · who they are here | Body | Rules text |
|---|---|---|---|
| Legendary Conqueror, Red | Red Banner · the nations' war leader | 4/1 | `Dual attack.` |
| Legendary Conqueror, Shadow | Dark Legion · the death court's last emperor | 4/3 | `Deadly.` · `Fallen: Put two 1/1 Skeleton tokens onto your board.` |
| Legendary Conqueror, Beast | Gaian · the jaguar of the forest cities | 3/4 | `Overrun, sanctuary.` |
| Legendary Conqueror, Blue | House of Nobles · the privateer | 3/4 | `Ranged.` · `Arrival: Put two 1/1 Corsair tokens onto your board.` |
| Legendary Conqueror, White | Empire · the law of the West | 3/4 | `Focussed strike.` · `Arrival: Put two 1/1 Soldier tokens onto your board.` |

The set's background: [`docs/set.md`](docs/set.md). The artwork briefs
(the image prompts per card): [`docs/manifest_wave1.md`](docs/manifest_wave1.md).

## What a set is

| Path | What it holds |
|---|---|
| `set.json` | The manifest: `code`, `name`, `blurb`, `scriptVersion`, licence |
| `cards.json` | Every card: guid, name, faction, type, cost, stats, rarity, rules text, flavour, artist + artwork credit |
| `art/<guid>.webp` | The artwork of each card (800 × 600, landscape) |
| `print/<code>/` | The rendered faces — generated, committed |
| `backdrops/` | The parchment behind cut-out artwork, one per faction |
| `docs/` | The set's background and the wave manifests (the art briefs) |
| `game.ts` | The card-pipeline definition: the face, the design gate, the brief |
| `.github/workflows/ci.yml` | Every push: the gate, a re-render, a Pages preview of the faces |

## Working on it

```bash
npm install
npm run check     # the whole set through the gate
npm run render    # prints every face into print/
npm run design -- --card "A New Card" --dry-run   # the model proposes
```

The card script, the gate and the canon live in the game repository:
`docs/feat/card-script.md`, `docs/feat/card-design.md`,
`docs/FACTIONS.md`. Cacao follows the set rules: nobody is named, the
factions keep their canon characters (only the dress changes), rares
stay scarce, and every artwork is credited (`artist` and
`artworkLicensor` in cards.json).

## Play it in the game

Add this repository to the game's `sets.json` and run `pnpm
vendor:sets` — the set appears in the setup wizard and the practice
room, its images served from its own folder. Its cards also drip onto
the release feed, one a day:
[`https://nomadcamp.org/rss?set=cacao`](https://nomadcamp.org/rss?set=cacao).

## Licence

Content (cards, artwork) is CC BY-SA 4.0; the tooling glue (`game.ts`
uses [card-pipeline](https://github.com/addiinnocent/card-pipeline) and
[ffs-rules](https://github.com/fantasy-fire-siege/ffs-rules)) is MIT.
