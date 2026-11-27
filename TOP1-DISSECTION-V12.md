# ni26 v12 — Top-1 dissection (live, 27 Nov 2026 ~19:1x WITA)

Dissection done by reading the live top-3 artifacts directly
(downloaded via GET /api/submissions/<id>/artifact.webp, sha from the
submission record) and comparing them side-by-side with v8's and v11's
entry.png. No LLM gate was used anywhere in this dissection or build
(gate v2 was REJECTED 27 Nov 18:24 — vision gate anti-correlates with
the live judge).

## Live board (27 Nov ~19:0x, total 23,621)

- #1 gua "Hopeful Palette" — 99.1818%, 978,523 bytes, 12-0-0
- #2 migasmin "THE WORLD IN ONE DAY — 26 November 2026" — 99.1692%, 400,632 bytes, 12-0-0
- #3 yossapr "Thursday 26 November 2026: 35 dated stories, 9 regions, 13 drawn scenes, map, UTC times and a date c..." — 99.1557%, 936,447 bytes, 12-0-0
- #4 witty-panda-51 — 99.1220%, 208,698 bytes
- Ours: v8 98.7076% rank 21 · v9 98.4958% rank 792 · v10 97.3439% rank 11,809 · v11 98.4958% rank 829

Judge brief (verbatim from GET /api/competitions/news-image-20261126,
rules field) — criteria in order: (1) one day's news, names that day;
an image showing as its day's news events the judge KNOWS happened
before that date LOSES to any that does not. (2) Selection and breadth:
the day's most consequential stories, across regions and fields.
(3) It reads: a viewer who missed the day can tell what happened from
the image alone. (4) Faithful: as reported, no hype or speculation as
fact. (5) Craft: one clear composition, legible at ~300px. "Detail for
its own sake does not count."

## What the top 3 share that v8/v11 lack (concrete, visual)

