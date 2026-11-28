# What Wins Game of the Year at The Game Awards?

Every December the internet confidently predicts Game of the Year, and a lot of it is wrong. So I put together every GOTY nominee from The Game Awards since the show started (2014-2025: 68 games, 12 winners), labelled each one, and looked for patterns. Then I used those patterns to take a shot at the **2026** winner before the ceremony on **10 December 2026**.

Fair warning: 12 winners is a tiny sample. Treat this as "interesting patterns", not a crystal ball.

## Findings

### 1. Spring releases win, holiday releases mostly don't

![Release month](images/release_month.png)

17 nominees came out in October-December. Only **one** of them won, Dragon Age: Inquisition back in 2014. Meanwhile **9 of the 12 winners** came out between January and June, compared with 45% of the games that lost.

My theory is that spring games have months to build word of mouth, get finished by the jury, and top every "best of the year so far" list. With only 12 winners the Fisher test p-value is about 0.11, so it's suggestive rather than proven.

### 2. Indies have taken over a chunk of the shortlist

![Nominee mix](images/nominee_mix_by_year.png)

Independent / AA games went from **12% of nominees (2014-19) to 28% (2020-25)**, and 2 of the last 3 winners (Baldur's Gate 3, Clair Obscur: Expedition 33) were independently published.

### 3. Sony wins, Nintendo gets nominated

Sony: 14 nominations, 3 wins (God of War, The Last of Us Part II, Astro Bot). Nintendo: 11 nominations, 1 win (Breath of the Wild, 2017).

### 4. Remakes never win

Remakes, expansions and spin-offs are a combined 0 for 8. RE2, both Final Fantasy VII remakes, RE4, Shadow of the Erdtree, Hearthstone, Shadow of Mordor and Super Mario Maker all lost.

## Can a model pick the winner?

I trained a small logistic regression on simple features: first-half or Q4 release, new IP, remake/expansion, publisher type, and whether it's an RPG. I tested it **leave-one-year-out**, so the model never sees the year it's predicting.

- It picked the right winner in **4 of 12 years**. Random guessing would get about 2.
- The real winner's average rank was 2.7 out of ~6. Random would be ~3.3.
- That isn't statistically convincing (binomial p ≈ 0.15). Metadata alone only gets you so far, because the model has no idea whether a game is actually *good*.

## 2026 prediction

![2026 prediction](images/prediction_2026.png)

| Nominee | Released | Model share |
|---|---|---|
| 007 First Light | May | 29% |
| Resident Evil Requiem | Feb | 26% |
| Control Resonant | Sep | 14% |
| Phantom Blade Zero | Oct | 13% |
| Grand Theft Auto VI | Nov | 11% |
| The Legend of Zelda: Ocarina of Time (remake) | Nov | 7% |

History likes the early-year, non-remake games. It's sceptical of GTA VI, which came out on 19 November, the day before the eligibility cutoff, so the jury had about three weeks with it.

My gut says GTA VI breaks the pattern, because it's GTA. That tension is the whole point of the exercise. Check back after 10 December.

## Data

| File | What's in it |
|---|---|
| `data/goty_nominees.csv` | 68 nominees 2014-2025: year, game, developer, publisher, winner flag, release month + my labels |
| `data/goty_2026_nominees.csv` | the six 2026 nominees, same columns |
| `data/prediction_2026.csv` | model output |

**Sources:** nominee and winner lists come from the [Wikipedia "The Game Award for Game of the Year" page](https://en.wikipedia.org/wiki/The_Game_Award_for_Game_of_the_Year). The 2026 nominees and ceremony date come from coverage of the November 2026 nominations announcement ([Push Square](https://www.pushsquare.com/news/2026/11/the-game-awards-2026-nominees-revealed-gta-6-up-for-8-awards), [PC Guide](https://www.pcguide.com/news/the-game-awards-2026-nominees-for-every-category-including-game-of-the-year/), [KeenGamer](https://www.keengamer.com/articles/news/the-game-awards-2026-all-game-of-the-year-nominees-revealed/)). 2026 release dates are from publisher announcements and news coverage ([007 First Light delay](https://www.gematsu.com/2025/12/007-first-light-delayed-to-may-27-2026), [RE Requiem](https://www.businesswire.com/news/home/20250609946595/en/Capcoms-Resident-Evil-Requiem-the-Latest-Title-in-the-Series-Set-to-Release-on-February-27-2026), [Ocarina of Time](https://maketecheasier.com/zelda-ocarina-of-time-switch-2-remake/)).

**My labels** (release month, franchise status, platform at launch, publisher type, genre, studio region) were added by hand, and a few are judgment calls. For example, PUBG uses its early-access month, Persona 5 uses its Western release, and "independent" means the publisher isn't a platform holder or one of the big traditional publishers. If you think one is wrong, open an issue.

## Repo layout

```
├── data/                      # CSVs above
├── notebooks/goty_analysis.ipynb
├── images/
└── src/plot_style.py
```

## Running it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/goty_analysis.ipynb
```

## Next steps

- Add Metacritic / OpenCritic scores. This is almost certainly the biggest missing feature.
- Add other awards that happen before TGA (Golden Joysticks) as a "consensus" signal.
- Expand to other GOTY awards (DICE, GDCA, BAFTA) for more than 12 data points.
- Update with the 2026 result after 10 December.
