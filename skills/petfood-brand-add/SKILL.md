---
name: petfood-brand-add
description: Use when adding a pet-food brand (kcal per cup/can) to the dogfood or catfood tools: probe a maker's pages for kcal in plain HTML, scrape politely, add to build_data.py, rebuild, push, IndexNow.
---

# Add a pet-food brand to dogfood or catfood

Repeated for NutriSource, Weruva, Fromm and Canidae (Dec 2026). Working scripts are in `~/workspace/dogfood-tools/` (`probe.py`, `nutrisource.py`, `weruva.py`, `fromm2.py`).

1. **Probe.** `python3 dogfood-tools/probe.py URL...` on two product pages. Pass only if the text shows kcal per kg and per cup (dry) or per can (wet) in plain HTML, and `robots.txt` does not block product pages. Dog and cat pages of one brand can differ (Canidae dog pages have kcal, cat pages do not). Log the result in `research/petfood-probe-*.md`, pass or fail. Skip 403s; don't work around them.
2. **List URLs.** Prefer `sitemap.xml` (filter `/products/`); else the recipe index page.
3. **Scrape.** Copy the closest script, change the regex, send a User-Agent naming the project, sleep 0.4-1 s per request. Save under a *new* raw file name (`raw/dogfood-BRAND.json` or `catfood/raw/BRAND-cat.json`) with `checked` set to today. Never overwrite an existing raw file. Runs over 9 minutes: save progress and resume (see `fromm2.py`).
4. **Add to `build_data.py`.** Follow the block for the nearest brand: strip the brand and "Dog Food" from names, skip cat/kitten pages in dog data, mark pouches and cans, skip supplements. Check for duplicates by URL against formulas already present.
5. **Rebuild.** `python3 build_data.py && python3 build_pages.py`; run `node test.js`. Spot-check five formulas against the maker page. Wrong kcal values are the real risk.
6. **Link and push.** Brand page and home page link, README count, commit, push. Then IndexNow for changed URLs (see `launch-crawlability`).
