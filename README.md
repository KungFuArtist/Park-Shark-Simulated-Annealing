# Simulated Annealing for Game-Day Parking at UNC (PHYS 332, Group 10)

We use simulated annealing to assign drivers heading to a UNC men's basketball game at the Dean E. Smith Center to parking spots and routes in Chapel Hill and Carrboro. The cost function balances drive time (with traffic congestion), walking time, lot vacancy, price and revenue. A rolling-horizon planner re-runs the annealing every 5 minutes as the lots fill.

Authors: Jack Blankenbaker, Ishan Joshi, Joe Pascale, Meira Volk. Department of Physics and Astronomy, UNC-Chapel Hill.

## What is in this repository

```
332_final_project_combined.ipynb   the full model and all experiments
data/
  osm_data/                        OpenStreetMap road graphs (GraphML) for Chapel Hill / Carrboro
  tomtom_snapshots/chc_mbb/        saved TomTom traffic-flow snapshot (men's basketball game day)
paper/                             write-up (LaTeX) and figures
```

Adjust the folder names above if your layout differs. The notebook expects `data/osm_data/` and `data/tomtom_snapshots/` as siblings.

## Quick start

1. Clone the repository and open `332_final_project_combined.ipynb` in Google Colab or Jupyter.
2. Use Python 3.10 or newer (the notebook uses `match` statements).
3. Run the first cell to install the dependencies: `osmnx`, `geopandas`, `mercantile`, `mapbox-vector-tile`, `requests`, `networkx`, `numpy`, `pandas`, `matplotlib`, `shapely`.
4. Run the cells in order. No API key is needed with the default settings.

**Colab:** the notebook mounts Google Drive and reads data from `MyDrive/OSM_TomTom_Project/`. Copy the contents of `data/` there, or edit `PROJECT_FOLDER` in the first code cell.
**Local:** the notebook reads `data/osm_data/` relative to where you start Jupyter.

## TomTom API key (optional)

The notebook uses a saved TomTom snapshot by default (`SOURCE = 'saved'`, `SNAPSHOT = 'chc_mbb'`), so **no key is required** to reproduce the results.

To fetch live traffic data instead (`SOURCE = 'live'`), get a key from the [TomTom developer portal](https://developer.tomtom.com/) and provide it as:

- a Colab secret named `TOMTOM_API_KEY`, or
- an environment variable `TOMTOM_API_KEY` (for local runs).

Never commit the key. If a key was ever committed, rotate it, because git history keeps it.

## Data sources

- **Roads:** OpenStreetMap via `osmnx`.
- **Traffic:** TomTom Traffic Flow vector tiles (one saved snapshot, taken before a home game).
- **Parking spots:** the UNC Department of Transportation and Parking 2025 inventory, loaded from an ArcGIS web map when the notebook runs, so an internet connection is needed for that step.

## Notebook outline

1. **Setup and data loading:** imports, OSM graph, TomTom snapshot, matching TomTom speeds to OSM edges.
2. **Routing:** Dijkstra and Yen's K shortest paths (K = 10).
3. **Parking spots and lots:** visitor spots and the four game-day decks within 1.5 miles of the Smith Center (Cardinal, Jackson, Bell Tower, Boshamer); exclusion of hospital and staff lots; lots with fewer than 10 spots dropped.
4. **Lot occupancy model:** simulated "real cars" start at about 20% of capacity and fill to 60% of total capacity by 30 minutes; fill times grow with distance from the arena.
5. **Pricing and revenue:** UNC game-day price rules and a dynamic-price rule.
6. **Traffic model:** Greenshields model with TomTom background traffic and the congestion added by our own cars.
7. **Simulated annealing:** route moves and parking-spot moves with Metropolis acceptance.
8. **Experiments:** weight scenarios, live vs blind replanning, static vs dynamic pricing, and Yen's K vs annealing for a single driver.

## Model summary

Cost: `E = sum_i [ alpha*T_i + beta*D_i + gamma*V_i + delta*P_i - rho*R_i ] + s * (number of lot changes)`

All terms are expressed in seconds of driving: walking distance is divided by 1.4 m/s, and price is converted with delta (1 dollar is about 90 s). The annealer only compares ratios of weights. The switching penalty is s = 10 s. Weights are heuristic and were tuned by hand.

| Scenario | alpha | beta | gamma | delta | rho |
|---|---|---|---|---|---|
| Driving only | 1 | 0 | 0 | 0 | 0 |
| Slight walking priority | 1 | 0.01 | 0 | 0 | 0 |
| Balanced priority | 1 | 0.05 | 0 | 0 | 0 |
| Strong walking priority | 1 | 0.1 | 0 | 0 | 0 |
| Game day (static price) | 1 | 0.3 | 300 | 90 | 0 |
| Max revenue (dynamic price) | 1 | 0.3 | 0 | 15 | 150 |

## Limitations

- Lot occupancy is simulated with an assumed exponential fill rather than measured.
- Traffic comes from a single TomTom snapshot; it is not re-queried during the run.
- Walking distance is a straight line, not a walking path.
- Only 50 simulated cars; demand does not respond to price.
- The four game-day decks are assumed to be open to the public. Prices in the notebook are scenario assumptions and may differ from UNC's current game-day rates.
- Simulated annealing does not guarantee the global minimum, and results come from single runs.

## Reproducibility notes

- Random seeds are set in the game-day replanning runs; other cells use NumPy's global state, so results vary between runs.
- Full runs are slow on a laptop. Run time on our machines: [fill in].

## License

[Maybe used for other future Park Shark deployments, please ask permission before reusing]
