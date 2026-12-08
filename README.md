# Are Hits Dying Faster?

**How has the lifespan of a hit song changed from 2000 to 2026, and does a TikTok-style burst of attention mean a song lasts longer or burns out faster?**

🚧 *Work in progress.*

## Early finding
The median Billboard Hot 100 song charted for **19 weeks** in 2000. Since 2020 it's **2 weeks**. Today most songs debut at their peak and fall from there. The drop started well before TikTok, though (it's already visible around 2008–2010), so the next step is separating the effect of TikTok from streaming, digital sales, and Billboard rule changes.

## Data
- **Billboard Hot 100**, weekly, 1958–present: [utdata/rwd-billboard-data](https://github.com/utdata/rwd-billboard-data)
- **Wikipedia pageviews**, daily views per song page since 2015, via the [Wikimedia REST API](https://wikimedia.org/api/rest_v1/)

## Tools
Python, **DuckDB (SQL)**, pandas, Matplotlib, scikit-learn (planned)

## Run it
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
Then open `notebooks/hits_analysis.ipynb` and pick the `.venv` interpreter as the kernel. The chart data (~20 MB) downloads on the first run.

## Roadmap
- [x] Load 68 years of Hot 100 data into DuckDB
- [x] Lifespan and time-to-peak trends by debut year
- [ ] Measure each song's attention shape (viral spike vs. slow burn) with Wikipedia pageviews
- [ ] Compare lifespans of spiky vs. slow-burn songs
- [ ] Predict total weeks on chart from a song's first 4 weeks
- [ ] Write up findings
