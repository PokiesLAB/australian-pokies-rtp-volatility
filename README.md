# Australian pokies: RTP and volatility

108 pokies with a big following in Australia, in one CSV: who made each game, the return to player its studio publishes, how swingy it is and how the reels are laid out.

## Quick numbers

- 95 of the 108 games carry one RTP figure. The range is 88.12% to 97.35% and the average is 95.65%.
- Aristocrat is behind 34 titles, followed by IGT with 13, Pragmatic Play with 12 and Light & Wonder with 8. Eighteen smaller studios share the rest.
- Medium (40 games) and High (35) are the most common volatility bands. Ten games come without a band.

## Load it

```python
import pandas as pd

df = pd.read_csv("australian-pokies-rtp-volatility.csv")
df.groupby("provider")["rtp_percent"].agg(["count", "mean"]).sort_values("mean")
```

## Columns

`game`, `provider`, `rtp_percent` (a number, or blank), `rtp_note` (why a figure is blank or given as a range), `volatility`, `reels`, `paylines`, `ways`, `ways_note`, `demo_page` (where the game opens in free demo mode).

## Good to know

A blank RTP is deliberate. Venue machines such as Dragon Link have no single figure, because each club or pub picks a setting inside the band its state permits. Some online titles also ship with several settings, so the copy you meet elsewhere may pay back slightly less than the number in this file.

## Licence

CC BY 4.0. When you reuse the file, credit [PokiesLAB](https://pokieslab.gg/).
