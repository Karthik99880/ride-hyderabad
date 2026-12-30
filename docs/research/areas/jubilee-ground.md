# Jubilee Hills: roads and ground

East of HITEC City: x 2230 to 3900, z -300 to 1900 in metres of the one map (`docs/AREAS.md`), from Road No 45 to Jubilee Hills Checkpost.
Sources: OpenStreetMap for every line (ODbL), Copernicus GLO-30 for the bare ground, and HITEC City's own bake along the border. No street pictures were used.
In code (`pipeline/jubilee/`): `facts.py` (names, widths, station), `seam.py` (what is taken over from HITEC City), `roads.py` (plan), `level.py` (heights), `local.py` (ground and paint on shared tiles).

## Bake
HITEC City's ground must be baked first: the seam reads its `level`, `polys` and `paint` from `data/build`. Then, with `HYD_AREA=jubilee`:

1. `pipeline/bake_ground.py`
2. `pipeline/jubilee/buildings.py`, `streets.py`, `maps.py`
3. `src/people/bake/places.mjs`, `tools/assets-audio/places.py`
4. `src/ground/bake/ring_fetch.py osm`, `overture`, `heights`, then `far_bake.py`: the box of the map has grown, and the game does not start the ground with the old `ring.bin`

Bake HITEC City's tables again as well: its `decks.json` still holds two stubs of the elevated corridor and the end of the metro east of the border. Then its plants (`pipeline/scatter_plants.py`): 58 of the old ones stand past the border on roads of Jubilee Hills, and `tests/veg-models.test.ts` fails until they are gone.

## Border with HITEC City
The line is x 2230.452, where its roads really end (2230 in `areas.json`). In the test bake of 30 December 2026 all 27 roads joined, moved by up to 0.02 m, without a step in height, and none of HITEC City's heights changed. The ground passes from its heights to ours over 52 m.

## Decks
| What | How known |
|---|---|
| Road No 45 Elevated Corridor, two halves of two lanes, 7 m | lines from OpenStreetMap, which calls it Durgam Cheruvu Bridge; name, width and heights go on from HITEC City's |
| Blue Line, 2.3 km from HITEC City's last metre at x 2333 | lines from OpenStreetMap; the middle between both tracks, smoothed by less than 1.5 m |

## Guesses
- The metro deck lies 15 m above the street, as between HITEC City's stations. With at most 3 % slope it comes out 11 to 26 m above the ground, highest near the eastern edge, where the hill falls away.
- The deck is 9 m wide.
- Widths and lanes that OpenStreetMap does not give follow the rules of `roads_graph.py`.

## Not built
The two metro stations, their stairs and the pillars' true places. `docs/research/landmarks/jubilee-checkpost.md` has what is known of the Checkpost.
