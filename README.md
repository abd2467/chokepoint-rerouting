# Shipping chokepoint disruption and rerouting

> **Decision:** _to be filled in when the analysis is done._ Under a 50% capacity cut, this routing plan adds X fewer voyage-days and Y fewer tonnes of CO2 than rerouting everything, with Z port facing the worst congestion.

**Status:** set up 2026-11-27; analysis not started.

**The question:** When a key shipping passage loses capacity, how should traffic be rerouted to cut extra voyage time and emissions?

## The problem
When a key shipping passage closes, ships detour, voyages get longer and emissions rise. Rerouting around the Red Sea pushed distance-weighted shipping volume up a record of nearly 6% in 2024, while shipping emissions rose 5% (UNCTAD, 2025). IMF PortWatch is one of the most valuable and least-used open logistics datasets, and its own disruption simulator works at an aggregate level. This project measures a real disruption, then builds an operational rerouting model on a simplified port and chokepoint network.

## Approach
1. Pull daily chokepoint transits and port calls from IMF PortWatch (2019 to now).
2. Event study of the Red Sea disruption: how far transits fell, by vessel type, and how fast traffic moved to the Cape of Good Hope.
3. Build a simplified network of major ports and chokepoints.
4. Solve a two-stage stochastic min-cost flow: route now, adjust once the disruption's severity is known.
5. Model congestion at the ports that receive diverted ships as a queue.
6. Compare against a simple baseline: reroute everything around the Cape.

## Repo layout
| Folder | Contents |
|---|---|
| `data/` | Raw data (not committed) and processed files |
| `notebooks/` | Numbered analysis notebooks |
| `src/` | Reusable scripts |
| `app/` | Streamlit dashboard |
| `reports/` | Decision memo and charts |
| `notes/` | Learning log, SQL log, setup guide, project map |

## Data
See [DATA_REGISTER.md](DATA_REGISTER.md). Raw data is not re-hosted here.

## How AI was used
See [AI_USE.md](AI_USE.md).

## Reproduce
```bash
git clone https://github.com/abd2467/chokepoint-rerouting.git
cd chokepoint-rerouting
python3 -m venv .venv
# Mac/Linux: source .venv/bin/activate    Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
