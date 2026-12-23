# What drives electricity price spikes in California?

*Work in progress — winter break 2026–27*

## Question
California's wholesale electricity price usually sits around $30–80/MWh, but in some hours it jumps to hundreds of dollars, and in others it goes negative. **What drives those spikes?**

I look at three angles:
1. **Heat and demand:** do hot days and evening peaks push prices up?
2. **Water and hydropower:** are spikes worse in drought years (2021–22) than in wet years (2023)?
3. **Cost vs. carbon:** if a data centre could shift its workload, which hours are both the *cheapest* and the *cleanest* to run in?

## Data
| Source | What | How |
|---|---|---|
| CAISO (via [`gridstatus`](https://github.com/gridstatus/gridstatus)) | Hourly day-ahead prices (SP15 hub), demand, fuel mix | Python library |
| [Open-Meteo](https://open-meteo.com/) | Hourly temperature for LA, Sacramento, etc. | Free API, no key |
| California water / hydro data | Reservoir levels, hydro generation | _(to add)_ |

## Progress
- [x] Day 1: download prices, first chart (`01_get_the_data.ipynb`)
- [ ] Add demand data
- [ ] Add weather data
- [ ] Explore: when and why do spikes happen?
- [ ] Add hydro / drought comparison
- [ ] Add hourly grid carbon intensity (from fuel mix)
- [ ] Simple model: can temperature and demand predict spikes?
- [ ] Write up findings

## What I've found so far
_(fill in as you go)_

## About me
Lin Wang, studying Environmental Economics & Policy + Data Science at UC Berkeley.
