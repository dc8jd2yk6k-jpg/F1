# F1 · 2026, race by race

**A music video for "F1": the 2026 Formula 1 drivers' championship as a dynamic leaderboard.** All 25 drivers re-rank round by round, from Melbourne to Abu Dhabi, cut to the song. It ends on the fight for second place, and its answer.

![Contact sheet: one frame per bar](docs/stills/contact-sheet.jpg)

The season is complete. **Kimi Antonelli is the 2026 world champion** on 442 points: he clinched the title with third place in Mexico City, with four races to spare. **Max Verstappen finished second** on 341, 47 points clear of Russell; he made second place safe in Qatar, with one race left. Behind him, Russell (294), Norris (284) and Hamilton (283) were split by 11 points. The video shows how every one of those points was scored, race by race and sprint by sprint, and ends on the question it used to leave open: **P2 — Verstappen**.

| | |
|---|---|
| Length | 3:13.7, 1920×1080, 30 fps, H.264 + AAC 320 kbps |
| Sound | The song, with the F1 start-light tone on each lamp and a real F1 launch at lights out mixed on top; the song itself is untouched |
| Data | Every points-scoring classification of 2026: all 23 GPs and 6 sprints, verified against the official final standings |
| Engine | TypeScript, Canvas2D leaderboard over a Three.js HDR backdrop, deterministic per frame |
| Renderer | Headless Chromium (software WebGL), parallel workers, resumable chunks, x264 |
| Analysis | Python + librosa: 110 BPM bar grid, section map, envelopes |
| Brand marks | F1 and team logos from [simple-icons](https://simpleicons.org) (CC0 path data), drawn as vectors |
| Photos | 56 photographs from Wikimedia Commons (CC0, PD, CC BY, CC BY-SA), each credited on screen; see [`CREDITS.md`](CREDITS.md) |

| | |
|---|---|
| ![Cold open: the start-light gantry](docs/stills/00-cold-open.jpg) | ![The grid, just before lights out](docs/stills/01-grid.jpg) |
| ![Round 1, Australia, with the podium photo](docs/stills/02-australia.jpg) | ![Summer break](docs/stills/05-summer-break.jpg) |
| ![The fight for P2, as cumulative points](docs/stills/10-p2-chart.jpg) | ![The finish: Verstappen second by 47 points](docs/stills/11-the-finish.jpg) |

## The data, verified

All per-event data is in [`src/data/results.json`](src/data/results.json), with sources listed for every event. The roster, calendar and official standings are in [`src/data/season.json`](src/data/season.json). Nothing ships unless `npm test` passes these checks:

- **Per driver:** each of the 25 drivers' summed points equals the official final standings, after the Abu Dhabi GP. That is 2,539 points = 23 × 101 + 6 × 36.
- **Checkpoint:** the post-Singapore totals match for the top six.
- **Constructors:** the final Mercedes 736, Ferrari 545, Red Bull 485 and McLaren 484 totals match, with stand-in stints attributed correctly.
- **Points scales:** every event uses the exact scale, with no duplicate drivers.
- **Final order:** the order matches the official table, including countback on ties (after Las Vegas, Russell and Norris were both on 264; they had three wins each, and Russell had more second places).
- **Second place:** computed from the data, not typed in. Verstappen's lead over third first beat every point still on offer after Qatar (316 to Russell's 282, with 25 left).

Two facts surfaced along the way:
- **Calendar.** 2026 has **23 rounds**: the Bahrain GP was re-run at Sepang, Malaysia, as Round 16.
- **Stand-ins.** Lawson raced for Red Bull, and Tsunoda for Racing Bulls, while Hadjar recovered from a wrist injury.
- **Mexico City.** The final classification came after post-race penalties. Piastri (10 s, for hitting Lindblad), Gasly (30 s) and Colapinto (10 s, both for not slowing under yellow flags) all dropped out of the points. That put Lawson, Bortoleto, Hadjar and Haas reserve Ryo Hirakawa, who was standing in for Ocon, into P7–P10. The Alpine penalties came after this video first added the round, so the data has since been corrected.
- **Haas.** Ocon didn't race again after Mexico City. F2 driver Rafael Câmara took his seat from São Paulo on, the season's 25th driver.
- **Abu Dhabi.** Norris finished fifth after a 5-second penalty for leaving the track and gaining an advantage. The official result is subject to McLaren's notice of intention to appeal it. An upheld appeal would put Norris ahead of Russell in that race only, changing neither second nor third in the championship. In the constructors' table, where Red Bull leads McLaren 485 to 484, it would swap the two.

## Cut to the song

