# Swift apps and Python automation

**What was that light crossing the sky?** I built [ORBIT Observatory](https://github.com/artemoffM8/ORBIT-Observatory) for Mac. Sketch the path you saw. [OrbitTrace’s Swift code](https://github.com/artemoffM8/OrbitTrace/blob/74d38c028d1f9d31637b93bfd0ace38511294046/Sources/OrbitTrace/TraceMatcher.swift#L33-L56) ranks the most likely satellites.

I automate spreadsheet checks in Python. Try two browser demos with sample data — [find duplicates in Excel](https://artemoffm8.github.io/automation-portfolio/?lang=en#demo-excel) or [check an invoice total](https://artemoffm8.github.io/automation-portfolio/?lang=en#demo-invoice). Can you spot the $5 discrepancy on invoice A-102?

[Résumé PDF](https://artemoffm8.github.io/automation-portfolio/engineering/artemoffM8-Resume.pdf?v=orbit140-21) · [Portfolio](https://artemoffm8.github.io/automation-portfolio/engineering/) · [На русском](https://artemoffm8.github.io/automation-portfolio/engineering/ru.html) · [Project brief template](https://artemoffm8.github.io/automation-portfolio/?lang=en#contact)

[![ORBIT simulates STARLINK-3270 crossing the Moon in 1.61 seconds above Chamonix. The sky chart traces its path.](https://raw.githubusercontent.com/artemoffM8/ORBIT-Observatory/v1.4.0/images/panorama.png)](https://github.com/artemoffM8/ORBIT-Observatory/releases/tag/v1.4.0)

<sub>ORBIT · Simulated lunar transit over Chamonix · <a href="https://github.com/artemoffM8/ORBIT-Observatory/blob/v1.4.0/credits/Credits.txt">Credits</a> · <a href="https://github.com/artemoffM8/ORBIT-Observatory/blob/v1.4.0/docs/verification.md#other-checks">Build verification</a></sub>

## When the satellite is missing

ORBIT is a closed-source SwiftUI and Metal app. I published its search engine as [OrbitTrace](https://github.com/artemoffM8/OrbitTrace). It samples 17 points at equal angular intervals along your sketch. Drawing speed doesn’t affect the comparison.

I tested [822 simulated tracks](https://github.com/artemoffM8/OrbitTrace#independent-sample-and-timing-evidence) with the true satellite removed. Adding a start time accurate to within two seconds cut strong false matches from five to one. These simulations don’t measure accuracy on real sightings.

## When a booking gets retried

A worker saves a booking and crashes before replying. In [Replay Lab](https://github.com/artemoffM8/automation-portfolio/tree/main/replay#run-it-locally), I used Python to deliver the same fictional request 100 times. Plain inserts created 100 rows. With a unique event ID, SQLite kept one.

## Working together

If we met on a freelance platform, send me a private message there for a quote. Include the file formats, row count and desired output. For general questions, [open a public issue](https://github.com/artemoffM8/automation-portfolio/issues/new). Leave out client files, credentials and personal details.
