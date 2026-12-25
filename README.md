# Software Engineer · Python & Swift

I build iOS apps and Python tools. I test how they recover from crashes, handle duplicate requests and catch conflicting data.

**[Résumé · PDF](https://github.com/artemoffM8/automation-portfolio/blob/main/engineering/artemoffM8-Resume.pdf)** · [Portfolio](https://artemoffm8.github.io/automation-portfolio/engineering/) · [На русском](https://artemoffm8.github.io/automation-portfolio/engineering/ru.html) · [Automation demos](https://artemoffm8.github.io/automation-portfolio/?lang=en)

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

## Evaluation and data checks

Two standalone Python exercises use synthetic inputs. Neither runs a live model.

| Project | Question | Walkthrough |
| --- | --- | --- |
| [Agent Reliability Lab](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/agent-lab) | Can a different task mix reverse the ranking of two agents? | [English](https://artemoffm8.github.io/automation-portfolio/showcase/agent-lab/?lang=en) · [Русский](https://github.com/artemoffM8/automation-portfolio/blob/main/showcase/agent-lab/README.ru.md) |
| [JARVIS](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/jarvis) | When should an assistant ask a question or withhold a draft? | [English](https://artemoffm8.github.io/automation-portfolio/showcase/jarvis/?lang=en&case=ambiguous) · [Русский](https://github.com/artemoffM8/automation-portfolio/blob/main/showcase/jarvis/README.ru.md) |

[Six automation demos](https://github.com/artemoffM8/automation-portfolio#six-browser-demos) cover invoice checks, duplicate records, booking retries and CRM validation.

**Contact** · [Ask a public project question](https://github.com/artemoffM8/automation-portfolio/issues/new). For private inquiries, use the platform where we met.
