# Creative brief: "F1" · the 2026 championship, race by race

## The assignment

This is a music video for **"F1"**, an instrumental track, about the 2026 Formula 1 season. The focus is the fight for second place, now that the title is all but gone.

### Revision 2: what changed and why

The first cut was a cinematic 3D race: an imagined Abu Dhabi decider. Review found three problems:

1. **Geometry bugs.** Cars clipped through walls. A section of track ran inside one of the hotel buildings, and cars passed through each other in the photo finish.
2. **Beat-synced camera shake.** It was distracting and fought the picture.
3. **Wrong subject.** The real goal was to **follow every driver's score in every race of 2026**.

So the video became a **dynamic leaderboard**: a bar-chart race of the whole drivers' championship, every driver who has raced (24 after Mexico City), re-ranking round by round to the music.
- There is no 3D camera. That removes both the clipping and the shake.
- Nothing pulses on the beat. The music lands through *when* things change: every round starts on a downbeat, then eases.

### Revision 3: real photographs and brand marks

The leaderboard was purely typographic. Revision 3 adds real-world material without giving up legibility or the no-shake rule:

- **Brand marks.** The F1 logo and team marks (simple-icons, CC0 path data) identify every row. Teams without a free mark show a short code instead.
- **Photographs** from Wikimedia Commons, free licences only, each credited on screen while it is shown:
  - **Behind the board:** each round's own venue. Where Commons has it, the photo is from that 2026 weekend and shows the race winner's car: Antonelli at Suzuka and in Shanghai, Russell at the Red Bull Ring, Leclerc at Silverstone, Norris at Zandvoort, Verstappen in the Bahrain GP. Otherwise it is a captioned photo of the circuit from an earlier year. The photo dissolves in on the round's downbeat (an ease-out, so the biggest change lands on the beat) and only pushes in very slowly. It is blurred, darkened and graded toward the board's palette, so it reads as atmosphere and never competes with a number.
  - **The winner card:** under the weekend's classification, the winner's photo and name.
  - **The fight for P2:** a portrait in each of the four contenders' blocks.
  - **The finale venue:** Yas Marina under lights, from the "today" hold onward, turning gold for the ending. That's where P2 will be decided.
- **Honest captions.** Who or what a photo shows comes from its Commons metadata. Captions say where and when it was taken, for example "Hamilton · 2025 Japanese GP" for the one contender without a 2026 portrait on Commons.

### Revision 4: the cold open, the winners, the chart

- **A cold open worthy of lights out.** Bars 1–5 used to fill in a table. Now they build to a start: the F1 mark, real photos on the downbeats, a gantry lighting up at the real one-per-second cadence, the grid. The lights go out on the bass drop, and the grid launches into the championship table. It's still one event per beat and nothing shakes.
- **The winner, at that race.** The bottom-right card used one fixed photo per driver, so Antonelli's 10 wins showed the same shot 10 times. Every event now has its own photo, 24 in all. Ten are the winner at that very weekend: the Australian podium, Antonelli celebrating on his car in Shanghai, Russell's sprint-winner interview at Zandvoort, and others. Where Commons has nothing yet, it is the winner at another 2026 race, and the caption says so.
- **2:25–2:59 as a chart.** The fight for P2 is easier to feel as lines than as bars: four drivers trading places all season, 16 points apart after Mexico City.

### Revision 5: Mexico City

Round 19 decided the title. Verstappen won, Hamilton was second and Antonelli's third place made him champion with four races to spare. The round takes bars 56–58 (Austin gives up a bar), a gold card marks the clinch, and everything downstream recomputes from the data: the fight for second is now Verstappen, Hamilton, Russell and Leclerc, 16 points apart.

## What the music says

Measured by `analysis/analyze_audio.py`:

- **Tempo:** 110 BPM, 4/4. One bar = 2.1818 s.
- **Key:** D minor, turning to D major in the outro.
- **Shape:** a swell, a bass verse, two full-energy hooks, a three-bar dip between them, then a long, sparse breakdown that never returns to full energy, and a fade.

