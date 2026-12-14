# BTS ARIRANG Surprise Song Forecast 🔮💜

**Live site: [bts-arirang-surprise.vercel.app](https://bts-arirang-surprise.vercel.app/)**

A fan-made machine learning project that predicts which **surprise songs** BTS might play at the
ARIRANG World Tour shows in **Singapore** (17, 19, 20, 22 Dec 2026) and **Jakarta** (26, 27, 29 Dec 2026).

BTS play 2 surprise songs every night, and they change every show. I've been an ARMY since 2016, so I
wanted to see if you can actually predict them.

---

## Quick answer (current forecast)

| # | Singapore (4 shows) | Chance | Jakarta (3 shows) | Chance |
|---|---|---|---|---|
| 1 | HOME | 12.3% | Silver Spoon (Baepsae) | 10.5% |
| 2 | War Of Hormone 🆕 | 12.3% | HOME | 9.3% |
| 3 | Blood Sweat & Tears | 12.2% | Save Me | 8.8% |
| 4 | Telepathy | 12.0% | War Of Hormone 🆕 | 8.6% |
| 5 | Mikrokosmos | 11.9% | Mikrokosmos | 8.6% |

🆕 = not played yet on this tour.
Chance of at least one never-played song: **72%** in Singapore, **61%** in Jakarta.

**How to read it:** about 86 songs are in the running and there are only 2 slots per show, so an average
song has roughly a 9% chance in Singapore and 7% in Jakarta. The favourites are only a few points above
that. Read the list as "most likely", not "will happen".

---

## How it works (plain English)

1. **Data.** Every surprise song from the first 70 shows of the tour (Seoul → Kuala Lumpur):
   144 picks, 74 different songs, plus a fan poll and the list of songs not played yet.
2. **A lucky draw.** Each show is treated like a draw where every song holds "tickets".
   The first song is drawn from all songs, the second from the rest (a *Plackett–Luce* model).
3. **What changes a song's tickets:**
   - **Base appeal:** songs they keep coming back to score higher (learned from the data)
   - **Cooldown:** a song they just played is less likely to come back soon (*recency decay*)
   - **Soft cap:** songs played many times get gently pushed down
   - **Fan votes:** songs more fans voted for get a small boost
   - **Debuts:** about 4 in 10 surprise songs are tour debuts, so unplayed songs share one "debut" score
   - **Recent shows count more** (*dynamic weighting*)
4. **12 new songs.** Never-played songs were scored on fan votes, full-group vs sub-unit, fit for the
   venue, how much their album has been used, and recent album momentum (*MCDA weighted scoring*).
   The top 12 join the draw.
5. **Bayesian + Monte Carlo.** The model keeps a range of believable values instead of one fixed number,
   then plays out all 7 upcoming shows **6,000 times**, in order. The percentages are how often each song
   came up.
6. **Backtest.** 7 model versions were tuned on shows #22–42 and tested on shows #43–70, which they never
   saw during tuning. The full model with fan votes won.

---

## Results

| Model | Top-10 hit rate (test shows) |
|---|---|
| Random guess | 5% |
| Most played so far | 5% |
| Plackett–Luce (basic) | 2% |
| + cooldown | 8% |
| + cooldown + soft cap | 10% |
| Full (dynamic weighted) | 9% |
| **Full + fan votes** ⭐ | **15%** |

**A mistake I caught:** an early version scored about 33%, but it was cheating. The list of unplayed
songs was built with knowledge of the future, so the model already knew which songs would stay
unplayed (*data leakage*). After fixing it (treating every song the same until its first play), the
honest number is 15%.

**Honest limits:**
- The test window is small (28 shows), so these numbers can move a lot.
- On average log-likelihood, every model is still close to a random guess. The model is better at
  *ranking* the likely songs near the top than at being confident about any one song.
- The fan poll was taken after many of the shows, so it may partly reflect songs fans already saw.
- Surprise songs are meant to be a surprise. This is for fun, not a leaked setlist.

---

## Tech stack

- **Model:** Python (NumPy, SciPy, pandas), written from scratch
  - Bayesian Plackett–Luce with recency decay and soft-cap regularization
  - MAP estimate with Newton's method + Laplace approximation for the posterior
  - Monte Carlo simulation (Gumbel-top-k sampling)
  - Rolling-origin backtest and model comparison
- **Site:** plain HTML, CSS and JavaScript (no framework), charts drawn by hand
- **Hosting:** Vercel

This repo holds the static website (`index.html` + `results.json`). The Python model runs locally
and writes `results.json`, which the page reads.

---

*Fan-made, just for fun. Not affiliated with BTS, BIGHIT MUSIC or HYBE.*
