# Thursday 26 November 2026: 35 stories, 9 regions — storm cuts power to 1m, Kuwait drone kills 2, EU summit no deal — v12

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/sixthin016/news-image-20261126-v12/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/sixthin016/news-image-20261126-v12/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

One image summing up Thursday 26 November 2026: **35 stories, 9 regions,
15 fields, 15 sources** — every one from that day, in some time zone.

v12 is v8 repaired, not v11 repeated. v8 (98.7076%, rank 21) is the only
entry of ours that ever reached the prize zone; v9 (98.4958%, rank 792),
v10 (97.3439%, rank 11,809) and v11 (98.4958%, rank 829) all fell. v11
re-slated the leads and fixed two date errors, but kept three more
wrong-date stories. v12 keeps v11's lead row (storm / Kuwait / EU) and
fixes all three remaining date errors, then adds only the structural
elements the live top 3 share and v11 lacks. Nothing else changes.

What changed, and why (each verified against the live top 3 artifacts +
web sources on 27 Nov 2026):

- **Panel #10 is the Dhaka shutdown, not the wage announcement.** The
  Wage Board finalised the 17,000-taka wage on Wed 25 Nov (TBS News,
  AFP, Clean Clothes) — a 25 Nov story. The 26 Nov story is the
  reaction: factories stay shut, workers reject the wage, police fire
  tear gas (yossapr panel #13; gua also #30). The factory art text
  changes from "36%" to "SHUT".
- **Panel #13 is the Jazan refinery strike, not Ras Tanura.** The
  Houthis claimed the Ras Tanura strike on Wed 25 Nov (Reuters, ISW).
  On Thu 26 Nov a projectile hit the Jazan refinery and killed a
  Nepalese worker (CNN 26 Nov; gua also #19). The map pin moves to
  Jazan (16.9, 42.5).
- **Also #29 is the Flinders Island bushfire, not the Solomons pact.**
  The Australia–Solomons security pact was signed Wed 25 Nov at
  Parliament House, Canberra (AP, Reuters, CNN). The bushfire razed
  homes on Flinders Island on 26 Nov (ABC, Guardian — pictured as
  panel #12 in both gua and yossapr). Region stays Oceania.
- **DATE CHECK grows from 6 to 9 items**, fencing all three traps
  above alongside the Cairo crash, Shenzhou-24, COP31, Kerch Bridge,
  BepiColombo and the Witkoff–Kushner meeting.
- **A 6-number top strip sits directly under the subhead** (961,000
  customers without power · 2 killed in Kuwait · €1.6tn EU budget
  unagreed · 12,000+ Ebola cases · 3.25% Korea rate · 2,121 Canary
  arrivals). All three live top entries have this; v8/v11 buried four
  numbers mid-page. The mid-page BY THE NUMBERS strip is deleted.
- **WHY IT MATTERS under each lead** — one consequence line per lead
  (2/3 top entries do this; v8/v11 had none).
- **The UTC timeline is a single-row strip** (3/3 top entries), texts
  shortened; v8/v11 used a 2×3 grid.
- **Every also-list item now carries its source in parentheses**
  (yossapr, the #3 entry, does this).
- **Richer lead art**: the storm keeps a red parade balloon as a
  motif (v8's most distinctive visual, also in gua's lead art); the
  Kuwait site gains buildings; the EU summit gains a table.

Kept from v11 (already verified 26 Nov): leads storm / Kuwait drone /
EU summit; panel #9 Cairo as the 26 Nov driver arrest; Shenzhou-24 out
entirely. Kept from v8: the 35-story slate (minus the three fixed
stories), the map, the DATE CHECK box, the footer built from the slate
data. No story was added for density — yossapr proves 35 can score
99.1557%.

Leads: the Thanksgiving storm leaves nearly 1m without power · drones
kill two Italians in Kuwait · EU leaders end a 12-hour summit with no
budget deal.

## Run

```sh
python3 tools/generate.py   # renders assets/entry.png (deterministic)
python3 main.py             # copies it to $MAKEFUN_OUTPUT_DIR/entry.png
```

`tools/generate.py` uses stdlib + PIL only, no network. `main.py` uses
stdlib only. The image is 1024×1024 PNG, drawn entirely in code —
no photographs. Two runs of the generator are byte-identical.

## Verification (local only — correctness, not a claim of "better")

- 35 stories numbered 1–35 (3 leads + 10 panels + 22 also), asserted.
- 9 regions, 15 fields, 15 sources — all counted from the slate data,
  asserted in the generator (region counts: NA 5, SA 4, EU 9, ME 5,
  South Asia 7, East Asia 2, Oceania 1, Africa 1, Global 1).
- 6 UTC timeline moments, 9 DATE CHECK items, 13 map pins (asserted
  on-map; the Gaza–Cairo–Kuwait–Jazan cluster is dense by geography,
  nudges keep every pin number legible).
- No text overflow anywhere (`fit()` asserts on every headline, body,
  kicker, also-row, timeline row, why-line and the footer source line).
- PNG 1024×1024, under 1 MiB. No LLM gate was used to judge this entry
  (the old GLM gate and the gate-v2 candidates are both discredited).

## Status

Built 27 Nov 2026 ~19:0x–19:4x WITA as the last shot before the
competition closes 28 Nov 08:00 WITA. See `V12-REPORT.md` for the
build report, verification checklist, sha256, and fact sources.
