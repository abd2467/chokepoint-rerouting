# Project map

## The question
When a key shipping passage loses capacity, how should traffic be rerouted to cut extra voyage time and emissions?

## How the pieces connect

```mermaid
flowchart LR
    A[PortWatch API<br/>transits + port calls] --> B[Event study<br/>Red Sea shock]
    A --> C[Simplified network<br/>ports + chokepoints]
    B --> D[Scenario set<br/>capacity cuts + probabilities]
    C --> E[Two-stage stochastic<br/>min-cost flow]
    D --> E
    E --> F[Port congestion<br/>queueing]
    F --> G[Dashboard + memo]
```

## Folder map

```
chokepoint-rerouting/
├── README.md              Decision and headline at the top (last day)
├── AGENTS.md, CLAUDE.md   Rules for the coding agent
├── DATA_REGISTER.md       Add download dates on day 1
├── AI_USE.md              Log AI use every day
├── requirements.txt       Pin versions on day 1
├── data/raw/              Downloaded source files (never committed)
├── data/processed/        Cleaned files and small result files
├── notebooks/
│   ├── 01_pull_portwatch.ipynb
│   ├── 02_event_study.ipynb
│   ├── 03_network_model.ipynb
│   ├── 04_scenarios.ipynb
├── src/                   Reusable scripts
├── app/                   Streamlit dashboard
├── reports/               Two-page decision memo, charts
└── notes/                 Learning log, SQL log, this map
```

## Plan (2 days in the master plan)

| Day | Question answered | Output |
|---|---|---|
| 1 | What did the Red Sea disruption actually do to traffic? | PortWatch pulled and checked; event study by vessel type; network built |
| 2 | What routing plan works best under uncertainty? | Stochastic flow model, port queueing, comparison vs reroute-all, dashboard, memo |

## The working loop for every step
Concept (Claude explains) → Spec (I write the agent prompt, Claude reviews) → Generate (agent codes on a branch) → Verify (I check numbers) → Review (pull request; CodeRabbit comments; I decide which to act on) → Explain back → Document → Merge.
