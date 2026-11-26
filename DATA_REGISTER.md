# Data register

Every dataset used in this project, where it came from, and what the licence allows.

| Dataset | Source | Licence | Downloaded | Notes |
|---|---|---|---|---|
| IMF PortWatch daily chokepoint transits | [portwatch.imf.org](https://portwatch.imf.org) (ArcGIS REST API, no login) | Licence not yet confirmed: check PortWatch terms before publishing derived data | _date_ | 24 chokepoints, daily from 2019. Trade volumes are labelled preliminary. |
| IMF PortWatch daily port activity | [portwatch.imf.org](https://portwatch.imf.org); guide: [World Bank notebook](https://worldbank.github.io/alternative-data-for-crisis/notebooks/disruptions-business-trade/maritime-port-activity.html) | As above | _date_ | 1,648 ports, port calls by vessel type. |
| Context figures | [UNCTAD, Sep 2025](https://unctad.org/news/stormy-seas-global-shipping-unctad-warns-uncertainty-volatility-and-rising-costs) | Cited, not re-hosted | _date_ | Record ~6% ton-mile growth in 2024; emissions +5%. |

**Policy:** raw files stay in `data/raw/` and are never committed. Published outputs are code, aggregates and charts.
