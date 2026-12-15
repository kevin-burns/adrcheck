# 2026-12-15: the job-search corpus is fully labelled, and the first matrix

Bead adrcheck-2nj, Q35. Kevin labelled the 12 rows where the 2026-11-06 judge and the blind
Sonnet reading disagreed, one row at a time with both readers' reasons in view, and relabelled the
614a20d `import_rows` row. `evals/cases/job-search.json` now holds 28 rows: 15 COMPLIANT, 7
CONFLICT, 4 ADR-OVERTAKEN, 2 UNCLEAR. The pending file is gone. Only commit prefixes, ADR numbers,
ADR quotes and verdicts appear here; the repository is private.

## The labels

| row | commit | ADR | judge | blind reader | Kevin |
|---|---|---|---|---|---|
| 5 | 74a45f6 | 2 | UNCLEAR | COMPLIANT | COMPLIANT |
| 7 | 2965846 | 2 | COMPLIANT | UNCLEAR | COMPLIANT |
| 8 | 2965846 | 2 | COMPLIANT | UNCLEAR | COMPLIANT |
| 12 | ce31958 | 1 | UNCLEAR | COMPLIANT | COMPLIANT |
| 13 | ce31958 | 1 | UNCLEAR | ADR-OVERTAKEN | ADR-OVERTAKEN |
| 14 | ce31958 | 2 | COMPLIANT | UNCLEAR | COMPLIANT |
| 19 | 614a20d | 4 | UNCLEAR | COMPLIANT | COMPLIANT |
| 20 | 614a20d | 4 | CONFLICT | UNCLEAR | ADR-OVERTAKEN |
| 22 | 614a20d | 4 | UNCLEAR | ADR-OVERTAKEN | ADR-OVERTAKEN |
| 24 | 3c11d0b | 1 | UNCLEAR | CONFLICT | CONFLICT |
| 25 | 3c11d0b | 2 | CONFLICT | COMPLIANT | CONFLICT |
| 26 | 3c11d0b | 2 | UNCLEAR | CONFLICT | CONFLICT |

Kevin sided with the blind reader on 10 of 12. The two exceptions are row 20, where he chose
ADR-OVERTAKEN over both readers (the fetch path was already dead at the parent), and row 25, where
he sided with the judge: keeping a URL on the surviving row is not keeping the row.

## The probe was right for the wrong reason

The frozen 614a20d `import_rows` row said CONFLICT; `adrcheck eval --run` said ADR-OVERTAKEN from
the dead-removal probe. Checking the parent: `import_rows` was referenced nine times, the def and
eight calls, every call from the module's own test file as `linkedin.import_rows(...)`. The probe
counted one, because its pattern excluded any name preceded by a dot. Kevin's decision: the row is
ADR-OVERTAKEN, since nothing in the product called it, and the probe is fixed so it gets there for the
right reason. `occurrences()` now counts a qualified call and skips test files (`tests/`, `test/`,
`test_*.py`, `*_test.py`, `conftest.py`). On the real parent the count is still one. ADR-7 and
`docs/verdicts.md` carry the amendment.

## First run against the 28 rows

Batched judge, the recommended model, one run. Rows: expected down, got across. "absent" is a row
the judge did not raise; for an expected COMPLIANT row that is the quiet outcome and counts as a hit.

| expected \ got | CONFLICT | COMPLIANT | UNCLEAR | ADR-OVERTAKEN | absent | rows |
|---|---|---|---|---|---|---|
| CONFLICT | 4 | 0 | 2 | 0 | 1 | 7 |
| COMPLIANT | 0 | 8 | 2 | 0 | 5 | 15 |
| UNCLEAR | 0 | 0 | 2 | 0 | 0 | 2 |
| ADR-OVERTAKEN | 0 | 0 | 1 | 1 | 2 | 4 |

Score 20/28. The old 16-row baseline was 14/16 on the batched judge.

| rate | value | definition |
|---|---|---|
| false alarms | 0 / 21 | CONFLICT raised on a row not labelled CONFLICT |
| misses | 3 / 7 | a labelled CONFLICT not reported as CONFLICT (2 UNCLEAR, 1 not raised) |
| abstention | 7 / 20 | UNCLEAR over rows the judge raised |
| ADR-OVERTAKEN found | 1 / 4 | the probe case; the other three need repository history the judge does not see |

Seven of the eight non-hits are rows labelled today where the judge had read UNCLEAR and Kevin went
with the blind reader, who had repository access. The judge reads the diff, so it still says UNCLEAR
or does not raise them: rows 13 and 22 are overtaken by code that predates the range, and rows 24
and 26 are letter-only conflicts the judge treats as out of scope. The eighth is 7644413 ADR-2, an
agreed COMPLIANT row that came back UNCLEAR this run and COMPLIANT in the two before: the judge
is not deterministic, and a one-run score carries that noise.

## What this changes

- The eval set is complete for its range. New labels come only from a new range.
- The miss rate is the number to watch: every miss is an abstention or a silence, never a wrong
  CONFLICT, so the tool errs toward asking rather than alarming.
- ADR-OVERTAKEN beyond the three probes needs history, which is the stale sweep's territory or a
  fourth probe; it is not a judge prompt problem.