The season has a strikingly similar shape. It started fast, paused for the summer, and arrived at a tense, unresolved now.

### Revision 6: the sound of the start

The countdown was silent. Now each lamp comes on with the F1 start-light tone, a short 500 Hz beep over a deep thud, and at lights out a real F1 car launches on the bass drop: a Ferrari F60 recorded at Goodwood, from Wikimedia Commons, credited on screen. The launch is high-passed so the song's own drop keeps the low end. The song is not processed at all; the effects are added on top, each starting on the frame its cue appears.

A first version used a generic high beep (1.2 kHz) that sounded nothing like the start-light sound, so it was rebuilt from measurements of the real one.

### Revision 7: up to Las Vegas

Rounds 20 and 21 are in: Norris won in São Paulo, Verstappen in Las Vegas. To fit them before the "today" hold, Grands Prix after the summer break take 1.5 bars instead of 2. Mexico City keeps 2 for the title card, and so does Las Vegas, the newest round. That still leaves about a second and a half to read each settled table.

Two corrections came with the update. Mexico City's classification changed after post-race penalties for Gasly and Colapinto, so its points now go to Lawson, Bortoleto, Hadjar and Hirakawa. Haas replaced Ocon with Rafael Câmara, so the table has 25 rows. The fight for second has a new shape: Verstappen 304, then Hamilton 267, Russell 264 and Norris 264, with 50 points left. Leclerc, on 250, can no longer reach second, so Norris takes his line in the chart.

The new photos are a 2022 race-weekend aerial of Interlagos and, on the winner cards, Norris celebrating his Zandvoort win and Verstappen in Austria, captioned as such. Commons has no free photo from either race yet. It also has no usable photo of the Las Vegas circuit, only track maps and close-ups of cars, so that round plays over the plain backdrop instead of borrowing another venue.

### Revision 8: final results

The season is over, and the question the video was built around has its answer. Antonelli won in Qatar and Verstappen in Abu Dhabi. Verstappen finished second on 341, 47 points clear of Russell. He made it safe in Qatar: 316 to Russell's 282, with 25 points left. The ending now resolves it. A question mark lands where it always did, gives way to **VERSTAPPEN**, and underneath sit his total, his margin and where he secured it. Every part of that line comes from the data.

Two more rounds fit by quickening the run after the summer break to 1.25–1.5 bars a round. Mexico City and Abu Dhabi keep 2 bars each and start on downbeats. The "today" hold becomes a two-bar **final** hold with the top three. The P2 chart replays all 29 events a little faster, so the finish still has time to read. Its four lines are now Verstappen, Russell, Norris and Hamilton, places 2–5 in the final table.

Qatar's backdrop is the Lusail circuit's own gantry at night (a 2013 photo). Abu Dhabi's is the Yas Marina night shot that already closed the video, so that last shot now carries on from the final round into the ending. Commons still has no free photo from these races. The winner cards show Antonelli at Monza and Verstappen in Melbourne practice, captioned as such.

## Structure: the season mapped onto the song

