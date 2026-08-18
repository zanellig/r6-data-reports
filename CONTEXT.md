# R6 Data Reports

This context turns a player account's match history into evidence-backed season
analysis and a self-contained report.

## Language

**Player account**:
The stable identity whose matches and performance are being analyzed.
_Avoid_: User, profile, subject

**Account identifier**:
The stable, private identifier used to select a player account independently of
changes to its handle.
_Avoid_: Username, handle, display name

**Handle**:
The mutable name displayed for a player account at a particular time.
_Avoid_: Account identifier

**Dataset**:
The match history selected for a player account, season, and session type.
_Avoid_: Cache, CSV, files

**Dataset snapshot**:
A complete, immutable capture of a dataset at a known time. An incomplete
refresh is not a dataset snapshot.
_Avoid_: Partial dataset, current cache

**Match**:
A played game containing teams and an ordered collection of rounds.
_Avoid_: Game

**Round**:
A single scored contest within a match, with one winning side and an end
reason when known.

**Player match**:
A player account's participation and result in one match.
_Avoid_: Match result

**Player round**:
A player account's operator, side, result, and recorded performance in one
round.
_Avoid_: Row, record

**Season analysis**:
The metrics, rankings, comparisons, findings, caveats, and provenance derived
from one dataset snapshot.
_Avoid_: Report

**Finding**:
An evidence-backed observation derived from season analysis, accompanied by
its sample quality and applicable caveat.
_Avoid_: Claim, recommendation copy

**Report**:
The human-readable presentation of one season analysis.
_Avoid_: Analysis

**Report artifact**:
A generated, self-contained report with enough provenance to identify the
dataset snapshot and analysis rules that produced it.
_Avoid_: HTML file
