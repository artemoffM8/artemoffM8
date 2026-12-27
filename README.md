# Software Engineer · Swift & Python

I build apps for Mac and iPhone in Swift. My Python experiments explore how software recovers from crashes and handles duplicate requests.

**[Résumé · PDF](https://github.com/artemoffM8/automation-portfolio/blob/main/engineering/artemoffM8-Resume.pdf)** · [Portfolio](https://artemoffm8.github.io/automation-portfolio/engineering/) · [На русском](https://artemoffm8.github.io/automation-portfolio/engineering/ru.html) · [Automation demos](https://artemoffm8.github.io/automation-portfolio/?lang=en)

## [Avenue Cinematic Studio](https://github.com/artemoffM8/Avenue-Cinematic-Studio) · macOS

Turn a GPS track into a mountain film. In my fork of [Vincent Neo’s Avenue](https://github.com/vincentneo/Avenue-GPX-Viewer), I built a **Metal** terrain renderer, a camera keyframe editor and a **4K** export pipeline with **AVFoundation**.

<a href="https://github.com/artemoffM8/Avenue-Cinematic-Studio/releases/tag/studio-preview-1">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/artemoffM8/artemoffM8/main/assets/mont-blanc-still.webp">
    <img src="https://raw.githubusercontent.com/artemoffM8/artemoffM8/main/assets/mont-blanc.webp" width="988" alt="Three views of the Tour du Mont Blanc. A flight over the ridges, a moving trail marker with live elevation and a sunset shot with camera keyframes.">
  </picture>
</a>

<sub>Tour du Mont Blanc · 43.88 km · Route © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a> via TrekTMB · EU-DEM · NASA SRTM · <a href="https://github.com/artemoffM8/Avenue-Cinematic-Studio/blob/master/Demo/SOURCES.md">Credits</a></sub>

**[Download Alpenglow · 4K MP4 · 15 s](https://github.com/artemoffM8/Avenue-Cinematic-Studio/releases/download/studio-preview-1/Alpenglow-Sound-4K.mp4)** · [All three films](https://github.com/artemoffM8/Avenue-Cinematic-Studio/releases/tag/studio-preview-1) · [Metal shader](https://github.com/artemoffM8/Avenue-Cinematic-Studio/blob/master/Avenue/Terrain.metal) · [52 tests passed](https://github.com/artemoffM8/Avenue-Cinematic-Studio/actions/runs/51887960051)

**Does the camera stay on beat?** Across two exported films, all 11 interior camera keyframes landed within **15 ms** of their target beats. [How I checked the timing](https://github.com/artemoffM8/Avenue-Cinematic-Studio/blob/master/Docs/Engineering.md#verification)

## [NAMI](https://github.com/artemoffM8/nami) · iOS app

A Sudoku tutor built with SwiftUI and SwiftData. One solver uses **21 techniques** to rate 345 puzzles and explain the next move.

<p>
  <a href="https://github.com/artemoffM8/nami"><img src="https://raw.githubusercontent.com/artemoffM8/nami/main/docs/screenshots/02-board.png" width="17%" alt="NAMI puzzle board"></a>
  &nbsp;
  <a href="https://github.com/artemoffM8/nami"><img src="https://raw.githubusercontent.com/artemoffM8/nami/main/docs/screenshots/03-hint.png" width="17%" alt="A hint explaining the next deduction"></a>
  &nbsp;
  <a href="https://github.com/artemoffM8/nami"><img src="https://raw.githubusercontent.com/artemoffM8/nami/main/docs/screenshots/05-drill.png" width="17%" alt="Practice drill for a solving technique"></a>
</p>

**What happens after an interruption?** A move can change the board, clear notes and earn points. I grouped these events into one command so replay can restore a consistent game. The two Swift packages have [176 tests](https://github.com/artemoffM8/nami#run-the-checks).

[Engineering notes](https://github.com/artemoffM8/nami/blob/main/docs/ENGINEERING_CASE_STUDY.md) · [Replay test](https://github.com/artemoffM8/nami/blob/main/Packages/NamiDomain/Tests/NamiDomainTests/SessionJournalTests.swift#L259) · [Русское описание](https://github.com/artemoffM8/nami/blob/main/README.ru.md)

## [ORBIT Observatory](https://github.com/artemoffM8/ORBIT-Observatory) · macOS preview

Draw the path of a light you saw in the night sky and see which satellites fit. Built with **SwiftUI**, **Metal** and the **SGP4** orbit model. The app also plans an observing night and replays 24 hours of 1,536 satellites offline.

<a href="https://github.com/artemoffM8/ORBIT-Observatory">
  <img src="https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/main/images/observatory.jpg" width="988" alt="ORBIT Observatory showing a predicted satellite transit across the Moon above the mountains of Chamonix, with a timeline of the night">
</a>

<sub>Simulation · Orbital data from USSPACECOM / Space-Track.org via CelesTrak · Lunar maps from NASA GSFC and Arizona State University · <a href="https://github.com/artemoffM8/ORBIT-Observatory/blob/main/credits/Credits.txt">Credits</a></sub>

**How often is the match right?** In 1,295 synthetic traces, the correct satellite ranked first **1,267 times**. With that satellite removed from the catalog, 12 traces still got a strong but wrong match. [How I tested it and the known limits](https://github.com/artemoffM8/ORBIT-Observatory/blob/main/docs/verification.md)

[Watch the film · 24 s](https://github.com/artemoffM8/ORBIT-Observatory/releases/download/v1.0.0/ORBIT-Observatory.mp4) · [Mac preview](https://github.com/artemoffM8/ORBIT-Observatory/releases/tag/v1.0.0) (not notarized) · [First night guide](https://github.com/artemoffM8/ORBIT-Observatory/blob/main/docs/first-night.md). The app source is private.

## [Replay Lab](https://github.com/artemoffM8/automation-portfolio/tree/main/replay) · Python & SQLite

A worker saves an appointment and exits before replying. I sent the same fictional request 100 times. Plain inserts left **100 rows**. A unique event ID left **one**. A separate test exercises 12 concurrent writers.

[Run it locally](https://github.com/artemoffM8/automation-portfolio/tree/main/replay#run-it-locally) · [Test cases](https://github.com/artemoffM8/automation-portfolio/blob/main/replay/test_replay.py) · [Interactive replay](https://artemoffm8.github.io/automation-portfolio/replay/?lang=en) · [На русском](https://artemoffm8.github.io/automation-portfolio/replay/?lang=ru)

## [AI Radar](https://artemoffm8.github.io/ai-radar/) · Python, live

A page that follows stars and stable releases for 12 AI and developer projects, plus new models and price changes on OpenRouter. One Python program using only the standard library collects the data **every six hours** and publishes it to GitHub Pages. When a source is down, the page keeps the last known numbers with their date.

[Open the live page](https://artemoffm8.github.io/ai-radar/) (in Russian) · [Source code](https://github.com/artemoffM8/ai-radar) · [Offline tests](https://github.com/artemoffM8/ai-radar#run-the-tests) · [Update history](https://github.com/artemoffM8/ai-radar/commits/gh-pages/)

## Evaluation and data checks

Two standalone Python exercises use synthetic inputs. Neither runs a live model.

| Project | Question | Walkthrough |
| --- | --- | --- |
| [Agent Reliability Lab](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/agent-lab) | Can a different task mix reverse the ranking of two agents? | [English](https://artemoffm8.github.io/automation-portfolio/showcase/agent-lab/?lang=en) · [Русский](https://github.com/artemoffM8/automation-portfolio/blob/main/showcase/agent-lab/README.ru.md) |
| [JARVIS](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/jarvis) | When should an assistant ask a question or withhold a draft? | [English](https://artemoffm8.github.io/automation-portfolio/showcase/jarvis/?lang=en&case=ambiguous) · [Русский](https://github.com/artemoffM8/automation-portfolio/blob/main/showcase/jarvis/README.ru.md) |

[Six automation demos](https://github.com/artemoffM8/automation-portfolio#six-browser-demos) cover invoice checks, duplicate records, booking retries and CRM validation.

**Contact** · [Ask a public project question](https://github.com/artemoffM8/automation-portfolio/issues/new). For private inquiries, use the platform where we met.
