# iOS development & data automation

I build iOS apps in Swift and automation tools in Python. I test what happens when a worker crashes, a request arrives twice or a game resumes halfway through a move.

## [Replay Lab](https://github.com/artemoffM8/automation-portfolio/tree/main/replay) · Python & SQLite

**One booking, 100 deliveries.** The worker saves an appointment and dies before it can reply. What happens when the same request comes back?

[![Replay Lab. After losing the first response, plain inserts store 100 bookings. A unique event ID leaves one.](https://raw.githubusercontent.com/artemoffM8/automation-portfolio/main/replay/comparison.svg)](https://github.com/artemoffM8/automation-portfolio/tree/main/replay)

[Replay the experiment](https://artemoffm8.github.io/automation-portfolio/replay/?lang=en) · [На русском](https://artemoffm8.github.io/automation-portfolio/replay/?lang=ru) · [Python source](https://github.com/artemoffM8/automation-portfolio/blob/main/replay/replay.py) · [Crash and concurrency tests](https://github.com/artemoffM8/automation-portfolio/blob/main/replay/test_replay.py)

## [NAMI](https://github.com/artemoffM8/nami) · Sudoku for iOS

<p align="center">
  <a href="https://github.com/artemoffM8/nami"><img src="https://raw.githubusercontent.com/artemoffM8/nami/main/docs/screenshots/02-board.png" width="27%" alt="NAMI puzzle board"></a>
  &nbsp;
  <a href="https://github.com/artemoffM8/nami"><img src="https://raw.githubusercontent.com/artemoffM8/nami/main/docs/screenshots/03-hint.png" width="27%" alt="A hint explaining the next deduction"></a>
  &nbsp;
  <a href="https://github.com/artemoffM8/nami"><img src="https://raw.githubusercontent.com/artemoffM8/nami/main/docs/screenshots/05-drill.png" width="27%" alt="Practice drill for a solving technique"></a>
</p>

One solver uses **21 techniques** to rate puzzles, explain hints and create practice drills. The app records each move in a journal so it can reconstruct the board, notes and score together.

[Engineering case study](https://github.com/artemoffM8/nami/blob/main/docs/ENGINEERING_CASE_STUDY.md) · [Replay tests](https://github.com/artemoffM8/nami/blob/main/Packages/NamiDomain/Tests/NamiDomainTests/SessionJournalTests.swift#L259) · [Solver tests](https://github.com/artemoffM8/nami/blob/main/Packages/NamiDomain/Tests/NamiDomainTests/SolverRegressionTests.swift)

## [Automation portfolio](https://artemoffm8.github.io/automation-portfolio/?lang=en) · Six interactive demos

Try these examples with fictional data in your browser. Each one shows what the workflow does when something goes wrong.

| Try it | What to check |
| --- | --- |
| [Replay a booking](https://artemoffm8.github.io/automation-portfolio/?lang=en#demo-telegram) | Confirm an appointment and resend the event. The record count should stay at one. |
| [Check an invoice](https://artemoffm8.github.io/automation-portfolio/?lang=en#demo-invoice) | Find the $5 difference on invoice A-102 and correct the total. |
| [Clean a directory](https://artemoffm8.github.io/automation-portfolio/?lang=en#demo-excel) | Change a phone number to see which records need human review. |

[All six demos](https://artemoffm8.github.io/automation-portfolio/?lang=en) · [Демо на русском](https://artemoffm8.github.io/automation-portfolio/?lang=ru) · [Source and sample files](https://github.com/artemoffM8/automation-portfolio)

**Working together** · [Ask a public question](https://github.com/artemoffM8/automation-portfolio/issues/new) or contact me through the platform where we met. Please keep client data and credentials private.