The track is instrumental: 110 BPM in D minor, turning to D major in the outro. Its structure carries the season:

| Bars | Music | Video |
|---|---|---|
| 1–5 | swell | cold open: the F1 mark, real photos cut on the downbeats, a full-width start-light gantry filling one pod per half bar, **each lamp with the F1 start-light tone**, all 25 drivers on the grid |
| 6 | bass drop | **lights out**: a Ferrari F60 launches on the drop as the grid slots launch into the table, **Round 1, Australia** |
| 6–36 | verse, hook | rounds 1–11 and their sprints; every round starts on a downbeat |
| 36–40 | the dip | **summer break**: the table holds |
| 40–59 | hook | rounds 12–23, Zandvoort to Abu Dhabi, quicker after the break (1.25–1.5 bars a round); Antonelli clinches the title in Mexico City (bar 51), Verstappen makes P2 safe in Qatar, and Abu Dhabi closes the season on a downbeat (bar 57) |
| 59–61 | | **final**: Antonelli champion, Verstappen second by 47, the final top three |
| 61–67 | breakdown | **the fight for P2**: every score of the four contenders, as strips |
| 67–83 | breakdown | **cumulative points, replayed**: four racing lines, one event per half bar, a card per bass pulse, then a zoom to the finish (341 · 294 · 284 · 283) |
| 83–end | D major | the final table, a gold backdrop, and the question answered: **P2 — Verstappen** |

There's no camera shake and no beat-pumped flashing. Sync comes from timing: each round lands on its downbeat, the bars grow, and then the rows re-sort. Full reasoning is in [`docs/creative-brief.md`](docs/creative-brief.md).

## How it works

```
analysis/analyze_audio.py ─► src/data/audio.json        bar grid, sections, envelopes
src/data/results.json ─────► leaderboard/model.ts       tables after every event, countback ranks
                             leaderboard/schedule.ts    events → bars; stateAt(t): points, row positions, deltas
                             leaderboard/Board.ts       rows, bars, chips, arrows (Canvas2D)
                             leaderboard/Panels.ts      header, round strip, weekend panel, start lights
                             leaderboard/logos.ts       F1 mark and team tiles (simple-icons paths)
analysis/fetch_commons.py ─► src/data/photos.json       curated Commons photos, licence-checked, with credits
analysis/mix_sfx.py ───────► public/audio/f1_sfx.m4a    start-light tones + launch recording, mixed onto the song
                             photos/{PhotoPlate,venues,credits}.ts   venue backdrop, winner card, on-screen credits
                             scenes/{Intro,Season,P2Fight,Outro}.ts   one act per section group
engine/Compositor.ts ──────► HDR backdrop + overlay → frame (pure function of song time)
scripts/render.mjs ────────► N headless Chromium workers → JPEG → x264 chunks → concat → mux the soundtrack
```

- **Deterministic.** Every frame is a pure function of song time, so frames render in any order across parallel workers and land exactly on the beat grid. Frames are sampled at the middle of their display interval.
- **Grid anchoring.** The drums are syncopated, so onset trackers lock onto the off-beat. The bar grid is anchored on the structural hit into the verse and verified independently: the breakdown hit lands **3 ms** from bar 61, and harmonic change concentrates on beats 1 and 3.

### History

The first version was a cinematic 3D race: procedural 2026 cars, the Yas Marina gridshell, and light trails. It was retired after review (geometry clipping, distracting camera shake, and the wrong subject) in favour of this data-first cut. It remains in git history at commit `560d4f4`.

## Run it

```bash
npm install
python3 -m venv analysis/.venv && analysis/.venv/bin/pip install -r analysis/requirements.txt

# Put the song at public/audio/f1.m4a (not committed), then:
npm run analyze                 # → src/data/audio.json
analysis/.venv/bin/python analysis/fetch_commons.py   # photos + credits (already committed)
npm run sfx                     # → public/audio/f1_sfx.m4a: the song + start-light effects
npm test                        # data integrity, schedule, timeline
npm run dev                     # real-time preview with audio (?bar=40 to jump)

npm run stills -- --bars 7.6,38.6,59.6,69.6 --w 1920 --h 1080
npm run render -- --workers 3 --msaa 4                  # full 1080p30 render, with the effects
npm run render -- --audio public/audio/f1.m4a --out out/F1_MV_2026_1080p_music_only.mp4 --no-build   # music only: re-muxes, no re-render
analysis/.venv/bin/python analysis/verify_av.py out/F1_MV_2026_1080p.mp4
```

