# Catchment Weave

Design a connected railway from the population cells and peak coordinates in
the [Beat the Slime Mould kit](https://github.com/LordSecretive/beat-the-slime-mould).
No station data, city identifiers, precomputed routes, or external services
are required.

```sh
python entry.py city.json network.json
```

Use Python 3.12 with NumPy 2.2.6, SciPy 1.15.3, NetworkX 3.4.2 and Numba
0.61.2. For the full practice comparison, install the kit requirements and
Numba, then run `python score.py --run /path/to/catchment-weave/entry.py`
from the kit directory.

The official scorer measured **47.9** on the five practice cities, with all
three service checks passing in each. The six additional real-city proxy
tests scored **47.4**, also with all checks passing. Neither set is the
undisclosed final.

## How it works

1. Infer a target service level from the distribution of demand. Density,
   distance to the population centre, concentration in peak cells, and the
   number of peripheral hubs all influence the estimate.
2. Search alternative graphs, starting with both a minimum spanning tree and
   a triangulation. Price changes in route length, bridge exposure, terminal
   detour and covered demand. Some searches credit nearby arms that could
   later share track through a junction.
3. Split forks, reroute bends and grow feeders. A spatial index lets one
   move change only the affected population counts. A route's shortest-path
   traffic determines how costly it is to lengthen it.
4. Tighten the graph through one-kilometre service discs. The fixed-contact
   solver preserves a set of customers; the quota variant can exchange
   contacts by their cost per person. Additional optional Y junctions let
   whole groups of lines move together under a variable bridge penalty.
5. Compare actual routed networks with the kit's sampling interval. Keep
   the best incumbent, writing improvements to `network.json`. Seeds and
   iteration counts are fixed, not driven by elapsed time.

This combines our earlier triangulation, Switchyard and Tension Lines
experiments. Only the population and peaks are visible at run time, so the
detour and bridge tests are estimates over possible counted stops. An
incumbent with exceptional coverage or unusually few vulnerable links can
beat those estimates. Local results do not establish a final-city score.