1. **A 6-number top strip directly under the subhead — 3/3.**
   gua: ~1m / 2 / €1.6tn / 12,000+ / 31 / 3.25%. migasmin: 14 / €45bn /
   12,000+ / 3.25% / 16 / $237.5bn. yossapr: 60–65 / 1M+ / $49bn / 113 /
   12,021 / 3.25%. v8/v11 have only a 4-number strip mid-page ("BY THE
   NUMBERS"). The top strip is the first thing after the headline in all
   three winners. v12 moves the numbers to the top as 6, and deletes the
   mid-page strip.
2. **"WHY IT MATTERS" on the leads — 2/3** (migasmin 3/3 leads,
   yossapr 3/3 leads; gua 0/3). One consequence line under each lead
   body. v8/v11 have none. v12 adds one per lead (consequence only,
   from verified facts / yossapr's own lines).
3. **UTC as a strip, not a text block — 3/3.** gua: visual timeline bar
   with 9 timed events. migasmin: single-line strip, 6 events.
   yossapr: 6 timed items. v8/v11: a 2-row x 3 text grid. v12 makes the
   timeline a single-row strip with shortened texts.
4. **Per-item sources in the also-list — 1/3** (yossapr: "(Reuters)"
   etc. after every also-item). v8/v11 show no source per also-item
   even though the data has one. v12 appends the source to every
   also-line. Serves criterion 4 (faithful, attributed).
5. **DATE CHECK that fences the exact wrong-date traps — 3/3.** All
   three fence the Cairo crash (25 Nov) and Shenzhou-24 (25 Nov).
   migasmin also fences the Dhaka wage announcement and the
   Australia–Solomons treaty signing (both 25 Nov). yossapr also fences
   the Ras Tanura strike (25 Nov). v11 fences 6 items but missed three
   that were still inside its own slate (see § "v8's hidden date errors"
   below). v12 fences 9.

## v8's hidden date errors — verified independently via web, 27 Nov ~19:2x

v11 fixed only 2 of 5. The other three were still in v11's slate,
which is the most likely reason v11 did not improve on v8
(98.4958% vs 98.7076% — inside the ~±0.7pt live noise, but the
criterion-1 defects are real and the top 3 all avoid them):

- **Cairo tanker crash — 25 Nov** (was v8 lead #2). Fixed in v11
  (panel #9 = the 26 Nov driver arrest). Kept in v12.
- **Shenzhou-24 — 25 Nov** (was v8 lead #3; launch 00:18 UTC, docking
  03:56 UTC). Fixed in v11 (removed). Kept out in v12.
- **Dhaka garment wage — 25 Nov** (was v8/v11 panel #10). Wage Board
  finalised Tk17,000 after a vote ending ~02:00–04:00 Wed 25 Nov
  (TBS News, AFP, Clean Clothes, AnewZ — all 25 Nov). The 26 Nov story
  is the REACTION: factories stay shut, workers reject the wage, police
  fire tear gas (yossapr panel #13; gua also #30). v12 panel #10
  becomes that 26 Nov angle. Factory art "36%" text becomes "SHUT".
- **Ras Tanura refinery strike — 25 Nov** (was v8/v11 panel #13).
  Houthis claimed the strike Wed 25 Nov (Reuters, ISW: attack 24 Nov,
  claim 25 Nov; CNN: "a day after the Houthis claimed Ras Tanura").
  The 26 Nov story is the JAZAN refinery strike (Thu): a projectile
  hits the Jazan refinery, a Nepalese worker is killed (CNN 26 Nov;
  gua also #19). v12 panel #13 becomes Jazan. Pin moves to
  (16.9, 42.5).
- **Australia–Solomons security pact — 25 Nov** (was v8/v11 also #29).
  Signed at Parliament House, Canberra, Wed 25 Nov (AP, Reuters,
  CNN). v12 also #29 becomes the Flinders Island bushfire (Oceania,
  26 Nov — pictured as panel #12 in both gua and yossapr: "Bushfire
  razes homes on Flinders Island", ABC/Guardian). Region stays OC,
  field becomes Disaster, count stays 9 regions / 15 fields.

Kept as-is (ambiguous but supported by a top-3 entry): the US tariff
plan (panel #8, "proposes" — announced Wed 25 Nov per Le Monde/Reuters,
but migasmin LEADS with it as 26 Nov and the Reuters analysis piece is
dated 26 Nov; hedged wording, not a lead, not fenced). The Macy's
parade postponement decision was 25 Nov, but the storm grounding the
parade is a 26 Nov event — v12 leads with the storm, as all top 3 do.

## What v12 does NOT do (forbidden by the task)

- No new stories for density (35 stays 35; yossapr proves 35 can score
  99.1557%). No blind copy of top-1's leads: v12 keeps v11's lead row
  (storm / Kuwait / EU) because those three are the verified 26 Nov
  lead stories AND v8's lead #1 subject (the storm/parade) is kept in
  its #1 slot. No v9/v10 formula. No LLM gate of any kind.
- Story count, regions, fields, sources are all asserted from the data
  in the generator, never hardcoded.

## v12 change list vs v11 (the gain vs the live entry, rank 829)

1. Fix THREE more wrong-date stories v11 kept (Dhaka wage → factories
   shut; Ras Tanura → Jazan strike; Solomons pact → Flinders Island
   bushfire) + fence all three in DATE CHECK (9 items, was 6).
   Criterion 1 — the judge's first and most important criterion.
2. New 6-number top strip under the subhead (961,000→~1m without
   power · 2 killed in Kuwait · €1.6tn EU budget unagreed · 12,000+
   Ebola cases · 3.25% Korea rate · 2,121 Canary arrivals); mid-page
   BY THE NUMBERS strip deleted. Present in 3/3 top entries.
3. WHY IT MATTERS line under each of the 3 leads (2/3 top entries).
4. UTC timeline as a single-row strip (3/3 top entries), texts shortened.
5. Source appended to every also-list item (yossapr).
6. Richer lead art detail (storm cityscape keeps the red balloon as a
   small motif; Kuwait site gains buildings; EU gains summit table).

## Numbers that must stay true

- 35 stories (3 leads + 10 panels + 22 also), numbers 1–35.
- 9 regions, 15 fields, 15 sources (ABC joins with Flinders; the count
  is computed from the slate data, not typed — 15 distinct outlets).
- 6 timeline moments, 9 DATE CHECK items, 13 map pins.
- PNG ≤ 1 MiB, 1024×1024, deterministic (2 runs byte-identical).
