# Cacao — wave three: the manifest (every faction a tribe)

Twenty-two cards in two batches of artwork (batch two: the original
main-deck cards, batch three: "every faction a tribe"), landed one
image per guid below as `art/<guid>.webp` (800 × 600, opaque). The
tribes fill out, the homeland suite arrives (nine cities of the set's
own), and the set takes its FIRST PACTS — the two cross-faction
encounters. Two rares: none — one rare, the White Buffalo (the wave's
one-of-a-kind; Marigold Ferry and The Cacao Count stay wave two's).

Two concepts were REBUILT for the low-tech world before their art was
made: The Marshals' Ride (was a river steamer — steam removed) and
Riders of the Long Circuit (was a telegraph brotherhood — the wire
removed).

## Batch two

| guid | Card | Faction · type | Cost · body | Rarity | Rules text |
|---|---|---|---|---|---|
| `f5d2e85c-5031-4dd5-9188-6eb4070cf5a3` | Thunderbird of the Open Sky | Red Banner · Creature — Raider Spirit | 3 · 2/2 | uncommon | `Flying.` · `Arrival: Deal 1 damage to the enemy castle.` |
| `e57046d5-73d6-470e-81d1-a9c1b102ea62` | White Buffalo of the Winter Grass | Red Banner · Creature — Raider Beast | 5 · 3/4 | rare | `Sanctuary.` |
| `a91bb7dc-81c1-4b33-93b8-b54685a00459` | Mirror-Priestess of Tezcatl | Dark Legion · Creature — Ancestor | 3 · 1/3 | uncommon | `Standoff.` · `Use: Shield target creature.` |
| `908732e8-ffee-415c-ab42-997654fb84df` | Marigold Petal Wraith | Dark Legion · Creature — Ancestor Spirit | 2 · 1/2 | common | `Flying.` · `Fallen: Your Ancestors get +1/+0 today.` |
| `9afd46e6-33e1-465c-8bb0-8a3b1ff07b69` | Elder of the Ceiba Grove | Gaian · Creature — Greenwalker Spirit | 4 · 2/3 | uncommon | `Use: Your Greenwalkers get +1/+1 today.` |
| `0618f291-386b-4c37-8da4-f192ed609cf2` | Cenote of Echoes | Gaian · City | wall 7 | common | `Each dusk your castle gains 1 defence.` |
| `8020066c-7780-464e-9f65-1c906ec14ef8` | Brine-Wolf of the Shallows | House of Nobles · Creature — Privateer Beast | 2 · 2/1 | common | `Charge.` |
| `61b24abb-e809-4843-97a4-7ce1653174e9` | Market of a Hundred Flags | House of Nobles · City | wall 7 | common | `Your city gives 1 more mana each day.` |
| `e6e5930a-052a-4519-a6c1-cb5fa5a0dc5d` | The Marshals' Ride | Empire · Spell | 2 | common | `Your Marshals get +2/+0 today.` |
| `6a4aaa97-b478-48ab-985b-b504bd1bab77` | The Circuit Judge | Empire · Creature — Marshal | 4 · 2/3 | uncommon | `Standoff.` · `Use: Put a +1/+1 counter on target creature.` |

## Batch three

| guid | Card | Faction · type | Cost · body | Rarity | Rules text |
|---|---|---|---|---|---|
| `769b106d-1f98-46c5-9dac-4092c741d3cc` | Council of the Talking Grass | Red Banner · City | wall 7 | uncommon | `At most 3 creatures hit your castle each day.` |
| `70c04e78-00b3-4580-a01d-b4b18776c80e` | Spear-Brothers of the Plains | Red Banner · Creature — Raider | 3 · 2/3 | uncommon | `Swarm.` |
| `40a10da9-dc12-4d77-bef8-5c2b3fe1d05c` | Eagle and Jaguar Knights of the Lake Court | Dark Legion · Creature — Ancestor | 4 · 3/3 | uncommon | `Dual attack.` |
| `5725ddac-2289-4f13-9bc3-31c62a0f09a2` | Chinampa Gardens of the Lake City | Dark Legion · City | wall 6 | common | `Your city gives 1 more mana each day.` |
| `17cab1fe-3ae5-4e56-8fe5-e04baeb683a2` | Hummingbird Shaman | Gaian · Creature — Greenwalker | 1 · 1/1 | common | `Flying.` |
| `7f578159-6e84-4392-bc73-0d67794d5077` | Ballcourt of the Twins | Gaian · City | wall 7 | uncommon | `Only creatures at dusk damage your castle.` |
| `bfb3442f-3a0d-4a0b-ac9b-c430fef11e5e` | Council of the Free Flag | House of Nobles · City | wall 8 | uncommon | `Creatures with attack 2 or less deal no damage to your castle.` |
| `732bcb1a-d182-413c-8d60-9c28e91ce7c4` | Salt-Tattooed Coast-Brother | House of Nobles · Creature — Privateer | 3 · 2/2 | common | `Arrival: Put a 1/1 Privateer token onto your board.` |
| `bdbb6507-3e2f-44e8-934b-c1e58dbe7ef3` | The Wagon Circle at Dusk | Empire · City | wall 10 | common | — (the wall is its strength) |
| `ba4847ad-3e6f-4f99-94e5-9263cd02085b` | Riders of the Long Circuit | Empire · Creature — Marshal | 3 · 2/2 | common | `Charge.` · `Arrival: Your Marshals get +1/+0 today.` |
| `dbbc361e-14fe-4f42-906a-2cdff3f9cacc` | First Trade on the Sandbar | House of Nobles · Creature — Privateer | 3 · 2/2 | uncommon | `Pact: Empire.` · `Arrival: Gain 2 mana of the battlefield's faction today.` |
| `9ea270d6-0d84-4914-9796-e4365bca7cd9` | Cacao for the Book | Empire · Creature — Marshal | 3 · 2/2 | rare | `Pact: Red Banner.` · `Arrival: Draw one random card from your faction's pool.` |

## Landing

All twenty-two landed: `art/<guid>.webp`, the entries in `cards.json`,
and `npm run render` for the faces — the gate checked all thirty-seven
cards of the set, thirty-seven ok. The batch manifests name no artist,
so the `artist` / `artworkLicensor` credits stay empty for now.

## What the wave is for

The tribal engine at full strength: every tribe now has bodies, a
homeland city (the Red Banner's first), a pump of its own (the
Stallion, the Petal Wraith, the Elder, the Marshals' Ride, the
Circuit Riders), and — for the Brethren and the law — a bridge to the
other colour in the pacts. Still to come: the tribal cost cut and the
peace that leaves a tribe out.
