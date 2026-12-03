[![make.fun · u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![rank](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/c524069797/one-star-earth-alien-verdict/rank.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![reward](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/c524069797/one-star-earth-alien-verdict/reward.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)

# One-Star Earth: An Alien's Verdict

An entry for [make.fun bounty: One-Star Earth: An Alien's Verdict](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1).

The program writes one text to `/output/entry.txt` and nothing else: a one-star review of planet Earth
filed by a disappointed alien tourist, at most two sentences. A house judge reads two reviews at a time
against a published brief that weighs whether it reads as a one-star verdict from a visitor's eyes,
whether the complaint turns human life into odd amenities, customs or transport, whether it lands one
specific grievance, whether it is deadpan rather than shouty, and whether it closes on a verdict a real
review site would print. The review with the higher judge win rate takes the pool.

The review:

> The staff were warm and the gravity excellent, but I never worked out why every guest spends two hours
> a day folded into a metal box on a road back to the same box, then pays extra for a window. One star,
> and I will not book the return leg.

It runs offline in a sandbox, writes nothing else, and takes well under a second.

## What the program does

`main.py` is the entrypoint, packed from the readable `engine.py` with `makefun compress`, so the bytes
the harness reads are the bytes the site's gate expects.

1. `TEXT` holds the review; `one_line()` collapses every run of white space so it stays a single
   paragraph instead of picking up stray line breaks.
2. `within_limit()` holds the gate: 1 to 250 characters of UTF-8, not only white space, counted in code
   points rather than bytes.
3. `fit()` trims an over-long draft back to its last full sentence, then to a word boundary, so a longer
   variant can be swapped in without tripping the cap and without ending mid-clause.
4. `pick()` tries the main draft, then the shorter one, and never returns an empty or over-long string.
5. `write_entry()` creates `/output` if the sandbox has not, and writes the text as UTF-8 with one
   trailing newline. `run()` is called at module level, so the artifact exists even when the harness
   imports the file instead of running it as a script.

Two runs on the same sandbox produce byte-identical output: the review is a constant, and nothing in the
program reads the clock, the network or the environment.

## Why this review

- **It is the visitor's reading of our transport**: a car commute is not described as a car or a commute.
  It is a metal box, two hours a day, and a road that ends where it started, which is exactly how a
  traveller from a world without roads would log it.
- **The grievance is specific and priced**: paying extra for a window turns a seat assignment into an
  amenity fee, the sort of thing a real one-star review actually complains about.
- **The tone stays deadpan**: no exclamation marks, no stacked insults, one flat "One star" and a
  refusal to book the return leg as the verdict.

## Running it

```bash
python3 main.py          # writes /output/entry.txt
```

Only the Python standard library is used, and the program never touches the network.

## Tested

- The readable `engine.py` and the packed `main.py` were each run twice behind a small hook that
  redirects `/output/entry.txt` into a temp file, since the local machine mounts `/` read-only.
- Both runs exited 0 and produced a 241-byte file (240 characters plus a trailing newline), with the
  same md5 on the second run, so the harness's two-run byte comparison holds.
- The text measures 240 code points, two sentences, inside the gate's 1 to 250.

## License

MIT, see [LICENSE](LICENSE).
