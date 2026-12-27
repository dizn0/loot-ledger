# loot ledger

splits boss loot fairly for YunaMS expedition runs. put in what dropped and how many people ran, and it tells you what each person gets.

> [!IMPORTANT]
> **live on YunaMS: [yuna.ms/loot-ledger](https://yuna.ms/loot-ledger)**
>
> YunaMS adapted this tool for their own website, and credits it on the page: "Adapted from the Loot Ledger tool by @dizno."

[![a pink bean run in the original calculator](docs/preview.png)](https://yuna.ms/loot-ledger)

the picture is the original version from this repo, still up at [dizn0.github.io/loot-ledger](https://dizn0.github.io/loot-ledger/). here, 6 people split 8 shares: everyone gets 1, and the 2 left over go to the top rollers.

| boss | ready? | how loot is counted |
|---|---|---|
| pink bean | yes | in rock of time: 1 share = 1 rock |
| empress cygnus | yes | off scrolls and diamonds |
| magnus | coming soon | |
| lotus | coming soon | |

## how the split works

| step | what happens |
|---|---|
| 1. the biggest items | blessings, perfect pendant, timeless moonlight and maple warrior 30 are rolled first. whoever wins one sits out the rest. |
| 2. everything else | each item is worth a set number of shares. the shares are added up and divided evenly between everyone still in. |
| 3. share it | the share button makes a results card you can drop into discord. |

hover the (i) next to an item to see why it's worth that much. the host always has the final say, so treat the shares as a guide.

## prices

prices are 7-day averages from [yuna.ms/market](https://yuna.ms/market), checked every hour. items with no steady price, like "any weapon", are left without one on purpose.

<details>
<summary><b>for developers: files, adding a price, running it</b></summary>

| file | what it does |
|---|---|
| `index.html` | the whole app in one file, no build step |
| `prices.json` | the latest prices, seeded with estimates |
| `scripts/fetch_prices.py` | reads the prices from the market pages |
| `.github/workflows/update-prices.yml` | runs that script every hour and saves the result |

**to add or fix a price:** open the item on yuna.ms/market, copy the number from the url (`yuna.ms/market/<id>`), and add it to `TARGETS` in `scripts/fetch_prices.py`.

**to run it:** start a local server, then open http://localhost:8000. opening the file directly only shows the estimates, because browsers block it from loading prices.

```
python -m http.server
```

</details>

## credits

built by [dizno](https://yuna.ms/forum/index.php?members/dizno.2863/) with the help of fable 5. the idea came from [tzei](https://yuna.ms/forum/index.php?members/tzei.2311/)'s in-house tool.
