# Market snapshots

Hourly snapshots of the Pax Dei community market, used by Valleybound to
show price history for the hours your computer was off.

## About

The data comes from the public market feed at
[paxdei.gaming.tools](https://paxdei.gaming.tools/market/api), an
unofficial feed approved by the Pax Dei devs. Only market data is stored,
nothing about players.

The collector does not touch the game or any account. It reads the feed,
builds one snapshot per change, and the scheduled workflow commits it.
Snapshots older than 10 days are deleted, so the repo stays small.

## Files

- `data/` - one JSON snapshot per market change, named with the feed's unix
  timestamp. `data/manifest.json` lists the snapshots currently kept with
  their size and sha256.
- `collector/collect_market.py` - fetches the feed, builds a snapshot, and
  writes it only when the content changed.
- `collector/crafting.json` - recipe list used for the craft/sell
  ingredients.
- `tests/` - tests for the collect and write rules.
- `.github/workflows/collect-market.yml` - the hourly job. It commits to
  `data/` and prunes files older than 10 days. If a run fails it leaves the
  data alone and opens an issue.

## Snapshot format

Each snapshot has a top-level `collected` timestamp (unix seconds), a
`source` block, an `items` map of id to name and category, and a `markets`
list for the eight home valleys the app compares. Every market has its own
`collected` timestamp and an `items` map with one entry per item:

```json
"activatable_drink_barley_water_staminaregen_15": {
  "l": 11,
  "q": 20,
  "n": 1,
  "t": 20,
  "u": 0.55
}
```

`l` and `q` are the total price and quantity of the cheapest lot per unit,
`u` is that per-unit price, `n` is the number of listings on that market,
and `t` is the total quantity listed.

## Running locally

The collector and tests only need Python 3.8 or newer, no extra packages.

```sh
python3 collector/collect_market.py
python3 -m unittest discover tests -v
```
