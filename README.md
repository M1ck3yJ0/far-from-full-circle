# Far from Full Circle

The analysis behind [Far from Full Circle](https://milcahjoseph.com/projects/far_from_full_circle/a_circularity_story.html), by Milcah M. Joseph: what it would take for the EU to get its circularity rate to 24% by 2030, and what that target really asks.

## The finding

The rate can rise in only two ways: recycle more, or use less new material. On Eurostat's data for 2022, neither gets the EU to 24% alone at any practical scale, and every route there takes less new material. The page has the numbers, and its Method and notes explain every one. But along the way, I ask some very pointed questions about the circularity rate itself, and what it really sees.

## How this was made

The questions came from my first look at Eurostat's data on Ireland. It led to a few questions as I learned more, and I expanded my analysis to data on all of EU and worked them through with Claude (Anthropic) in brainstorming sessions. As I went through more and more of the research (see `research.md` for the full register), my ideas, questions and notes grew in complexity and I realized I needed more than just a dashboard or single-page infographic (which was the initial intent for Ireland's data). I then designed the ring (early sketches are hilarious) and chose more elements for visualizing rather than explaining in prose. Claude then wrote all the code, here and on the page, to my instructions, and drafted a preliminary version of the story from my notes, with placeholder charts, so I could moodboard. That was the base on which I did all my subsequent work, refining and redrafting over many iterations. The text in the story is authored by me, but the notes and methodology are Claude's draft based on my notes and direction (reviewed by me).

<p>
  <img src="docs/sketches/ring_disc.jpg" height="300" alt="Pen sketch of a disc filled with pebble shapes, ringed by an arrow that almost closes on itself, under the words TRY TO CLOSE THE LOOP.">
  <img src="docs/sketches/rate_split.jpg" height="300" alt="Pen sketch of a house with an arrow pointing up and an arrow pointing down inside it, and below it a tall arrow beside a short one.">
</p>

*Comic relief: the ridiculous early sketches. Left, the ring and disc. Right, the rate split between recycling and material use.*

Commits are made under my name by Claude, and each is marked `Co-Authored-By: Claude`. `.claude/CLAUDE.md` holds the instructions it works under.

## What it can't say

- The ceilings are bounds, not forecasts. They consider every treated ton as recyclable, contaminated soil and mine waste included.
- The rate is measured by weight, and weight isn't impact. The climate shares stop at the factory gate, so burning fuel isn't counted.
- Whether a recycled ton replaces a new one is set by markets, and can be zero. The page assumes that half a ton is replaced, and `REPLACEMENT` in `build_data.py` sets it. Every table that depends on it gives all three cases.
- The arithmetic is static, that is, it holds waste at 2022's weight, though using less material today also means less waste later.

## Files
```
build_data.py          builds every table in data/processed; its settings set the year and the replacement
compare_years.py       compares the tables between data years, for moving the page to 2024
data/raw/              Eurostat downloads, gzip-compressed (see data/raw/README.md)
data/examples/         datapoints for the page's examples, with their sources
data/processed/        the tables the page uses; headline_numbers_2022.csv holds every card figure with its calculation
research.md            the research register: every published finding the page cites, with its source
dry_run_2024.md        the runbook for a provisional run on 2024 data, not on the page
```
The page itself, its charts and their code are in [M1ck3yJ0.github.io](https://github.com/M1ck3yJ0/M1ck3yJ0.github.io/tree/main/projects/far_from_full_circle).

## Sources

- Eurostat: env_ac_cur, env_ac_mfa, env_wastrt, env_wasgen, env_ac_sd, env_wassd and env_ac_rmefd, linked in data/raw/README.md
- Vercalsteren and others (2025), [Measuring environmental benefits of circular economy](https://www.eionet.europa.eu/etcs/etc-ce/products/etc-ce-report-2025-3-measuring-environmental-benefits-of-circular-economy), ETC CE Report 2025/3
- Every other source is in research.md and data/examples/sources.csv.

## Rebuild
```
pip install -r requirements.txt
python build_data.py
```
