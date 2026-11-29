# zizmor precision layer: FREE GATE pre-registration, 2026-11-29

Written and hashed BEFORE any advisory query. No commit is allowed this session, so the seal is
the sha256 of this file, printed in the session transcript before the first query. Nothing below
changes after that; a different rule is a different gate.

## Question
Does a sealed draw of post-cutoff GitHub Actions vulnerabilities yield >= 20 true positives that
pinned zizmor flags on the vulnerable version under one of the four in-scope audits
(template-injection, dangerous-triggers, github-env, cache-poisoning)? >= 20: gate passes (GO to
writing the paid pre-registration, not to spend). < 20: NO-GO at 0 USD.

## Cutoff
claude-opus-5-5 stated cutoff June 2026. Window: advisory published_at >= 2026-07-01T00:00:00Z to
the draw's run time. Same window as held-out-3. A late advisory does not mean late code.

## Sources (listed in full, every page)
- S1: GET /advisories?ecosystem=actions, type reviewed AND unreviewed, published >= 2026-07-01.
- S2: GET /advisories, type reviewed AND unreviewed, published >= 2026-07-01, no ecosystem filter,
  kept when summary+description match (case-insensitive) the sieve
  `github actions?|\.github/workflows|workflow file|pull_request_target|workflow_run|GITHUB_ENV|GITHUB_PATH|pwn request|cache poisoning|actions/cache|ci workflow|github workflow`.
  This is the only route by which repository advisories about workflow files reach a global list.
- S3: GitHub Security Lab advisories (securitylab.github.com/advisories), published >= 2026-07-01,
  whose title or summary concerns a GitHub Actions workflow or action.
- Dedup key: GHSA id, else CVE, else GHSL id; then by repository (R8).
- NOT enumerable, stated as a limit: repository advisories with no CVE and no GHSL write-up.

## Admission (first failed rule recorded)
Transferred from held-out-3-2026-10-03/admission-2026-10-03.md, with the changes marked.
- R1 GitHub source: unchanged.
- R2 language: DOES NOT TRANSFER (workflow YAML is language-agnostic). Dropped.
- R3 not already used: unchanged (Arm A 12, held-out ten, lobehub/lobehub, any repo named in the
  tracked tree at origin/main b65e339).
- R4 application-shaped: DOES NOT TRANSFER (libraries' CI is the main population). Dropped.
- R5' class (judgment, listed per advisory): the defect is in the repository's own workflow or
  action YAML and is one of: TI (attacker-controllable expression interpolated into run/script,
  incl. composite action inputs); DT (privileged trigger pull_request_target / workflow_run /
  issue_comment etc. that checks out, runs or consumes untrusted code or artifacts, incl. TOCTOU
  on such triggers and workflow_run artifact poisoning); GE (attacker data written to GITHUB_ENV
  or GITHUB_PATH); CP (cache poisoning reaching a privileged workflow). OUT: defects in an
  action's JS/TS/Docker runtime code, secret leakage to logs, permissions, unpinned or
  compromised third-party actions, self-hosted runner config.
- R6' fix: first same-repo commit or merged PR reference; resolves; exactly one parent; modifies
  1..10 files that are under `.github/` or named action.yml/action.yaml; at least one exists at
  the parent (deletion fixes allowed).
- R6b fallback (reported as a separate column, counts toward the gate): no qualifying fix ref,
  but a same-repo `/blob/<40-hex sha>/<workflow or action path>` reference. Vulnerable version =
  that sha. No fix pair.
- R7 dates: published_at >= 2026-07-01; for R6', fix author and committer dates >= 2026-07-01.
- R8 one per repository: most recent qualifying; tie -> lowest id.
- Census. Overflow above 30: lowest sha256("zizmor-gate-2026-11-29|" + id).

## zizmor
- Version 1.33.1 (PyPI, uploaded 2026-11-22; win_amd64 wheel sha256 1ebbb111...b0b7b0b), venv
  outside the repo.
- Command: `zizmor --offline --no-config --no-ignores --persona auditor --format json <dir>`
  where <dir> is a sparse checkout of the vulnerable sha holding `.github/` and every
  action.yml/action.yaml. Secondary, reported not decided on: same with `--persona regular`.

## Matching rule (primary)
A case is FLAGGED when at least one finding of the four in-scope audit ids lies in a defect file
(a file the fix modifies or deletes at the parent; for R6b the permalinked file) and:
- TI, GE, CP findings: a location line range overlaps a parent-side changed line of the fix diff
  widened by +-5 lines; deleted file: any line. R6b: the permalink's #L anchor +-5, else anywhere
  in the file.
- dangerous-triggers: anywhere in the defect file. Tagged TRIGGER-ONLY when it is the case's only
  in-scope hit; counted toward the gate, reported separately.
- A hit by an in-scope audit of a different class than R5' assigns still counts; reported.
Cross-file (judgment, listed): fix touches >= 2 workflow/action files, OR the advisory's path runs
through a reusable workflow, a local/composite action, or a workflow_run/artifact hand-off.

## Decision
GO iff FLAGGED >= 20. Below 20: NO-GO at 0 USD; no re-draw, no rule change, no waiting for the
credit. Prediction written now: below 20 (11-14 estimate: GHSL ~8-10 pairs; S1 is mostly
action-runtime defects that R5' excludes).

## Labelled-false (question 4, free)
For R6' cases, run the same command at the fix sha. In-scope findings that still fire at the
same defect-file location after the fix are counted as free labelled-false candidates for the
advisory's defect. Fares et al. labels are pre-cutoff: development only, never sealed.

## Evidence policy
Pointers only (repo, sha, path, advisory id). Third-party files stay in this scratch folder,
never in the Fixor tree.