**After the next race:**
1. Append its classification to `results.json`.
2. Update `officialStandings`, `afterRound` and `remaining` in `season.json`, and set `championDecided` once settled.
3. Give the new round a slot in `schedule.ts`.

`npm test` will refuse data that doesn't add up.

## Photographs

Real photos come from [Wikimedia Commons](https://commons.wikimedia.org). Only files Commons marks as CC0, public domain, CC BY or CC BY-SA are used, and each is credited on screen while it is shown.

- **Behind the board:** each round's venue, from that 2026 weekend wherever Commons has it, and often showing the race winner's car (Antonelli at Suzuka, Leclerc at Silverstone, Norris at Zandvoort…). It dissolves in on the round's downbeat and is softened, darkened and graded so the numbers always read.
- **Winner card:** the winner of each Grand Prix and sprint, under the weekend's classification, in a photo of their own: 24 events, 24 different photos. For 10 events (Australia, both Chinese races, Japan, Austria, both Silverstone races, both Zandvoort races, and the Bahrain GP) the photo is from that very weekend. For the other 14, Commons has no free photo of the winner there yet, so the card shows the winner at another 2026 event, and its caption says which.
- **P2 fight:** a portrait of each of the four contenders, in their blocks and at the heads of the points chart.
- **Finale venue:** Yas Marina under lights, from "today" to the gold ending.

Who a photo shows comes from its Commons title, description and categories. Captions state where and when each photo was taken.

[`analysis/photos.select.json`](analysis/photos.select.json) is the curated list. `analysis/fetch_commons.py` checks each file's licence against Commons metadata, downloads a resized copy, and writes the manifest and [`CREDITS.md`](CREDITS.md). `npm test` checks that every photo has an accepted licence, an author, a source page and a credits entry. It also checks that every race winner and every P2 contender has a photo.

**Licence of the video:** some photos are CC BY-SA, so the rendered video is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The code is unaffected.

## Sound effects

The countdown's sound is mixed onto the song by [`analysis/mix_sfx.py`](analysis/mix_sfx.py):

- **The F1 start-light tone on each lamp.** The sound heard as each of F1's five start lights comes on: a short 500 Hz beep over a deep thud near 53 Hz, dry and mono, about half a second long. It's synthesised here. Its pitch, glide, partial levels and envelope were measured from a reference clip of the start-light sound, which is neither used nor included. Against that clip, the thud's envelope correlates 0.93 and the beep's 0.99, and the energy in each band matches to within a few percent.
- **The hold.** Nothing is added between the fifth lamp and lights out, as at a real start; the song carries the tension for a bar.
- **The launch.** At lights out a real Formula 1 car pulls away: a [Ferrari F60 (2009) at the Goodwood Festival of Speed 2010](https://commons.wikimedia.org/wiki/File:Ferrari_F60_(2009).ogg), recorded by Edvvc (CC BY-SA 3.0). It's trimmed to the launch, high-passed at 120 Hz so the song's bass drop keeps the low end, and faded out into the verse. The recording is credited on screen while it plays and on the closing card.

**The song is never processed:** no ducking, no limiter, no EQ. The effects are only added on top. Where they play, the mix peaks at −3.7 dBFS, well clear of clipping.

**Sync comes from the picture.** The cue bars live in [`src/data/sfx.json`](src/data/sfx.json), which the video's gantry also reads. Each tone starts on the first frame its lamp is lit, and the launch on the first dark frame.

`verify_av.py` checks this from the rendered file:
- it reads the lamps from the frames and finds the tones (by their 500 Hz beep) and the launch in the audio;
- it measures that the song outside the effects matches the original, up to the one re-encode needed to mix (residual about 32 dB below the music);
- for a music-only cut, it confirms the soundtrack is the source stream, byte for byte.

## Brand marks

The F1 logo sits in the header and on the title card, and every driver row carries a team tile. The marks are drawn as vectors from [simple-icons](https://simpleicons.org) 16.36.0, whose SVG path data is CC0. The marks themselves remain trademarks of their owners and appear here only to identify each team. That set covers F1, Ferrari, McLaren, Red Bull, Aston Martin, Audi and Cadillac. Mercedes, Williams, Haas, Alpine and Racing Bulls aren't in it, so their tiles show a short code (MER, WIL, HAA, ALP, RB) rather than a borrowed or non-free logo. Stand-in rounds show the team the driver raced for: Lawson carries the Red Bull mark at Zandvoort, Monza and Madrid. `tests/assets.test.ts` checks that every team, stand-in teams included, has a mark or a code.

*Unofficial fan work, not affiliated with or endorsed by Formula 1, the FIA or any team. Logos and trademarks belong to their owners and are used for identification only.*
