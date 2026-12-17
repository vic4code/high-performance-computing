<!--
PR title: <type>(<scope>): <imperative summary, ≤ 72 chars>
  e.g. feat(retrieval): add hybrid BM25 + vector reranker
  types: feat | fix | perf | refactor | docs | test | build | ci | chore | revert

Guiding principle: a reviewer with zero context should understand
WHAT changed and WHY within 2 minutes, without reading the diff.
Delete any section that does not apply — don't leave "N/A" noise.
Title in English; body and sections in Traditional Chinese (section headings may stay in English). Team standard: ~/OpenBot/Shared/ISSUE-PR-STANDARD.md
-->

## Summary

<!-- 1–3 sentences. What does this PR do, in plain language? -->

## Motivation

<!-- Why is this change needed? What problem, incident, or user need does it address?
     Link the source of truth instead of restating it. -->

Closes #
Related: <!-- design doc / RFC / ticket / incident link -->

## Changes

<!-- Key changes, grouped logically. Focus on intent, not a file-by-file list. -->

-
-

## Design Decisions & Alternatives

<!-- What trade-offs did you make? What did you consider and reject, and why?
     This is the section reviewers value most — and the one most often skipped. -->

## Test Plan

<!-- How did you verify this works? Be specific enough that a reviewer can reproduce it. -->

- [ ] Unit tests added / updated
- [ ] Integration / e2e tests
- [ ] Manual verification:

```
# commands run, inputs used, and observed results
```

## Results & Evidence

<!-- Use Pending until verified; never pre-fill PASS. Screenshots anonymized and labeled with version (SHA), environment and size. -->

### Before and After

| Viewport | Before | After | Result |
|---|---|---|---|
| Mobile · 320px | Pending | Pending | Pending |
| Mobile · 390px | Pending | Pending | Pending |
| Desktop · 1440px | Pending | Pending | Pending |
| Desktop · 1920px | Pending | Pending | Pending |

### Mobile Verification

### Desktop Verification

### Automated Test Results

```
# command and summary output
```

<!-- Performance work: before → after measurements (metric, sample size). -->

| Metric | Before | After |
|--------|--------|-------|
|        |        |       |

## Risk & rollout

- **Risk level:** Low / Medium / High (High = auth, billing, DB migration, CI/deploy config, auto-update, data deletion; see `~/OpenBot/Shared/REVIEW-RULES.md`)
- **How it was verified before the PR:** <!-- runnable proof: tests, build, screenshots vs design, real flow -->
- **How to revert:** <!-- e.g. Vercel Instant Rollback, git revert <sha>; any step that cannot be undone -->
- **Blast radius:** <!-- who/what is affected if this goes wrong -->
- **Backward compatibility:** <!-- breaking API, schema, config, or prompt changes? -->
- **Rollout:** <!-- feature flag, staged %, migration order -->
- **Rollback plan:** <!-- how to revert safely; any data migration that can't be undone? -->

## Security, privacy & compliance

<!-- Required for anything touching customer data, PII, auth, secrets, or model inputs/outputs. -->

- [ ] No secrets, credentials, or PII in code, logs, or test fixtures
- [ ] Data access follows least privilege
- [ ] Reviewed against applicable regulatory / internal governance requirements

## Reviewer notes

<!-- Where should reviewers focus? Anything intentionally out of scope or deferred to a follow-up PR? -->

---

### Author checklist

- [ ] Acceptance criteria of the linked issue are satisfied
- [ ] Regression tests are included
- [ ] Visual evidence is attached (UI / 3D changes)
- [ ] No sensitive information is exposed
- [ ] Technical review is complete
- [ ] QA verification is complete
- [ ] PR is small and focused on one logical change (split if > ~400 lines of non-generated diff)
- [ ] Self-reviewed the diff
- [ ] CI is green
- [ ] Docs / README / runbook updated where behavior changed
- [ ] Observability added (logs, metrics, alerts) for new code paths
