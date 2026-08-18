# R6 Data Reports

This context turns a player account's match history into evidence-backed season
analysis and a self-contained report.

## Language

**Player account**:
The stable identity whose matches and performance are being analyzed.
_Avoid_: User, profile, subject

**Account identifier**:
The stable, private identity of a player account, independent of changes to its
handle.
_Avoid_: Username, handle, display name

**Handle**:
The mutable Ubisoft username displayed for a player account and used to find
it when its account identifier is not known.
_Avoid_: Account identifier

**Player selector**:
A value used to find a player account, expressed as either a handle or an
account identifier.
_Avoid_: Username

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

**Descriptive pattern**:
A free-form explanation that communicates one or more evidence-backed findings
without claiming causation.
_Avoid_: Raw metric, generic summary

**Report**:
The human-readable presentation of one season analysis.
_Avoid_: Analysis

**Report artifact**:
A generated, self-contained report with enough provenance to identify the
dataset snapshot and analysis rules that produced it.
_Avoid_: HTML file

**Report plan**:
The constrained, evidence-linked selection and organization of insights,
sections, visualizations, and narrative derived from season analysis.
_Avoid_: HTML, prompt response

**Report scope**:
The match-history span covered by a report, such as one season or the player
account's full available career.
_Avoid_: Date filter

**Report job**:
An asynchronous attempt to turn a player selector into a report artifact, with
an observable status and outcome.
_Avoid_: Request, background task

**Published report**:
A public, shareable, and indexable report artifact that can be discovered by
people other than its requester.
_Avoid_: Private report, unlisted report

**Current report**:
The latest validated published report for one player account and report scope.
_Avoid_: Report history

**Stale report**:
A current report that remains usable but is eligible for regeneration because
its freshness period has elapsed.
_Avoid_: Expired report, deleted report