| Bars | Song | Leaderboard |
|---|---|---|
| 1–5 | Swell | **Cold open.** The F1 mark catches a light sweep. Real photos cut in on the downbeats (the Baku start, the Miami grid, Yas Marina at night) while the season's facts land. A full-width start-light gantry fills one pod per half bar from bar 3, the real one-per-second cadence. In bar 5 every driver lines up on the grid under five red lights. Each lamp comes on with the F1 start-light tone |
| 6 | Bass drop | **Lights out.** The lamps cut on the downbeat, a real F1 car launches on the drop, and each grid slot launches into its row of the table. **Round 1, Australia** |
| 6–36 | Verse → Hook 1 | Rounds 1–11 with their sprints. A Grand Prix takes 2–3 bars, a sprint 1. Bars grow first, then rows re-sort |
| 36–40 | **The dip** | **Summer break.** The table holds; Grand Prix wins so far; Antonelli leads by 50 |
| 40–59 | Hook 2 | Rounds 12–23: Zandvoort to Abu Dhabi, including the Bahrain GP held at Sepang, 1.25–1.5 bars a round. In Mexico City (bars 51–53) a gold card marks the moment Antonelli clinches the title; from there his row is tagged CHAMPION. Qatar (55.5) settles P2; Abu Dhabi (57) ends the season |
| 59–61 | Hook 2 end | **Final.** Antonelli is champion; Verstappen's P2 is bracketed: +47 points, secured in Qatar. The final top three are listed |
| 61–67 | Breakdown | **The fight for P2.** Verstappen, Russell, Norris and Hamilton, each with a strip of every score they made this season |
| 67–83 | Breakdown | **Cumulative points, replayed.** The strips become four racing lines; the season replays one event every half bar or a little less, with portraits and live totals at the heads and gold dots for wins. On each bass pulse (67, 71, 75, 79) a card brings one driver forward. Once the last event is in (bar 80.5) the view closes in on the finish: 341 · 294 · 284 · 283, Verstappen second by 47 |
| 83–end | D-major outro | The final table. The background warms to gold. **P2 — ?** resolves to **P2 — VERSTAPPEN**. Title card |

## Data

The data is the point of this video, so it has to be right.

- `src/data/results.json` holds every points-scoring classification of 2026: **18 Grands Prix and 6 sprints**, with sources listed per event.
- Each event was cross-checked between at least two outlets: formula1.com, motorsport.com, crash.net, GPFans, RaceFans, Sky Sports, ESPN and Formula1points.

Integrity, enforced by `tests/results.test.ts`:
- Each of the 24 drivers' summed points equals the official standings after the Mexico City GP.
- The Singapore checkpoint matches for the top six.
- The Mercedes, Ferrari, McLaren and Red Bull constructor totals match, with Lawson's stand-in points counted to Red Bull.
- Every event awards exactly 25-18-15-12-10-8-6-4-2-1 (races) or 8-7-6-5-4-3-2-1 (sprints).
- The final order matches the official table, including the three-way countback on 7 points (Ocon, Alonso, Sainz).

Facts this work surfaced and corrected:
- **2026 has 23 rounds, not 22.** The Bahrain GP was re-run at Sepang, Malaysia, on 4 October as Round 16. Austin was Round 18. The first cut's "Round 17 of 22" was wrong.
- **Stand-ins.** Isack Hadjar missed Zandvoort, Monza and Madrid with a wrist injury. Liam Lawson drove for Red Bull and reserve Yuki Tsunoda took the Racing Bulls seat. Tsunoda's point at Monza is why he appears; Ryo Hirakawa, who replaced Esteban Ocon at Haas in Mexico City, makes 24.
- **Mexico City.** Oscar Piastri crossed the line seventh, but a 10-second penalty for the collision with Arvid Lindblad dropped him to 15th. The data uses the final, post-penalty classification.

## Visual system

- **One table, always legible.** Each row has rank, team chip, car number, surname, the bar on a shared points axis, a count-up total, this round's **+N** chip, and ▲/▼ rank changes. The right-hand panel lists the weekend's points scorers in finishing order. Sprints carry a gold SPRINT tag.
- **Team colours** are team-inspired, chosen so that neighbouring bars stay distinguishable.
- **Calm motion.** Points ease up over the first part of a round, then rows glide to their new places, softening as they pass. Labels never fight.
- **Background.** Out-of-focus floodlight bokeh drifting slowly, a pure function of time, turning gold for the D-major ending. During the season it sits under the round's photograph.
- **Credits on screen.** Each photo's caption, author and licence are shown while it is visible, and all of them appear together on the closing card. The full list is in [`CREDITS.md`](../CREDITS.md).
- **Typography.** Titillium Web for names, JetBrains Mono for numbers and data, and Big Shoulders Display for big numerals.
