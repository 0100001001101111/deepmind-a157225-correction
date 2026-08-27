# Confirmed Correction #002 — Google DeepMind's Formal Conjectures, OEIS A157225

Status: CONFIRMED AND MERGED. PR google-deepmind/formal-conjectures#5114,
merged 2026-08-24 by a repository maintainer, after Project Aletheia's
private report.

## The story in plain words

Google DeepMind maintains Formal Conjectures, a public collection of open
math problems written so computers (and proof assistants) can read them.
One entry, based on OEIS sequence A157225, still carried an old version
of its problem: a mathematician had already published a number that
settles part of it (716,993,899), the original OEIS database recorded
that update, but DeepMind's computer-readable copy still treated the
old statement as current.

Aletheia's source-match audit caught the disagreement, independently
recomputed the published counterexample (our program got the same answer
at 716,993,899), reported it privately to the maintainers, and a
maintainer confirmed and merged the fix within days.

## What this is NOT

- Not a new mathematical discovery: the counterexample was published by
  a mathematician first. Our contribution is catching that a major
  benchmark's copy had gone stale, and verifying the number.
- Not a claim the collection is broadly wrong: 16 files were audited,
  one reached a supported mismatch, one matched cleanly, and fourteen
  lacked enough source information for an honest verdict either way.
- Not misconduct: an ordinary update delay explains everything.

## Why it matters

Benchmark collections like this feed AI systems and proof assistants.
A stale formal statement can quietly hand every downstream user a
problem its own source already resolved. Small audits keep the pipes
clean, and this is the second time an institution has confirmed and
corrected records after an Aletheia report (NASA/JPL's close-approach
database was the first).

## What's here

- `FINDINGS_PLAIN_ENGLISH.md` - the no-background explanation
- The full audit write-up is available on request (it names internal review infrastructure, so it stays out of the public copy)
- `receipts/` - the counterexample verification and mutation audit,
  with SHA-256 bindings to the pinned repository file

The fix itself: https://github.com/google-deepmind/formal-conjectures/pull/5114

Contact: bo@projectaletheia.org | https://projectaletheia.org
