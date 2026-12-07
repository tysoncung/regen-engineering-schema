# Changelog

## 0.8.3

**The Librarian leaves a deliberately parked draft alone until its review date.**

A draft or proposed item with a `review_by` date still in the future is no
longer reported as stale. Its author said when to look again, and reporting it
every week until then is the same finding each time. Once the date passes it is
reported as overdue, at high severity, as before.

- Two tests added, 112 total

Found by reading ten weeks of unattended reports on the stateful reference
system, where the only two findings were drafts that say in their own text why
they are drafts.

## 0.8.2

**The Gatherer no longer reports `CANNOT TELL` for a quiet range.**

A range in which no commit touched the declared implementation paths was
reported the same way as an implementation living somewhere undeclared. The
first is an ordinary quiet week and the second is a misconfiguration worth
interrupting someone about.

- `CANNOT TELL` now depends on whether any searched path holds a file that is not knowledge
- Test scaffold gains seeded files, to build the case where code exists and was not touched

Found by running the scheduled agents against the stateful reference system.

## 0.8.1

- The Librarian's citation scanner now reads YAML knowledge. A migration cited only from `data.schema.yaml` was reported as an orphan
- The Gatherer no longer reports a clean history for a range containing no commits

Both found by running the tooling against the stateful reference system, the
first tree with a data schema in it.

## 0.8.0

**REP-0005, the first half: stored data becomes knowledge.**

- `data.schema.yaml`: a module that owns persistent data carries a logical model of what exists, what identifies it, what may be absent, and what must be true of stored rows. No column widths, indexes, or vendor types
- `migration` items: one forward step each, forming an append-only chain that the validator checks. `applied_at` is what makes an item immutable
- `review_by` added to the item schema. The Librarian had reported items past their review date since 0.4.0 while the schema rejected the field that sets one
- The validator banner reads its version from the package instead of saying v0.1

## 0.7.0

**The last two of REP-0006's four standing agents.**

- `regen-trigger`: decides whether regenerating a module is worth its cost, and refuses mechanically when code-ahead drift or a failing Regeneration Test would make it harmful
- `regen-gather`: filters history to commits that changed an implementation and changed no knowledge

Two bugs found while building them: commit file lists were attributed to the
following commit, and a range where nothing matched the implementation paths
reported a clean history.

## 0.6.0

- `regen-librarian --read`: the reading pass. Provider-agnostic with no added dependencies; the model identifier is never defaulted
- `regen-monitor`: ranks modules by decay, with a baseline so a trend is visible. Consumes `regen-debt --json` so the two cannot disagree about facts

On a real brownfield tree the mechanical half found nine minor candidates and
the reading pass found six that mattered.

## 0.5.0

**Breaking: a superseded item needs an active replacement.**

- New `resolved` status, restricted to issues and risks. Fixed issues had been marked `deprecated`, which ordinarily means still present and discouraged
- The validator rejects an item superseded by something still in draft. Trees with a superseded item lacking an active replacement now fail

Both gaps found by running the Librarian over the brownfield pilot.

## 0.4.0

Not published separately; shipped to npm as part of 0.5.0.

- `regen-librarian`: reads the whole tree for what only shows up between items. Quantitative tension, orphans, staleness, duplication candidates, and confidence that should have moved
- The citation graph now includes overviews and lock files, so items cited only from a module overview are not reported as orphans
- The overdue-review comparison was sign-inverted, so no review date could ever fire

## 0.3.1

**Drift detection no longer reports clean on files it cannot classify.**

`regen-drift` mapped implementation files to modules by directory name only. A
repository whose implementations live outside the module directory, such as
`impl/<stack>/`, had every changed file silently discarded, and the tool then
reported "No code-ahead drift" from an empty set. That is a false reassurance,
which is worse than a missed finding, and it meant drift detection had never
examined the reference demo at all.

- Unclassifiable code-shaped changes now report `CANNOT TELL` and exit non-zero
- Locks may declare `implementation_paths` to map code living outside the module
- Four regression tests added, 50 total

Found by exercising the reconciliation loop rather than by review.

## 0.3.0

- REP-0004: `risk` and `issue` item types, `depends_on` relation
- `regen-docs`: requirements, high-level design, detail design, RAID log, traceability matrix
- Derive-never-invent rule: silence renders as "Not specified" rather than invented prose

## 0.2.0

- REP-0002: modules documenting an HTTP interface must carry `api.openapi.yaml`
- Validator checks prose interface tables against the contract; the contract is authoritative
- Migration notes for trees with prose-only interfaces

## 0.1.0

Initial release: knowledge schema, JSON Schemas, validator, impact analysis,
knowledge debt report, drift detection, graph rendering.
