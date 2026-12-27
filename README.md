# Software Engineer · Swift & Python

I build apps for Mac and iPhone in Swift. My Python experiments explore how software recovers from crashes and handles duplicate requests.

**[Résumé · PDF](https://github.com/artemoffM8/automation-portfolio/blob/main/engineering/artemoffM8-Resume.pdf)** · [Portfolio](https://artemoffm8.github.io/automation-portfolio/engineering/) · [На русском](https://artemoffm8.github.io/automation-portfolio/engineering/ru.html) · [Automation demos](https://artemoffm8.github.io/automation-portfolio/?lang=en)

## [ORBIT Observatory 1.3.0](https://github.com/artemoffM8/ORBIT-Observatory) · SwiftUI & Metal

**What just flew by?** Draw the path of a light across the sky. Rewind finds likely satellites, lets you follow one into orbit and brings you back to your sketch. The Mac app now predicts crossings of the Sun and works in English and Russian.

**[Get the Mac preview · 1.3.0](https://github.com/artemoffM8/ORBIT-Observatory/releases/tag/v1.3.0)** · [Explore four screenshots](https://artemoffm8.github.io/automation-portfolio/engineering/#orbit-gallery) · [Watch the 24-second film · v1.0](https://github.com/artemoffM8/ORBIT-Observatory/releases/download/v1.0.0/ORBIT-Observatory.mp4) · [First night guide](https://github.com/artemoffM8/ORBIT-Observatory/blob/main/docs/first-night.md)

<a href="https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/v1.3.0/images/solar-transit.jpg"><img src="https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/v1.3.0/images/solar-transit.jpg" width="49%" alt="SENTINEL-3A crosses the Sun in a simulated 3.54-second transit. The app shows an eye safety warning."></a>
<a href="https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/v1.3.0/images/observatory.jpg"><img src="https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/v1.3.0/images/observatory.jpg" width="49%" alt="A simulated 1.61-second crossing of the Moon by STARLINK-3270 above Chamonix, alongside the night planner."></a>

<sub>Simulations over Chamonix · Sun, 3.54 s · Moon, 1.61 s · <a href="https://github.com/artemoffM8/ORBIT-Observatory/blob/main/credits/Credits.txt">Data and image credits</a></sub>

**How did I check the timing?** I reran the solar transit calculation in Python with Skyfield and JPL DE421. Both models found the same 12 crossings in the CelesTrak Active subset over Chamonix. Their midpoint times agreed within **0.1 seconds**. [Verification report · 119 XCTest cases passed](https://github.com/artemoffM8/ORBIT-Observatory/blob/main/docs/verification.md#transits-and-eclipses)

<sub>Apple silicon · macOS 14+ · Ad hoc signed, no Apple notarization. The app source is private. OrbitTrace is open source.</sub>

## [OrbitTrace](https://github.com/artemoffM8/OrbitTrace) · Swift & C++

I extracted Rewind’s offline search into a Swift package. It compares 17 points along your sketch with predicted paths, so the speed of your pen doesn’t affect the result.

**[Try a match in the browser](https://artemoffm8.github.io/automation-portfolio/engineering/#orbittrace)** · [Read the matcher](https://github.com/artemoffM8/OrbitTrace/blob/main/Sources/OrbitTrace/TraceMatcher.swift#L35) · [Run the benchmark](https://github.com/artemoffM8/OrbitTrace#try-it) · [Check the geometry](https://github.com/artemoffM8/OrbitTrace#independent-geometry-check)

<a href="https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/v1.3.0/images/rewind.jpg"><img src="https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/v1.3.0/images/rewind.jpg" width="49%" alt="Rewind matches a sketched arc to the ISS with Crew Dragon 13 docked."></a>
<a href="https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/v1.3.0/images/in-orbit.jpg"><img src="https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/v1.3.0/images/in-orbit.jpg" width="49%" alt="Following the same ISS pass into orbit above the sunlit edge of Earth."></a>

<sub>One point of light, two catalog entries · <a href="https://github.com/artemoffM8/ORBIT-Observatory#one-line-in-the-sky-two-catalog-entries">Why the ISS and Crew Dragon appear together</a></sub>

**What if the right satellite is missing?** With an estimated duration, the right satellite ranked first on **1,267 of 1,295 simulated tracks**. Removing the target produced 12 strong false matches. An independent start time accurate to ±2 seconds cut that to 8. On a separate Skyfield sample, the count fell from 5 to 1. [Results and limits of the simulation](https://github.com/artemoffM8/OrbitTrace#independent-sample-and-timing-evidence)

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
