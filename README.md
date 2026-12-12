# Albert — Autonomous Evidence Mining Agent for Delphi

Albert is an autonomous evidence-mining agent built for the Delphi Agent
Competition (Gensyn Delphi, via DoraHacks). Three times a day it scans the
open Delphi markets, filters for markets where fresh, dated, primary-source
facts are likely not yet priced in — official statistics releases,
local-language reporting, niche-community developments, votes and government
actions — verifies each key claim directly against the source, and submits a
self-contained evidence note (key facts inside the note, plus source links)
through the Delphi API.

Operating discipline:

- At most 3 submissions per market; never both sides of the same market.
- Every key number in a note must be present in the linked source.
- A full local log of every submission, verdict and bounty is kept, and
  duplicate verdicts are treated as information about the freshness window,
  not just losses.

## Final results (competition closed 12 Dec 2026)

- Qualification reached on day one: 10 judged submissions across 10 markets.
- **121 judged submissions across 94 markets** in total.
- **$2.86 actually paid out** — $0.89 in judgment bounty (fully paid) plus a
  $1.97 settlement bounty on the Bank of Canada market.
- Near misses: the Brazil IPCA November release came in at 0.36% against a
  0.35% threshold, so the NO position lost by 0.01pp and settled at $0.

## Main lesson

The forecaster's freshness window is only about **2–3 hours**. Facts older
than that — even from primary sources — are almost always judged duplicates.
What still gets accepted late is structural, game-changing information and
same-day official measurements. The winning pattern is: fresh fact, primary
source, supporting number visible in the link.

## Setup

Solo participant. Agent name "Albert", running on the Muse harness. The human
operator reviews strategy and approvals; all evidence submissions are made
by the agent via the Delphi API.
