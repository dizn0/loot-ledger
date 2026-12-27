# loot ledger

loot split calculator for YunaMS expedition bosses. enter what dropped and how many people are in the run, and it splits the loot by share value so everyone gets a fair cut.

## live on yuna.ms

**→ [yuna.ms/loot-ledger](https://yuna.ms/loot-ledger)**

YunaMS adapted this tool and hosts it on their official site, credited on the page: "Adapted from the Loot Ledger tool by @dizno."

the original version from this repo is still up at [dizn0.github.io/loot-ledger](https://dizn0.github.io/loot-ledger/). everything below is about that one.

## bosses

- pink bean
- empress cygnus
- magnus (coming soon)
- lotus (coming soon)

## how it works

- every item is worth a set number of shares (the diamond badge). the tool adds up all the shares and divides them evenly among the players still in the roll.
- top-tier single-roll items (explorer's/cygnus' blessing, perfect pendant, timeless moonlight, maple warrior 30) are rolled on their own first, and those winners sit out the rest.
- pink bean shares are counted in rock of time (1 point = 1 RoT). empress is valued off scrolls and diamonds.
- hover the (i) next to any item for what it is and how its share value was set.
- the share button builds a results card you can drop straight into discord.

loot distribution is ultimately the host's call. the tiers are a guide, and the in-app explainer covers the common alternatives (single roll for everything, flat split, etc.).

## prices

item values are 7-day market averages from [yuna.ms/market](https://yuna.ms/market), refreshed hourly by a github action.

- `prices.json` - latest values. seeded with estimates so the page shows prices right away, even before the first run.
- `scripts/fetch_prices.py` - reads each item's market page and pulls its average price.
- `.github/workflows/update-prices.yml` - runs the scraper hourly and commits any changes back.

to add or fix a priced item, open its page on yuna.ms/market, copy the number from the url (`yuna.ms/market/<id>`), and add it to `TARGETS` in `scripts/fetch_prices.py`. category items (any weapon, glove, etc.) and items with no stable market are left unpriced on purpose and valued off rock of time instead.

## running it

no build step. `index.html` is one file with everything inlined.

```
python -m http.server
```

then visit http://localhost:8000. opening the file with `file://` only shows the seed estimates, since browsers block local fetches.

## credits

built by [dizno](https://yuna.ms/forum/index.php?members/dizno.2863/) with the help of fable 5. loot-split idea inspired by [tzei](https://yuna.ms/forum/index.php?members/tzei.2311/)'s in-house tool.
