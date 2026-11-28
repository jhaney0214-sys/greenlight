# Greenlight number audit, 2026-11-27: relay prompts

## GL-A (Gemini): newer reviews-to-sales evidence

Find public, verifiable data relating Steam review counts to units sold, published 2023–2026. Examples: updated "Boxleiter number" studies, GameDiscoverCo follow-ups, VG Insights / Gamalytic / SteamDB methodology or accuracy studies, academic papers, and developer posts showing Steamworks units next to the store page's review count.

For each source return: title, author or organisation, date, URL; what it measured (reviews-per-copy ratio, by year or by genre if given); sample size; and whether the underlying numbers are developer-disclosed or estimated. Quote the exact figures. Do not include anything you cannot give a working URL for. Do not invent numbers; if a source only gives a range, give the range. End with the reviews-per-copy figure the evidence supports for games released 2023–2026.

## GL-B (Meta AI): copies-to-dollars ground truth

Find public developer post-mortems or revenue disclosures for paid Steam games that state BOTH lifetime units sold AND revenue (gross or net). Ideally they also give the list price and the review count at the time.

For each game return: game name, Steam app ID if known, the post's URL and date, units, revenue and whether it is gross or net (and net of what: Steam's 30%, refunds, VAT, regional pricing), list price, and review count if stated. Aim for 20 or more games across price points ($5–$40). Do not include any game without a working source URL, and do not estimate missing fields; leave them blank.

## GL-C (ChatGPT): adversarial review of the method

Act as a skeptical analyst. A tool estimates Steam game revenue as:
- copies = reviews × multiplier, where the multiplier is 70 (≤2013), 55 (≤2016), 45 (≤2019), 35 (≤2021), 30 (≤2023) and 25 after;
- net revenue = copies × list price × 0.62 (effective price after discounts and regional pricing) × 0.62 (Steam cut, refunds, VAT);
- the uncertainty band is ±40%.

Its own validation against GameDiscoverCo's Oct-2022 survey (193 paid games with developer-reported units) found:
- estimate/real has median 0.81 (q1 0.56, q3 1.25), and only 48% of games fall inside the ±40% band;
- the band that would have held 80% of games is 0.60–2.48× the estimate;
- by review count: under 30 reviews, median 1.21 (q3 3.00); 1,000–9,999 reviews, median 0.67; 10,000 or more, median 1.00;
- the survey has no games released in 2023 or later, and no prices or revenue.

Find every way this method could mislead someone deciding whether a game niche is worth building for. Cover systematic bias, the band, era extrapolation past 2022, the two 0.62 factors, selection bias in the survey (who answers GameDiscoverCo), genre effects, and the median-of-a-niche use case versus single-game estimates. For each problem, state how to test it with public data and what fix you would propose. Rank by how much each could change a go/no-go decision. Do not invent statistics.
