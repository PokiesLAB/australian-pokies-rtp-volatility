# Recipes

Load the file and list the titles with a published return, highest first:

```python
import pandas

games = pandas.read_csv("australian-pokies-rtp-volatility.csv")
rated = games.dropna(subset=["rtp_percent"]).sort_values("rtp_percent", ascending=False)
print(rated[["game", "provider", "rtp_percent"]].head(10))
```

Compare games that pay on lines with games that pay on ways:

```python
games["layout"] = games["ways"].notna().map({True: "ways", False: "lines"})
print(games.groupby("layout")["rtp_percent"].describe())
```

Count titles in each volatility band, keeping the unrated ones visible:

```python
print(games["volatility"].fillna("not stated").value_counts())
```
