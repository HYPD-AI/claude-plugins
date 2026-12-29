---
name: market-comparison
description: Compare search demand and click costs for the same keywords across countries or languages. Use when the user is choosing which market to enter next, planning international campaigns or content, or asks where demand for a product is highest.
---

# Compare markets

1. Get the keywords and the markets to compare. Keep it to the markets the user names, or suggest up to four likely ones and ask before running more.
2. Check that the countries and languages are covered with `keyword_locations_and_languages`. It's free.
3. Translate the keywords for each language market yourself and say so; a literal translation isn't always the phrase people search. Show the user the translated list.
4. Call `keyword_search_volume` once per market with all its keywords (up to 1,000 per call). For a state or city, add `region` and `city`. Each market is one lookup.

## Present

A table with one row per keyword concept and one column group per market: monthly volume, average CPC and competition. Add a total row. Then a short ranking of the markets by demand and by cost per click, and note seasonality where the trends differ. Money values keep the currency the results return.
