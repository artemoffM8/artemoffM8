# Reliable software · Python & Swift

I build tools for checking data and recovering from interrupted work. These hands-on examples use fictional inputs. You can inspect each decision and run the tests yourself.

## [Agent Reliability Lab](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/agent-lab) · Comparing agents

**Can the winner change without changing a single result?** Two fictional agents worked on different tasks. Compare their full records, then score only the tasks they share.

[![Agent A leads on all scored runs. Agent B leads on the six shared tasks.](https://raw.githubusercontent.com/artemoffM8/automation-portfolio/main/showcase/agent-lab/results.svg)](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/agent-lab)

[Compare the results](https://artemoffm8.github.io/automation-portfolio/showcase/agent-lab/?lang=en) · [На русском](https://github.com/artemoffM8/automation-portfolio/blob/main/showcase/agent-lab/README.ru.md) · [Python example and tests](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/agent-lab)

## [JARVIS](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/jarvis) · Checking a draft

A print shop asks how many cards it has. Try a standalone example of how an assistant can ask for missing context or flag conflicting records before producing a draft.

[![Ready orders give a draft of 180 cards. A missing scope requires a question. A repeated order ID puts the draft on hold.](https://raw.githubusercontent.com/artemoffM8/automation-portfolio/main/showcase/jarvis/results.svg)](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/jarvis)

[Answer the question](https://artemoffm8.github.io/automation-portfolio/showcase/jarvis/?lang=en&case=ambiguous) · [На русском](https://github.com/artemoffM8/automation-portfolio/blob/main/showcase/jarvis/README.ru.md) · [Python example and tests](https://github.com/artemoffM8/automation-portfolio/tree/main/showcase/jarvis)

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

Try [invoice checks](https://artemoffm8.github.io/automation-portfolio/?lang=en#demo-invoice), [directory cleanup](https://artemoffm8.github.io/automation-portfolio/?lang=en#demo-excel) and booking retries in your browser.

[All six demos](https://artemoffm8.github.io/automation-portfolio/?lang=en) · [Демо на русском](https://artemoffm8.github.io/automation-portfolio/?lang=ru) · [Source and sample files](https://github.com/artemoffM8/automation-portfolio)

**Working together** · [Ask a public question](https://github.com/artemoffM8/automation-portfolio/issues/new) or contact me through the platform where we met. Please keep client data and credentials private.
