# Build a Bakery Furniture Price Guide

A searchable, sortable, filterable table of all 84 furniture pieces in Build a Bakery (Roblox), with price, source, rarity, and how to get each one. CONFIRMED: 84 is the full parsed card count from source.html (title markers), matching the page's own "All 84 Furniture Pieces" heading and the sum of its five section headers (30 + 34 + 13 + 5 + 2 = 84); this is not a truncated sample.

Unofficial fan tool. Not affiliated with the game's developer.

## Source

Single source; verify in game. Data fetched from https://bloxodes.com/wiki/build-a-bakery/furniture on 2026-12-10.

Of the 84 listed pieces, 82 carry a Price value; 2 (Golden Piggy Bank, Small Fountain) are reward-only and have no listed price. 10 pieces show a "-" placeholder for Price and/or Rarity in the source; those fields are stored as `null`, never guessed.

## Files

- `index.html` — the page
- `data.js` — the parsed furniture data plus fetch metadata
- `test.js` — known-answer tests (run with `node test.js`)

## Running locally

```
python3 -m http.server 8000
```

then open `http://localhost:8000/index.html`.
