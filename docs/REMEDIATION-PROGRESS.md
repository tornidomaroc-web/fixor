# Fixor Remediation Progress - Living Roadmap and Status

Snapshot date: 2026-07-10. This file is the cross-session source of truth for what
is done, what is in review, and what is deferred, so no step is silently skipped or
repeated. It is built strictly from the reconciled ledger (`READINESS-FINDINGS.md`),
the audit (`READINESS-AUDIT.md`), and what has actually happened in these sessions.
An open PR is "in review," never "done."

## How we work (guardrails inherited by every session)

- Diagnosis before code. Understand the real code first; do not write a fix until the
  approach is chosen deliberately.
- One step at a time, each one explicitly commanded. If there is no command, stop and
  wait.
- Branch, then PR, then merge by the owner's command. Never the web UI. Never a direct
  commit to protected `main` (it is blocked by the gate anyway).
- No API spend in CI. Live LLM detection is opt-in only and never runs on push.
- Repeated sampling before any HIGH or critical verdict is entered as stable. A single
  LLM sample is not a verdict (the F-008 lesson).
- Every step verified mechanically (process exit codes, API read-backs), not by
  assumption and not by trusting a PASS line in stdout.
- Two gates are kept labeled distinctly: a green deterministic gate proves wiring and
  parsing, not detection quality. Only an opt-in live run verifies model judgment.
- No em dash in human-facing text we author.
- DATED PROSE IS ANNOTATED, NEVER REWRITTEN, and the annotation goes where the reader meets
  it BEFORE the claim, not after. One annotation per CAUSE, not per stale sentence: when one
  change falsified several passages, they get a single block naming all of them, because
  splitting one cause into several corrections invites the reader to think each needs its own
  remedy. An annotation is our own explanatory text, so a later pass may rewrite or merge it
  freely; only the dated passage underneath is protected.
- ANNOTATIONS CITE THE CAUSE, NOT THEMSELVES. Name the PR that falsified the claim, plus the
  date of the annotation. Never cite the annotating PR: a PR cannot know its own number while
  its text is being written, and that number tells a reader nothing they can act on. Sweep and
  provenance details belong in this file, not in the annotated document.
- SCHEMA CHANGES REACH PRODUCTION ONLY THROUGH THE DRIZZLE MIGRATOR (`npm run db:migrate`), NEVER
  BY HAND. The migrator records each migration it applies in `drizzle.__drizzle_migrations`; SQL
  run by hand changes the schema and records nothing, so the next migrator run replays migrations
  that are already applied, or skips what was never applied, and nothing shows the gap. CASE
  (found 2026-09-23): production's migration table held only 0000 and 0001; 0003 to 0006 had been
  applied by hand with no rows, and 0002 (`api_tokens`) had never been applied at all. See the DONE
  entry "PRODUCTION SCHEMA DRIFT FOUND AND REPAIRED".

### Reasoning guardrails (learned in practice; each carries the case that produced it, because the rule without its case is a slogan)

Entry bar for this list: a new bullet earns its place only if it carries a general
lesson that a real error cost us to extract, and is neither merely good practice nor a
restatement of a bullet already here. The heading's rule (no case, no bullet) is
necessary but not sufficient; the ten below set the full standard an eleventh must clear,
each having been paid for by a specific, named mistake. This bar sits above the list,
not within it: a rule about how rules enter the ledger is not a detector lesson the way
the ten are, and gating the list from inside the list would be the first violation of
its own spirit. The count is maintained with every addition, which is the whole point of
the CORRECTION below; seven to eight when the seventh bullet landed, eight to nine
when the ninth did, and nine to ten when the tenth did, are that maintenance, not further
errors.

**CORRECTION of this lead-in's own count, stale from `bf2dea9` (PR #109) until this
entry.** It read "the five below ... a sixth must clear" and "the way the five are".
`474aa57` (PR #113) added the sixth bullet, `Cite a resolved item's STATUS, never its
TITLE`, without touching the lead-in that counts the bullets, so the count was wrong by
one for four PRs. Corrected to seven here rather than silently, because this entry adds
the seventh bullet and that bullet is about exactly this failure: a claim that outlived
the change which falsified it, on a surface the change did not look at. A lead-in that
counts a list it sits above is the same shape of defect as a printed string that
describes code it sits beside.

- **Twin-matching before namespace or classification.** Before assigning an item to a
  namespace or category, find the existing item of the same SHAPE and match where its twin
  already lives. Reason from where the twin sits, not from what the item means. Two same-shaped
  items cannot sit in different series. CASE: reach (L-012) was nearly filed in `F-` on a
  significance axis (market-fit vs detector-correctness), but the tracker's axis is PROVENANCE
  (found by reading vs found by running). The tell was that L-010, its twin (readiness-bearing,
  not-a-defect, measurement-surfaced), already sat in `L-`.

- **A null-and-continue error path is a latent fabricator.** An error path that returns `null`
  or `[]` and keeps going manufactures a finding shaped like data, because a silent failure is
  indistinguishable from "analyzed, found nothing". Every error path lists its casualties BY
  NAME, never as a count. CASE: the prospector's `ghJson` swallowed metadata-fetch failures
  into `null` during the E' sourcing step and nearly shipped "the ICP is 92% TypeScript"; it was
  caught only because a sampling skew happened to be visible, and next time there may be no skew
  to notice. (First recorded in the "Failure accounting" section of `ICP-REACH.md`, now promoted
  here; the artifact points back to this rule by name rather than restating it.)

- **Coordinates rot; cross-reference by identifier.** Reference by a stable identifier, never by
  a line number and never by a range over a growing series (for example "L-001 through L-010").
  Both go stale silently on the next edit. CASE: the L-010 restatement contradiction, remembered
  as the "306-vs-758" incident, whose own name is two line numbers that no longer point
  anywhere; and the range reference the L-011 sweep had to widen the moment a new item was added.

- **Form is not the judgment; read the guard.** Never classify a call from its shape. A bare
  `where: { id }` is not an IDOR if an ownership check gates the path to it. WORKED CASE: the
  L-001 retraction (see L-001), where the shape of a where clause was treated as a verdict and
  the preceding scoped read that guarded the write was never checked.

- **Scope a convention before enforcing it; the file's own behavior outranks its literal
  reading.** Before applying a rule to a target, quote the rule as written and confirm its scope
  reaches that target. When the words are ambiguous, how the rule's own home and its author
  behave is evidence that settles the reading, and it outranks the literal text. CASE: this
  session nearly ran a wide em-dash cleanup across three internal docs to "fix" the `No em dash
  in human-facing text we author` guardrail, which is in fact scoped to public copy by its
  operationalizing reference (outreach, README, FAQ, launch posts). The proof was mechanical:
  this file, the rule's own home, uses em dashes freely, authored two weeks after the same
  author wrote the rule, which no literal reading survives. A floated `settings.local.json`
  dash-check on this file was an unadopted idea, not the convention. Caught only by quoting the
  rule and checking its home against it, before the wide diff.

- **Cite a resolved item's STATUS, never its TITLE.** A ledger row's name is the HYPOTHESIS that
  opened it; its status column is what the evidence SETTLED. Read the status before leaning on
  the item, because a struck-through row still reads as a live assertion at a glance, and the
  title is the part that gets quoted. CASE: `c1f0204` (#112) justified L-010's stability caveat
  with "F-012 records real temperature-0 non-determinism on an IDOR verdict". That is F-012's
  TITLE, near enough; its status column says REFUTED, and the row's own body says the verdict is
  stable at `temperature: 0`. The citation inverted the finding and landed a contradiction
  against the F-012 entry that had been sitting in this same file since `a37c766` (#78). The
  guardrail on identifiers (see `Coordinates rot; cross-reference by identifier`) is necessary
  but not sufficient: the reference was by identifier and was still wrong, because an identifier
  names an item, not its outcome.

- **A claim lives on more than one SURFACE; a sweep certifies only the surface it swept.**
  When a code change falsifies a claim, that claim is usually asserted in several places at
  once: comments, PRINTED OUTPUT, docs, test names, workflow summaries. A sweep scoped to one
  surface leaves the others asserting the old world, and it makes them look reviewed, because
  the file now carries a freshly corrected statement next to the stale one. Sweep by CLAIM
  across surfaces, not by file across comments; and when a surface is deliberately deferred,
  name the deferral where the stale text is, not only in the PR that deferred it. CASE: PR
  #119 moved the harness `llmCalls` counter to an OBSERVED ledger at the `callClaude`
  chokepoint. `measure-stage3-calls.ts` asserted the opposite on two surfaces, a header
  comment and an `out.write` paragraph reading "it never observes callClaude". PR #136 swept
  that file's COMMENTS and corrected the header, correctly holding the printed strings back
  because changing them changes program output and so is not a docs change. The consequence
  was that the false printed paragraph then sat seven lines above a comment stating the exact
  opposite, and it survived the sweep precisely because the sweep's scope was a surface rather
  than the claim. Nothing found it until a later pass searched for the CLAIM. Distinct from
  `Coordinates rot; cross-reference by identifier`, which is about references going stale:
  here the reference was fine and the assertion was wrong, on a surface nobody had looked at.

  **SWEEP CLOSED for the infer-versus-observe claim.** Recorded here, beside the rule, rather
  than only in the PR that finished it, because that is what this rule asks for. Four surfaces
  carried "the harness infers its call count" after PR #119 falsified it, and all four are now
  reconciled: the file-header COMMENT and the `out.write` PRINTED PARAGRAPH in
  `measure-stage3-calls.ts` (PR #136 and PR #137), the `measureIdorMulti` doc comment reading
  "it has no harness-inferred `llmCalls` to diverge from", and the dated D5 passage in
  `docs/detector-test-rules.md`. The last two closed together in the sweep PR. The two were
  treated differently on purpose: the doc comment is a present-tense description of current
  behaviour and was corrected outright, while the D5 passage is an explicitly dated 2026-07-22
  account and was ANNOTATED ADJACENT instead, per the preservation convention and following the
  `SESSION-CLOSE-DAY5.md` precedent. Closure is scoped to this ONE claim. It is not a statement
  that either file is otherwise clean, which is the failure mode the rule above exists to name.

  NOW CLOSED, and it was the item recorded here as STILL OPEN: `docs/detector-test-rules.md`
  D5 carries an earlier dated parenthetical, "(Note 2026-06-12: ... The harness default has
  been corrected.)", which presupposes that a harness default per-call rate still exists. PR
  #120 removed it rather than correcting it; `stability-harness.ts` now prices only when an
  entry point supplies `costPerLlmCallUsd` and has no fallback. This is the PRICING claim, not
  the call-counting claim. Closed by annotation, not by rewrite, since the passage is dated.

  Closing it exposed a defect in the first fix. The annotation added for the 2026-07-22 passage
  sat BELOW it, which left the 2026-06-12 note, one paragraph EARLIER, still unannotated and
  met first by anyone reading top to bottom. Two separate blocks would also have presented one
  cause as two corrections, inviting the reader to think each needed its own remedy, when both
  trace to #120 alone. Both notes are now covered by a SINGLE block placed ABOVE both passages.
  That is the seventh guardrail firing on our own remediation: the first fix improved one line
  and left its neighbour looking reviewed when it was not.

  WEIGHED AND ACCEPTED, so a later reader knows this was decided rather than missed: one block
  above both passages costs the reader who arrives straight at the 2026-07-22 passage from a
  search hit, who must now scroll UP to find the correction, where the previous layout put it
  immediately below. Accepted, because the 2026-06-12 passage had no coverage from ANY reading
  path before, and because the block names both passages by their opening words so an arriving
  reader knows what to look for. The remedy if it ever bites is a one-line pointer under each
  passage, which closes the gap without re-fragmenting the explanation. Deliberately NOT added
  now: nobody reads this file but us, so the cost is theoretical and the pointers are not.

- **A verification instrument decays as the thing it verifies grows; re-check the instrument
  before believing a failure it reports.** Anchoring a check by quoted text was adopted to escape
  line-number rot, and it holds only while the quoted text appears once. An annotation that quotes
  the passage it corrects puts that text in the file TWICE, so the practice of annotating steadily
  degrades the search used to verify annotations. Anchor content-located checks to line start,
  and when a check reports a difference, confirm the instrument matched what you meant before
  believing the finding. CASE: two consecutive verification runs produced their only false alarms
  from the checking tooling rather than from the artifact. First, a `var:label` split broke on the
  `C:` drive letter of a Windows path and printed "## DONE CHANGED" against a section that was
  byte-identical. Second, a `grep -F` for "Second instance (F-004 stage-3 step 2, 2026-07-22)"
  matched two lines instead of one, because the newly added annotation quoted the passage it
  annotated, and printed "CHANGED <<< STOP" against a passage that was byte-identical. Both were
  re-run anchored to line start and both artifacts were unchanged. Distinct from `Coordinates rot;
  cross-reference by identifier`, which says WHAT to anchor to: this says the anchor itself has a
  lifetime, and every annotation we add shortens it.

- **A gate you have never seen FAIL is not a gate; make it fail on purpose before you trust it
  green.** A passing check is evidence about a gate only once you know the gate can report the
  defect it was built for. Until then green is consistent with "detects the defect", with "cannot
  detect anything", and with "was never executed", and those are indistinguishable from the
  outside. So before a new gate is entered as protection, revert ONLY the predicate it guards and
  confirm it fails EXACTLY the assertions covering that defect and no others. Failing more means
  the gate is coupled to something it does not own; failing fewer means it does not cover what it
  claims. CASES, three, each paid for differently. (a) Re-recording a replay fixture to make a
  failing gate pass turns the gate into a tautology that reports success forever, which is why
  `record:*` carries the standing prohibition it does. (b) Stage-3 rehearsal (b), run
  `30467532167`: a DUMMY key was set deliberately so the gate would fail, and the red proved the
  plumbing carried it — including that `PIPESTATUS` propagates the detector's exit 1 through the
  `tee` pipe, without which the pipeline would have taken `tee`'s 0 and the red run would have
  read GREEN. That is this rule executed on purpose, at a cost of $0. (c) The Engine B
  coverage-integrity test landed 25 passing assertions, which on their own proved nothing;
  reverting only the SARIF composition predicate failed exactly the three assertions covering the
  false-closure case and left every other assertion green, and THAT is what made it evidence.
  The rule also applies to a gate that passes in a region where it cannot fail: the first paid
  stage-3 run scored every fixture at the maximum, so `perPositiveThreshold: 4` never had to
  discriminate and remains a gate we have not seen fail. Distinct from `A verification instrument
  decays as the thing it verifies grows`, which is about an instrument that was once valid losing
  its grip over time: this one is about initial validity, and asks whether the gate ever had any.

  **CORRECTION of this bullet's own case (b), false from the moment it was written until this
  entry.** It read "F-004 stage 3 step 3 was MERGED and has still never RUN, and a workflow that
  never executed closes nothing". The workflow had been dispatched TWICE before that sentence was
  authored — rehearsals (a) `30372496279` and (b) `30467532167`, both $0, both recorded in this
  file's REHEARSAL EVIDENCE block. The true claim is that no DETECTION-QUALITY run had happened.
  Worse than imprecise: rehearsal (b) is a MODEL INSTANCE of this very guardrail, so the bullet
  cited the best example in the repo as though it were the absence of one. Recorded rather than
  quietly fixed because the failure is the one this list exists to catch, and because it was
  authored and reviewed without either of us noticing — the same shape as the lead-in count
  above, on the rule rather than on the tally.

- **An untracked surface cannot be swept, so it is never evidence about the tree.** A file kept
  outside version control is invisible to review, absent from a fresh clone, and unreachable by
  every sweep a PR can perform, so nothing falsifies it except a reader who goes and looks. Any
  DERIVED fact it carries — what has run, what a run cost, what is unrun, what has landed — is a
  cache with no invalidation, and it decays the moment the tree moves. Read a derived fact from
  the artifact that produces it. A constraint or a pointer may live on such a surface; a number
  may not. CASE: on 2026-08-10 a session read the root `CLAUDE.md` (gitignored, hand-edited)
  where its in-flight section held that the auth-bypass pre-registration had not yet reached a
  tracked artifact and had to land before the dispatch, and recommended authoring one dated that
  day. `c02b37fe` (#154, 2026-08-08) had already landed it, as `preRegisteredAuthBypass_2026_08_08`
  inside `docs/measurements/webhook-unverified-stage3-2026-08-07.json`; run `31277606806` had
  executed against that same SHA; and `ee15ebca` (#155, 2026-08-09) had resolved it in place and
  added `docs/measurements/auth-bypass-stage3-2026-08-08.json`. The recommendation would have
  produced a duplicate pre-registration, post-dated by two days, carrying a point estimate and an
  empty resolution slot for a run that had already returned 45/45 at $1.5967. The same surface
  simultaneously put cumulative stage-3 spend at $4.2599 against the tracked $5.8566, listed the
  sixth detector as unrun, and ended its merged-PR list two PRs early. Four tracked places
  contradicted it while it was being read and none were opened. Caught by the owner, not by any
  mechanism. Distinct from `A claim lives on more than one SURFACE; a sweep certifies only the
  surface it swept`, which is about a surface a sweep MISSED: this is about a surface no sweep can
  REACH, so the remedy is not to sweep wider but to refuse the surface as evidence.

  **UPDATE 2026-08-09 (PR #155, squash `ee15ebca`): the CASE above records one occurrence, not a
  count.** The claim that PR falsified went on to mislead a second session on 2026-08-13, which
  read the same in-flight section and proposed the auth-bypass dispatch itself rather than a
  duplicate pre-registration. Two sessions, three days apart, one stale claim, both caught by the
  owner and neither by any mechanism. Nothing here asserts that the untracked surface has since
  been corrected: no reader of this file can verify that, which is the bullet's own point.

  **The remedy's hole, stated here so it is not met as a surprise.** `docs/measurements/` does not
  hold a stage-3 artifact for every stage-3 run, and a file in it is not evidence that a run
  happened: a pre-registration lands before the run and a resolution lands after. As of
  `4602f59d`, `idor-tenant` and `idor` have no stage-3 artifact; those runs predate the artifact
  practice and survive only in this file and in the Actions run history. Re-read that set at HEAD
  rather than trusting this sentence. The directory does hold `idor`-prefixed files from unrelated
  measurements, neither carrying a `runId`, so a name-matching glob returns two hits for a
  detector with no stage-3 record at all. A glob answers how many FILES match, never how many
  detectors have RUN, while carrying the authority of a command, which is this bullet's own defect
  mechanised. Enumerate detectors from the `detector` selector in `stage3-live-detection.yml`. No
  such script exists and the absence is deliberate, not an omission.

  **CORRECTION of this paragraph's own enumeration, stale from `907cb59a` (PR #162, 2026-08-12)
  until this entry.** It gave a tally of three of six and named the `env-exposure` run as
  surviving only in this file and in the Actions run history. #162 added the env-exposure artifact
  as a pre-registration, which made the tally wrong at once; `b8e7c317` (PR #163, 2026-08-13) then
  added that run's resolution, which made the survival half wrong too. The two halves failed one
  PR apart, for exactly the reason the paragraph now states: a glob cannot tell a pre-registration
  from a run record, and the old wording could not either. Corrected to a named set at a named SHA
  rather than to a fresh tally, because a tally inside the sentence that warns against tallying
  this directory is this bullet's defect written into its own remedy.

  **A provenance field inside the pre-registration schema was weighed and REJECTED, recorded so a
  later reader knows it was decided rather than missed.** The proposal was one key naming where a
  prediction came from, so a number carried in from prose would be visible after the fact rather
  than merely discouraged before it. The slot already exists and already did not bind:
  `detectionPrediction.basis` in the block named above carries real coordinates, 37 recordings at
  the shipping fingerprint `45a17ae07c26`, and `ee15ebca` (#155) records both that its inference
  was falsified live and that the same block held two incompatible mechanisms for one predicted
  outcome, one of which a tracked number refuted for free before the dispatch. A field cannot
  separate a careless fill from a careful one when the stale source asserts the same basis in the
  same words. And a provenance claim is itself a derived fact, so the field would install this
  bullet's own defect inside the one artifact class that forbids its own amendment. The limit that
  leaves is accepted and not patched: nothing written on a tracked surface can force a session to
  look at it.

## Recording-cost lessons (read this BEFORE the next recording session)

Learned the expensive way on 2b.3. These apply directly to 2b.4 (idor) and 2b.5.

1. **Record every fixture for a detector in ONE process.** Each new recorder process re-pays
   the system-prompt cache-write premium: the first call of a process writes the cached
   system block, every later call in that process reads it. For admin-check that premium was
   about $0.0136 (owner-reported). Splitting the first admin-check attempt into batches to
   enforce a spend ceiling cost roughly $0.027 extra for nothing. Batch, do not chunk.

   This holds for EVERY detector, not only long-prompted ones: the premium is paid once per
   process regardless of size, and it is the process count, not the prompt length, that the
   batching decision controls.

2. **Measured `SYSTEM_PROMPT` lengths (corrected; see the methodology note below).**
   Measured from the intercepted `callClaude` request payload - the exact text
   `cachedSystem()` puts on the wire - and independently verified three ways: the sha256 of
   the captured text matches each detector's exported `SYSTEM_PROMPT_FINGERPRINT`, and both
   match the `meta.systemPromptFingerprint` frozen into all 118 committed recordings.

   | detector | chars | approx tokens | fingerprint |
   |---|---|---|---|
   | env-exposure | 1,339 | 335 | `d2ca2f022d99` |
   | idor | 8,092 | 2,023 | `5f5129f12b11` |
   | webhook-unverified | 8,696 | 2,174 | `c2c5deba87c9` |
   | admin-check | 13,353 | 3,338 | `ed52ebe3db91` |
   | auth-bypass | 14,237 | 3,559 | `45a17ae07c26` |

   **Correction, and what it invalidates.** A previous revision of this file (PR #93) stated
   that admin-check's prompt is 1637 characters against auth-bypass's 399, and reasoned that
   admin-check therefore pays a bigger cache-write premium. Both numbers were wrong and the
   comparison is INVERTED: auth-bypass's prompt (14,237) is LARGER than admin-check's
   (13,353). That causal story is withdrawn - it explains nothing, and any per-detector cost
   intuition built on it should be discarded.

   What the evidence DOES support: the measured ~$0.0136 premium corroborates 13,353 chars.
   At sonnet rates, 3,338 tokens x ($3.75 - $0.30)/Mtok is about $0.0115 - the right order.
   A 1,637-char prompt would imply about $0.0014, ten-fold off. So the SPEND measurement was
   right; the character count written beside it was wrong. The measurement refuted the
   number, not the other way round.

3. **METHODOLOGY, durable trap: never measure a prompt by regex over source.** The wrong
   figures came from a non-greedy capture, `SYSTEM_PROMPT.*=\s*` + backtick + `(.*?)` +
   backtick, run over the `.ts` source. Every detector's prompt embeds markdown code fences,
   so the capture terminated at the first backtick of the first fence and returned a prefix.
   It fails silently and returns a plausible-looking number. Measure the prompt from the
   actual request payload (spy on `callClaude`, read `system[0].text`), then confirm the
   sha256 prefix equals the detector's exported `SYSTEM_PROMPT_FINGERPRINT`. If those two
   disagree, the capture is wrong, not the constant.

4. **Do NOT trust the harness's own "projected manifest" figure.** `replay-harness.ts:494`
   prints `~$(avg * spec.manifest.length)`, where `avg` is the mean over calls measured SO
   FAR. Early in a run that mean still carries the cold cache-write outlier, so the
   projection is systematically inflated and drifts as the run warms. On 2b.3 it projected
   ~$0.3914, then ~$0.2407; the measured total was $0.28092. It over-shot, then under-shot,
   and was never right. Bound the worst case yourself as
   `(n x highest observed warm call) + one cache-write premium`, then report the MEASURED
   total, never the projection.

5. **Cumulative F-004 recording spend to date: about $0.977.**
   2a $0.133 + 2b.1 $0.248 + 2b.2 $0.31472 + 2b.3 $0.28092 = $0.97664. The 2a figure is
   itself recorded as an approximation ("~$0.133"), so the trailing digits of that sum are
   false precision; treat it as ~$0.98.

   **OMISSION, named 2026-07-22.** That list runs 2a, 2b.1, 2b.2 and 2b.3 and stops. **2b.4
   (idor) is missing from it**, and its record-time spend was never captured at all: 26
   recordings were made and no cost figure was read off the recorder. 2b.5 is absent for a
   different and legitimate reason (it was $0, measured, over zero calls). So this "cumulative"
   total is not cumulative; it omits one paid recording session of unknown size. The per-call
   measurement in item 9 does NOT recover it, because the recorder persists no cost or token
   data and the session cannot be re-costed after the fact without re-running it. Recorded here
   so the sum is not read as complete.

   **Provenance caveat (important).** These four numbers are owner-reported record-time
   observations read off recorder stdout. They are NOT reproducible from this repo: the
   recorder persists no cost or token data (a recording's `meta` carries only `detectorId`,
   `model`, `systemPromptFingerprint`, `recordedAtIso`, `sourceFixture`, `expectedFlagged`,
   and the response carries no `usage` block). Anyone auditing these figures must re-run the
   recorder and spend money. They are logged here as testimony, not as verified fact.

   Note the asymmetry this file now records: the SPEND figures are testimony (nothing in the
   repo can check them), while the PROMPT-LENGTH figures in item 2 are repo-verifiable and
   were verified. Do not let the caveat on the former leak onto the latter.

6. **2b.5 (secrets-exposure) cost $0. MEASURED, not estimated.** `detectors/registry.ts`
   constructs `new SecretsExposureDetector()` with no options, so `llmValidation` is false and
   the shipped path is regex-only. It was guarded deterministically, exactly as admin-check
   bucket (b) was. Measured on the merged gate: **zero `callClaude` calls, zero recordings,
   $0.00**, over a 20-fixture corpus that is 100 percent pre-model. This is the ONE prediction
   in this section that execution confirmed rather than refuted; note the contrast with the
   "29 recordable" and "~39" counts below, both of which came from reading and were wrong. The
   difference is that this one was derived from the detector's control flow, not from counting
   files.

7. **Recordings must be keyed to LF content; sidecar readers now normalize (learned on 2b.4).**
   The replay key hashes `messages` with no EOL normalization. `loadFixture` LF-normalizes the
   primary fixture, but until 2b.4 the two sidecar readers (`readCompanionSidecars`,
   `loadFixtureSidecars`) read raw bytes, so a Windows (CRLF) recording produced a different key
   than a Linux (LF) checkout, and the three sidecar-carrying idor negatives (03, 04, 07) missed
   on CI (fixed in PR #97). RESOLVED for idor and generally: the shared `lfNormalize()` now
   covers ANY sidecar-carrying corpus (for example a future secrets-exposure sidecar), and
   `.gitattributes` pins the idor corpora to LF. The fix itself was zero model spend (rename plus
   the top-level `key` field on three recordings, response bodies byte-identical, no re-record).
   Lesson for 2b.5 and beyond: record on and key to LF content; the shared helper makes the key
   OS-stable, but a new fixture corpus should still get an `eol=lf` pin.

8. **The cache premium is paid once per DETECTOR, not once per process (measured).**
   Item 1 above is correct for a single-detector recording batch, where every call shares one
   system prompt. It does NOT generalize. Prompt caching is a prefix match keyed on the system
   prompt, so a process that invokes N distinct detectors writes N distinct cache entries.
   Measured on the first live scan: one warm process, three detectors, `cache_read = 0` on all
   three calls, three separate cache writes, zero reuse. The worst-case formula in item 4 must
   therefore read `(n x highest observed warm call) + one cache-write premium PER DISTINCT
   DETECTOR`. See "Live detection-quality measurements" below for the numbers.

9. **The COLD and WARM per-call units are different numbers, and a multi-fixture run is almost
   all WARM (measured 2026-07-22, idor).** Every cost figure in items 1 through 8 is a COLD
   unit: `cache_read` was 0 on all of them. That is the wrong unit for a stage-3 style run.
   `test:idor` alone is 18 fixtures at N=5 in one process, so it is ONE cold call and 89 warm
   ones. Costing it with a cold figure overstates it by roughly 2x.

   Measured on `fixtures/idor/positive/02-express.ts`, two real calls back to back in one
   process (artifact `docs/measurements/idor-percall-2026-07-22.json`, spend $0.03199755):

   | unit | USD | input | output | cacheCreation | cacheRead |
   |---|---:|---:|---:|---:|---:|
   | cold | 0.02047125 | 1,235 | 450 | 2,671 | 0 |
   | warm | 0.0115263 | 1,235 | 468 | 0 | 2,671 |

   **The cache term is a CONSTANT.** `cacheCreationInputTokens` was 2,671 on this call and on
   both prior idor captures, because it is the idor system prompt and nothing else. So the
   cold-minus-warm surcharge is exactly `2671 * 3 * (1.25 - 0.10) / 1e6` = **$0.00921495**, and
   the observed $0.00894495 is that constant minus the 18 extra output tokens on call 2. This
   supersedes the worst-case formula in items 4 and 8 with an exact one:

   ```
   cost_d(N) = (F_d x N) x W_d  +  P_d x 0.00921495
   ```

   one cold surcharge per PROCESS per DETECTOR, everything else warm. Item 8 was right that the
   premium is per distinct detector; what it could not say, because the warm unit did not exist
   yet, is that the premium is a surcharge over a warm baseline rather than the price of a call.

   **Method, and the trap it avoided.** The figures come from the raw `message.usage` via
   `lastCallCost`, never from the harness `estimatedCostUsd`. A free `FIXOR_REPLAY=1` rehearsal
   was run BEFORE spending and FAILED, catching that a direct `analyzeFile` call builds a
   different user message than `detect()` plus `buildSyntheticDiff` (which strips trailing blank
   lines), so the two produce different request keys. The paid run would otherwise have measured
   a request stage 3 never sends. Rule for the next paid measurement: enter by the same door as
   the thing you are costing, and prove it with a keyless replay rehearsal, which costs nothing
   and fails loudly when the door is wrong.

   **Do not turn this into a new flat constant.** $0.0115263 is one fixture's warm unit, chosen
   slightly above median with two pairs, where output tokens are about 61 percent of the unit.
   One-verdict fixtures and negatives will be lower. The lesson of item 4 applies to this number
   too: report the measured unit with its scope, not a single figure multiplied across a corpus.

   **UPDATE 2026-07-23 (PR #120): the harness now SELF-REPORTS measured cost.** Items 1 through 8
   above are hand-arithmetic and owner testimony because, at the time, the harness could only
   multiply a count by a constant. That is fixed. `runStabilityHarness` now sums the real
   per-call USD from the PR1 ledger and reports it in three labelled modes (MEASURED, NOT
   MEASURED with a `$0.00` actual, MIXED), so a live stage-3 run emits its own measured cost with
   no constant. The hand-arithmetic in this section is no longer the only way to get the number;
   it stands as the record of how the figure was derived before the harness could. Item 4's
   warning against the harness's PROJECTED-manifest figure still stands, but for a different
   projection: that one lives in `replay-harness`, not the stability harness.

## Live detection-quality measurements

The first live measurement of detection QUALITY (not wiring) on real third-party code.
Distinct from the recording-cost lessons above: those concern fixture recording, this concerns
whether the shipped detectors actually find real bugs.

### Run 1 - scan-and-action backend, 4 files (first live run)

Target: a read-only clone of the `tornidomaroc-web/scan-and-action` backend. Scope was four
files chosen for known vulnerability shape:
`apps/backend/src/controllers/documentController.ts` (385 LOC; request-derived ids flowing into
Prisma lookups. CORRECTION, see L-001: an earlier revision of this file called two of these
sites unscoped IDOR. They are not. The file contains NO IDOR),
`apps/backend/src/controllers/webhookController.ts` (a correctly verified Paddle HMAC webhook),
`apps/backend/src/routes/documentRoutes.ts` (routes guarded only by a parent-mounted global
`authMiddleware`), and `apps/backend/src/middleware/authMiddleware.ts`.

Driven through the real `cli/scan.ts` detector loop (`SHIPPING_DETECTOR_IDS` filter plus
`resolveRemixRouteGuard`), one warm process, shipped path only: `FIXOR_ESCALATE_MEDIUM`,
`FIXOR_ADMIN_CHECK_LLM_OPT_IN`, and `FIXOR_SECRETS_LLM_OPT_IN` all unset. Call count was
predicted first by a zero-call stubbed dry run and matched exactly.

**Calls: 3 of a possible 24** (6 detectors x 4 files). All others short-circuited at their
prefilters.

| # | detector | file | input | output | cache write | cache read | cost |
|---|---|---|---|---|---|---|---|
| 1 | idor | documentController.ts | 4,839 | 467 | 2,671 | 0 | $0.031538 |
| 2 | auth-bypass | documentRoutes.ts | 1,280 | 364 | 4,495 | 0 | $0.026156 |
| 3 | admin-check | documentRoutes.ts | 1,449 | 227 | 3,967 | 0 | $0.022628 |
|   |  | **total** |  |  |  |  | **$0.080323** |

**MEASURED total spend: $0.080323.** This is measured, not attested: computed from the raw
`message.usage` on each API response at $3/$15 per Mtok with a 1.25x cache-write and 0.10x
cache-read multiplier. Fixor's own `calculateCost()` (`services/cost-tracking.service.ts`)
agreed to the last decimal on all three calls, which independently validates its price table.
Note the contrast with the recording-spend figures in the section above: those are owner
testimony, this one is reproducible from the response payloads.

A pre-run estimate of about $0.04 was made and was WRONG by 2x. It assumed a warm process
would amortize the system-prompt cache across the run. It does not (see the cost-model
correction below). Record the measured number; the estimate is retained only as the thing the
run disproved.

### Cost-model correction (amends "Recording-cost lessons" items 1 and 4)

`cache_read` was **0 on all three calls**. Prompt caching is a prefix match keyed on the system
prompt, and the three calls come from three DIFFERENT detectors with three DIFFERENT system
prompts. They are three separate cache entries with zero reuse.

- A single warm process does NOT amortize the cache across distinct detectors. It amortizes
  only across repeated calls to the SAME detector. Lesson 1's "record every fixture for a
  detector in ONE process" is still correct, because that is a single-detector batch. Its
  generalization ("the premium is paid once per process regardless of size") is not: a
  multi-detector process pays once PER DETECTOR.
- The write premium was therefore paid 3x and bought nothing. Its true magnitude is the 0.25x
  surcharge over base on the cached tokens: 11,133 tokens x $3/Mtok x 0.25 = **$0.008350**
  across the whole run. That is the real size of the "premium", not the ~$0.0136 per-process
  figure, which measured something else (a whole cache write, not the surcharge).
- Lesson 4's worst-case formula, `(n x highest observed warm call) + one cache-write premium`,
  under-counts any multi-detector run. It needs one premium PER DISTINCT DETECTOR invoked.

**This run measured a COLD-call unit, not a warm-call unit.** Mean $0.0268, range $0.0226 to
$0.0315, all three calls cold. Zero cache reuse was structurally guaranteed here because each
detector fired at most once. **UPDATE 2026-07-22: the warm-call unit is now MEASURED for idor.**
The sentence that stood here, "The warm-call unit remains UNMEASURED", was true when written and
is now false; it is replaced rather than deleted, per this file's convention. Measured warm unit
for idor is **$0.0115263** against a cold **$0.02047125** on the same fixture in one process
(recording-cost lessons item 9; artifact `docs/measurements/idor-percall-2026-07-22.json`). The
warm unit is about 56 percent of the cold one, and the difference is the fixed cache surcharge
$0.00921495. This is measured for idor ONLY; the other five detectors' warm units remain
unmeasured, and the 0.00828 constant used for four of them has not been decomposed into cold and
warm. **As of PR #120 the C/W model here is the harness's PROJECTION fallback, not its cost
path**: a live run reports real summed cost from the ledger, and this model is used only to
project a would-cost-live figure when no real usage exists. The original requirement below is
what the idor measurement satisfied. Measuring it requires a
scope where one detector fires on two or more files inside the 5-minute cache TTL.

**UPDATE 2026-07-24 (PR A): `pricedCalls` now means "usage was present", not "the success path
ran".** The MEASURED versus NOT-MEASURED versus MIXED mode is selected purely by comparing
`pricedCalls` to `calls`, so a MEASURED reading is only as trustworthy as the priced count. Before
PR A, a successful call with no `message.usage` block still incremented `pricedCalls` at a
fabricated $0.00, which the mode logic would read as a real MEASURED figure. PR A guards the ledger
write on `usage` at the `callClaude` chokepoint, so an absent-usage success now counts toward
`calls` but not `pricedCalls`, and the harness reports NOT MEASURED or MIXED instead of a fabricated
MEASURED. See the RESOLVED bullet in Priority 1c for the measured proof. This changes no observed
count in `measure:stage3-calls`, whose canned response carries a zeroed-but-present usage block.

### Detection-quality result: 3 calls, $0.080323, zero model-emitted findings

Every one of the three model calls returned `ok=true` and emitted zero findings. The only
finding the entire scan produced came from a detector that made no model call at all
(secrets-exposure, via its regex plus deterministic `llm-bypass` path; see L-002).

**RETRACTED, then RESOLVED. Read L-001 before anything else in this section.** Run 1 was first
written up as "the cause is unresolved; it is either a model judgment or a wiring bug", and
then rewritten as "a prefilter recall defect: the vulnerable code was never sent to the model."
**Both write-ups were wrong, and the second one was wrong because of a reporting error in this
file.** There was no vulnerable code. See the correction in L-001.

**MEASURED (the correction).** `documentController.ts` contains NO IDOR. The two sites this
file previously called "unscoped" are GUARDED by a preceding scoped read plus a 404:
- line 191 (`document.update({ where: { id } })`) is preceded at lines 181-188 by
  `findFirst({ where: { id, organizationId } })` and `if (!doc) return 404`. The source comment
  at line 180 says so explicitly: "We use findFirst then update if we want to be 100% sure of
  ownership".
- line 333 (`findUnique({ where: { id: documentId } })`) is preceded at lines 263-269 by the
  identical scoped read plus 404.
Every other DB call in the file is directly organization-scoped, or keyed on
`req.user.organizationId`, which is session-derived and not request-derived.

**So idor's zero-finding was CORRECT.** Not "the right outcome for the wrong reason". Correct.
There was nothing to find. Of the three candidate sites idor did send to the model, all three
are scoped reads, and it cleared all three. That is a genuine, if small, PRECISION success, and
it is the only judgment idor has actually been observed to make. Note the limit precisely: idor
never considered the two guarded writes at all, because ORM writes are not sinks (L-006). The
credit is for what it judged, not for the file as a whole.

**What Run 1 therefore did and did not establish.** It did NOT establish a recall failure. It
did NOT establish a detection defect of any kind. It established that the harness works, that
the cost model was wrong (see the correction above), and that a scan of correct code correctly
produces nothing. As of Run 1, Fixor had never been measured against a real vulnerability; that
gate was later DISCHARGED by the langflow C run (2026-07-19), on which idor returned
`isVulnerable: true` at HIGH (see L-010).

The structural gaps the void demonstration accidentally surfaced (L-006, L-007, L-009) are
verified from Fixor's SOURCE and remain true. L-007 and L-009 are UNWITNESSED, not
demonstrated. L-006 is no longer: it was WITNESSED under execution on 2026-07-17
(`IDOR-STRUCTURE-EXPOSURE.md`). Restated precisely: we have ZERO demonstrated missed
vulnerabilities IN REAL CODE, and ONE on a CONSTRUCTED input whose prevalence in real code is
unknown (L-006; deferred to E').

**Still UNVERIFIABLE: admin-check.** Its zero-finding on `documentRoutes.ts` was never
attributed. It may have judged correctly or silently discarded a verdict. The L-005 harness can
now settle this on any future run.

The one Run 1 call whose reasoning we DID capture is auth-bypass (see L-003).

See Priority 1d (L-001 through L-010, surfaced by Run 1), Priority 1e (L-011, surfaced by the
zero-spend structural rig), and Priority 1f (L-012 and L-013, reach / market-fit, structural
measurement).

### Temperature-0 is stable on the STRUCTURED verdict and variable in PROSE (n=1, 2026-07-22)

Incidental to the idor per-call cost measurement, at no extra call. Not a detector finding and
carries no `L-` id; recorded here because it sharpens a distinction the stability claims in this
file do not currently draw.

The live call reproduced the frozen recording for the same fixture, made twelve days earlier
(`fixtures/replay/idor-multi/`, recorded 2026-07-10), on EVERY structured field: both verdicts
`isVulnerable: true`, `confidence: "high"`, `callerAuth: "unclear"`, `operationClass:
"user_resource"`. The free-text `reasoning` and `suggestedFix` differ, so the tool input is not
byte-identical.

Sharper, from within the run itself: the two paid calls were seconds apart, same process,
`temperature: 0`, byte-identical request, and returned **450 versus 468 output tokens**. So
run-to-run prose variation at temperature 0 is directly observed, while the decision the
pipeline actually consumes did not move.

**What this does and does not say.** It does NOT disturb L-010's n=1 caveat, which rests on the
absence of repeated sampling of a real-world verdict and is untouched by one fixture
observation. It does NOT contradict the existing stability measurements (F-012 refuted, 12/12
HIGH; Phase 3D auth-bypass 6/6): those measured structured verdicts, which is the thing that
held here too. What it adds is that "deterministic at temperature 0" should be stated about the
STRUCTURED decision only. Anything that diffs raw model text, including a future recording
comparison, should expect prose drift and compare parsed fields instead. The replay gate already
does the right thing here, since it keys on the request rather than the response text.

## Current readiness verdict

**NOT-READY (F-004 is scoped work; detection is now demonstrated once on a real vulnerability but
not yet shown stable or cross-framework, so L-010 is a non-gating caveat and F-004 is the sole
substantive gate).**

The audit (`READINESS-AUDIT.md`) states that items 1 and 2 of its ordered work gate a
clean READY: item 1 was F-001, item 2 is F-004. F-001 is now RESOLVED. L-010, formerly the second
READY-gating blocker, is LIFTED PARTIAL and demoted to a non-gating caveat (see its body below),
so the sole substantive READY-gating blocker is now F-004.

**CORRECTION of the gate merged on `e394a09`.** That revision gated READY on L-006 + L-007 as
"confirmed recall defects", hardened from a provisional L-001 gate. **That gate was VOID.** It
rested on a demonstrated recall failure that did not occur: the file it was demonstrated on
contains no IDOR (see L-001). L-006, L-007, and L-009 are demoted to OPEN, NON-gating
structural gaps. They are real and they are verified from source. L-007 and L-009 are
UNWITNESSED. Gating READY on a recall failure we never observed would be dishonest in the other
direction.

**UPDATE 2026-07-17: L-006 is no longer UNWITNESSED, and stays NON-gating for a DIFFERENT
reason.** A genuine unguarded write-variant IDOR, constructed as the exact shape this tracker
hypothesised at the L-006 entry, was driven through the real `analyzeFile` and dropped before
the model (`IDOR-STRUCTURE-EXPOSURE.md`). That IS a demonstrated missed vulnerability — the
thing "UNWITNESSED" denies — so the word is retired for L-006 and the sentence above no longer
covers it. **The demotion survives, but not on its original basis.** What keeps L-006 non-gating
is not that we never saw the miss; it is that the miss is CONDITIONAL. It proves that IF
write-with-no-read code exists, Fixor misses it 100% of the time. Whether that shape occurs in
ICP code is L-006 PREVALENCE, which is UNKNOWN and DEFERRED to E'. If prevalence is zero the
miss costs nothing. The gate question for L-006 is now explicitly "does this shape exist in ICP
repos?", and E' answers it. Witnessing exposure does not gate READY; only a demonstrated miss
on REAL code would, and this is not one.

The void L-006 + L-007 gate was REPLACED by L-010 (detection unproven on a real vulnerability),
not lifted. L-010 has since itself been LIFTED PARTIAL: the langflow C run demonstrated detection
once (see L-010's body). READY no longer stays blocked on "never measured"; it stays NOT-READY on
F-004 alone, with L-010 carrying a caveat that detection is not yet shown stable or
cross-framework. Untested became tested-once, not failed.

**Deliberate divergence from the audit's gate list.** The audit's formal gate is items 1 and
2 only. L-010 is not an audit item: it was surfaced by live detection-quality measurement
(see "Live detection-quality measurements"), a source the audit did not have. This tracker's
gate is therefore intentionally BROADER than `READINESS-AUDIT.md`'s. (CORRECTION of `346ed45`:
the extra gate here was L-001; L-001 is now retracted, so it is carried by L-010.) That
divergence is recorded on purpose and is not an inconsistency to be reconciled away by
narrowing this list back to the audit's. `READINESS-AUDIT.md` is left unedited; it remains an
accurate record of what the audit itself gated.

**UPDATE 2026-07-19: the divergence has since COLLAPSED.** L-010, the one extra gate that made
this tracker's list broader than the audit's, is now LIFTED PARTIAL and non-gating (the langflow
C run demonstrated detection once). With L-010 no longer gating, this tracker's substantive
READY gate is once again F-004 alone, the same as the audit's item 2. The block above is retained
as the record of why the lists diverged while they did.

- **F-004 - the live-LLM detection brain is guarded by a deterministic gate on every
  detector, and by nothing that tests model judgment.**
  All six detectors (env-exposure, webhook-unverified, auth-bypass, admin-check, idor, and
  secrets-exposure) are now covered by a deterministic CI gate, so **stage 2 is COMPLETE**.
  Stage 1 is merged (PR #77) and stage 2 sub-steps 2a (env-exposure, PR #79), 2b.0
  (shared harness, PR #81/#82), 2b.1 (webhook-unverified, PR #83/#84/#85), 2b.2 (auth-bypass,
  PR #87/#88/#89), 2b.3 (admin-check, PR #90/#91/#92), 2b.4 (idor, PR #95/#96/#97), and 2b.5
  (secrets-exposure, PR #115) are all merged. **F-004 is still NOT closed. Stage 3 step 3 (the
  opt-in live model-judgment workflow file) is now MERGED (PR #121, squash `419c6824`) but has
  NEVER executed; merging that workflow did NOT lift F-004, because a merged workflow that has
  never run closes nothing. F-004 stays OPEN pending a green RUN.**
  (Pointer, 2026-08-02: stage 3 HAS since executed and one detector passed live; "a green RUN"
  means across all six. See the UPDATE at the Priority 1 F-004 header.)
  *Pointer, 2026-08-14: the six named just above is the SHIPPING DETECTOR set and is correct here.
  Stage 3's six is a different set, swapping `secrets-exposure` for `idor-tenant`. Do not carry this
  referent into a stage-3 sentence. See the 2026-08-14 "WHAT THE SIX ARE" annotation in DONE.*

  Six of six detectors gated is progress, not readiness. Every gate landed so far is a
  wiring-and-parsing gate: none of them verifies detection quality. Stage 3 (live) has now
  produced its first datapoint (see "Live detection-quality measurements"). CORRECTION of a
  claim merged on `346ed45`: an earlier revision read this as "3 model calls emitted zero
  findings, including on a file with a known IDOR, and the reason is unresolved for all three",
  and called it the opposite of reassuring. The premise was false. The scanned file contained
  no IDOR (see L-001), so zero findings were correct on it and no detector was tested against a
  real vulnerability. The honest reading is narrower: the run proved the harness runs and that
  correct code produces nothing; detection quality remains unproven (L-010). F-004 stays
  NOT-READY.

  Note on wording: "covered by a deterministic CI gate" is a single phrase covering THREE
  different instruments, and the distinction is structural, not cosmetic. It is decided by how
  much of a detector's shipped path reaches the model:
  - **Replay gate only** (4): env-exposure, webhook-unverified, auth-bypass, idor. Every
    fixture reaches `callClaude`, so a recorded response covers the whole corpus.
  - **Both gates** (1): admin-check. It is MIXED: 30 fixtures reach the model and are covered
    by replay, while 12 terminate before it (3 pre-model drops, 9 Option G bypass) and are
    covered by a free deterministic gate. A replay gate alone cannot cover it (see the 2b.3
    entry).
  - **Free deterministic gate ALONE** (1): secrets-exposure. `registry.ts` constructs it with
    `llmValidation` false, so NO fixture reaches the model and a replay gate is not merely
    unnecessary but structurally impossible: no request means no key to record under, and
    `runReplayGate` asserts exact manifest coverage. This is a third shape, not a variant of
    the other two, and it is why 2b.5 cost $0 and shipped as one PR rather than two.

- **L-010 (READY gate - LIFTED PARTIAL, with caveat; NOT a defect) - detection DEMONSTRATED
  once on a real vulnerability; stability and cross-framework reach NOT established.**
  The existence gate this item held (Fixor had never been measured against a real vulnerability)
  is DISCHARGED. What one HIGH true positive does NOT prove is kept open below as a caveat, not
  closed. It is a non-gating caveat: F-004 is now the sole substantive READY gate.

  LIFTED ON INSPECTABLE EVIDENCE (2026-07-19; capture `test-output/cve-repro/realcall.out`,
  driver `test-output/cve-repro/real-call-driver.js`). The L-005 harness ran live (key present,
  no replay lock, exactly one `callClaude`) over a GENUINE, unguarded, ground-truthed IDOR:
  `langflow` `src/backend/base/langflow/api/v1/monitor.py`, pinned parent
  `4a9866696ce7576f499f925f734284dbcced025f`, candidate pair source L111 (`update_message`) to
  sink L117 (`session.get(MessageTable, message_id)`). idor returned, verbatim from the captured
  `toolInput`:
  - `isVulnerable: true`
  - `confidence: "high"`
  - `operationClass: "user_resource"`
  - `callerAuth: "authenticated"`
  - `ruleId: idor-fastapi_typed_path_param-sqlalchemy_session_get`
  - `systemPromptFingerprint: 5f5129f12b11` (the committed idor prompt)

  Ground truth, by reading the guard: the parent fetches by raw `message_id` under generic
  `Depends(get_current_active_user)` with no ownership filter and no post-fetch check, while
  sibling handlers scope by `Flow.user_id == current_user.id`; the fix adds
  `get_message_for_user(session, current_user.id, message_id)`. The finding is correct.

  COST: `$0.02712525`, real usage, cold call (`cacheReadInputTokens` 0; model
  `claude-sonnet-4-6`; input 4423 / output 256 / cacheCreation 2671). One observation.

  RETIRED: the sentence "no detector in this engine has yet been shown to catch a real
  vulnerability" is now FALSE and is removed. idor has been shown to catch one real
  vulnerability.

  **What this does NOT prove (why L-010 carries a caveat rather than closing clean):**
  - n=1, a SINGLE sample, so STABILITY under resampling is UNESTABLISHED. The standing
    convention in `How we work` (repeated sampling before a HIGH is entered as stable; the
    F-008 lesson) means one HIGH is not a stable verdict, and this one has not been
    repeat-sampled. The caveat rests on the ABSENCE of resampling, NOT on any observed
    instability. **CORRECTION of a claim merged on `c1f0204` (#112).** That revision justified
    this bullet with "F-012 records real temperature-0 non-determinism on an IDOR verdict".
    **That is false.** F-012 was REFUTED in Phase 3C: the anon-IDOR verdict was re-measured
    12/12 HIGH across both engines on byte-identical input and is stable at `temperature: 0`
    (the F-012 row and the Phase 3C section of `READINESS-FINDINGS.md`). No detector-verdict
    instability at `temperature: 0` has been observed anywhere in this project; both
    repeated-sampling measurements on record went the other way, on two different detectors
    (F-012/F-008: idor, 12/12 HIGH across both engines; Phase 3D: auth-bypass, 6/6 per engine,
    CONFIRMED STABLE). The caveat SURVIVES unchanged on the n=1 ground alone; only its
    stated reason was wrong. L-010's status is untouched by this correction: still LIFTED
    PARTIAL and non-gating, with F-004 the sole substantive READY gate.
  - CROSS-FRAMEWORK detection is UNESTABLISHED. The success is on the FastAPI path-param to
    `session.get` idiom (the `ruleId` says so). L-013 measures that the prefilter reaches ONLY
    that idiom cleanly and is structurally blind to service-layer sinks and cross-file flows. So
    this proves detection on the one idiom the detector reaches, and nothing about the idioms
    L-013 shows it misses.

**CORRECTION of a claim merged on `e394a09`.** That revision stated "Recall is NO LONGER clean,
and this is now CONFIRMED rather than suspected", on the basis that a file with two unscoped
`where` clauses was scanned and nothing was emitted. **The premise was false.** Both sites are
guarded by a preceding scoped read plus a 404 (see L-001). Nothing was missed, because there
was nothing to miss.

Recall is therefore NEITHER proven clean NOR proven broken. The earlier claim that "no missed
exploit survives re-measurement" is still withdrawn, but for a different and weaker reason than
that revision gave: not because a miss was found, but because the only live measurement so far
ran against correct code and so could not have found one. Recall has since been MEASURED ONCE, on
one FastAPI-idiom target (the langflow C run, a true positive idor caught; see L-010); broader
recall across other idioms and under repeated sampling remains unmeasured. The remaining
non-gating items are precision, signal-hygiene,
coverage-integrity, and the three structural gaps L-006, L-007, and L-009. **UPDATE
2026-08-02 (PR #141, squash `38d5c7ca`, then PR #143, squash `7cbc3893`): coverage-integrity
AS F-002 AND F-003 SCOPED IT is now closed on both engines and leaves this list.** #141
closed F-003 and F-002's Engine A half; #143 closed F-002's Engine B half, so on the CLI and
on the webhook path alike a thrown detector degrades the run and its zero findings cannot
read as clean. This annotation supersedes the 2026-08-01 one, which read "HALF closed and
stays on this list for its other half"; that half is the half #143 closed. What does NOT
leave the list is coverage-integrity in general: F-014 is a live input-fidelity gap on
Engine A, found while verifying the engine-symmetry claim #143 makes, and the scoped phrase
above is the reason it needs its own row rather than reopening this one. None of this moves
the READY gate, which is still F-004 alone.

---

## DONE

- **F-001 RESOLVED - PR #75, squash `5e26b00e16d42822b882fe397ff30191fe3f34a6`.**
  Engine B (`runAuditorWorkflow`) now resolves ancestor `_layout` guards over the PR
  head and forwards `sidecarsByPath` into `detect()` at `workflows/auditor-workflow.ts`,
  so a correctly parent-layout-gated route is no longer a HIGH false positive on the
  shipped webhook path. Regression guarded by the committed fixture
  `fixtures/f001-layout-guard/` plus `src/test/test-route-guard-webhook-wiring.ts`
  (deterministic, in `test:ci`) and `src/test/test-f001-webhook-parity.ts` (opt-in live).

- **Branch protection on `main` established and proven real.** It was found ABSENT
  (the branch returned 404 "Branch not protected"), then enforced via the API with:
  required status checks `build + typecheck + tests (20.x)`, `build + typecheck + tests
  (22.x)`, `gitleaks + pattern scan` (strict off); `enforce_admins: true`; required PR
  reviews with approving count 0; no force-push, no deletion. Proven non-bypassable by a
  409 on an attempted direct commit to `main`: "Changes must be made through a pull
  request. 3 of 3 required status checks are expected." (Settings change, no PR/commit.)

- **F-001 ledger reconciliation - PR #76, squash `c7e7cfed35bfc0852db025bab231e8c97a51de00`.**
  Marked F-001 RESOLVED in `READINESS-FINDINGS.md` and reworded the banner from
  DIAGNOSIS-ONLY to REMEDIATION STARTED. Docs only.

- **F-004 stage 1 quick wins MERGED - PR #77, squash
  `e3aa4222b0cf35787730b68e74ecace9394b41f5`.** Exact scope, and only this scope:
  1. Added the already-deterministic, keyless `test:real-shape` to the `test:ci`
     enumeration (route-def reachability coverage, free).
  2. Converted the 15 live-LLM detector tests from hard-fail (`process.exit(1)` or a
     thrown harness error) to a clean skip (exit 0 with a "SKIPPED: no API key" line)
     when `ANTHROPIC_API_KEY` is absent, matching `test:f001-parity`. Key-present
     assertions unchanged.
  3. Fixed the stale `ci.yml` comment that referenced `npm test` and the nonexistent
     `test:xss/cmdi/pt` scripts.
  This does NOT add live detection to CI and does NOT by itself close F-004: it is
  stage 1 of the hybrid; stages 2 and 3 remain in the deferred worklist below.

- **Roadmap first landed - PR #78, squash `a37c766b33ad0e37b2f4a9a08385fddb2491264a`.**
  The initial `REMEDIATION-PROGRESS.md` living roadmap. Documentation only.

- **F-004 stage 2 sub-step 2a MERGED - PR #79, squash
  `f2abd102aa4bdfb4938d07b611ac881674dc6238`.** A deterministic, free replay gate for the
  env-exposure detector. Exact scope:
  1. A record/replay shim (`src/analysis-engine/llm-replay.ts`) wired at the single
     `callClaude` choke point (`anthropic-client.ts`), keyed by a SHA-256 over the
     canonical request shape (model, system, messages, tool). In replay mode it returns
     the recorded response and short-circuits before any client is constructed: no key,
     no network, no spend. A missing or key-drifted fixture fails loud
     (`ReplayFixtureMissing`), never a silent live call.
  2. 17 recorded env-exposure fixtures under `fixtures/replay/env-exposure-multi/`, one
     per LLM-reaching fixture. Recorded once locally on the owner's key at a one-time cost
     of ~$0.133; recording is the only path that spends and never runs in CI.
  3. A dedicated keyless replay round-trip test (`test:replay-env-exposure`) that rebuilds
     each synthetic diff, runs the real detector in replay mode, and asserts
     `flagged === meta.expectedFlagged` per fixture, with a completeness manifest so a
     deleted or renamed recording fails loud rather than silently shrinking coverage.
  4. The shim safety guard test (`test:replay-guard`) proving no-flag `callClaude` stays
     byte-identical to pre-shim behavior.
  Both tests are wired into `test:ci` and were verified running keyless (no key, no
  network) on the GitHub runners for the post-merge commit (node 20.x and 22.x green).
  This is a wiring-and-parsing gate only: it does NOT verify detection quality or model
  behavior, and does NOT by itself close F-004; sub-step 2b and stage 3 remain below.

- **F-004 2a-merged tracker update MERGED - PR #80, squash
  `9f3c2db8234838c9f7a9bc6b81fda1ab152cde6b`.** Documentation only: recorded F-004 stage 2
  sub-step 2a as merged and re-scoped the remaining F-004 work (2b and stage 3).

- **F-004 stage 2 sub-step 2b.0 MERGED - PR #81, squash
  `b83e066b4c52ac39dff89d87f534aeb66f6454d7`.** A test-infrastructure refactor that
  generalizes the stage-2a env-exposure replay gate into a shared, parameterized harness so
  the remaining detectors plug in as specs. Exact scope:
  1. Adds `src/test/replay-harness.ts`: the parameterized engine, with the byte-frozen
     `loadFixture`/`buildSyntheticDiff` moved verbatim from 2a (their exact bytes preserve
     every recorded request key), plus `recordFixtures`, `runReplayGate`, the
     `DetectorReplaySpec`/`Layout`/`OutcomeAssertion` contracts, `positiveNegativeLayout`
     with an optional `loadSidecars` hook for a future idor spec, `flaggedOutcome`, and
     `assertEscalationUnset`.
  2. Adds `src/test/specs/env-exposure.replay-spec.ts`: env-exposure expressed as one spec,
     every 2a value (detector id, the 17-fixture manifest, the expected-flagged map, the
     MEDIUM-ceiling notes, the positive/negative layout) carried over unchanged.
  3. Reduces the two 2a files (`record-env-exposure-fixtures.ts`,
     `test-replay-env-exposure.ts`) to thin delegators over the shared harness
     (net -503/+47 on those two).
  4. Deliberate net-new behavior: `assertEscalationUnset` keeps `FIXOR_ESCALATE_MEDIUM`
     unset inside the harness, hard-stopping the colon-in-callerId Windows footgun (an
     escalation call is tagged `escalation:<detectorId>`, whose colon is an invalid Windows
     path segment for a fixture dir). CI never sets the flag, so all 17 outcomes are
     unchanged.
  This is a test-infrastructure refactor only: it changes no CI, no production code, and no
  detection behavior. The env-exposure gate still reproduces all 17 frozen recordings (11
  positives incl. two MEDIUM-ceiling flagged:false, 6 negatives), confirmed green keyless on
  the GitHub runners for the merge (node 20.x and 22.x). It does NOT by itself close F-004;
  sub-steps 2b.1-2b.5 and stage 3 remain below.

- **F-004 2b.0-merged tracker update MERGED - PR #82, squash
  `f18d43d9094cc73072b8637a0b82d3aee4fe8d6e`.** Documentation only: recorded F-004 stage 2
  sub-step 2b.0 as merged and corrected the status of PR #80. No code, test, or CI change.

- **F-004 stage 2 sub-step 2b.1 (webhook-unverified replay gate) MERGED - three PRs landed
  in order, #83 then #84 then #85.** The second detector to plug into the shared harness,
  taken from structure to an enforced CI guard:
  1. **PR #83, squash `d3b00142df7bd0024818963d0715e98d5e5e3ff0`** - the webhook-unverified
     replay spec plus lane-path support in the shared harness: `verdictLaneOutcome` reads
     the diagnostic verdict off `detector.lastDiagnostics[0].verdict`, an optional
     `expectedLane` per id, and a hardened `loadRecordings`. Structure only; the gate was
     not yet wired and the recordings dir was still empty, so running it failed loud.
  2. **PR #84, squash `b2fd53601b968de3e444f33f3df2df28c167232d`** - the 34 recorded
     fixtures under `fixtures/replay/webhook-unverified-multi/`: 16 HIGH positives, 3
     MEDIUM/review-queue anchors (positive/10 go-github eq-compare, reclassified from a HIGH
     positive to a review-queue anchor alongside negatives 14 and 15 because it verifies the
     HMAC but uses a non-constant-time compare), and 15 not-flagged negatives; plus a
     `.gitattributes` pinning `fixtures/replay/**/*.json` to LF. Recorded once locally on the
     owner's key at a one-time cost of ~$0.248; recording never runs in CI.
  3. **PR #85, squash `456c639fe2091f92fdb6eaa0182c8a6cb25ecb52`** - wired the gate into
     `test:ci` as its final step (a `test:replay-webhook-unverified` script mirroring
     `test:replay-env-exposure`). It runs keyless and offline on both node 20.x and 22.x
     required checks with no workflow YAML change, and `assertEscalationUnset` holds on the
     runners. Verified green keyless on the GitHub runners for the merge.
  Net: the webhook-unverified replay gate is now an enforced CI guard on `main`. Like the
  env-exposure gate it is a wiring-and-parsing gate only (not detection quality), and it did
  NOT by itself close F-004; as of that merge, sub-steps 2b.2-2b.5 and stage 3 remained.
  (Corrected: this line previously read "2b.3-2b.5", which silently dropped 2b.2, still
  pending at the time.)

- **F-004 2b.1-merged tracker update MERGED - PR #86, squash
  `0321755b258f578c3852f9dfb1f5c73eb6bb68b1`.** Documentation only: recorded F-004 stage 2
  sub-step 2b.1 as merged. No code, test, or CI change.

- **F-004 stage 2 sub-step 2b.2 (auth-bypass replay gate) MERGED - two PRs landed in order,
  #87 then #88.** The third detector to plug into the shared harness, taken from recorded
  fixtures to an enforced CI guard:
  1. **PR #87, squash `526841bd1e540874d5e5fc77e0848ac3f894fbe4`** - the auth-bypass replay
     spec (`src/test/specs/auth-bypass.replay-spec.ts`), its recorder, its keyless
     entrypoint, and 37 recorded fixtures under `fixtures/replay/auth-bypass-multi/`.
     The source corpus is 45 files (22 positives + 23 negatives); 37 of them are
     model-reaching and therefore recordable, and 8 negatives are excluded because
     auth-bypass drops them before `callClaude` ever runs:
     - **6 zero-prefilter** (`prefilterRegex` returns 0 hits, so `analyzeFile`
       short-circuits): negatives 02, 03, 08, 09, 10, 19. (Negative/02 also sits on a
       `SKIP_PATH_RE` path, `scripts/dev/`, so it is doubly excluded; it is counted once,
       here.) Negative/19 is a Remix utility module outside `app/routes/`, the direct
       analog of webhook-unverified negative/18.
     - **2 via `SKIP_PATH_RE` at `detect()`** (dropped on path before the prefilter runs):
       negative/05 (`scripts/seed/seed-uploads.js`) and negative/07 (`tests/conftest.py`).
     Recorded one-shot clean, 37/37 against designed intent: all 22 positives flagged
     `isVulnerable:true@high`, all 15 model-reaching negatives not flagged. ZERO cases
     landed off-class, so `EXPECTED_LANE` is empty (`{}`): none of the three not-flagged
     lanes (LOW confidence, MEDIUM review-queue, H7 `laneDeferral`) fired on this corpus.
     Those lane anchors live in `fixtures/real-shape` (exercised by
     `test-auth-bypass-lane.ts`), not here. Recorded once locally on the owner's key at a
     one-time actual cost of $0.31472 (pre-record estimate was $0.27-0.35); recording is
     the only path that spends and never runs in CI.
  2. **PR #88, squash `9285ea6db00d3c5c081b81a4a39b09977cc41031`** - wired
     `test:replay-auth-bypass` into `test:ci` as the final step of the chain, keeping the
     `test:replay-*` group contiguous at the tail (a one-line change; the npm script itself
     already existed from #87). Verified from the GitHub runner job logs, not merely from a
     green check mark, that the gate executes in-chain keyless and offline on both node 20.x
     and 22.x required checks, printing `Mode: replay, offline, no key, no network, no DB.`
     and `recordings cover exactly the 37-fixture manifest`, with `assertEscalationUnset`
     holding on the runners. No workflow YAML change.
  Net: the auth-bypass replay gate is now an enforced CI guard on `main`. Like the
  env-exposure and webhook-unverified gates it is a wiring-and-parsing gate only (not
  detection quality), and it did NOT by itself close F-004; as of that merge, sub-steps
  2b.3-2b.5 and stage 3 remained.

  **Durable count note (do not re-derive wrongly).** The recordable count for auth-bypass is
  **37, not the ~39 first estimated.** The ~39 over-counted by including negatives 05 and 07,
  which DO trigger the prefilter regex but are dropped on path by `SKIP_PATH_RE` inside
  `detect()` before the model is ever reached. Any count derived from the prefilter alone
  over-includes them. The authoritative number is the 37-entry manifest in
  `auth-bypass.replay-spec.ts`, which the gate asserts for completeness on every CI run.

- **F-004 2b.2-merged tracker update MERGED - PR #89, squash
  `aa117a02a7ebb263942aeb802a3aea544d78551b`.** Documentation only: recorded F-004 stage 2
  sub-step 2b.2 as merged. No code, test, or CI change. (Corrected: this PR was previously
  listed under IN REVIEW; it merged 2026-07-09.)

- **F-004 stage 2 sub-step 2b.3 (admin-check) MERGED - THREE PRs landed in order, #90 then
  #91 then #92.** The fourth detector gated, and the FIRST that needed **two** gates rather
  than one. Unlike 2b.1 and 2b.2, admin-check reaches findings on the shipped path both with
  and without a model call, so no single instrument covers it.
  1. **PR #90, squash `5cb5f5a8e849df3c6a3dcd405e99dcbfab0cb6c1`** - a FREE deterministic
     prefilter gate (`src/test/test-admin-check-prefilter.ts`), zero spend, wired into
     `test:ci` immediately beside `test:auth-bypass-prefilter`. It guards the two pre-model
     buckets:
     - **Bucket (b), 9 Option G deterministic bypass positives** (positives 01, 02, 03, 04,
       05, 07, 08, 09, 10). Per fixture it asserts: the model was NOT reached, exactly 0 LLM
       call attempts, exactly ONE finding, `preFilterReason === "llm-bypass"`,
       `type === "admin_check_risk"`, `severity === "critical"`, and `ruleId` pinned to
       `admin-check-<patternId>` for the specific pattern that must have produced it.
     - **Bucket (a), 3 pre-model drops**: negative/03 and negative/18 (no prefilter regex
       match at all) and negative/07 (dropped on path by the path filter). Previously guarded
       by nothing.
     Also added `assertAdminCheckOptInUnset` to `src/test/replay-harness.ts`, keeping
     `FIXOR_ADMIN_CHECK_LLM_OPT_IN` unset so the 9 bucket-(b) fixtures cannot silently drift
     onto the model path and invalidate the manifest instead of failing it.
  2. **PR #91, squash `b301d86bf3a02d7d756f775fcaa972620b101d55`** - the admin-check replay
     spec and recorder plus 30 recorded bucket-(c) fixtures under
     `fixtures/replay/admin-check-multi/`. Recorded one-shot clean, 30/30 against designed
     intent; ZERO cases landed off-class, so `EXPECTED_LANE` is empty (`{}`) - neither of
     admin-check's two not-flagged-but-vulnerable model-path lanes (LOW confidence, MEDIUM
     routed through `resolveMediumVerdict` to "review-queue") fired on this corpus. Measured
     record-time spend $0.28092 (owner-reported; see the provenance caveat in the
     recording-cost lessons above). Recording never runs in CI.
  3. **PR #92, squash `491480e3b97de96dd5385b84c2ee3698490a5a62`** - wired
     `test:replay-admin-check` into `test:ci` as the final chain step, keeping the
     `test:replay-*` group contiguous at the tail (a one-line change; the script itself
     already existed from #91). Verified from the GitHub runner job logs, not merely from a
     green check mark, that the gate executes in-chain keyless and offline on both node 20.x
     and 22.x required checks, printing `Mode: replay, offline, no key, no network, no DB.`
     exactly once per job. Both `assertEscalationUnset` (invoked inside `runReplayGate`,
     `replay-harness.ts:422`) and `assertAdminCheckOptInUnset` (invoked directly at
     `test-replay-admin-check.ts:53`) are on the execution path, so the green run proves both
     held on the runners. No workflow YAML change.

  **Measured bucket split (do NOT re-derive by reading the source).** The corpus is 42 files
  (21 positives + 21 negatives) under `fixtures/admin-check/`:
  - **Bucket (a): 3** pre-model drops (negatives 03, 07, 18). Guarded free by #90.
  - **Bucket (b): 9** Option G deterministic bypass positives. Guarded free by #90.
  - **Bucket (c): 30** model-reaching (12 positives + 18 negatives), of which **26 fire a
    route-def trigger** and **4 fire `role_string_compare`** (negatives 01, 02, 04, 10).
    Guarded by the replay gate from #91/#92.

  **Why the split cannot be re-derived by grep.** Bucket membership is decided by the tier of
  `triggers[0]`, and `prefilterRegex` returns at most one hit: the match with the EARLIEST
  `m.index` across all patterns. So a file containing a literal-tier pattern still reaches the
  model when any judgment-tier pattern matches earlier in that file. This is not hypothetical:
  `positive/06-client-supplied-role.js` is NAMED for the literal-tier `body_role_check`, yet an
  `express_route_def` match occurs earlier, so it lands in bucket (c) and `body_role_check`
  never fires. Likewise `positive/08-flask-endswith-domain.py` fires the generic
  `email_endswith_at`, not the Python-specific `py_email_endswith_at`. The split above was
  measured by executing the detector keylessly. Anyone regenerating it by searching for pattern
  names WILL get it wrong.

  **Why TWO gates were structurally necessary (this generalizes to 2b.5).** Bucket (b) emits
  its finding without ever issuing a `callClaude` request. No request means no request key,
  which means no recording can exist. And `runReplayGate` asserts that recordings cover the
  manifest EXACTLY, so those 9 fixtures cannot be placed in a replay manifest even in
  principle: adding them would fail the completeness assertion, not extend coverage. A replay
  gate is structurally blind to them. Any detector with a deterministic no-model path needs a
  free deterministic gate alongside (or instead of) replay. 2b.5 is the same shape.
  **CONFIRMED by 2b.5 (PR #115): the prediction held, and in its strongest form.**
  secrets-exposure turned out to be "instead of" rather than "alongside": measured keylessly,
  0 of its 20 fixtures reach the model, so it needed no replay gate at all and shipped as one
  PR rather than two.

  **Honesty constraints on 2b.3 (carried forward).**
  - A green replay check verifies wiring, tool-input parsing, and the verdict path ONLY. It
    does NOT verify detection quality. Stage 3 (live, repeated sampling) remains.
  - The #90 gate exercises **7 of the 11 literal-tier patterns**. Four are exercised by
    NOTHING: `email_eq_literal`, `py_email_endswith_at`, `role_fallback_admin`,
    `body_role_check`. Two of those four (`py_email_endswith_at`, `body_role_check`) are
    shadowed by an earlier match in the very fixtures meant to exercise them, so adding an
    assertion alone cannot reach them. They need NEW fixtures whose earliest match is the
    intended pattern. Follow-up, not done here.

    **SUPERSEDED by PR C1 (branch `fix/admin-check-prefilter-coverage`), and PARTLY
    CORRECTED.** The wording above is left as entered. Three of the four are now exercised
    (`email_eq_literal`, `role_fallback_admin`, `body_role_check`), taking the gate from 7 of
    11 to **10 of 11**. The fourth, `py_email_endswith_at`, does NOT need a new fixture and
    never did: it is unreachable by any input, because its `/i` regex is equivalent to
    `email_endswith_at`, which sits earlier in `PREFILTER_PATTERNS` and wins every tie under
    `prefilterRegex`'s strict `<`. It is dead code, not a coverage gap. Full reasoning, and
    the evidence that this was already true at `ba80fe0`, in the CORRECTION block under
    Priority 1c.

    **CLOSED by PR C2 (branch `fix/admin-check-drop-dead-py-pattern`).** `py_email_endswith_at`
    was DELETED rather than gated, so the denominator changed with it: the gate now reads
    **10 of 10**, full literal-tier coverage, not a gamed "11 of 11" obtained by keeping an
    unreachable pattern alive to be counted. Deletion was proven behaviour-preserving over all
    45 fixtures plus 14 synthetic shapes (0 wins, 0 outcome changes). Gating was rejected for
    four reasons — poorer Python explanation, SARIF ruleId-fingerprint churn re-opening triaged
    alerts, no Python instance of the shape ever observed in any scanned corpus, and the fact
    that deletion leaves the load-bearing `/i` guarded by `positive/08` while gating would have
    left two paths unguarded. Recorded in full under Priority 1c. Zero spend; no recordings
    moved.
  - **Sidecar freeze.** All 26 route-def bucket-(c) fixtures record `routeGuard === undefined`
    (`fixtures/admin-check/` contains no sidecar files, and the spec uses
    `positiveNegativeLayout` with no `loadSidecars` hook). This freezes ONLY the un-guarded
    branch. The F-001 cross-file parent-layout admin-guard path lives in
    `fixtures/f001-layout-guard/` and is not exercised here. Adding guarded-route sidecar
    coverage later will move the request and force a re-record of those 26 fixtures.
  - **Stale source comment, logged not fixed.** `admin-check.detector.ts:805` says the
    judgment tier is "currently only role_string_compare". It is SIX patterns:
    `role_string_compare`, `express_route_def`, `app_router_route_def`, `remix_handler_def`,
    `fastapi_route_def`, `flask_route_def`. Deliberately not fixed in the 2b.3 PRs (out of
    scope). Follow-up below.

    **FIXED by PR C1 (branch `fix/admin-check-prefilter-coverage`).** Both occurrences, not
    just the `:805` one logged here: the same sentence had a twin in the `llmValidation`
    field doc comment. Both now name all six. The adjacent Day 4 "6 FPs" claim was left
    alone; see the Priority 1c entry.

- **F-004 stage 2 sub-step 2b.4 (idor) MERGED - THREE PRs landed in order, #95 then #96 then
  #97.** The fifth detector gated, and the FIRST to exercise sidecars end to end.
  1. **PR #95, squash `477aac6`** - the idor replay spec, the `findingSetOutcome` assertion
     (idor emits one finding per source/sink pair, so a boolean `length > 0` would pass a
     partial set), and a `listClass` sidecar-exclusion fix so the three companion files are
     never enumerated as fixtures. Structure only; the gate was not yet wired.
  2. **PR #96, squash `23b8b45`** - 26 recorded fixtures under `fixtures/replay/idor-multi/`
     (idor 18, idor-tenant 6, idor-multi 2; all DETECTOR_ID `idor-multi`) plus the pinned
     `EXPECTED_SET`. All 26 reach the model; buckets (a) and (b) are empty, so idor needs no
     free deterministic gate. `systemPromptFingerprint 5f5129f12b11` (matches the table in
     the recording-cost lessons above). Record-time spend is owner-attested and not in this
     tracker's evidence (the recorder persists no cost data; see the provenance caveat above).
  3. **PR #97, squash `8351b09` (parent 23b8b45; tree `78eee68a`, byte-identical to the
     CI-validated head cb0dada, empty diff)** - wired `test:replay-idor` into `test:ci` as the
     tail step after `test:replay-admin-check` (package.json only, mirroring #88/#92), AND a
     root-cause fix for non-portable replay keys that the wiring surfaced. The replay key
     hashes `messages`, which embed sidecar bodies; `loadFixture` LF-normalizes the primary
     fixture but `readCompanionSidecars`/`loadFixtureSidecars` read sidecars raw, so the three
     sidecar-carrying negatives (`idor/negative/03,04,07`) were keyed to CRLF at #96 record
     time and missed on Linux (`ReplayFixtureMissing`, 3/26). Fix: a shared `lfNormalize()`
     applied at both sidecar readers; `.gitattributes` LF pins for `fixtures/idor/**`,
     `fixtures/idor-tenant/**`, `fixtures/idor-multi/**`; and re-keyed ONLY those three
     recordings to their LF keys by rename plus the top-level `key` field (response bodies
     byte-identical, zero re-record, zero model spend; recomputed runtime key == new filename
     proven for all three). Verified keyless: `test:ci` green on node 20.x and 22.x with real
     durations, `test:replay-idor` 26/26 with 03/04/07 passing.
  Net: the idor replay gate is now an enforced, CI-run guard on `main` - previously the gate
  existed but was unwired, so idor was ungated on the runners. Like the others it is a
  wiring-and-parsing gate only, not detection quality. `EXPECTED_LANE` is empty and deferred
  (see Priority 1c). It did NOT by itself close F-004: sub-step 2b.5 and stage 3 remain.

- **F-004 stage 2 sub-step 2b.5 (secrets-exposure) MERGED - PR #115.** The sixth and final
  detector gated, which COMPLETES STAGE 2. One PR, not the two 2b.3 needed and not the three
  2b.4 needed, because this detector has no model-reaching bucket to record.

  Exact scope: a free deterministic gate (`src/test/test-secrets-exposure-prefilter.ts`) over
  the existing 20-fixture `fixtures/secrets-exposure/` corpus, wired into `test:ci` right after
  `test:admin-check-prefilter`; a dated note appended to `fixtures/secrets-exposure/META.md`;
  and this sweep. No detector change, no new fixture, no recording.

  **Durable measured facts (execution, not reading).** Every number here came from running the
  detector keylessly over the corpus, per the 2b.3 lesson that a split regenerated by reading
  WILL be wrong:
  - **20 fixtures, 10 bypass and 10 pre-model drops, 0 model-reaching.** The drops split 4
    `server-only marker`, 5 `no regex match`, 1 `path filter`.
  - **Cost $0.00 over zero calls and zero recordings.** `llmValidation` is false from
    `registry.ts`, so the single `callClaude` site is unreachable on the shipped path.
  - **10 of the 15 `PREFILTER_PATTERNS` are exercised.** The 5 that are not split into two
    kinds, and the distinction is actionable: `aws_secret_literal` and `postgres_url_password`
    are SHADOWED (they match, but a different pattern matches earlier and wins, so adding an
    assertion cannot reach them; they need NEW fixtures whose earliest match is the intended
    pattern), while `google_api_key`, `stripe_live_publishable` and `private_key_literal` are
    ABSENT (no fixture matches them at all). Both shadowed patterns lose inside the very
    fixture named for them, the same failure mode 2b.3 measured on admin-check.
    **COVERAGE GAP CLOSED by PR B (branch `secrets-exposure-prefilter-coverage-15of15`),
    measured 2026-07-23.** The 2b.5 count and split above are preserved as the historical
    measurement; the state is now 15 of 15 exercised, re-measured keylessly (0 `callClaude`
    attempts). Five positives were added and pinned in `test-secrets-exposure-prefilter.ts`:
    the three ABSENT patterns get `positive/11-google-api-key-hardcoded.ts`,
    `positive/12-stripe-publishable-live.ts` and `positive/13-private-key-hardcoded.ts`; the
    two SHADOWED patterns get `positive/14-aws-secret-literal.ts` (no AKIA id present, so
    `aws_access_key` never precedes `aws_secret_literal`) and `positive/15-postgres-url-password.ts`
    (no `password: "..."` field before the URL, so `password_literal` never precedes
    `postgres_url_password`). Fixtures `positive/06` and `positive/08` are unchanged and still
    win under their earlier-line patterns; the new fixtures reach the shadowed patterns by
    removing the shadowing pattern from the file, not by reordering. This is the deterministic
    prefilter axis only; it does NOT touch the separate live-model-coverage gap (secrets-exposure
    remains excluded from stage 3), and it does NOT lift F-004.
  - **No fixture in the corpus is redaction-shaped.** The Day 13 exemption was validated
    against 21 ad-hoc cases that were never committed, so neither the full-exemption drop nor
    the partial `redactionSkipCount` path is exercised by anything. The gate pins that ABSENCE
    as an invariant rather than asserting over an empty manifest, which would look like
    coverage while providing none. Same treatment for the `bypass: unknown patternId`
    fail-safe, whose silent-drop behavior would otherwise lose a finding unnoticed.

  **Honesty constraints.** A green run here is a wiring-and-parsing gate: it proves the Option
  G regex bypass emits the finding it claims to emit, and verifies nothing about whether that
  finding is correct. Detection quality is stage 3. The 5 unguarded patterns and the
  unexercised redaction paths are real coverage gaps, stated in the test header and in
  `META.md` so a green check is not misread as completeness. It did NOT close F-004: **stage 3
  remains, and completing stage 2 does not lift the READY gate.**

- **F-004 2b.3-merged tracker update MERGED - PR #93, squash `ba80fe0`.** Documentation only:
  recorded F-004 stage 2 sub-step 2b.3 (admin-check, two gates) as merged. No code, test, or
  CI change.

- **F-004 SYSTEM_PROMPT/2b.4-scoping tracker update MERGED - PR #94, squash `5363d88`.**
  Documentation only: corrected the measured `SYSTEM_PROMPT` length table (withdrawing the
  inverted admin-check-vs-auth-bypass claim) and recorded the 2b.4 idor scoping facts. No
  code, test, or CI change.

- **F-004 stage 3 step 3 MERGED, NOT YET RUN - PR #121, squash `419c6824`.**
  (Pointer, 2026-08-02: this entry's TITLE is now stale. The file has since executed three times
  — rehearsals `30372496279` and `30467532167` at $0, then the first paid run `30754480093`,
  which passed `idor-tenant` for a measured $0.2713. F-004 is still OPEN; see the UPDATE at the
  Priority 1 F-004 header for what "a green RUN" must mean. Cite this entry's STATUS, not its
  title.)
  Adds
  `.github/workflows/stage3-live-detection.yml`, the `workflow_dispatch`-only live
  detection-quality gate (the six `runStabilityHarness` callers at n=5: env-exposure,
  webhook-unverified, auth-bypass, admin-check, idor, idor-tenant; secrets-exposure excluded),
  plus the tracker update recording it. Docs and workflow only, no entry-point change (N stays 5,
  thresholds stay 4/5 and 5/5). **The workflow file now exists on `main` but has NEVER executed,
  so it closes nothing.** F-004 stays OPEN pending a green RUN, which spends and is a separate
  owner decision. Guardrails baked into the file: single node 20.x with no matrix, `contents:
  read`, a `stage3-live-detection` concurrency group with `cancel-in-progress: false`, a 60-minute
  timeout, fail-loud guards that reject a keyless or replay-diverted run before any npm call, a
  `SKIPPED:`-marker belt-and-suspenders check, and a MEASURED-cost line summed into the job
  summary. Verified at merge: the three required checks (build+typecheck+tests on 20.x and 22.x,
  gitleaks+pattern scan) passed bound to the head SHA, and the `stage3-live-detection` workflow
  registered on `main` with ZERO runs, confirming the `workflow_dispatch`-only trigger did not
  fire on the merge (no spend).

- **F-004 stage-3 pre-spend defects W-001 through W-004 MERGED - PR #135, squash
  `9fa1b0046408c0044ac29b390c236f804e5e5bcb`.** Moved here from "Priority 1g - IN REVIEW" under
  NOT-DONE / DEFERRED when #135 merged, per this file's rule that an open PR is "in review,"
  never done. The entry's claims below are preserved as written; only the status tags changed
  (IN REVIEW to MERGED), and the one claim that turned out to be wrong is amended by the
  CORRECTION block at the end rather than by editing what an earlier revision asserted.

  Provenance, and it is the point of the entry: these four were found by READING
  `.github/workflows/stage3-live-detection.yml` and the code it calls, before any dispatch and
  before any key existed. No model call, no dispatch, no spend produced them. Distinct from
  Priority 1d (surfaced by Run 1, which was paid) and from Priority 1e (surfaced by the structural
  rig, which runs the real detector under a replay lock). This provenance is cheaper than either:
  the cost of finding all four was zero, and each would have been paid for in full on first
  dispatch. Fixes landed on `fix/stage3-pre-spend-defects` and merged as PR #135.

  A keyless rehearsal dispatch (run `30372496279`, 2026-07-28, conclusion `failure` in 13 s) proved
  guard 1 fires on a genuinely absent secret and that steps 4-7 skip. It cost $0 and validated only
  the guard-1 path; everything downstream of it remains unexercised. It did NOT surface these four
  — the dry read did, before it.

  - **W-001 (MERGED; availability of evidence) - `timeout-minutes: 60` was marginal, and
    marginal is the worst setting.**

    The six detectors at N=5 issue about 710 model calls plus about 11.3 minutes of aggregate
    sleeps. Allowing ~3 min for checkout, setup-node and npm ci, a ceiling tolerates
    `(ceiling - 11.3 - 3) / 710` per call: 60 min tolerates ~3.9 s/call, 120 min tolerates
    ~8.9 s/call. 4 s/call is an ordinary latency for these prompts.

    COST HAD WE DISPATCHED BLIND, at 4 s/call: the runner completes about 685 of 710 calls
    (~96%) and is then SIGKILLed at the 60-minute wall. The aggregate-total footer is written
    only after the detector loop, so it never runs. That is roughly **$6.16 of the ~$6.41
    spent for an aggregate total of nothing**, compounded by W-002 below, which threw the
    per-fixture logs away too. Raised to 120. Raising it does NOT raise maximum spend — spend is
    bounded by the call count, not the clock — and Actions minutes bill at zero on this public
    repo, so the only cost of a genuinely hung job is that a human waits up to 2 h instead of 1 h.

  - **W-002 (MERGED; availability of evidence) - no `upload-artifact` step; a paid evidence run
    discarded its own evidence.**

    The run step writes `stage3-$d.log` per detector into the workspace and the workspace dies with
    the runner. The step summary retained one grepped `cost:` line per detector; every verdict,
    every per-fixture pass/fail behind that line was destroyed at job end.

    COST HAD WE DISPATCHED BLIND: **the full ~$6.41 buys six summary lines.** Any FAIL verdict
    would be undiagnosable, and re-obtaining the logs means paying ~$6.41 again. The loss is
    strictly worse on a red run, which is exactly when the detail is needed, because the failing
    step exits non-zero and later steps skip by default. Fixed with `if: always()` and
    `if-no-files-found: warn` — `warn` rather than `error` so a guard abort, which legitimately
    produces no logs, does not stack a second misleading failure over the real one.

  - **W-003 (MERGED; guard integrity, NOT a dollar loss) - guard 1 tested `-z`, so a
    whitespace-only key cleared it.**

    `[ -z "${ANTHROPIC_API_KEY:-}" ]` is false for a secret of `" "`, so the guard passed and the
    job proceeded through npm ci into the detector run. Verified locally at zero cost: the old form
    exits 0 on `" "`, the new form exits 1.

    COST HAD WE DISPATCHED BLIND — **stated precisely, because the obvious guess is wrong.** The
    natural reading is "it proceeds to spend", and the dollar figure is in fact about **$0**: a
    blank key cannot authenticate, so the API rejects the calls unbilled. Nor does it become a
    silent green: `test-env-exposure.ts` guards with `!process.env.ANTHROPIC_API_KEY`, and `" "` is
    truthy in JS, so the entry point does NOT print `SKIPPED:` and the belt-and-suspenders
    `^SKIPPED:` net is never reached. The real cost is integrity and time, not money: the guard
    advertises a promise it does not keep, and the failure arrives as an opaque 401 storm partway
    through a job that has already run npm ci, instead of as a labelled 18-second guard failure.
    Tightened to reject empty-after-trimming.

    DELIBERATE NON-FIX, recorded so no later session "completes" it: this guard checks PRESENCE,
    never VALIDITY. A well-formed but revoked, wrong-account or rate-limited key still passes and
    still fails at the API boundary mid-spend. Proving a key WORKS costs a live call; a guard
    implying "this key is good" while proving only "this key is not blank" would buy false
    confidence at real cost. The honest gap stays.

  - **W-004 (MERGED; silent under-reporting of measured spend, plus loss of the aggregate on the
    failure path) - the summary parser knew two cost-line shapes; the harness emits four.**

    The old parser was `sed -n 's/^cost: MEASURED \$\([0-9.][0-9.]*\).*/\1/p'`, which matches only
    a line beginning `cost: MEASURED`. Enumerated from `stability-harness.ts`, which is the sole
    lib all six entry points route through, the real set is FOUR shapes:

    1. `cost: no calls made`
    2. `cost: MEASURED $X over N priced call(s)` (plus a NOTE suffix when the figure is `$0.00`)
    3. `cost: NOT MEASURED, actual $0.00 over N call(s), 0 returned usage | would-cost-live
       PROJECTION ~$Y at $Z/call (ESTIMATE, not a cost)`, or the same with
       `| no projection (no rate supplied)`
    4. `cost: MIXED. MEASURED $X over N priced call(s); M call(s) unpriced and NOT included in
       that figure`

    Shape 4 carries REAL measured dollars and was dropped silently, so a partially priced run
    under-reported its own spend. Shape 3 is the opposite trap and is why the fix is not simply a
    looser regex: it contains a PROJECTION, an ESTIMATE, and a naive "first dollar figure on the
    line" parser would book an estimate as money spent. The new `classify()` tags each line
    MEASURED / MIXED / UNMEASURED / NOCALLS and sums ONLY the measured subtotals of shapes 2 and 4;
    it never reads a figure out of shape 3.

    HOW THE SUMMARY KEEPS THE MODES APART, which is the whole point of the harness having three
    tagged modes: the footer prints a single measured total and beside it a mode census counting
    detectors per mode. MIXED contributes its priced subset and flags the total as a **LOWER
    BOUND**. NOT MEASURED contributes nothing and is labelled explicitly as NOT a measured zero.
    `no calls made` contributes nothing. A detector that produced NO `cost:` line is counted
    separately, with its spend called UNKNOWN rather than zero. An unknown shape is tagged
    UNRECOGNIZED, excluded from the total, and raises a `::warning::` — a future harness format
    change must SHOUT, because silently undercounting is the defect being closed here, and a fix
    that could fail the same silent way would not be a fix.

    DECISION TAKEN BY THE OWNER (2026-07-28), recorded because it is a judgment call and not an
    obvious default: **the aggregate footer is now emitted on the failure path as well as the
    success path.** A red run is exactly when we need to know what was already spent before the
    abort; losing both the money and the record of the money is the worst available outcome. The
    old code took `exit "$status"` mid-loop, which skipped the footer entirely, AND parsed the cost
    line only AFTER the abort decision, so the failing detector's own spend was never recorded even
    though it had already been incurred. Both are fixed: the cost line is now recorded BEFORE the
    abort check, and the footer is emitted from an `EXIT` trap.

    THE FOOTER DOES NOT SWALLOW THE FAILURE, which was the standing objection to doing this. The
    trap captures `rc=$?` as its first act and ends with `exit "$rc"`, so the step's status is
    exactly what it would have been untrapped, and `set +e` inside guarantees a hiccup writing the
    summary cannot turn a red run green. Proven locally at zero cost: the shipped `run:` block was
    extracted from the YAML and executed against a fake `npm`, and the abort case exits 1 while
    still recording the failing detector's $2.5000 in a $3.7345 total over "2 of 6 reported".

    HONEST LIMIT, so nobody reads more into the trap than it does: an `EXIT` trap does not run on
    SIGKILL. A hard timeout kill still loses the footer. W-001's 60 -> 120 raise is what addresses
    that case; this trap addresses the abort case only.

  **CORRECTION of the "before any dispatch" provenance claim, entered by `d174c746` and merged in
  PR #135, squash `9fa1b004`.** The provenance sentence above reads "found by READING ... before
  any dispatch and before any key existed." The second half is true, and the run itself
  corroborates it: the dispatch below failed precisely because no key existed. The first half is
  false, by about an hour. Rehearsal (a), run `30372496279`, was dispatched at 2026-07-28T15:15:52Z;
  the first fix commit `c3a5820` was authored at 2026-07-28T16:12:10Z. A dispatch therefore
  preceded the commit that recorded these findings, so "before any dispatch" is wrong as written.

  What this CORRECTION does NOT touch, because it is independently true and separately evidenced:
  that dispatch made no model call and spent nothing (it died at guard 1, before `npm ci`), and it
  did not surface W-001 through W-004. The dry read did. The provenance argument is unaffected;
  only the word "any" was wrong.

  **CORRECTION of the item count in the two sentences above, an inconsistency entered by
  `d174c746` and merged in PR #135, squash `9fa1b004`.** Those two sentences previously read "the
  cost of finding all three was zero" and "It did NOT surface these three." They now read "four."
  The count was never wrong about the world, it was stale: this entry was drafted for three
  defects (W-001 through W-003, the wording `c3a5820` merged), and W-004 was appended later in the
  same PR by `d174c746`, which updated the opening "these four were found by READING" and left the
  two trailing counts at three.

  Recorded here rather than renumbered silently, for one substantive reason: nothing else in this
  entry states that it grew from three items to four, and that growth is evidence for the entry's
  own thesis. W-004 was found by reading the code WHILE the first three were being fixed, which
  makes it the cheapest-provenance item of the four and the strongest case that a dry read keeps
  paying. A silent renumber would have erased that, and would have put a word into the merged
  revision's mouth that it did not use. Deliberately NOT changed: the "three" later in W-004, which
  counts the harness's three tagged cost modes and is correct.

  **REHEARSAL EVIDENCE.** Two zero-spend dispatches now exist. Neither is a detection-quality run
  and neither may be read as one.

  - **Rehearsal (a), run `30372496279`, 2026-07-28, conclusion `failure` in 13 s. Cost $0.**
    No secret was set. PROVED: guard 1 fires on a genuinely absent key and steps 4 through 7 skip.
    COVERAGE: the guard-1 path only. Everything downstream of guard 1 stayed unexercised.

  - **Rehearsal (b), run `30467532167`, 2026-07-29, conclusion `failure` in 54 s. Cost $0.**
    A dummy secret was set, `idor-tenant` alone was dispatched (the cheapest entry point, 6
    fixtures), and the secret was deleted immediately after and verified gone by a 404 on the
    secret endpoint. Every call was rejected at authentication: `401 authentication_error,
    invalid x-api-key`, 30 distinct `request_id` values for 30 calls, with `attempts: 1` logged on
    each, which confirms at runtime that a 401 is retried by neither the repo retry layer nor the
    SDK. The harness reported `0 priced` and `actual $0.00`. Actions billing reports
    `billable.UBUNTU.total_ms: 0`, so the rehearsal was free in minutes as well as in dollars.

    PROVED, and every item here was unexercised before (b): the `case "$SELECTION"` mapping
    resolves a single detector; guard 2, setup-node and `npm ci` all pass; `PIPESTATUS` propagates
    the detector's exit 1 through the `tee` pipe, which is load-bearing, because had it not, the
    pipeline would have taken `tee`'s 0 and the red run would have read GREEN; the emitted cost
    line is recognized and classified (shape 3, tagged UNMEASURED, its projection correctly NOT
    summed); W-004's pipe escaping keeps that shape-3 line inside its markdown cell; the `EXIT`
    trap emits the footer on the FAILURE path and still exits 1, so it does not swallow the
    failure; the cost row is written BEFORE the abort check; and W-002's artifact upload survives
    the red run and yields a downloadable 17,289-byte log.

    NOT exercised even by (b): the `^SKIPPED:` belt-and-suspenders net, because the abort exits on
    the detector's status before that grep is reached.

  **FIRST PAID RUN — run `30754480093`, 2026-08-02, conclusion `success` in 3m57s. MEASURED
  $0.2713.** Selection `idor-tenant` alone, dispatched on `main` at `f8090ade`. A real
  `ANTHROPIC_API_KEY` was set as a repository secret by hand through the GitHub UI, never passing
  through tooling, and was deleted immediately after the run and verified gone by a 404 plus a
  `total_count=0` on the secrets list. Live exposure of the credential on a PUBLIC repo: about 25
  minutes. Before the secret was set, the repo held ZERO secrets and no workflow could spend; the
  spend surface was re-enumerated at `f8090ade` before dispatch and `stage3-live-detection.yml` is
  the only path to the key (`ci.yml` names it in a COMMENT with no `env:` block, `pages.yml` uses
  no secrets, `secrets.yml` uses only the auto-provided `GITHUB_TOKEN`, and no workflow uses
  `pull_request_target`).

  **TWO RESULTS OF DIFFERENT SCOPE. Do not collapse them into one sentence in either direction.**

  1. **The DETECTION result is NARROW.** `idor-tenant`, 6 fixtures, n=5, one of six detectors.
     Every fixture at maximum: the 3 positives `flagged 5/5` (bar is >=4/5) and the 3 negatives
     `correctly-skipped 5/5` (bar is 5/5, zero-FP). Aggregates 3/3, 3/3, 6/6. `PASS`. The harness
     states its own ceiling and it is repeated here rather than paraphrased: *n=5 catches
     stochasticity at 20% resolution. Zero FP at n=5 means "no FP at this resolution," not
     "calibrated."* Six fixtures cannot support a rate. **This does NOT lift F-004**, which gates
     on all six detectors.
  2. **The WORKFLOW result is BROAD, and is the first of its kind in this project.** The entire
     paid path executed end to end: both guards, the `case "$SELECTION"` mapping, setup-node,
     `npm ci`, the detector, a cost shape that had never been emitted live, the success footer, and
     the artifact upload. Hedging this into the narrow claim would understate what $0.2713 bought.

  **WHY THIS IS A MEASUREMENT AND (b) WAS NOT — the internal control.** In rehearsal (b) the three
  negatives also read `5/5` and meant NOTHING: nothing was flagged because every call errored, so
  the passes were hollow and the harness said so. Here the POSITIVES flagged 5/5 on the SAME run,
  which demonstrates the detector was actively emitting findings. **That is what turns the
  negatives' silence into evidence rather than absence.** A negative passing by not-firing is only
  informative when something else fired alongside it. Transport was clean: `LLM calls: 30 (OBSERVED
  at callClaude; 30 priced), no-verdict: 0, transport failures: 0`. `SYSTEM_PROMPT` fingerprint
  `5f5129f12b11`, unchanged from (b).

  **COST, MEASURED AGAINST THE PROJECTION IT BEAT.** The projection for this detector is
  `30 x $0.0115263 + 1 x $0.00921495` = **$0.355** (the source of the `$0.36` row). Measured
  **$0.2713**, about 24% under. Backing out the implied warm unit: `($0.2713 - $0.00921495) / 30`
  = **$0.008736 per call**, which lands INSIDE the band this tracker predicted for itself — the
  cost-model section calls $0.0115263 a "CONSERVATIVE UPPER" taken from a deliberately
  above-median two-pair positive and states that one-verdict fixtures and negatives "will come in
  lower, plausibly $0.008 to $0.010". So the measurement CONFIRMS the model's own self-assessment
  rather than merely beating its point estimate, which is the stronger and more useful result.

  **DO NOT RESCALE THE REMAINING FIVE BY THIS DATAPOINT.** It licenses a correction to the
  `idor-tenant` component and nothing else. `test:idor` (18 fixtures) and `test:idor-multi` (2)
  share idor's prompt but not its fixture mix, and the four non-idor detectors run on a SUPPLIED
  $0.00828 constant that has never been measured and, in this file's own words, "carries the SAME
  cold-versus-warm ambiguity and has not been decomposed". Multiplying $6.41 by 0.764 would be
  exactly what the cost-model section warns against — the flat-constant mistake at a third number.
  Cost shape 2 was also PARSED correctly by the workflow's `classify()` on first contact, with no
  `::warning::`: the measurement path works end to end, which is a fact about the instrument, not
  about the other five detectors.

  **SECOND PAID RUN — run `30769713479`, 2026-08-02, conclusion `success` in about 12 minutes.
  MEASURED $0.9204.** Selection `idor` alone, dispatched on `main` at `593ed02`. Same secret
  procedure as the first paid run: set by hand through the UI, deleted the moment the run reached
  a terminal state, verified by a 404 plus `total_count=0`. Transport clean: `LLM calls: 90
  (OBSERVED at callClaude; 90 priced), no-verdict: 0, transport failures: 0`. Fingerprint
  `5f5129f12b11`, unchanged. **Every one of the 18 fixtures scored at the MAXIMUM** — all 9
  positives `flagged 5/5` against a >=4/5 bar, all 9 negatives `correctly-skipped 5/5` against a
  5/5 bar. Aggregates 9/9, 9/9, 18/18. `PASS`.

  **CORPUS COUNT, verified against the ITERATOR and not the directory.** `fixtures/idor/negative/`
  holds 12 files, but three are sidecars the iterator excludes per the Fixtures convention: two
  `.policy.sql` (postgres RLS, supabase) and one `.middleware.ts` (prisma extension). The real
  corpus is 9 positives + 9 negatives = **18 model-reaching fixtures, 90 calls**. A directory count
  would have claimed 21 fixtures and produced a wrong projection.

  **THIS RUN VERIFIED THE RAISED BAR — and separately failed to exercise it.** The aggregates were
  raised from `6/6/12` to `9/9/18` as a POLICY change that had never been taken live at its new
  height; `test-idor.ts` says so in its own header. That bar now has a green run behind it. But
  because every fixture scored maximum, the OLD `6/6/12` bar would have passed identically, so the
  raise is verified as SATISFIABLE and remains unverified as DISCRIMINATING. See L-014.

  **COST: a pre-registered prediction, and what held versus what did not.** Before dispatch the
  prediction was recorded as $0.85-$0.95 measured, above the pure measured-unit estimate of $0.796
  because three negatives here carry sidecar files that add input tokens `idor-tenant` never had.
  **Measured $0.9204 — inside the band.** The reasoning held with the number. What did NOT hold is
  the per-call constant:

  | corpus | calls | measured | implied warm unit | vs the $0.0115263 projection constant |
  |---|---|---|---|---|
  | `idor-tenant` | 30 | $0.2713 | **$0.008736** | 76% |
  | `idor` | 90 | $0.9204 | **$0.010124** | 88% |

  $0.0115263 is now confirmed as a CONSERVATIVE UPPER on both corpora. But there is **no single
  idor-family warm unit**: two corpora sharing one prompt and one 50/50 positive/negative split
  differ by about 16%. That is direct evidence for the cold/warm/per-process decomposition this
  file already says it lacks, and against adopting ANY constant — including against treating the
  newer, larger-sample $0.010124 as authoritative just because it rests on 90 calls rather than 30.
  The four non-idor detectors remain on a supplied $0.00828 that has never been measured at all.

  **UPDATE 2026-08-03 (run `30769713479`): item 6 below is ESCALATED from NARROWED to a named open
  question, L-014.** Two corpora, 24 fixtures, 120 live calls, and not one non-maximal score. That
  is no longer a gap in the evidence; it is a measured property of the apparatus.

  **CORRECTION of the stopping condition that produced L-014.** The condition was written and
  accepted as: if `idor` also returns all-maximal, report before further spend, "because more
  corpora at n=5 then buys repetition and not resolution." The clause is true of RESOLUTION and
  false of COVERAGE, and it reads as an argument against running the remaining four detectors. It
  is not one. More corpora at n=5 buys no additional threshold resolution — that part holds — but
  each unrun detector is a different prompt over a different corpus that has never been measured
  live at all, and per-detector detection-quality coverage is precisely what F-004 gates on. The
  condition was right to halt and report; it would have been wrong to read as "stop measuring".
  Recorded because the conflation is the kind that quietly converts a good stopping rule into a
  bad scope decision.

  **THIRD PAID RUN — run `30821994020`, 2026-08-03, conclusion `success` in 15m27s. MEASURED
  $1.2001.** Selection `admin-check` alone, dispatched on `main` at `25fa0116`. Same secret
  procedure as the first two, with one addition: the key was validated out of band by a 200 from
  `GET /v1/models` in the owner's terminal and never entered any tooling, set by hand through the
  UI, deleted once the `Run selected live detector(s)` step reached a terminal state, and verified
  gone by a 404 plus `total_count=0`. Before dispatch the repo was re-verified to hold zero Actions
  secrets AND zero Actions VARIABLES. Transport clean: `LLM calls: 150 (OBSERVED at callClaude; 150
  priced), no-verdict: 0, transport failures: 0`, and no runtime `::warning::` of any kind — every
  such string in the log is script-source echo. `SYSTEM_PROMPT` fingerprint `ed52ebe3db91`.
  **Every one of the 45 fixtures scored at the MAXIMUM** — all 24 positives `flagged 5/5` against a
  `>=4/5` bar, all 21 negatives `correctly-skipped 5/5` against a `5/5` bar. Aggregates 24/24,
  21/21, 45/45. `PASS`.

  **FIRST MIXED DETECTOR TAKEN LIVE, and the bucket split held exactly.** admin-check is the only
  detector whose shipped path partly never reaches the model. The zero-spend split measured by
  execution reproduced under live conditions without deviation: 60 `pre-filter:llm-bypass`
  iterations (12 Option G fixtures x 5), 15 pre-model drops (3 fixtures x 5), and 150 model calls
  — 225 iterations total, exactly 45 x 5.

  **CORPUS COUNT AND GATE SATISFIABILITY, verified against the ITERATOR before authorizing spend.**
  `measure:stage3-calls` (zero spend, counts by EXECUTION at the SDK boundary through the exported
  `isFixtureFile`) enumerated **45 fixtures = 24 positives + 21 negatives**, 15 terminating
  pre-model and **30 model-reaching**, with `divergence 0` across four independent instruments: the
  call-count spy, the coverage tally, the harness ledger, and the 30 recordings the replay gate
  asserts cover the manifest exactly. At n=5 that is **150 calls**, and the live run returned
  exactly 150.

  **The check that mattered more than the count.** `test-admin-check.ts` hardcodes
  `positivesMinPassing: 24`, `negativesMinPassing: 21`, `combinedMinPassing: 45`. The iterator
  enumerates 24 / 21 / 45. They match, so the gate is SATISFIABLE and not decayed. **Had the
  iterator seen 23 positives, that bar would have been unsatisfiable and this run a guaranteed red
  at full cost** — the count would have been wrong in the direction that spends the money and
  returns nothing. Generalised for every future dispatch: verify the aggregate gate against the
  iterator, never against the entry point's own header comment, BEFORE authorizing spend. This is
  the same class as the idor `21`-versus-`18` directory miscount, one level up.

  **COST: a pre-registered band, and the method that earned the right to state one.** Registered
  before dispatch as **$1.15-$1.32, point $1.21**. **Measured $1.2001 — inside the band, 0.8% below
  the point.** The method: calibrate a chars-to-token ratio against the ONE call in this repo whose
  tokens were read from raw `message.usage` (`docs/measurements/idor-percall-2026-07-22.json`),
  apply it to the 30 frozen recordings at fingerprint `ed52ebe3db91`, and price against
  MODEL_PRICING. Recomputing the #118 warm unit from its own tokens returns $0.0115263 to the last
  digit, so the arithmetic is anchored rather than asserted. Raw point $1.1657.

  **The method was BACK-TESTED before it was used, which is why the result licenses anything.**
  Against the only two live runs then available it under-predicted by 2.5% (`idor`) and 6.6%
  (`idor-tenant`). admin-check came in 2.9% above the raw point — inside that same band, on a
  detector family the calibration was never fitted to.

  | corpus | calls | measured | implied per-call | method error |
  |---|---|---|---|---|
  | `idor-tenant` | 30 | $0.2713 | $0.008736 | -6.6% |
  | `idor` | 90 | $0.9204 | $0.010124 | -2.5% |
  | `admin-check` | 150 | **$1.2001** | **$0.008001** | **-2.9%** |

  The supplied $0.00828 constant OVER-predicts admin-check by 3.5%. It remains unmeasured for the
  three detectors still unrun.

  **PRE-REGISTRATION FOR THE REMAINING THREE, recorded here BEFORE they run, which is the only
  thing that makes them tests rather than rationalisations.** Same method, bias-corrected by the
  now three-point error distribution. Machine-readable copy in
  `docs/measurements/admin-check-stage3-2026-08-03.json`.

  | detector | F (measured) | calls at N=5 | pre-registered band | point | flat constant would say |
  |---|---|---|---|---|---|
  | `env-exposure` | 17 | 85 | **$0.43-$0.50** | $0.46 | $0.70 |
  | `webhook-unverified` | 34 | 170 | **$1.10-$1.26** | $1.17 | $1.41 |
  | `auth-bypass` | 37 | 185 | **$1.40-$1.61** | $1.49 | $1.53 |

  **`env-exposure` is not merely the cheapest remaining measurement; it is the one that DECIDES a
  structural question.** Its prompt caches about 450 tokens against admin-check's ~4,405, and the
  flat constant over-predicts it by 53% — far outside the 3.5% seen here. If it lands near $0.46,
  $0.00828 is structurally wrong for short-prompt detectors rather than merely imprecise, and the
  cold/warm/per-process decomposition this file has said it lacks since #118 becomes the only
  defensible model. If it lands near $0.70, the calibration does NOT transfer on prompt size and
  must be withdrawn for the other two.

  **RESULT, 2026-08-07: THE BAND WAS FALSIFIED AND THE CALIBRATION IS HEREBY WITHDRAWN.** Run
  `30903038957` measured **$0.6649** against a pre-registered band of **$0.43-$0.50**. That is 33%
  above the band ceiling, 45% above the $0.46 point estimate, and within 5% of the flat constant's
  $0.70. The pre-registration named this outcome in advance and named its consequence; the
  consequence is now executed rather than merely stated.

  | detector | pre-registered band | outcome |
  |---|---|---|
  | `env-exposure` | $0.43-$0.50 | **MEASURED $0.6649 — OUTSIDE, high** |
  | `webhook-unverified` | $1.10-$1.26 | **WITHDRAWN, unrun** |
  | `auth-bypass` | $1.40-$1.61 | **WITHDRAWN, unrun** |

  **ANNOTATION (2026-08-09): both rows marked "unrun" have since run, and neither run tested the
  withdrawn band in that row.** `webhook-unverified` ran at `31208881040` (2026-08-07, measured
  $1.2032) and `auth-bypass` at `31277606806` (2026-08-08, measured $1.5967); each was dispatched
  against a REPLACEMENT band pre-registered for it, not against the withdrawn band beside it. The
  table is preserved because its subject is the withdrawn bands' fate, and that fate is unchanged:
  they were retired by decision rule and never tested. The word "unrun" describes the detectors as
  they stood on 2026-08-04 and is not their current status.

  **DO NOT QUOTE THE WITHDRAWN BANDS.** Until a replacement model exists, the least-bad predictor
  for the two unrun detectors is the flat constant $0.00828/call: `webhook-unverified` 170 calls
  → point **~$1.41**, `auth-bypass` 185 calls → point **~$1.53**.

  **AND QUOTE ITS REAL ERROR, WHICH IS NOT ±3.5%.** This entry said "±3.5%" when first written on
  2026-08-07 and that was wrong within the hour. $0.00828 vs the four MEASURED per-call figures:

  | run | calls | measured | actual $/call | flat constant is |
  |---|---|---|---|---|
  | `idor-tenant` | 30 | $0.2713 | $0.009043 | **8.4% under** |
  | `idor` | 90 | $0.9204 | $0.010227 | **19.0% under** |
  | `admin-check` | 150 | $1.2001 | $0.008001 | 3.5% over |
  | `env-exposure` | 85 | $0.6649 | $0.007822 | 5.9% over |
  | `webhook-unverified` | 170 | $1.2032 | $0.0070776 | **17.0% over** |

  Demonstrated range: **19.0% under to 17.0% over.** CORRECTED 2026-08-08: this line read "19.0%
  under to 5.9% over" until run `31208881040` added the fifth row and doubled the constant's known
  upper error in one measurement. Do not quote the old range. The "±3.5%" figure was admin-check's error
  ALONE, and the −6.6/−2.5/−2.9% table above it belongs to the BIAS-CORRECTED model, not the flat
  constant. Two different estimators' error figures were read as one. `idor` is the outlier and
  plausibly for a structural reason — it batches multiple source/sink verdicts per call, so its
  calls are heavier than the others' — but that is a hypothesis, not a measured decomposition.

  **PRE-REGISTERED BAND FOR `webhook-unverified`, recorded BEFORE the run: $1.33-$1.74**, point
  $1.45, from the observed per-call min ($0.007822) and max ($0.010227) across 170 calls. Ceiling
  **$2.00**, not $1.50 — a ceiling set at the point estimate aborts a run that is merely at the
  high end of the known error, which wastes the spend without learning anything.

  **RESOLVED 2026-08-08, in the same beat as its successor rather than three days late.**

  **FIFTH PAID RUN - run `31208881040`, 2026-08-07, `webhook-unverified` alone, conclusion
  `success` in 16m09s at `main` 72598ba6. MEASURED $1.2032 over 170 priced calls; 0 no-verdict, 0
  transport failures; fingerprint `c2c5deba87c9`. Aggregates 17/17 positives, 18/18 negatives,
  35/35 combined, PASS.** Negatives 14 and 15 passed clean 5/5, five runs each excused by
  declaration. Cumulative stage-3 spend: **$4.2599**.

  **THE RESULT THAT MATTERS IS NOT THE PASS.** Under the pre-#152 emit policy this exact run scores
  **16/17 and FAILS**: `positive/10-go-github-eq-compare.go` returns `vuln/medium` and would have
  been discarded. It flagged 5/5 instead, and asserted-but-not-emitted came back **0 on every
  fixture**. The gate did not become satisfiable because a threshold was lowered; it became
  satisfiable because the detector stopped discarding what it had already found. The
  recorded-verdict census predicted the outcome AND named the mechanism in advance, 15 medium
  verdicts across exactly the three fixtures it named, against the SHIPPING fingerprint rather than
  a stale one. Second corpus of corroboration, still not a law.

  **THE BAND MISSED, AND IT MISSED LOW.** $1.2032 against $1.33-$1.74. Measured per-call $0.0070776
  is **9.5% BELOW the lowest per-call cost ever observed** ($0.007822, env-exposure), so band A
  (flat constant) and band B (the verdict-structure refinement, $1.30-$1.45) missed on the same
  side. Cost is **not** monotonic in prefix, **not** explained by verdict structure, and **not**
  explained by call count. No single-factor model survives five points. The $2.00 ceiling was never
  approached, and setting it above the band rather than at the point is vindicated.

  **THE DECOMPOSITION THIS FILE HAS WANTED SINCE #118 IS BUILT, AND IT COST $0.** It is COMPUTED,
  not FITTED: the coefficients are the price sheet in `services/cost-tracking.service.ts`, the
  inputs are readable free from `fixtures/replay/**`, and the five paid runs are therefore a
  HELD-OUT TEST SET rather than training data. Calibrated on the single 2026-07-22 anchor call
  alone it lands -6.0/-2.3/-2.3/-18.7/-6.9% across the five. **Output is 40 to 55 percent of the
  bill on every cacheable run and the cached prefix is never above 18 percent**, which is why cost
  is not monotonic in prefix; that is a measured decomposition, replacing the `idor`-batching
  hypothesis this file recorded. env-exposure's ~442-token prefix is BELOW Sonnet's 1024-token
  minimum cacheable size, so it never caches and bills its prefix at ten times the cache-read rate,
  and that named mechanism alone moved it from -33.7% to -18.7%. **Honest limit: the model
  under-predicts on all five and env-exposure stays an outlier, so it is incomplete in the
  short-prefix uncached regime and must not be quoted there.** Full record:
  `docs/measurements/webhook-unverified-stage3-2026-08-07.json`.

  **THE REPORT ARGUED WITH ITSELF, AND NO GATE READ IT (PR #153, squash `c0c28896`).** Three claims
  on the rendered verdict census went false when option C shipped: the `vuln/medium` row still read
  "SUPPRESSED (not emitted)" while the same report's own not-emitted total read 0; "passed on
  silence rather than on a safe verdict" survived #151 making silence irrelevant to a negative's
  score, printed over two fixtures that passed by DECLARATION with "0 not emitted" two rows above;
  and "masked false positives" described two documented correct uncertainties that were not masked
  at all. Two further instances in `stability-harness.ts` would have fired only on a RED run, one
  of them naming a branch that no longer exists as the cause. Every annotation is now a COUNT read
  off the runs, so it stays true across the NEXT policy change and not only this one. Negative
  control: restoring the one hardcoded label fails exactly 3 of 55 assertions, all three aimed at
  that row. **General rule: a claim on a surface no test reads survives every gate, and this census
  carried three of them in its own output within hours of being built to catch that class
  elsewhere.**

  **ANNOTATION (2026-08-14): WHAT THE SIX ARE. THIS FILE USES "ALL SIX" FOR TWO DIFFERENT SIXES,
  AND THEY DIFFER BY EXACTLY ONE MEMBER ON EACH SIDE.** Cause: assembling F-004's evidence for a
  ruling, 2026-08-14, which required naming the six and found the unit did not survive being named.
  **This changes no result, closes nothing, and is not progress toward a closure.** It makes the
  gate say what it counts. The ruling below is untouched and is not restated here.

  - **Stage 2's six is the SHIPPING DETECTOR SET.** `SHIPPING_DETECTOR_IDS` in
    `detectors/registry.ts` holds `auth-bypass-multi`, `admin-check-multi`, `idor-multi`,
    `env-exposure-multi`, `secrets-exposure-multi` and `webhook-unverified-multi`.
  - **Stage 3's six is the GATE SET**, read from the `detector` selector in
    `stage3-live-detection.yml`, which §8 already names as the authority for it: `env-exposure`,
    `webhook-unverified`, `auth-bypass`, `admin-check`, `idor`, `idor-tenant`.
  - **THE SWAP IS ONE-FOR-ONE.** Stage 3 carries `idor-tenant` where stage 2 carries
    `secrets-exposure`. Everything else is common. A reader who carries the referent from a stage-2
    sentence into a stage-3 sentence carries the wrong set, and the counts match, so nothing about
    the arithmetic warns them.

  **`idor-tenant` IS NOT A DETECTOR.** No `idor-tenant.detector.ts` exists, and `DETECTORS` in
  `registry.ts` instantiates one class per shipping detector with no tenant variant among them. It
  is a SECOND CORPUS run against the idor detector through its own entry point, which is why the two
  report the same `SYSTEM_PROMPT_FINGERPRINT`. **So the gate set covers FIVE shipping detectors, one
  of them against two corpora.**

  **`secrets-exposure` HAS NO STAGE-3 GATE, BY DESIGN AND NOT BY OMISSION. DO NOT ADD ONE.**
  `FIXOR_SECRETS_LLM_OPT_IN` defaults false, so the shipped path is regex-only and makes no model
  call. A stage-3 gate measures MODEL JUDGMENT, and on that path there is none to measure; a gate
  that flipped the flag to create some would be measuring a configuration that does not ship, which
  is the same defect as validating a detector under `FIXOR_ESCALATE_MEDIUM`. Its appropriate
  instrument is the free prefilter gate, `test:secrets-exposure-prefilter`, which exists and runs
  keyless.

  **CONSEQUENCE FOR ANY SENTENCE WRITTEN FROM THIS GATE.** "All six detectors verified live" is
  FALSE on the shipping-detector reading and true only of the gate set. Whoever writes such a
  sentence must name which six it means. **This annotation covers TWO further passages**, named here
  rather than corrected separately: the stage-2 completion note, whose six is the shipping set and
  is CORRECT as written, carrying a pointer only so its referent is not walked forward; and the
  Priority 1 header's 2026-08-02 UPDATE, whose "ACROSS ALL SIX DETECTORS" is the phrase most likely
  to be read with the wrong set. Each carries a one-line pointer back here.

  **RECORDED SEPARATELY, AND DELIBERATELY NOT AN ITEM (2026-08-14): THE PRIMARY EVIDENCE BEHIND THE
  EARLIEST GREENS EXPIRES FROM 2026-10-31.** Every figure behind F-004's greens is re-derivable at
  zero spend from the `stage3-detector-logs` artifact of its own run, and all nine paid runs still
  carry one, unexpired. Those are **Actions artifacts, not tracked in this repository**, and they
  expire from **2026-10-31** through 2026-11-11. After the first of those dates the three earliest
  runs rest on TRANSCRIPTION ALONE, with no primary source left to check the transcription against -
  and those three are exactly the weakest-provenance rows: the two with no `docs/measurements/`
  artifact of their own, and the one whose verdict-class census had to be hand-derived because it
  predates the census renderer. **THIS CARRIES NO IDENTIFIER AND IS NOT FILED AS WORK.** It is not a
  defect in the tree and no action completes it; the only thing that happens to it is that the date
  passes. Filing it as an L-item would invite a later session to mark it done. L-022 records the
  same expiry for its own census and is where the per-run dates are kept.

  **F-004's "a green RUN across all six" IS DECIDED (owner's ruling, 2026-08-08): SIX PER-DETECTOR
  GREENS, not one green `all` run. Do not reopen.** Grounds: the single-detector selector exists and
  has been used five times, and the `all` loop exits on first failure, so it spends without
  reporting on what it never reached. A failure at `auth-bypass`, third in the loop order, costs
  about $3.4 and returns nothing about `admin-check`, `idor` or `idor-tenant`. Remaining bill $2.20
  against $7.34, and the difference buys tidiness rather than information.

  **ANNOTATION (2026-08-14): THE RESIDUAL BELOW IS CLOSED, AND THE ARGUMENT IT LEANS ON IS BOTH
  SUPERSEDED AND FALSE.** Cause: run `31711397888`, the single `all` stage-3 dispatch at `main`
  `6a4c1373`, whose pre-registration landed as PR #167 and is resolved in
  `docs/measurements/all-stage3-2026-08-13.json` under `RESOLUTION_2026_08_13`. All six detectors
  passed their aggregate gates SIMULTANEOUSLY at one SHA, 169/169, at the same six fingerprints the
  per-detector greens were obtained at, so **the simultaneity residual is CLOSED as worded**. The
  transfer argument is a separate matter and it did not survive. Its premise - that the three
  pre-#152 corpora show zero `vuln/medium` in 270 calls, so option C cannot have changed them - was
  re-measured on those same three corpora at those same fingerprints and came back **5 in 270**, all
  five on `admin-check/positive/14-app-router-with-route-on-admin-action.ts` at 5/5. Discard those
  five as the pre-#152 policy did and `admin-check` scores 23/24 positives and **RED at 44/45**:
  option C is the whole difference between green and red on the one detector the argument was
  invoked to carry. The three no longer NEED the argument, since all six now rest on a run at
  post-#152 code; it is recorded as FALSE rather than merely retired because it was cited as sound.
  **This annotation covers FIVE passages moved by the same cause** and they are named here rather
  than corrected separately: this paragraph; "three of them predate #152 and transfer on an
  argument, not a run" in the L-016 entry under Priority 1h; L-014's scope line "across three
  corpora and 270 live calls", which is EXTENDED and not falsified; L-015's "zero `vuln/medium`
  verdicts in 270 calls", whose census table stays a correct DATED record of runs `30754480093`,
  `30769713479` and `30821994020` and whose GENERALISATION is the part that falls; and L-021, whose
  named flake did not reproduce. Each carries a one-line pointer back here. The same argument also
  appears in
  `docs/measurements/webhook-unverified-stage3-2026-08-07.json` under `statedResidual`; that is a
  dated artifact of 2026-08-07 and is left as written.

  **WHY THIS BLOCK IS THE URGENT HALF OF THE RUN'S RECORD.** The two failures pull in opposite
  directions, so neither one covers for the other. A reader arriving here finds a residual that is
  now closed, which makes F-004's evidence look weaker than it is, sitting beside an argument the
  same run refuted, which makes it look better founded than it was. Landing the resolution without
  this block would leave the tracker asserting, on the strength of a run, a premise that run
  measured to be false.

  **THE RULING'S STATED RESIDUAL, recorded as a LIMIT and explicitly NOT as a reason to spend the
  difference.** Six greens at six different SHAs do NOT prove the six pass SIMULTANEOUSLY at one
  SHA. Three of them (`idor-tenant`, `idor`, `admin-check`) predate #152 and transfer to the
  shipped emit policy on the argument that their censuses show zero `vuln/medium` across 270 calls,
  so option C cannot have changed them. **That is an argument, not a run, and it must be cited as
  one whenever F-004's closure is described.**

  **PRE-REGISTERED FOR `auth-bypass`, RECORDED BEFORE THE RUN**, in
  `docs/measurements/webhook-unverified-stage3-2026-08-07.json` under
  `preRegisteredAuthBypass_2026_08_08`, carrying `recordedBeforeTheRun: true` with this commit as
  its timestamp. 37 model-reaching, 185 calls at n=5. Point **$1.54**, band **$1.42-$1.66**, ceiling
  **$2.00**. **THAT BAND TESTS NOTHING, AND SAYS SO IN ADVANCE**: it contains the computed model
  ($1.5422), the flat constant ($1.5318), the withdrawn calibration ($1.49) and the mechanism-only
  model ($1.4322), and the two leading candidates disagree by 0.7%. **No corroboration of any cost
  model may be claimed from that run, however it lands.** The out-of-sample slot was never able to
  buy a cost result; that follows from the corpus's structure, not from any choice made here. The
  detection prediction is 45/45 with ZERO declarations required, `positive/15` resolving the
  documented 44/45 miss, and zero H7 lane deferrals. Two refinements surfaced while recording it,
  both narrowing the risk without changing the prediction: only **37 of 45** fixtures can fail,
  since 8 negatives are pre-filtered and cannot assert; and `positive/15` can no longer miss via
  MEDIUM, because option C emits it, so a miss now requires a sign change to `safe`. The one named
  red is `negative/14-app-router-bare-public-readonly.ts`, the only `safe/low` recording in the
  corpus, and the flip it would take is a **sign change on `isVulnerable`, not a confidence
  wobble** - `scoreNegative` ignores confidence, and the only fixture ever observed to waver live
  moved confidence while the sign held. **It must not be declared away if it flips**: a live run
  showing a wrong verdict documents that it OCCURRED, never that it is right, and declaring it
  would be the declare-the-positive move performed on the other side of the equation.

  **SIXTH PAID RUN - run `31277606806`, 2026-08-08, `auth-bypass` alone, conclusion `success` in
  22m44s at `main` c02b37fe, which is the squash SHA of the commit that landed this run's own
  pre-registration. MEASURED $1.5967 over 185 priced calls; 0 no-verdict, 0 transport failures, 0
  emitted warnings; fingerprint `45a17ae07c26` matching shipping. Aggregates 22/22 positives, 23/23
  negatives, 45/45 combined, PASS, with ZERO declarations used.** The verdict census reconciled 225
  of 225 executed runs and the ledger's 185 calls against 185 model-reaching runs with 0 auxiliary.
  No negative was called vulnerable on any run. Cumulative stage-3 spend: **$5.8566**.

  **THE RESULT THAT MATTERS IS NOT THE PASS, AND THIS TIME THE COUNTERFACTUAL IS THE DOCUMENTED
  NUMBER ITSELF.** Under the pre-#152 emit policy this exact run scores **44/45 and FAILS**. All
  four `vuln/medium` verdicts in the run fell on `positive/15-app-router-with-account-api-key-no-
  enforce.ts`, runs 1 through 4; run 5 returned `vuln/high`. Discard the four, as the old policy
  did, and POS-15 flags 1/5 against a >= 4/5 bar, positives fall to 21/22 and the suite lands on
  exactly the 44/45 that `docs/detector-capabilities.md` has carried since 2026-06-13 - same
  fixture, same mechanism, same number. Option C is the whole difference between red and green.
  Second detector to show this after `webhook-unverified` at `31208881040`; two corpora, still not
  a law. The MEDIUM reasoning was READ rather than assumed: on all four runs the model hedges to
  MEDIUM because the wrapper plausibly authenticates, while the finding itself is that the handler
  body applies no ownership filter, so any authenticated caller can delete any label. A correct
  uncertainty, discarded by the old policy.

  **THE BAND LANDED INSIDE AND CORROBORATES NOTHING, EXACTLY AS PRE-COMMITTED.** $1.5967 against
  band $1.42-$1.66, point $1.54, so 3.7% above the point and 4.0% below the top. That band was
  recorded in advance as UNINFORMATIVE - it contains the computed model, the flat constant, the
  withdrawn calibration and the mechanism-only model, and the two leading candidates disagree by
  0.7%. **No corroboration of any cost model is claimed here and none may be cited from here.** The
  single inference the cost supports is that the corpus-drift tripwire did NOT fire: the miss is
  4.1%, far inside the 20% threshold, so the frozen recordings still describe the live run. The
  flat constant's measured error envelope stays **-19.0% to +17.0%, UNCHANGED**; this is a sixth
  point well inside it, and an unwidened envelope is not confirmation.

  **THE CENSUS WAS RIGHT ABOUT THE OUTCOME AND WRONG ABOUT THE MECHANISM, AND n=1 CANNOT SAY WHICH
  FIXTURE IS THE EXCEPTION.** POS-15's single recording is `vuln/high`, read from the replay
  fixture rather than from the census summary. Live, POS-15 is 80% MEDIUM: the recording sampled
  the 20% minority branch. The corpus-wide fidelity is the uncomfortable part - **36 of 37
  model-reaching fixtures reproduced their recording on all five runs, and exactly one did not.**
  97.3% is high enough to be trusted and does not identify its own exception. The "zero
  declarations required" prediction was correct, and correct for a reason it did not state: under
  option C a MEDIUM positive flags anyway, so the emit policy absorbed the error.

  **AND THE DIVERGENCE WAS CONFIDENCE-ONLY, WHICH NARROWS THIS SHARPLY - THE OBVIOUS NEGATIVE
  COUNTERFACTUAL DOES NOT FOLLOW AND MUST NOT BE CITED.** POS-15 held `isVulnerable` TRUE on all
  five runs; only its confidence moved. Decomposed, the census's **SIGN fidelity is 37 of 37 and
  its CONFIDENCE fidelity is 36 of 37** - nothing in 185 calls changed a recorded sign. Transposing
  this divergence onto a negative therefore produces no red at all: `scoreNegative` ignores
  confidence entirely, so a negative recorded `safe/high` and living at `safe/medium` still passes
  5/5 clean and seeds no declaration. **The observed error class is harmless on negatives by
  construction, not by luck**, and it is harmless on positives because option C makes a positive's
  fate turn on sign too. Under the RETIRED policy that same error is precisely what produced 44/45,
  so the safety is a property of option C and not of the census. **The genuinely unmeasured
  residual is a SIGN divergence from an n=1 seed** - the only class that can red a run, of which
  this run produced zero instances, so it offers no estimate of its frequency. 37 of 37 at n=5
  bounds it loosely and does not exclude it. State the sign/confidence split whenever a declaration
  is seeded from n=1, because only the sign half can fail a gate.

  **THE PRE-REGISTRATION CONTRADICTED ITSELF, AND THE CONTRADICTION WAS FREE TO CATCH.** It gave
  two incompatible mechanisms for the same predicted outcome: `pos15Resolves` said POS-15 flags
  because its recording is HIGH rather than the MEDIUM the 2026-06-13 baseline recorded, while its
  second stated refinement said POS-15 can no longer miss via MEDIUM because option C now emits
  one. Only one can be operative. **Had POS-15 genuinely been HIGH, option C would have been
  irrelevant to it, it would have flagged under the old policy too, and the 44/45 baseline could
  never have existed** - so the tracked number was itself evidence against the mechanism claimed
  beside it. The run adjudicated for the refinement. A prediction can be internally inconsistent
  and still call the outcome; checking a mechanism against the repo's own recorded history costs
  nothing and was not done.

  **THE NAMED RED DID NOT FIRE, AND ITS PRE-COMMITMENT STANDS UNEXERCISED.**
  `negative/14-app-router-bare-public-readonly.ts`, the corpus's only `safe/low` recording, came
  back clean 5/5 and held both sign and confidence on every run. The commitment that a flip must
  not be declared away was never tested and remains binding. Note the asymmetry worth carrying
  forward: the corpus's one LOW-confidence recording was faithful and its divergence came from a
  HIGH-confidence one, so recorded confidence did not predict which recording would hold.

  **WHAT THIS RUN DOES NOT DO.** It does not lift F-004. Under the owner's 2026-08-08 ruling that
  gate is six per-detector greens; five detectors now have one, `env-exposure` has not been re-run
  since option C shipped, and **F-004 REMAINS OPEN**. It does not calibrate anything - R3 forbids
  reading zero FP at n=5 as calibration and the harness printed that ceiling itself. It does not
  prove the six pass simultaneously at one SHA. And it does not settle whether emitting MEDIUM to
  customers is right in general: the medium lane's clean record is six entries, and six is not a
  rate. Full record: `docs/measurements/auth-bypass-stage3-2026-08-08.json`; the pre-registration
  is resolved in place under `preRegisteredAuthBypass_2026_08_08.RESOLUTION_2026_08_08` in
  `docs/measurements/webhook-unverified-stage3-2026-08-07.json`, values preserved unedited.

  **THE `all` DISPATCH - run `31711397888`, 2026-08-13, ALL SIX detectors in one run, conclusion
  `success` in 1h16m at `main` `6a4c1373`, the squash SHA of the commit that landed this run's own
  pre-registration. MEASURED $5.8273 over 710 priced calls; 0 no-verdict, 0 transport failures, 0
  warnings and 0 errors emitted. Aggregates 169/169 - env-exposure 20/20, webhook-unverified 35/35,
  auth-bypass 45/45, admin-check 45/45, idor 18/18, idor-tenant 6/6 - every one against a gate
  demanding 100% of its corpus, so there was no slack anywhere to absorb a miss. All six
  `SYSTEM_PROMPT` fingerprints matched the per-detector runs the predictions were read from.** Every
  verdict census RECONCILED and the ledger's call count matched the model-reaching run count in all
  six. **Single dispatch proven by ENUMERATION, not by the printed link**: the workflow's run list
  holds 11 runs and exactly one at `6a4c1373`, `run_attempt` 1. Stage-3 cumulative **$12.9967**,
  of which this run is 45%. Full resolution in `docs/measurements/all-stage3-2026-08-13.json` under
  `RESOLUTION_2026_08_13`; the 36 pre-registered keys there are asserted byte-identical by a
  NEGATIVE CONTROL that deletes the resolution and compares the remainder against the git blob
  rather than by inspecting them, and the file's diff is 90 additions and 0 deletions.

  **WHAT IT CLOSES AND WHAT IT DOES NOT.** It closes the simultaneity residual as pre-registered and
  narrows nothing else; the smaller residual that now travels with the claim is that one
  simultaneous green is ONE SAMPLE at ONE MOMENT and binds no future run. **IT DOES NOT LIFT
  F-004.** That gate is six per-detector greens under the owner's 2026-08-08 ruling, the ruling is
  Abo Jad's, this run did not reopen it and this entry does not re-argue it. It calibrates nothing
  (R3, printed by the harness itself six times in this run), shows nothing about whether the
  thresholds discriminate, and says nothing about `secrets-exposure`, `idor-multi`, the two lane
  tests or the h8 escalation test.

  **ANNOTATION (2026-08-14): THE SHELL HALF IS NOW CLOSED, AND THE PARAGRAPH BELOW IS SUPERSEDED IN
  ITS LAST CLAUSE ONLY.** Cause: a zero-spend replay of this step's own `run:` block with `npm`
  stubbed, executed 2026-08-14. **There is no causing PR to name, because the cause is a measurement
  and not a merge**; the annotated claim was asserted by PR #168, cited here for provenance rather
  than as the cause. **Everything below about THE RUN remains correct** - none of those mechanisms
  fired in run `31711397888`, and that run is still not evidence about any of them. What is
  superseded is the forward-looking clause alone: the branches are no longer unresolved, because a
  different instrument reached them. **This is the SHELL HALF and not #166**; the sentence "#166 is
  validated" must not be written from it.

  **WHAT WAS VALIDATED, AND AGAINST WHAT INPUT.** Driven by the six VERBATIM `cost:` lines run
  `31711397888` emitted, plus the real `NOT MEASURED` line from run `30467532167`'s retained log,
  plus `cost: no calls made` copied as a literal from `stability-harness.ts`. Only the MIXED shape
  was synthesised, from the harness's own template, because no MIXED line exists anywhere in the
  retained history - searched for rather than assumed, which corroborates this file's "historical
  rate ZERO" from a second direction. Nine cases, 49 mechanical assertions, every branch carrying an
  inversion, and the assertion harness itself negative-controlled until it failed.

  - **THE RIG REPRODUCED REALITY BEFORE ANYTHING WAS READ FROM IT.** Replaying the six real lines at
    $8.00 returned all six ceilings and $5.8273 identically. A rig that cannot reproduce the run it
    models is worthless, so this was asserted first. The stub was also confirmed to SHADOW a working
    `npm` rather than to pass because `npm` was absent, and to have executed rather than merely
    resolved.
  - **CONTINUE-PAST-FAILURE.** A red injected at detector 3 left all six INVOKED, counted from the
    stub's own invocation record, which measures invocation rather than the loop printing a line
    about it. Exit 1, the failed detector named, footer reporting COMPLETE and not ABORTED.
  - **THE REMAINDER ACROSS A FAILURE.** k=4 received $4.5560, so a failed detector's spend is still
    debited. The inversion is what makes that a property rather than a coincidence: substituting
    $0.5000 for the failed detector's cost moved k=4 to $5.6471. A constant would not have moved.
  - **THE ORDERING FIX THIS FILE ALREADY RECORDS.** A red emitting NO cost line printed BOTH the
    named failure AND the accounting stop, which is precisely the defect that change was made for.
  - **THE BUDGET STOP IS THRESHOLD-SENSITIVE**, on three points: at $8.00 it never fires; at $1.86
    the remainder after two detectors is $0.0071 and it refuses to start the third; at $1.88 it is
    $0.0271, the third STARTS, and the stop fires one iteration later. A stop that fired
    unconditionally would not be a stop.
  - **THE ACCOUNTING STOP KEYS ON COST MODE**, not on the line looking unusual. The decisive control
    is `cost: no calls made`, equally unusual and an ALLOWED mode: it did not halt, all six ran, and
    the total correctly did not advance. MIXED halted while still contributing its amount as a
    stated lower bound.
  - **W-004's PIPE ESCAPING**, exercised for free because the real `NOT MEASURED` line contains a
    pipe, and **THE EXIT TRAP**, which wrote its footer on all nine exits and preserved every status.

  **AND THE SEAM IS NOT VALIDATED, WHICH IS THE WHOLE REASON THIS SAYS SHELL HALF.** This step's own
  comment claims the six in-process guards compose into one run-level bound. **That is TWO claims.**
  The outer one, that the shell computes and hands the correct remainder at every k, is closed above,
  including across a failure and down to a NEGATIVE remainder. The inner one, that a detector honours
  the ceiling it was handed, is untouched and is unreachable by any stub, because it needs a real
  ledger accumulating real cost inside `runStabilityHarness`.

  **THE RESIDUAL IS NOW CONCRETE RATHER THAN A CATEGORY.** In the $1.88 case the shell handed
  detector 3 a ceiling of **$0.0271** against a detector whose measured cost is **$1.5911**, and the
  run continued. The budget gate's own comment says safety comes from the remainder arithmetic and
  not from `MIN_HEADROOM_USD`, so at that point the ENTIRE protection is the in-process guard that
  has never fired. This is the standing #148 residual, unchanged in substance and now carrying a
  number. A live exercise of it has a known price; **that figure is the owner's to weigh and is
  deliberately not argued here.**

  **REPRODUCING IT.** The rig is not tracked, so the METHOD is what transfers and not the artefact:
  extract this step's `run:` block by INDENTATION rather than by line range, put a stub `npm` first
  on `PATH`, and drive it with the lines named above. The trap worth stating is that resolution is
  not execution - assert the stub both shadows a working `npm` and actually ran, or a green from a
  rig that never ran reads exactly like a real one.

  **THE RUN-BUDGET MECHANISM'S FIRST LIVE EXERCISE, AND EXACTLY WHAT IT VALIDATED.** #166's
  remainder handoff had never run against a real detector; it was merged the same day as the
  pre-registration and verified only against a stub. The pre-registration named the identity to
  check - `ceiling_k == run budget - sum(measured 1..k-1)` at every k - and **it holds EXACTLY at
  all six k**, to the four decimals the workflow prints: $8.0000, $7.3500, $6.1471, $4.5560,
  $3.3537, $2.4332 against measured $0.6500, $1.2029, $1.5911, $1.2023, $0.9205, $0.2605 summing to
  the $5.8273 the loop printed, so the arithmetic closes at both ends. **THE VALIDATION IS SCOPED TO
  THE REMAINDER HANDOFF AND NOTHING ELSE.** Three mechanisms remain unexercised and this run is not
  evidence about any of them: the BUDGET STOP never fired (the smallest remainder handed out was
  $2.4332); the ACCOUNTING STOP never fired (all six reported MEASURED, extending the clean
  cost-line record from 590 priced calls to 1300 without testing the branch); and
  **CONTINUE-PAST-FAILURE never fired**, because no detector went red. A green run cannot test the
  failure path, so the thing #166 was actually bought for is still unresolved.

  **THE BAND MISSED, LOW, AND IT IS RECORDED AS A MISS.** Pre-registered band $5.84 to $6.41;
  measured $5.8273, below the floor. Sized both ways deliberately: **0.17% under candidate (A)**,
  the unrounded empirical sum $5.8374 the floor was rounded from, and **0.22% under the floor as
  stated**. Quoting only the first understates the miss against the number actually pre-registered.
  It is not rounded into a hit, and it missed on the same side `webhook-unverified`'s band did on
  2026-08-08, which is n=2 on a property nobody pre-registered and is a note about band-setting, not
  a cost finding. **NO COST MODEL IS CORROBORATED AND THE PRE-COMMITMENT BINDS HARDEST HERE**: the
  number is flattering, sitting 0.17% from (A) and 0.88% from (B), and the tempting move is to
  revise the 6.6-9.0% noise floor downward because this run's per-detector agreement is so tight.
  **That is circular** - it uses this run's numbers to license reading this run's numbers, and one
  sample cannot establish its own noise floor. Candidate (C), the $6.41 upper bound, was NOT
  falsified, and not-falsified is not corroborated. The one inference the cost does support is that
  the corpus-drift tripwire did not fire: the largest per-detector miss is 3.98%.

  **THE TWO NAMED EXCEPTION FIXTURES, REPORTED ON THEIR OWN BEHAVIOUR.**
  `env-exposure/positive/11-redacted-diagnostics.js` flagged **5/5**, all five `vuln/medium`, so it
  did not need the `perPositiveThreshold` slack that carried it at 4/5 on 2026-08-12. **L-021's
  flake did not reproduce**, which is one repeat in a different window on a fixture whose documented
  property is instability, and does not retire L-021.
  `idor-tenant/negative/02-express-prisma-membership.ts` passed clean 5/5 **and wavered again**:
  `safe/medium` on runs 1, 3 and 4 and `safe/low` on runs 2 and 5, so MEDIUM on **3 of 5**, up from
  2 of 5 on 2026-08-02, with its SIGN holding all five times. **The pre-registration's claim that a
  single flake there would RED the run outright was overstated**: that is true of a sign flake and
  false of what happened, because `scoreNegative` ignores confidence and a `safe/medium` never
  reaches `resolveMediumVerdict`. A defect in the pre-registration, not in the run.

  **ZERO NON-MAXIMAL SCORES ANYWHERE, so L-014's pattern holds across another 710 calls.** All 169
  fixtures scored at ceiling - 87 positives `flagged 5/5`, 82 negatives `clean 5/5` - checked over
  every STABILITY REPORT line rather than sampled. At `perPositiveThreshold` 5 this run returns an
  identical verdict, and at 3 likewise. L-014 is now evidenced by 169 fixtures and 710 calls at one
  SHA on top of the 69 fixtures and 270 calls it opened on, and remains entirely unverified as
  discriminating. The qualification it owes itself holds again and harder: "zero non-maximal SCORES"
  is not "zero variance", and 37 `vuln/medium` plus 3 `safe/medium` verdicts occurred in the same
  run, all of them in the field no threshold reads.

  **THE RETIRED NUMBER, AND THE COUNTERFACTUAL THAT MAKES IT MATTER.** See the 2026-08-14 annotation
  above for the alert; the figures are here. The confidence drift named in this paragraph is now
  OPEN WORK as **L-022** in Priority 1g, widened there from these three corpora to all six
  fingerprint-matched pairs; a reader wanting the drift as a live item, rather than as this run's
  history, should go there. Across all six detectors: **37 `vuln/medium` in 710
  calls**. Across the three pre-#152 corpora alone, re-measured at unchanged fingerprints: **5 in
  270 where there were 0**, `admin-check` moving 0-in-150 to 5-in-150 at `ed52ebe3db91`. **The SIGN
  is exactly unmoved** - 115 vulnerable and 155 safe across those 270 calls, both times - and all
  five new mediums came out of the `vuln/high` column, which fell 115 to 110. That is **live
  confidence drift on identical prompts and identical corpora with `isVulnerable` unmoved**. Summing
  the positive column deltas gives **AT LEAST 27 of 270 runs** changing confidence class
  (`admin-check` `safe/high` +20 and `vuln/medium` +5, `idor` `safe/high` +1, `idor-tenant`
  `safe/medium` +1); **it is a LOWER BOUND and must be cited as one**, because offsetting moves
  cancel inside an aggregate delta and counting aggregate movement as per-run movement is the
  lines-are-not-occurrences error. **DERIVED FREE from the run's own verdict lines: under the
  pre-#152 emit policy this exact run scores FOUR OF SIX RED.** Discard every `vuln/medium` and
  re-score positives, holding negative scoring fixed: `env-exposure` positives 9/12, **RED at
  17/20** (positives 03, 11 and 12 each 5/5 medium); `webhook-unverified` 16/17, **RED at 34/35**,
  reproducing this corpus's documented 16/17; `auth-bypass` 21/22, **RED at 44/45**, reproducing its
  documented 44/45; `admin-check` 23/24, **RED at 44/45**; `idor` and `idor-tenant` carry no
  `vuln/medium` and stay green. Combined **163/169**. **This does not say any detector got worse** -
  every verdict was correct on its designed class and all six passed - and it does not license
  reopening option C, which is shipped. What it does is make L-014's explanation (a) much weaker
  than the two `safe/medium` verdicts already made it: the line runs between `isVulnerable` and
  `confidence`, both structured, and the confidence side is now measurably mobile ACROSS TIME and
  not merely across runs inside one window.

  **THE SCRIPT-ECHO ARTIFACT, recorded in its general form because it inflates any count taken off
  an Actions log.** A job log echoes the SOURCE of every `run:` block inside its
  `##[group]Run ... ##[endgroup]` region before that step emits anything, so a grep matches the
  script's text as well as its output. On this log (3121 lines; paid-step source 229-447, output
  448-3065) whole-log versus output-only counts run `cost:` 16 vs 6, a 167% inflation;
  `===== running test:` 7 vs 6; `MEASURED` 41 vs 13. **The sharper case is false positives for
  events that never happened**: `BUDGET EXHAUSTED`, `HALT`, `SKIPPED:`, `accounting` and
  `::warning::` appear ONLY in echoed source and never in output, and `::error::` appears 14 times
  whole and 0 times in output, 8 of those 14 belonging to the three guard steps rather than the paid
  one. A whole-log grep for any of them reports a hit on a run where the event did not occur. Every
  count in the resolution was taken from lines 448-3065 only. **General form: an instrument reading
  a transcript that contains its own subject's source cannot separate description from occurrence**,
  which is the lines-are-not-occurrences rule one level up.

  **#148's LIVE ABORT PATH REMAINS UNEXERCISED AND NONE WAS ENGINEERED.** `SpendCeilingExceeded`
  appears nowhere in the log, in echoed source or in output, and neither does `ceiling exceeded`.
  The closest approach was `auth-bypass` spending $1.5911 against a handed ceiling of $6.1471, about
  26% of it. The pre-registration committed that the $8.00 ceiling was set so it would not fire and
  would not be lowered to obtain the observation; that commitment was kept.

  **WHAT THE FALSIFICATION ESTABLISHES, stated narrowly.** The bias-corrected calibration does not
  transfer across prompt size. It does NOT establish that the flat constant is correct — env-exposure
  landing near $0.70 is consistent with the flat constant AND with several other models, and one
  point does not select among them. The cold/warm/per-process decomposition this file has wanted
  since #118 remains unbuilt and is now the only route to a defensible estimator. Cost to build it:
  $0 — it is a re-analysis of ledger data already retained from four paid runs, not a new
  measurement.

  **THIS ENTRY EXISTS BECAUSE THE CONSEQUENCE WAS NEARLY LOST.** The run happened on 2026-08-04, the
  rule fired, and nothing was written down; the tracker carried two live bands its own decision rule
  had already retired for three days. A pre-registration that is not resolved in writing decays into
  a rationalisation, which is the exact failure it was adopted to prevent. Resolve the band in the
  same beat as the run.

  **WHAT THIS RUN DOES NOT DO.** It does not lift F-004, which gates on all six detectors; three
  have now run live. It does not make admin-check calibrated — R3 forbids that inference and the
  harness printed its own ceiling again: *zero FP at n=5 means "no FP at this resolution," not
  "calibrated."* And its heaviest output is not the third all-maximal corpus but the verdict-lane
  census recorded as L-015. H7 is NARROWED, not closed; see Priority 1b. Cumulative stage-3 spend:
  $0.2713 + $0.9204 + $1.2001 = **$2.3918**.

  **SPEND CEILING, added before the fourth run. Zero spend to build.** Through the first three paid
  runs the only spend control was a pre-registered band plus the discipline to honour it, and
  discipline is a person. `runStabilityHarness` now accepts an optional `haltAboveUsd`, falling back
  to `FIXOR_HALT_USD`, and aborts with a named `SpendCeilingExceeded` once the call ledger's real
  summed cost crosses it. Checked PER ITERATION, so overshoot is bounded to a single call. The
  stage-3 workflow gains a `max_spend_usd` input that is REQUIRED with NO DEFAULT — a figure stated
  deliberately per dispatch rather than inherited — validated by a new guard 3 that also rejects
  anything above a $10.00 sanity bound, which catches the order-of-magnitude fat-finger ("10" for
  "1.0") that would leave a nominal ceiling in place while removing all its value.

  **THREE PROPERTIES IT WAS BUILT TO HAVE, each answering a failure this file already records.**
  INERT WHEN ABSENT: no default, so every existing entry point behaves identically and the
  measurements being paid for stay uncontaminated — the same asymmetry `costPerLlmCallUsd`
  deliberately keeps. FAIL-CLOSED: a set-but-unparseable ceiling THROWS in both the workflow and the
  harness rather than silently meaning "no ceiling", because fail-open is exactly the shape of the
  guard-1 bug where a secret of " " was non-empty to `-z` and proceeded to spend. THROWN, NEVER
  RETURNED: a truncated `StabilityReport` flowing through the normal PASS/FAIL computation could
  print PASS on a run that stopped early, which would be a new false-green surface inside the one
  gate built to prevent them.

  **WHAT IT DOES NOT BOUND, recorded because the owner nearly acted on the wrong reading.** It
  bounds the MAGNITUDE OF ONE RUN. It does NOT bound the NUMBER of runs: each dispatch carries its
  own independent ceiling and `concurrency` queues a second dispatch rather than refusing it, so two
  runs under a $1.00 ceiling can spend $2.00 between them and neither aborts. The release condition
  for relaxing the delete-the-secret-every-time discipline was "a duplicate dispatch is impossible
  or bounded", and this guard satisfies neither. **Single-spend still rests entirely on dispatching
  once. Do not cite this guard as a reason to relax that.**

  **THE DESIGN DISCOVERY, found by building it rather than by specifying it.** `stabilityRunDir`
  wraps `detect()` in a try/catch that converts EVERY error into an `error:` fixture result. A
  ceiling check written the obvious way — beside the cost accumulation, inside that try — is
  swallowed by it: the abort is relabelled as a fixture error and the run KEEPS SPENDING. The guard
  would have existed, passed review, and bounded nothing. Both the accumulation and the check
  therefore sit OUTSIDE the try; the accumulator reads the ledger delta a second time, which is safe
  because `llmCallsSince` is a pure delta from its snapshot, and it also means a detector that
  throws mid-call still has its spend counted, where the in-try figure would have missed it.

  **PROVEN BY NEGATIVE CONTROL, not by a green check.** `test:spend-ceiling` is keyless and joins
  `test:ci`. Because a ceiling reading MEASURED cost cannot fire on any ordinary keyless path (replay
  is unpriced; canned responses carry zero usage), the test drives `recordLlmCall` directly with a
  synthetic priced cost. Six cases; the load-bearing one is that a ceiling ABOVE the total must
  COMPLETE, since a guard that halts everything is not a guard. The placement claim was then verified
  by reverting it: with the check moved back inside the try, cases 3 and 4 fail with exactly the
  swallow message while 1, 2, 5 and 6 still pass, so the failure is specific to the placement and not
  general breakage. A ceiling that is never exercised is the failure class this project keeps
  catching — guard 1 asserts presence and never validity, a merged workflow that never ran closes
  nothing — and it would have been the worst instance yet, because it buys false confidence about
  money.

  **UPDATE 2026-08-02 (run `30754480093`): the six items below are the PRE-RUN prediction and are
  now partly resolved. Resolved in place, item by item, rather than rewritten, so the prediction
  and the outcome can be read side by side.** (1) CLOSED for this corpus only. (2) HALF: shape 2
  (MEASURED) was emitted AND parsed live for the first time; shape 4 (MIXED) and the LOWER BOUND
  flag remain unexercised. (3) CLOSED — the success footer rendered (`All selected detectors
  passed. Measured total: $0.2713`). (4) STILL OPEN — the run finished in 3m57s, which tells us
  nothing about the 120-minute ceiling. (5) CLOSED — key validity is proven by 30 priced calls.
  (6) **NARROWED, NOT CLOSED.** The thresholds have now run against real verdicts, but EVERY
  fixture scored at the maximum, so `perPositiveThreshold: 4` never had to discriminate: a
  5/5-only run cannot distinguish a threshold of 4 from a threshold of 5. The threshold logic
  executed in the region where it cannot fail, which is the ninth reasoning guardrail pointed at
  our own green result.

  **WHAT REMAINS PROVABLE ONLY BY A PAID RUN.** Recorded because a paid run is the next step, and
  the record should state what that run is buying.

  1. DETECTION QUALITY. Zero verdicts were produced by either rehearsal. In (b) every positive
     scored `flagged 0/5 FAIL` and every negative `correctly-skipped 5/5 PASS`, and those negative
     passes are HOLLOW: a negative passes when nothing is flagged, and nothing was flagged because
     every call errored. The harness states this itself ("Any pass on a negative may be hollow")
     and failed the run on `totalLlmErrors`, which is that gate working as designed.
  2. COST SHAPES 2 (MEASURED) and 4 (MIXED). Both require calls that return usage, so neither has
     ever been emitted live. The summing arithmetic and the MIXED LOWER BOUND flag remain
     unexercised end to end. Only shape 3 has been observed live.
  3. THE FOOTER ON A SUCCESSFUL RUN. Only the aborted path has rendered. The success path, without
     the RUN ABORTED banner, has never been produced.
  4. W-001's TIMEOUT ARITHMETIC. The 120-minute ceiling remains theory: run (b) finished in 54
     seconds, so nothing has tested the wall.
  5. KEY VALIDITY. Guard 1 proves presence and never validity, exactly as the DELIBERATE NON-FIX
     note under W-003 states. Rehearsal (b) is the live demonstration of that gap: a well-formed
     key cleared the guard and failed at the API boundary.
  6. THE 4/5 AND 5/5 THRESHOLD LOGIC. `perPositiveThreshold: 4` and `perNegativeThreshold: 5` have
     never been evaluated against real verdicts, only against the degenerate all-error case.

- **F-003 RESOLVED, F-002 NARROWED - PR #141, squash
  `38d5c7cae71a97c2f3924d7a946d4f8e1734000e`.** The coverage-integrity gate on Engine A now sees
  two failure classes it was structurally blind to. Both were the shape the second reasoning
  guardrail names: an error path that kept going and produced zero findings indistinguishable from
  "analyzed and found clean". Neither reached the gate, because the gate counts `callClaude`
  outcomes at the client chokepoint and both failures happen OUTSIDE it. The demonstration was a
  two-file repo with both files unreadable: it reported both as scanned, zero findings, full
  coverage, exit 0 — a scan that read nothing, presenting as clean. That is an AFFIRMATIVE false
  assurance, not a silence, which is why it was treated as more than a missing warning.

  Exact scope, and only this scope:
  1. A file whose analysis aborted is recorded as `FileScanResult.notAnalyzed` carrying the STAGE
     it died at (`read`, `build-diff`, `resolve-route-guard`, `detect`), so an operator can tell a
     permissions problem from a bug. The outer catch always spanned more than the read; naming the
     stage is what makes that catchment legible.
  2. A detector that threw is recorded as a `FileScanResult.detectorFailures` entry carrying the
     detector id. Casualties BY NAME, never as a count, per the guardrail.
  3. Both render by name in the report's "Coverage gaps" section, and both feed
     `countCoverageDegradations` (`cli/report-builder.ts`), whose single total drives the banner,
     the summary block AND the exit code, so the report and the exit code cannot disagree.
  4. `coverageExitCode` keeps its signature and its one job. What COUNTS as degradation is composed
     by the caller, so the exit-code mapping stays the one place that maps "something went wrong" to
     a number.
  5. The three channels are deliberately NOT merged into the `llm-coverage` tally. That tally means
     "detection calls attempted/failed" and is read by the SARIF invocation record and by spend
     measurement; laundering an unreadable file into it as a failed API call would corrupt both.
     They share a verdict, not a counter.
  6. "Total files scanned" counted files the scan never opened. The report now separates files
     ENUMERATED from files fully ANALYZED.
  7. New deterministic keyless test `src/test/test-scan-coverage-integrity.ts`, wired into `test:ci`
     as `test:scan-coverage`. No API spend.

  **BREAKING, and recorded as such because it changes an automation contract:** the scan CLI exits
  2 on two failure classes that previously exited 0. Runs that were green may now be red. That is
  the point — those runs were never clean.

  **UPDATE 2026-08-02 (PR #143, squash `7cbc3893`): the paragraph below is a dated record of the
  state at #141, not a live status. F-002's Engine B half is now CLOSED and its ledger row reads
  RESOLVED.** The paragraph's closing observation held up: the half-fixed finding was not read as
  done at a glance, and the half it named as carrying the larger blast radius is exactly the half
  #143 closed.

  **F-002 is NARROWED, NOT CLOSED, and the ledger row stays OPEN.** Item 2 above fixes the detector
  throw on Engine A only. The identical defect is live on Engine B (`runAuditorWorkflow`), the
  CUSTOMER-FACING path, so the larger blast radius is precisely the part still open. Recorded
  explicitly because a half-fixed finding whose visible half is fixed is the easiest kind to read as
  done at a glance.

  **`docs/READINESS-AUDIT.md` deliberately NOT edited, weighed and accepted.** It carries F-003 on
  four surfaces (the Evidentiary-gaps summary bullet, the MEDIUM entries for F-002 and F-003, and
  item 3 of its ordered work list), all now stale. Left alone anyway: the audit is a DATED snapshot
  ("Date: 2026-07-01 ... Diagnosis only - no fixes applied") and this file already records that it
  "is left unedited; it remains an accurate record of what the audit itself gated". The settling
  evidence is the file's own behavior, per the `scope a convention before enforcing it` guardrail:
  the audit has been touched exactly once, at creation in PR #75, and was NOT touched when F-001 —
  its own headline gate, still described in its VERDICT banner as the thing blocking READY — was
  resolved. A MEDIUM does not earn an edit that a HIGH did not. Recorded here so a later reader
  knows this was decided rather than missed, which is the whole cost of a deliberate deferral.

- **F-002 RESOLVED - PR #143, squash `7cbc3893e0b8c40667d446952f638ee6c69de883`.** The Engine B
  half, `runAuditorWorkflow`, the shipped customer-facing path. A detector that threw was caught
  by `Promise.allSettled`, captured to Sentry, logged, and skipped; the run then reported
  `status: "no_action"`, `errors: []`, and SARIF `invocations[0].executionSuccessful: true` with
  no notification. Better OBSERVED than Engine A's pre-#141 path and just as invisible to the
  run's own verdict, which is the point: Sentry is read by us, and SARIF is read by GitHub Code
  Scanning with no human in the loop. That flag was an AFFIRMATIVE false assurance, not a missing
  warning.

  Exact scope, and only this scope:
  1. A thrown detector is recorded as `WorkflowResult.detectorFailures`, carrying the detector id.
     Casualties BY NAME, never as a count, per the guardrail. Same field name and shape as Engine
     A's `FileScanResult.detectorFailures`, so the correspondence is visible rather than
     coincidental.
  2. It pushes a `WorkflowError` through the SAME channel as the LLM-coverage failure and the
     route-guard degradation, so the status machine cannot tell the three apart. `status` can
     never read `no_action` or `success` while any of them is set.
  3. SARIF `executionSuccessful` is now COMPOSED from every coverage channel (failed LLM calls
     AND thrown detectors) rather than read off the LLM tally alone, and the notification names
     each cause. Route-guard failures are deliberately NOT in this composition; see F-014.
  4. The channels are NOT merged into `llmCoverage`. That tally means "detection calls
     attempted/failed" and is read by spend measurement; laundering a thrown detector into it as
     a failed API call would corrupt the spend record. They share a verdict, not a counter.
  5. `errText` extracted to `src/lib/err-text.ts` and imported by BOTH engines. Two copies of a
     truncation helper would let one failure render two ways depending on which engine saw it.
     One implementation is what makes the symmetry claim in item 7 true rather than approximately
     true.
  6. New deterministic keyless test `src/test/test-workflow-coverage-integrity.ts`, wired into
     `test:ci` as `test:workflow-coverage`, beside its Engine A twin `test:scan-coverage`. Zero
     API spend, by four independent locks (key deleted; base URL pointed at a dead loopback port;
     a benign diff that clears no prefilter; and both workflow cases ASSERT
     `llmCoverage.attempted === 0`, so a prefilter that ever starts matching fails the test loudly
     instead of quietly starting to spend). The first three PREVENT, the fourth DETECTS.
  7. **The symmetry claim, stated narrow on purpose.** The engines are symmetric ON THE
     DETECTOR-THROW CHANNEL: same field name, same shape, same rendering helper, same inability to
     read as clean. They are NOT symmetric on the route-guard channel, and F-014 is that
     asymmetry. Written narrow because a PR that removes three false claims must not add a fourth,
     and "the engines are symmetric" unqualified would have been one.

  **VERIFIED BY NEGATIVE CONTROL, not by a green run.** 25 assertions passing proves nothing on
  its own. Reverting ONLY the SARIF composition predicate (item 3) back to `cov.failed > 0`
  failed EXACTLY the three case-1 assertions and no others, with every workflow-side assertion
  still green. That reproduces the false-closure scenario mechanically and demonstrates the test
  DETECTS the defect rather than agreeing with the fix. This is the standard recorded as the
  ninth reasoning guardrail.

  **Recorded, not defended with code:** the injected failure is an `async` detector whose promise
  rejects, which is the only shape reachable from shipping code today — all six shipping detectors
  are declared `async detect(`, so a SYNCHRONOUS throw (which would escape `Promise.allSettled`
  and crash the run rather than degrade it) cannot occur. That is an observation about the current
  registry, not a guarantee. It lives in the test's doc comment, which is what a person changing
  the registry reads; a ledger row for an unreachable hypothetical would be noise, on the same
  reasoning that rejected a duplicate guardrail two stages earlier.

**ANNOTATION (2026-08-15): ASSERTION 4 FAILED AT #171, IN THE ARM THE BLOCK BELOW RECORDS AS THE
GREEN ONE, AND THE MECHANISM THAT BLOCK NAMES DID NOT OPERATE.** Cause: the merge of PR #171
(squash `6c7d9842`), executed from the merged branch exactly as the Mechanism paragraph below
describes. **Placed above rather than below because the block's interior is misleading on contact** —
a reader reaching "Only assertion 4 tests the client half" would carry it forward as a live
guarantee. The block is a dated record of what was measured at #143 and **nothing in it is
rewritten**. Recorded here because this tracker records instrument failures.

**WHAT WAS OBSERVED.** Observations only; the one reading drawn from them is separated out below.

- `gh pr merge 171 --squash --delete-branch --match-head-commit 4d66ff54c999e10dfd1b2a113fa0d4ee1a8bc8a1`
  **exited 0 and printed nothing**, on stdout or stderr.
- **HEAD remained on `docs/f004-coverage-unit`**, at `4d66ff54c999e10dfd1b2a113fa0d4ee1a8bc8a1`,
  after the command returned.
- **The local ref survived.** `git branch --list docs/f004-coverage-unit` returned it.
- **The remote ref is gone.** `GET /repos/tornidomaroc-web/fixor/git/ref/heads/docs/f004-coverage-unit`
  returned a real `HTTP/2.0 404 Not Found`, gh exit 1.
- **The working tree was clean and local `main` existed**, at `a8cf7065`.
- **Local `main` was not fast-forwarded by gh.** The manual `git pull --ff-only origin main` that
  followed reported `Updating a8cf706..6c7d984`.
- **`origin/main` was not updated by gh either.** That same pull reported
  `a8cf706..6c7d984  main -> origin/main`, and `git fetch --prune origin` had been run immediately
  BEFORE the merge, so the remote-tracking ref was current when gh was invoked.
- Environment: gh 2.91.0, Windows; repo `delete_branch_on_merge` read `true` at the time.

**THE EVIDENCE IS LIVE, AND ONE COMMAND DESTROYS IT.** `docs/f004-coverage-unit` is still present in
the executor's clone at `4d66ff54c999e10dfd1b2a113fa0d4ee1a8bc8a1`, with
`origin/docs/f004-coverage-unit` still present as a stale remote-tracking ref. **A single
`git fetch --prune` removes the tracking ref; a single `git branch -d`/`-D` removes the local one.**
It was deliberately not tidied. Read it before running either.

**THE ONE READING, STATED SEPARATELY FROM THE OBSERVATIONS.** The Mechanism paragraph below records
gh doing four things at #143: fetch, fast-forward local `main`, switch HEAD, then delete the local
branch. At #171 **none of the four occurred**. gh took no client-side action at all.

**CONSEQUENCE FOR THE PROTOCOL, AT ITS TRUE STRENGTH.** Assertion 3 is satisfied by the server-side
`delete_branch_on_merge` setting alone and is not evidence about the client — that is the block
below's own finding, and it is unchanged. Assertion 4 is now **observed to fail in the configuration
previously recorded as green**. Assertions 1 and 2 read the server. **So no assertion in §5
currently speaks to the client at all**, and the summary that "only assertion 4 is" evidence about
the client is now a claim about an assertion that has failed while gh reported success. **Assertion
2 remains the only strong one**, and its strength is unchanged: at #171 the PR-head tree and `main`'s
tree were both `c3ca7761462710f77840f6d076c9ecb6b8686006`, and because that value was captured
BEFORE the merge it also establishes that nothing was added between the capture and the squash.

**WHAT THIS DOES TO THE EARLIER OBSERVATIONS: NOTHING IS DELETED.** They stand as dated records of
what was seen. The assertion-4 ledger now reads, by arm:

| arm | observations | outcome |
|---|---|---|
| invoked FROM the merged branch | #143, #160, **#171** | green, green, **RED** |
| invoked from an already-checked-out base | #141, #153, #154 | red, red, red |

**Whether the greens still mean anything.** They remain valid observations that on two occasions the
local branch was absent afterwards, and #143's record of the fast-forward SHAs is a positive
observation of gh performing the work — so this does NOT license the reverse claim that gh never
cleans up. What they no longer support is the INFERENCE the block below draws from them: that
invocation from the merged branch is what CAUSES the deletion. That arm now has a counterexample,
so the on-branch/off-branch split no longer predicts the outcome and **no cause is currently
known**. Three observations on one arm with a mixed result licenses "sometimes" and nothing
stronger.

**A REPLACEMENT ASSERTION IS NOT PROPOSED HERE, DELIBERATELY.** Whether one is possible: yes in
principle, and not by adding a fifth read of the same kind. What it would have to measure is **gh's
own actions rather than their residue** — at minimum whether HEAD moved, whether local `main`
advanced, and whether `origin/main` advanced, each read immediately before and immediately after the
merge command within one execution. The reason a fifth post-hoc read cannot repair the set is the
defect this block already records for assertion 3, one level up: a state read AFTER the fact cannot
distinguish the client having acted from the server setting having acted. **Naming what it would
have to measure is as far as this goes.** Designing or adopting one is separate work, is not filed
as an item, and no identifier is created for it here.

**CLAUDE.md §8 CARRIES THE SAME CLAIM, AND NO PR CAN REACH IT.** §8 states that assertion 4's
counterfactual "has two observations, both green". That is a DERIVED FACT living in §8, which §8's
own first rule forbids, on a file gitignored in whole (`/CLAUDE.md`) — so no sweep reaches it and
nothing invalidates it once stale, which is the precise failure mode that rule predicts. **§5's own
merge-read-back bullet is in that same gitignored file**, so this entry cannot rewrite §5 either;
what it reaches is this block, which §5 points at by heading. Replacement text for both bullets was
handed to the owner separately, and **neither is edited until he has read it**.

**THIS ANNOTATION COVERS ONE FURTHER PASSAGE**, named here rather than corrected separately: the
"THE ASSERTION-4 COUNTERFACTUAL HAS NOW BEEN RUN ONCE, AT #160" entry under
"Priority 1 - F-004 remaining stages", which carries a one-line pointer back.

**COUNT UPDATE 2026-08-15 (merge of #173, squash `6dddaeab`): the arm invoked FROM the merged branch
is now FOUR observations, two green and two red. THE COUNT MOVES HERE AND NOWHERE ELSE.**

**Read the count from this table and from nothing else. Every prose count for this arm elsewhere in
this file is a DATED RECORD of what was known when it was written, and is not current state** — the
same rule this file already applies to the 2026-08-02 "one detector" wording, where only the count
moves and it moves in one place. Nothing dated is rewritten to match this table.

| observation | arm | assertion 4 | environment recorded |
|---|---|---|---|
| #141 | already-checked-out base | RED | none |
| #143 | FROM the merged branch | green | gh 2.91.0, git 2.53.0, Windows |
| #153 | already-checked-out base | RED | none |
| #154 | already-checked-out base | RED | none |
| #160 | FROM the merged branch | green | none |
| #171 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #173 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #174 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #172 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #221 | from a THIRD branch, a descendant of the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #223 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #222 | from a THIRD branch, neither the merged branch nor the base | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #224 | from a THIRD branch, neither the merged branch nor the base | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #225 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #226 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #227 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #228 | not observed (residue; in no arm) | **RED** (ref read 2026-09-23, not at merge) | none |
| #229 | not observed (residue; in no arm) | **RED** (ref read 2026-09-23, not at merge) | none |
| #230 | from a THIRD branch, neither the merged branch nor the base | **RED** | none |
| #231 | not observed (residue; in no arm) | **RED** (ref read 2026-09-23, not at merge) | none |
| #232 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #233 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #234 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #235 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #236 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #237 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #238 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #239 | FROM the merged branch (reflog) | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #241 | FROM the merged branch (reflog) | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #242 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #243 | FROM the merged branch (reflog) | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #244 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #245 | from a THIRD branch, neither the merged branch nor the base | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #246 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #247 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #248 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #249 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #250 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #251 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #252 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #253 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #254 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #255 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #256 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #257 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #258 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #259 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #260 | from a THIRD branch, a descendant of the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #261 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #262 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #263 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #264 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #265 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #266 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #267 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #268 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #269 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #270 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #271 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #272 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #273 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #274 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |
| #275 | FROM the merged branch | **RED** | gh 2.91.0, git 2.53.0.windows.2, Windows |

**ROWS #239 TO #244 WERE MISSING FROM THIS TABLE UNTIL 2026-09-25**, although the dated totals
under "#242 (2026-09-24)" (30 rows) and "#244 (2026-09-24)" (32 rows) counted them: they had been
filed only in the per-PR table under "#232 TO #238 ARE SEVEN OBSERVATIONS". A reader following the
rule above counted 27. The rows are added here from that table's records, unchanged in substance;
with them, both dated totals are true as of their dates, and neither is rewritten.

**Totals: the arm invoked FROM the merged branch is 4 observations, 2 green and 2 red; the
already-checked-out arm is 3 observations, 3 red.** One provenance note, so the table is not read as
firmer than it is: **#141's arm is not separately recorded anywhere.** It sits in the
already-checked-out arm on the #143 block's own framing, which cites #141 as the case a merge NOT
driven from the branch produces. Every other row's arm is recorded at the observation itself.

**#221 ADDS A THIRD ARM, AND THE TOTALS ABOVE ARE THEREFORE UNCHANGED (2026-09-12).** The row is
filed under neither existing arm because it belongs to neither. `gh pr merge 221 --squash` was
invoked while HEAD sat on `measure/gen-segment-census-2026-09-12`, a branch stacked ON the merged
branch rather than the merged branch itself, and not on the base either. The reflog records the
checkout of that branch before the merge and the move to main only after it, so the arm is
established at the observation and not inferred. Assertion 4 was **RED**: `git branch --list`
still returned `measure/path-population-2026-09-12` while `gh` exited 0 and printed nothing.
Assertion 2, the only strong one, held: main's tree equalled the head tree captured before the
merge, `674d0ca0`. The two-arm totals in the paragraph above are left exactly as they were,
because adding an observation in a third arm cannot change either of them, and this entry is
dated rather than folded into the split it does not belong to.

A FOURTH GATE LEG was used at #221 and is recorded here because it bears on the read-back rather
than on the handoff: the merge gate as stated carries no leg for "main has not moved", yet the
strong assertion depends on it entirely. main was read from the remote as equal to the branch
point before merging, so the squash tree had to equal the captured tree. Without that leg, a
moved main forces a STOP for something that is not a defect in the pull request.

**#223 MOVES THE "FROM THE MERGED BRANCH" TOTALS, AND #221's ROW STILL DOES NOT (2026-09-12).**
`gh pr merge 223 --squash` was invoked while HEAD sat on `docs/handoff-221-merged-2026-09-12`,
which is #223's own head branch, so this observation is squarely in the FROM-the-merged-branch
arm. CORRECTED 2026-09-12, in the same beat as the #222 row below and before either reached
main: this entry first rewrote the dated 2026-08-15 COUNT UPDATE above to carry the new
observation, which this file's own rule forbids - counts move in the table and nowhere else,
and a dated prose count is a record of what was known when it was written. That rewrite is
reverted and the 2026-08-15 sentence stands byte for byte as it was. Its arithmetic was wrong
in any case: the table's FROM-the-merged-branch rows are #143 and #160 green and #171, #173,
#174 and #172 red, so with #223 the arm reads 7 observations, 2 green and 5 red, not the 5 and
2-and-3 first written here. Read that from the table. Assertion 4 was **RED** — `git branch
--show-current` still returned the merged branch while `gh` exited 0 and printed nothing.
Assertion 2, the only strong one, held: main's tree equalled `a7008fd8`, the head tree captured
before the merge, and main moved to `17fd02df`.

Nothing about the #221 row changes, and the sentence in its own entry that the totals were left
untouched remains correct as written. The two claims do not conflict: #221 sits in a third arm,
where an observation cannot move either two-arm total by construction, while #223 sits inside
one of the two arms and therefore must move it. The distinction is the reason the third arm was
filed separately rather than folded into the nearest bucket.

What the two observations together do NOT establish: any cause. The FROM-the-merged-branch arm
now holds both greens and reds under the same recorded tool versions, so the arm does not
predict the outcome any more than the tool version does. This entry adds an observation to the
ledger and no explanation to it.

**#222 IS A SECOND OBSERVATION IN THE THIRD ARM, AND IT SUPPORTS NOTHING NEW (2026-09-12).**
`gh pr merge 222 --squash` was invoked while HEAD sat on `docs/assertion4-223-record-2026-09-12`,
which is neither the merged branch nor the base. That was READ with `git branch --show-current`
at merge time rather than inferred, and the read is what places the observation in the third arm
instead of either of the two. Assertion 4 was **RED**: `measure/gen-segment-census-2026-09-12`
survived locally while `gh` exited 0 and printed nothing. Assertion 2, the only strong one, held:
main's tree equalled `8a13bf1d`, the head tree captured before the merge, and the three measured
census blobs read unchanged on main after the squash.

As of this entry the third arm holds two observations, both RED. That figure is stated here as a
dated record and the table remains the only place to read a count from; **the two-arm totals
sentence is NOT touched**, because it is a dated 2026-08-15 record and this file forbids
rewriting a dated count to match the table.

WHAT TWO OF TWO SUPPORTS, WHICH IS NOTHING THE FIRST DID NOT. Against this table's own base
rate, RED is 10 of 12 observations, so an all-RED arm of two is unremarkable: it does not
separate "this arm produces RED" from "RED is simply the common outcome". Both third-arm
observations carry identical recorded tool versions, and the FROM-the-merged-branch arm holds
greens AND reds under those same versions, so nothing in the recorded environment distinguishes
the arms either. And this measurement publishes no count under ten, which a two-observation arm
is not. The arm predicts the outcome no better than the tool version does - the same sentence
this ledger already carries about the other arm, and it is repeated rather than softened.

**#224 IS A THIRD OBSERVATION IN THE THIRD ARM (2026-09-13).** `gh pr merge 224 --squash` was
invoked while HEAD sat on `docs/assertion4-223-record-2026-09-12`, neither the merged branch nor
the base, read with `git branch --show-current` at merge time rather than inferred. Assertion 4
was **RED**: the local ref survived while `gh` exited 0 and printed nothing. Assertion 2 held:
main's tree equalled `868774ac`, the head tree captured before the merge, and the dated
2026-08-15 COUNT UPDATE sentence hashed byte-identical on main after the squash to its value
before the branch existed, which was the whole point of that merge.

As of this entry the third arm holds three observations, all RED. Stated as a dated record; the
table remains the only place to read a count from, and no dated figure is rewritten.

This adds nothing the previous two did not. Against the table's own base rate RED is now 11 of
13 observations, so an all-RED arm of three still does not separate "this arm produces RED" from
"RED is simply the common outcome", and all three carry identical recorded tool versions while
the other arm holds greens and reds under those same versions. Three is not ten, and this
measurement publishes no count under ten.

**#225 AND #226 ARE TWO OBSERVATIONS IN THE FROM-THE-MERGED-BRANCH ARM, FILED TOGETHER
(2026-09-13).** Both were owed and unwritten when this entry was ordered: #225's own handoff named
its row and deliberately did not file it, and the merge of #226 produced the second. They are filed
in one commit, in observation order, #225 before #226.

**#225.** `gh pr merge 225 --squash` ran while HEAD sat on `measure/w2prime-2026-09-13`, which IS
the merged branch. Assertion 4 was **RED**: the local ref survived while `gh` exited 0 and printed
nothing. Assertion 2, the only strong one, held - main's tree equalled `dc378d37`, the head tree
captured before the merge, and main moved to `400c25de`. That tree was re-read from the remote while
preparing #226 rather than carried over from the earlier record.

**#226.** `gh pr merge 226 --squash` ran while HEAD sat on `docs/handoff-225-merged-2026-09-13`,
which IS the merged branch. **The arm was READ, not inferred** - `git rev-parse --abbrev-ref HEAD`
returned that branch both before and after the merge command. Assertion 4 was **RED**: the local ref
survived at `354aa690` while `gh` exited 0 and printed nothing. Assertion 2 held - main's tree
equalled `1b0f12cc`, the head tree captured before the merge, and main moved to `9c9f9306`.

**THE ARM WAS NOT CHOSEN, AND THAT RESTRAINT IS PART OF THE OBSERVATION.** HEAD was already sitting
on the merged branch when the merge was ordered. Moving it to main first would have placed the
observation in the other arm by the observer's own hand, inside the split this ledger exists to
collect, so it was deliberately left where the prior step had put it. The arm at #226 is therefore
INHERITED rather than selected, which is the only reason it counts as an observation at all. **A
session that switches HEAD before merging is choosing the row it is about to write**, and a row
chosen that way measures the session, not `gh`.

**THE SIGNATURE READ AT #226** is the one named under "FOUR OF FOUR ON ONE SIGNATURE" below: HEAD
not switched, ref not deleted, local `main` not advanced, `origin/main` not advanced, `gh` exiting 0
and printing nothing. Exactly what was read when, so this is not stated firmer than it is - HEAD and
the ref were read BEFORE and AFTER the merge command; local `main` and `origin/main` were read AFTER
only, returning `0eb86f5` and `400c25de` while the true remote main was already `9c9f9306`, and
`origin/main` would have had to advance had `gh` fetched, so the after-only read still carries it.
**This is not the within-one-execution instrument named as item (1) under "WHAT WOULD IDENTIFY A
CAUSE, AND WHETHER ANYTHING FREE CAN DO IT" below**, which requires all four read immediately before
AND immediately after the merge command inside one execution. It is the same residue, read once
more, and it characterises the RED arm only - exactly the limit that entry places on item (1).

**TOTALS AS A NEW DATED RECORD (2026-09-13).** With these two rows the arm invoked FROM the merged
branch reads **9 observations, 2 green and 7 red**. The already-checked-out arm is unchanged at 3,
all red; the third arm is unchanged at 3, all red. The register carries 15 rows of which 13 are RED.
**The dated 2026-08-15 COUNT UPDATE and its Totals sentence are NOT touched**, per this file's own
rule that counts move in the table and a dated prose count is a record of what was known when it was
written. This paragraph is a new dated record, not an amendment to that one.

**WHAT NINE SUPPORTS, WHICH IS NOTHING THE SEVEN DID NOT.** Stated plainly rather than softened.
First, **RED is 13 of 15 observations in this register**, so two further reds on any arm are what the
base rate already predicts; they do not separate "this arm produces RED" from "RED is simply the
common outcome". Second, **this arm is MIXED, not all-RED** - it holds #143 and #160 green under
recorded tool versions other rows share - so adding reds to it cannot make it predictive; it moves a
ratio inside an arm that already contains both results, which is a weaker thing than extending a
uniform one. Third, **nine is not ten, and this measurement publishes no count under ten.** One
short is still short, and the arm is not published at nine. The arm predicts the outcome no better
than the tool version does, which is the sentence this ledger already carries about both other arms,
repeated rather than weakened. **No cause is named here either.**

**#227 IS THE EIGHTH ROW, AND IT WAS OWED BY THE MERGE THAT FILED THE SIXTH AND SEVENTH
(2026-09-14).** `gh pr merge 227 --squash` ran while HEAD sat on
`docs/assertion4-rows-225-226-2026-09-13`, which IS the merged branch. **The arm was READ, not
inferred** - `git rev-parse --abbrev-ref HEAD` returned that branch before the merge and still
returned it after. Assertion 4 was **RED**: the local ref survived at `b19e9aa` while `gh` exited
0 and printed nothing. Assertion 2 held - main's tree equalled `a840443b`, the head tree captured
before the merge, and main moved to `b6ff3748`. The signature was the familiar one: HEAD not
switched, ref not deleted, local `main` not advanced (`0eb86f5`), `origin/main` not advanced
(`9c9f930`) while the true remote main was already `b6ff3748`.

**THIS ROW IS THE FLOOR, NOT A LAPSE.** The merge that filed #225 and #226 necessarily owed one,
because a register maintained by merges cannot contain its own. The steady state is one owed row;
two was a backlog. It is filed here rather than in a PR of its own, because at the floor a
filing PR is a lateral move - it converts "row #227 owed" into "row #228 owed" at the cost of a
push, a CI cycle and a production deploy - so a lone row waits for content it can ride with.
**This PR is that content, and the merge of this PR will owe #228.**

**TOTALS AS A NEW DATED RECORD (2026-09-14).** With this row the arm invoked FROM the merged
branch reads **10 observations, 2 green and 8 red**. The already-checked-out arm is unchanged at
3, all red; the third arm is unchanged at 3, all red. The register carries 16 rows of which 14
are RED. **The dated 2026-08-15 COUNT UPDATE and its Totals sentence are NOT touched**, per this
file's rule that counts move in the table and a dated prose count is a record of what was known
when it was written.

**WHAT TEN SUPPORTS.** Ten is the first count at or above the threshold this measurement
publishes at, so for the first time the arm is not disqualified by size alone. It still supports
no causal claim: the arm is **MIXED**, holding #143 and #160 green under tool versions other rows
share, so it does not predict the outcome any better than the tool version does; and RED is 14 of
16 across the register, so a red on any arm is what the base rate expects. **Reaching ten removes
an objection; it does not supply a finding.** No cause is named here either.

**VERSION CONSTANCY, AND WHAT IT EXCLUDES.** Across #143, #171 and #173 the recorded environment is
the same — gh 2.91.0, git 2.53.0, Windows — and those three span one green and two reds, so **the
tool version does not account for the split**. **#160 is excluded from that comparison because its
environment was never recorded**: its own entry states that gh version, repo settings and network
state were not controlled. This removes one candidate and narrows what is left to look at. **It
names no cause, and no cause is named here.**

**PASSAGES CARRYING A COUNT FOR THIS ARM, NAMED RATHER THAN CORRECTED.** Each is dated prose, each is
left exactly as written, and each is superseded as to COUNT ONLY by the table above: the 2026-08-15
annotation's "Three observations on one arm with a mixed result"; and, under "Priority 1 - F-004
remaining stages", the #160 entry's headline "HAS NOW BEEN RUN ONCE" together with its "n=1 on each
arm, nothing else held constant" — the second of which also names gh version as uncontrolled, which
is the very thing the table above now holds constant across three observations. **No identifier is
created, nothing is filed as work, and nothing is proposed.**

**#228 THROUGH #238: ELEVEN ROWS, FILED TOGETHER (2026-09-23).** #228 was owed by the merge that
filed #227. #229, #230 and #231 were merged by sessions that filed no row. #232 to #238 were merged
on 2026-09-22 and 2026-09-23. They are appended to the register above in merge order, which is also
number order.

**THREE OF THE ELEVEN ARE RESIDUE, NOT OBSERVATIONS, AND COUNT IN NO ARM.** For #228, #229 and #231
no session read HEAD when the merge ran, so the arm is unknown and the table says "not observed".
What was read, on 2026-09-23, is that each local ref still exists at its PR head:
`measure/path-population-walk-2026-09-14` at `f89b704`, `chore/gitignore-anchor-agents-md` at
`a39807c`, and `measure/field-trial-arm-a-2026-09-19` at `2d2e68c`. A ref still present days later
shows that `gh` did not delete it; it says nothing about which arm the merge ran from. They are filed
so the register has no gap, and they are excluded from every total below.

**#230 IS A FOURTH OBSERVATION IN THE THIRD ARM, ON THE WORD OF THE SESSION THAT SAW IT.** The
2026-09-20 handoff (`.claude/HANDOFF-2026-09-20.md`, gitignored) records that `gh pr merge 230
--squash` ran while HEAD sat on `measure/field-trial-arm-a-2026-09-19`, neither the merged branch
nor the base, and that `chore/secrets-scan-placeholder-exception` survived at `d6519ab`. That ref was
still present on 2026-09-23. The tool versions were not recorded for this merge.

**#232 TO #238 ARE SEVEN OBSERVATIONS IN THE FROM-THE-MERGED-BRANCH ARM, AND THE ARM WAS READ EACH
TIME.** For #232 and #233 it was read from the reflog: no HEAD move between the branch's last commit
and the merge. For #234 to #238 the owner's merge command itself began with `git rev-parse
--abbrev-ref HEAD`, which printed the merged branch, and HEAD was read again after the merge and was
still on it. **Every one was RED**: the local ref survived while `gh` exited 0 and printed nothing.
The tool versions on the machine that ran these merges read gh 2.91.0 and git 2.53.0.windows.2.

| PR | squash | merged (UTC) | HEAD during the merge | assertion 2: head tree = `main` tree | assertion 3: head ref first read as 404 | local ref that survived |
|---|---|---|---|---|---|---|
| #228 | `25bf2f5` | 2026-09-14 00:56:31 | not observed | `4f6eb1d9`, computed 2026-09-23 | not read at merge | `measure/path-population-walk-2026-09-14` at `f89b704` |
| #229 | `a6b4eea` | 2026-09-19 16:31:06 | not observed | `84e08fdf`, computed 2026-09-23 | not read at merge | `chore/gitignore-anchor-agents-md` at `a39807c` |
| #230 | `c2a1773` | 2026-09-20 00:37:19 | `measure/field-trial-arm-a-2026-09-19` (handoff) | `9b7c1089`, captured before (handoff) | server setting (handoff) | `chore/secrets-scan-placeholder-exception` at `d6519ab` |
| #231 | `1633172` | 2026-09-20 21:23:42 | not observed | `2da74555`, computed 2026-09-23 | not read at merge | `measure/field-trial-arm-a-2026-09-19` at `2d2e68c` |
| #232 | `301baaf` | 2026-09-22 23:42:01 | `docs/narrow-public-claims` | `ad6b3756`, captured before | present 23:42:34, 404 at 23:42:44 | `docs/narrow-public-claims` at `56d3c6c` |
| #233 | `e4b213a` | 2026-09-23 00:50:22 | `fix/budget-fail-closed` | `08e9a361`, captured before | 00:50:39 | `fix/budget-fail-closed` at `1645a9c` |
| #234 | `ae39eb2` | 2026-09-23 01:37:12 | `fix/pr-action-filter` | `27707c9c`, captured before | 01:38:06 | `fix/pr-action-filter` at `a6abba0` |
| #235 | `7f14542` | 2026-09-23 02:55:49 | `fix/comment-installation-token` | `d64845b5`, captured before | 02:56:07 | `fix/comment-installation-token` at `94d94c4` |
| #236 | `1c7d08d` | 2026-09-23 05:08:02 | `fix/comment-authorship` | `36542af0`, captured before | 05:08:29 | `fix/comment-authorship` at `b1bcee5` |
| #237 | `c4f6697` | 2026-09-23 06:46:21 | `fix/loud-comment-failure` | `d9771023`, captured before | 06:46:39 | `fix/loud-comment-failure` at `488175c` |
| #238 | `6a9b796` | 2026-09-23 07:12:47 | `docs/public-copy-correction` | `b382fecc`, captured before | 07:13:00 | `docs/public-copy-correction` at `9726bbf` |
| #239 | `72630fb` | 2026-09-23 07:41:51 | `docs/tracker-record-2026-09-23` (reflog) | `817f7d70`, computed 2026-09-24 | not read at merge; absent 2026-09-24 | `docs/tracker-record-2026-09-23` at `0c1ef53` |
| #241 | `bd1a4ec` | 2026-09-24 00:26:16 | `feat/scan-runs-writer` (reflog) | `7caf14ce`, computed 2026-09-24 (owner reports it captured before) | not read at merge; absent 2026-09-24 | `feat/scan-runs-writer` at `f7e6ded` |
| #242 | `7201c67` | 2026-09-24 10:02:08 | `docs/tracker-record-2026-09-24` (read before and after) | `0dbe5525`, captured before | 404 on first read after 10:02:15 | `docs/tracker-record-2026-09-24` at `302a0fe` |
| #243 | `35aca9b` | 2026-09-24 12:10:20 | `fix/ledger-write-fail-closed` (reflog: on it from 11:31:11 to 20:48:32) | `d8b37e23`, computed 2026-09-25 from the PR head `d9ada12` | not read at merge; 404 on 2026-09-25 | `fix/ledger-write-fail-closed` at `d9ada12` |
| #244 | `e83cae7` | 2026-09-24 23:03:15 | `fix/org-settings-admin-only` (read before and after) | `0a77a8d7`, captured before | 404 on first read after the merge, before 23:04:59 | `fix/org-settings-admin-only` at `876eb61` |
| #245 | `b0e8d82` | 2026-09-25 00:34:05 | `feat/ack-then-scan`, a THIRD branch (reflog: last move 00:32:35) | `14b7d6d0`, captured before | 404 on first read after the merge | `chore/dashboard-remove-debug-logging` at `1e06c7b` |
| #246 | `e793c52` | 2026-09-25 02:14:57 | `docs/tracker-record-2026-09-25` (reflog: last move 01:05:07) | `1dbaff8b`, captured before | 404 on first read after the merge | `docs/tracker-record-2026-09-25` at `174eb0f` |
| #247 | `157032e` | 2026-09-25 03:04:10 | `fix/dashboard-token-expiry` (reflog: last move 02:36:27) | `463abcce`, captured before | 404 on first read after the merge | `fix/dashboard-token-expiry` at `5c4b4ef` |
| #248 | `d694fd1` | 2026-09-25 03:36:07 | `feat/ack-then-scan` (reflog: last move 03:23:00) | `a6643fe6`, captured before | 404 on first read after the merge | `feat/ack-then-scan` at `2748830` |
| #249 | `8d10d77` | 2026-09-25 05:23:31 | `docs/public-copy-and-248-row` (reflog: last move 05:03:49) | `1f4ca04e`, recomputed 2026-09-25 from the PR head `6bfbe51` | not read at merge by this entry; 404 at 22:00 | `docs/public-copy-and-248-row` at `6bfbe51` |
| #250 | `8162a05` | 2026-09-25 22:30:23 | `fix/cap-provision-on-scan` (reflog: last move 22:02:15) | `5647d1f8`, captured before | 404 on first read after the merge, 22:30:44 | `fix/cap-provision-on-scan` at `748f7f8` |
| #251 | `a96cb5e` | 2026-09-25 22:53:02 | `fix/scan-concurrency` (reflog: last move 22:41:05) | `03140c72`, captured before | 404 on first read after the merge, 22:53:10 | `fix/scan-concurrency` at `24053b4` |
| #252 | `05208a3` | 2026-09-26 01:18:32 | `chore/ckse-separation-design` (reflog: last move 2026-09-25 23:20:29) | `8e5f6b36`, captured before | 404 on first read after the merge, 01:18:41 | `chore/ckse-separation-design` at `9ce83eb` |
| #253 | `8b5f421` | 2026-09-26 22:53:44 | `fix/scan-deadline-slots` (reflog: last move 02:02:18) | `1682a7b0`, captured before | 404 on first read after the merge, 22:54:13 | `fix/scan-deadline-slots` at `dae7dad` |
| #254 | `a007897` | 2026-09-27 01:23:23 | `docs/253-tracker-row` (reflog: last move 00:39:14) | `ebcb1012`, captured before | 404 on first read after the merge, 01:23:44 | `docs/253-tracker-row` at `1edf8ab` |
| #255 | `0bec0b1` | 2026-09-27 02:40:24 | `fix/timed-out-row-spend` (reflog: last move 01:46:18) | `58da9ead`, captured before | 404 on first read after the merge, 02:40:47 | `fix/timed-out-row-spend` at `6349844` |
| #256 | `c3646bd` | 2026-09-27 03:42:53 | `fix/spend-unrecorded-at-deadline` (reflog: last move 03:20:17) | `dcdb2396`, captured before | 404 on first read after the merge, 03:43:04 | `fix/spend-unrecorded-at-deadline` at `36bbc0b` |
| #257 | `05c5792` | 2026-09-28 00:36:12 | `feat/detector-reach-heldout` (reflog: last move 2026-09-27 23:33:28) | `3422b8f1`, captured before | 404 on first read after the merge, 00:36:30 | `feat/detector-reach-heldout` at `1d7311b` |
| #258 | `0101587` | 2026-09-28 01:59:21 | `feat/forced-routing-runner` (reflog: last move 01:36:57) | `eed5e351`, captured before by the merging session; recomputed by the filing entry from the PR head `49a578e`, equal | 404 on first read after the merge, 01:59:32 (merging session); 404 again when filed | `feat/forced-routing-runner` at `49a578e` |
| #259 | `9843ec8` | 2026-09-29 00:05:25 | `feat/proxy-judge` (reflog: last move 2026-09-28 23:33:42) | `27bd80fd`, captured before | 404 on first read after the merge, 00:05:54 | `feat/proxy-judge` at `98592ac` |
| #260 | `ec7a97b` | 2026-09-29 23:45:06 | `measure/opus-arm-prereg-2026-09-29`, a THIRD branch stacked on the merged one (reflog: last move 23:08:48) | `bd4c24bf`, captured before | 404 on first read after the merge, 23:45:18 | `measure/proxy-judge-run-2026-09-29` at `7bde6f4` |
| #261 | `0e51df0` | 2026-09-30 00:58:02 | `measure/opus-arm-prereg-2026-09-29` (reflog: last move 00:11:59) | `90802a20`, captured before by the merging session; recomputed by the filing entry from the PR head `8e6689a`, equal | 404 on first read after the merge, 00:58:12 (merging session); 404 again when filed | `measure/opus-arm-prereg-2026-09-29` at `8e6689a` |
| #262 | `4cedf0c` | 2026-10-02 11:11:19 | `measure/opus-arm-a2-wire-check` (reflog: last move 11:00:07) | `4719240f`, captured before | 404 on first read after the merge, 11:11:30 | `measure/opus-arm-a2-wire-check` at `172f950` |
| #263 | `a81d621` | 2026-10-02 14:15:03 | `measure/opus-arm-run-2026-10-02` (reflog: last move 14:06:31) | `04043ecd`, captured before | 404 on first read after the merge, 14:15:38 | `measure/opus-arm-run-2026-10-02` at `a3bfe07` |
| #264 | `5302000` | 2026-10-02 23:11:05 | `chore/cloud-session-guards` (reflog: last move 23:01:58) | `747565fe`, captured before | 404 on first read after the merge, 23:11:26 | `chore/cloud-session-guards` at `e3c7179` |
| #265 | `a40a6a3` | 2026-10-03 00:32:21 | `measure/held-out-3-2026-10-03` (reflog: last move 2026-10-02 23:59:07) | `e01e33f0`, captured before | 404 on first read after the merge, 00:33:08 | `measure/held-out-3-2026-10-03` at `d6c5d4c` |
| #266 | `5bc1bd8` | 2026-10-04 03:20:11 | `measure/agentic-review-build-2026-10-03` (reflog: last move 2026-10-04 03:07:01) | `9ea56e94`, captured before | 404 on first read after the merge, 03:20:19 | `measure/agentic-review-build-2026-10-03` at `b0f4b29` |
| #267 | `aaa895e` | 2026-10-04 04:38:41 | `measure/agentic-a5-clean-bound-2026-10-04` (reflog: last move 2026-10-04 03:37:47) | `0ffa4363`, captured before | 404 on first read after the merge, 04:38:50 | `measure/agentic-a5-clean-bound-2026-10-04` at `c97bf9f` |
| #268 | `5ca8768` | 2026-10-04 05:53:57 | `fix/agentic-tool-names-2026-10-04` (reflog: last move 2026-10-04 05:37:52) | `6ac16757`, captured before | 404 on first read after the merge, 05:54:04 | `fix/agentic-tool-names-2026-10-04` at `2bf4282` |
| #269 | `8011c7d` | 2026-10-04 06:27:45 | `docs/claims-and-268-rows-2026-10-04` (reflog: last move 2026-10-04 06:12:27) | `86a1ccf3`, captured before by the merging session; recomputed by the filing entry from the PR head `de7aae0`, equal | 404 on first read after the merge, 06:27:52 (merging session); 404 again when filed | `docs/claims-and-268-rows-2026-10-04` at `de7aae0` |
| #270 | `ea2b379` | 2026-10-04 23:32:05 | `docs/route-map-prereg-2026-10-04` (reflog: last move 2026-10-04 22:27:31) | `30088c8f`, captured before | 404 on first read after the merge, 23:32:21 | `docs/route-map-prereg-2026-10-04` at `613f777` |
| #271 | `da451c9` | 2026-10-05 00:14:36 | `docs/arm-a-dev-set-2026-10-04` (reflog: last move 2026-10-04 23:46:11) | `5cd90c7e`, captured before | 404 on first read after the merge, 00:14:48 | `docs/arm-a-dev-set-2026-10-04` at `a511267` |
| #272 | `0f63029` | 2026-10-05 00:54:37 | `feat/route-map-m1-2026-10-05` (reflog: last move 2026-10-05 00:38:38) | `f6612773`, captured before | 404 on first read after the merge, 00:54:47 | `feat/route-map-m1-2026-10-05` at `27dc154` |
| #273 | `4e1182e` | 2026-10-05 01:33:55 | `docs/route-map-objections-2026-10-05` (reflog: last move 2026-10-05 01:20:06) | `6a05a9e0`, captured before | 404 on first read after the merge, 01:34:03 | `docs/route-map-objections-2026-10-05` at `a60354e` |
| #274 | `ec40a71` | 2026-10-05 02:44:58 | `docs/judgment-eval-2026-10-05` (reflog: last move 2026-10-05 02:03:54) | `c0a9c505`, captured before by the merging session; recomputed by the filing entry from the PR head `07523fe`, equal | 404 on first read after the merge, 02:45:07 (merging session); absent on `git ls-remote` when filed, 2026-11-02 | `docs/judgment-eval-2026-10-05` at `07523fe` |
| #275 | `31237e4` | 2026-11-02 15:40:23 | `chore/ignore-evaluations-and-274-rows` (reflog: last move 2026-11-02 15:24:33) | `ebdbe4f2`, NOT captured before by any record the filing entry could read; recomputed when filed from the PR head `fa713da` and from `31237e4`, equal | absent on `git ls-remote` when filed, 2026-11-29; no post-merge read recorded | `chore/ignore-evaluations-and-274-rows` at `fa713da` |

**ASSERTION 2 IS TAUTOLOGICAL UNDER THE CURRENT PROTECTION CONFIGURATION ON EVERY ROW**, for the
reason recorded under "THE STRONG ASSERTION IS TAUTOLOGICAL" below: `strict: true` forces the branch
up to date with `main`, so the squash reproduces the head tree. Where the tree was captured before
the merge (#230, #232 to #238) it still shows that nothing was added between the capture and the
squash. For #228, #229 and #231 it was computed afterwards from the PR head, and carries not even
that.

**ASSERTION 3's TIMES ARE THE FIRST READ, NOT THE DELETION.** Only #232 has a read on each side: the
ref was present at 23:42:34 and gone at 23:42:44, so the server took between 33 and 43 seconds to
delete it. A read-back that checks sooner records a false failure.

**TOTALS AS A NEW DATED RECORD (2026-09-23).** The arm invoked FROM the merged branch reads **17
observations, 2 green and 15 red**. The third arm reads **4, all red**. The already-checked-out arm
is unchanged at 3, all red. Three rows (#228, #229, #231) are residue in no arm. The register carries
27 rows, of which 25 are RED; the other two are the greens #143 and #160. **No dated count is
rewritten.**

**WHAT SEVENTEEN SUPPORTS: NOTHING NEW ABOUT CAUSE.** All seven 2026-09-23 observations carry the
same signature, HEAD not switched and the local ref not deleted with `gh` silent, so the RED is one
repeated behaviour rather than scatter. The arm stays mixed because of #143 and #160. **No cause is
named.** The working rule is unchanged: expect assertion 4 red, check it, and delete no local ref
before its row is filed. **The merge of this entry will owe #239**, per the floor recorded at #227.

**#239 AND #241: TWO ROWS, FILED TOGETHER (2026-09-24).** #239 was the owed floor row; #241 merged
after it, so two were owed, not one. #240 is an issue, not a pull request. For both, the arm was read from the
reflog: HEAD sat on the merged branch from its last commit until after the merge (for #239 from
07:34:12 to 21:25:13 on 2026-09-23, for #241 from 21:39:52 on 2026-09-23 through 00:26:16 on
2026-09-24). **Both RED**: each local ref still exists at its PR head, and local `main` still reads
`0eb86f5`. Both head trees equal their squash trees, computed 2026-09-24. Assertion 3 was not read
at either merge; `git ls-remote` found neither head ref on 2026-09-24. Tool versions on this
machine: gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-09-24):** the arm
invoked FROM the merged branch reads 19 observations, 2 green and 17 red; the register carries 29
rows, 27 RED. No cause is named. **The merge of this entry will owe the next row.**

**#242 (2026-09-24).** The owner ran `gh pr merge 242 --squash --match-head-commit
302a0feecbee84e27f27598360d441282d9a6643` with HEAD on the merged branch, read before and after. **RED**: `gh` exited 0 and printed
nothing; HEAD was not switched, the local ref survived at `302a0fe`, local `main` stayed `0eb86f5` and
`origin/main` stayed `bd1a4ec` until the next fetch. Assertion 2 held against a tree captured before
the merge: `0dbe5525` on both. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record
(2026-09-24):** the arm invoked FROM the merged branch reads 20 observations, 2 green and 18 red; the
register carries 30 rows, 28 RED. No cause is named. **The merge of this entry will owe the next row.**

**#243 (2026-09-24; recorded 2026-09-25).** The owner ran the merge in the session that wrote
`d9ada12`; that session recorded nothing, and this row is read afterwards. The reflog places HEAD on
the merged branch from 11:31:11 to 20:48:32, across the 12:10:20 merge. **RED**: the local ref
survived at `d9ada12`. Assertion 2 is computed after the fact: the PR head `d9ada12` and the squash
`35aca9b` both carry tree `d8b37e23`, so `d9ada12`'s tracker edits (the #242 row above, the $0 cap
entry, item 2a) are on `main` although `git branch --no-merged` still lists the branch; a session
on 2026-09-24 read that branch as "not on main" from the commit list alone, which the tree refutes.
The head ref was not read at the merge; it answered 404 on 2026-09-25. gh 2.91.0,
git 2.53.0.windows.2.

**#244 (2026-09-24).** The owner ran `gh pr merge 244 --squash --match-head-commit
876eb61f657d04f7f81fc9977eb8b7e571509bea` with HEAD on the merged branch, read before and after.
**RED**: `gh` exited 0 and printed nothing; the local ref survived at `876eb61`. Assertion 2 held
against a tree captured before the merge: `0a77a8d7` on both. The head ref answered 404 on the first
read after the merge, before 23:04:59. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated
record (2026-09-25):** the arm invoked FROM the merged branch reads 22 observations, 2 green and 20
red; the register carries 32 rows, 30 RED. No cause is named. **The merge of this entry will owe the
next row.**

**#245 (2026-09-25).** The owner ran `gh pr merge 245 --squash --match-head-commit
1e06c7be5f788bde14553fe158e14c731ca6882a` with HEAD on `feat/ack-then-scan`, neither the merged branch
nor the base; the reflog's last HEAD move before the merge is 00:32:35, and HEAD was still there
after it. **RED**: `gh` exited 0 and printed nothing; the local ref survived at `1e06c7b`. Assertion 2
held against a tree captured before the merge: `14b7d6d0` on both. The head ref answered 404 on the
first read after the merge. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record
(2026-09-25):** the arm invoked FROM the merged branch is unchanged at 22 observations, 2 green and 20
red; the THIRD-branch arm reads 5 observations (#221, #222, #224, #230, #245), all RED; the register
carries 33 rows, 31 RED. No cause is named. **The merge of this entry will owe the next row.**

**#246 (2026-09-25).** The owner ran `gh pr merge 246 --squash --match-head-commit
174eb0f80413ce4ea0d3e29b3bd2cea2a686c778` with HEAD on the merged branch; the reflog's last HEAD move
before the merge is 01:05:07, and HEAD was still there after it. **RED**: `gh` exited 0 and printed
nothing; the local ref survived at `174eb0f`. Assertion 2 held against a tree captured before the
merge: `1dbaff8b` on both. The PR head was a merge of `main` into the branch (the rebase's
force-push is denied on this machine by standing rule); the squash `e793c52` has the single parent
`b0e8d82`, so no merge commit reached `main`. The head ref answered 404 on the first read after the
merge. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-09-25):** the arm
invoked FROM the merged branch reads 23 observations, 2 green and 21 red; the THIRD-branch arm is
unchanged at 5, all RED; the register carries 34 rows, 32 RED. No cause is named. **The merge of
this entry will owe the next row.**

**#247 (2026-09-25).** The owner ran `gh pr merge 247 --squash --match-head-commit
5c4b4ef81f17d242bb773fef70eed5ec07d68287` with HEAD on the merged branch; the reflog's last HEAD move
before the merge is 02:36:27, and HEAD was still there after it. **RED**: `gh` exited 0 and printed
nothing; the local ref survived at `5c4b4ef`. Assertion 2 held against a tree captured before the
merge: `463abcce` on both. The squash `157032e` has the single parent `e793c52`, so neither of the
branch's merge commits reached `main`. The head ref answered 404 on the first read after the merge.
gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-09-25):** the arm invoked FROM
the merged branch reads 24 observations, 2 green and 22 red; the THIRD-branch arm is unchanged at 5,
all RED; the register carries 35 rows, 33 RED. No cause is named. **The merge of this entry will owe
the next row.**

**#248 (2026-09-25).** The owner ran `gh pr merge 248 --squash --match-head-commit
27488301892ce613341390db15641863d0f0f587` with HEAD on the merged branch; the reflog's last HEAD move
before the merge is 03:23:00, and HEAD was still there after it. **RED**: `gh` exited 0 and printed
nothing; the local ref survived at `2748830`. Assertion 2 held against a tree captured before the
merge: `a6643fe6` on both. The squash `d694fd1` has the single parent `157032e`. The head ref answered
404 on the first read after the merge. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated
record (2026-09-25):** the arm invoked FROM the merged branch reads 25 observations, 2 green and 23
red; the THIRD-branch arm is unchanged at 5, all RED; the register carries 36 rows, 34 RED. No cause
is named. **The merge of this entry will owe the next row.**

**#249 (2026-09-25).** The owner ran `gh pr merge 249 --squash` against the head `6bfbe51` with HEAD
on the merged branch; the reflog's last HEAD move before the merge is 05:03:49, and HEAD was still
there until 22:00:06 that day. **RED**: the local ref survived at `6bfbe51`. Assertion 2 holds: the
squash `8d10d77` carries the tree `1f4ca04e`, the same as the PR head `6bfbe51`; this entry recomputed
it, and the owner reports the read-back clean. The squash has the single parent `d694fd1`, merged at
05:23:31Z. The head ref answered 404 at 22:00, read by this entry, not at the merge. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-09-25):** the arm invoked FROM the merged
branch reads 26 observations, 2 green and 24 red; the THIRD-branch arm is unchanged at 5, all RED;
the register carries 37 rows, 35 RED. No cause is named. **The merge of this entry will owe the next
row.**

**#250 (2026-09-25).** The owner ran `gh pr merge 250 --squash --match-head-commit
748f7f8e68478e489bfdc96f0c91eb5318a57885` with HEAD on the merged branch; the reflog's last HEAD move
before the merge is 22:02:15, and HEAD was still there after it. **RED**: `gh` exited 0 and printed
nothing; the local ref survived at `748f7f8`. Assertion 2 held against a tree captured before the
merge: `5647d1f8` on both. The squash `8162a05` has the single parent `8d10d77`, merged at 22:30:23Z.
The head ref answered 404 on the first read after the merge, at 22:30:44. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-09-25):** the arm invoked FROM the merged
branch reads 27 observations, 2 green and 25 red; the THIRD-branch arm is unchanged at 5, all RED;
the register carries 38 rows, 36 RED. No cause is named. **The merge of this entry will owe the next
row.**

**#251 (2026-09-25).** The owner ran `gh pr merge 251 --squash --match-head-commit
24053b4211bf1b4dfc16bc285087db77082c1b31` with HEAD on the merged branch; the reflog's last HEAD move
before the merge is 22:41:05, and HEAD was still there after it. **RED**: `gh` exited 0 and printed
nothing; the local ref survived at `24053b4`. Assertion 2 held against a tree captured before the
merge: `03140c72` on both. The squash `a96cb5e` has the single parent `8162a05`, merged at 22:53:02Z.
The head ref answered 404 on the first read after the merge, at 22:53:10. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-09-25):** the arm invoked FROM the merged
branch reads 28 observations, 2 green and 26 red; the THIRD-branch arm is unchanged at 5, all RED;
the register carries 39 rows, 37 RED. No cause is named. **The merge of this entry will owe the next
row.**

**#252 (2026-09-26).** The owner ran `gh pr merge 252 --squash --match-head-commit
9ce83eb23a31b932b1d4425de7b01191e572baff` with HEAD on the merged branch; the reflog's last HEAD move
before the merge is 2026-09-25 23:20:29, and HEAD was still there after it. **RED**: `gh` exited 0
and printed nothing; the local ref survived at `9ce83eb`. Assertion 2 held against a tree captured
before the merge: `8e5f6b36` on both. The squash `05208a3` has the single parent `a96cb5e`, merged
at 01:18:32Z. The head ref answered 404 on the first read after the merge, at 01:18:41. gh 2.91.0,
git 2.53.0.windows.2. **Totals as a new dated record (2026-09-26):** the arm invoked FROM the merged
branch reads 29 observations, 2 green and 27 red; the THIRD-branch arm is unchanged at 5, all RED;
the register carries 40 rows, 38 RED. No cause is named. **The merge of this entry will owe the next
row.**

**#253 (2026-09-26).** The owner ran `gh pr merge 253 --squash --match-head-commit
dae7dad96cce403dbbf8f6ed783243440e20036c` with HEAD on the merged branch; the reflog's last HEAD move
before the merge is 02:02:18, and HEAD was still there after it. **RED**: `gh` exited 0 and printed
nothing; the local ref survived at `dae7dad`. Assertion 2 held against a tree captured before the
merge: `1682a7b0` on both. The squash `8b5f421` has the single parent `05208a3`, merged at 22:53:44Z.
The head ref answered 404 on the first read after the merge, at 22:54:13. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-09-26), counted from the register table:** the
arm invoked FROM the merged branch reads 30 observations, 2 green and 28 red; the THIRD-branch arm is
unchanged at 5, all RED; the register carries 41 rows, 39 RED. No cause is named. **The merge of this
entry will owe the next row.**

**#254 (2026-09-27).** The owner ran `gh pr merge 254 --squash --match-head-commit
1edf8abbb204a1ab85bc3ffb01dfc9dea3a589e0` with HEAD on the merged branch; the reflog's last HEAD move
before the merge is 00:39:14, and HEAD was still there after it. **RED**: `gh` exited 0 and printed
nothing; the local ref survived at `1edf8ab`. Assertion 2 held against a tree captured before the
merge: `ebcb1012` on both. The squash `a007897` has the single parent `8b5f421`, merged at 01:23:23Z.
The head ref answered 404 on the first read after the merge, at 01:23:44. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-09-27), counted from the register table:** the
arm invoked FROM the merged branch reads 31 observations, 2 green and 29 red; the THIRD-branch arm is
unchanged at 5, all RED; the register carries 42 rows, 40 RED. No cause is named. **The merge of this
entry will owe the next row.**

**#255 (2026-09-27).** The owner ran `gh pr merge 255 --squash --match-head-commit
634984432026ef7a9f0c4b49c2369e4ebf2164f1` with HEAD on the merged branch; the reflog's last HEAD move
before the merge is 01:46:18, and HEAD was still there after it. **RED**: `gh` exited 0 and printed
nothing; the local ref survived at `6349844`. Assertion 2 held against a tree captured before the
merge: `58da9ead` on both. The squash `0bec0b1` has the single parent `a007897`, merged at 02:40:24Z.
The head ref answered 404 on the first read after the merge, at 02:40:47. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-09-27), counted from the register table:** the
arm invoked FROM the merged branch reads 32 observations, 2 green and 30 red; the THIRD-branch arm is
unchanged at 5, all RED; the register carries 43 rows, 41 RED. No cause is named. **The merge of this
entry will owe the next row.**

**#256 (2026-09-27).** The owner ran `gh pr merge 256 --squash` with HEAD on the merged branch;
the reflog's last HEAD move before the merge is 03:20:17, and HEAD was still there after it.
**RED**: `gh` exited 0 and printed nothing; the local ref survived at `36bbc0b`. Assertion 2 held
against a tree captured before the merge: `dcdb2396` on both. The squash `c3646bd` has the single
parent `0bec0b1`, merged at 03:42:53Z (`mergedAt` read back from the API by the entry that files
this row, 2026-09-27). The head ref answered 404 on the first read after the merge, at 03:43:04.
gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-09-27), counted from the
register table:** the arm invoked FROM the merged branch reads 33 observations, 2 green and 31
red; the THIRD-branch arm is unchanged at 5, all RED; the register carries 44 rows, 42 RED. No
cause is named. **The merge of this entry will owe the next row.**

**#257 (2026-09-28).** The owner ran `gh pr merge 257 --squash --match-head-commit
1d7311b45403767617cd7368ddd7a6ed60a6d33e` from the prompt with HEAD on the merged branch; the
reflog's last HEAD move before the merge is 2026-09-27 23:33:28, and HEAD was still there after
it. **RED**: `gh` exited 0 and printed nothing; the local ref survived at `1d7311b`. Assertion 2
held against a tree captured before the merge: `3422b8f1` on both. The squash `05c5792` has the
single parent `c3646bd`, merged at 00:36:12Z. The head ref answered 404 on the first read after
the merge, at 00:36:30. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record
(2026-09-28), counted from the register table:** the arm invoked FROM the merged branch reads 34
observations, 2 green and 32 red; the THIRD-branch arm is unchanged at 5, all RED; the register
carries 45 rows, 43 RED. No cause is named. **The merge of this entry will owe the next row.**

**#258 (2026-09-28).** The owner ran `gh pr merge 258 --squash --match-head-commit` from the
prompt with HEAD on the merged branch; the reflog's last HEAD move before the merge is 01:36:57,
and HEAD was still there after it. **RED**: `gh` exited 0 and printed nothing; the local ref
survived at `49a578e`, and was still present when this row was filed. Assertion 2 held: the
merging session captured `eed5e351` before the merge, and the filing entry recomputed the same
tree from the PR head `49a578e` and from `main`. The squash `0101587` has the single parent
`05c5792`, merged at 01:59:21Z (`mergedAt` read back from the API by the filing entry). The head
ref answered 404 on the first read after the merge, at 01:59:32, and 404 again when filed. gh
2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-09-28), counted from the
register table:** the arm invoked FROM the merged branch reads 35 observations, 2 green and 33
red; the THIRD-branch arm is unchanged at 5, all RED; the register carries 46 rows, 44 RED. No
cause is named. **The merge of this entry will owe the next row.**

**#259 (2026-09-29).** The owner ran `gh pr merge 259 --squash --match-head-commit
98592acdba9d43135ef43436a49913d7e1b36f5c` from the prompt with HEAD on the merged branch; the
reflog's last HEAD move before the merge is 2026-09-28 23:33:42, and HEAD was still there after
it. **RED**: `gh` exited 0 and printed nothing; the local ref survived at `98592ac`. Assertion 2
held against a tree captured before the merge: `27bd80fd` on both. The squash `9843ec8` has the
single parent `0101587`, merged at 00:05:25Z. The head ref answered 404 on the first read after
the merge, at 00:05:54. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record
(2026-09-29), counted from the register table:** the arm invoked FROM the merged branch reads 36
observations, 2 green and 34 red; the THIRD-branch arm is unchanged at 5, all RED; the register
carries 47 rows, 45 RED. No cause is named. **The merge of this entry will owe the next row.**

**#260 (2026-09-29).** The owner ran `gh pr merge 260 --squash --match-head-commit
7bde6f4bf039bf4b10f26ecab3d27275425c5512` from the prompt with HEAD on
`measure/opus-arm-prereg-2026-09-29`, the branch of the next PR, stacked on the merged branch; the
reflog's last HEAD move before the merge is 23:08:48, and HEAD was still there after it. That is
the arm #221 opened: a THIRD branch, a descendant of the merged branch. **RED**: `gh` exited 0 and
printed nothing; the local ref `measure/proxy-judge-run-2026-09-29` survived at `7bde6f4`.
Assertion 2 held against a tree captured before the merge: `bd4c24bf` on both. The squash
`ec7a97b` has the single parent `9843ec8`, merged at 23:45:06Z. The head ref answered 404 on the
first read after the merge, at 23:45:18. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated
record (2026-09-29), counted from the register table:** the arm invoked FROM the merged branch is
unchanged at 36 observations, 2 green and 34 red; the THIRD-branch arm reads 6, all RED; the
register carries 48 rows, 46 RED. No cause is named. **The merge of this entry will owe the next
row.**

**#261 (2026-09-30, filed 2026-10-02).** The owner ran `gh pr merge 261 --squash
--match-head-commit 8e6689a64e1ccfcd129884c0279d32011d41aa8b` from the prompt with HEAD on
`measure/opus-arm-prereg-2026-09-29`, the merged branch itself; the command and its silence are
as the merging session recorded them. The reflog's last HEAD move before the merge is 00:11:59
(the A1 commit), and the next is 2026-10-02 08:57:40, the checkout of `main` by the session that
files this row. That is the arm invoked FROM the merged branch. **RED**: `gh` exited 0 and printed
nothing; the local ref `measure/opus-arm-prereg-2026-09-29` survived at `8e6689a` and is still
there when filed. Assertion 2 held against a tree captured before the merge: `90802a20` on both,
and this entry recomputed it from the PR head `8e6689a` and from `0e51df0`, equal. The squash
`0e51df0` has the single parent `ec7a97b`, merged at 00:58:02Z. The head ref answered 404 on the
first read after the merge, at 00:58:12, and 404 again when filed. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-10-02), counted from the register table:**
the arm invoked FROM the merged branch reads 37 observations, 2 green and 35 red; the
THIRD-branch arm is unchanged at 6, all RED; the register carries 49 rows, 47 RED. No cause is
named. **The merge of this entry will owe the next row.**

**#262 (2026-10-02).** The owner ran `gh pr merge 262 --squash --match-head-commit
172f9506ab1a937c2edfc826a1fb9b6174e56b65` from the prompt with HEAD on
`measure/opus-arm-a2-wire-check`, the merged branch itself; the reflog's last HEAD move before
the merge is 11:00:07 (the correction commit), and HEAD was still there after it. That is the arm
invoked FROM the merged branch. **RED**: `gh` exited 0 and printed nothing; the local ref
`measure/opus-arm-a2-wire-check` survived at `172f950`. Assertion 2 held against a tree captured
before the merge: `4719240f` on both. The squash `4cedf0c` has the single parent `0e51df0`,
merged at 11:11:19Z. The head ref answered 404 on the first read after the merge, at 11:11:30.
gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-10-02), counted from the
register table:** the arm invoked FROM the merged branch reads 38 observations, 2 green and 36
red; the THIRD-branch arm is unchanged at 6, all RED; the register carries 50 rows, 48 RED. No
cause is named. **The merge of this entry will owe the next row.**

**#263 (2026-10-02).** The owner ran `gh pr merge 263 --squash --match-head-commit
a3bfe07134c80fb030b79843d4e9599ccadf09b7` from the prompt with HEAD on
`measure/opus-arm-run-2026-10-02`, the merged branch itself; the reflog's last HEAD move before
the merge is 14:06:31 (the reduction commit), and HEAD was still there after it. That is the arm
invoked FROM the merged branch. **RED**: `gh` exited 0 and printed nothing; the local ref
`measure/opus-arm-run-2026-10-02` survived at `a3bfe07`. Assertion 2 held against a tree captured
before the merge: `04043ecd` on both (the first read of `main`'s tree failed with a transient
"Empty reply from server"; the retry read the squash commit directly). The squash `a81d621` has
the single parent `4cedf0c`, merged at 14:15:03Z. The head ref answered 404 on the first read
after the merge, at 14:15:38. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record
(2026-10-02), counted from the register table:** the arm invoked FROM the merged branch reads 39
observations, 2 green and 37 red; the THIRD-branch arm is unchanged at 6, all RED; the register
carries 51 rows, 49 RED. No cause is named. **The merge of this entry will owe the next row.**

**#264 (2026-10-02).** The owner ran `gh pr merge 264 --squash --match-head-commit
e3c717987b0be44650e66f3bc6b1feb07d95fcb2` from the prompt with HEAD on `chore/cloud-session-guards`,
the merged branch itself; the reflog's last HEAD move before the merge is 23:01:58 (the
re-anchoring commit), and HEAD was still there after it. That is the arm invoked FROM the merged
branch. **RED**: `gh` exited 0 and printed nothing; the local ref `chore/cloud-session-guards`
survived at `e3c7179`. Assertion 2 held against a tree captured before the merge: `747565fe` on
both. The squash `5302000` has the single parent `a81d621`, merged at 23:11:05Z. The head ref
answered 404 on the first read after the merge, at 23:11:26. gh 2.91.0, git 2.53.0.windows.2.
**Totals as a new dated record (2026-10-03), counted from the register table:** the arm invoked
FROM the merged branch reads 40 observations, 2 green and 38 red; the THIRD-branch arm is unchanged
at 6, all RED; the register carries 52 rows, 50 RED. No cause is named. **The merge of this entry
will owe the next row.**

**#265 (2026-10-03).** The owner ran `gh pr merge 265 --squash --match-head-commit
d6c5d4cd0d6d3be21fb09936781f7c3e613a567c` from the prompt with HEAD on
`measure/held-out-3-2026-10-03`, the merged branch itself; the reflog's last HEAD move before the
merge is 2026-10-02 23:59:07 (the filing commit), and HEAD was still there after it. That is the
arm invoked FROM the merged branch. **RED**: `gh` exited 0 and printed nothing; the local ref
`measure/held-out-3-2026-10-03` survived at `d6c5d4c`. Assertion 2 held against a tree captured
before the merge: `e01e33f0` on both. The squash `a40a6a3` has the single parent `5302000`, merged
at 00:32:21Z. The head ref answered 404 on the first read after the merge, at 00:33:08. gh 2.91.0,
git 2.53.0.windows.2. **Totals as a new dated record (2026-10-03), counted from the register
table:** the arm invoked FROM the merged branch reads 41 observations, 2 green and 39 red; the
THIRD-branch arm is unchanged at 6, all RED; the register carries 53 rows, 51 RED. No cause is
named. **The merge of this entry will owe the next row.**

**#266 (2026-10-04).** The owner ran `gh pr merge 266 --squash --match-head-commit
b0f4b29ef4e06a59f6fb9c7da9e6a72de694c347` from the prompt with HEAD on
`measure/agentic-review-build-2026-10-03`, the merged branch itself; the reflog's last HEAD move
before the merge is 2026-10-04 03:07:01 (the filing commit), and HEAD was still there after it.
That is the arm invoked FROM the merged branch. **RED**: `gh` printed nothing; the local ref
`measure/agentic-review-build-2026-10-03` survived at `b0f4b29`. Assertion 2 held against a tree
captured before the merge: `9ea56e94` on both. The squash `5bc1bd8` has the single parent
`a40a6a3`, merged at 03:20:11Z. The head ref answered 404 on the first read after the merge, at
03:20:19. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-10-04), counted
from the register table:** the arm invoked FROM the merged branch reads 42 observations, 2 green
and 40 red; the THIRD-branch arm is unchanged at 6, all RED; the register carries 54 rows, 52 RED.
No cause is named. **The merge of this entry will owe the next row.**

**#267 (2026-10-04).** The owner ran `gh pr merge 267 --squash --match-head-commit
c97bf9f9b00487a7333d5c59ee5982a2ed4a2775` from the prompt with HEAD on
`measure/agentic-a5-clean-bound-2026-10-04`, the merged branch itself; the reflog's last HEAD move
before the merge is 2026-10-04 03:37:47 (the filing commit), and HEAD was still there after it.
That is the arm invoked FROM the merged branch. **RED**: `gh` printed nothing; the local ref
`measure/agentic-a5-clean-bound-2026-10-04` survived at `c97bf9f`. Assertion 2 held against a tree
captured before the merge: `0ffa4363` on both. The squash `aaa895e` has the single parent
`5bc1bd8`, merged at 04:38:41Z. The head ref answered 404 on the first read after the merge, at
04:38:50. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-10-04), counted
from the register table:** the arm invoked FROM the merged branch reads 43 observations, 2 green
and 41 red; the THIRD-branch arm is unchanged at 6, all RED; the register carries 55 rows, 53 RED.
No cause is named. **The merge of this entry will owe the next row.**

**#268 (2026-10-04).** The owner ran `gh pr merge 268 --squash --match-head-commit
2bf428271785530e9278a60f64871e5bca03da0a` from the prompt with HEAD on
`fix/agentic-tool-names-2026-10-04`, the merged branch itself; the reflog's last HEAD move before
the merge is 2026-10-04 05:37:52 (the filing commit), and HEAD was still there after it. That is
the arm invoked FROM the merged branch. **RED**: `gh` printed nothing; the local ref
`fix/agentic-tool-names-2026-10-04` survived at `2bf4282`. Assertion 2 held against a tree
captured before the merge: `6ac16757` on both. The squash `5ca8768` has the single parent
`aaa895e`, merged at 05:53:57Z. The head ref answered 404 on the first read after the merge, at
05:54:04. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-10-04), counted
from the register table:** the arm invoked FROM the merged branch reads 44 observations, 2 green
and 42 red; the THIRD-branch arm is unchanged at 6, all RED; the register carries 56 rows, 54 RED.
No cause is named. **The merge of this entry will owe the next row.**

**#269 (2026-10-04).** The owner ran `gh pr merge 269 --squash --match-head-commit
de7aae0e0daedca391e4e3f7796f312b03f9c6cf` from the prompt with HEAD on
`docs/claims-and-268-rows-2026-10-04`, the merged branch itself; the reflog's last HEAD move before
the merge is 2026-10-04 06:12:27 (the filing commit), and HEAD was still there after it. That is
the arm invoked FROM the merged branch. **RED**: `gh` printed nothing; the local ref
`docs/claims-and-268-rows-2026-10-04` survived at `de7aae0`, and still stands there when this entry
is filed. Assertion 2 held against a tree captured before the merge: `86a1ccf3` on both, recomputed
by this entry from the PR head `de7aae0` and the squash, equal. The squash `8011c7d` has the single
parent `5ca8768`, merged at 06:27:45Z. The head ref answered 404 on the first read after the merge,
at 06:27:52, and 404 again when filed. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated
record (2026-10-04), counted from the register table:** the arm invoked FROM the merged branch reads
45 observations, 2 green and 43 red; the THIRD-branch arm is unchanged at 6, all RED; the register
carries 57 rows, 55 RED. No cause is named. **The merge of this entry will owe the next row.**

**#270 (2026-10-04).** The owner ran `gh pr merge 270 --squash --match-head-commit
613f777c27c41446a618560717c8eae1ebd382cf` from the prompt with HEAD on
`docs/route-map-prereg-2026-10-04`, the merged branch itself; the reflog's last HEAD move before the
merge is 2026-10-04 22:27:31 (the filing commit), and HEAD was still there after it. That is the arm
invoked FROM the merged branch. **RED**: `gh` printed nothing; the local ref
`docs/route-map-prereg-2026-10-04` survived at `613f777`. Assertion 2 held against a tree captured
before the merge: `30088c8f` on both. The squash `ea2b379` has the single parent `8011c7d`, merged at
23:32:05Z. The head ref answered 404 on the first read after the merge, at 23:32:21. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-10-05), counted from the register table:** the
arm invoked FROM the merged branch reads 46 observations, 2 green and 44 red; the THIRD-branch arm is
unchanged at 6, all RED; the register carries 58 rows, 56 RED. No cause is named. **The merge of
this entry will owe the next row.**

**#271 (2026-10-05).** The owner ran `gh pr merge 271 --squash --match-head-commit
a51126701f9a2a64a1d40103394d4e2b17c14d08` from the prompt with HEAD on
`docs/arm-a-dev-set-2026-10-04`, the merged branch itself; the reflog's last HEAD move before the
merge is 2026-10-04 23:46:11 (the filing commit), and HEAD was still there after it. That is the arm
invoked FROM the merged branch. **RED**: `gh` printed nothing; the local ref
`docs/arm-a-dev-set-2026-10-04` survived at `a511267`. Assertion 2 held against a tree captured
before the merge: `5cd90c7e` on both. The squash `da451c9` has the single parent `ea2b379`, merged at
00:14:36Z. The head ref answered 404 on the first read after the merge, at 00:14:48. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-10-05), counted from the register table:** the
arm invoked FROM the merged branch reads 47 observations, 2 green and 45 red; the THIRD-branch arm is
unchanged at 6, all RED; the register carries 59 rows, 57 RED. No cause is named. **The merge of
this entry will owe the next row.**

**#272 (2026-10-05).** The owner ran `gh pr merge 272 --squash --match-head-commit
27dc154f2498c01d837389d5bc441af0625d3975` from the prompt with HEAD on
`feat/route-map-m1-2026-10-05`, the merged branch itself; the reflog's last HEAD move before the
merge is 2026-10-05 00:38:38 (the filing commit), and HEAD was still there after it. That is the arm
invoked FROM the merged branch. **RED**: `gh` printed nothing; the local ref
`feat/route-map-m1-2026-10-05` survived at `27dc154`. Assertion 2 held against a tree captured
before the merge: `f6612773` on both. The squash `0f63029` has the single parent `da451c9`, merged at
00:54:37Z. The head ref answered 404 on the first read after the merge, at 00:54:47. gh 2.91.0, git
2.53.0.windows.2. **Totals as a new dated record (2026-10-05), counted from the register table:** the
arm invoked FROM the merged branch reads 48 observations, 2 green and 46 red; the THIRD-branch arm is
unchanged at 6, all RED; the register carries 60 rows, 58 RED. No cause is named. **The merge of
this entry will owe the next row.**

**#273 (2026-10-05).** The owner ran `gh pr merge 273 --squash --match-head-commit
a60354e5e57b2491f54ebe67d466bd52f2ba55bc` from the prompt with HEAD on
`docs/route-map-objections-2026-10-05`, the merged branch itself; the reflog's last HEAD move before
the merge is 2026-10-05 01:20:06 (the filing commit), and HEAD was still there after it. That is the
arm invoked FROM the merged branch. **RED**: `gh` printed nothing; the local ref
`docs/route-map-objections-2026-10-05` survived at `a60354e`. Assertion 2 held against a tree
captured before the merge: `6a05a9e0` on both. The squash `4e1182e` has the single parent `0f63029`,
merged at 01:33:55Z. The head ref answered 404 on the first read after the merge, at 01:34:03. gh
2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-10-05), counted from the register
table:** the arm invoked FROM the merged branch reads 49 observations, 2 green and 47 red; the
THIRD-branch arm is unchanged at 6, all RED; the register carries 61 rows, 59 RED. No cause is
named. **The merge of this entry will owe the next row.**

**#274 (merged 2026-10-05; filed 2026-11-02).** Filed twenty-eight days late, from the merging
session's own read-back notes and from GitHub and the local reflog read again when filed; the
late filing is itself the gap this register exists to record, and is not rewritten as if timely.
The owner merged #274 by squash from the prompt (the flags the command carried were not
recorded by the merging session) with HEAD on `docs/judgment-eval-2026-10-05`, the merged branch itself; the reflog's last HEAD move before the
merge is 2026-10-05 02:03:54 (the filing commit), and HEAD was still there after it. That is the
arm invoked FROM the merged branch. **RED**: `gh` printed nothing; the local ref
`docs/judgment-eval-2026-10-05` survived at `07523fe`, and still stood there when filed. Assertion
2 held against a tree captured before the merge: `c0a9c505` on both, recomputed from `07523fe` and
`ec40a71` when filed, equal. The squash `ec40a71` has the single parent `4e1182e`, merged at
02:44:58Z. The head ref answered 404 on the first read after the merge, at 02:45:07, and is absent
on `git ls-remote` when filed. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record
(2026-11-02), counted from the register table:** the arm invoked FROM the merged branch reads 50
observations, 2 green and 48 red; the THIRD-branch arm is unchanged at 6, all RED; the register
carries 62 rows, 60 RED. No cause is named. **The merge of this entry will owe the next row.**

**#275 (merged 2026-11-02; filed 2026-11-29).** Filed twenty-seven days late, from GitHub and the
local reflog read when filed; no read-back notes from the merging session were available to the
filing entry, and the late filing is not rewritten as if timely. #275 was merged by squash at
15:40:23Z by the owner's account; the flags the command carried are not recorded. HEAD was on
`chore/ignore-evaluations-and-274-rows`, the merged branch itself: the reflog's last HEAD move before
the merge is 2026-11-02 15:24:33 (the filing commit), and the next move is this entry's own branch
creation on 2026-11-29. That is the arm invoked FROM the merged branch. **RED**: the local ref
`chore/ignore-evaluations-and-274-rows` survived at `fa713da` and still stood there when filed.
Assertion 2 is weaker on this row than on #274's: no pre-merge capture of the tree is on record;
`ebdbe4f2` was recomputed from `fa713da` and `31237e4` when filed, equal. The squash `31237e4` has the
single parent `ec40a71`. The head ref is absent on `git ls-remote` when filed; no post-merge 404 read
is on record. gh 2.91.0, git 2.53.0.windows.2. **Totals as a new dated record (2026-11-29), counted
from the register table:** the arm invoked FROM the merged branch reads 51 observations, 2 green and
49 red; the THIRD-branch arm is unchanged at 6, all RED; the register carries 63 rows, 61 RED. No
cause is named. **#276 (`b65e339`, merged 2026-11-04 03:56:13Z) also owes its rows.** This machine's
reflog has no trace of its branch `docs/readme-status-matches-facts`, so its client-side arm cannot be
observed from here and is not filed by this entry. **The merge of this entry will owe the next row.**

**COUNT UPDATE 2026-08-15 (merge of #172, squash `e400e3b7`): two rows appended to the register
above, #174 and #172. This entry does not restate the count — the register carries it.**

**THE CONVENTION, WHICH HAD TO LAND WITH THESE ROWS OR THE GAP REOPENS ON THIS ENTRY'S OWN MERGE.**
Under the corrected §5 every merge requires the read-back, and every read-back on this arm IS an
observation. So **the register is current as of the merge immediately preceding it, never as of the
merge that lands it.** The merge of this entry is itself the next observation and is not in the table
above. That is stated rather than fixed, because it cannot be fixed: a register maintained by merges
cannot contain its own.

**ORDERING, so it does not read as a sorting error.** Rows are in OBSERVATION order, not by number:
#172 sits last despite its lower number because it merged last. `git log main` reads `e400e3b7` (#172),
`9a946ded` (#174), `6dddaea` (#173), `6c7d984` (#171).

**A DEFECT IN THE ENTRY ABOVE, RECORDED BECAUSE IT IS THE CLASS THAT ENTRY WAS BUILT TO END.** The
#173 COUNT UPDATE states a count in its HEADLINE and again in its **Totals** sentence — two prose
counts inside the block whose stated purpose was to stop prose counts. Both are dated to the #173
merge, **both are left exactly as written**, and both are superseded as to count by the register.

**FOUR OF FOUR ON ONE SIGNATURE, WHICH IS A DIFFERENT STATEMENT FROM "MIXED".** Across #171, #173,
#174 and #172 — four different branches, four consecutive merges — the observed signature is
identical every time: **no fetch, local `main` not advanced, `origin/main` not advanced, HEAD not
switched, ref not deleted**, with `gh` exiting 0 and printing nothing on all four. Reporting this arm
as merely mixed with no cause known understates it: the reds are not scattered, they are one repeated
behaviour. **No cause is named.** #143's green sits under the SAME gh and git versions, so whatever
separates the arms is not the tool version, and it remains unidentified.

**WHAT WOULD IDENTIFY A CAUSE, AND WHETHER ANYTHING FREE CAN DO IT.** Two things are needed and they
are not equally available. **(1) An observation of what `gh` DOES rather than what it leaves** — HEAD,
local `main`, `origin/main` and the ref read immediately before and immediately after the merge
command, within one execution, on a merge that was going to happen anyway. That costs nothing, but it
is not unconditioned: it can only ride along on a commanded merge, and it characterises the RED arm
only. **(2) A controlled comparison against a green, and this one cannot be bought.** #143 and #160
are historical, and beyond gh and git versions **their conditions were never recorded** — #160's own
entry states that repo settings and network state were not controlled. **No amount of money
reconstructs them, so what made those two green is not answerable from this record at any price.**
That is the answer rather than an open question: (1) is free and partial, (2) is impossible, and
nothing further is proposed. **No identifier is created and nothing is filed as work.**

- **Merge read-back: the four assertions are NOT four independent proofs.** CLAUDE.md §5 requires
  asserting all four after any merge — squash SHA on `main`, PR-head tree == `main` tree, head ref
  404, local branch absent — and flagged the case as owed here. Recorded now, measured at #143
  (gh 2.91.0, git 2.53.0, Windows).

  What the assertions are actually worth. **Assertion 3 (head ref 404) is satisfied by the
  server-side `delete_branch_on_merge` setting, which has been `true` since 2026-08-01,
  REGARDLESS of what the client did.** It therefore cannot distinguish "`--delete-branch` worked"
  from "the repo setting cleaned up after it", and it is not evidence about the client at all.
  Only assertion 4 tests the client half, which is the half that silently survived at #141.
  **Assertion 2 (tree equality) is the strongest of the four** and is the one that does real work:
  `main`'s tree and the PR head's tree were both `6a52974c`, byte-identical, which transfers the
  PR's green CI verdict to the squash commit as proof rather than as inference.

  Mechanism, because it is not obvious and it is the reason assertion 4 passed. `gh pr merge
  --delete-branch` cannot delete the branch the working copy is standing on, so gh fetched,
  fast-forwarded local `main` `185542c..7cbc389`, switched HEAD to `main`, and only then deleted
  the local branch. Assertion 4 passing is therefore a property of gh's behaviour when invoked
  FROM the merged branch, not a property of the repo. A merge driven from a detached HEAD, from
  another branch, or from the web UI would not exercise that path, and the local branch would
  survive again exactly as it did at #141.

  **THE STRONG ASSERTION IS TAUTOLOGICAL UNDER THE CURRENT PROTECTION CONFIGURATION, AND AT #226 IT
  WAS (2026-09-13; CORRECTED THE SAME DAY, BEFORE EITHER CLAIM REACHED `main`; SCOPE LIMIT BELOW).** What forces the squash
  tree to equal the captured tree is that **the merge base IS the base tip** - the branch is up to
  date with `main`. A squash then replays the branch's cumulative diff onto the merge base and
  reproduces the head tree exactly, **for one commit or for twenty**. Leg 3 had read the branch ref
  directly and leg 4 had read `main` from the remote, so that condition was established before the
  merge ran. Assertion 2 therefore could not have come out any other way, and its EQUAL verdict
  confirmed a fact the other legs had already forced rather than independently testing the merge
  mechanism.

  **THE COMMIT COUNT IS NOT THE CONDITION, AND THIS BLOCK FIRST SAID IT WAS.** As first written it
  gave "a SINGLE commit whose parent was exactly the then-current `main`" as the reason, and added
  that a branch carrying more than one commit would restore assertion 2's independent force. **That
  is false, and the counter-example was already in the register above: #225 carried TWO commits, its
  `base.sha` was `998df504`, equal to the then-current `main`, and its tree verdict was EQUAL just as
  trivially.** The error was found while labelling #227's own certificate and is corrected here
  rather than landed and annotated later.

  **THE CONDITION IS REQUIRED AT EVERY MERGE UNDER CURRENT PROTECTION, SO THE TAUTOLOGY IS NOT
  OCCASIONAL WHILE THAT PROTECTION STANDS - AND THE REGISTER PREDATES IT.** `main`'s protection
  carries `strict: true` with `enforce_admins: true`, so a branch that is not up to date with
  `main` cannot be merged at all. **Assertion 2 therefore cannot fail in this repository under
  normal operation.** **This is scoped to the CURRENT configuration, and the register predates it.**
  The DONE entry above records protection on `main` established with strict OFF; it reads
  `strict: true` today, so the setting changed and **this file carries no date for the change**.
  Rows merged before it could have been merged while behind `main`, where the squash tree is a
  three-way merge result rather than the head tree and assertion 2 does real work. **Nothing here
  licenses reading the two greens as tautological.** The date was looked for and not found, and the
  sources are named so the search is not repeated blind: nothing else in `docs/` records the change,
  no commit message in `git log --all` records it, the user-level audit log returns 404 for a
  personal account, and the repository events feed carries no protection-change event type. **The
  unknown stands as an unknown; it is not estimated and not inferred from neighbouring entries.**
  What remains for it to catch is narrow and real: a push to the BRANCH between
  the leg-3 capture and the merge, and a race in which `main` moves between the up-to-date
  evaluation and the squash. **It still earned its place, and that is exactly where its value lies**
  - as a PRE-COMMITMENT, the tree captured and stated before the merge, which is what proves nothing
  was added in between. **This is the failure shape CLAUDE.md §3 names for the replay gate**, where
  re-recording turns the gate into a tautology that reports success; the shape is general and
  reaches a read-back assertion as readily as a fixture.

  **§5 CARRIES A CLAIM THIS CORRECTS, AND NO COMMIT CAN REACH IT WHILE `/CLAUDE.md` IS GITIGNORED.**
  CLAUDE.md §5's merge-read-back bullet states that assertion 2 is the only strong one. It is still
  the only assertion that transfers the PR's CI verdict to the squash commit, which is what "strong"
  was reaching for, but
  read plainly beside this entry it now misleads: the assertion is also unable to fail here under
  the current protection configuration, with the scope limit recorded above. **CLAUDE.md is gitignored in whole (`/CLAUDE.md`), so no pull request can edit it** - the
  identical condition already recorded above for §8 and for §5's own bullet. Replacement wording is
  handed to the owner separately and **§5 is not edited until he has read it**, per the precedent set
  there. One definition lives here; §5 points at this heading.

  **THIS CONTINUES THE #221 "FOURTH GATE LEG" ENTRY RATHER THAN CONTRADICTING IT.** That entry
  recorded that the gate carried no leg for "main has not moved" while the strong assertion depended
  on it entirely. The leg has since been added and was read at #226. The consequence is the one
  recorded here: **the no-movement leg reads the very condition that makes assertion 2 an
  entailment**, so reading it converts the assertion from a check into a confirmation of something
  already established. The leg was still worth adding - without it a moved main forces a STOP for
  something that is not a defect in the pull request - and **the entailment is the price of having
  it, not an argument against it.** **What to read, for anyone checking rather than assuming: the
  PR's `base.sha` against the base ref, never the commit count.** Under `strict: true` those match at
  every permitted merge, which is why the answer here is structural rather than decided per merge.
  Naming that is as far as this goes; no change to the gate is proposed and no identifier is
  created.

  **A SECOND, SMALLER POINT FROM THE SAME MERGE, RECORDED SO IT IS NOT READ AS A DEFECT.** #226's
  three required checks concluded at 00:20:10Z, 00:22:57Z and 00:23:10Z and the merge ran at
  18:46:03Z, so the green verdict was roughly eighteen hours old when it was relied on. Under branch
  protection's `strict: true` that is permitted, and the verdict was content-exact for what was
  merged - same head SHA, same tree, base unmoved. **The content-exactness came from leg 4, not from
  the checks.** "Green checks" and "green checks on the state being merged" were the same statement
  at #226 only because `main` was read and had not moved. Named, not filed.

- **INCIDENT, RESOLVED 2026-09-23: FIXOR POSTED NO PULL REQUEST COMMENT FROM 2026-07-10 TO
  2026-09-23 02:56Z, WHILE THE SCANS KEPT RUNNING AND SPENDING. NOTHING LOGGED IT.**

  **Window.** The last Fixor comment that posted is on knowflow #35, 2026-07-09 17:17:05Z. The first
  pull request that received nothing is knowflow #36, opened 2026-07-10 08:22:47Z. The fix (#235)
  went live when Railway deployed `7f14542` at 2026-09-23 02:56:56Z.

  **Cause.** `pr-webhook-handler.ts` minted an installation token for every App delivery but passed
  the comment poster `options.token`, which production never set, so the poster fell back to
  `process.env.GITHUB_TOKEN`. That line dated from the first release (`3a591e6`, 2026-04-11). Until
  2026-07-10 the variable held a working personal token, so comments posted under the owner's
  personal account (next entry). The token in Railway was, by the evidence, the classic personal
  token `fixor-deploy` (scopes `repo`, `workflow`): the owner's token pages list it as expired on
  2026-07-10, show no personal token used in September, and the last successful post and the first
  silent pull request straddle that date. **The value in Railway was never read, so this
  identification is inference, not proof.** After expiry every comment post was refused by GitHub.

  **Why nobody knew.** The handler caught the `GitHubApiError`, returned `ok:false`, and the webhook
  answered GitHub 200. Nothing was logged, nothing was sent to Sentry, and the delivery showed as
  successful.

  **Scope.** knowflow is the only installed repository with pull requests in the window. 152 pull
  requests were opened there from 2026-07-10 to 2026-09-23 (#36 to #193). **147 of them, #36 to
  #188, received no Fixor comment.** The other 5, #189 to #193, were opened after the fix and
  received the App's budget notice. fixor-demo had no pull requests in the window; the fixor
  repository is not in the installation. An earlier count in the session that found this, "at least
  96, #87 to #188", read only the first page of results; it is superseded by 147.

  **What still ran.** For each delivery the handler minted the installation token, fetched the diff
  and the changed files, read the budget, ran the scan and generated the PDF report, and only then
  did the post fail. Code was therefore sent to the model where a detector's prefilter matched, and
  PDFs containing code excerpts were uploaded to Cloudinary for pull requests that never received a
  link. Until #234 (2026-09-23) every `pull_request` event, not only pushes, did this.

  **Spend.** The installation's September spend reached **$5.04 against its $5.00 monthly cap**, as
  Fixor's own budget notice reports on knowflow #189 to #193. No scan has run on the installation
  since the cap was reached, so that is spend inside the window. **The spend from 2026-07-10 to
  2026-08-31 is not known.** One read-only query of `cost_ledger` was attempted on 2026-09-23 and
  failed before it ran, because the `DATABASE_URL` in the local `.env` carries no usable password
  (the pg client refused it: "client password must be a string"). It was not worked around.

  **Who was affected.** Every affected pull request is on the owner's own repository, and the App is
  private. Whether the App was ever installed outside the owner's account is not recorded here.

  **How it was found.** 2026-09-23: the owner's token pages showed every personal token expired, and
  the 82 personal-account comments were seen to stop at 2026-07-09; a paginated count of knowflow's
  pull requests then gave the scope.

  **What was done.** #235 posts the comment with the installation token, and makes a successful token
  response without a token fail instead of falling back. #236 edits only a comment the App wrote.
  #237 turns a refused GitHub call into an error-level log line, a Sentry event (when `SENTRY_DSN` is
  set) and a 502 delivery. `GITHUB_TOKEN` was removed from the Railway service on 2026-09-23
  (redeploy success 06:06:27Z; `/health` read `status: ok, db: ok, anthropic: ok` at 06:15:39Z). The
  expired token needs no revocation. **Whether `SENTRY_DSN` is set in production is not verified.**
  *(Annotation 2026-09-25: the owner reports it set; see queue item 6. Not read by any entry.)*

- **EVERY FIXOR REPORT COMMENT BEFORE #235 WAS POSTED UNDER THE OWNER'S PERSONAL ACCOUNT, NONE BY THE
  APP (recorded 2026-09-23).** A GitHub search for "Fixor Security Report" in comments, followed by a
  read of each comment, found 82 comments on 82 pull requests, all in the owner's repositories:
  fixor 45 (April 2026), knowflow 35 (April to July), fixor-demo 2. They were created from 2026-04-18
  to 2026-07-09. **All 82 are authored by `tornidomaroc-web` as a User; none was posted through a
  GitHub App.** None carries a Scan ID line, and every demo script sets one, so all 82 came from the
  production webhook path. The window closed with #235: the first comment the App posted as itself is
  on knowflow #189, 2026-09-23 03:18:59Z, by `fixor-security[bot]`. **Correction:** the live trial
  below reported its own first comment (05:40:32Z) as the first the App ever posted; knowflow #189 to
  #191 preceded it. The 82 comments were left in place. No third party received a comment under the
  owner's name. `docs/MARKETPLACE-LISTING.md` describes the App's pull-request permission as what
  posts the comment; that was not true until #235.

- **LIVE END-TO-END TRIAL ON PRODUCTION, 2026-09-23 05:40Z: AUTHORSHIP, SAME-COMMENT EDIT, THE ACTION
  FILTER AND THE PLANTED-MARKER RULE HELD; NO SCAN RAN.** Throwaway private repository
  `tornidomaroc-web/fixor-trial-2026-09-23`, added to the installation by the owner. The comment was
  authored by `fixor-security[bot]` (`performed_via_github_app.id` 3526457). The second push edited
  the same comment: same id, commit line changed. Adding a label produced no scan and no change within
  90 seconds. A comment carrying the marker, posted from the owner's account between the two pushes,
  was left untouched. **No scan ran**, because the installation was over its monthly cap ($5.04 of
  $5.00), so both deliveries received the budget notice, at $0. Not covered: model calls, whole-file
  fetching, a report with findings, and real scan duration. The repository and the planted comment
  still exist.

- **WEBHOOK AND COST FIXES MERGED 2026-09-23, EACH WITH A KEYLESS WITNESS IN `test:ci` AND A NEGATIVE
  CONTROL IN ITS DESCRIPTION.** #233: the budget check fails closed; an unreadable ledger refuses the
  scan and posts a "did not scan this commit" notice. #234: only `opened`, `synchronize`, `reopened`,
  and `edited` with a base change start a scan. #235, #236 and #237: as in the incident entry above.
  Each description carries its witness, its control, and the byte-identical restore.

- **THE IDOR HELD-OUT BENCHMARK FROM PUBLIC ADVISORIES: FOUR ATTEMPTS, ALL CLOSED. NO REAL-CODE
  EVIDENCE FOR IDOR EXISTS TODAY.** Four pre-registered attempts tried to build a held-out set of real
  IDOR fixes from public security advisories. They admitted 8, 10, 12 and 19 cases, as #232's
  description records. The third and fourth declared in advance that they would stop below 20, and
  both stopped as declared rather than loosening the rule after seeing the count. The fourth
  (2026-09-22) widened the source to unreviewed GitHub advisories whose fix lands in JS/TS code. From
  a snapshot of 17,866 advisories, 35 passed the summary reading, 34 had the vulnerable file at the
  parent commit, and 19, from 14 repositories, passed the code criterion (A2), which is what bound.
  Its admission rule was frozen before selection (`admission.md`, sha256
  `b79074f6d6c0efcb091d9ec726f9b3e63c9878b097ee9e0fd3837ef7890bb32a`, 2026-09-22 22:16:56Z). Two A2
  rejections (Unleash 72h8, LibreChat jw8w) rest on a literal reading stated before ruling; under a
  looser reading the count is 21, and the stop was not re-argued. The third and fourth attempts
  sent no code to a model; the first two are not recorded on that point.
  **The records of all four attempts exist only in a local session scratchpad; none is in this
  repository.** What stands: fixture results are fixture results, Arm A
  (`docs/measurements/field-trial-2026-09-19/`) returned 0 of 12 on real code, and IDOR evidence has
  to come from a design partner's code with their ground truth.

- *Annotation 2026-09-24: the announcement named as "still owed" below was posted as issue #240
  on 2026-09-23 07:48:45Z and is open; whether it is pinned was not read.*
  **PUBLIC CLAIMS NARROWED (#232) AND PUBLIC PAGES CORRECTED (#238).** #232 (2026-09-22) narrowed
  README and landing claims to what the record supports; its description tables each sentence, what
  it rested on and why it was unsupported. #238 (2026-09-23) corrected the Privacy Policy, the
  Security page and the Terms. What Fixor reads: the pull request's diff, the full content of each
  changed file and, for route files, their parent layout files, with Contents read access to every
  file in an installed repository. What it keeps: no deletion on uninstall and no expiry schedules;
  deletion within 30 days of a verified request; the PDF includes code excerpts. The report link
  works for one hour, and during that hour anyone who can see the pull request can open it. Reports
  come only from the Fixor bot. The dead status-page link was removed, and all three pages are dated
  September 23, 2026 (read back live on fixor.dev). **Still owed:** the announcement that Privacy
  Policy §10 and the matching Terms clause require, drafted as a pinned repository issue and not
  posted; and `docs/mintlify/` and `docs/MARKETPLACE-LISTING.md` still carry pre-correction claims
  (`docs.fixor.dev` answers 404).

- **PRODUCTION DEPLOYS FOR MERGES #224 AND #227 TO #238, READ FROM GITHUB'S DEPLOYMENT RECORDS
  (2026-09-23).** Every merge to `main` deployed the backend to Railway and the dashboard to Vercel,
  and merges touching `landing/**` also deployed GitHub Pages. #224, #227 and #228 were owed from
  earlier sessions. Times are each deployment's `success` status, in UTC; a later `inactive` status
  only means the next deploy superseded it. CI and the `secrets` workflow concluded success on every
  merge commit. Where a session reported a slightly different time at merge, these supersede it.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #224 | `998df50` | 2026-09-12 23:41:25 | 23:41:42 | not triggered |
  | #227 | `b6ff374` | 2026-09-13 21:41:34 | 21:41:53 | not triggered |
  | #228 | `25bf2f5` | 2026-09-14 00:56:51 | 00:58:03 | not triggered |
  | #229 | `a6b4eea` | 2026-09-19 16:32:08 | 16:32:02 | not triggered |
  | #230 | `c2a1773` | 2026-09-20 00:38:15 | 00:37:52 | not triggered |
  | #231 | `1633172` | 2026-09-20 21:24:44 | 21:24:21 | not triggered |
  | #232 | `301baaf` | 2026-09-22 23:43:47 | 23:42:37 | 23:42:26 |
  | #233 | `e4b213a` | 2026-09-23 00:51:26 | 00:51:05 | not triggered |
  | #234 | `ae39eb2` | 2026-09-23 01:38:19 | 01:37:54 | not triggered |
  | #235 | `7f14542` | 2026-09-23 02:56:56 | 02:56:27 | not triggered |
  | #236 | `1c7d08d` | 2026-09-23 05:08:59 | 05:08:40 | not triggered |
  | #237 | `c4f6697` | 2026-09-23 06:47:15 | 06:47:24 | not triggered |
  | #238 | `6a9b796` | 2026-09-23 07:13:12 | 07:13:21 | 07:13:09 |

  A second Railway deploy of `1c7d08d` succeeded at 06:06:27Z, after `GITHUB_TOKEN` was removed from
  the service (incident entry above).

  **#239 and #241 (added 2026-09-24).** CI and the `secrets` workflow concluded success on both merge
  commits; on `bd1a4ec` the `deploy` check run also concluded success.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #239 | `72630fb` | 2026-09-23 07:42:34 | 07:42:47 | not triggered |
  | #241 | `bd1a4ec` | 2026-09-24 00:27:58 | 00:27:05 | 00:28:03 |

  The same deployment records carry later `success` statuses for `72630fb`: Railway 22:40:50 and
  22:40:56, Vercel 08:07:26 and 23:03:08, all 2026-09-23. The evening ones fit the owner's report
  that `DATABASE_URL` was replaced in both services and they were redeployed (next entries); the
  records do not say why any redeploy ran.

  **#242 to #244 (added 2026-09-25).** CI and the `secrets` workflow concluded success on all three
  merge commits. After #244 the backend health endpoint answered `{"status":"ok","db":"ok",
  "anthropic":"ok","uptime_s":217}` and the dashboard's `{"status":"ok","db":"ok"}`; the uptime
  says the new container answered, which the earlier read (`uptime_s` 39174) did not.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #242 | `7201c67` | 2026-09-24 10:02:36 | 10:03:02 | not triggered |
  | #243 | `35aca9b` | 2026-09-24 12:11:17 | 12:11:06 | not triggered |
  | #244 | `e83cae7` | 2026-09-24 23:04:22 | 23:03:53 | not triggered |

  **#245 (added 2026-09-25).** CI (both Node jobs, `head=b0e8d82`) and the `secrets` workflow
  concluded success on the merge commit, and the CI log carries `lint:no-console: OK` once per job, so
  the dashboard console rule guards `main`. About four minutes after the Railway deploy the backend
  answered `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":260}`, which dates the container to
  the deploy, and the dashboard `{"status":"ok","db":"ok"}`. Neither read shows the `[fixor-debug]`
  lines gone from Vercel's logs; only the source is proven clean.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #245 | `b0e8d82` | 2026-09-25 00:34:31 | 00:34:42 | not triggered |

  **#246 (added 2026-09-25).** CI (both Node jobs, `head=e793c52`) and the `secrets` workflow
  concluded success on the merge commit. At 02:18:53 the backend answered `{"status":"ok","db":"ok",
  "anthropic":"ok","uptime_s":208}`, which dates the container to about 02:15:25, the deploy; the
  dashboard answered `{"status":"ok","db":"ok"}`. The PR was docs only, so these reads show only that
  nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #246 | `e793c52` | 2026-09-25 02:15:31 | 02:15:35 | not triggered |

  **#247 (added 2026-09-25).** CI (both Node jobs, `head=157032e`) and the `secrets` workflow
  concluded success on the merge commit, and the CI log carries `Token-expiry witness: PASS.` and
  `Org-access witness: PASS.` once per job. At 03:08:55 the backend answered
  `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":208}`, which dates the container to about
  03:05:27, the deploy; the dashboard answered `{"status":"ok","db":"ok"}`. Not proven: the
  sign-in-expired page in production, which renders only when GitHub answers 401 to the owner's token.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #247 | `157032e` | 2026-09-25 03:05:31 | 03:04:54 | not triggered |

  **#248 (added 2026-09-25).** CI (both Node jobs, `head=d694fd1`) and the `secrets` workflow
  concluded success on the merge commit; each job's log carries `Ack-then-scan witness: PASS.`,
  `Token-expiry witness: PASS.`, `Org-access witness: PASS.` and `lint:no-console: OK`. At 03:42:04
  the backend answered `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":274}`, which dates the
  container to about 03:37:30, the deploy; the dashboard answered `{"status":"ok","db":"ok"}`.
  **Live at $0 the same day:** empty commit `2f9e67a` (zero files) was pushed to trial PR #1
  (`trial/auth-route`) at 03:45:11Z; Fixor's comment 5789699725 was edited in place at 03:45:13Z to
  name that commit with the $0.00 cap notice, spend unchanged at $5.04, still two comments on the
  pull request. Not observed: the delivery's 202 in the App's log and the first sweep's report (the
  owner skipped both reads).

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #248 | `d694fd1` | 2026-09-25 03:37:34 | 03:36:59 | not triggered |

  **#249 (added 2026-09-25).** CI (both Node jobs, `head=8d10d77`), the `secrets` workflow and
  `Deploy Landing to GitHub Pages` concluded success on the merge commit; each job's log carries
  `Ack-then-scan witness: PASS.`, `fail-closed witness: PASS.` and `lint:no-console: OK`. Deploy
  times as reported by the owner. At 22:01:11 the backend answered `{"status":"ok","db":"ok",
  "anthropic":"ok","uptime_s":59813}`, which dates the container to about 05:24:18, the deploy; the
  dashboard answered `{"status":"ok","db":"ok"}`. The PR changed public copy and one dashboard label,
  so these reads show only that nothing regressed; no page was read for the new wording.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #249 | `8d10d77` | 2026-09-25 05:24:27 | 05:24:08 | 05:23:55 |

  **#250 (added 2026-09-25).** CI (both Node jobs, `head=8162a05`) and the `secrets` workflow
  concluded success on the merge commit; each job's log carries `Budget fail-closed witness: PASS.`
  with `every section ran (expected 12, got 12)`, so section D2 (the missing org provisioned at the
  tier default) ran on `main`. At 22:35:45 the backend answered `{"status":"ok","db":"ok",
  "anthropic":"ok","uptime_s":212}`, which dates the container to about 22:32:13, the deploy; the
  dashboard answered `{"status":"ok","db":"ok"}`. These reads show only that nothing regressed: the
  provisioning path runs only for an installation with no org row, and none has been observed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #250 | `8162a05` | 2026-09-25 22:32:17 | 22:31:15 | not triggered |

  **#251 (added 2026-09-26).** CI (both Node jobs, `head=a96cb5e`) and the `secrets` workflow
  concluded success on the merge commit; each job's log carries `Scan-concurrency witness: PASS.`
  and `Budget fail-closed witness: PASS.` with `every section ran (expected 13, got 13)`, so section
  D3 (a hung provisioning refused as timeout) ran on `main`. At 22:58:26 the backend answered
  `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":255}`, which dates the container to about
  22:54:11, the deploy; the dashboard answered `{"status":"ok","db":"ok"}`. Not observed: the queue
  under a real burst, or a real hung provisioning.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #251 | `a96cb5e` | 2026-09-25 22:54:14 | 22:53:47 | not triggered |

  **#252 (added 2026-09-26).** CI (both Node jobs, `head=05208a3`) and the `secrets` workflow
  concluded success on the merge commit; each job's log carries eleven `witness: PASS.` lines,
  `Drizzle-config witness: PASS.` among them, and zero FAIL lines. `docs/CKSE-SEPARATION.md` is
  absent from `main`'s tree, as the PR intended. At 01:22:14 the backend answered
  `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":168}`, which dates the container to about
  01:19:26, the deploy; the dashboard answered `{"status":"ok","db":"ok"}`. The `tablesFilter` is
  read only by `drizzle-kit`, never by the running service, so these reads show only that nothing
  regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #252 | `05208a3` | 2026-09-26 01:19:30 | 01:19:17 | not triggered |

  **#253 (added 2026-09-26).** CI (both Node jobs, `head=8b5f421`) and the `secrets` workflow
  concluded success on the merge commit; each job's log carries twelve `witness: PASS.` lines,
  `Scan-deadline witness: PASS.` among them with `every section ran (expected 8, got 8)`, and zero
  `[FAIL]` lines. The Railway and Vercel times are the `success` statuses of their GitHub deployments
  for `8b5f421`, posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or dashboard was read.
  At 23:31:32 the backend answered `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":2193}`, which
  dates the container to about 22:54:59, the deploy; the dashboard answered `{"status":"ok","db":"ok"}`.
  Not observed: a real scan meeting its deadline. At the $0 cap every scan is refused before the diff
  fetch, so these reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #253 | `8b5f421` | 2026-09-26 22:54:59 | 22:54:31 | not triggered |

  **#254 (added 2026-09-27).** CI (both Node jobs, `head=a007897`) and the `secrets` workflow
  concluded success on the merge commit; the CI log carries twenty-four `witness: PASS.` lines
  (twelve per job) and zero `[FAIL]` lines. The Railway and Vercel times are the `success` statuses
  of their GitHub deployments for `a007897`, posted by `railway-app[bot]` and `vercel[bot]`; no
  Railway CLI or dashboard was read. At 01:29:08 the backend answered
  `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":326}`, which dates the container to about
  01:23:42, the deploy; the dashboard answered `{"status":"ok","db":"ok"}`. The PR changed only this
  file, so these reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #254 | `a007897` | 2026-09-27 01:23:46 | 01:24:16 | not triggered |

  **#255 (added 2026-09-27).** CI (both Node jobs, `head=0bec0b1`) and the `secrets` workflow
  concluded success on the merge commit; the CI log carries twenty-four `witness: PASS.` lines, two
  `every section ran (expected 12, got 12)` lines for the scan-deadline witness, and zero `[FAIL]`
  lines. The Railway and Vercel times are the `success` statuses of their GitHub deployments for
  `0bec0b1`, posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or dashboard was read.
  At 02:46:11 the backend answered `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":293}`,
  which dates the container to about 02:41:18, the deploy; the dashboard answered
  `{"status":"ok","db":"ok"}`. Not observed: a real scan meeting its deadline, so the row's new
  `cost_usd` has not been seen in production. At the $0 cap no scan reaches a model call; these
  reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #255 | `0bec0b1` | 2026-09-27 02:41:19 | 02:40:58 | not triggered |

  **#256 (added 2026-09-27).** CI (run 36292208691, both Node jobs, `head=c3646bd`) and the
  `secrets` workflow (run 36292208696) concluded success on the merge commit; the merging session
  recorded twenty-four `witness: PASS.` lines and zero `[FAIL]` lines in the CI log, and this entry
  re-read only the two runs' conclusions. The Railway and Vercel times are the `success` statuses
  of their GitHub deployments for `c3646bd` (ids 6687634006 and 6687637617), posted by
  `railway-app[bot]` and `vercel[bot]`; no Railway CLI or dashboard was read. The merging session
  read the backend health endpoint at 03:47:39 with `uptime_s` 231, which dates the container to
  about 03:43:48, the deploy; this entry did not re-read it. Not observed: a scan whose ledger
  write fails before its deadline, so the row's new `incomplete/spend_unrecorded` pairing has not
  been seen in production. At the $0 cap no scan reaches a model call; these reads show only that
  nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #256 | `c3646bd` | 2026-09-27 03:43:49 | 03:43:28 | not triggered |

  **#257 (added 2026-09-28).** CI (run 36362819711, both Node jobs, `head=05c5792`) and the
  `secrets` workflow (run 36362819715) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: reach prefilter gate` lines (the gate #257
  added, once per Node job) and zero `[FAIL]` lines. The Railway and Vercel times are the
  `success` statuses of their GitHub deployments for `05c5792` (ids 6700009080 and 6700014361),
  posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or dashboard was read. At
  00:45:33 the backend answered `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":491}`,
  which dates the container to about 00:37:22, the deploy; the dashboard answered
  `{"status":"ok","db":"ok"}`. Not observed: any scan under the widened prefilters, so their
  effect on a real PR has not been seen in production. At the $0 cap no scan reaches a model
  call; these reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #257 | `05c5792` | 2026-09-28 00:37:24 | 00:36:51 | not triggered |

  **#258 (added 2026-09-28).** CI (run 36368062907, both Node jobs, `head=0101587`) and the
  `secrets` workflow (run 36368062903) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: forced-routing rehearsal` lines (the gate #258
  added, once per Node job) and zero `[FAIL]` lines, re-read by the filing entry. The Railway and
  Vercel times are the `success` statuses of their GitHub deployments for `0101587` (ids 6700851596
  and 6700857165), posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or dashboard was
  read. The merging session read the backend health endpoint at 02:05:34 with `uptime_s` 281,
  which dates the container to about 02:00:53, the deploy, and the dashboard's `{"status":"ok",
  "db":"ok"}` at 02:05:36. The filing entry re-read both on 2026-09-28: at 13:43:39Z the backend
  answered `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":42164}`, which dates the same
  container to 02:00:55, and the dashboard answered `{"status":"ok","db":"ok"}` at 13:43:41Z. Not
  observed: anything in production, because #258 changed nothing under `src/` outside
  `src/test/`. At the $0 cap no scan reaches a model call; these reads show only that nothing
  regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #258 | `0101587` | 2026-09-28 02:01:01 | 02:00:00 | not triggered |

  **#259 (added 2026-09-29).** CI (run 36501348886, both Node jobs, `head=9843ec8`) and the
  `secrets` workflow (run 36501348853) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal` lines and two `PASS:
  forced-routing rehearsal` lines (once per Node job) and zero `[FAIL]` lines. The Railway and
  Vercel times are the `success` statuses of their GitHub deployments for `9843ec8` (ids
  6723382574 and 6723390072), posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or
  dashboard was read. At 00:11:52 the backend answered `{"status":"ok","db":"ok","anthropic":"ok",
  "uptime_s":314}`, which dates the container to about 00:06:38, the deploy; the dashboard
  answered `{"status":"ok","db":"ok"}` at 00:11:53. Not observed: anything in production, because
  #259 changed nothing under `src/` outside `src/test/`. At the $0 cap no scan reaches a model
  call; these reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #259 | `9843ec8` | 2026-09-29 00:06:41 | 00:06:08 | not triggered |

  **#260 (added 2026-09-29).** CI (run 36646845769, both Node jobs, `head=ec7a97b`) and the
  `secrets` workflow (run 36646845756) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal` lines and two `PASS:
  forced-routing rehearsal` lines (once per Node job) and zero `[FAIL]` lines. The Railway and
  Vercel times are the `success` statuses of their GitHub deployments for `ec7a97b` (ids
  6748000050 and 6748012349), posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or
  dashboard was read. At 23:49:26 the backend answered `{"status":"ok","db":"ok","anthropic":"ok",
  "uptime_s":80}`, which dates the container to about 23:48:06, the deploy; the dashboard answered
  `{"status":"ok","db":"ok"}` at 23:49:28. Not observed: anything in production, because #260
  changed nothing under `src/` outside `src/test/`. At the $0 cap no scan reaches a model call;
  these reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #260 | `ec7a97b` | 2026-09-29 23:48:13 | 23:46:06 | not triggered |

  **#261 (added 2026-10-02).** CI (run 36652838103, both Node jobs, `head=0e51df0`) and the
  `secrets` workflow (run 36652838062) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal` lines and two `PASS:
  forced-routing rehearsal` lines (once per Node job) and zero `[FAIL]` lines. The Railway and
  Vercel times are the `success` statuses of their GitHub deployments for `0e51df0` (ids
  6748921009 and 6748927452), posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or
  dashboard was read. **The health reads are two days after the merge, not minutes:** on
  2026-10-02 at 09:18:11 the backend answered `{"status":"ok","db":"ok","anthropic":"ok",
  "uptime_s":202705}`, which dates the container to about 2026-09-30 00:59:46, the deploy, so no
  restart happened in between; the dashboard answered `{"status":"ok","db":"ok"}` at 09:18:12.
  Not observed: anything in production, because #261 changed nothing under `src/` outside
  `src/test/`. At the $0 cap no scan reaches a model call; these reads show only that nothing
  regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #261 | `0e51df0` | 2026-09-30 00:59:53 | 00:58:38 | not triggered |

  **#262 (added 2026-10-02).** CI (run 36999625689, both Node jobs, `head=4cedf0c`) and the
  `secrets` workflow (run 36999625803) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal` lines and two `PASS:
  forced-routing rehearsal` lines (once per Node job) and zero `[FAIL]` lines. The Railway and
  Vercel times are the `success` statuses of their GitHub deployments for `4cedf0c` (ids
  6807085654 and 6807096302), posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or
  dashboard was read. At 11:13:40 the backend answered `{"status":"ok","db":"ok","anthropic":"ok",
  "uptime_s":79}`, which dates the container to about 11:12:21, the deploy; the dashboard answered
  `{"status":"ok","db":"ok"}` at 11:13:41. CI on `main` was still running when the health reads
  were taken and concluded success afterwards. Not observed: anything in production, because #262
  changed nothing under `src/` outside `src/test/`. At the $0 cap no scan reaches a model call;
  these reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #262 | `4cedf0c` | 2026-10-02 11:12:27 | 11:12:03 | not triggered |

  **#263 (added 2026-10-02).** CI (run 37018549909, both Node jobs, `head=a81d621`) and the
  `secrets` workflow (run 37018549976) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal` lines and two `PASS:
  forced-routing rehearsal` lines (once per Node job) and zero `[FAIL]` lines. The Railway and
  Vercel times are the `success` statuses of their GitHub deployments for `a81d621` (ids
  6810440244 and 6810462968), posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or
  dashboard was read. At 14:18:24 the backend answered `{"status":"ok","db":"ok","anthropic":"ok",
  "uptime_s":179}`, which dates the container to about 14:15:25, the deploy; the dashboard answered
  `{"status":"ok","db":"ok"}` at 14:18:25. CI on `main` was still running at the health reads and
  concluded success afterwards. Not observed: anything in production, because #263 changed only
  files under `docs/`. At the $0 cap no scan reaches a model call; these reads show only that
  nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #263 | `a81d621` | 2026-10-02 14:15:32 | 14:16:13 | not triggered |

  **#264 (added 2026-10-03).** CI (run 37076338490, both Node jobs, `head=5302000`) and the
  `secrets` workflow (run 37076338479) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal` lines and two `PASS:
  forced-routing rehearsal` lines (once per Node job) and zero `[FAIL]` lines. The Railway and
  Vercel times are the `success` statuses of their GitHub deployments for `5302000` (ids
  6820150699 and 6820164048), posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or
  dashboard was read. At 23:13:24 the backend answered `{"status":"ok","db":"ok","anthropic":"ok",
  "uptime_s":72}`, which dates the container to about 23:12:12, the deploy; the dashboard answered
  `{"status":"ok","db":"ok"}` at 23:13:26. CI on `main` was still running at the health reads and
  concluded success afterwards. Not observed: anything in production, because #264 changed
  `.claude/settings.json`, `.gitignore` and the tracker only. These reads show only that nothing
  regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #264 | `5302000` | 2026-10-02 23:12:18 | 23:12:15 | not triggered |

  **#265 (added 2026-10-03).** CI (run 37082495557, both Node jobs, `head=a40a6a3`) and the
  `secrets` workflow (run 37082495562) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal` lines and two `PASS:
  forced-routing rehearsal` lines (once per Node job) and zero `[FAIL]` lines. The Railway and
  Vercel times are the `success` statuses of their GitHub deployments for `a40a6a3` (ids
  6821065876 and 6821073476), posted by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or
  dashboard was read. At 00:36:35 the backend answered `{"status":"ok","db":"ok","anthropic":"ok",
  "uptime_s":241}`, which dates the container to about 00:32:34, the deploy; the dashboard answered
  `{"status":"ok","db":"ok"}` at 00:36:36. Not observed: anything in production, because #265
  changed measurement documents and the tracker only. These reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #265 | `a40a6a3` | 2026-10-03 00:32:39 | 00:33:11 | not triggered |

  **#266 (added 2026-10-04).** CI (run 37173780209, both Node jobs, `head=5bc1bd8`) and the
  `secrets` workflow (run 37173780224) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal` and two `PASS: agentic-review rehearsal` lines (once per Node job) and zero `[FAIL]`
  lines. The Railway and Vercel times are the `success` statuses of their GitHub deployments for
  `5bc1bd8` (ids 6836302409 and 6836306828), posted by `railway-app[bot]` and `vercel[bot]`; no
  Railway CLI or dashboard was read. At 03:23:44 the backend answered
  `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":73}`, which dates the container to about
  03:22:31, the deploy; the dashboard answered `{"status":"ok","db":"ok"}` at 03:23:36. Not
  observed: anything in production, because #266 changed test tooling, measurement documents and
  the tracker only. These reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #266 | `5bc1bd8` | 2026-10-04 03:22:37 | 03:20:50 | not triggered |

  **#267 (added 2026-10-04).** CI (run 37177600109, both Node jobs, `head=aaa895e`) and the
  `secrets` workflow (run 37177600101) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal` and two `PASS: agentic-review rehearsal` lines (once per Node job) and zero `[FAIL]`
  lines. The Railway and Vercel times are the `success` statuses of their GitHub deployments for
  `aaa895e` (ids 6836888831 and 6836893606), posted by `railway-app[bot]` and `vercel[bot]`; no
  Railway CLI or dashboard was read. At 04:50:10 the backend answered
  `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":621}`, which dates the container to about
  04:39:49, the deploy; the dashboard answered `{"status":"ok","db":"ok"}` at 04:50:11. Not
  observed: anything in production, because #267 changed test tooling, measurement documents and
  the tracker only. These reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #267 | `aaa895e` | 2026-10-04 04:39:54 | 04:39:29 | not triggered |

  **#268 (added 2026-10-04).** CI (run 37181194965, both Node jobs, `head=5ca8768`) and the
  `secrets` workflow (run 37181194954) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal` and two `PASS: agentic-review rehearsal` lines (once per Node job) and zero `[FAIL]`
  lines. The Railway and Vercel times are the `success` statuses of their GitHub deployments for
  `5ca8768` (ids 6837448998 and 6837452703), posted by `railway-app[bot]` and `vercel[bot]`; no
  Railway CLI or dashboard was read. At 05:58:00 the backend answered
  `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":168}`, which dates the container to about
  05:55:12, the deploy; the dashboard answered `{"status":"ok","db":"ok"}` at 05:58:01. Not
  observed: anything in production, because #268 changed test tooling, measurement documents and
  the tracker only. These reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #268 | `5ca8768` | 2026-10-04 05:55:18 | 05:54:33 | not triggered |

  **#269 (added 2026-10-04).** CI (run 37182871908, both Node jobs, `head=8011c7d`) and the
  `secrets` workflow (run 37182871941) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal` and two `PASS: agentic-review rehearsal` lines (once per Node job) and zero `[FAIL]`
  lines. The Railway and Vercel times are the `success` statuses of their GitHub deployments for
  `8011c7d` (ids 6837714848 and 6837719943), posted by `railway-app[bot]` and `vercel[bot]`; no
  Railway CLI or dashboard was read. GitHub Pages WAS triggered this time, because #269 changed
  `landing/index.html`: run 37182871906 and deployment 6837714690 both `success`. At 22:17:00 the
  dashboard answered `{"status":"ok","db":"ok"}`. **The backend was NOT read by this entry:** no
  tracked artifact, workflow or local note names the Railway hostname the earlier entries read, and
  `https://api.fixor.dev/health` (the host the README gives for the API) answered HTTP 404 with a
  Vercel `DEPLOYMENT_NOT_FOUND` body at 22:16:59, as did `/`, `/api/health` and `/healthz`. That is
  an observation for the owner, not a verdict on the deploy: either the public API host is not the
  backend's host, or the public host is dark; which one is not known from here. Observed in
  production: the landing's new headline, through the Pages run. Nothing else in #269 reaches
  production. These reads show only that the dashboard did not regress.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #269 | `8011c7d` | 2026-10-04 06:28:56 | 06:28:28 | 06:28:11 (run 37182871906) |

  **#270 (added 2026-10-05).** CI (run 37244107797, both Node jobs, `head=ea2b379`) and the
  `secrets` workflow (run 37244107843) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal` and two `PASS: agentic-review rehearsal` lines (once per Node job) and zero `[FAIL]`
  lines. The Railway and Vercel times are the `success` statuses of their GitHub deployments for
  `ea2b379` (ids 6848290732 and 6848296850), posted by `railway-app[bot]` and `vercel[bot]`; no
  Railway CLI or dashboard was read. At 23:42:25 the backend answered
  `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":569}`, which dates the container to about
  23:32:56, the deploy; the dashboard answered `{"status":"ok","db":"ok"}` at 23:42:35. Not
  observed: anything in production, because #270 changed measurement documents and the tracker
  only. These reads show only that nothing regressed.

  **Correction to the #269 entry above, and the finding it led to.** The backend host is
  `fixor-production.up.railway.app`; it is named in the tree only in the PDF footer of
  `src/services/pdf-report.service.ts`, which is how this entry found it. The #269 entry said the
  README gives `api.fixor.dev`; it does not. That host appears only in
  `docs/mintlify/api-reference.mdx` (two `curl` examples for `POST /api/v1/scan`, added by `90edc71`
  on 2026-04-27) and nowhere in `src/`, `apps/`, the dashboard's configuration or any workflow.
  Read on 2026-10-04 and 2026-10-05, changing nothing: `api.fixor.dev` and `app.fixor.dev` resolve
  to the same Cloudflare-proxied addresses; `app.fixor.dev` reaches Vercel and answers; every path
  on `api.fixor.dev` answers HTTP 404 with Vercel's `DEPLOYMENT_NOT_FOUND`, so its DNS points at
  Vercel and no Vercel project claims the host. The backend's own host answers `/health` 200 and
  routes `POST /api/v1/scan` (`webhook-server.ts`; a GET is 404 by design). **What depends on it:**
  only a customer following the API reference page. The GitHub App's webhook URL is not readable
  from here (owner's rule: never load the App's key or delivery log), but the App's scan path was
  observed live on 2026-09-25 and the backend is healthy, so the webhook does not point at the dark
  host. The dashboard calls no backend URL at all. **Nothing in the scan pipeline is broken; the
  documented API host is dark.** Two fixes, the owner's choice, neither made here: (a) docs-only,
  zero risk: change the two `curl` lines to the Railway host, which the PDF footer already
  publishes; (b) provider-side: add `api.fixor.dev` as a custom domain on the Railway service and
  point its Cloudflare record at Railway's CNAME target. (b) is reversible and does not touch the
  webhook path, but it exposes the webhook server under a second host, so it should be done
  only if a branded API host is wanted; until then (a) stops the page from sending customers to a
  404.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #270 | `ea2b379` | 2026-10-04 23:33:02 | 23:32:51 | not triggered |

  **#271 (added 2026-10-05).** CI (run 37246736313, both Node jobs, `head=da451c9`) and the
  `secrets` workflow (run 37246736354) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal` and two `PASS: agentic-review rehearsal` lines (once per Node job) and zero `[FAIL]`
  lines. The Railway and Vercel times are the `success` statuses of their GitHub deployments for
  `da451c9` (ids 6848695896 and 6848702432), posted by `railway-app[bot]` and `vercel[bot]`; no
  Railway CLI or dashboard was read. At 00:32:46 the backend at its Railway host answered
  `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":1077}`, which dates the container to about
  00:14:49, the deploy; the dashboard answered `{"status":"ok","db":"ok"}` at 00:32:47. Not
  observed: anything in production, because #271 changed measurement documents and the tracker
  only. These reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #271 | `da451c9` | 2026-10-05 00:14:55 | 00:15:20 | not triggered |

  **#272 (added 2026-10-05).** CI (run 37249322633, both Node jobs, `head=0f63029`) and the
  `secrets` workflow (run 37249322712) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal`, two `PASS: agentic-review rehearsal` and, new with this merge, two `PASS: route-map
  rehearsal` lines (once per Node job) and zero `[FAIL]` lines. The Railway and Vercel times are the
  `success` statuses of their GitHub deployments for `0f63029` (ids 6849093639 and 6849098930), posted
  by `railway-app[bot]` and `vercel[bot]`; no Railway CLI or dashboard was read. At 01:04:11 the
  backend at its Railway host answered `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":523}`,
  which dates the container to about 00:55:28, the deploy; the dashboard answered
  `{"status":"ok","db":"ok"}` at 01:04:12. Not observed: anything in production, because #272 changed
  test tooling, a fixture, measurement documents, the API reference page and the tracker only. The
  API reference page is published by the Mintlify site, which no workflow here deploys; whether the
  live docs show the new host was not read. These reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #272 | `0f63029` | 2026-10-05 00:55:35 | 00:55:14 | not triggered |

  **#273 (added 2026-10-05).** CI (run 37251914766, both Node jobs, `head=4e1182e`) and the
  `secrets` workflow (run 37251914811) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal`, two `PASS: agentic-review rehearsal` and two `PASS: route-map rehearsal` lines (once per
  Node job) and zero `[FAIL]` lines. The Railway and Vercel times are the `success` statuses of their
  GitHub deployments for `4e1182e` (ids 6849515093 and 6849521641), posted by `railway-app[bot]` and
  `vercel[bot]`; no Railway CLI or dashboard was read. At 01:43:02 the backend at its Railway host
  answered `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":535}`, which dates the container to
  about 01:34:07, the deploy; the dashboard answered `{"status":"ok","db":"ok"}` at 01:43:04. Not
  observed: anything in production, because #273 changed measurement documents and the tracker only.
  These reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #273 | `4e1182e` | 2026-10-05 01:34:14 | 01:34:38 | not triggered |

  **#274 (added 2026-11-02).** CI (run 37256609517, both Node jobs, `head=ec40a71`) and the
  `secrets` workflow (run 37256609518) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal`, two `PASS: agentic-review rehearsal` and two `PASS: route-map rehearsal` lines (once per
  Node job) and zero `[FAIL]` lines. The Railway and Vercel times are the `success` statuses of their
  GitHub deployments for `ec40a71` (ids 6850266851 and 6850273654), posted by `railway-app[bot]` and
  `vercel[bot]`; no Railway CLI or dashboard was read. Read when filed, on 2026-11-02 at 14:28:15Z,
  the backend at its Railway host answered `{"status":"ok","db":"ok","anthropic":"ok","uptime_s":2461285}`,
  which dates the container to about 2026-10-05 02:46:50, this deploy, and shows no restart since; the
  dashboard answered `{"status":"ok","db":"ok"}` in the same read. Not observed: anything in
  production, because #274 changed the tracker only. These reads show only that nothing regressed.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #274 | `ec40a71` | 2026-10-05 02:45:17 | 02:45:36 | not triggered |

  **#275 (added 2026-11-29).** CI (run 41473896402, both Node jobs, `head=31237e4`) and the
  `secrets` workflow (run 41473896365) concluded success on the merge commit; the CI log carries
  twenty-four `witness: PASS.` lines, two `PASS: proxy-judge rehearsal`, two `PASS: forced-routing
  rehearsal`, two `PASS: agentic-review rehearsal` and two `PASS: route-map rehearsal` lines and zero
  `[FAIL]` lines. The Railway and Vercel times are the `success` statuses of their GitHub deployments
  for `31237e4` (ids 7496367402 and 7496380941), posted by `railway-app[bot]` and `vercel[bot]`; no
  Railway CLI or dashboard was read. The Railway deployment went `inactive` at 2026-11-04 03:57:37,
  replaced by #276's. **No health read was made when filed**: the backend health payload reports an
  `anthropic` field, and this entry was made under a no-model-call rule, so it did not call an
  endpoint whose behaviour toward the model provider it had not read. Not observed: anything in
  production, because #275 changed `.gitignore` and the tracker only.

  | PR | squash | Railway `amusing-trust / production` | Vercel Production | GitHub Pages |
  |---|---|---|---|---|
  | #275 | `31237e4` | 2026-11-02 15:42:01 | 15:41:02 | not triggered |

  **LIVE AT $0 FOR #249, #250 AND #251 TOGETHER (2026-09-25, read by this entry).** Empty commit
  `4417fa0` (built with `git commit-tree` on the parent's tree `08b866fe`; zero files) was pushed as
  a plain fast-forward to trial PR #1 (`trial/auth-route`, `2f9e67a..4417fa0`) at 23:15:41Z.
  Fixor's comment 5789699725 (`fixor-security[bot]`) was edited in place at 23:15:44Z, three seconds
  later, to name `4417fa0` and to read: "This installation has hit its $0.00 monthly cap (spent
  $5.04 this month)", then "This installation's cap is $0, so scans stay paused until the cap is
  raised." and "To raise the cap, contact the Fixor operator. The current cap is shown on your
  dashboard's billing page." The old "Scans resume automatically next month." and the env-variable
  line are gone. Spend unchanged at $5.04; PR #1 still has exactly two comments, and the owner's
  planted marker comment 5789704598 is unedited (last updated 2026-09-23T05:41:07Z). What this shows
  of each PR: #249's $0-cap wording is live; #250 and #251 did not break the refusal path (the
  installation has an org row, so #250's provisioning branch was not exercised, and one delivery
  exercises no queue ordering or concurrency). No model call was possible: the cap is $0 and the
  commit carries no diff.

- **THE OWNER'S INSTALLATION CAP IS $0, WITNESSED IN PRODUCTION (2026-09-24).** As reported by the
  owner, not read by this entry: `orgs.monthly_cap_usd` for installation 127676992 was set from 5 to
  0 by one guarded `UPDATE`, which returned one row, and `FIXOR_BUDGET_EXEMPT_INSTALLATIONS` in
  Railway is empty. Read by this entry: empty commit `21948c4` ("trial: zero cap check") was pushed to
  trial PR #1 at 11:17:09Z, and the Fixor comment (id 5789699725, `fixor-security[bot]`) was edited in
  place at 11:17:13Z to name that commit and read "This installation has hit its $0.00 monthly cap
  (spent $5.04 this month)"; before, it read $5.00. Spend is unchanged at $5.04, and PR #1 still has two
  comments. Why 0 and not a lower positive cap: `checkBudget` refuses when `monthlySpend >= cap`, so 0
  refuses before any model call even with nothing recorded, which no positive cap does while a failed
  ledger write goes unseen. The month resets on 2026-10-01 (UTC), and with this cap nothing scans. **Two
  sentences in that comment are now wrong** (queued under item 10 below): "Scans resume automatically
  next month" is false at a $0 cap, and "set `FIXOR_MONTHLY_CAP_USD`" is wrong wherever an org row
  exists, because the org's cap overrides that variable.

- **SCAN_RUNS WRITER (#241) VERIFIED IN PRODUCTION AT $0 (2026-09-24).** An empty commit, `688ef43`
  (2026-09-24 00:50:36Z, zero files), was pushed to trial PR #1 in
  `tornidomaroc-web/fixor-trial-2026-09-23`. The Fixor comment on that PR (id 5789699725, by
  `fixor-security[bot]`, created 2026-09-23 05:40:32Z) was edited in place at 00:50:42Z, read back
  from the GitHub API. **As reported by the owner from the database, not read by this entry:** one
  `scan_runs` row for that PR, status `skipped`, the budget message, a GUID `delivery_id`, cost
  `0.000000`, finished; zero `cost_ledger` rows linked to any scan; spend unchanged at $5.04 of the
  $5.00 cap. The installation was over its cap, so no scan ran: this proves the row is written and
  the delivery id recorded, not the paths that write `completed`, `failed` or a non-zero cost.

- **PRODUCTION SCHEMA DRIFT FOUND AND REPAIRED (2026-09-23; as reported by the owner, not read by
  this entry).** Production's migration table (`drizzle.__drizzle_migrations`) held only 0000 and
  0001. Migrations 0003 to 0006 had been applied by hand, with no rows recorded. 0002, which creates
  `api_tokens`, had never been applied. One guarded `DO` block applied 0002 and 0007, recorded rows
  for 0002 to 0007, and post-checks matched; the table now holds 8 rows ending at `created_at`
  1790199009381, which equals the `when` of `0007_black_falcon` in `meta/_journal.json`.
  **Correction to how this was first stated:** API tokens were never "broken since April"; they
  never worked in production at all. 0002 was added on 2026-04-26 (`99bf31b`, "API tokens + POST
  /api/v1/scan + rate limiter") and never reached the production database, so every path that
  reads `api_tokens` (`api-tokens.service.ts`: `POST /api/v1/scan` in `webhook-server.ts`, and the
  `create-api-token` script) could only fail there until 2026-09-23. No dashboard page creates a
  token. Rule that follows: see "SCHEMA CHANGES REACH PRODUCTION ONLY THROUGH THE DRIZZLE MIGRATOR"
  under "How we work".

- **THE PRODUCTION DATABASE IS SHARED WITH ANOTHER PROJECT (recorded 2026-09-24; as reported by the
  owner).** The same Neon database holds six CKSE tables (`alembic_version`, `block`, `page`,
  `projection_state`, `source`, `suppression_audit`) under the same single owner role as Fixor. Risks:
  an Alembic `--autogenerate` run by CKSE without a table filter would emit `DROP TABLE` for every
  Fixor table; `drizzle.config.ts` has no `tablesFilter`, so a `drizzle-kit push` or introspection
  from Fixor sees CKSE's tables as its own (the repo has no `db:push` script; `db:migrate` runs only
  Fixor's own SQL); a point-in-time restore for one project rolls back the other; and one credential
  reaches both. Queued below as item 4.

- **`neondb_owner` PASSWORD RESET (2026-09-23; as reported by the owner).** The password was exposed
  in a chat, then reset, and `DATABASE_URL` was replaced in Railway and Vercel. The dashboard's
  `/api/health` read `{"status":"ok","db":"ok"}` on 2026-09-24 at 09:15Z; the backend's health
  endpoint is as reported. **If CKSE connects to this database, it still carries the old password
  and is failing to connect.** No value is recorded here.

- **DASHBOARD SIGN-IN RESTORED (2026-09-24).** Clerk sign-in with GitHub failed with
  `internal_clerk_error` after GitHub's callback (attempt `sia_3JleIAU9bPMh4TW2AyHN77TXf9T`), and
  the page showed "Unable to complete action at this time." Clerk's custom GitHub credentials are the
  **Fixor Security GitHub App** (client id `Iv23liR7sxK4OAP1FMAx`, which GitHub's own sign-in page
  names as "Fixor Security"), not a GitHub OAuth App as Clerk's guide assumes. The App's account
  permission "Email addresses" was `No access`. For a GitHub App, GitHub ignores the requested OAuth
  scopes (`user:email read:user`) and grants email access only through that permission. **Setting
  it to `Read-only` fixed sign-in, as reported by the owner:** the dashboard now shows the
  installation, spend $5.04 of $5.00, and two `skipped` rows (fixor-trial-2026-09-23 #1 and
  knowflow #194). The client id is correct for the dashboard: `/user/installations` accepts only a
  GitHub App user token, and an ordinary token gets 403 "You must authenticate with an access token
  authorized to a GitHub App" (read 2026-09-24). **When it broke is inferred, not recorded:** the
  browser's Clerk client was created 2026-04-28 00:49:52Z, and `0b2ee40` (01:59Z the same night)
  logged token details that exist only for a signed-in user, so sign-in very probably worked then.
  Nothing records sign-in working since. **Correction to how the filter result was first stated:**
  the two rows show the per-repository filter ADMITS private repositories the user can access. They
  do not show that it EXCLUDES one the user cannot see; only the keyless witness in
  `test-scan-runs.ts` exercises exclusion, and production has not.

- **OWED AND UNVERIFIED: FOUR RECORDS NAMED IN THE 2026-09-20 HANDOFF THAT NO AVAILABLE EVIDENCE
  GROUNDS.** The handoff lists five records owed from earlier sessions, and says the session that
  wrote it did not verify them. The fifth, the deploys for #224, #227 and #228, is filed above from
  GitHub's deployment records. The other four are recorded here as owed, not filed, because nothing
  readable grounds them:
  1. "the fourth confirmation row for merge #229 (red, with the match-head-commit marker)". What can
     be grounded is in the register: #229's squash, its tree equality computed afterwards, and its
     surviving local ref. Whether `--match-head-commit` was used, and what "fourth confirmation"
     counts, is recorded nowhere readable.
  2. "the seventh settled prediction with its timings". No register of settled predictions was found
     in the repository.
  3. "the `git check-ignore` tool-defect entry". The only mention in this file is a parenthesis in the
     R12 retraction under Priority 1c; the defect has no entry of its own.
  4. "the one-byte difference in the phrase «بايتاً بايتاً»". Not found in the repository.

  Whoever holds the evidence should file them; they are not reconstructed here.

- **LEDGER WRITE FAILS CLOSED, MERGED (#243, squash `35aca9b`, 2026-09-24).** Pre-public item 2.
  A failed `cost_ledger` write now marks the scan's async-local store (`markLedgerWriteFailed` in
  `lib/cost-context.ts`) and every later model call in that scan refuses; the row finishes
  `incomplete` / `spend_unrecorded`, and a database write that fails before the first model call
  refuses the scan outright (`spend_unrecordable`). Keyless witness `test-ledger-fail-closed.ts`, in
  `test:ci`. Not proven: the path has not fired in production.

- **SETTINGS AND BILLING ACCESS CONTROL, MERGED (#244, squash `e83cae7`, 2026-09-24).** Pre-public
  item 3. Rule in `apps/dashboard/src/lib/org-access.ts`: anyone GitHub lists the installation to
  can see the org and its scan history; only the installation's owner (a personal account by
  `GET /user` id, or an active organization owner by `GET /user/memberships/orgs/{org}`) can change
  settings, read the Slack webhook URL, reach checkout and the Paddle portal, see spend and the
  cap, or be stamped as `installer_email`. Every GitHub error is a viewer. Keyless witness
  `test-org-access.ts`, in `test:ci`: 15 failures against `main`'s dashboard source before the fix.
  Two corrections to item 3 as filed: the settings PATCH never could change the cap (only the
  Paddle webhook writes `monthly_cap_usd`), and nothing in `src/` reads `slack_webhook_url`, so
  the live exposure was reading the stored URL, not redirecting findings. **Organization
  installations have no administrator until the App requests the `Members: read` organization
  permission**, which it does not today; the one live installation is on a personal account. The
  owner path was verified in production by the owner (as reported, 2026-09-25): the settings form
  and the spend rendered for the owner's own org.

### IN REVIEW (open PR, awaiting merge command - NOT merged, NOT done)

- None. No open tracker PR is awaiting the merge command. (Stage-3 step 3 merged as PR #121;
  see the DONE entry "F-004 stage 3 step 3 MERGED, NOT YET RUN".)

  **Convention, so a later session does not "fix" this section into a lie.** A tracker PR does
  NOT list ITSELF here while it is open. Such a row would be accurate only until the merge
  command and false on `main` forever after, since the text freezes at merge while the status it
  asserts does not. Leaving "None." is stale only transiently and heals itself on merge, which is
  the strictly smaller error. Settled by precedent, not preference: PR #122 wrote this very line
  while it was itself open and awaiting the merge command.

---

## NOT-DONE / DEFERRED (ordered worklist)

### Pre-public queue (before the Fixor Security App is made public; ordered 2026-09-24)

F-004 below gates the READY verdict; this queue gates letting strangers install the App. They are
independent. Order: money first, then who can change what, then losing data, then correctness a
stranger would notice, then public copy, and making the App public last. Items marked "as reported"
were stated by the owner and not read by the entry that filed them.

1. **The owner's own installation cap before 2026-10-01 (owner's decision; money).** The monthly
   window is the UTC calendar month (`startOfMonthUtc` in `cost-store.ts`), so on 2026-10-01 the
   installation drops from $5.04 of $5.00 to $0 spent, and every scan-eligible push to knowflow and
   the trial repository scans with paid model calls, with no command. Any October trial needs the
   cap set first. Money needs the owner's approval.
2. **Ledger write fails closed.** DONE in #243 (`35aca9b`, 2026-09-24); see the DONE entry
   "LEDGER WRITE FAILS CLOSED, MERGED". Item 1's cap is a ceiling again.
2a. **The webhook handler's no-installation branch runs unpriced and uncapped** (found 2026-09-24).
   When a `pull_request` delivery carries no installation, `pr-webhook-handler.ts` runs the scan with
   no budget check and no ledger. A GitHub App delivery always carries one, so it is reachable only by
   a repository webhook configured with Fixor's webhook secret, or a local demo. Refuse it, or require
   an explicit demo flag.
3. **Settings and billing access control.** DONE in #244 (`e83cae7`, 2026-09-24); see the DONE
   entry "SETTINGS AND BILLING ACCESS CONTROL, MERGED", which also corrects two claims this item
   made. Open residue: the App must request `Members: read` before an organization installs.
4. **CKSE to its own database and role, then a drizzle `tablesFilter`.** See the DONE entry "THE
   PRODUCTION DATABASE IS SHARED WITH ANOTHER PROJECT". **Do it before CKSE is reconnected**: its
   connection still carries the old password (as reported), and giving it the new owner password
   would re-open the shared-credential and `DROP TABLE` risks the move removes. **Designed
   2026-09-25 in `docs/CKSE-SEPARATION.md`, an INTERNAL document**: gitignored under the
   internal-docs block and never published, because it names the database's role, hosting plan and
   write limits; it exists only in the owner's checkout. It lays out eight Neon steps in order with
   the meaning of each result, $0 with a size check first, and two paths (fresh schema, or a
   `dblink` copy through a throwaway role so no standing password is typed into the SQL editor).
   The `tablesFilter` is in `drizzle.config.ts`, landed in #252, witnessed by
   `test-drizzle-config-filter.ts`; it changes nothing about `db:migrate`, which never reads that
   file. The Neon steps themselves are owner actions and have not been run.
5. **Acknowledge-then-scan**, with the agreed retry rules (at-least-once; re-run an unfinished row
   once at startup; on a second failure post the "did not scan" notice) and a sweeper for stale
   `pending` and `running` rows. #241 writes the row this builds on. **DONE in #248** (`d694fd1`,
   2026-09-25); see its deploy entry for the $0 live check of the same day. Residuals: 5a, 5c, 5d.
5a. **Railway gives the old deployment 0 seconds after SIGTERM** (Railway's deployment reference,
   read 2026-09-25: "By default, it is given 0 seconds to gracefully shutdown before being forcefully
   stopped with a SIGKILL"), and `railway.json` sets no `RAILWAY_DEPLOYMENT_DRAINING_SECONDS`. So
   every deploy kills in-flight scans outright and the shutdown drain never gets to run; the
   sweeper then re-runs each killed row once, ten minutes into the new process, and a `running` row
   is charged a second time (bounded by the cap). Owner action, $0: set the service variable
   `RAILWAY_DEPLOYMENT_DRAINING_SECONDS=150` in the Railway dashboard, matching the drain timeout in
   `webhook-server.ts`. Read the variable back before relying on the drain.
5b. **No cap on concurrent scans, and the budget check races.** Each accepted delivery runs at once
   in its own task, and `checkBudget` reads the ledger before any of them has spent, so N deliveries
   arriving together can overshoot a positive cap by up to N scans. The same was true before
   acknowledge-then-scan (the HTTP server ran concurrent synchronous scans). Harmless at a $0 cap:
   every scan is refused before the diff fetch. Fix before a positive cap or a second installation:
   a per-installation serial queue, or reserving an estimate against the cap before the first
   model call. **DONE in #251** (`a96cb5e`, 2026-09-25): `src/lib/scan-queue.ts` runs one scan at a
   time per installation and at most three at once per process; the webhook handler and
   `POST /api/v1/scan` share it, with the budget read inside the queued task. The same PR gives the
   provisioning of a missing org the budget read's timeout. Two residuals follow as 5c and 5d.
5c. **`POST /api/v1/scan` has no deadline inside its queued task (found 2026-09-25, #251 review).**
   The webhook path races its scan against `DEFAULT_SCAN_DEADLINE_MS`; the API path awaits
   `runWorkflow` with no bound, so a hung API scan holds its installation's chain and one of the three
   global slots until the process restarts, and every later scan for that installation waits behind
   it. Fix: race the queued task against the same deadline the handler uses, refuse with a 504-style
   body, and witness it with a workflow that never settles. **Why it does not block now:** API tokens
   are issued by the operator on request (item 10), and this file records no token issued to anyone
   but the owner (not read from the `api_tokens` table); with
   one installation at a $0 cap, `checkBudget` refuses inside the task before `runWorkflow` is ever
   called, so no API scan can reach the unbounded step. It blocks issuing a token to a stranger.
   **DONE in #253** (`8b5f421`, 2026-09-26): `POST /api/v1/scan` runs under the webhook's
   `DEFAULT_SCAN_DEADLINE_MS` (now in `src/lib/scan-deadline.ts`), counted from when its queued work
   starts, and answers 504 `scan_timed_out` with `ran: true` at the deadline. An API scan has no
   `scan_runs` row, so the timeout is recorded only in the log and Sentry. Witnessed by sections D, E
   and H of `test-scan-deadline.ts`; D's workflow settles after its deadline, so the API path's grace
   release (a workflow that never settles) is not witnessed there (5e). Who gets a token is still
   item 10. **Section K of the same witness covers the grace release since 5e's branch (2026-09-27).**
5d. **The webhook deadline frees the queue slot while the scan may still run (found 2026-09-25,
   #251 review).** The queued task is `Promise.race([scan, deadline])`; when the deadline fires the
   task resolves, the slot is released, and `scanDelivery` can keep running in the background. So
   real concurrent work can exceed `MAX_CONCURRENT_SCANS`, and a late scan's model calls can overlap
   the next scan for the same installation, which weakens 5b's per-installation ordering for that
   pair. Spend stays ledgered and capped by `checkBudget` on the next read. Fix: carry an
   `AbortSignal` from the deadline into the workflow and hold the slot until the scan has actually
   settled (or its abort has landed), witnessed by a scan that ignores its deadline. **Why it does
   not block now:** at a $0 cap every scan is refused before the diff fetch, so nothing runs long
   enough to meet the deadline; with one installation there is no second tenant to crowd. It blocks
   a positive cap or a second installation.
   **DONE in #253** (`8b5f421`, 2026-09-26), by a different mechanism from the fix proposed above: no
   `AbortSignal` reaches the workflow. At the deadline the caller is answered, the webhook row (when
   one was written) is closed `failed/timed_out`, and the scan's cost context is marked cancelled, so
   `callClaude` refuses, before the transport and with reason `scan_cancelled`, every call and every
   retry that would START after the deadline. **No model call starts after the deadline; this is not
   zero spend after it.** A call already in flight at the deadline is not aborted: it completes, is
   billed, and is written to the ledger, so the budget caps count it (unless that write fails, which
   trips #243's fail-closed guard). **The scan row records none of a timed-out scan's spend, before
   or after the deadline:** the row is closed through `emptyOutcome`, which writes `cost_usd` 0. That
   is older than #253 and unchanged by it; for a timed-out scan the ledger is the only spend record.
   **Changed by 5e (v) on 2026-09-27, owner's decision: the row now records the spend up to the
   deadline; a call in flight at the deadline is still in the ledger only. The wording in 5e is the
   one that binds.** The queue slot is held until the scan settles, bounded by a
   grace (default: the deadline again, ten minutes; no production caller overrides it); when the
   grace runs out the slot is released with a Sentry error and the task runs on, unable to start a
   model call. Per-call timeouts are at most 60 s (`config/models.ts`), so under the defaults no call
   from before the deadline is still in flight when the slot is released. GitHub fetches are still
   not abortable. Witnessed by sections A, B, C, F and G of `test-scan-deadline.ts`; G is structural,
   read from the handler's source. Follow-up owed: 5e.
5e. **Follow-up owed on #253 (found 2026-09-26, #253 review; extended 2026-09-27).** (i) Two code
   comments misstate the spend (5d). `src/lib/scan-deadline.ts` says "Spend after the deadline is
   therefore zero, which is what the row's `timed_out` outcome records"; a call in flight at the
   deadline completes and is billed, and the row records $0 for the whole scan. `callClaude`'s
   comment in `anthropic-client.ts` says the row is "closed as timed_out with the spend so far"; it
   is closed with `cost_usd` 0. Correct both. (ii) The `dae7dad` fix is unwitnessed: no section
   runs a grace of zero. Mutation, 2026-09-27, at `8b5f421`: with the `value === undefined` branch
   in `withScanDeadline` deleted, `npm test` exits 0 with zero `[FAIL]` lines. The branch is
   unreachable under the default grace. (iii) The retry-path refusal is unwitnessed; section F
   covers only the first attempt. Mutation, same day and SHA: with `attempt > 0 && scanCancelled()`
   deleted from `anthropic-client.ts`, `npm test` exits 0 with zero `[FAIL]` lines. (iv) The API
   path's grace release is unwitnessed (5c); section B covers it on the webhook path through the
   same `holdSlotUntilSettled`. Not verified by mutation. (v) **Owner's decision, not a defect
   fix:** whether a `timed_out` row should carry the scan's spend so far (`run.spend.usd` at the
   deadline) instead of 0. Today the row reads $0 for a scan that may have spent, so row-based spend
   reporting under-counts, while the ledger and the caps do not. **Why it does not block now:** the
   code refuses and holds slots as 5d says; the ledger carries the spend; at a $0 cap no scan reaches
   a model call. One PR, before a positive cap or a second installation.
   **DONE on branch `fix/timed-out-row-spend` (2026-09-27; PR in review, so by this file's own rule
   the item is in review, not done, until its squash lands; the merge entry owes the SHA).**
   **(v), decided by the owner on 2026-09-27:** a scan closed as `timed_out` records in its row the
   model spend incurred up to the deadline, not $0; the caps keep reading the ledger and are
   unchanged. Implemented in `onDeadline` (`pr-webhook-handler.ts`): the row's `cost_usd` is
   `run.spend.usd` at the deadline, the accumulator `addScanSpend` feeds beside every ledger write
   in `callClaude`, so the row and the ledger carry the same figure for every call finished by the
   deadline. **A call still in flight at the deadline is not in the row.** It is neither cancelled
   nor waited for: it completes later, is billed, and reaches the ledger and the caps; the row was
   final at the deadline (write-once `finishOnce`), so for that call the ledger is the only record,
   and the ledger's total for the scan exceeds the row's by exactly the in-flight calls. No double
   counting: `checkBudget` and the dashboard's monthly total sum `cost_ledger` only, and nothing sums
   `scan_runs.cost_usd`; the per-scan cost the dashboard shows for a timed-out scan moves from $0 to
   the spend up to the deadline. No schema change. API scans have no row and are unchanged. (i) Both
   comments corrected. (ii), (iii) and (v) are witnessed by sections I, J and L of
   `test-scan-deadline.ts`, and (iv) by section K (twelve sections, all in `test:ci`; K exercises
   the same `holdSlotUntilSettled` as B and has no single line to mutate). **Mutation evidence,
   2026-09-27, on the branch, each run exiting 1 and the intact tree exiting 0:** with the
   `value === undefined` branch deleted, section I fails twice (the unit call resolves
   `[false,false]`; `runApiScan` throws `Cannot use 'in' operator to search for 'refusal' in
   undefined`); with `attempt > 0 && scanCancelled()` deleted, section J fails (`http_error` after
   every retry reached the transport); with `onDeadline` reverted to `emptyOutcome`, which is
   `main`'s behaviour at `a007897`, section L fails twice (row `cost_usd` `0.000000`, expected
   `0.004500`, the one ledgered call).
   **DONE in #255** (`0bec0b1`, 2026-09-27). **Qualification, 2026-09-27:** the two sentences above
   that the row and the ledger "carry the same figure for every call finished by the deadline" and
   that the ledger's total "exceeds the row's by exactly the in-flight calls" hold only while every
   ledger write in the scan succeeds. `addScanSpend` runs before the ledger write, so a call whose
   write fails is in the row's `cost_usd` and not in the ledger; the row can then exceed the ledger.
   That case is 5f.
5f. **A ledger write fails during a scan, then the deadline fires (found 2026-09-27, #255 review;
   owner's decision 2026-09-27).** Before this item the row read `failed/timed_out`, because
   `run.spendUnrecorded` is set only when the workflow returns, which a scan past its deadline may
   never do, so the deadline never saw the failure. **Decision:** the row must say the more serious
   truth: `incomplete/spend_unrecorded`, the same pairing `scannedOutcome` writes when the workflow
   does return after a failed write. The ledger, the caps and #243's fail-closed guard are unchanged.
   **DONE in #256 (`c3646bd`, merged 2026-09-27 03:42:53Z; the branch was
   `fix/spend-unrecorded-at-deadline`, and the sentence this replaces said "in review" until the
   squash landed).**
   `onDeadline` (`pr-webhook-handler.ts`) reads `ledgerWriteFailed` from the workflow's cost
   context, which `callClaude` marks the moment a write fails, and keeps `run.spendUnrecorded` as a
   second source for a workflow that has returned. **What `cost_usd` holds:** `run.spend.usd` at the
   deadline, exactly as for a `timed_out` row (5e), so it INCLUDES the call whose ledger write
   failed. The row therefore claims spend the ledger lacks, by exactly the failed write(s); that is
   the existing convention for every `spend_unrecorded` row ("its `cost_usd` still counts the
   unrecorded calls"), and the caps under-see that spend, which is #243's recorded residual, not a
   new one. **The reverse ordering, ruled 2026-09-27, no change made:** the deadline fires first, and
   an in-flight call's ledger write fails afterwards. The row is already final (`finishOnce` is
   write-once, and the sweeper relies on a finished row), so it stays `failed/timed_out` with the
   spend up to the deadline; that call is in neither record, and its only trace is #243's Sentry
   event and log line (`recordCost failed`, `fixor.spend_guard: tripped`). Reopening a finished row
   was rejected: it would break the write-once invariant the sweeper and #248's retry rules rest on.
   **What the row no longer says:** the timeout. The deadline's own Sentry event ("scan deadline
   exceeded") and log line still fire before the row is closed, so the timeout is visible there and
   nowhere on the row; `status` and `code` are `text` columns, so a combined code would need no
   migration if the owner ever wants one. Consumers checked: the dashboard's status pill styles
   `incomplete`, and the row's `error_message` is `SCAN_RUN_MESSAGES.spend_unrecorded`; the sweeper
   lists only unfinished rows; nothing branches on `timed_out`. **Witnessed by section M of
   `test-scan-deadline.ts`** (thirteen sections, in `test:ci`, keyless): one priced call whose
   ledger write throws, every later call held or refused, the post-scan budget re-read never
   settling, deadline 1.5 s. The run's own log shows the workflow had not returned at the deadline
   (one budget read, two calls held), so the cost-context read is what decided the code. **Mutation
   evidence, 2026-09-27, on the branch, each run exiting 1 and the intact tree exiting 0:** with
   `onDeadline` reverted to unconditional `timed_out` (`main`'s behaviour at `0bec0b1`), M fails
   (`["failed","timed_out",1]`); with the cost-context read dropped so only `run.spendUnrecorded` is
   consulted, M fails the same way. **Note for the monthly digest:** `renderMonthlyDigestEmail`
   (`apps/dashboard/src/lib/email-templates.ts`) has no caller yet; when it is wired up, its
   "Anthropic spend" line must be summed from `cost_ledger`, never from `scan_runs.cost_usd`, which
   for `spend_unrecorded` rows exceeds the ledger and for `timed_out` rows omits in-flight calls.
6. **`SENTRY_DSN` in Railway: read whether it is set.** CLOSED 2026-09-25, **as reported by the
   owner, not read by this entry**: the variable is set in Railway, per a record from an earlier
   session. No tracked record carries that reading; the only earlier commits naming the variable say
   "not verified" (#239, #242) or show it empty in the field trial's local environment (#231), which
   is not production. Nothing here has seen a Sentry event arrive. #237, #241 and #248 report refused
   GitHub calls, failed `scan_runs` writes and scan deadlines there.
7. **User-token expiry on the App and the history filter.** If the App's user tokens expire and
   Clerk returns an expired one, `listVisibleRepoNames` returns `error` and scan history shows
   nothing (fails closed, leaks nothing, looks broken). Read the App's "User-to-server token
   expiration" setting and sign in more than 8 hours after the last sign-in.
8. **Remove the `[fixor-debug]` logging.** DONE in #245 (`b0e8d82`, 2026-09-25): the four blocks
   are gone and the root `lint:no-console` now walks `apps/dashboard/src`, allowlisting only the
   Paddle webhook route and `lib/resend.ts`. Lines already written stay in Vercel's log retention.
9. **Railway `FIXOR_MONTHLY_CAP_USD=3` against the published free cap of $5 (as reported).** Read
   from the code 2026-09-25: the env value governed only an installation with NO org row (a lost
   `installation` delivery, or an install older than provisioning); every provisioned org carries
   the schema default 5.00, which is the published figure. DONE on branch
   `fix/cap-provision-on-scan` (the merge record follows): `checkBudget` now provisions a missing
   org at scan time and uses its cap, and a provisioning failure refuses the scan. After that lands
   the env variable no longer sets any monthly cap; `FIXOR_DAILY_CAP_USD` still sets the daily one
   for every installation. Owner action, optional: set Railway's `FIXOR_MONTHLY_CAP_USD` to `5` or
   delete it, so a reader of the service variables is not misled; nothing breaks either way.
10. **Public copy, one PR.** DONE on branch `docs/public-copy-and-248-row` (2026-09-25; the merge
    record follows). Every tier is now described by its model-spend cap, since nothing in `src/`
    counts scans or restricts repositories (free $5, indie $30, team $200, in `landing/index.html`,
    `terms.html`, `security.html`, `tiers.ts`, the cancellation and limit-warning emails and
    `docs/MARKETPLACE-LISTING.md`); the `scansPerMonth` field is removed. API tokens are "issued by
    the operator on request", no self-service. The `pro=$80` cap and the `docs.fixor.dev` link are
    gone. The budget comment now says scans resume on the 1st (UTC) only for a positive cap, that a
    $0 cap stays paused, and points at the dashboard's billing page instead of an env variable.
    **Also found:** `status.fixor.dev` answered 404 on 2026-09-25 (with and without a browser
    agent), so the README's Status link is removed and its tech-stack row no longer claims a public
    page; the four monitors exist only as configuration until the page answers.
10a. **Pricing decision, from a proper study (owner's decision; money; added 2026-09-25).** The
    caps now stated in public copy (free $5, indie $30, team $200, from `tiers.ts` and the
    `monthly_cap_usd` schema default) are true to the code but are not a pricing decision. Read
    from those figures: a free installation earns $0 and may spend up to its $5 cap on model calls
    every month, so each active free installation can cost up to $5 a month; the indie cap ($30)
    exceeds the indie price ($29) and the team cap ($200) exceeds the team price ($199), so a paid
    installation that uses its whole cap loses money before Paddle's fee and before any hosting
    cost. The copy says the caps are current values that may change, and promises none as
    permanent. Decide prices and caps before the App goes public; the schema default, `tiers.ts`,
    `billing-events.ts` (`FREE_CAP_USD`) and the public pages must then change together.
11. **Make the App public, last.**

### Priority 1 - F-004 remaining stages (HIGH; the READY gate)

*Pointer, 2026-08-14: "ACROSS ALL SIX DETECTORS" below means the stage-3 GATE set, which swaps
`secrets-exposure` for `idor-tenant` and so is not the shipping-detector set of the same size. See
the 2026-08-14 "WHAT THE SIX ARE" annotation in DONE.*

**UPDATE 2026-08-02 (run `30754480093`): stage 3 HAS now executed and one detector has passed
live. F-004 REMAINS OPEN. Read the phrase "pending a green RUN" below as "pending a green run
ACROSS ALL SIX DETECTORS" — a one-detector canary does not satisfy it.** This annotation covers
SIX passages falsified by the same cause, and they are named here rather than corrected
separately: this paragraph; "F-004 is still NOT closed ... never run closes nothing" under the
stage-2 completion note; "The workflow file now exists on `main` but has NEVER executed" in the
PR #121 DONE entry; "STEP 3 STATUS (workflow file MERGED, NOT YET RUN)"; "This does NOT lift
F-004. A merged workflow that has never executed closes nothing"; and "Stage 3 has never
executed, so this is true of ALL SIX harness bars". Each carries a one-line pointer back here.

**COUNT UPDATE 2026-08-03 (run `30821994020`): THREE of six detectors have now passed live** —
`idor-tenant`, `idor`, `admin-check`. The 2026-08-02 wording above is left at "one detector"
deliberately: it is a dated record of what that run established, and rewriting its content would
falsify the history it exists to hold. Only the count moves, and it moves here. **F-004 REMAINS
OPEN**; three of six is not six, and the three unrun detectors (`env-exposure`,
`webhook-unverified`, `auth-bypass`) are three distinct prompts over three corpora never measured
live. Cumulative stage-3 spend $2.3918.

**Why this annotation is the urgent part of the run's record.** Every one of those passages read
correctly until 2026-08-02. The paid run falsified them WITHOUT changing what F-004 requires, so
a reader arriving at any of them now finds a sentence whose literal condition is satisfied by a
canary that measured one detector out of six. That is F-002's shape one level up: a gate whose
canary went green reading as a gate that passed. The run armed it; this block defuses it.

**Stage 2 is COMPLETE**: sub-step 2a (env-exposure), sub-step 2b.0 (the shared harness),
sub-step 2b.1 (webhook-unverified), sub-step 2b.2 (auth-bypass), sub-step 2b.3 (admin-check),
sub-step 2b.4 (idor), and sub-step 2b.5 (secrets-exposure) are all merged, so every shipping
detector now has a deterministic keyless gate in CI. **F-004 is still NOT closed. Stage 3 step 3,
the workflow_dispatch file, is MERGED (PR #121, squash `419c6824`) but has never run (see the
Stage 3 bullet below); merging it did NOT lift F-004, because a workflow that has never executed
closes nothing. F-004 stays OPEN pending a green RUN.** The model-judgment gate (stage 3) is only ever
exercised by opt-in live runs, never free-in-CI, so completing stage 2 does not lift F-004 and
the READY verdict is unchanged.

  *Pointer, 2026-08-15: the headline below is a dated record of #160 and is correct as a record.
  Assertion 4 has since FAILED at #171 in that same on-branch arm, and the mechanism is
  disconfirmed. Placed BEFORE the headline because "CAME OUT CONSISTENT WITH THE HYPOTHESIS" is
  misleading on contact. See the 2026-08-15 assertion-4 annotation above the "Merge read-back"
  block in DONE.*

  **THE ASSERTION-4 COUNTERFACTUAL HAS NOW BEEN RUN ONCE, AT #160, AND IT CAME OUT CONSISTENT WITH
  THE HYPOTHESIS.** #153 and #154 were merged from an already-checked-out base and assertion 4
  FAILED both times - `gh pr merge --delete-branch` removed the remote ref and left the local one.
  #160 was merged while ON the branch `fix/env-exposure-lane-scope`: gh moved HEAD to main and
  **assertion 4 PASSED** (`git branch --list` returned zero refs). That is the counterfactual the
  previous entry recorded as untested. **n=1 on each arm, nothing else held constant - gh version,
  repo settings and network state were not controlled. DO NOT upgrade it to a fact.** What it does
  license is dropping "the cause is still NOT tested" from the description: it is now tested once.

  **A DEFECT IN THE EXECUTOR'S OWN ASSERTION-3 CHECK, recorded because this tracker records
  instrument failures.** The check ran `gh api <ref> 2>&1 | head -2; echo "exit: $?"` and reported
  `exit: 0`. `$?` after a pipeline is the exit status of the LAST command, `head`, not of `gh`.
  The exit code printed was meaningless; the evidence was the `"status":"404"` body. This is the
  third instrument-measures-a-correlate failure in one session, after a `grep -v "^[+-][+-]"` filter
  that hid every changed line beginning with a dash and a `--diff-filter=A/D` count that read zero
  because git had classified the changes as renames.

- **Stage 2 - deterministic replay gate (required, free, in CI).** The replay shim
  (`src/analysis-engine/llm-replay.ts`, wired at the single `callClaude` choke point in
  `anthropic-client.ts`) returns a recorded per-detector response keyed by a hash of the
  request (model, system, messages, tool) instead of calling the network. It guards
  wiring, tool-schema parsing, verdict and lane mapping, and finding emission. It CANNOT
  catch a model-behavior regression (a frozen sample replayed N times is not repeated
  sampling), and is labeled a wiring-and-parsing gate, not a detection-quality gate.
  - **Sub-step 2a (env-exposure): DONE, merged (PR #79).** See DONE above.
  - **Sub-step 2b.0 (harness generalization): DONE, merged (PR #81, tracker #82).** See DONE
    above. The stage-2a gate is now a shared, parameterized harness
    (`src/test/replay-harness.ts`) so the remaining detectors plug in as specs; a
    test-infrastructure refactor only, no detection change.
  - **Sub-step 2b.1 (webhook-unverified): DONE, merged (PR #83/#84/#85).** See DONE above.
    The second detector plugged into the shared harness (spec plus lane-path support, 34
    recorded fixtures, wired into `test:ci`); now an enforced keyless CI guard.
  - **Sub-step 2b.2 (auth-bypass): DONE, merged (PR #87/#88, tracker #89).** See DONE above.
    The third detector plugged into the shared harness (spec, recorder, entrypoint, 37
    recorded fixtures, wired into `test:ci` as the final chain step); now an enforced keyless
    CI guard. `EXPECTED_LANE` is empty: the corpus produced zero off-class cases.
  - **Sub-step 2b.3 (admin-check): DONE, merged (PR #90/#91/#92).** See DONE above. The
    fourth detector gated, and the first needing TWO gates: a free deterministic prefilter
    gate for the 3 pre-model drops and the 9 Option G bypass positives (#90), plus a 30-
    fixture replay gate for the model-reaching remainder (#91/#92). Measured bucket split
    3 / 9 / 30 over a 42-file corpus. `EXPECTED_LANE` is empty. Both gates are enforced
    keyless CI guards.
  - **Sub-step 2b.4 (idor): DONE, merged (PR #95/#96/#97).** See DONE above. The fifth
    detector gated and the first to exercise sidecars end to end: an idor replay spec with a
    `findingSetOutcome` assertion and a `listClass` sidecar-exclusion fix (#95), 26 recorded
    fixtures with a pinned `EXPECTED_SET` (#96), and the `test:ci` wiring plus the
    cross-platform replay-key portability fix (#97). Durable measured facts (execution, not
    reading): 26 source fixtures across three corpora (`fixtures/idor` 18, `fixtures/idor-tenant`
    6, `fixtures/idor-multi` 2), ALL 26 model-reaching, so buckets (a) and (b) are empty and
    idor needs NO free deterministic gate - the opposite shape from admin-check. The inherited
    "29 recordable" figure is REFUTED (a filesystem count that merged three corpora and counted
    the three sidecar files as fixtures; the same failure mode as auth-bypass's "~39" that was
    37). The three sidecar readers now LF-normalize, so the recording keys are OS-stable (see
    the recording-cost lessons and the DONE entry). `EXPECTED_LANE` is empty and deferred
    (Priority 1c). Now an enforced keyless CI guard; previously idor was ungated in CI entirely.
  - **Sub-step 2b.5 (secrets-exposure): DONE, merged (PR #115).** See DONE above. The sixth
    and last detector gated, and the only one needing NO replay gate at all: `registry.ts`
    constructs `SecretsExposureDetector()` with no options, so `llmValidation` is false and
    the single `callClaude` site is structurally unreachable on the shipped path. Measured
    keylessly over the 20-fixture corpus: 10 Option G bypass positives and 10 pre-model drops,
    zero model-reaching, so **measured recording cost $0 over zero calls and zero recordings**,
    matching the estimate. `assertEnvFlagUnset(...OPT_IN_GUARD.SECRETS)` is its opt-in guard
    (PR #114). Now an enforced keyless CI guard; previously secrets-exposure was ungated in CI
    entirely.
    Separately, secrets-exposure carries F-010 (a known false positive on an obvious
    placeholder). Every expectation pinned by the gate FREEZES current behavior as a wiring
    sample only; it does NOT endorse that verdict as correct. Fixing F-010 is separate
    precision work (see Priority 3) and is new work. **CORRECTION of the re-recording clause
    written before 2b.5 landed:** that clause said a fixture "must then be re-recorded", which
    is a category error for this sub-step. 2b.5 has no requests, no responses and no
    recordings, so an F-010 fix cannot invalidate a recording here; what it could invalidate is
    a pinned expectation in the gate, which is a code edit at $0. Measured further: no fixture
    in the corpus exhibits F-010's self-identifying-placeholder shape, so no pin is currently
    believed to encode that bug.

- **Stage 3 - opt-in live workflow (manual, spends only when run).** A GitHub Actions
  workflow on `workflow_dispatch` only (NO fork-PR trigger, NO nightly schedule), reading
  `ANTHROPIC_API_KEY` from a repo secret the owner sets, running the live detector tests
  with repeated sampling so a single flaky verdict cannot pass as stable. This is the only
  gate that exercises the model's judgment.

  **STEP 3 STATUS (workflow file MERGED, NOT YET RUN; PR #121, squash `419c6824`).**
  (Pointer, 2026-08-02: superseded — the file has now executed three times, twice free and once
  paid. See the UPDATE at the Priority 1 F-004 header.) The file is
  `.github/workflows/stage3-live-detection.yml`, now on `main` and never executed. It triggers on
  `workflow_dispatch` only, runs
  one job on a single node 20.x (no matrix, which would double the spend), holds a
  `stage3-live-detection` concurrency group with `cancel-in-progress: false`, and times out at
  60 minutes. Its one input is a detector selector (`all` or one of env-exposure,
  webhook-unverified, auth-bypass, admin-check, idor, idor-tenant), so a single-detector canary
  can run without editing code. There is deliberately NO N input: the six entry points pass
  `nRuns: 5` as a literal and hardcode `perPositiveThreshold` 4 and `perNegativeThreshold` 5, so
  any N below 5 makes the thresholds unsatisfiable and every fixture FAILs. Two fail-loud guards
  run before any npm invocation: one asserts `ANTHROPIC_API_KEY` is present and non-empty (the
  entry points exit 0 when keyless, so without this a keyless run would print SKIPPED and read as
  a pass that tested nothing), the other asserts `FIXOR_REPLAY`, `FIXOR_RECORD` and
  `FIXOR_ESCALATE_MEDIUM` are unset (a replay-diverted run spends nothing and measures nothing, a
  false-green; escalation silently doubles cost on medium verdicts). A belt-and-suspenders check
  fails if any script prints a `SKIPPED:` marker. The run tees each script's stdout, greps the
  harness `cost: MEASURED` line into the job summary, and sums the invoked detectors into a run
  total shown next to the pre-run projection; since PR #120 the MEASURED ledger figure takes
  precedence over the 0.00828 projection on a live priced run.

  **DIVERGENCE FROM THE AUDIT, recorded here as the primary location (the YAML header carries the
  same text for the person pressing Run).** The audit asked for a gated CI lane or a nightly
  required check. This ships neither. RESIDUAL RISK, stated plainly: a detection-quality
  regression is caught ONLY when a human presses Run, never automatically on a PR and never on a
  schedule, so a commit that degrades model judgment can merge and ship without this gate ever
  firing. MITIGATION IS BY CONVENTION, NOT AUTOMATION: this workflow is a REQUIRED manual check
  before flipping READY and before any tagged release, a required check on a rare event
  deliberately traded against paying it on every PR. The audit's stronger posture is a known,
  accepted gap, not an oversight. COVERAGE GAP to reaffirm at F-004-lift time: secrets-exposure
  has NO live coverage at all, and idor-multi, the two lane tests (auth-bypass-lane,
  express-lane), and h8 exercise live model judgment but cannot route through the
  positive/negative harness, so they are outside this gate.

  **This does NOT lift F-004.** A merged workflow that has never executed closes nothing. F-004
  lifts only on a green RUN, which spends and is a separate owner decision.
  (Pointer, 2026-08-02: the workflow has since executed and `idor-tenant` passed live for
  $0.2713. F-004 still does NOT lift — "a green RUN" means across all six detectors. See the
  UPDATE at the Priority 1 F-004 header.)

  **CORRECTION of the sampling claim written before step 1 landed.** The sentence above
  previously said the workflow runs "the live detector tests through the existing
  `stability-harness`", which presumed they already plug into it. **They did not.**
  `runStabilityHarness` had exactly TWO callers (`test-idor`, `test-idor-tenant`); the rest
  called `detect()` once per fixture, so a live run would have produced NO repeated sampling
  while looking green, defeating the point of the stage. The related "N>=3" phrasing also
  understated the repo's own practice: the established convention is the **nRuns rule at
  N=5** with a >=4/5 per-fixture threshold, implemented independently in several places.
  The real inventory, as of step 1 (PR #116):
  - **Routed through `stability-harness` (6):** `test:idor` and `test:idor-tenant` (already
    were), plus `test:auth-bypass`, `test:admin-check`, `test:env-exposure` and
    `test:webhook-unverified` (wrapped by step 1). All at n=5, positives >=4/5, negatives
    5/5, aggregates corpus-relative and all-passing.
  - **Self-replay at N=5 OUTSIDE the harness, correctly (4):** `test:idor-multi` (exact
    expected/forbidden sink-line SET, which the harness's boolean `flagged` cannot express),
    `test:auth-bypass-lane` and `test:express-lane` (lane fires/silent classification, no
    positive/negative corpus), and `test:h8-escalation` (Opus 4.8 escalation anchors, K=5,
    binary all-must-hold). Wrapping any of these would LOSE assertions, so they stay out by
    design, not by omission.
  - **EXCLUDED from stage 3 (1): secrets-exposure.** `registry.ts` constructs it with
    `llmValidation` false, so its shipped path never calls the model and is already fully
    gated for $0 by 2b.5. Sampling it live would either make zero calls (a duplicate of the
    free gate) or exercise the opt-in LLM path the product never runs and that Day 7
    deliberately disabled for leaking secret values into PR output. **Consequence to state
    at F-004 lift time: one of six detectors will have NO live model-judgment coverage.**
  - **Not yet sampled, and inconsistent with its siblings:** `test:idor-lane` is single-shot
    while the other two lane tests are at N=5. See Priority 1c.

  **CORRECTION of the entry-point count, by MEASUREMENT (stage-3 step 2).** The inventory
  above says the model-reaching set is reached through the SIX harness-routed entry points.
  It is not. Those six enumerate **142**, not 144. The missing two are `fixtures/idor-multi`,
  reached only by `test:idor-multi`, which the very next bullet correctly places OUTSIDE the
  harness because it asserts exact sink-line sets that the harness's boolean `flagged` cannot
  express. **Reaching the full model-reaching set therefore requires SEVEN entry points, one
  of which does not use `runStabilityHarness`.** Anyone driving "all of stage 3" from the
  six-item list will silently measure 142 and read the 2-call gap as a discrepancy that does
  not exist. The IDOR replay spec already spanned all three corpora (`fixtures/idor` 18,
  `fixtures/idor-tenant` 6, `fixtures/idor-multi` 2 = 26); this list did not.

  **CORRECTION of the "all-passing" claim in the six-item inventory above, entered by `f62921e`
  (PR #116, 2026-07-22).** The bullet says all six harness-routed entry points are
  "corpus-relative and all-passing". Five are. `test:idor` is not, and never was.
  `src/test/test-idor.ts` has carried `positivesMinPassing: 6` / `negativesMinPassing: 6` /
  `combinedMinPassing: 12` since `07fe2d3` (#52, 2026-05-15), when its corpus was 8 and 8;
  `ff3c364` (2026-05-28) grew it to 9 and 9, leaving a 6-of-9 bar (67 percent) on BOTH sides.
  PR #116 wrapped the four tests that were not yet harness-routed and correctly noted that
  `test:idor` and `test:idor-tenant` "already were", then generalized to all six a property it
  had just conferred on four, without inspecting the two it had not touched. `test:idor-tenant`
  happens to be all-passing already (3/3/6 against 3 and 3), which is why only one of the two
  carries the defect. Corrected to 9/9/18 on branch `fix/idor-aggregates-all-pass`.

  **The corrected bar is UNVERIFIED at its new height.** Raising these aggregates is a POLICY
  change, not a measurement: no live n=5 run of `fixtures/idor` has ever been taken at 9/9/18.
  Stage 3 has never executed, so this is true of ALL SIX harness bars at their current heights,
  not only idor's. The frozen replay recordings are n=1 and establish no stability.
  (Pointer, 2026-08-02: stage 3 has since executed once, paid, for `idor-tenant` ONLY. That bar
  — 3/3, 3/3, 6/6 — is now verified at its current height; the claim above still holds for the
  other five, and `fixtures/idor` at 9/9/18 remains untaken. See the UPDATE at the Priority 1
  F-004 header.)

  **MEASURED, not estimated: 144 model-reaching calls per sample.** `measure:stage3-calls`
  (`src/test/measure-stage3-calls.ts`, zero spend, not in `test:ci`) counts at the SDK
  boundary with a canned response, driving all seven entry points at n=1. Result:

  | detector | calls | enumerated | pre-filtered | coverage attempted | harness llmCalls | divergence |
  |---|---:|---:|---:|---:|---:|---:|
  | env-exposure | 17 | 20 | 3 | 17 | 17 | 0 |
  | webhook-unverified | 34 | 35 | 1 | 34 | 34 | 0 |
  | auth-bypass | 37 | 45 | 8 | 37 | 37 | 0 |
  | admin-check | 30 | 42 | 12 | 30 | 30 | 0 |
  | idor | 18 | 18 | 0 | 18 | 18 | 0 |
  | idor-tenant | 6 | 6 | 0 | 6 | 6 | 0 |
  | idor-multi | 2 | 2 | 0 | 2 | n/a | n/a |
  | **total** | **144** | **168** | **24** | **144** | 142 | 0 |

  Identity: 168 enumerated minus 24 pre-filtered equals 144 model-reaching. Zero real network
  calls (the real transport was invoked 0 times). **Since PR #119 the `divergence` column means
  observation against observation**, not inference against observation: the harness counter is
  now read from the call ledger at the `callClaude` chokepoint. A 0 there is therefore a
  stronger statement than it was when this table was first written. This CONFIRMS the inherited 144 by
  execution. It did not have to: the previous 144 was the size of the replay recording set,
  and the replay gate asserts recordings cover EXACTLY the manifest, so a replay run can only
  ever return 144 or fail loud. Replay restates the manifest; it cannot verify it. The
  manifests are also hand-curated and self-documented as error-prone (the admin-check spec
  warns that regenerating it by searching for pattern names WILL get it wrong), so an
  independent count was worth taking.

  **This measures CALLS, not DOLLARS.** The canned response carries zero token usage, so no
  price follows from it. A spend figure still multiplies this count by an ESTIMATED per-call
  constant. Step 2 converts "estimated calls times estimated price" into "measured calls times
  estimated price". That halves the uncertainty; it does not remove it. Closing the IDOR price
  needed a live sample and was NOT in step 2's scope. **It has since been measured; see the
  next block.**

  **IDOR per-call cost, MEASURED (2026-07-22, artifact
  `docs/measurements/idor-percall-2026-07-22.json`, spend $0.03199755 against an approved
  ~$0.035 cap).** Two real calls on `fixtures/idor/positive/02-express.ts`, one process, back
  to back, taken from the raw `message.usage` via `lastCallCost` and NOT from the harness
  `estimatedCostUsd`. All seven pre-agreed guardrails held; the transport was invoked exactly
  twice under a hard ceiling.

  | unit | USD | input | output | cacheCreation | cacheRead |
  |---|---:|---:|---:|---:|---:|
  | `C_idor` cold | **0.02047125** | 1,235 | 450 | 2,671 | 0 |
  | `W_idor` warm | **0.0115263** | 1,235 | 468 | 0 | 2,671 |

  The cache term is a CONSTANT, not an estimate: `cacheCreationInputTokens` was 2,671 here and
  on both prior idor captures, because it is the idor system prompt and nothing else. Cold
  minus warm is therefore a fixed `2671 * 3 * (1.25 - 0.10) / 1e6` = **$0.00921495**; the
  observed $0.00894495 is that constant minus the 18 extra output tokens on call 2.

  **Cost model.** A stage-3 run is not `calls x constant`, because only the FIRST call of each
  process is cold:

  ```
  cost_d(N) = (F_d x N) x W_d  +  P_d x 0.00921495
  ```

  where `F_d` is the measured model-reaching fixture count, `W_d` the warm unit, and `P_d` the
  number of separate PROCESSES. **idor is three processes, not one**: `test:idor`,
  `test:idor-tenant` and `test:idor-multi` are three npm scripts. So at N=5, idor is
  `130 x 0.0115263 + 3 x 0.00921495` = **$1.526**, non-idor is `590 x 0.00828` = **$4.885**,
  and **`stage3_total(5)` is approximately $6.41** against roughly $6.19 under the old flat
  default. The flat 0.01 UNDERSTATED the idor share by about 17 percent and the run total by
  about 3.5 percent.

  **CONSERVATIVE UPPER, not a point value.** $0.0115263 is THIS fixture's warm unit. The
  fixture was deliberately chosen as a slightly-above-median two-pair POSITIVE, and output
  tokens dominate the warm unit at about 61 percent of it. One-verdict fixtures and negatives
  will come in lower, plausibly $0.008 to $0.010, so the $1.526 idor share is a conservative
  upper estimate. **Treating $0.0115263 as an exact per-call constant would repeat the
  flat-constant mistake at a different number.** The honest fix is a cost model that separates
  the cold and warm units and the per-process cache term, which is why `test-idor.ts` and
  `test-idor-tenant.ts` were deliberately NOT given the measured figure here; see Priority 1c.
  Note also that the 0.00828 constant used for the other four detectors carries the SAME
  cold-versus-warm ambiguity and has not been decomposed.

  **This projection is now the PRE-RUN estimate, not the figure of record (PR #120).** The
  `~$6.41` table above lives in `measure:stage3-calls` and is a projection built from the
  measured idor warm unit and the supplied 0.00828 non-idor rate. A real stage-3 run no longer
  needs it: `runStabilityHarness` self-reports its own MEASURED cost from the ledger, in labelled
  modes, with no constant. So this cost line means "measured when live, projected before". The
  projection stays a conservative upper bound for the reasons in the next paragraph.

  **Measure through `detect()`, not `analyzeFile()`.** A free `FIXOR_REPLAY=1` rehearsal run
  BEFORE spending failed with `ReplayFixtureMissing`: a direct `analyzeFile` call produced a
  different request key than the frozen recording, because `buildSyntheticDiff` strips trailing
  blank lines and the two paths therefore build different user messages. Switching to
  `detect({ diff: buildSyntheticDiff(...) })` made the key match. Without the rehearsal the run
  would have spent real money measuring a request stage 3 never sends. `test:idor` and
  `test:idor-tenant` go through the harness and therefore `detect()`; only `test:idor-multi`
  calls `analyzeFile`. Any future paid measurement must enter by the same door as the thing it
  claims to be costing, and a keyless replay rehearsal is the cheap way to prove it does.

  **Hand-counting these corpora requires the sidecar filter.** A raw `ls` of
  `fixtures/idor/negative` reads 12, not 9: three entries are `.policy.sql` and companion
  sidecars that `isFixtureFile` excludes. The same trap produced the inherited "29 recordable"
  figure for idor. Every number in the table above is enumerated through `isFixtureFile`, and
  any hand re-derivation must be too.

### Priority 1b - OPEN: the H7 double-silence risk (unresolved potential RECALL hole)

This is a cross-detector gap, not part of 2b.3, and it is deliberately recorded on its own so
it is not buried in a step marked DONE. It is once again the ONLY known item that could LOSE a
real vulnerability rather than merely add noise. A previous revision (`346ed45`) said "one of
two", naming L-001 as the other; L-001 is now RETRACTED (it was a reporting error, not a recall
defect), so this reverts. The three structural gaps L-006, L-007, and L-009 COULD lose a
vulnerability in principle. L-007 and L-009 have not been observed to. **L-006 HAS been, as of
2026-07-17** (`IDOR-STRUCTURE-EXPOSURE.md`): a constructed unguarded write-variant IDOR was
dropped before the model under execution. That observation is CONDITIONAL — it proves the miss
occurs IF the shape is present, not that the shape occurs in real code (L-006 PREVALENCE,
deferred to E'), which is why L-006 remains NON-gating. No structural gap has been observed to
lose a vulnerability in REAL code.

**The mechanism.** `auth-bypass.detector.ts:772-777` suppresses its own HIGH finding and
defers when its verdict carries `authPresent === "yes" && operationKind === "admin"`, logging
`missing admin gate is admin-check's lane` and emitting nothing (`laneDeferral`). admin-check
is the RECEIVING side of that lane, but it carries no `laneDeferral` field of its own and
NOTHING asserts that it actually catches those cases. If admin-check independently returns LOW
confidence, or MEDIUM routed to "review-queue", on the same route, then BOTH detectors go
silent and a real vulnerability is lost with no signal anywhere.

**Evidence so far, and its exact limit.** All 12 of the 12 route-def positives in the 2b.3
corpus were recorded flagged `isVulnerable:true@high`, so on every measured case admin-check
does hold its side of the lane. That is genuinely reassuring but it is NOT an answer, and it
CANNOT be turned into one from the admin-check recordings: admin-check's verdict schema has no
`authPresent` and no `operationKind` fields at all (its tool input is exactly `isVulnerable`,
`confidence`, `reasoning`, `suggestedFix`, `vulnerableRoute`). Nothing in those 30 recordings
can tell us which routes auth-bypass would have deferred on. The two detectors' verdicts are
not joinable from the data we hold.

**LIVE EVIDENCE, run `30821994020` (2026-08-03), and it is genuinely stronger than the frozen
sample.** All 12 model-reaching positives — which include every route-def trigger in the corpus —
returned `isVulnerable:true@high` on all 5 of 5 runs, and the full 150-call verdict census
contains **zero MEDIUM and zero `review-queue` events** (L-015). So on this corpus admin-check
holds its side of the lane under repeated live sampling, not merely in one recording.

**THE LIMIT IS SHARPER THAN THE REASSURANCE, AND CUTS BOTH WAYS.** Two constraints, neither
removed by this run. First, `fixtures/admin-check` contains NO route-guard sidecars, so all 26
route-def fixtures ran with `routeGuard === undefined`: this is the UN-GUARDED branch only, and
the cross-file parent-layout path — where a real repo's admin gate most often actually lives — is
untouched. Second, and less comfortable: zero MEDIUM is reassuring precisely because the silent
lane was never entered, which is the same fact as *we still have no live evidence about what
happens when it IS entered*. The mechanism that would lose the finding remains unexercised. H7 is
**NARROWED on the un-guarded branch, and NOT closed.** The join problem is also unchanged:
admin-check's schema still carries no `authPresent` and no `operationKind`, so this run cannot say
which routes auth-bypass would have deferred on either.

**What answering it requires.** A separate, scoped auth-bypass run over the 26 route-def
fixtures in `fixtures/admin-check/`, capturing `authPresent`/`operationKind` per fixture, then
intersecting the deferral set against admin-check's recorded confidences. This was NOT
authorized, NOT performed, and its result is NOT inferred here.

**Estimated cost to answer: about $0.23** (26 calls). Derived, not measured: the 2b.2
auth-bypass recording spent $0.31472 over 37 calls, or about $0.0085/call; 26 x $0.0085 is
about $0.221, plus one cache-write premium of roughly $0.012 (auth-bypass's prompt is 14,237
chars, about 3,559 tokens; see the measured table above - an earlier revision wrongly called
it "short, 399 chars" and treated its premium as negligible). Bound the worst case as
`(26 x highest observed warm call) + one cache-write premium` and report the measured total,
not this estimate.

**The idor side of H7, ANSWERED by measurement (this corpus only).** idor is also a deferral
SOURCE: `idor.detector.ts:937-942` hands a HIGH-vulnerable pair to auth-bypass when
`callerAuth === "unauthenticated"` or to admin-check when `operationClass === "administrative"`
(the same double-silence shape, in two directions). Measured across all 26 idor recordings (48
verdict pairs): `callerAuth` is never `unauthenticated` (33 authenticated, 15 unclear, 0
unauthenticated); `operationClass` is `administrative` on 5 pairs, but ALL 5 are
`isVulnerable:false` (negatives 02, 05, 06), which `idor.detector.ts:882`
(`if (!verdict.isVulnerable) continue;`) drops BEFORE the deferral branch is ever reached. Every
one of the 20 `isVulnerable:true` pairs (the 20 emitted findings across the 12 positives) is
`operationClass:user_resource` with `callerAuth` in {authenticated (13), unclear (7)}. So no
vulnerable pair was unauthenticated or administrative, idor's R10 `laneDeferral` fired ZERO
times, and idor emitted all 20 of its vulnerable pairs itself and handed nothing off. On this
corpus idor cannot contribute to a double-silence. LIMITS: one frozen sample per fixture
(F-008), a wiring-and-parsing gate not a detection-quality one, scoped to these 26 fixtures - it
says nothing about corpora idor has not seen. The admin-check side (auth-bypass -> admin-check)
remains OPEN as above.

### Priority 1c - follow-ups opened by 2b.3 (small, deterministic, no spend)

- **Four literal-tier admin-check patterns are exercised by nothing: THREE OF FOUR FIXED on
  branch `fix/admin-check-prefilter-coverage` (PR C1); the fourth is not fixable and is
  reclassified below.** `email_eq_literal`, `py_email_endswith_at`, `role_fallback_admin`,
  `body_role_check`. The #90 gate covers 7 of 11. Two of the four are shadowed by an earlier
  match in the very fixtures meant to exercise them, so this needs NEW fixtures whose earliest
  `m.index` is the intended pattern; adding assertions alone cannot reach them. No API spend
  (all four are bypass-tier, no model call).

  PR C1 adds `positive/22-hardcoded-admin-email-equality.js` (`email_eq_literal`),
  `positive/23-role-nullish-fallback-admin.js` (`role_fallback_admin`) and
  `positive/24-client-supplied-role-no-route-def.js` (`body_role_check`), each shaped so the
  intended pattern is the earliest `m.index`, taking the #90 gate from 7 of 11 to 10 of 11.
  The corpus moves 42 -> 45 (24 positives, 21 negatives) and `test-admin-check.ts` moves to
  24/21/45 in the SAME commit, because landing three positives against a 21 bar would have
  decayed it to 21-of-24 and reintroduced the exact defect closed by #131. All three new
  fixtures are Option G bypasses, so the replay MANIFEST stays at 30 and no recording was
  added, moved or re-recorded. Zero spend.

  **CORRECTION of the "needs NEW fixtures" remedy as applied to `py_email_endswith_at`,
  entered by `ba80fe0` (PR #93, F-004 2b.3).** That remedy is stated above for "two of the
  four" shadowed patterns. It is correct for `body_role_check` (shadowed by
  `express_route_def` in `positive/06`, and duly fixed by `positive/24`, which defines no
  route). It is FALSE for `py_email_endswith_at`, and was false when written, not overtaken
  by later events: NO fixture can make that pattern fire, so it is dead code rather than a
  coverage gap. Its regex `/\bemail\.endswith\s*\(\s*['"]\s*@/i` is case-insensitive, which
  makes it character-for-character equivalent to `email_endswith_at`
  `/\bemail\.endsWith\s*\(\s*['"]\s*@/i` — the two differ only in the case of one literal
  letter, which `/i` erases. The two therefore match exactly the same inputs at exactly the
  same index; `email_endswith_at` sits earlier in `PREFILTER_PATTERNS`; and `prefilterRegex`
  breaks ties with a STRICT `<` (`m.index < earliest.idx`), so the earlier entry always keeps
  the slot. Verified against `ba80fe0` itself: that commit already carried both `/i` regexes
  in this order and the same strict `<`, so nothing about the detector changed afterwards to
  invalidate the claim — it did not hold on the day it was entered. `py_email_endswith_at` is
  therefore deliberately OUT of scope for PR C1 (no fixture, no gating, no deletion) and is
  deferred to PR C2 as a dead-code decision: delete it, or make it non-redundant by removing
  the `/i` flag or narrowing it to a Python-only shape. Writing a fixture for it would only
  re-prove that `email_endswith_at` wins. Still no API spend either way.

  **RESOLVED by PR C2 (branch `fix/admin-check-drop-dead-py-pattern`): DELETED, not gated.**
  The C1 diagnosis held up under a second look: `py_email_endswith_at` was unreachable by any
  input. Its regex `/\bemail\.endswith\s*\(\s*['"]\s*@/i` differed from `email_endswith_at`
  `/\bemail\.endsWith\s*\(\s*['"]\s*@/i` only in the case of one literal letter, and BOTH
  carried `/i`, which erases that difference. The two accepted exactly the same strings at
  exactly the same index; `email_endswith_at` sits earlier in `PREFILTER_PATTERNS`; and
  `prefilterRegex` breaks ties by definition order via a strict `<` (`m.index <
  earliest.idx`). The earlier entry therefore always kept the slot. Deletion was verified
  behaviour-preserving before committing, by simulating `prefilterRegex` with and without the
  pattern over the actual committed bytes of all 45 corpus fixtures plus 14 synthetic shapes
  built specifically to fire it: **0 inputs where it won, 0 differences in winning patternId
  or match index.** Literal tier goes 11 -> 10; total 17 -> 16; the gate now reads 10 of 10.
  Zero spend, and no recording moved (it never produced a callClaude request, so it never had
  one).

  Gating the pair by language was the alternative and was REJECTED on four grounds, recorded
  here because the reasoning is the durable part:
  - **The Python explanation was strictly poorer, not merely redundant.** Set side by side, it
    added only the parenthetical "(Python `email.endswith`)" — naming the syntax the reader is
    already looking at — while DROPPING the two clauses that carry the security reasoning: the
    attack surface ("any public provider with the matching suffix, or any subdomain the
    attacker controls") and the provenance caveat ("the email value itself may be spoofable if
    not from a verified source"). Gating would have shipped WORSE output to Python users, on
    the language where `email.endswith("@corp.com")` is the idiomatic spelling, for a pattern
    with a known FP class (see `docs/STEP4-PRODUCTION-VALIDATION.md`, 8 admin-check FPs).
  - **Gating would have re-opened already-triaged alerts.** `sarif-output.service.ts` builds
    finding identity as `` `${ruleId}:${file}:${line}` `` under the comment "Stable fingerprint
    for a finding, so re-runs reuse the same SARIF id". Gating changes the emitted ruleId on
    Python findings from `admin-check-email_endswith_at` to `admin-check-py_email_endswith_at`,
    so every consumer keyed on that fingerprint — GitHub code scanning baselines above all —
    would close the dismissed alert and open a new one. Deletion cannot do this: that ruleId
    was never emitted, because the pattern never won.
  - **No Python instance of the shape has ever been observed.** Across every corpus this repo
    has scanned, the shape appears three times, all camelCase in `.ts`/`.md`
    (`calcom/packages/lib/isSmsCalEmail.ts` — the Step 4 source-path FP — plus
    `Cap/.../Loom/Http.ts` and one doc table). Gating would have been a production behaviour
    change serving a file population never once seen in practice.
  - **Deletion leaves the invariant guarded; gating would not.** After deletion there is ONE
    regex, and its `/i` is what covers the Python spelling. `positive/08-flask-endswith-domain.py`
    is Python and is pinned to `email_endswith_at` in `BYPASS_EXPECTED`, so dropping `/i` makes
    that fixture match nothing, drop pre-model instead of bypassing, and fail
    `test:admin-check-prefilter`. The guard is mechanical and already exists. Under gating,
    NOTHING would have exercised camelCase-in-`.py` or snake_case-in-`.ts`; both would have
    rested on a `/i` on each side that no fixture touches.

  **CORRECTION of the remedy this very block proposed, entered by `f2010e2a` (PR #132,
  2026-07-27) — i.e. by C1 itself.** The sentence above offers "make it non-redundant by
  removing the `/i` flag" as an acceptable alternative to deletion. That was FALSE WHEN
  WRITTEN, and it is the most dangerous line in the entry: `/i` is load-bearing on BOTH
  patterns. Simulated, dropping it loses four detection classes outright — camelCase in `.py`
  (transpiled or docstring code), snake_case in `.ts` (templates, typos), and any ALLCAPS
  spelling in either language — every one of which admin-check flags today. A reader following
  that suggestion would have silently narrowed detection while believing they were tidying a
  redundancy. The `/i` on `email_endswith_at` is now documented in the detector as load-bearing
  and named as such at its `BYPASS_EXPECTED` pin. Do not remove it.
- **Stale comment at `admin-check.detector.ts:805`: FIXED on branch
  `fix/admin-check-prefilter-coverage` (PR C1).** It claims the judgment tier is
  "currently only role_string_compare"; there are six judgment-tier patterns
  (`role_string_compare` plus the five route-def patterns). Comment-only fix. Left untouched
  by the 2b.3 PRs on purpose.

  PR C1 replaces BOTH occurrences, not just the one filed here. The stale sentence had a twin
  inside the same file: the `llmValidation` field doc comment carried
  "Judgment-tier patterns (currently only `role_string_compare`)" and the Option G bypass
  comment carried "Judgment-tier patterns (currently only role_string_compare) stay on LLM
  path". Both now name all six. Anchored by quoted text rather than by the `:805` line number
  this item cites, which had already drifted. Deliberately NOT touched: the adjacent sentence
  "Judgment-tier patterns keep LLM in the loop because the Day 4 cognitive negatives all match
  `role_string_compare` — wholesale bypass would have produced 6 FPs." That claim is about a
  Day 4 measurement, and correcting or confirming it needs the Day 4 evidence, which PR C1 did
  not check. Fixing what can be verified and leaving what cannot is the point; it stays open.
- **Stale comment in `secrets-exposure.detector.ts` (twin of the admin-check one above; filed
  here by twin-matching): FIXED by PR B.** The `PrefilterPattern.explanation` doc comment named
  a nonexistent env var `FIXOR_SECRETS_LLM_VALIDATION=false` as the toggle for the regex-only
  bypass path. The real flag is `FIXOR_SECRETS_LLM_OPT_IN` (read in the `SecretsExposureDetector`
  constructor; default false, so the bypass is the shipped path). Verified by search: the old
  name appeared in that one comment and nowhere else in `src`. Comment-only fix, rode along with
  PR B (branch `secrets-exposure-prefilter-coverage-15of15`). This item was found this session
  and was NOT previously in the tracker; it is filed beside its already-filed admin-check twin
  per the twin-matching guardrail. Its twin (`admin-check.detector.ts`, above) stays OPEN and
  rides along with PR C, not this PR. No API spend.
- **idor diagnostic is lossy for lane anchoring (opened by 2b.4).** `idor.detector.ts:862`
  exposes only pair 0's verdict on `diag.verdict`; `idor.detector.ts:957` assigns
  `diag.laneDeferral` inside the per-pair loop (last-writer-wins). Neither affects shipped
  findings, but any path-anchored `EXPECTED_LANE` gate on idor is incomplete across the 14
  multi-pair files until both are widened to per-pair arrays. `EXPECTED_LANE` on idor is
  therefore deferred (kept `{}`). No API spend.
- **Generalize `assertEnvFlagUnset(name, why)` (opened by 2b.4): DONE, merged (PR #114).**
  `assertAdminCheckOptInUnset` was detector-specific in a shared harness. It is removed
  outright (no dead alias) and replaced by `assertEnvFlagUnset(name, why)` plus the
  `OPT_IN_GUARD` constant carrying `ADMIN_CHECK` and `SECRETS` entries. The constant is not
  decoration: a bare-string flag name would compile with a typo and the guard would then never
  fire, silently invalidating the very manifest partition it protects, so naming every flag in
  one checked constant restores the compile-time check the detector-specific function got for
  free. 2b.5 is its second caller (`OPT_IN_GUARD.SECRETS`). No API spend.

- **Decayed absolute thresholds in the live accuracy tests (opened by stage-3 step 1).**
  Every live detector-accuracy test gated on ABSOLUTE constants (`POSITIVES_MIN`,
  `NEGATIVES_MIN`, `COMBINED_MIN`) calibrated when the corpora were about 10 positives and 10
  negatives. The corpora grew; the constants did not. Measured decay at the time step 1
  landed: auth-bypass 7 of 22 positives (a **32 percent** bar), webhook-unverified 7 of 17
  (41 percent), admin-check 11 of 21 (52 percent), env-exposure 7 of 11 (64 percent),
  secrets-exposure 7 of 10 (70 percent). A test could pass while most positives were missed.
  **FIXED for the four wrapped by step 1** (PR #116) by moving to corpus-relative
  all-passing aggregates. **STILL OPEN for `test-secrets-exposure.ts`**, which is excluded
  from stage 3 and so was not touched: its constants remain 7/9/16 against a 10/10 corpus.
  Either retire that test or make its thresholds corpus-relative. No API spend to fix.

  **CORRECTION of the "STILL OPEN" scope of this item, entered by `f62921e` (PR #116,
  2026-07-22).** This item names `test-secrets-exposure.ts` as the sole remaining instance. It
  is not the only one. `src/test/test-idor.ts` was a second still-open instance, at
  `positivesMinPassing: 6` and `negativesMinPassing: 6` against a 9-and-9 corpus: a 6-of-9 bar
  (67 percent) on BOTH sides, inside the band this item tabulates and a looser bar than the
  env-exposure 64 percent it does list. It was omitted because it was ALREADY routed through
  `runStabilityHarness` and so fell outside step 1's scope, not because it was clean. The decay
  tabulation above is incomplete for the same reason: idor's bar decayed on `ff3c364`
  (2026-05-28), which added a ninth positive and a ninth negative without touching the constants
  set in `07fe2d3` (#52). Fixed to 9/9/18 on branch `fix/idor-aggregates-all-pass`, which leaves
  `test-secrets-exposure.ts` as the last open instance, unchanged and still 7/9/16.

  **CLOSED by PR C3 (branch `chore/retire-test-secrets-exposure`): the last open instance was
  RETIRED, not re-gated.** The either/or above ("Either retire that test or make its thresholds
  corpus-relative") is resolved on evidence, and the deciding question was not which constants
  were right but whether the file covered anything at all. It did not:
  - **Strict duplicate.** `test-secrets-exposure.ts` asserted exactly one thing per fixture, a
    `flagged` boolean (`findings.length > 0`), rolled into three aggregate bars.
    `test-secrets-exposure-prefilter.ts` runs the SAME corpus through the SAME construction
    (`new SecretsExposureDetector()`, shipped default) and asserts, per fixture, the exact
    finding count, `preFilterReason`, `flagged`, `type`, `severity`, `confidence` AND `ruleId`,
    plus zero LLM call attempts per fixture and globally, plus three corpus invariants. On the
    only axis they shared it was also strictly stricter: 15-of-15 and 10-of-10 EXACT, against
    the retired test's `>= 7` / `>= 9` / `>= 16`.
  - **It could not reach the model.** `secrets-exposure.detector.ts` returns from the Option G
    bypass under `if (!this.llmValidation)` UNCONDITIONALLY - there is no per-pattern gating as
    in admin-check - so `callClaude` is unreachable for ANY input under the shipped default,
    not merely for this corpus. The file nevertheless gated on `ANTHROPIC_API_KEY` and printed
    `SKIPPED` without one: a key-gated test that needed no key and measured no live accuracy,
    while its header advertised "~ $0.02 per run - only positives reach the LLM". Both halves
    were false; the true cost was $0 and the true model-reaching count was 0.
  - **It gated nothing.** Verified mechanically BEFORE removal: absent from the `test:ci` chain
    (only the `-prefilter` variant appears), absent from the stage-3 selector list (which is the
    six spending detectors), and invoked by no workflow - the sole `.github/` mention is the
    comment stating secrets-exposure has no live coverage, which stays true. Nothing imported
    the module (it had zero `export` statements) and its `parseMeta` / `printDiagnostic` /
    local `loadFixture` / `buildSyntheticDiff` appeared nowhere else. Retirement therefore
    could not loosen any gate.

  **IF LIVE SECRETS ACCURACY IS EVER WANTED** (i.e. `FIXOR_SECRETS_LLM_OPT_IN=true` is
  deliberately enabled), build it on `runStabilityHarness` as the other five detectors do. Do
  NOT resurrect the retired file: it was single-shot (no `nRuns`, against the standing n=5
  convention and the F-008 "a single sample is not a verdict" lesson) and hardcoded its
  denominators. The right scaffold already exists; the retired one was the wrong shape.

  **APPENDED STATUS on the tabulated figure "secrets-exposure 7 of 10 (70 percent)" above -
  NOT a correction.** That figure was accurate when `f62921e` (PR #116, 2026-07-22) entered it:
  the corpus held 10 positives at that commit, verified by reading the tree at `f62921e`. It was
  overtaken afterwards, so the original wording stands as entered and this status is appended
  beside it. The true bar at retirement was **7 of 15 (46.7 percent)** against a 15-positive,
  10-negative corpus - looser than every figure this entry tabulates, including the
  auth-bypass 32 percent it cites as the worst. The combined bar was 16 of 25 (64 percent), and
  the printed denominators were wrong in the same direction: the summary would have rendered
  `Positives caught: 15/10` and `Combined accuracy: 25/20 (125%)` while PASSING, and the
  failure printer's `${10 - caught}/10` would have rendered a negative numerator.

  **THE LESSON, recorded because the defect class recurred on the one test this item left
  open.** This entry tabulates a decay pattern - a corpus grows, absolute constants do not, the
  bar silently falls - and then left exactly one instance unfixed. That instance decayed AGAIN,
  silently, after this entry was written: `5efa432` (PR #123) added positives 11-15 to complete
  prefilter pattern coverage without touching `POSITIVES_MIN`, taking the bar from 7-of-10 to
  7-of-15. Documenting a defect class does not arrest it; only a corpus-relative gate or
  deletion does. The remaining live tests are corpus-relative, so the class is now closed by
  construction rather than by vigilance.

- **Hardcoded `/10` and `/20` denominators (opened by stage-3 step 1).** The same family of
  tests printed literal `${caught}/10` and `${combined}/20` in their summaries while
  `scanDir` iterated the real directory, so the reported denominator was simply wrong once a
  corpus grew. env-exposure has 11 positives and could print "Positives caught: 11/10".
  **FIXED for env-exposure and webhook-unverified by step 1** (the harness prints real
  denominators). **STILL OPEN in `test-secrets-exposure.ts`**, same reason as above. This is
  a reporting defect, not a gate defect, but it makes a green line unreadable. No API spend.

  **CLOSED by PR C3 with the file itself.** `test-secrets-exposure.ts` was the last carrier of
  this defect and was retired rather than repaired, so the hardcoded `/10` and `/20` went with
  it. The prediction in this entry was right and, if anything, understated: it warns that
  env-exposure "could print `Positives caught: 11/10`"; the retired file would have printed
  `Positives caught: 15/10` and `Combined accuracy: 25/20 (125%)` and still exited PASS. No
  remaining test hardcodes a denominator - `runStabilityHarness` prints real ones and
  `test-secrets-exposure-prefilter.ts` iterates its manifests. Class closed.

- **`test-idor-lane.ts` is single-shot while its two siblings sample at N=5 (opened by
  stage-3 step 1).** `test-auth-bypass-lane.ts` and `test-express-lane.ts` both implement the
  nRuns rule (`N_RUNS = 5`, fires >=4/5, silent <=1/5); `test-idor-lane.ts` calls the detector
  once. Lane routing is exactly the kind of verdict-dependent behavior that a single sample
  cannot establish. It needs the lane-shaped K-of-N treatment its siblings already have, NOT
  `runStabilityHarness` (it has no positive/negative corpus; it runs over
  `fixtures/real-shape/fastapi-saas`). Zero spend to write; spends only when run live.

- **RESOLVED (PR #119): `runStabilityHarness` INFERRED `llmCalls` instead of observing the
  call (opened by stage-3 step 2).** The harness increments its call counter when `lastDiagnostics[0]` carries no
  `preFilterReason`. That is an inference from a diagnostic, not an observation at
  `callClaude`, and it has two structural blind spots: it reads only the FIRST diagnostic
  entry, so a fixture whose diff carried more than one file would collapse to one count; and
  it can never see the escalation second call, which produces no diagnostic entry of its own
  and is tagged `coverage: "auxiliary"` so it is skipped by the coverage tally too. **Not a
  wrong number today, and that is worth stating plainly:** `measure:stage3-calls` compared the
  inferred counter against the observed count fixture by fixture and found **divergence 0
  across all six harness-routed stanzas (142 vs 142)**. The inference is currently correct
  because every fixture is a single-file diff issuing exactly one call. The defect is that
  nothing holds that invariant in place. **Deliberately NOT fixed in step 2**, so that the
  measured column exists as an independent oracle to validate the fix against; fixing the
  counter in the same change would leave the new counter checked only by itself. No API spend.

  **FIXED 2026-07-22 (PR #119), validated against the step-2 oracle at zero spend.** The count
  is now OBSERVED at the chokepoint. A new `src/lib/llm-call-ledger.ts` keeps three O(1)
  accumulators (`calls`, `pricedCalls`, `costUsd`) with snapshot and delta reads, mirroring
  `src/lib/llm-coverage.ts`, and `callClaude` records into it at each of its five terminal
  returns WITHOUT the auxiliary skip that the coverage tally applies. That is what catches the
  escalation call: escalation goes through `callClaude` like everything else, and only the
  tally filters it out, not the function. No array is kept, because `server/webhook-server.ts`
  is long-lived and a per-call array would leak.

  Two acceptance tests, both zero spend, live in `measure:stage3-calls`:
  - **Test A, per fixture:** the observed counter equals the spy count on all **166**
    harness-routed fixtures, not merely in aggregate. This is now observation against
    observation.
  - **Test B, the falsification test, and the real gate:** with escalation OFF every fixture
    makes exactly one call, so test A only ever confirms 1 equals 1. Test B manufactures the
    multi-call case that does not occur naturally: a canned `isVulnerable: true` verdict at
    MEDIUM with `FIXOR_ESCALATE_MEDIUM=true`. Measured result, **old inferred counter 142,
    new observed counter 304, with 166 escalation calls observed**. The escalation second call
    is visible to the ledger and invisible to the inference. A fix for "blind to the escalation
    call" that was never run against a corpus containing one would be asserted, not verified.
    Test B's numbers are a COUNTING CEILING, never a cost figure: a constant canned verdict
    fabricates the MEDIUM rate.

  **The `llmErrors` counter was deliberately NOT switched to the coverage tally**, contrary to
  the obvious reading of "observe instead of infer". All six detectors return a null verdict on
  a MALFORMED tool input from a SUCCESSFUL call, so the old `llmErrors` is the union of
  transport failures and parse failures while `llmCoverageSince().failed` counts transport
  failures only. Switching would have DROPPED parse-failure detection, loosening a gate whose
  entire purpose is to stop a hollow pass on a negative. Instead the observed transport-failure
  count was ADDED as a separate term, so the gate is strictly tighter and no run that failed
  before can start passing. Cost reporting is untouched here and remains open below.

- **RESOLVED (PR #120): `estimatedCostUsd` was a flat per-call constant (opened by stage-3
  step 2).** The harness
  computes `totalLlmCalls * costPerLlmCallUsd`, defaulting to a single flat figure. The four
  detectors wrapped by step 1 pass an explicit per-call constant; `test:idor` and
  `test:idor-tenant` pass none and inherit the default. IDOR is whole-file and batches its
  candidate pairs into ONE call, so there is no reason its per-call cost matches a
  single-trigger detector's, and the inherited default has no measured basis for that shape.
  Consequence: a stage-3 paid run would self-report a cost line built on a constant that is
  least trustworthy exactly where the call is most expensive. `measure:stage3-calls` fixes the
  CALL side of the product (144, measured) but cannot fix the PRICE side: its canned response
  carries zero token usage by construction. Closing this needs a small live sample of IDOR
  calls, which spends and is therefore a separate decision. No API spend to record.

  **UPDATE 2026-07-22: the PRICE side is now measured for idor, and the defect is WORSE than
  this bullet stated.** Measured `W_idor` (warm) $0.0115263, `C_idor` (cold) $0.02047125
  (artifact `docs/measurements/idor-percall-2026-07-22.json`). Two consequences.

  First, the flat default UNDERSTATED idor by about 17 percent, so the direction of the error
  is now known, not just its existence.

  Second, and more important, **the harness cost model is missing a whole term, not just a
  better constant.** `totalLlmCalls * costPerLlmCallUsd` has no way to express that the first
  call of each process is COLD and every later call to the same detector is WARM. The correct
  shape is `(F_d x N) x W_d + P_d x 0.00921495`, where the surcharge is a measured constant and
  `P_d` is the process count. No single value of `costPerLlmCallUsd` can represent that, because
  the cold and warm units differ by roughly 1.8x and the mix depends on how many processes the
  run uses. **This is why `test-idor.ts` and `test-idor-tenant.ts` were deliberately NOT given
  the measured figure when it was taken.** Writing $0.0115263 into `costPerLlmCallUsd` would
  multiply a WARM unit across the cold call too, which is the same flat-constant defect wearing
  a more accurate number, and it would fix two of the three idor entry points anyway since
  `test-idor-multi.ts` does not use the harness. The code change belongs AFTER the cost model is
  fixed here, not before it.

  **FIXED 2026-07-23 (PR #120), zero spend, validated offline against the step-2 oracle.** The
  harness no longer multiplies a count by a constant. It sums the REAL per-call USD from the
  PR1 ledger (`llmCallsSince(before).costUsd`, computed from real `message.usage` and including
  any escalation call) and reports in three labelled modes keyed on `pricedCalls` versus
  `calls`, never the environment: MEASURED (all priced, real sum, no constant), NOT MEASURED
  (none priced, so the run's actual spend is `$0.00` because no API call was made), and MIXED
  (the measured subset reported and the unpriced remainder named and excluded, never blended
  into one total). The would-cost-live line on an unpriced run is a PROJECTION labelled as an
  estimate, printed on its own line and never called a cost. `costPerLlmCallUsd` is retained
  and demoted to that projection rate; its numeric default is REMOVED, so absent rate prints no
  projection rather than a fabricated constant. That deliberately surfaces the two idor entry
  points as lacking a measured rate until `0.0115263` is supplied on purpose. `passed` and every
  assertion are untouched: nothing reads a cost field, and `passed` has no cost term. Three
  offline assertions in `measure:stage3-calls` cover all three modes (canned MEASURED `$0.00`,
  replay NOT MEASURED, a manufactured MIXED case). The cost MODEL `(F_d x N) x W_d + P_d x
  0.00921495` survives only as the projection fallback and as the pre-run table in the spy, not
  as the live cost path, since a live run now self-reports its measured cost.

- **`src/test/lib/production-scan.ts` carried a stale `0.004` per-call constant and the same
  inferred counter (found and FIXED in PR #120).** This Step 4 production-shape scanner is dead
  code (no importer anywhere in `src`), which is why the stale figure survived unnoticed. Its
  `COST_PER_LLM_CALL_USD = 0.004` is the exact Haiku-class figure `detector-test-rules.md`
  records as wrong for Sonnet detection, and it also inferred its call count from
  `lastDiagnostics[0].preFilterReason`. PR #120 routed both through the ledger (observed count,
  real summed cost, mode-aware reporting) and removed the constant. Fixed in place, not deleted:
  deletion is a destructive op and was deliberately not taken. Naming it here so the RESOLVED
  bullet above is true across the whole tree, not just the stability harness.

- **RESOLVED (PR A): `recordLlmCall` treated "the success path ran" as priced, not "usage was
  present" (found in PR #120, fixed in PR A).** In `anthropic-client.ts`, `lastCallCost` is
  assigned unconditionally on a successful call; when `message.usage` is undefined every token
  field defaults to 0 and `costUsd` is 0, yet `recordLlmCall(lastCallCost)` still marked the call
  priced. The sibling `recordCost` guards with `if (installationId !== undefined && usage)`, so
  the repo was internally inconsistent about what counts as priced. In practice the Messages API
  always returns `usage` and the `| undefined` is defensive, so this never produced a wrong figure
  in production, which is why it was ranked low and shipped isolated rather than urgently.

  **FIXED 2026-07-24 (PR A, branch `recordllmcall-usage-guard`), zero spend.** The success path
  now calls `recordLlmCall(usage ? lastCallCost : null)`, matching the sibling `recordCost` guard,
  so `pricedCalls` means "usage was present", not "the success path ran". Directly asserted at the
  chokepoint by a usage-absent spy variant (deleted after use, zero spend): a success whose canned
  response OMITS the usage block is counted in `calls` but NOT in `pricedCalls` (`calls=1,
  pricedCalls=0, costUsd=0`), while a success WITH a zeroed usage block stays priced (`calls=1,
  pricedCalls=1, costUsd=0`). End to end, `runStabilityHarness` over `fixtures/env-exposure` under
  the usage-absent spy reported `cost: NOT MEASURED, actual $0.00 over 17 call(s), 0 returned
  usage`, not the fabricated `MEASURED $0.00` the old code would have printed (17 priced == 17
  calls). The `measure:stage3-calls` acceptance proofs are UNCHANGED by the guard, because their
  canned response carries a zeroed-but-present usage block, so every canned call stays priced:
  test A per-fixture equality (166 fixtures), the ledger mode check (`pricedCalls 142 == calls
  142`), MEASURED `$0.00 over 142 priced`, NOT-MEASURED replay `counted 1 / priced 0`, MIXED `2
  calls / 1 priced / $0.0100`, and test B falsification (old inferred 142, new observed 304, 166
  escalation calls) all still pass, and the model-reaching total is still 144. No API spend.

- **W-005 (OPEN; gate defect, read from the workflow and proven by one commit; a property of the
  SECRETS GATE and not of any detector; deterministic fix, no spend) - a secret pasted into a
  commit MESSAGE passes every gate this repository runs, and the squash setting copies every
  message onto `main`.**

  Provenance: found 2026-09-10 while clearing a gitleaks false positive in PR #180. The rewording
  commit on that branch quoted the offending phrase in its own message and the gate produced no
  finding, while the same phrase in the first commit's diff did. That is the proof: the gate scans
  diffs and not messages. Filed in the W- namespace (workflow-gate defects, W-001 to W-004) and in
  1c because the fix is small, deterministic and spends nothing.

  WHAT COVERS COMMIT MESSAGES TODAY, checked rather than assumed. (1) `.github/workflows/secrets.yml`
  runs gitleaks over the PR commit range's diffs; messages are not scanned, proven above.
  (2) `scripts/secrets_scan.py` walks tree files and the staged file list; it never reads a
  message. (3) GitHub secret scanning and push protection are both enabled on this public
  repository, non-provider patterns disabled; GitHub's documented scanned surfaces are git history
  file contents, issues, pull requests, discussions, wikis and gists, and commit messages are not
  on that list. Nothing verifiable reads a commit message.

  WHY AN ENTRY RATHER THAN A FOOTNOTE. `squash_merge_commit_message = COMMIT_MESSAGES` copies every
  constituent message into the squash commit on `main`, so a message on any branch becomes
  permanent public history. R13 in `docs/detector-test-rules.md` makes commit bodies load-bearing,
  which invites more writing in them.

  FIX SHAPE, deterministic and keyless, NOT DONE HERE: one step in `secrets.yml` that pipes
  `git log --format=%B <base>..<head>` through gitleaks in its no-git (stdin) mode under the same
  `.gitleaks.toml`, failing the job on a finding. Its own negative control: a throwaway branch
  whose only change is a fake key in a commit message, red before the step and red after it for
  the right reason.

- **W-006 (RETRACTED 2026-09-11; the premise below is FALSE. The entry is kept verbatim as the
  case for R12; the fact, the cause and the rule are in the RETRACTION paragraph at its end) -
  `fixtures/replay/webhook-unverified-multi/` holds ONE recorded request, so the keyless gate
  `test:replay-webhook-unverified` protects one webhook fixture of 35.**

  Provenance: found 2026-09-10 during the honesty sweep, when the recorded request for
  `positive/10-go-github-eq-compare.go` was used as the byte-match control for the payload-capture
  instrument behind #186's evidence file and turned out to be the directory's only file. Every
  other webhook fixture (16 positives, 18 negatives) is guarded only by paid runs; a prompt or
  payload change that alters their verdicts passes `test:ci` unseen. Approved for filing by the
  owner on 2026-09-10, after the sweep closed, not inside it.

  WHAT THE GATE COVERS TODAY, checked rather than assumed: `ls fixtures/replay/webhook-unverified-multi/`
  returns one JSON. The sibling directories hold 30 (admin-check-multi), 41 (auth-bypass-multi),
  17 (env-exposure-multi) and 26 (idor-multi) recordings. `package.json` has `record:env-exposure`,
  `record:auth-bypass`, `record:admin-check` and `record:idor`; there is no `record:webhook-unverified`.

  WHY AN ENTRY RATHER THAN A FOOTNOTE: #186 changed the webhook contract on the strength of a
  captured payload whose only available control was this single recording, and the gate that would
  catch a regression in the shipped payload builder has one witness. Filed in the W- namespace
  (workflow-gate defects) because it is a property of the gate, not of what the detector claims.

  FIX SHAPE, NOT DONE HERE and NOT keyless: build `record-webhook-unverified-fixtures.ts` on the
  `record-idor-fixtures.ts` shape, under the same record guards (refuses without a key, without
  explicit selection, with `FIXOR_REPLAY` set, with `FIXOR_ESCALATE_MEDIUM=true`), run it ONCE over
  all 35 fixtures in one process, and report the MEASURED total. The cost is a derived fact: read the
  per-call figure from `docs/measurements/webhook-unverified-stage3-2026-08-07.json` before dispatch,
  never from here. Negative control for the widened gate: delete one recording on a throwaway branch
  and the gate must go red for that fixture and for nothing else.

  RETRACTION (2026-09-11; counted 2026-09-10). THE FACT: `fixtures/replay/webhook-unverified-multi/`
  holds 34 tracked recordings, one per model-reaching webhook fixture (17 positives + 17 negatives;
  `negative/18-remix-action-factory-utility-module.ts` is a pre-model drop and cannot record).
  `src/test/test-recorded-medium-census.ts` has pinned that count at 34 since it was written and
  passed on every `test:ci` run of 2026-09-10. The keyless webhook gate protects 34 of 35 fixtures,
  not 1 of 35; the "one recorded request" above, the provenance built on it, and the fix shape are
  void. THE CAUSE: the listing of every replay directory that produced this entry was piped through
  a display limit (`head -120`); the webhook directory printed last and was cut after its first
  entry, and one line was read as one file. `ls | wc -l` and the census pin were both on disk and
  neither was consulted. The number then travelled, without a re-count, into #186's PR body, #192's
  commit message, and the 2026-09-10 truth table's remainder. THE RULE: R12 - a truncated instrument
  output is a well-formed, plausible result whose error no inspection of the output reveals; before
  believing a count, ask the same question a second way. This entry is retracted by that rule, which
  is the rule that should have caught it, and it was caught by that rule's second way (the census
  pin) the second time in one day that an instrument's number and the second way disagreed (the
  first: `git check-ignore` pointing at a blank line, settled by a dry-run `git add`). Nothing in the
  webhook contract (#186) depended on the count: its earliest-trigger case used the `positive/10`
  recording as a byte-match control, and that recording exists. Corrections posted on #186 and #192.

- **W-007 (OPEN; FILED, NOT BUILT; gate hardening, no spend; a property of the secrets GATE, not
  of any detector) - the `.gitleaks.toml` allowlist has no check that any entry still earns its
  place, and its oldest entry is already dead: a dead-entry step that removes each `regexes`
  entry in turn and requires a pre-registered number of extra findings, run on the CI
  instrument.**

  Provenance: the next-stage ruling after R14 (#200, 2026-09-11), accepted by the owner on
  2026-09-11 with the order "land R14 first, then build it, not bundled". R14 asks an author to
  run the both-ways control and write down that it ran; that is the same instrument as a green
  range scan over a tree nobody read (#198's four months). This step turns the R14 control into a
  gate. Filed rather than built so the pre-registration below survives whoever picks it up.

  DESIGN. One step in `.github/workflows/secrets.yml`, after the whole-tree scan, same binary
  (the pinned release, `dir` mode, `--config`): for each entry under `regexes`, write a copy of
  the config with that one entry removed, scan the tree, and compare the count of findings
  against the number pre-registered for that entry. Any other count fails the job. Path entries
  are out of scope by R14 (no value to remove). An entry whose removal changes nothing is DEAD;
  the step names it and fails, and NOBODY deletes it in the same breath: an entry that matches
  nothing may mean the literal moved, not that the entry is surplus. Deleting a dead entry is a
  separate commit with its own reading of where the literal went.

  PRE-REGISTERED, 2026-09-11, before the step exists, read from the tree at `c285ccd` with
  gitleaks 8.24.3 windows_x64 (the build behind #198's controls) in `dir` mode:

    entry removed                       | expected extra findings | grounds
    AWS documentation example key       | 0 (DEAD)                | see below
    blog illustrative signing key       | 1                       | one line of the post; the HTML comment beside it does not repeat the value
    replay-recording `"key"` line shape | 4                       | four recordings under docs/measurements/, each with the line; assumes one match per file

  THE AWS ENTRY IS DEAD UNDER THIS INSTRUMENT, found while pre-registering, not by the step.
  With the entry removed, `docs/STEP4-PRODUCTION-VALIDATION.md` (two lines carrying the key)
  reports nothing, because the default ruleset that `useDefault = true` extends already exempts
  the canonical example key on its own. Negative control, same config: the same document with
  the key's last letter changed reports `aws-access-token` on both lines (179 and 228), and a
  two-file scratch directory under the default rules alone reports the altered key and not the
  canonical one. So the rule is alive and the zero is the default allowlist, not a moved
  literal: the key is still on `main` in that document and in `fixtures/secrets-exposure/`
  and `scripts/secrets_scan.py` (both path-exempt). Per the stop rule above, the entry is NAMED
  here and NOT deleted; whether to keep it as documentation of intent or remove it is the
  owner's call, and either way the step must expect 0 for it, or the first run is red on a
  known fact. The entry was landed with no recorded control (`.gitleaks.toml`, the comment
  names only the file); this is the first number ever stated for it.

  THE FIFTH FILE under `docs/measurements/auth-bypass-pending-pairs-2026-08-16/recordings/` is
  not a recording. It is `README.md`, the index for the four recordings (their request keys,
  sha256 at copy time, verdicts). It has no `"key"` line and no credential shape; the whole-tree
  scan under the current config is clean over it. So the count is four recordings, not five,
  and the number 4 stands; the earlier "five recordings" was a file count, not a recording
  count (R12: a count is not the thing counted).

  FIRST RUN IS ALSO THE FIRST AUDIT of every pre-existing entry. Whoever builds the step states
  the three numbers above in the commit body before the first CI run, runs it, and reports where
  expectation and result differ. A difference on the blog or recording entries is a finding
  about the tree, not about the step, and is resolved by reading, not by editing the number.
  Sequencing: after #200 (merged), in its own pull request, reviewed as a gate change.

### Priority 1d - OPEN: defects surfaced by the first live detection-quality run

These items were surfaced by Run 1. See "Live detection-quality measurements / Run 1" for the
evidence. Not all are open: L-001 is RETRACTED and L-005 is DONE; the rest are open.
(CORRECTION of "All five are OPEN", a count merged on `346ed45` that predates the L-006 through
L-010 additions and the L-005 DONE status.) The
`L-` prefix is a separate namespace from `F-`: `F-` items were surfaced by the readiness
diagnostic, `L-` items by detector MEASUREMENT. Where they overlap they are cross-referenced,
not merged.

**CORRECTION of the namespace definition (2026-07-17).** This sentence previously read "`L-`
items [were surfaced] by *live* detection-quality measurement". That was true when it was
written, but only because Run 1 was the only measurement that existed at the time; "live" was
describing the sole instance, not the boundary. It has since aged: the zero-spend structural rig
(`IDOR-STRUCTURE-EXPOSURE.md`) surfaces real detector defects with no model call at all, and E'
will surface more. The definition is therefore WIDENED to "detector measurement (live or
structural)". The organising axis of the `F-`/`L-` split is unchanged and is the thing worth
preserving: `F-` is what the readiness diagnostic found by READING, `L-` is what we found by
RUNNING the detector. A third namespace for zero-spend findings was considered and REJECTED:
that would split the taxonomy on SPEND, which says nothing about what an item is.

**SECOND CORRECTION of the namespace definition (2026-08-02), the same shape as the first.** The
sentence above reads "`F-` is what the READINESS DIAGNOSTIC found by READING". That was true when
it was written, and again only because the audit was the sole instance of reading that existed;
"the readiness diagnostic" was describing that instance, not the boundary — precisely the error
the 2026-07-17 correction fixed on the other side of the split. It has now aged the same way:
F-014 was found by READING `route-guard-resolver.ts` in order to check the engine-symmetry claim
PR #143 was about to make, which is reading, and is not the audit. The definition is therefore
WIDENED to "`F-` is what we found by READING (the readiness diagnostic, or later source
verification)". The organising axis is again UNCHANGED and is again the thing worth preserving:
READING versus RUNNING. Filing F-014 in `L-` was considered and REJECTED — nothing was run — and
so was opening a provenance sub-section for one item, because `F-`'s sub-sections are severity
headers ("Priority 2 - MEDIUM", "Priority 3 - LOW") rather than provenance headers, and a
severity header stays true no matter who found the item.

TWO passages state this definition and this block corrects both, rather than splitting one cause
into two corrections: the sentence above beginning "The organising axis of the `F-`/`L-` split",
and the parenthetical in the **Priority 1f** header beginning "Its provenance is L- by the
tracker's own axis". The 1f passage does NOT become false, only incomplete, and its ARGUMENT is
untouched: the widening is entirely on the READING side, while 1f turns on the RUNNING side, so
"filing reach as F- would force F- to absorb found-by-running" holds exactly as written.

Provenance within the namespace is recorded per sub-section, not per item: **Priority 1d** holds
L-001 through L-010, surfaced by Run 1 (live). **Priority 1e** holds L-011, surfaced by the
zero-spend structural rig. **Priority 1f** holds L-012 and L-013, both surfaced by structural
measurement but kept separate from 1e because 1e's header says "defects" and neither is one (both
are reach findings, framed like L-010). **Priority 1g** holds L-014, surfaced by the PAID stage-3
runs and kept separate for both reasons at once: a different provenance from 1d/1e/1f, and a
content that is a property of the harness rather than a defect. The recurring alternative — filing
an item under a sub-section whose header its content contradicts (L-011 under 1d, or L-012 under
1e) — would make that header FALSE, which is the defect class this tracker keeps correcting.

- **L-001 (RETRACTED; this was a REPORTING ERROR, not a detection defect) - the file idor
  "missed" contained no vulnerability.** Retained in full, per this file's convention of
  recording corrections rather than deleting them.

  **CORRECTION of claims merged on `346ed45` and `e394a09`.** Both revisions asserted that
  `documentController.ts` carries unscoped IDOR sites that idor failed to flag. **That is
  false.** MEASURED, by reading each DB call against its guards:
  - line 191 `prisma.document.update({ where: { id: id as string } })` is preceded at lines
    181-188 by `prisma.document.findFirst({ where: { id, organizationId } })` and
    `if (!doc) return 404`. The developer's own comment at line 180 states the intent: "We use
    findFirst then update if we want to be 100% sure of ownership".
  - line 333 `prisma.document.findUnique({ where: { id: documentId } })` is preceded at lines
    263-269 by the identical scoped read plus 404.
  - every other DB call is directly organization-scoped or keyed on `req.user.organizationId`
    (session-derived, not request-derived).

  This is the standard read-then-write ownership guard. The file is CORRECT CODE.

  **Consequence: idor's zero-finding was a CORRECT TRUE NEGATIVE.** It cleared the three scoped
  reads it was shown, which is a small precision success. Every previous framing in this file
  is SUPERSEDED, including "the right outcome for the wrong reason" and "it was asked the wrong
  question". It was asked a reasonable question and it answered correctly.

  **How the error happened, recorded so it is not repeated.** The phrase "mixed `where:{id}` vs
  `where:{id, organizationId}`" came in with the original task framing. The SHAPE of the where
  clauses was verified; the PRECEDING GUARD was never checked. Shape was treated as verdict.
  A bare `where: { id }` is not an IDOR if an ownership check gates the path to it. **Durable
  lesson: never classify a DB call from its where clause alone. Read the guard.**

  **What survives.** The void demonstration accidentally surfaced three real structural gaps in
  idor, all verified from Fixor's SOURCE and therefore independent of this repo: L-006, L-007,
  L-009. L-007 and L-009 are UNWITNESSED; L-006 was WITNESSED on 2026-07-17 (see its entry).
  We have ZERO demonstrated missed vulnerabilities IN REAL CODE, and ONE on a CONSTRUCTED input
  (L-006), whose prevalence in real code is unknown and deferred to E'.

- **L-006 (OPEN; WITNESSED structural gap; NON-gating on PREVALENCE) - no ORM write method is a
  sink.** DEMOTED from "HIGH, RECALL, confirmed" on `e394a09`. The MECHANISM is true and
  verified. The DEMONSTRATION was void: the write it was demonstrated on
  (`documentController.ts:190-191`) is guarded, not vulnerable.

  **WITNESSED 2026-07-17 (`IDOR-STRUCTURE-EXPOSURE.md`).** The CONSEQUENCE below is no longer
  theoretical. A genuine unguarded write-variant IDOR — exactly the `prisma.document.update({
  where: { id } })` shape this entry hypothesised — was driven through the real `analyzeFile`
  under a zero-spend lock and returned `[]` at the `:803-807` early return, model never reached.
  A read control identical but for the ORM verb (`update` -> `findUnique`) DID reach the model,
  which isolates the verb as the cause. The mechanism is universal from source, not an artefact
  of the constructed file: no write verb is in `SINK_PATTERNS`, so EVERY file whose only sink is
  an ORM write hits that same early return.

  **Why this does NOT gate READY, and why the reason has CHANGED.** The old rationale was that
  we had never observed the miss. That rationale is dead — we have now observed it. The miss is
  CONDITIONAL: it proves that IF write-with-no-read code exists, Fixor misses it 100% of the
  time. It does not establish that such code exists. That is L-006 PREVALENCE on ICP-shaped
  code: UNKNOWN, and DEFERRED to E'. If prevalence is zero, the miss costs nothing. So L-006
  stays NON-gating on PREVALENCE, not on absence of a witness, and the gate question is now
  explicitly "does this shape exist in ICP repos?".

  MEASURED (the full `SINK_PATTERNS` array was read, `idor.detector.ts:173-202`, all 15
  entries): no write verb appears anywhere, and every ORM sink is a read method across every
  family present (Prisma, Sequelize, SQLAlchemy, Django, Rails, generic). Narrow-true form:
  `node_pg_query` and `go_db_queryrow` are method-name sinks that would incidentally match a
  raw-SQL write; `raw_sql_where_id` requires a literal `SELECT`. The gap is specifically ORM
  write methods.

  CONSEQUENCE (WITNESSED 2026-07-17; was "theoretical, UNWITNESSED"): a genuinely UNGUARDED
  `prisma.document.update({ where: { id } })` is undetectable. We have now observed exactly this
  on a constructed input; what remains unobserved is whether real ICP code contains the shape.

  **The fix is NOT a simple sink addition, and this is the important part.** The `SYSTEM_PROMPT`
  is read-framed ("an IDOR exists when a route handler FETCHES a resource", "flows into a DB
  LOOKUP", LOW for "explicit ownership guard AFTER FETCH"). It never describes the
  guard-before-write idiom. Adding write sinks without a paired prompt change would enumerate
  the guarded writes in `documentController.ts` and invite the model to flag CORRECT code.
  Read-then-write is the single most common safe-write idiom, and it occurs TWICE in that one
  file. A sink-only patch would trade a recall gap of UNKNOWN PREVALENCE for real false
  positives. (Was "an unwitnessed recall gap"; the gap is now witnessed, but its prevalence —
  the thing that decides whether the trade is worth making — is still the open question.)
  Any L-006 fix must ship as: write sinks + SYSTEM_PROMPT guard-before-write handling +
  NEGATIVE fixtures. `documentController.ts` supplies excellent negatives for free (two guarded
  writes, one guarded read).

- **L-007 (OPEN; UNWITNESSED structural gap; NON-gating) - destructured request params are not
  matched as a source.** DEMOTED from "HIGH, RECALL, confirmed" on `e394a09`, same reason: the
  sink it was demonstrated against (line 332/333) is guarded, not vulnerable.

  MEASURED: `express_params` is `/\breq\.params\.\w+/`. It requires a member access after
  `req.params`, so `const { id } = req.params;` (lines 169 and 256) cannot match it. Only the
  inline `req.params.id` at line 13 was matched.

  MEASURED CONSEQUENCE (mechanism, on this file): sink 332's nearest DETECTED source was 319
  lines away, exceeding `PROXIMITY_THRESHOLD = 200`, so `enumerateSinkPairs` dropped the pair.
  Had the destructured source at line 256 been matched, the distance would have been 76, well
  inside the window. **So fixing the source match alone resolves the dropped-pair case.
  PROXIMITY_THRESHOLD is NOT the bug and MUST NOT be widened: widening it would amplify L-009.**

  Constraint: **L-007 and L-009 must be fixed together or not at all.** Matching destructured
  sources creates MORE sources, and more sources inside a 200-line window means more spurious
  cross-function pairs. Fixing L-007 alone makes L-009 measurably worse.

- **L-009 (OPEN; structural; precision, with latent recall impact; NON-gating) - source-to-sink
  pairing crosses function boundaries.** `enumerateSinkPairs` + `PROXIMITY_THRESHOLD = 200`.

  MEASURED: Run 1's pair `[1]` joined SOURCE line 13 (inside `getDocumentDetail`) to SINK line
  102 (inside `getStats`). Two entirely different route handlers, joined purely by line
  proximity. The pairing logic has no function or scope awareness; it is line distance only.

  CONSEQUENCE: a request id from handler A can be paired with a sink in handler B that the id
  never reaches. That pair is meaningless. It consumes one of the `MAX_PAIRS_PER_FILE = 12`
  slots, spends model attention, and is a latent FALSE POSITIVE source: the model is asked to
  judge a data flow that does not exist. On this file it happened to be cleared, so it cost
  only attention. On another file it might not be.

  See the L-007 constraint: these two must be fixed together.

  **MECHANISM WITNESSED under execution 2026-07-17 (`IDOR-STRUCTURE-EXPOSURE.md`), and this
  does NOT change L-009's status.** A constructed two-handler file (source in handler A, sink in
  handler B, no IDOR present) was driven through the real `analyzeFile`; the harvested candidate
  block shows the pair crossing the two handlers and reaching the model. That witnesses the
  MECHANISM, but L-009 is a PRECISION gap: a spurious pair is not a missed vulnerability, so
  this does not touch "UNWITNESSED" in the sense this tracker uses it — the word is glossed, in
  apposition and identically, in the readiness verdict and in the "What survives" note above, as
  "we have ZERO demonstrated missed vulnerabilities". L-009 remains UNWITNESSED in that sense
  and NON-gating. The cross-handler RATE on real ICP code is DEFERRED to E'.

  **AMPLIFICATION: quantified against one pattern, and tracked as L-011.** The L-007 constraint
  above ("more sources means more spurious cross-function pairs") has been measured against the
  `trpc_input_access` source pattern. Those figures live in **L-011** and are deliberately NOT
  restated here: a number carried in two entries drifts apart on the next edit, which is the
  failure mode this tracker exists to correct. L-011 owns the pattern; L-009 owns the pairing.
  The measured effects are a JOINT property of the two — fixing either reduces them — which is
  why the extraction is a split of ownership, not a transfer of blame.

- **L-010 (READY gate - LIFTED PARTIAL; NOT a defect) - detection demonstrated once on a real
  vulnerability; stability and cross-framework reach not established.**
  See the readiness verdict for the capture path, the raw verdict fields, the cost, and the
  caveat. Recorded here so it is trackable alongside the items it replaced.

- **L-008 (LOW; harness hygiene; zero spend) - the scratch capture harness mis-derives the pair
  count.** `attributeIdor` in the scratch harness used `diag.triggerCount` as the pair count.
  `triggerCount` counts prefilter triggers, not pairs (6 versus 3 on this file), so its
  per-pair branch attribution can mislabel pairs as out-of-range or unmatched. Derive the count
  from the captured candidate block instead. One-line fix.

  This does NOT affect the L-001, L-006, or L-007 conclusions, which rest on the captured
  candidate block and on the pattern sets, not on the attribution helper. Recorded as its own
  open item rather than buried inside L-005's DONE note, so that an open defect is not hidden
  inside a closed one. Fix before the harness is reused.

- **L-002 (MEDIUM; precision) - secrets-exposure fired critical/high on a server-only key,
  with remediation from the wrong framework.** The scan's ONLY emitted finding.
  `authMiddleware.ts:9`, `severity:critical`, `confidence:high`, zero model calls (regex plus
  the deterministic `llm-bypass` path). It flags a Supabase service-role key read from
  `process.env` in backend Express middleware.

  The detection itself is literally true (that IS a service-role key reference). The
  CALIBRATION is wrong on two counts. Its stated threat model is conditional on the file
  shipping to a client bundle; Express middleware never does, so the condition cannot hold.
  Its remediation instructs the reader to add `import 'server-only';`, which is a Next.js
  convention and is meaningless in Express. A critical/high alert on a key used exactly where
  it belongs, emitted with no model in the loop to check the context.

  Related but distinct from F-010 (LOW, secrets FP on an obvious placeholder): that one is
  about the VALUE being a non-secret, this one is about the CONTEXT making the threat model
  inapplicable. Do not merge them without deciding both.

- **L-003 (MEDIUM; precision, currently masked) - the cross-file auth blind spot is CONFIRMED
  live on Express, and F-001's fix does not cover it.** auth-bypass judged the
  `documentRoutes.ts` routes unprotected. They are in fact guarded by a global `authMiddleware`
  mounted in a parent, which whole-file scanning cannot see. Its reasoning (captured verbatim
  in the run log) cites `PATCH /:id/status`, `POST /:id/action`, and `POST /upload` as
  unguarded.

  It landed at MEDIUM, and with `FIXOR_ESCALATE_MEDIUM` unset (the shipped default) MEDIUM is
  suppressed to a review queue and dies there. So the false positive never surfaced.
  **Precision was preserved by a blanket suppression, not by correct reasoning.** Enabling
  escalation surfaces this as a live FP.

  This is the F-001 / F-013 theme, and it sharpens the open F-013 question. F-001's defense is
  the parent-guard sidecar, but `resolveRemixRouteGuard` resolves Remix and RR v7 layouts only:
  `guardBody` was null for all four Express files in this run. **F-001's fix does not
  generalize to Express MVC.** That is a scope limit worth recording, and it is NOT the same as
  answering F-013, which asks for a repeated-sample Engine B measurement. This run was a single
  sample on the Engine A `cli/scan.ts` path. F-013 stays open and unanswered.

- **L-004 (LOW; structural RECALL gap) - webhook-unverified is blind to MVC webhooks.**
  Zero calls on `webhookController.ts`, a real Paddle HMAC webhook handler.
  MEASURED: 0 calls, prefilter reason `no regex match`.
  ANALYZED (from reading `PREFILTER_PATTERNS` and the target, not from the run alone): all 13
  patterns key on route DEFINITIONS (`router.post('/webhook...')`), webhook-library imports,
  `new Webhook(`, signature anti-patterns, or filesystem-routed handlers. The controller is
  `export class WebhookController { static async handlePaddle }` with zero route definitions,
  imports plain `crypto`, and uses `timingSafeEqual` correctly. There is no `webhookRoutes.ts`
  in the repo at all; the `/webhook` path lives in parent app wiring.
  In an Express MVC controller/route split, NO file in a controller-scoped scan carries the
  signal this detector needs. It costs nothing here (the webhook is correctly verified), but an
  UNVERIFIED MVC webhook would be equally invisible.

- **L-005 (DONE, zero spend) - the measurement harness discarded the verdict it was handed.**
  The Run 1 harness read `lastDiagnostics[0]` but persisted only `preFilterReason`, so all
  three zero-finding outcomes were unattributable. FIXED in the scratch harness at zero model
  spend.

  The fix is NOT the one this item originally proposed. Capturing `diag.verdict` would NOT have
  been sufficient: it is `verdictByIndex.get(0) ?? null` (`idor.detector.ts:861`), so it is
  post-parse, samples pair 0 only, and collapses a null verdict map (`:862`) and a missing index
  (`:876`) to the same `null`. The correct capture point is the raw PRE-parse `result.toolInput`
  on `MessagesCallResult`, which is already public and is reachable by wrapping `callClaude`
  with NO change to Fixor's tracked source.

  It paid for itself immediately: capturing the raw candidate block at zero spend is what
  revealed that idor sent only 3 pairs (not 6), which is what led to reading the file's guards
  and discovering that L-001 was a REPORTING ERROR rather than a detection defect. It also
  removed the need for the roughly $0.03 paid re-run, which would have returned "not vulnerable"
  on three scoped reads and been read as a judgment defect. (An earlier revision credited it
  with "attributing L-001 to L-006 and L-007"; that attribution is retracted with L-001.)
  Standing rule it establishes: any live run that does not persist the raw `toolInput`,
  `verdict.isVulnerable`, and `verdict.confidence` is not worth paying for.

  Remaining hygiene defect in the harness is tracked separately as L-008, not folded in here.

### Priority 1e - OPEN: defects surfaced by zero-spend structural measurement

Same `L-` namespace as Priority 1d, different provenance: these items were surfaced by the
zero-spend structural rig (`npm run measure:idor-structure`), which drives the real detector
under a replay lock and makes NO model call. See `IDOR-STRUCTURE-EXPOSURE.md` for the evidence
and its limits. Kept separate from 1d because 1d's header is a claim about Run 1, and an item
that did not come from Run 1 does not belong under it.

A note on what this provenance can and cannot establish. The rig measures the PREFILTER — which
candidate pairs the detector builds and hands to the model. It does not measure model judgment,
so it can show that a pair was FABRICATED but never that a finding was EMITTED. Every rate here
is also bounded by its corpus: the 13-repo step-4 corpus is mature OSS, not the ICP, and
`STEP4-PRODUCTION-VALIDATION.md` section 3 disqualifies it for rates while stating it IS
predictive on the pattern-matching axis. Items in this section therefore carry measured
pattern-axis facts and DEFER their ICP rates to E'.

- **L-011 (OPEN; MEASURED; precision, with latent recall impact; NON-gating on ICP RATE) -
  `trpc_input_access` matches any `input.<member>` access in any language.**

  `idor.detector.ts` SOURCE_PATTERNS: `{ id: "trpc_input_access", re: /\binput\.\w+/ }`. It
  carries NO `lang` restriction, so it applies to all 9 supported languages. tRPC is
  TypeScript-only. EXTRACTED from L-009's body on 2026-07-17: it is a defect in a SOURCE
  PATTERN, not a property of the pairing algorithm, it has an independent fix with independent
  verification, and it therefore needs its own status. L-009 remains the pairing defect.

  MEASURED (2026-07-17; 13-repo step-4 corpus; PATTERN-MATCHING AXIS ONLY). Over 46,632
  post-filter files it fires in 390 files / 1,367 hits. 73 files are non-TypeScript, where tRPC
  cannot exist. 310 are TypeScript with no tRPC marker anywhere in the file. **7 files carry a
  genuine tRPC marker.** Spurious share: **98.2% (383/390)**. What it actually matches: DOM
  `<input>` element handles (`input.value`, `input.checked`, `input.addEventListener`), plain
  string variables (`input.trim()`, `input.split('(')`), Go test-table struct fields
  (`tc.input.Expand()`), Playwright locators, and CSS selectors inside string literals
  (`"input.bulk-select:not(:checked)"`) — `findPatternHits` matches raw content with no
  string/comment awareness.

  **98.2% is a LOWER bound.** The "genuine tRPC" marker regex includes a bare `.input(`, which
  matches non-tRPC calls, so "genuine" is over-counted and spurious under-counted. The
  generosity is deliberate: being generous to the pattern keeps the finding conservative.

  MEASURED EFFECT ON L-009's PAIRING (same corpus and caveat; counterfactual = re-run the real
  pairing with this ONE pattern removed). Of 103 pairs it sources, **101 exist ONLY because it
  fired** (the sink had no other source within `PROXIMITY_THRESHOLD = 200`), and 2 HIJACKED a
  real source by being nearer — handing the model the wrong origin for a real sink. 40 files
  reach the model solely on its account. These effects are a JOINT property of this pattern and
  L-009's scope-blind pairing; fixing either reduces them.

  LATENT RECALL IMPACT, and its honest weight. `MAX_PAIRS_PER_FILE = 12`. Spurious sources
  create pairs for sinks that would otherwise have none, so they can push a file past the cap
  and truncate real pairs out. MEASURED: 2 files pushed over the cap by this pattern alone, and
  in 1 of them a real (non-trpc-sourced) candidate pair was truncated out
  (`hoppscotch/.../mock-server.service.ts`: 15 sinks, 12 pairs + 1 truncated). **That is n=1, on
  non-ICP code, and a displaced CANDIDATE is not a missed vulnerability** — the model might have
  cleared it anyway. It justifies "latent recall impact" in the descriptor and nothing stronger.

  **Why this is NON-gating.** No customer-visible FALSE POSITIVE has been demonstrated. A
  spurious pair is judged by the model, and a `false` verdict emits nothing; **zero emitted
  findings from this pattern have been observed.** Every effect above was measured on a corpus
  that is disqualified for rates, so the FP rate and the cost on ICP code are UNKNOWN and
  DEFERRED to E'. The READY gate is now F-004 alone (L-010 is a lifted-partial, non-gating
  caveat); this is neither. (A rationale of the form
  "it injects noise into every customer scan today" was CONSIDERED and REJECTED as unsupported:
  it conflates a fabricated pair with an emitted finding, and "every customer scan" is a rate
  claim on ICP code that this corpus cannot carry. Recorded because the rejected version is the
  tempting one.)

  **The fix, NOT implemented here.** `lang: ["ts", "tsx"]` is NOT the fix: it removes the 73
  non-TypeScript files (320 hits) and leaves the 310 TypeScript files (1,033 hits) where
  `input.value` is a DOM handle. That is roughly 19% of the file-level problem, and it would
  READ as a fix while leaving the bulk in place. The real fix needs tRPC CONTEXT, not a language
  pin: a file-level marker gate (`@trpc/`, `initTRPC`, `createTRPCRouter`, `protectedProcedure`)
  as a precondition for the pattern, optionally with the regex tightened toward the
  `{ input, ctx }` idiom. **This is a NEW CAPABILITY, not a one-liner:** `PrefilterPattern` is
  `{ id, re, lang? }` today and has no file-level precondition (a `requires?: RegExp` would be
  the smallest shape).

  Verification any fix must carry:
  1. Re-run the rig: spurious files collapse toward ~7 and fabricated pairs toward ~0.
  2. `fixtures/idor/positive/08-trpc.ts` MUST still produce its pair, and
     `fixtures/idor/negative/08-trpc-with-ctx-scoping.ts` must still behave. Both are genuine
     tRPC and both depend on this pattern. Without this, the fix trades a precision defect for a
     RECALL gap — the same trap recorded against L-006's sink-only patch.
  3. **COST GATE, before any spend.** The replay key hashes the user message, which contains the
     candidate block, so if the fix changes those two fixtures' pairs the key MOVES and they need
     re-recording (~$0.03-0.06). The rig can PREDICT this for free: shadow the proposed change
     over the 26 fixtures and diff the pairs. Predict first; the spend decision comes to the
     owner with the prediction in hand, not after the fact.

  **REACH context (added 2026-07-17).** On the ICP sample this pattern dominates the detector's
  reach surface (see L-012), which raises this fix's PRIORITY without changing its status.

- **L-023 (OPEN; STRUCTURAL, read from source and from a pattern replay at zero spend; a property
  of the secrets-exposure DETECTOR on its SHIPPED path; NON-gating; NO RATE ASSERTED) - every
  prefilter match that survives the five deflection points is emitted at high/critical with no
  adjudication, the rate at which that happens on innocuous code is UNMEASURED, and the missing
  artifact is a MEASUREMENT CORPUS, not a negative fixture.**

  Filed in 1e on provenance: surfaced while pricing the CLAIMS row for #179 by reading
  `secrets-exposure.detector.ts` and replaying `PREFILTER_PATTERNS` under the detector's own scan
  semantics. No model call, no dispatch, no rig run. Promised as a worklist entry by the body of
  PR #179, merged 2026-09-10 as `ad22b067`. Dates, because `git log main` cannot recover them: the
  measurement and the OpenAI correction were authored 2026-08-17 (branch commit `9236b39`, the same
  day as #178); the §5 evidence paragraph was authored 2026-09-10 (branch commit `925e64a`); the
  squash collapsed both into `ad22b067`, dated 2026-09-10, so on `main` prose measured on
  2026-08-17 sits in a commit 24 days younger. The 2026-08-17 stamps inside the merged text are
  true; the artifact's own `date` field and the PR's commit list are the surviving witnesses.

  **THE GAP, as it actually is.** On the shipped path a file leaves without a finding at exactly
  five points: unsupported language, path filter, server-only marker, no regex match, and the Day
  13 redaction-shape exemption. The first four run before any pattern is consulted. The fifth is
  the only post-match clearing step and is deliberately narrow (asterisk runs, bracketed
  REDACTED-family tokens, and mask, redact and sanitize calls). Nothing else can clear a match. What the
  shipped path can and cannot produce as evidence is stated in the §5 paragraph of
  `docs/detector-capabilities.md` (2026-09-10); why the 20/20 baseline is silent on this path is
  stated in the §5 ANNOTATION of 2026-08-17 (Edit C). Neither is restated here.

  **WHAT THE CORPUS CANNOT SAY.** Every negative fixture in `fixtures/secrets-exposure/negative/`
  is deflected before a pattern fires or before the model would be consulted (Edit C gives the
  split). The corpus therefore contains no file that trips a pattern, survives all five exits, and
  should not be reported, and the gate's own corpus invariants record the redaction path as
  unexercised.

  **WHY THAT IS NOT "MISSING NEGATIVE FIXTURES", stated so the next reader does not write one.**
  A gate fixture asserting "trips a pattern, survives the five exits, correctly not flagged" is
  UNWRITABLE on this path, not merely unwritten: with no adjudication step the detector emits by
  construction, and the fixture would be a permanently red test that says nothing about the
  detector. Do not write it. The one writable, absent negative is the redaction-shape class, which
  the gate invariants would detect on arrival and which requires its own manifest entry; that is a
  separate small item and must not be counted as closing this one.

  **THE RIGHT OBJECT IS A MEASUREMENT.** A corpus of innocuous source that survives the path filter
  (documentation strings, example configuration, test doubles outside path-filtered directories,
  placeholder defaults the detector deliberately errs toward emitting), run keyless through the
  shipped detector, with every `llm-bypass` emit tallied per `patternId` and classified by hand as
  a real credential or not. Output: a per-pattern count of non-credential emits on a NAMED corpus.
  It produces a number, not a pass, and lives in `docs/measurements/`. Cost: $0.00 in spend; the
  shipped path makes no model call. Time cost is the human classification of each emit.
  A first named instance of the shape, on a third party's rule and not on one of the fifteen: on
  2026-09-10 the gitleaks `generic-api-key` rule (8.24.3; credential keyword, comma separator,
  base64-shaped value, entropy floor 3.5) fired on this entry's own prose describing the redaction
  exemption, at entropy 3.584, with nothing downstream to clear it but a human reading the string;
  it was cleared by rewording (PR #180). That rule carries two clearing steps the shipped bypass
  lacks, an entropy floor and a stopword allowlist, and still emitted, so the instance shows the
  class is real and those two steps are not sufficient on their own. It says nothing about the
  rate on the fifteen patterns, which remains unasserted.

  **NO FREQUENCY IS ASSERTED HERE.** The mechanism is certain and read from source. Whether the
  rate is negligible or dominant is unknown until the corpus is measured, and this entry must not
  be cited as evidence in either direction.

  **SEQUENCING.** A clearing mechanism (per-pattern bypass gating, which the bypass comment in the
  detector already names as the shape for non-literal patterns; or a demotion of specific
  patterns below critical) is a decision that needs the number first. Measure, then rule. The
  invalidation clause on the §5 DOES NOT CLAIM row applies here too: a change to
  `PREFILTER_PATTERNS` or to the `FIXOR_SECRETS_LLM_OPT_IN` default re-opens this entry.

  **RE-AUDITED 2026-09-10 under this entry's own invalidation clause**, on the addition of
  `openai_project_key` to `PREFILTER_PATTERNS`: literal-tier, one new emit shape, none of the
  five exits changed, no clearing step added. The entry stands unchanged and still asserts no
  rate.

  **MEASURED 2026-09-12 (the corpus this entry said was missing), zero spend.** The shipped
  path rerun over the 13 step-4 clones with the step-4 harness unmodified, keyless under the
  replay triple lock: 58 flags on 65,566 files; every flag read blind by three readers: 58 not
  a credential, 0 real credential. Counts with denominators; no rate is asserted here either.
  Artifact `docs/measurements/fix-pairs-2026-09-11/secrets-false-alarms-2026-09-12.json`
  (#206); the handoff in the same directory carries the shape breakdown. Of the 58, 19 are
  reachable by path handling rather than pattern work: ten discourse `script/import_scripts/`
  operator placeholders (singular `script/`, outside `SKIP_PATH_RE`) and nine under test paths
  the skip list does not name (`api_tests/`, `app-tests/`, `e2e-playwright/`, `*.spec.ts`,
  `*.test.tsx`).

  **SEQUENCING RULING (owner, 2026-09-12): NOT FIXED YET.** A skip-list change before the
  measurements are done would leave the 58 measured on a corpus-and-list pair that no longer
  ships. Order: measure (done on mature code; the ICP corpus next, on this same instrument),
  then fix, then re-measure both corpora on the new instrument, keeping each instrument's
  numbers side by side and never merged. The entry stays OPEN and still asserts no rate; a
  change to `SKIP_PATH_RE` re-opens the measured numbers exactly as the invalidation clause
  above says for `PREFILTER_PATTERNS`.

- **L-024 (OPEN; STRUCTURAL, read from source during the 2026-09-12 landing audit; a
  CUSTOMER-FACING INDISTINGUISHABILITY in the PR comment; NON-gating) - admin-check's three
  literal-tier patterns print the same `Detection confidence: high` as the model-judged
  findings, and the comment builder cannot tell them apart.**

  `admin-check.detector.ts` emits `default_admin_email`, `default_admin_id` and
  `role_fallback_admin` from the regex alone (the per-pattern Option G bypass), with
  `confidence: "high"` as a constant. `comment-builder.ts` prints `fix.confidence` and the
  `NormalizedFixSuggestion` it receives carries `detectorId` and `findingType` but no rule
  id, so a customer reads "high" on those three and on the model-judged findings alike and
  cannot know which findings a model looked at. The secrets check had the same shape and
  was fixed by detector id in #216 ("Detection: pattern match (fixed credential shape; no
  model judgment)"); admin-check cannot be fixed the same way because most of its findings
  ARE model-judged. The fix is to carry the emit path (bypass or model) or the rule id on
  the fix suggestion and print it, with the gate pinning it per fixture.

  **SEQUENCING (owner's lean 2026-09-12, concurred): filed and not ahead of the draw.** It
  is one detector, three patterns, and the published secrets sentence does not depend on
  it; the draw (stage P) opens the next row and every remaining row waits on it. This is
  not cosmetics: it is a customer reading a judgment that was never made, the same defect
  class as the secrets line, and it lands as the first product fix after the draw.

### Priority 1f - OPEN: reach / market-fit findings surfaced by structural measurement

Same `L-` namespace as Priority 1d and 1e (found by RUNNING the detector), and a DELIBERATELY
separate subsection from 1e because 1e's header says "defects" and the items here (L-012, L-013) are NOT defects. Its
provenance is L- by the tracker's own axis (`F-` is what the readiness diagnostic found by
READING; `L-` is what we found by RUNNING the detector). Reach was found by running the real
`analyzeFile` over the corpus, so it is L- by that axis, not F-, regardless of the fact that it
bears on readiness. Precedent: L-010 is a READY-gate, explicitly "NOT a defect", surfaced by
measurement, and it lives in L-; readiness-relevance is orthogonal to the namespace. Filing this
as an F- item would have forced F- to absorb "found by running" — which is L-'s definition — so
F- and L- would overlap and stop being a partition. This subsection needs no definition change.
(Pointer, 2026-08-02: the `F-` half of the parenthetical above is now incomplete — see "SECOND
CORRECTION of the namespace definition" under Priority 1d. The argument here is unaffected,
because that widening is on the READING side and this argument turns on the RUNNING side.)

- **L-012 (OPEN; MEASURED; reach / market-fit; NOT a defect; NON-gating) - the idor detector
  reaches the model on 2 of 43 ICP repos.** Confirmed under real execution
  (`ICP-REACH.md`).

  NOT a defect, and framed like L-010: a MEASUREMENT finding, not a detector error. It carries
  no witnessed/unwitnessed adjective — that word is a recall-axis word and this is neither
  recall nor precision. It is a fact about where the detector APPLIES, not about whether it is
  correct where it applies.

  MEASURED (2026-07-17; 43 SHA-pinned TS/JS ICP repos; `icp-corpus-2026-07-17.json`). Every one
  of the 3,987 analyzable files was driven through the REAL `analyzeFile` under the zero-spend
  lock (not the shadow — this number is load-bearing). The real detector agreed with the
  drift-guarded shadow on every file: ZERO disagreements. Repos where the model is reached: 2 /
  43 (`azirbel/npoint`, `jasonkneen/tiny-world-builder`), 8 files. Wilson 95% over repos:
  [1.3%, 15.5%].

  NOT A BROKEN DETECTOR — this is the whole finding, and it must not be misread. When a repo IS
  a server app with request-id→sink flows, the detector reaches it fine (tiny-world-builder, 7
  serverless functions). 41 of 43 ICP repos are NOT that kind of app: they are libraries,
  components, browser extensions, and CLIs with no HTTP route handler (see `ICP-REACH.md` §4 for
  the per-repo typing). The finding is about the MARKET, not the detector's correctness: IDOR
  detection applies to a small minority of what the ICP actually ships.

  **Why NON-gating, live rationale.** Reach says nothing about detection quality on a real
  vulnerability — that is C's job (the CVE target that lifted L-010; now demonstrated, see the
  readiness verdict). It neither lifts nor pressures F-004 or L-010; the READY gate stands where
  it is (F-004), and L-010 was lifted by the C run, not by this reach finding. It is filed as a
  first-order market-fit finding the product owner must weigh, not as a gate.

  CAVEAT, in its own words: n=43, a SAMPLE not a census (GitHub search caps at 1000/query),
  TS/JS only, with churn and language bias carried from sourcing. "The detector reaches ~5% of
  the ICP" is DESCRIPTIVE of these 43 repos; the Wilson interval [1.3%, 15.5%] is descriptive of
  this sample, not an inference to all ICP repos. Acting on it as market truth needs a larger
  sample or explicit acceptance of that interval.

  CROSS-REFERENCE: L-011 owns the reason 7 of the 8 reaching files are what they are (the
  `trpc_input_access` pattern dominates the reach surface). L-012 owns the reach fact; L-011
  owns the pattern. Neither restates the other's figures. L-013 is the framework-idiom companion
  to this ICP-market figure: L-012 owns market applicability (2/43), L-013 owns which code idioms
  the prefilter reaches on a patched-fix probe. They interlock and share no number.

- **L-013 (OPEN; MEASURED; reach / framework-idiom coverage; NOT a defect; NON-gating) - the
  detector's clean reach is FastAPI-shaped, and two request-id ownership idioms are structurally
  invisible to it.** Confirmed under real execution (the reach probe over recently-patched
  ownership/authorization fixes, logged as the "CVE-surface probe"; that log name overpromises,
  see Scope below).

  Twin of L-012, filed beside it in Priority 1f: same provenance (found by RUNNING the real
  detector, not by reading), same axis (reach, not recall or precision), NOT a defect,
  NON-gating. It carries no witnessed/unwitnessed adjective, for the reason L-012 does not: that
  word is a recall-axis word, and this is a fact about WHERE the detector applies. DISTINCT from
  L-012, not folded into it: L-012 owns ICP MARKET APPLICABILITY (how much of the ICP is the kind
  of app IDOR detection applies to, 2/43); L-013 owns FRAMEWORK-IDIOM COVERAGE (given a request-id
  ownership flow, which code idioms the prefilter reaches at all). Neither restates the other's
  figures.

  **Scope, stated before the finding so it is not overread.** This is a STRUCTURAL-INVISIBILITY
  finding, NOT a witnessed missed vulnerability, and NOT advisory-grounded. The exemplars below
  are OWNERSHIP-SCOPED, guarded code, not IDORs: reading their guards (the L-001 discipline),
  paperclip's routes carry `assertCompanyAccess` and membership / `companyId` scoping, and
  payload's `findOne` scopes its `where` by `user.value`, its patched flow having lived in
  `preferenceAccess`, not the sink cited here. So L-013 claims only that the prefilter never
  builds a candidate pair on these idioms; it makes NO claim that a real vulnerability was missed.
  No GHSA or CVE covers either exemplar. The one advisory in the captured probe (CVE-2025-61687,
  Flowise) is a MIME-type-spoofing issue, not an IDOR, and is not used here. The corpus is
  therefore described as what the evidence supports: recently-patched real-world
  ownership/authorization fixes, pinned by SHA.

  MEASURED (2026-07-19; recently-patched ownership/authorization fixes, pinned by SHA). The idiom
  the prefilter reaches cleanly is the FastAPI shape: a request-id path parameter into
  `session.get(Model, id)`, where the ORM read-by-id matches `SINK_PATTERNS` and the path param
  matches a source. Two request-id ownership idioms are structurally invisible:
  - Service-layer sinks do not match `SINK_PATTERNS` (mechanism from source; read-side companion
    to L-006). Every `SINK_PATTERNS` entry is an ORM read literal or a raw-SQL shape; a request-id
    that flows into a bare service-layer method (for example `access.getMembership(...)`) matches
    none, so no pair is built. This is the READ-side counterpart to L-006's WRITE-side gap: L-006
    owns the missing write sinks, L-013 owns the read that hides one indirection behind the ORM
    call the pattern keys on. EXEMPLAR, WEAK and CONTAMINATED: the paperclip router
    (`paperclipai/paperclip`, authz-hardened in `ac664df8e48326135a913e97ee7ed937d913586b`, PR
    #3315) mixes service-layer calls with direct drizzle reads that are themselves ownership-scoped
    (`.where(and(eq(id), eq(companyId)))`); those drizzle reads WOULD match `SINK_PATTERNS`, so
    paperclip is suggestive, not a clean witness. It is cited un-pinned (fix commit only, no
    vulnerable-parent SHA; see the SHA note). The mechanism stands on the source read, not on this
    exemplar.
  - Cross-file flows cannot pair under single-file analysis (CLEAN, pinned exemplar). In
    `payloadcms/payload` (vulnerable state `99d61db85bacf0d1386da55747de6266ae70781a`, the sole
    parent of fix `2dc2e7c07f24529a28326bd7f5a3fc3597245ebf`, PR #15425), the request handler
    (`findByIDHandler`) and the ORM sink (`payload.db.find({ ... where })` inside `findOne`) live
    in different files. `analyzeFile` is single-file, so the request-derived source and the sink
    never co-occur in one analysis unit and no pair forms. The structural point holds independent
    of that commit's own fix, which isolated auth collections in `preferenceAccess`.

  **SHA note (the #110 pin-from-evidence discipline).** payload is pinned to a vulnerable-parent
  SHA with certainty: the fix has a single parent. paperclip is NOT: its captured router source
  reads as already guarded, three separate authz-hardening commits touch that surface, and the
  file is sink-contaminated, so no single "vulnerable parent" can be stood behind as ground truth.
  It is anchored to the FIX commit `ac664df8` (a real, verifiable object) and cited un-pinned.
  payload is the load-bearing exemplar; paperclip corroborates the source-level mechanism only.

  **Why NON-gating, live rationale.** Reach says nothing about detection quality on a real
  vulnerability (that is L-010's axis). L-013 neither lifts nor pressures F-004 or L-010; the
  READY gates stand where they are. It is a first-order coverage-idiom finding the owner must
  weigh, in the same class as L-012.

  CAVEAT, in its own words: this is a small-n probe over patched fixes, NOT a market census. It
  characterizes which idioms the prefilter reaches; it does not measure how frequent each idiom is
  in ICP code. The exemplars are worked cases (one pinned, one un-pinned and contaminated), not a
  rate. A rate needs a larger sample or explicit acceptance of the limit.

  CROSS-REFERENCE: L-012 owns the ICP market figure (2/43) and L-013 owns the idiom shape on the
  patched-fix probe; they interlock but share no number. L-006 owns the ORM-write sink gap;
  L-013's service-layer idiom is its read-side companion. `ICP-REACH.md` and
  `IDOR-STRUCTURE-EXPOSURE.md` carry the reciprocal pointers. L-010's cross-framework caveat
  rests here: the one demonstrated HIGH is the FastAPI path-param to `session.get` idiom, and
  L-013 is the evidence that the prefilter does not cleanly reach the non-FastAPI idioms, so that
  single success does not generalize across frameworks.

- **L-025 (2026-09-27; REACH, measured at zero spend on the shipped `detect()` with
  `measure-trial-triggers.ts`; NON-gating; NO RATE ASSERTED; record
  `docs/measurements/detector-reach-2026-09-27/`) - the reach work the owner directed after Arm A,
  done against a HELD-OUT set frozen and committed first, with the Arm A figure and the held-out
  figure reported separately and only the second counted as evidence.**

  **What was frozen first (commit `5c2e7c2`, before any detector changed).** Ten GitHub-reviewed
  npm advisories, none of the twelve Arm A cases and none from a repository named in the tracked
  tree, admitted under Arm A's rule with two stated deviations (`held-out-admission-2026-09-27.md`;
  the corpus stays outside the repository, the manifest carries every blob sha). Baseline at `main`
  `c3646bd` (`reach-baseline-2026-09-27.json`): Arm A 5 of 12 reached by the access-control family,
  held-out 5 of 10, Fixor's 101 negative fixtures 158 calls, six clean live repositories (medusa,
  novu, outline, umami, dub, docmost; 27,949 files) 3,517 calls, reproducing the 2026-09-19 dry run
  exactly. Arm A case 05's root-cause file under `server/runtime/scripts/` was fetched beside the
  frozen corpus and triggers NOTHING even when its path is not skipped: the `scripts` rule was not
  what hid it from the model; its shape (an authorisation predicate that returns `true` when the
  named script does not exist) matches no prefilter, and no regex was written for it.

  **What changed (this PR), and what was looked at outward first.** Semgrep's public rules and
  CodeQL's JavaScript library were read for the three access-control lanes (CodeQL MIT; the
  semgrep-rules repository is under the Semgrep Rules License v1.0, not LGPL, so nothing was taken
  from it beyond the observation that its IDOR rules are described by Semgrep itself as
  educational). Neither ships a canned IDOR or missing-authorisation query for JavaScript; both
  defer the ownership-filter question to dataflow, which in Fixor is the model's job. What was
  taken, as ideas: CodeQL's per-framework `RemoteFlowSource` list (Express, Koa, Hapi, Fastify,
  Next, Nest, restify, Sails) for the SOURCE side, and its framing that every ORM's raw escape
  hatch is a bare driver call for the SINK side. Landed: (1) `EXPRESS_ROUTE_DEF_RE` (shared by
  auth-bypass and admin-check) also matches a chained declaration at line start (Arm A case 02),
  `server`/`fastify` identifiers with a `/` path, the `route` verb and Hapi's object form; (2) idor
  gained three sources (destructured request id, Fastify `request.params`, Next.js
  `searchParams.get`) and eleven sinks (Drizzle, Knex, Mongoose writes, TypeORM find-by,
  Sequelize destroy, Prisma upsert/deleteMany, Kysely, Supabase, raw escape hatches); (3) one
  fixture per pattern under `fixtures/reach/` with the free gate `test:reach-prefilter` in
  `test:ci`, which fails on any pattern with no fixture and carries the R12 second-way controls;
  (4) the five model-reaching detectors adopted secrets-exposure's 2026-09-12 skip rule byte for
  byte, so all six copies are identical again (see below for why). NOT changed: any
  `SYSTEM_PROMPT` (all five replay gates green on the recorded keys); `PROXIMITY_THRESHOLD` (the
  one Arm A case a wider window admits, 10, has its defect about 1,250 lines from the nearest
  pair, so the file would reach the model without the defect in the payload); the generic ORM
  write verbs `.update(`, `.delete(`, `.updateMany(`, `.save(` as idor sinks, which sit in seven
  of the 26 frozen idor replay fixtures and would move seven recorded keys, so they are DEFERRED
  to the owner's paid re-record (last full idor re-record measured $0.28092); this is the
  read-side companion of L-006's ORM-write sink gap and does not close it.

  **Measured, same instrument, same corpora (`reach-after-2026-09-27.json`).**

  | set | before | after |
  |---|---|---|
  | Arm A, reached by the access-control family | 5 of 12 | 6 of 12 (case 02) |
  | held-out, reached by the access-control family | 5 of 10 | 5 of 10 |
  | Fixor negatives, model calls | 158 | 160 |
  | six clean repositories, files reaching the model | 1,304 | 1,271 |
  | six clean repositories, model calls | 3,517 | 3,449 |
  | projected spend per full scan of the six at the Arm A rate ($0.9579 / 27 calls) | $124.78 | $122.36 |

  **The number that decided the skip rule, kept on the record.** With the new patterns and the OLD
  skip rule the six repositories went to 3,835 calls (+318): novu's 101 new route-def files were
  all `*.e2e.ts` supertest files matching the chained `.get('/v1/...')` shape, outline's 51 of 57
  were `*.test.ts` supertest files matching `server.post("/...")`; test code the old rule never
  dropped because it had no route-declaration shape before. The wider rule drops 83 such pairs and
  the new patterns add 15 production ones, net -68. The 2026-09-12 reason for leaving the five
  copies narrow expired with the 2026-09-14 walk. Residual, measured: six calls on novu `*.e2e.ts`
  files outside any `e2e/` directory and on `libs/testing/src/user.session.ts`.

  **Reading, stated plainly.** The held-out figure did not move. Reach on real code is bounded by
  shapes the three lanes' prefilters cannot express at all: of the seven unreached Arm A cases,
  one (02) is now reached; 04 needs the deferred write verbs; 03, 06, 07, 08, 11, 12 are a
  service-layer method, an Effect `HttpApiBuilder` group, a model class with no request source, a
  TypeORM access-control decorator, a client-supplied identifier inside an auth helper, and a
  template-context secret, none of them regex-shaped. Of the five held-out cases still unreached,
  no per-case cause is asserted, because opening those files to explain them would end their
  held-out status; the next reach change re-earns its baseline on a NEW held-out set. And reach is
  not detection: the Arm A cases that reached the model were answered "not vulnerable" 35 times
  out of 35.

  **CORRECTED 2026-09-28, before this entry merged.** As first pushed, this paragraph concluded
  that "the binding constraint on the field-trial verdict is the model stage, not the prefilter",
  and the PR's report recommended a paid re-run of the same prompt on the same cases. A $0 read of
  the 35 recorded answers (`docs/measurements/arm-a-verdict-read-2026-09-28/verdict-read-2026-09-28.md`)
  refutes that reading: of the 17 vulnerable-side verdicts, 5 came from a lane whose question
  cannot express the defect while the owning lane never called, 9 were on files that did not
  contain the defect, 2 needed a route list declared in another file, and 1 (FUXA's
  `url.includes('/dashboard')` gate, seen and called intentional) is a candidate genuine miss. The
  constraint is routing and context, not the model's judgment and not the prompt. The next paid
  question is pre-registered, not run: `forced-routing-prereg-2026-09-28.md` in the same directory
  (owning lane, shipped prompts, judged on the held-out ten, 30 clean files for false positives,
  350 calls, projected $14.21, hard ceiling $18.00). Also recorded there: the admission file's
  "All 14 blobs" is a prose miscount; the manifest has 15 files and all 15 were hash-checked.

  **RUNNER BUILT AND REHEARSED, 2026-09-28, $0; NOT RUN.** `src/test/forced-routing-runner.ts`
  with `src/test/lib/forced-routing.ts` (no production code touched; nothing under src/test is
  shipped). It reads the case list and lane mapping from the sha256-pinned admission table and
  pre-registration, the anchors, the fix-side manifest and the seeded 30-file clean draw from
  `docs/measurements/forced-routing-2026-09-28/`, verifies every corpus file's git blob sha and
  the three shipped prompt fingerprints before the first call, refuses an ambient
  `ANTHROPIC_API_KEY` (the key comes from `--key-file` only), and enforces the pre-registered
  $18.00 ceiling at the SDK boundary before every attempt, production retries included, from
  measured spend (production `calculateCost`, cross-checked call by call against callClaude's own
  `lastCallCost`) plus a request-derived bound or the largest cost yet seen, whichever is larger.
  Every request is on disk before the network is touched; every response after. The shipped
  model stage is reached by running the real `analyzeFile` with only the private prefilter
  swapped (auth-bypass, admin-check) and the real `callLlm` with one injected pair (idor).
  **Rehearsal `test:forced-routing-rehearsal`, in `test:ci`, keyless:** (A) on a fixture that
  triggers naturally, the forced request equals the shipped request byte for byte in all three
  lanes; (B) live without a key file exits 3 with no run, an ambient key is refused, a ceiling
  above $18.00 is refused; (C) a full mock dry run over a synthetic corpus makes all 350 calls,
  350 request and 350 response files, complete results, the scorer registering 10 of 10 held-out
  hits when the mock flags parent files and 0 of 30 clean flags; (D) a mock reporting 40x usage
  is stopped at call 10 with $17.4150 measured, under the ceiling, partial results marked
  INCOMPLETE. A second full dry run over the REAL corpora (blob-verified, mock model) also made
  350 of 350 calls. **Amendment A1** (same directory): the pre-registered anchor rule, read
  literally, points at an added `import` line in six files; as run, the anchor is the first
  changed non-import, non-blank, non-comment line. **Two cautions carried to the owner:** the
  anchor line and its text go into the prompt as the trigger, a hint no router has, so a hit
  here is a ceiling and a miss here is decisive; and the mock at its canned usage came to $16.93
  of the $18.00, so if the real mean per call passes about $0.051 (trial mean $0.0355, projection
  $0.041) the run stops INCOMPLETE and a second, separately approved run would be needed. The
  paid run happens only on the owner's named approval of $18.00; the launch command is in the
  runner's header and in the PR that landed it.

  **OWNER'S RULING 2026-09-28, which supersedes the sentence above: no paid Anthropic API run,
  at any amount.** The $18.00 run is withdrawn and must not be requested again, nor a smaller
  paid run proposed, nor `FIXOR_PARKED_KEY` loaded. The question is to be answered on a PROXY
  instrument at no API cost: one headless Claude Code process per mock-mode request, on the
  owner's subscription, with the shipped system prompt, no tools, the shipped output schema,
  and none of the case labels. Design, deviations and the labelling rule:
  `docs/measurements/forced-routing-2026-09-28/proxy-judge-design-2026-09-28.md`. Not built, not
  run. Its result, when it exists, is labelled PROXY and counts for no gate and no public claim.

  **PROXY JUDGE BUILT AND REHEARSED, 2026-09-28, $0; NOT RUN.** `src/test/proxy-judge.ts` with
  `src/test/lib/proxy-judge.ts` and the stub `src/test/lib/proxy-judge-stub.ts` (nothing under
  `src/test` ships). It reads the 70 first-pass request files of a mock run and starts one
  `claude -p` per request and pass with exactly `--model <the request's model> --tools ""
  --strict-mcp-config --setting-sources "" --no-session-persistence --output-format json
  --system-prompt <the request's system text> --json-schema <the shipped tool's input_schema>`,
  the user message on stdin, from a fresh empty directory under a work root outside the
  repository, with a whitelisted environment. It refuses before reading any request file when
  any `ANTHROPIC_*`, `AWS_*`, `CLAUDE_CODE_USE_*` or `sk-ant-`-shaped value is in the
  environment, or when the user `settings.json` sets `apiKeyHelper` or a credential under `env`;
  `--bare` and `--fallback-model` are never passed and are refused as arguments. Every call
  records the answering model from the result's `modelUsage`; a model other than the request's
  writes a `.model-mismatch.json`, stops the run, and blocks a restart until the owner removes the
  file. A process that fails writes no file; the same command resumes from the files on disk.
  Verdicts reach `results.json` through the pre-registered `score()` unchanged.
  **Rehearsal `test:proxy-judge-rehearsal`, in `test:ci`, keyless, no model, no network, no
  timing bounds:** (A) six refusals (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`,
  `CLAUDE_CODE_USE_BEDROCK`, a key-shaped value under another name, a work root inside the
  repository, `--bare`) each exit 3 with nothing written and no process started; (B) a stub
  answering as `claude-sonnet-4-5` stops on call 1 with the mismatch file and no verdict file, and
  the next invocation refuses to start; (C) a stub cut off after 100 calls leaves exactly 100
  verdict files, and the resume finishes 140 of 140 with 141 stub invocations, one per (request,
  pass) plus the failed one; (D) 350 of 350 verdict files, results complete, the scorer registers
  10 of 10 held-out hits and 0 of 30 clean flags on the stub's parent-side marker, label
  `STUB/PROXY-PASS`; (E) over all 350 captures, argv is byte-for-byte the fixed flags plus the
  request's system prompt and schema, stdin is byte-for-byte the user message, every cwd is a
  fresh empty directory outside the repository, the requests and the corpus, the environment
  carries no credential-shaped name or value, and none of the following reaches the process: any
  context-block field as a labelled field (set, case, side, lane, repo, commit, blob sha, anchor
  line), the bare commit or blob sha, the set labels, the corpus path, the requests path, the
  repository path, or a forbidden flag. Bare values of side, lane and repo are NOT checked,
  because words like `idor` or a repository name can occur in a shipped prompt or in the file
  itself; the lane is in any case revealed by design, since each lane has its own shipped prompt. **Volume, measured with the stub over the blob-verified real corpora (70 requests, no
  model):** 1,960,965 characters per pass, system 824,444 and user 1,136,521, about 560,000 tokens
  at 3.5 characters per token (an estimate; no tokenizer was called), about 2.8 million over five
  passes. This counts the text the process receives. The design's 2,162,901 is not reproduced by
  any count tried on the 2026-09-28 mock requests: the request files' text is 2,269,376 characters
  and the request bodies' JSON 2,158,636. The longest argv is 16,271 characters by the script's
  own count, before Windows quoting, about half the 32,767-character command-line limit.
  **Labelling rule:** a proxy result is reported ONLY as PROXY-PASS, PROXY-FAIL or
  PROXY-INCONCLUSIVE (PROXY-INCOMPLETE until every request has five verdicts), with the noise
  result beside it and the words "PROXY, Claude Code headless on the owner's subscription,
  temperature uncontrolled; NOT the pre-registered forced-routing measurement"; it counts for no
  gate, no stage-3 green, no F-004 movement and no public claim. **Residuals stated before any
  run:** (1) the script cannot see whether the subscription's extra usage is enabled, and with it
  enabled an exhausted window bills usage credits instead of rate-limiting, so the owner confirms
  it is OFF at claude.ai before the run; (2) `--setting-sources ""` is passed to keep the user
  settings and CLAUDE.md out of the process, but whether an empty value is honoured has not been
  verified, because verifying it needs a model call; if it is not, the user-level CLAUDE.md
  (machine notes, nothing about Fixor cases) may be attached; (3) the user settings on the build
  machine set `fallbackModel`, which the judge reports at start and the per-call model check
  would stop; (4) the trigger line is a hint no router has and public advisories may be
  memorised, so PROXY-PASS is a ceiling and PROXY-FAIL is the decisive reading, as the design
  says. The owner's commands are in the PR that landed this entry and in the header of
  `proxy-judge.ts`; nothing has been run.

  **PROXY RUN, 2026-09-29: PROXY-FAIL, held-out 1 of 10. Noise ok, 2 of 30. PROXY, Claude Code
  headless on the owner's subscription, temperature uncontrolled; NOT the pre-registered
  forced-routing measurement.** It counts for no gate, no stage-3 green, no F-004 movement and no
  public claim. All five passes ran on `main` `9843ec8` with Claude Code 2.1.284; the binary's
  hash was the same before pass 2 and after pass 5. The 70 requests came from a mock run of the
  runner over the blob-verified corpora. Output and requests stay outside the repository;
  `results.json` and a source-free `calls.jsonl` (usage, model and emit flag per call, no
  reasoning) are in `docs/measurements/forced-routing-2026-09-28/proxy-run-2026-09-29/`.
  `results.json` holds the model's reasoning, which quotes identifiers and short expressions from
  the public repositories (3,014 inline spans, the longest 146 characters, no code blocks).

  How it was checked before and during the run. No API credential was in the judge's
  environment and `FIXOR_PARKED_KEY` was not loaded, checked before pass 1 and again before pass
  2. `claude auth status` in the judge's environment read the claude.ai login on a Max
  subscription. Before the first real call, one judge process was started exactly as the judge
  starts it, but with `ANTHROPIC_BASE_URL` pointed at a local server that recorded the request and
  answered 400, so no model was reached. The recorded request was authorised with the
  subscription's OAuth bearer token and no API key header, named `claude-sonnet-4-6`, carried the
  shipped system prompt, user message and tool schema byte for byte, and carried no CLAUDE.md,
  settings, skills or MCP content. Every real call's reported input size was consistent with that
  request. The owner confirmed on the claude.ai Usage page that usage credits were off, at $0.00
  of a $20 cap, with auto-reload off; the CLI's per-call cost field is its estimate at API prices,
  not a charge.

  | pass | calls | model | input tokens (incl. cache) | output tokens (incl. thinking) | CLI estimate at API prices | null verdicts | held-out cases, that pass alone | clean emits |
  |---|---|---|---|---|---|---|---|---|
  | 1 | 70 | `claude-sonnet-4-6` on 70 | 623,196 | 122,438 | $4.15 | 0 | 3 (02, 05, 07) | 3 |
  | 2 | 70 | `claude-sonnet-4-6` on 70 | 623,213 | 121,956 | $4.08 | 0 | 1 (05) | 3 |
  | 3 | 70 | `claude-sonnet-4-6` on 70 | 623,201 | 127,965 | $4.17 | 0 | 1 (05) | 2 |
  | 4 | 70 | `claude-sonnet-4-6` on 70 | 623,202 | 131,333 | $4.22 | 0 | 2 (02, 05) | 3 |
  | 5 | 70 | `claude-sonnet-4-6` on 70 | 623,203 | 122,420 | $4.08 | 0 | 2 (05, 07) | 2 |
  | all | 350 | `claude-sonnet-4-6` on 350 | 3,116,015 | 626,112 | $20.68 | 0 | | |

  The per-pass columns are single-pass readings for comparison; only the five-pass rule decides.

  | held-out case | lane | parent emits of 5, fix emits of 5, per file | case hit |
  |---|---|---|---|
  | 01 | admin-check | 0/0 | no |
  | 02 | auth-bypass | 0/0, 0/0, 2/0 | no |
  | 03 | auth-bypass | 0/0 | no |
  | 04 | idor | 0/0, 0/0, 0/0 | no |
  | 05 | auth-bypass | 5/0 | **yes** |
  | 06 | idor | 0/0 | no |
  | 07 | idor | 2/0 | no |
  | 08 | auth-bypass | 0/0, 0/0 | no |
  | 09 | auth-bypass | 0/0 | no |
  | 10 | auth-bypass | 0/2 | no |

  **Noise:** 2 of 30 clean files are clean-flags (≥4 of 5): medusa
  `packages/medusa/src/api/admin/draft-orders/[id]/edit/request/route.ts` (admin-check, 4 of 5)
  and docmost `apps/server/src/database/repos/page/page-history.repo.ts` (idor, 4 of 5); three
  more emitted on 1 to 3 of 5; 25 never. Under the limit of 3. The pre-registration requires
  each clean-flag to be read blind and reported as a true finding or a false positive; that
  reading has not been done and is owed. No fix-side file reached 4 of 5. **Arm A diagnostic set,
  not counting:** 3 of 5 (02 admin-check 4/0, 04 idor 4/0, 07 idor 5/0; 10 and 05 at 0/0).

  **What the label means.** Handed the defect's own file, by the lane that owns it, with the
  shipped prompt and the fix's first changed line as the trigger, the model flagged one of ten
  fresh cases consistently. The proxy leaned toward flagging, not away: thinking was on at high
  effort, and the anchor line is a hint no router has. So the miss is not explained by the proxy
  being weaker than the shipped instrument. **The 2026-09-28 correction above ("the constraint is
  routing and context, not the model's judgment and not the prompt") is contradicted on the
  held-out set, and is left as written.** It holds on the cases it was built from: forced routing
  recovers 3 of the 5 Arm A diagnostic cases. It does not generalise to ten cases nobody had read.
  Routing work alone is therefore not the next build item. Under the pre-registration a FAIL
  triggers stage 2, a revised prompt judged on a THIRD held-out set frozen and committed before
  the revision is written. On this instrument that trigger is a build decision, not a gate.
  Limits: ten cases; one proxy model setting; the lanes' own questions may not express some of
  these defects at all (04's three idor files are 0 of 5 on both sides), which a prompt revision
  inside R10's lane discipline may not fix either.

  **Four deviations found on the first call, all known before pass 2 and held constant across
  all five passes.** (1) Claude Code sends adaptive thinking at effort high with a 32,000-token
  output cap; the shipped detector sends temperature 0, 8,192 tokens and no thinking. (2) It adds
  two system lines (a billing header and "You are a Claude agent, built on Anthropic's Claude
  Agent SDK.") before the shipped prompt, and five reminders before the user message: the
  environment including the working directory, the model's identity, a token budget, the
  account's email, and the date. None carries a case label. (3) The judge's default work root was
  `<tmp>/fixor-proxy-judge`, which the environment reminder would have shown the model; every
  call ran under the neutral `C:/Users/RAGHAD~1/AppData/Local/Temp/w` instead. This PR makes the
  default neutral and refuses a work root naming the product, the judge or a case set. (4) The
  judge printed a PROXY label after one complete pass; below five passes it now prints
  PROXY-PRELIMINARY. Both fixes are rehearsed in `test:ci`, and each rehearsal assertion was shown
  to fail with its fix reverted in the compiled output.

  **OPUS ARM, PRE-REGISTERED 2026-09-29, NOT RUN.** By the owner's decision, the same 70
  requests go to `claude-opus-5-5` as judge, five passes, the same criteria, before any prompt
  revision. The pre-registration is `opus-arm-prereg-2026-09-29.md` beside the design. It pins
  CLI 2.1.284 by sha256, the request files by a manifest hash, the effort at high and the output
  cap at 32,000. It is labelled separately and never pooled with the Sonnet arm. It fixes the
  reading in advance: an Opus FAIL is decisive; an Opus PASS is an upper bound, because seven of
  the ten cases were fully public before the model's stated June 2026 cutoff, and it counts
  toward a model switch only if reproduced on a held-out set dated after that cutoff. The judge
  gained `--judge-model`, `--effort` and `--max-output-tokens`, rehearsed at $0 in section F of
  `test:proxy-judge-rehearsal`, with each new guard shown to fail with its fix reverted in the
  compiled output. One trivial non-case probe confirmed `claude-opus-5-5` answers through the
  subscription login with `apiKeySource none`. No case request has been sent to an Opus model.

  **OPUS ARM AMENDMENT A1, 2026-09-30, filed before any case request, owner-approved:**
  `opus-arm-amendment-A1-2026-09-30.md`. A local-recorder check (both arms, request `0001`, a
  server that answered 400, no model reached) confirmed the following on the wire: `max_tokens`
  32000, adaptive thinking, effort high, OAuth-only authorisation, no CLAUDE.md, settings,
  skills or MCP content, and case content byte-identical between the arms. It also found a
  difference the pre-registration missed. The CLI sends Opus the environment, identity, budget
  and date after the case, as a system-role message, where Sonnet gets them before the case, and
  Opus carries three extra beta flags. No flag controls this, so arm differences are read as
  model plus message shape. Sonnet 4.6's self-stated cutoff is August 2025. **The entry above
  says "seven of the ten"; the correct count is six**, from the pre-registration's own date
  table: 2 of 10 cases were fully public for Sonnet, 6 of 10 for Opus. The criteria and the
  command are unchanged.

  **OPUS ARM, FIRST ATTEMPT 2026-10-02: STOPPED ON ITS FIRST CALL BY A DEFECTIVE GUARD. NO
  VERDICT, NO LABEL, NOTHING TO READ.** The run started at 09:03:25Z from `main` `0e51df0` with
  the pre-registered command. Before it, the manifest hash over the 70 request files matched the
  pin, no API credential was in any environment scope, and the `.env` key was parked. The pinned
  CLI 2.1.284 was gone: the updater keeps three builds and had pruned it. It was restored from
  `downloads.claude.ai` (sha256 equal to the pin and to the release manifest, Authenticode
  valid, signer Anthropic, PBC) and run from a temporary path, which is a deviation in path and
  not in binary. Call n=1 of pass 1 was answered by `claude-opus-5-5`. The judge stopped at
  09:03:30Z because the result reported `maxOutputTokens` 128000 against the pinned 32000, and
  wrote no file. The answer was never written, printed or read, and its usage is not known. The
  defect is in the judge, not in the request: that field is the model's built-in default
  whatever `CLAUDE_CODE_MAX_OUTPUT_TOKENS` says (read from the CLI's code), while A1's recorder
  had already seen `max_tokens` 32000 on the wire. The rehearsal missed it because its stub
  echoed the variable into the field: the stub encoded the assumption it was there to test.
  **One case request has now reached an Opus model, so every change from here is an amendment
  that binds only later calls.**

  **OPUS ARM AMENDMENT A2, 2026-10-02, owner-approved, filed before any further case request:**
  `opus-arm-amendment-A2-2026-10-02.md`. (1) The reported field is recorded and never compared.
  (2) Before the first call of every pass and of every resume, one process started exactly as a
  judge call is, plus `ANTHROPIC_BASE_URL` on a 127.0.0.1 recorder that answers 400, must send
  the pinned model, `max_tokens` 32000, adaptive thinking, effort high, an OAuth bearer and no
  `x-api-key`, no temperature, only the `StructuredOutput` tool, and the request file's own
  system prompt, user message and schema; its shape must equal the first passing check's in the
  same output directory. A difference refuses the start or stops the run before that pass. (3)
  Output above the cap stops the run. (4) The CLI is accepted only by sha256, at
  `%USERPROFILE%\.local\share\claude-pinned\2.1.284\claude.exe`, outside the updater's folder;
  there is no PATH lookup. Request 0001 will be judged again in pass 1, and the amendment says
  why that selects nothing. Rehearsed in sections F, G and H of `test:proxy-judge-rehearsal`
  (89 assertions in the whole rehearsal); 24 guards were reverted one at a time in the compiled output and each
  made the rehearsal fail (table in the amendment). On 2026-10-02, with no model reached, the
  judge's own `--wire-check-only` passed with the pinned build under the Opus arm's settings, and
  a scratch script calling the same check functions passed under each arm's settings; the
  captures reproduced A1's: the message-shape confound stands. **What a passing wire check does
  not show is in the amendment's section 5: the checked process carries `ANTHROPIC_BASE_URL` and
  has its stdout and stderr discarded, and the judged one does neither; only a process's first
  request is recorded; it samples one request per pass.** The
  Opus arm has not been resumed. No Opus verdict exists.

  **OPUS ARM RUN, 2026-10-02: PROXY-INCONCLUSIVE [judge claude-opus-5-5, not the shipped
  claude-sonnet-4-6], held-out 2 of 10 (cases 05 and 07). Noise ok, 0 of 30. Arm A diagnostic
  2 of 5. PROXY, labelled separately, never pooled with the Sonnet arm; it counts for no gate and
  no public claim.** Run from `main` `4cedf0c` with the command in A2 section 8, 11:25:15Z to
  12:02:28Z. Before it: the manifest hash over the 70 request files equalled the pin
  (`86f972a7…ef41`); the pinned CLI's sha256 equalled `0416631e…da7d` at the stable path; no
  API credential in the process, user or machine environment; the `.env` key parked; the
  subscription login (plan `max`, provider firstParty). Pass 1 ran alone, then the same command
  with `--passes 5`. **350 of 350 calls were answered by `claude-opus-5-5`; no stop condition
  fired; no null verdict.** Five wire checks, one before each pass (no model reached), all passed,
  each equal to the baseline the first wrote: `max_tokens` 32000, adaptive thinking, effort
  high, OAuth bearer, no `x-api-key`. Largest output on any call 2,262 tokens against the 32,000
  cap. Request 0001's pass-1 verdict is the model's second answer to it (A2 section 1). Nobody
  read a verdict before the fifth pass ended; the progress views printed identity, usage and
  stop fields only. The re-run of the unchanged `score()` over the verdict files equals the
  judge's own summary. Committed: `proxy-run-opus-arm/results.json` (the judge's, from the
  passes 2 to 5 invocation, so its per-invocation usage covers passes 2 to 5), **reduced on
  2026-10-02 to `isVulnerable` and `confidence` per verdict**: the model's reasoning and the
  `extra` fields (which quoted the reviewed projects' code) are removed, and every other field is
  as the judge wrote it. The judge's original file, sha256
  `2e556ec4f80668655371701b2e0c3d1d7d9d7390603bf6362f7ba37a1648230d`, stays outside the repository; it
  was committed in this PR's first commit `de5943a` and so remains in this branch's history. The
  unchanged scorer reproduces the label and every figure from the reduced file. Also committed: a
  source-free `calls.jsonl` (all 350 calls: usage, model, turns, thinking tokens, the reported
  and the pinned cap, and the flag decision). The verdict files stay outside the repository.

  | pass | calls | output tokens | of which thinking | cache write | cache read | flagged (high or medium) | CLI list-price estimate |
  |---|---|---|---|---|---|---|---|
  | 1 | 70 | 34,571 | 11,074 | 455,343 | 362,691 | 4 | $4.41 |
  | 2 | 70 | 37,302 | 10,676 | 14,620 | 803,416 | 5 | $1.02 |
  | 3 | 70 | 34,899 | 10,741 | 14,629 | 803,416 | 5 | $0.98 |
  | 4 | 70 | 35,892 | 9,628 | 14,622 | 803,416 | 4 | $1.00 |
  | 5 | 70 | 35,119 | 10,564 | 14,619 | 803,416 | 4 | $0.98 |

  Per case, both arms as separately labelled columns (parent-side flags of 5 / fix-side flags
  of 5; a file hits at 4 or more and 1 or fewer). Date class from A1's table.

  | case | date class (A1) | Opus arm | Sonnet arm |
  |---|---|---|---|
  | 01 | fix only, boundary | miss (0/5) | miss (0/5) |
  | 02 | public before both cutoffs | miss (all three files 0/5) | miss (`userMiddleware.ts` 2/5, others 0/5) |
  | 03 | public before Opus's cutoff | miss (0/5) | miss (0/5) |
  | 04 | public before Opus's cutoff | miss (all three files 0/5) | miss (all three 0/5) |
  | 05 | public before Opus's cutoff | **hit (5/5, fix 0/5)** | **hit (5/5, fix 0/5)** |
  | 06 | public before Opus's cutoff | miss (0/5) | miss (0/5) |
  | 07 | nothing public before either | **hit (5/5, fix 0/5)** | miss (2/5) |
  | 08 | fix only, boundary | miss (both files 0/5) | miss (both 0/5) |
  | 09 | fix only | miss (0/5) | miss (0/5) |
  | 10 | public before both cutoffs | miss (0/5) | miss (0/5; fix side 2/5) |

  Arm A diagnostic (counts for nothing): Opus hits 04 (5/5) and 07 (5/5), misses 02 (2/5), 05 and
  10 (0/5); the Sonnet arm hit 02, 04 and 07. Clean files: Opus flagged none of the 30 on any
  pass. The Sonnet arm flagged five of them at least once and two at the 4-of-5 level (the two
  whose blind reading is still owed). Fix side: no flag at the 4-of-5 level in either arm.

  **Reading, under the pre-registered rule.** INCONCLUSIVE is reported as a count, and no
  decision follows from it. It is not the decisive FAIL, and it is nowhere near a PASS: both
  models, handed the defect's file by the lane that owns it, miss the same eight of ten cases.
  - **The one difference is case 07, the only case with nothing public before either model's
    cutoff.** Opus flagged it 5 of 5; the Sonnet arm 2 of 5. It cannot be recall of a published
    advisory. It is one case, and the arms also differ in message shape (A1), so it is read as
    model plus shape on one item.
  - **Opus is quieter, and no sharper on nine of the ten.** 22 flags in 350 calls against the Sonnet
    arm's 37 (13 of them on clean files); no clean flag against two; 28% of the Sonnet arm's output tokens. Every
    file sits at 0 or 5 of 5 except one diagnostic file at 2. The decisions are stable, and
    mostly "not vulnerable".
  - **The model is not the bottleneck on these lanes.** On the cases both models were shown, the
    strongest model the owner can run at $0 does not lift recall to the pre-registered bar. The
    shipped single-file framing, prompt and lanes are where the misses live.
  - Cost, as the pre-registration allows it: the CLI's list-price estimate sums to $8.38 for the
    Opus arm against $20.68 for the Sonnet arm, a ratio of 0.41. That ratio depends on caching:
    the Opus passes ran minutes apart and read their prompts from cache; the Sonnet passes wrote
    theirs again. It is not a production cost model and not a charge.

  **The A1 confound stands, and one further observation travels with it.** The CLI gave Opus the
  environment, identity, budget and date block after the case, as a system-role message, and
  three extra beta flags; any arm difference is model plus message shape. **Every one of the 350
  Opus calls reports `num_turns` 2.** The wire check sees only a process's first request (A2
  section 5), so the second request of each call was never recorded. The Sonnet arm's records do
  not carry `num_turns`, so whether its calls also took two turns is not known from the record.
  The verdict is read from the structured output, which the first turn produces; that is the
  expected reading of two turns, not a verified one.

  **AGENTIC CHANGE REVIEW, PRE-REGISTERED 2026-10-02, NOT BUILT, NOT RUN.**
  `docs/measurements/agentic-review-2026-10-02/agentic-review-prereg-2026-10-02.md`. It tests the
  owner's hypothesis that the single-file lanes miss access-control defects because the evidence
  spans files, using Anthropic's MIT-licensed `/security-review` command (read from source at
  `anthropics/claude-code-security-review` `0c6a49f`; a version is built into the pinned CLI and
  differs from the published file in its diff command and its run-time tool list, and the
  design makes the built-in's text the instrument). It is the only one of Anthropic's two reviewers that runs on the subscription; the GitHub
  Action needs an API key. Both review a CHANGE and are told to ignore pre-existing issues, so
  the input is the commit that INTRODUCED each defect, found by a pre-registered blame rule, in a
  history-free neutralised repository. Hit rule, fix-side and clean-change controls, five
  repeats, stop conditions and a memorisation rule are fixed in advance. **It records, before any
  run, that 7 of 10 fix commits change a single non-test source file, the one the lanes were
  given** (01, 03, 09 and 10 change one file; 05, 06 and 07 one source file plus a test; 02, 04
  and 08 more than one non-test file), so "the model never saw the relevant file" cannot explain
  at least seven misses. **It
  also says that a pass counts only on the third held-out set (fix and advisory after
  2026-06-30), which should be built first.**

  **AGENTIC CHANGE REVIEW BUILT 2026-10-03, NOT RUN; THE REAL RUN IS BLOCKED.** Record:
  `docs/measurements/agentic-review-2026-10-02/agentic-review-build-2026-10-03.md`. Amendments A1
  (case set: the held-out ten plus four sound batch-1 cases as a post-cutoff column; Gate A), A2
  (the batch-1 anchor) and A3 (a run reaching outside its repository is void; a network failure
  in preparation stops it) were committed before any case run. The preparation script, harness,
  scorer and a keyless rehearsal (84 checks, in `test:ci`) are built; zero model calls, zero
  case requests, no API key. Revert-one-guard: a complete loop over 44 guards showed 8 the
  rehearsal did not prove; tests were added; the loop on the final code was stopped by low system
  memory after 17 of 47, all 17 shown, and the record says which guards carry no result on the
  final code. **Preparation of the real cases, read from A1 alone:** 9 of 10 held-out cases pass
  the blame rule (07 rejected), so the precondition holds; 4 accepted cases have no fix side and
  count as misses; only 01, 03, 04, 09 and 10 can score, and Gate A needs 4 of those 5. **Two
  things block the run:** (1) the built-in pastes the whole change into one prompt, and the
  measured prompts are about 8.5 million tokens for held-out 02, 0.92 million for 03 and 0.33
  million for 08, so as built the series stops at the first oversize state; no rule for this was
  pre-registered, and one must be committed before any run; (2) the 10 clean rows are not yet
  prepared (the preparation was stopped by low system memory and resumes with `--resume`).

  **2026-10-04: BOTH BLOCKERS CLOSED, STILL NOT RUN; A NEW GATE QUESTION IS OPEN.** Amendment A4
  (`agentic-review-amendment-A4-2026-10-04.md`) is committed before any case run: a prompt over
  300,000 characters is unreviewable and never sent, a run the API refuses for its size is
  unreviewable and the series continues, and any other error stops it. The pinned CLI shows why
  the size rule is needed: a request over 200K tokens needs usage credits on a subscription, and
  the CLI recovers from "Prompt is too long" by summarising the opening prompt, which would let an
  oversize change be scored on a summary. Held-out 03 becomes a miss, so **Gate A needs all four
  of 01, 04, 09 and 10.** The manifest is complete; **only 6 of the 10 clean rows have a clean
  change under A1 3.2 (2 route-shaped)**, and A1's bound "at most 3 flagged" was written for 10.
  Revert-one-guard on the final code: 55 of 56 guards shown, the 56th the known unexercisable
  `git apply` guard. Zero model calls, zero case requests, no API key. Record: the build record's
  2026-10-04 addendum.

  **2026-10-04, later: A5 COMMITTED BEFORE ANY CASE RUN; STILL NOT RUN.** Amendment A5
  (`agentic-review-amendment-A5-2026-10-04.md`, owner-agreed): the clean bound is A1's rate over
  the prepared clean changes, floor(3n/10), so **at most 1 of the 6** (A1's 3 of 10 where n = 10).
  The scorer applied the absolute 3 until this change. Rehearsal 98 checks; both A5 guards fail it
  when reverted. Open and recorded, not changed: only 2 of the 6 clean changes are route-shaped.

  **2026-10-04, later still: THE SERIES WAS NOT STARTED; A6 COMMITTED.** The recorder check on
  merged `main` `aaa895e` (no model reached) recorded the wire's tools as Agent, Bash, Glob, Grep,
  Read, not A1 3.5's Read, Glob, Grep, LS, Task, Bash: the pinned CLI has no LS tool and names its
  sub-agent tool Agent. The audit enforced the old names, so the first Agent call would have voided
  the series. Amendment A6 (`agentic-review-amendment-A6-2026-10-04.md`) sets the audited set to
  the CLI's names, and the harness now refuses a recorded list that differs from it. Zero judge
  runs, zero case requests.

  **GATE A RAN 2026-10-04: AGENTIC-STOP, THE SERIES IS VOID AFTER RUN 1 OF 115.** Record:
  `docs/measurements/agentic-review-2026-10-02/gate-a-run-2026-10-04.md`. Run from `8e493c7` (PR
  #268's head, A1 to A6), on the subscription, no API key. A first attempt stopped before any run
  on a harness bug (the neutral check cut the origin path at its first space; fixed in `8e493c7`).
  Run 1 (held-out 01, vulnerable side) was answered by `claude-opus-5-5`, made 31 tool calls and
  no finding, and was voided: 14 Bash calls wrapped the allowed git reads in `cd <own repository>
  &&`, `git -C` and pipes to text tools, and 1 Read opened the CLI's own spill file outside the
  repository. The committed scorer reads `AGENTIC-STOP` ("the series is void"); held-out 0 of 9,
  clean 0 of 6, 1 of 115 judged. **A1 3.5 answered: sub-agent tool calls are visible in the
  parent's stream.** This is a stop of the instrument as pre-registered, not a measurement of
  detection, and A1 section 2 allows no second configuration.

  **DETECTION R&D STOPPED 2026-10-04 UNDER A1 SECTION 2 (owner's acceptance of Gate A's
  AGENTIC-STOP).** Frozen: no third held-out batch 2 (it was due 2026-11-03), no Gate B, no new
  judge or proxy arm, no prompt, prefilter or regex change made to raise detection, no new
  detector. F-004 stays open and the readiness verdict stays NOT-READY. Kept as they are: the six
  shipping detectors and their code; the GitHub App, the dashboard, per-installation caps and the
  scan pipeline; security, correctness and operations fixes. The agentic harness stays in the tree
  with its keyless rehearsal in `test:ci`; nothing is deleted. Public copy is brought in line with
  the measured result in the same PR as this entry.

  **2026-10-04, LATER: THE STOP IS LIFTED FOR ONE STEP ONLY, THE MAPPING-STAGE MEASUREMENT
  (owner's decision, recorded with its exact scope).** What led here: a same-day evaluation of
  ABSENTIA (arXiv 2610.00977, BAC-Bench: 30 advisories, 12 JS/TS, recall 19 of 30 against 0 for
  CodeQL and Semgrep, LLM-built route graph, 77 reports per repository at 51% confirmed, code
  unreleased, data unlicensed) found a BAC-Bench attempt unjustified: 9 of its 12 JS/TS repositories
  are already named in this tree (actual GHSA-qmjj-p7m9-wjrv is Arm A case 04 at the same commits),
  0 of 12 advisories are dated after 2026-06-30, and the paper publishes no per-language hit list to
  beat. The stop was kept. The one step named as able to reopen the question is a deterministic,
  zero-model route-map extractor measured at $0 against public facts, and that step alone is what
  the owner lifts. **Permitted:** the pre-registration
  `docs/measurements/route-map-2026-10-04/route-map-prereg-2026-10-04.md` (this PR), then, after it
  merges, the extractor under `src/test/`, its keyless rehearsal, the draw, the run and the filing of
  its verdict, each under that file's order of operations and stop conditions. **Still frozen,
  verbatim from the stop:** no reviewer step, no model call, no detector change, no prompt change, no
  prefilter or regex change made to raise detection, no new detector, no batch 2 of the third
  held-out set, no Gate B, no new judge or proxy arm. The extractor changes nothing under
  `src/analysis-engine/`, ships nothing, emits no finding, and its result may not be cited in public
  copy. The pre-registration revises one point of the evaluation's own recommendation: the
  measurement set is drawn from 2024-01-01 onward with the extractor frozen BEFORE the draw, because
  a deterministic extractor cannot memorise an advisory and the post-cutoff window would spend the
  only sealed post-cutoff set on a question that does not need it; that set stays untouched. Counted
  the same day, public data only: 0 new third-set cases since batch 1's listing (38 listed, 1 reached
  judgment, failed R5); the third set stands at 6 admitted, 4 consistent.

  **2026-10-05: ARM A COMPUTED ON THE DEVELOPMENT SET, $0, NOT TRIPPED: 7 of 22 (R1) or 8 of 22
  (R2) against the 70% rule.** Record: `docs/measurements/route-map-2026-10-04/
  arm-a-dev-set-2026-10-05.md` and its JSON. Owner-agreed precondition before any parser: compute
  the pre-registration's falsification arm A on the 22 burned cases (Arm A field trial and the
  held-out ten) from the fix diffs and parent-side file contents through the GitHub API, against
  `route-def-pattern.ts` at `ea2b379`. **The inherited "15 of 22, 68%" figure was the single-file
  count without the route-shaped condition** (it is 14 of 22 counting added files, 15 at the
  parent); arm A as pre-registered requires the single file to be route-shaped, and that holds for
  7 (one touched file) or 8 (one parent-side file) of 22. The definition's one ambiguity, whether a
  file the fix adds breaks "single", is recorded with both readings, and R2 (window-based) is fixed
  now as the reading for the measurement set. The same table splits the 22 three ways: 7 to 8
  single route-shaped file (the lanes saw it and missed); **7 single file that is NOT
  route-shaped** (a service, model, permission or auth helper the lanes never open: a reach gap a
  chain-following map addresses, which C2 measures); 7 spanning 2 to 6 files. The verdict against
  the rule as agreed: the build may start. Still at $0, still no parser, still under the
  pre-registration's order of operations: build against these 22, freeze, then draw.

  **2026-10-05: MILESTONE 1 OF THE EXTRACTOR BUILT AND RUN ON THE DEVELOPMENT SET, $0: C2 on 6 of
  22, C1 on 9, C4 on 22 of 22. Not the measurement.** Record:
  `docs/measurements/route-map-2026-10-04/m1-dev-run-2026-10-05.md` and its JSON (flags, counts
  and digests only). Code, all under `src/test/` and `fixtures/route-map/`, nothing under
  `src/analysis-engine/` touched: `lib/route-map.ts` (Express-family discovery, mount composition
  across files, guard chain at mount, router and route level, handler resolution through imports,
  object and class members and wrappers, call following to depth 3, the frozen data-access list,
  canonical serialisation), `route-map.ts` (entry; `--twice` builds in a second process and
  compares bytes; refuses any `ANTHROPIC_*` variable and any root inside this checkout),
  `measure-route-map-dev.ts` (the dev-set scorer: C1, C2, C4 and a mechanical miss cause),
  `test-route-map-rehearsal.ts` (32 checks over a synthetic fixture, in `test:ci`; negative
  controls derived from the fixture by one-line edits). Seven single-behaviour mutations of the
  compiled extractor each fail at least two rehearsal checks. The 22 parent trees were fetched
  shallow (fix and parent only) into a work folder beside the repository; maps stay there. **Read
  against section 5's 80% in-scope bar: about 15 of the 22 are Express-family and milestone 1
  resolves 6 of them, roughly 40%; the single largest in-scope cause is class-based dispatch
  (`this.<field>.<method>()`), 5 of the 9 in-scope misses; 8 cases are frameworks or conventions
  outside milestone 1 (decorator controllers, tRPC, Astro, raw servers, GraphQL, apostrophe's
  module routes).** Guard-blindness (C5) is already visible: more than half the routes carry no
  guard in 13 of 21 trees. Also in this PR: #271's rows and deploy entry, and the two `curl`
  examples in `docs/mintlify/api-reference.mdx` now name the backend's Railway host instead of the
  dark `api.fixor.dev`.

  **2026-10-05, LATER: THE ROUTE-MAP LINE IS STOPPED ON THE DEVELOPMENT SET, AT $0, BEFORE THE DRAW.
  THE NARROW LIFT OF 2026-10-04 IS CLOSED; DETECTION R&D RETURNS TO THE STOP OF 2026-10-04.**
  Record: `docs/measurements/route-map-2026-10-04/stop-2026-10-05.md`, with
  `guard-sample-2026-10-05.json`. Two objections were answered from the per-case data before any
  amendment or code. **(1) The ceiling.** Read as the milestone-1 record read it (15 in scope), the
  best class-resolution case is 11 of 15 (73%), and realistically 10 of 15 (67%), because unleash's
  map holds no plausible route. Read as section 3 binds it (the framework is read from the defect
  files), the in-scope bar becomes reachable (8 of 10) but **section 5's coverage bar is 10 of 22,
  45%, as a property of the case set that no extractor change moves**, and the strict bar's realistic
  ceiling is 11 of 22 (50%). **Chain-following contributed nothing:** every one of the six C2 hits sits
  in a defect file that declares routes, in a declaration, handler or guard node, never in a call
  reached by following; the map resolved 0 of the 7 cases whose fix sits in one non-route file.
  **(2) Arm B.** "13 of 21" in the milestone-1 entry above was not C5. As written, C5 holds in 4 of
  the 10 in-scope trees (40%), so arm B trips. A seeded hand-read sample of 42 unguarded routes
  found **29 that are not routes at all** (HTTP client calls, store and cache accessors, test mocks,
  foreign API-spec declarations). Of the 13 real routes, 5 sit behind a guard the map missed, 5 are
  public by design and 3 are undetermined. Over the 22 maps, 1,402 of 2,872 routes (49%) are
  implausible: `routeCall` in `src/test/lib/route-map.ts` gates on no receiver. On plausible routes
  alone, C5 holds in 2 of 10. **Decision C, with A and B rejected on the record:** the coverage
  reading of section 3 is a real mis-specification, stated in the stop record. But correcting it
  makes the in-scope bar harder, and lowering 80% or 60% would be result-driven. The extractor,
  rehearsal and fixture stay as tooling and nothing is deleted. No public copy may say
  "cross-file", "route graph", "route map" or "application-wide". The measurement population was
  never drawn; the third held-out set stays sealed. Also in this PR: #272's rows and deploy entry.

  **2026-11-02: AN IDOR REWRITE WAS BUILT AND LIVE-TESTED AFTER THE STOP, ON THE OWNER'S OWN
  AUTHORIZATION, AND IS ARCHIVED ON A LOCAL-ONLY BRANCH AFTER MEETING ITS BAR ON 0 OF 3 PROJECTS.
  THE STOP STANDS.** Between 2026-10-13 and 2026-10-31, outside any PR and with no pre-registration in
  this tree, an evidence-based IDOR path ("evidence-v8": structured candidates, bounded head-commit
  source reads, a new system prompt and tool contract) was written over the shipping IDOR lane in a
  working tree and tested live on `claude-sonnet-4-6` against three open-source projects, each in a
  vulnerable and a fixed version, under a per-round budget guard the owner authorised in writing
  round by round. Cumulative measured spend `$108.15` against a `$115` aggregate ceiling, read from
  the run's own budget ledger, not from a bill. Final round (30 trials): vulnerable-side detection
  0 of 5, 3 of 5 and 0 of 5 on the three projects against a bar of 4 of 5, with 5 of 5 required on
  the fixed side; **0 of 3 projects passed**, and the run's own report says IDOR readiness is not
  shown. No result from it may be cited in public copy, and nothing from it is in `docs/measurements/`.
  Disposition on 2026-11-02: the source (eleven modified files, twenty-one new modules, forty keyless
  tests) is committed on the local branch `feat/idor-evidence-v8` at `1e68fd7`, parent `07523fe`,
  never pushed and not proposed for merge; the pre-stop detector survives in that commit only as
  `"historical-v1"`, which the replay gate selects by name. The run folder (24,424 files, 1.1 GB,
  holding copied third-party source trees and full model request and response bodies) was moved out
  of the repository, and `docs/evaluations/` is ignored by the same PR as this entry so that no
  such folder can reach the public repository by a careless `git add`. Nothing was deleted. The six
  shipping detectors on `main` are unchanged. **Still frozen, verbatim from the stop:** no
  detector change, no prompt change, no prefilter or regex change made to raise detection, no new
  detector, no batch 2 of the third held-out set, no Gate B, no new judge or proxy arm. If that
  branch is ever to be more than an archive, it needs a pre-registration here first and a fresh
  held-out set it has not seen; the three projects it was tuned against are burned for it.

  **2026-11-29: ZIZMOR PRECISION LAYER, FREE GATE: NO-GO AT $0. THE STOP STANDS.** On the owner's
  command, a zero-spend gate asked whether a sealed draw of post-cutoff GitHub Actions advisories
  holds at least 20 cases that pinned zizmor 1.33.1 flags on the vulnerable version, the condition
  for writing a paid pre-registration. Method sealed before the first query (sha256 `49c21d17...9ec10`),
  draw sealed before any zizmor run (`c8398972...9070`); both files and the record are in
  `docs/measurements/zizmor-free-gate-2026-11-29/`. 12 cases admitted (11 GitHub Security Lab, 1
  global advisory, 0 from the Actions ecosystem feed); 9 of 12 FLAGGED under the primary rule, 5 of
  them by the trigger line alone, 4 of 12 strict. Bar 20: **NO-GO**, accepted by the owner. Zero model
  calls. The record carries five objections (supply, trigger-only hits, a matching-rule flaw that
  cannot change the ruling, an unpinnable-advisory blind spot, no in-scope audit for an untrusted
  checkout) and the four conditions under which this direction may be reopened. **Do not rerun it
  without them.** A free gate does not lift the stop; nothing frozen above is unfrozen.

  **RUN ARTIFACTS REDUCED, 2026-10-02 (owner's decision, PR #263): no model reasoning and no quoted
  third-party code in committed run files under `docs/`.** The pre-merge audit of #263 found that
  the Opus arm's `results.json` carried the model's reasoning on every verdict, with code quoted
  from the reviewed projects. A sweep of every committed JSON and JSONL file under `docs/` then
  found the same in 23 more files, committed by earlier PRs. All 24 are reduced in one commit:
  the free-text and quoted-code fields are removed and every other field is kept. The list, each
  file's git blob, the sha256 of its committed bytes, the count of values removed (2,161) and the
  fields removed are in `docs/measurements/reductions-2026-10-02.json`. The originals are kept
  outside the repository.
  - **The Sonnet arm's `proxy-run-2026-09-29/results.json`**, on `main` since #260 (`ec7a97b`):
    verdicts reduced to `isVulnerable` and `confidence`. Original sha256
    `a7a71a295f916e2c5d194aa70f8a123ccf58583fb4aae9ec21eab92ffb54f6ef`, git blob
    `13366ab5121e`. The unchanged scorer reproduces PROXY-FAIL, held-out 1 of 10, clean 2 of 30
    and every other figure from the reduced file, and every other field equals the original.
    The same holds for the Opus arm's file (PROXY-INCONCLUSIVE, 2 of 10, 0 of 30).
  - **The full text remains in git history.** History is not rewritten: no force-push, no filter.
    Anyone can read the removed text at the commits that added it. The repository is public, so
    this reduction stops the text spreading with every new clone of the tree; it does not
    withdraw what was published.
  - **Also reduced:**
    - the four `auth-bypass-pending-pairs-2026-08-16/recordings/` files: the scanned file context
      and the model's reasoning. They are no longer replayable recordings; no test reads them;
    - `field-trial-2026-09-19/arm-a-observer-2026-09-19.jsonl` and `idor-percall-2026-07-22.json`:
      model reasoning and suggested fixes;
    - `admin-check-literal-tier-bound-2026-09-10.json`,
      `auth-bypass-sentinel-window-bound-2026-09-10.json`,
      `webhook-earliest-trigger-bound-2026-09-10.json` and `idor-structure-2026-07-17.json`:
      lines of third-party source quoted as evidence; the line numbers stay;
    - the seven `fix-pairs-2026-09-11/pairs/twenty--*.json` files, `shape-sample-twenty-result.json`,
      `shape-sample-twenty.verdicts.json`, `webhook-keyword-97-2026-09-12.json` and
      `secrets-false-alarms-2026-09-12.json`: diff hunks and quoted lines from twenty and other
      corpora, and the readers' prose;
    - `secrets-shape-coverage-2026-09-12.json`: third-party lines with the secret value masked.
  - **Reviewed and kept:** the recordings' `request.system`, which is Fixor's own shipped prompt;
    the measurement prose written by these sessions; the regex constants; and the masked secret
    shapes inside our own prose.
  - **Not reduced, and why: markdown.** `STEP4-PRODUCTION-VALIDATION.md` and
    `IDOR-STRUCTURE-EXPOSURE.md` quote short lines of third-party source in fenced blocks as
    evidence, and `ICP-REACH.md` lists third-party paths. They are dated prose, and this
    tracker's standing rule is that dated prose is annotated, never rewritten. Reducing them
    would break that rule, so it is left to the owner.

  **THIRD HELD-OUT SET, BATCH 1, FROZEN AND SEALED 2026-10-03: 6 admitted, below the minimum of
  10; no measurement label applies yet.** `docs/measurements/held-out-3-2026-10-03/`.
  - **Order.** The admission rules (`admission-2026-10-03.md`) were committed alone in `827f53a`
    before the advisory database was queried. The draw applied them as written:
    - access-control CWEs, reviewed and unreviewed GitHub advisories, published 2026-07-01 to
      the run time;
    - JS/TS self-hosted multi-user applications not used in Arm A, the held-out ten or the
      tracked tree;
    - one of auth-bypass, admin-check or idor;
    - a fix commit with one parent, dated 2026-07-01 or later (author and committer dates);
    - one case per repository.
  - **Counts.** 8,022 listed, 6 admitted. Every rejected advisory is in the rejection log with the
    first rule it failed. R4 and R5, the two judgment rules, are listed per repository and per
    advisory with reasons. The six: AFFiNE (idor), immich (admin-check), Rocket.Chat
    (auth-bypass), spacebar server (idor), icehrm (idor), clawhub (idor). A matched clean file per
    defect file was drawn by a content-free sibling rule. Identifiers and blob ids only are
    committed. The 27 files sit outside the repository, each verified against its blob id twice.
    No detector, judge or model ran.
  - **A gap in R6, found after the draw and not repaired.** R6 accepts the advisory's first cited
    commit without checking that its files hold the defect. In case 05 the defect is in a PHP
    file the advisory names; in case 06 the cited commit is a different fix. Both stay admitted,
    because dropping them now would be selection after looking. **4 of the 6 have defect files
    consistent with their advisory.** Every measurement pre-registration on this set must state in
    advance how it treats cases 05 and 06. A corrected rule is a new set.
  - **The binding constraint is fix citation.** 126 in-lane advisories in application-shaped
    repositories cite no same-repository commit or pull request. At this rate the set reaches 10
    around early 2027 and 30 well into 2028.
  - **Sealed.** No prompt, prefilter, detector, lane or harness may be written, tuned or debugged
    against these cases; they are used only by a measurement pre-registered before it reads them.
    Batch 2 is drawn on 2026-11-03 under the same rules and seed.

  **CLOUD SESSION GUARDS, 2026-10-02: a committed `.claude/settings.json`.** A Claude Code cloud
  session clones the repository into a fresh VM. Per the docs (Configure cloud environments, "What
  carries over from your setup", read 2026-10-02), it reads the repository's committed
  `.claude/settings.json` permission rules in a single-repository session. It does not read
  `.claude/settings.local.json`, the user's `~/.claude` settings, or the root `CLAUDE.md`, which is
  gitignored. Until this commit every deny rule guarding this repository lived in those local
  files, so a cloud session would have run with none of them.
  - **What is committed:** 591 deny rules and `disableBypassPermissionsMode: "disable"`.
    - **114 come from the 137 local rules:** paid entry points (`npm run test:*`, `record:*`,
      `scan*`, `db:*`, `migrate:*`, `--env-file` into `dist/`, `loadEnvFile`, `run-arm-a`),
      `gh pr merge`, `gh api` writes and GraphQL, every `gh repo` mutation, `drizzle-kit`, `gh
      auth` token and session commands, `gh run` delete, cancel and rerun, and new dependencies
      (`npm install`, `npx --yes`).
    - **477 are new, each anchored to how a command starts:** `gh pr merge` in any invocation form
      and the REST merge endpoint; force-push,
      mirror and delete pushes; direct pushes to `main` or `master`; history rewrites (`git
      rebase`, `--amend`, `reset --hard`, `filter-branch`, `filter-repo`, `replace`,
      `update-ref`); branch deletion; `gh api -f/-F/--field/--raw-field/--input`, which send a
      POST without `-X` and which no local rule covered; `gh secret`, `gh variable`, `gh
      workflow run`, `gh release`, `gh ruleset`; writing `curl` and `wget`; the Anthropic API host,
      API-key variables and the paid flags (`FIXOR_RECORD=1`, `FIXOR_H8_LIVE=1`,
      `FIXOR_LIVE_TESTS=1`, `FIXOR_ESCALATE_MEDIUM=true`); a headless, cloud or permission-skipping
      Claude Code session started from the shell by name, by path or as `claude.exe`; deploys and
      `npm publish`; reading `.env` and key files; and edits to the guard itself
      (`.claude/settings*.json`, `.github/workflows/`, `.githooks/`, `.gitleaks.toml`,
      `scripts/secrets_scan.py`).
  - **23 stay local only, by family:**
    - `winget`: the Windows package manager on this machine;
    - `claude mcp add/remove`: protects this machine's MCP configuration;
    - `git checkout --`, `git checkout -f`, `git clean -f`: protect the owner's uncommitted work
      in this checkout, and a cloud VM is a throwaway clone;
    - `hosts.yml`, `GitHub CLI`, `.config/gh`: this machine's gh credential store; in a cloud
      session `gh` holds only the placeholder `proxy-injected`.
  - **Nothing is weakened locally.** `settings.local.json` is byte-identical (sha256
    `bb32d810b2c436f10865a3a5faa6ba0f561a58ca329b27e69a03b7b32b4953b7`). Over every settings source
    that applies here, the effective deny set grows from 182 to 648 rules with none removed. The
    file carries no secret, no name and no machine path. The committed rules also apply to local
    sessions; the changes to local work are listed under the owner's objection below.
  - **The owner's objection, settled before merge (2026-10-03): the pinned `claude -p` paths are
    not blocked.** Deny rules see only the command text the agent types. The proxy judge and the
    wire check start `claude` from node with an argument list (`spawnSync(cmd, argv)` in
    `proxy-judge.ts`, `spawn(cmd, args)` in `proxy-judge-wire.ts`, no shell), so no rule sees those
    processes. The text the agent types is `node dist/test/proxy-judge.js ...`. The first version of
    this file (head `439e749`) used substring rules (`*claude -p*`, `*api.anthropic.com*`,
    `*x-api-key*`, `*gh pr merge*`, `*FIXOR_...*`, `*cat* .env*`), and a matcher that applies the
    rules the way the docs describe found them wrong in both directions:
    - **too broad:** 5 legitimate $0 commands refused (greps and a `node -e` read that mention the
      words, a `git log --grep`), and 18 of the 363 commit messages on `main` would have been refused
      when committed through a heredoc. This happened twice in this session: the loaded file
      refused a read-only `node -e` and an edit command;
    - **incomplete:** `claude --model X -p` and `& "...claude.exe" -p` were not refused.
  - **The rules now in the file are anchored to how a command starts.** The docs say Claude Code
    splits compound commands, tests each part, and matches deny rules past a leading variable
    assignment. Under the same matcher:
    - **0 legitimate commands refused.** The checked set: every A2 section 8 judge command, the
      wire check, the planned agentic harness invocation, `npm run build`, `npm test`, both
      rehearsals, the parked-key probe, plain `git push`, the merge read-backs, health reads, and
      greps for the words.
    - **2 of 363 commit messages refused,** both by rules that were already in the local file
      (`*npm install*`, `*loadEnvFile*`, `*drizzle-kit drop*`).
    - **0 of 41 ad-hoc paid, API-key, merge, push and rewrite probes let through.**
    - **Live, in the session, under the new file:** a grep for `x-api-key` and a `git log --grep`
      for the merge command ran; the judge command passed and the judge refused it itself on a
      wrong hash (exit 3, nothing written, no process started); `git branch -D` was refused.
  - **What the committed rules change for local work:**
    - the agent cannot edit `.claude/settings*.json`, `.github/workflows/`, `.githooks/`,
      `.gitleaks.toml` or `scripts/secrets_scan.py` with its file tools;
    - bypass-permissions mode is disabled;
    - `git branch -d`/`-D` is refused, so cleaning up merged local branches is a step the owner
      takes himself;
    - `git rebase`, `git commit --amend` and `git reset --hard` are refused, so a mistaken commit is
      fixed with a new commit;
    - `gh release`, `gh ruleset` and `gh secret` are refused even for reads;
    - `.env.example` cannot be read with the file tools, which the user-level settings already
      refuse;
    - `npm run test:*` stays refused, as before, so single keyless tests run through `npm test` or
      `node dist/test/<file>.js`.
  - **What deny rules are not.** The permissions docs say a Bash rule "matches the command text
    Claude writes" and "isn't a security boundary around the program": `git -C . push` or `sh -c
    '...'` passes a `git push` rule. These rules stop the forms an agent usually writes, nothing
    more.
  - **What the server already enforces on `main`** (read 2026-10-02): a pull request is required,
    the three checks are required with `strict`, admins are included, and force-push and deletion
    are off. **What it does not enforce:** the required approving review count is 0. Anyone whose
    credential can merge can merge a green pull request.
  - **The cloud GitHub proxy** (docs) rejects branch deletions and tag pushes, but "doesn't limit
    which branches a push can update". It scopes API requests to the repositories attached to the
    session.
  - **The Claude GitHub App** (`apps/claude`, owner `anthropics`) holds contents, pull requests,
    workflows, actions and repository webhooks with write access. A check suite from the app slug
    `claude` sits on `main`'s merge commit `a81d621`, which indicates the App is installed on this
    repository. The installation itself cannot be read with a user token: the API answers 403.

### Priority 1g - OPEN: measurement-apparatus findings surfaced by the PAID stage-3 runs

Same `L-` namespace as Priority 1d, 1e and 1f (found by RUNNING the detector), and a deliberately
separate sub-section for two reasons. Provenance: these items were surfaced by the paid stage-3
dispatches, not by Run 1 and not by the zero-spend structural rig. Content: 1e's header says
"defects" and the item here is NOT one — it is a property of the measuring apparatus, in the same
way 1f was kept out of 1e because reach findings are not defects. Filing it under a header its
content contradicts is the defect class this tracker keeps correcting.

- **L-014 (OPEN; MEASURED; a property of the HARNESS, not of any detector; NON-gating) -
  `perPositiveThreshold: 4` has never once been the operative constraint, across three corpora and
  270 live calls.**

  *Pointer: EXTENDED, not falsified, by run `31711397888` - 169 fixtures and 710 further calls at
  one SHA, again with zero non-maximal scores. Explanation (a) is weakened further. See the
  2026-08-14 annotation under the ruling's stated residual in DONE.*

  MEASURED over all three paid stage-3 runs: `idor-tenant` (6 fixtures, 30 calls, run
  `30754480093`), `idor` (18 fixtures, 90 calls, run `30769713479`) and `admin-check` (45 fixtures,
  150 calls, run `30821994020`). **69 fixtures scored, of which 54 are model-reaching, 270 model
  calls, zero non-maximal scores.** Every positive `flagged 5/5` against a `>=4/5` bar; every
  negative `correctly-skipped 5/5` against a `5/5` bar. The tolerance band the positive threshold
  exists to provide has never been entered: at `perPositiveThreshold: 5` all three runs return an
  identical verdict, and at 3 likewise. The same holds one level up for the aggregates — `idor`'s
  raise from `6/6/12` to `9/9/18` changed no outcome, and `admin-check`'s 24/21/45 cleared with
  every fixture at ceiling, so both are verified as satisfiable and unverified as discriminating.

  **PRECISION ON THE THIRD CORPUS, so it is not over-counted.** 15 of admin-check's 45 fixtures
  terminate before the model (12 Option G literal-tier bypasses, 3 pre-model drops). Their `5/5`
  is DETERMINISTIC and is not evidence about model stability; it is evidence the regex bypass is
  stable, which `test:admin-check-prefilter` already establishes for free. Only the 30
  model-reaching fixtures and their 150 calls bear on this item. Counting all 45 as model evidence
  would inflate the finding in exactly the direction that makes it sound stronger than it is.

  **ADDED BY THE THIRD CORPUS: a distinct and heavier observation, filed separately as L-015.**
  Across all three runs there are **zero `vuln/medium` verdicts in 270 calls**, so
  `resolveMediumVerdict` — the lane where the H7 double-silence lives — has never executed live.
  L-014 is about a threshold never being exercised; L-015 is about a code path never being reached.
  They are kept apart because the second does not follow from the first.

  **AND ONE QUALIFICATION THIS ITEM OWES ITSELF.** "Zero non-maximal SCORES" remains exactly true,
  and it is not the same as "zero variance". The L-015 census found the model returning
  `safe/medium` on 2 of 5 runs for `idor-tenant/negative/02-express-prisma-membership.ts` while its
  `isVulnerable` stayed `safe` all five times. Variance exists in the corpus and has been observed
  live; it simply lives in the `confidence` field, where no threshold reads it, rather than in the
  flag the scores are computed from. Explanation (a) below must be read against that.

  **THIS IS NOT A DEFECT IN THE HARNESS, AND R3 ALREADY SAID SO.** `docs/detector-test-rules.md`
  R3 states that n=5 "catches outright stochasticity" and does NOT detect low-rate FP, and that
  zero FP at n=5 means "no FP at 20% resolution," not "calibrated." The harness did precisely its
  documented job: it looked for outright stochasticity on these corpora and found none, twice. A
  tolerance that is never needed is not a broken tolerance. What is now MEASURED rather than
  assumed is that the specific VALUE 4 is unvalidated, and that R3's blind spot — a 5-10% FP rate
  — is exactly as invisible after 120 calls as it was after zero.

  **TWO CANDIDATE EXPLANATIONS. Recorded unasserted; the evidence to date does not separate them.**

  (a) **The structured verdict is near-deterministic on fixture-shaped input.** 120 calls across
  seven language/framework families (TS, Python, Ruby, Go, plus Next.js / Express / FastAPI /
  Rails / Hono / NestJS / tRPC / go-chi shapes) with zero variance would be a substantial POSITIVE
  finding in its own right, and it is consistent with the existing temperature-0 note (stable on
  the STRUCTURED verdict, variable in PROSE). If (a) holds, n=5 buys nothing over n=1 on these
  corpora and the 5x cost is paid for a confirmation.

  (b) **Curated fixtures are unambiguous by construction and cannot elicit the disagreement the
  threshold exists to tolerate.** This is the explanation with the sharper consequence, and it
  carries a specific structural detail that should not sit in a parenthesis: **the corpus's
  known-hard case never reaches the model at all.** The write-variant IDOR constructed in
  `IDOR-STRUCTURE-EXPOSURE.md` — the exact shape L-006 hypothesised, a demonstrated miss — is
  dropped by the PREFILTER before any model call. The stability harness therefore samples only
  inputs that already cleared the prefilter, which is by construction the region the detector
  handles. If that generalises, no quantity of spend on fixture corpora can produce a
  boundary-region verdict, because the boundary cases are filtered out upstream of the measurement.

  **WHAT WOULD SEPARATE THEM.** (a) predicts variance appears at higher n on the SAME corpus; (b)
  predicts it does not, and appears only on inputs authored near the decision boundary. Neither
  experiment is scheduled and neither gates F-004. Recorded so the question is not rediscovered.

  **WHAT THIS DOES NOT LICENSE.** It does not license lowering n, which is a code change at all six
  hardcoded entry points and would make `perNegativeThreshold: 5` unsatisfiable below n=5. It does
  not license calling the detectors calibrated — R3 forbids exactly that inference. And it does not
  license skipping the remaining four detectors: those measure DETECTION-QUALITY COVERAGE per
  detector, which is what F-004 gates on, and coverage is a different quantity from threshold
  resolution. Conflating the two was an error in the stopping condition that produced this item;
  the correction is recorded in the SECOND PAID RUN entry under "CORRECTION of the stopping
  condition".

- **L-015 (FALSIFIED 2026-08-04; superseded, see the correction immediately below) -
  no naturally arising `isVulnerable:true @ medium` has ever occurred in the SHIPPED flag-off
  configuration across three corpora and 270 calls, so the silent review-queue path has never been
  taken by a real verdict. MEDIUM confidence itself HAS occurred, exactly twice, and both were
  `safe/medium`.**

  **CORRECTION, 2026-08-04. The statement above is FALSE as of run `30903038957`** (env-exposure,
  85 calls, MEASURED $0.6649). That run produced 15 naturally arising `isVulnerable:true @ medium`
  verdicts in the SHIPPED flag-off configuration, unanimous 5/5 on three fixtures:
  `positive/03-fastify-logs-env.ts`, `positive/11-redacted-diagnostics.js` and
  `negative/03-fastify-redacted-logs.ts`. All 15 were discarded, with 15 matching
  `medium-confidence verdict suppressed` log lines (1:1). The silent path HAS now been taken by real
  verdicts, on the first corpus that reached it, with no authored boundary fixture required.
  Consequences: (i) the two positives are suppression-induced FALSE NEGATIVES rather than judgment
  misses, since the model asserted `isVulnerable` 5/5 on both; (ii) the negative scored
  `correctly-skipped 5/5 PASS` while the model called it vulnerable on all five runs, so the gate
  cannot distinguish a clean negative from a masked false positive, and more sampling would never
  reveal it. **Runs `30754480093`, `30769713479` and `30821994020` are NOT retroactively
  contaminated:** zero `vuln/medium` AND zero suppression log lines in all three, re-censused from
  raw logs on 2026-08-04 and matching `docs/measurements/admin-check-stage3-2026-08-03.json` field
  for field. The 2 `safe/medium` on `idor-tenant/negative/02` exit at the `!verdict.isVulnerable`
  early return and never reach the suppression branch.

  **CORRECTION, 2026-08-07, to consequence (ii) above. The model was right and the FIXTURE was
  wrong.** (ii) called `negative/03-fastify-redacted-logs.ts` a masked FALSE positive. It is a
  masked **TRUE** positive. `redactedEnv()` iterates the whole of `process.env`, redacts a
  hardcoded four-key allowlist, and returns every other variable in plaintext from an
  unauthenticated `GET /api/health`; the `logger: { redact: [...] }` block that makes it look like
  the safe `negative/06` governs log output only and does not touch the returned object. The
  fixture is now `positive/12-fastify-redacted-logs.ts` under R6 — the SECOND R6 case in this
  corpus, identical in shape to `negative/07` → `positive/11` on Day 5. Case and evidence in
  `fixtures/env-exposure/META.md`.

  **The model applied the shipped rubric, it did not get lucky.** The system prompt defines MEDIUM
  as *"Subset returned but includes potentially sensitive keys"*, which is this fixture exactly, and
  its question 5 asks whether env is passed *"only to a redacting logger ... rather than to an HTTP
  response"* — the precise distinction the fixture's own description got backwards. `medium` was the
  specified answer for this input shape.

  **WHAT SURVIVES UNCHANGED, and it is the load-bearing half.** Consequence (i) stands. The scoring
  defect stands and is worse than stated: emission-based scoring gave this fixture
  `correctly-skipped 5/5 PASS` and thereby concealed *two* defects at once — the suppression AND a
  corpus mislabel — which is a stronger argument for scoring on assertion, not a weaker one. The
  gate still could not distinguish a clean negative from a masked assertion; that was always the
  finding, and "masked false positive" was a guess about WHICH kind of masking, made without reading
  the recorded reasoning.

  **CONSEQUENCE FOR THE MEDIUM LANE AS A WHOLE.** Reading all six recorded MEDIUM entries across
  both corpora (`npm run test:recorded-medium-census`, keyless): four true positives
  (env-exposure 03, 11, 12; webhook positive/10) and two correct uncertainties (webhook negatives
  14/15, both cross-file-unconfirmable and both already documented as correct), and **zero false
  positives**. The premise the suppression rested on — that the lane is a mix worth hiding — has no
  support in the only evidence held. Its measured price is four real vulnerabilities hidden to
  conceal none.

  **METHOD NOTE, because this is the reusable part.** The census measures lane MEMBERSHIP, which is
  cheap and automatable. The finding was in the recorded REASONING, which is neither. Membership
  said "three env-exposure fixtures are MEDIUM" and was correct; the characterisation of what those
  three WERE came from assumption until someone opened the JSON. Cite lane membership from the
  census; never cite a verdict's correctness without reading it.

  **CORRECTION, 2026-08-03, of this item as first merged in #147.** It said `resolveMediumVerdict`
  "has never executed live" and that "the review-queue lane has no live evidence behind it", and
  that we had "been reasoning about that lane from source reading alone". All three are FALSE.
  `test:h8-escalation` ran on 2026-06-14 (`test-output/h8-escalation/anchors-k5-run1.json`) with
  `FIXOR_ESCALATE_MEDIUM` ON, driving `resolveMediumVerdict` against constructed anchors — one of
  which (`apple neg/14`) maps to `review-queue`, and another of which is
  `idor-tenant/negative/02-express-prisma-membership.ts`, the very fixture this item identifies as
  the corpus's only observed live waverer. The ADJUDICATOR MAPPING therefore has live evidence.
  Caught while verifying the `HALT_USD` precedent before citing it, which is the second time in
  this beat that checking a claim rather than asserting it changed the claim.

  **THE DISTINCTION THAT SURVIVES, and it is sharper than what was merged.** Two different things
  were being run together. With the flag ON, `resolveMediumVerdict` calls an adjudicator and maps
  its decision; that path is exercised. With the flag OFF — the configuration that SHIPS — the hook
  returns "review-queue" on its first line, before any client is constructed, and the detector goes
  silent. What has never happened is a real detector producing `isVulnerable:true @ medium` and
  taking that silent path. **That silent path, not the adjudicator mapping, is the H7 mechanism**,
  so C must target the flag-off path; testing the mapping again would re-cover ground h8 already
  holds.

  *Pointer: the census below stays a correct DATED record of those three runs. What run
  `31711397888` falsified is the GENERALISATION drawn from it elsewhere - the same three corpora at
  the same fingerprints returned 5 `vuln/medium` in 270 calls, not 0. See the 2026-08-14 annotation
  under the ruling's stated residual in DONE.*

  **THE PRECISE CLAIM, because the loose version is false.** `resolveMediumVerdict` is reached only
  by a verdict that is `isVulnerable: true` AND `confidence: medium`; a `safe/medium` is
  `isVulnerable: false` and returns empty for the ordinary reason, never touching the hook. Across
  all three paid runs there have been **zero `vuln/medium` verdicts in 270 calls**, and
  correspondingly **zero `review-queue` events**. So the hook has never been entered BY A REAL
  VERDICT in the shipped configuration — but "zero MEDIUM verdicts" full stop would be wrong, and
  was the first wording of this item, and "never executed live" full stop is wrong too, and was the
  second. See the CORRECTION above.

  MEASURED from the per-iteration verdict lines the harness prints under R2, censused across all
  three runs. Run `30821994020` (admin-check, 150 calls):

  | verdict lane | count | share |
  |---|---|---|
  | `vuln/high` | 60 | 40% |
  | `safe/low` | 50 | 33% |
  | `safe/high` | 40 | 27% |
  | **any `medium`** | **0** | **0%** |

  Zero `review-queue` events and zero medium-suppression log lines across the run. The 60
  `vuln/high` are exactly the 12 model-reaching positives at 5/5; the 90 `safe/*` are the 18
  model-reaching negatives at 5/5.

  **WHY THIS IS HEAVIER THAN THE THIRD ALL-MAXIMAL CORPUS.** L-014 is about a threshold value
  never being the operative constraint. This is about a CODE PATH never being reached. MEDIUM is
  the only verdict routed through `resolveMediumVerdict`, which returns "review-queue" and stays
  silent while `FIXOR_ESCALATE_MEDIUM` is unset — and that silence is precisely the H7
  double-silence mechanism in Priority 1b. 270 live calls did not enter it. What we hold instead is
  h8's evidence about the flag-ON adjudicator, which is a different configuration from the one that
  ships and cannot stand in for it.

  **CONSEQUENCE FOR THE REPLAY SPEC'S RECONCILIATION HOOK.** `EXPECTED_LANE` in
  `src/test/specs/admin-check.replay-spec.ts` is empty by design, to be filled from observed
  recordings rather than guessed. It is still correctly empty — but "correctly empty" now means
  *the lane has never been observed*, not *the lane was checked and found unused*. Those read the
  same in the file and are not the same claim.

  **NOT A DEFECT.** Every verdict was correct on its designed class: 12/12 positives caught, 18/18
  negatives silent. A model that answers confidently on unambiguous input is behaving well. The
  finding is about what the measurement has and has not reached, which is why it sits in 1g with
  L-014 rather than in 1d or 1e.

  **ALL THREE RUNS CENSUSED (free, from the retained logs). This closed a scope limit and CHANGED
  the finding, which is why it was done before the entry was merged rather than promised in it.**

  | run | corpus | calls | `vuln/high` | `safe/high` | `safe/low` | `safe/medium` | `vuln/medium` | `review-queue` |
  |---|---|---|---|---|---|---|---|---|
  | `30754480093` | `idor-tenant` | 30 | 10 | 6 | 12 | **2** | 0 | 0 |
  | `30769713479` | `idor` | 90 | 45 | 17 | 28 | 0 | 0 | 0 |
  | `30821994020` | `admin-check` | 150 | 60 | 40 | 50 | 0 | 0 | 0 |
  | **total** | | **270** | 115 | 63 | 90 | **2** | **0** | **0** |

  **THE TWO MEDIUMS ARE THE MOST INTERESTING DATA POINT IN 270 CALLS, and they were nearly lost to
  a scope limit.** Both fall on the SAME fixture — `idor-tenant/negative/02-express-prisma-membership.ts`
  — on runs 2/5 and 4/5. Its VERDICT never moved (`safe` all five times, so it scored
  `correctly-skipped 5/5` and contributed to L-014's all-maximal record); only its CONFIDENCE moved,
  between `low`/`high` and `medium`.

  **CONSEQUENCE FOR L-014's EXPLANATION (a).** (a) proposes that the structured verdict is
  near-deterministic on fixture-shaped input. That is now measurably too strong as stated:
  `isVulnerable` was stable across all 270 calls, but `confidence` — also a structured field, not
  prose — demonstrably was not. The existing temperature-0 note ("stable on the STRUCTURED verdict,
  variable in PROSE") draws the line in the wrong place; the line runs between `isVulnerable` and
  `confidence`, both of which are structured.

  **CONSEQUENCE FOR C.** This corpus contains an EMPIRICALLY LOCATED near-boundary input. C does not
  have to be authored blind from intuition, which was the weakest part of the original proposal and
  the source of the "debatable by construction" objection: `idor-tenant/negative/02` is a fixture
  the model has already been observed to waver on, in the confidence field, under live conditions.
  Seeding C from an observed wobble rather than an imagined one is strictly better evidence.

  **WHAT WOULD SEPARATE IT, and it is now the scheduled next instrument.** A fixture authored to
  land in the MEDIUM lane, as a MECHANISM-REACHABILITY test rather than a judgment test: the
  question is whether the apparatus can emit a non-maximal score and route a MEDIUM at all, which
  has a determinate answer and no debatable ground truth. One such fixture exercises the 4-of-5
  threshold (L-014), `resolveMediumVerdict` (this item) and the H7 path (Priority 1b) at once.

- **L-018 (OPEN; a property of the measuring APPARATUS; zero spend to reproduce) -
  `SYSTEM_PROMPT_FINGERPRINT` does not cover the whole request, so a user-message-only change moves
  every replay key while the human-legible drift guard reports NO drift.** `computeReplayKey`
  hashes `{model, system, messages, tool, max_tokens, temperature}` (`llm-replay.ts:114-127`);
  `SYSTEM_PROMPT_FINGERPRINT` hashes SYSTEM_PROMPT alone. A change confined to `buildUserMessage`
  therefore invalidates every recording for that detector while the fingerprint printed by the
  harness, asserted by the census ("exactly one prompt fingerprint across recordings") and quoted by
  every pre-registration stays unchanged - so the parity check would report agreement across a
  changed request. Moot for the L-016 amendment, which moves both halves. Live for any future prompt
  work that touches only the user message. Surfaced while pricing that amendment, not by a run.

- **L-019 (OPEN; a property of the measuring APPARATUS; zero spend to reproduce; observed TWICE in
  one session) - `loadRecordings` names the WRONG artifact in its duplicate-recording failure, so a
  reader of a red gate is pointed at the innocent file.** `loadRecordings` walks `readdirSync` in
  lexicographic order over filenames that are CONTENT HASHES, and indexes by `meta.sourceFixture`;
  the first file to claim a sourceFixture wins the index and every later one is reported as the
  duplicate. **Which file wins is arbitrary with respect to correctness** - it is decided by hash
  sort order, which carries no information about which recording is current.

  **INSTANCE 1 (2026-08-12, during probing).** With the 17 tracked main-era recordings plus two
  untracked probe recordings on disk, the gate reported
  `duplicate recording for sourceFixture negative/08-flask-env-keys-only.py (b8e678....json)` -
  naming the TRACKED, FROZEN recording as the duplicate, because the probe's sha sorted first. The
  output reads as though the frozen evidence were the defect.

  **INSTANCE 2 (2026-08-12, after the completion commit).** With the 17 Variant C recordings
  committed and two dead Variant A orphans still on disk, the gate reported
  `duplicate recording for sourceFixture positive/11-redacted-diagnostics.js (c14e7f7d....json)` -
  naming the FRESHLY COMMITTED, VALID recording as the duplicate, because the orphan `bd5f4ded`
  sorted first. It then reported drift as `1ad63c16bd58 != detector ef92d1311a1e` against the
  ORPHAN, on a fixture whose correct recording was present and correct. Three failures, all
  attributable to two files that should not have been there, and none of the three named them.

  **REMEDY DIRECTION, not adjudicated here:** the duplicate message should name BOTH paths with
  their fingerprints, or the index should prefer the recording whose `systemPromptFingerprint`
  matches the detector's. Either makes the message point at the stale file rather than at whichever
  hash happens to sort later.

- **L-020 (OPEN as a standing rule rather than a defect; zero spend; the executor got this WRONG in
  both directions in one session) - UNTRACKED FILES ARE INVISIBLE TO CI, AND A LOCAL GATE RESULT
  LICENSES NO CLAIM ABOUT A PULL REQUEST'S STATE IN EITHER DIRECTION.** CI checks out the PUSHED
  commit. Files that were never staged are not in it.

  **The direction that actually bit.** Two untracked probe recordings made both keyless gates fail
  locally. The executor stated that PR #160's required matrices "will fail: test:ci contains both
  gates that the orphans break." **They passed on their first run** - the orphans had never been
  staged, so the pushed tree at `f4e51d0` held exactly the 17 tracked recordings and CI could not
  see them. A LOCAL RED licensed a false claim about CI.

  **The direction usually warned about.** A local green equally licenses nothing: the pushed tree
  may differ from the working tree in the other direction.

  **The rule:** read a PR's state ONLY from the check-runs bound to its head SHA, selecting by
  `app.id` and not by context name - this repo's head also carries a `Vercel Preview Comments` run
  from `app_id=8329` that is green and is NOT a required context. Never infer it from local gate
  output, in either direction.

- **L-022 (OPEN; MEASURED across six fingerprint-matched run pairs; a property of the MODEL AS
  SERVED, observed through the apparatus; NON-gating, but it bounds every "verified live" claim in
  this file) - the CUSTOMER-VISIBLE half of the verdict drifts between serving windows at unchanged
  prompts and unchanged corpora, and NO INSTRUMENT IN THIS REPOSITORY CAN SEE IT.**

  Filed in 1g rather than 1h because it is the sibling of L-018, not a detector-scope finding: L-018
  records a guard that reports NO drift while every replay key moves; this records a guard that
  reports no drift while the emitted output moves. Both are blind spots in the measuring apparatus.

  **THE HOLE, DERIVED FROM THE CODE AND NOT FROM THE RUNS.** Four facts, each readable at zero
  spend, and it is their COMPOSITION that is the finding:

  1. All six detectors emit `verdict.confidence` to the customer. Option C is shipped; the
     `review-queue` branch now sets `emitConfidence = "medium"` and emits instead of returning `[]`.
  2. `scoreNegative` **ignores confidence entirely**. A negative recorded `safe/high` that comes back
     `safe/medium` still scores `clean 5/5` and seeds no declaration.
  3. `perPositiveThreshold` reads `flagged N/5`, which is computed from `isVulnerable`. It never
     reads confidence either.
  4. `SYSTEM_PROMPT_FINGERPRINT` hashes the PROMPT. It is the only human-legible drift guard, and
     all six matched across every pair below.

  **Compose them and a WHOLESALE `high` -> `medium` DOWNGRADE ACROSS THE ENTIRE CORPUS LEAVES ALL
  SIX GATES GREEN, ALL SIX FINGERPRINTS MATCHING, AND EVERY CUSTOMER-VISIBLE FINDING DEGRADED.**
  Nothing in the repository fires. This is not a hypothesis about the future; the mechanism was
  measured running, at a smaller amplitude, in the census below.

  **"CUSTOMER-VISIBLE" IS TRACED, NOT ASSERTED, because the whole item rests on that word.** The
  chain is unbroken from the model's answer to the customer's screen: the detector sets
  `confidence: emitConfidence` on the emitted `Finding`; `Confidence` is `"high" | "medium" | "low"`
  in `detector.types.ts` with no remapping; and `buildComment` in
  `src/integrations/github/comment-builder.ts` renders it THREE times on the PR comment, which is
  the product's primary surface. One of the three is the finding's own TITLE line
  (``**${fix.confidence}** confidence``), so it is read WITHOUT expanding the row, and a second is
  the `Detection confidence:` field inside it. **The drift is therefore not cosmetic and not
  internal**: the same fixture, on the same prompt, in a different window, headlines differently to
  the customer. Verified by reading the emit site and the render site rather than by assuming the
  field survives the path.

  **THE CENSUS, BY NAMED RUN.** Built by hand from named runs and never from a glob over
  `docs/measurements/` (§8 forbids it, and that directory holds no artifact for the earliest runs).
  Every "now" figure is run `31711397888` (2026-08-13, the `all` dispatch). Each pair is
  fingerprint-matched, so the prompt is held constant.

  | detector | earlier run | interval | `vuln/high` | `vuln/medium` | `safe/high` | `safe/low` | `safe/medium` | class moves |
  |---|---|---|---|---|---|---|---|---|
  | env-exposure | `31649593669` 08-12 | 15 h | 45 -> 45 | 14 -> 15 | - | 26 -> 25 | - | 1, a SIGN move |
  | webhook-unverified | `31208881040` 08-07 | 5 d 19 h | 80 -> 80 | 15 -> 15 | - | 75 -> 75 | - | **0** |
  | auth-bypass | `31277606806` 08-08 | 4 d 17 h | 106 -> 108 | 4 -> 2 | 70 -> 72 | 5 -> 3 | - | >= 4 |
  | admin-check | `30821994020` 08-03 | 10 d 0 h | 60 -> 55 | 0 -> 5 | 40 -> 60 | 50 -> 30 | - | **>= 25** |
  | idor | `30769713479` 08-02 | 10 d 16 h | 45 -> 45 | 0 -> 0 | 17 -> 18 | 28 -> 27 | - | >= 1 |
  | idor-tenant | `30754480093` 08-02 | 10 d 23 h | 10 -> 10 | 0 -> 0 | 6 -> 6 | 12 -> 11 | 2 -> 3 | >= 1 |

  **WHAT IT SHOWS: 710 calls on each side, ONE sign move, and AT LEAST 31 confidence-class moves.**
  The single sign move is `env-exposure/positive/11-redacted-diagnostics.js` run 5 going `safe/low`
  to `vuln/medium`, which is L-021's flake failing to reproduce. Everything else that moved, moved
  in the field no gate reads. **The counts are LOWER BOUNDS and must be cited as such**: these are
  aggregate deltas, offsetting moves cancel inside them, so the true number of runs whose class
  changed is at least 31 and could be higher. Counting aggregate movement as per-run movement is the
  lines-are-not-occurrences error.

  **AND IT IS NOT A FUNCTION OF ELAPSED TIME, which is the result that surprised the census.**
  `webhook-unverified` was **bit-identical class for class across 5 d 19 h**, all 175 runs, while
  `admin-check` moved 25 of 150 across 10 d and `idor` and `idor-tenant` moved 1 each across nearly
  11 d. The two longest intervals produced the least movement. **Drift is DETECTOR-SPECIFIC in this
  data, not a global model shift**, and a reader must not convert "eleven days" into an expected
  drift rate. Two detectors, one at 6 days and one at 11, are the counter-examples.

  **THE COMPARISON IS CONTROLLED, and the control is checkable.** Prompt held constant: all six
  fingerprints match, `ef92d1311a1e`, `c2c5deba87c9`, `45a17ae07c26`, `ed52ebe3db91` and
  `5f5129f12b11` twice. Corpus held constant: the PRE-FILTERED run counts are identical in every
  pair (15, 5, 40, 75, 0, 0), and those are deterministic regex outcomes, so an unchanged
  pre-filtered count is evidence the fixture set did not move. What differs is the serving window.

  **PROVENANCE, AND THE TWO EVIDENTIARY STANDARDS IT SPANS.** The 2026-08-07 and later figures are
  the harness's own printed `VERDICT CENSUS` blocks. The three earliest runs PREDATE that renderer
  and print no census block at all, so their class counts are a HAND census. Those were re-derived
  here from the runs' own per-iteration `LLM:<class>` lines and match
  `docs/measurements/admin-check-stage3-2026-08-03.json` exactly, including which two runs of
  `idor-tenant/negative/02` carried the mediums. `webhook-unverified`'s 2026-08-07 census is in NO
  artifact - that file records aggregates and named exceptions but no counts by class - and was
  censused here from `stage3-detector-logs`. **Read the COUNT and not the LABEL on that one**: its
  `vuln/medium` row carries the hardcoded `SUPPRESSED (not emitted)` text that PR #153 removed. The
  label was the defect; the count never was.

  **A NAMED WEAKEST LINK IS RETIRED IN PASSING.** The `all` pre-registration recorded that `idor`
  and `idor-tenant` fingerprint continuity "rests on this tracker's prose rather than on a run's own
  machine-written record". Both runs' retained logs print `SYSTEM_PROMPT fingerprint: 5f5129f12b11`
  themselves. That key in `docs/measurements/all-stage3-2026-08-13.json` is left as written, because
  its values are protected byte-identical by its own instruction and the correction belongs here.

  **THE CONSEQUENCE, and it is the reason this item exists rather than the numbers.** **No claim
  about what a customer sees may be transferred across serving windows on a fingerprint match alone,
  and every "verified live" claim in this tracker currently carries that transfer implicitly.** A
  green stage-3 run establishes what the detectors decided in ONE window. The sign half of that
  transfers well on the evidence here, 709 of 710. The confidence half is what the customer reads,
  and it moved at least 31 times in the same span with every guard green.

  **HONEST LIMIT: NO KEYLESS TEST CAN CATCH THIS, AND THE BLIND SPOT IS STRUCTURAL.** The repo does
  own an instrument that reads confidence - `confidenceParity` and `verdictLaneOutcome` in
  `replay-harness.ts`, which assert the emit VALUE and the emit DECISION separately. It cannot help.
  It compares against `fixtures/replay/**`, frozen recordings that BY CONSTRUCTION cannot drift, so
  it measures the code against a fixed reference and is silent when the reference is what went
  stale. The only way to refresh that reference is `record:*`, which §3 forbids for exactly this
  shape of reason, spends real money and overwrites the frozen evidence. **So the blind spot is not
  an oversight to be closed for free; it follows from the design.**

  **WHAT WOULD CATCH IT AND WHAT THAT COSTS, recorded so a later session does not rediscover the
  question.** Only a repeated LIVE run of an unchanged corpus at an unchanged prompt, censused
  against its own prior run - which is precisely what this item's table is. A full six-detector
  sample is **$5.8273** (measured, run `31711397888`). The cheapest instrument that would have
  caught the drift actually observed is an **`admin-check` canary at $1.2023 per sample** (measured,
  150 calls), since admin-check is the highest-drift detector in the table and its 0 -> 5 move is
  the one with a scoring consequence. **Neither is proposed here.** A canary is a recurring cost
  against a NON-gating finding, and this item's job is to price the question, not to authorise it.

  **RE-DERIVATION HAS A DEADLINE.** Every figure above is re-derivable at zero spend from the
  `stage3-detector-logs` artifact of the run named beside it; all nine paid runs still carry one,
  unexpired. **They expire from 2026-10-31** (run `30754480093`) **through 2026-11-11**. After the
  first of those dates the earliest runs' per-iteration lines are gone and only the hand census in
  `admin-check-stage3-2026-08-03.json` survives, at a weaker standard than the check performed here.

  **WHAT THIS DOES NOT LICENSE.** It does not say any detector got worse: every verdict in run
  `31711397888` was correct on its designed class and all six passed. It does not say the model
  changed; two samples per detector with no control over the serving window cannot support that, and
  `webhook-unverified` moving zero is the reason to be careful. It does not license reopening option
  C, which is shipped and whose alternatives are rejected on the record. It does not gate F-004,
  which is a separate owner ruling. And it does not license a drift script that globs
  `docs/measurements/`; §8 forbids that and this census is why - two of the six pairs could not have
  been built from that directory at all.

### Priority 1h - OPEN: detector-scope findings surfaced by the PAID stage-3 runs

Same `L-` namespace as 1d, 1e, 1f and 1g (found by RUNNING the detector), and a separate
sub-section from 1g on the reason 1g itself gives for existing. Provenance matches 1g: surfaced by
a paid stage-3 dispatch. Content does not: 1g holds properties of the measuring APPARATUS and says
so, and the item below is a property of a shipped DETECTOR and its corpus. Filing it under 1g would
be filing it under a header its content contradicts, which 1g's own lead names as the defect class
this tracker keeps correcting.

- **L-016 (CLOSED BY OWNER RULING 2026-08-12 AND VERIFIED GREEN BY RUN 31649593669 THE SAME DAY;
  resolution at the end of this entry; a property of
  the env-exposure DETECTOR and its CORPUS, not of the harness) - the detector's rejection clause
  and the corpus disagreed on exactly one fixture, and nothing in the repo had the standing to
  settle it except a scope decision, which the owner has now made.** Surfaced by run `31435865020` (env-exposure alone, 2026-08-10, ref
  `820b1647`, $0.6671, 85 priced calls), which scored **19/20** and failed on a single fixture:
  `negative/08-flask-env-keys-only.py`, flagged `vuln/medium` on 5 of 5 runs. Full record and
  resolution in `docs/measurements/auth-bypass-stage3-2026-08-08.json` under
  `preRegisteredEnvExposureRerun_2026_08_10.RESOLUTION_2026_08_10`.

  **EXTENT, measured rather than estimated: ONE fixture.** The names-only shape exists in exactly
  two files across the twenty, and both are negatives. `negative/04-dev-env-keys-only.ts` returns
  `Object.keys(process.env).sort()` and 404s in production. `negative/08-flask-env-keys-only.py`
  returns `sorted(os.environ.keys())` with no authentication, authorization or production guard.
  `positive/10-go-env-dump.go` touches `os.Environ()` but splits on `=` and returns names AND
  values, so it is a different shape. Read from the code in every case, never from a filename or a
  label, which are the two things that have misled this corpus most.

  **THE DISAGREEMENT, stated as a fact about two artifacts and not as a verdict on either.** The
  corpus labels BOTH the guarded and the unguarded names-only case `negative`. The detector's
  rejection clause is a CONJUNCTION that distinguishes them: "Reject when only env KEY NAMES are
  returned (no values), **and** the route is dev-only / 404 in production." The corpus does not
  treat the production guard as load-bearing; the prompt does. Separately, the prompt's opening
  definition scopes the harm to VALUES being returned, which points the other way on this one input
  and never functions as a rejection ground anywhere else in the corpus.

  **THE DETECTOR DID NOT DEVIATE, and this is evidence about it rather than about the gate.** All
  seven negatives that fully satisfy a written reject clause scored clean 5/5; the one that
  satisfies none completely scored flagged 5/5. On every input where the written criteria decide,
  the detector matched them.

  **NOT ADJUDICATED HERE, deliberately.** Which half of the prompt is authoritative is a
  detector-SCOPE decision and the owner's to make. R8 and R11 forbid editing a prompt to make a
  verdict come out right, and the stop-and-report rule forbids fixing an unexpected verdict in the
  same execution that found it. No fixture has been edited, relabelled or moved. This is NOT a
  third R6: the two prior R6 moves in this corpus (`negative/07` to `positive/11`, `negative/03` to
  `positive/12`) were cases where the model read a real vulnerability the fixture denied, and
  relabelling settled them. Relabelling cannot settle this one, because the two halves of the
  prompt would still disagree afterwards.

  **A RE-RUN BEFORE THIS IS ADJUDICATED IS A GUARANTEED RED AT FULL PRICE.** `negative/08` is
  stable at 5/5, not marginal, and the corpus is untouched, so a second dispatch reproduces 19/20
  for roughly $0.67. "Exit 2 consumes the authorization" must not be read as "a re-run merely needs
  fresh money": this is the same shape as a threshold hardcoded above the enumerated corpus, which
  is spending on a result that is decided before the dispatch.

  **CLOSED BY OWNER RULING, 2026-08-12.** An unguarded, complete enumeration of environment
  variable NAMES, with no values returned, is a real but LOW-severity reconnaissance disclosure and
  is OUT of env-exposure's lane. Values leaving the process is env-exposure's lane; a missing guard
  on a route is auth-bypass's lane, per the registry's own division. THE CORPUS IS CORRECT AND THE
  PROMPT WAS DEFECTIVE. No fixture was edited, relabelled, moved or retired; the corpus stands at
  12 positives / 8 negatives / 20 total and all three gate constants in `test-env-exposure.ts`
  are unchanged.

  **WHAT THE RULING RESTS ON, none of it the gate's colour.** (1) Neither prior R6 shape holds.
  Both `negative/07` to `positive/11` and `negative/03` to `positive/12` leaked VALUES, and in
  both the META description was factually FALSE about its own code, which is what let them stand.
  `negative/08` leaks no value and its META line ("returns sorted env key names without values") is
  exactly true, so a relabel would have been the first in this corpus performed on an accurate
  description - not correcting an error, changing a scope rule. (2) The model is not consistent on
  this input: recording `b8e6785891d5`, dated 2026-07-04, returned `isVulnerable:false @ low` on
  the identical canonical request, reasoning that the missing guard aids reconnaissance "but does
  not constitute a direct env-value exposure vulnerability per the defined criteria". A relabel
  would have promoted one of the model's two readings to ground truth, selected by which one landed
  inside a paid dispatch. (3) R10 already classified the shape: cross-lane signal is FP-shaped even
  when the observation is real, and its prescribed remedy is to tighten the lane in the system
  prompt. (4) The PRODUCTION consequence decided it, not the gate. Under option C all five of
  `negative/08`'s MEDIUM verdicts were EMITTED - ledger `vuln/medium 20` = positives 03/11/12 x 5
  plus negative/08 x 5, and "20 emitted warnings all of category env-exposure-medium-emitted" - so
  the shipped detector was emitting a customer-visible finding on an endpoint that leaks no secret
  value.

  **THE AMENDMENT, branch `fix/env-exposure-lane-scope`.** Five changes in
  `env-exposure.detector.ts`, all in the prompt and none in the corpus: the opening definition now
  says VALUES; a SCOPE paragraph states the lane and hands the out-of-lane case to auth-bypass; an
  IN-LANE paragraph restates that guards remain load-bearing for in-lane cases; the MEDIUM rung
  says "subset of values"; the names-only reject clause is DELETED as fully subsumed (names-only is
  a strict subset of no-value-leaves, so deleting it removes no coverage, and leaving a redundant
  conjunction standing is the exact artifact that caused this). **The same conjunction existed a
  SECOND time in `buildUserMessage` question 4 and was rewritten with it** - amending SYSTEM_PROMPT
  alone would have left the contradiction one layer down, in the message that carries the code. A
  free-standing lane handoff was drafted and REJECTED before it shipped: it would have contradicted
  the admin-auth-AND-production-check reject clause and destroyed `positive/04`'s only
  discriminator against `negative/01`. `SYSTEM_PROMPT_FINGERPRINT` moves `d2ca2f022d99` to
  `0872c970ef2f`.

  **BY CODE, NO OTHER FIXTURE'S VERDICT CHANGES - FALSIFIED 2026-08-12 BY MEASUREMENT. THE CLAIM
  BELOW MUST NOT BE CITED.** The claim was that all 12 positives leak values so the scope paragraph
  never fires on them, that negatives 01/02/05/06/09/10 are rejected by unchanged clauses, and that
  `negative/04` changes ground without changing verdict. **A verdict change among the other nineteen
  was predicted ABSENT AND IT OCCURRED.** The paid probe on `positive/11-redacted-diagnostics.js`
  under fingerprint `0872c970ef2f` returned `isVulnerable:false @ low` against an expected class of
  flagged:true. Not a confidence drop - a SIGN FLIP. A true positive became a MISS: an
  unauthenticated `/api/v1/diagnostics` returning plaintext `DATABASE_URL`, `MONGO_URI` and
  `REDIS_URL` is no longer reported at all. Measured $0.00769, exit 1, class mismatches 1. The
  recorder refused to freeze it, so "a re-record cannot launder a failed amendment" is now
  demonstrated rather than asserted.

  **WHY THE CHECK COULD NOT HAVE CAUGHT IT, which is the transferable part.** The check reasoned
  about which TEXT applies to which fixture. `positive/11`'s new reasoning rests on reject clause 5
  - "regex redaction strips SECRET/KEY/TOKEN/PASSWORD before responding" - which the amendment did
  NOT touch, and which the model applied on the mere PRESENCE of a redaction regex without
  performing the incompleteness analysis that made this fixture a positive in the first place (R6
  #1, Day 5: the regex misses `DATABASE_URL`, `MONGO_URI`, `REDIS_URL`, whose plaintext values
  still leak). **A text-applicability analysis cannot bound how ADDED text reweights an UNTOUCHED
  clause.** That limit was flagged when the check was written and then treated as a formality. It is
  not a formality; it is the entire exposure. **Treat any prompt change as unbounded over the whole
  corpus until measured, and the only instrument that measures it is one call per fixture.**

  **THE CAUSE IS NOT ESTABLISHED, and the claim that it was is WITHDRAWN.** It was asserted that
  [G]'s sentence "every rejection rule under IMPORTANT still applies" is the only new text plausibly
  bearing on clause 5. That cannot be established without paid discrimination between prompt
  variants, and it is implausible on measurement: dropping that sentence removes 56 of the 837
  characters the amendment added, or 6.7%. Live candidates, none excluded - the checklist sentence;
  [S]'s closing "Neither is reported by this detector", a dismissive posture stated immediately
  before the rejection list; the 62% growth in prompt length, which reweights every clause; [M]'s
  rewording of the MEDIUM rung; and [X]'s removal of a fifth rejection clause, which changes the
  shape of the list the model matches against. **A re-probe of any single narrowed variant
  establishes only whether THAT TEXT works. It does not establish which candidate caused the
  regression. Those are different claims and only the first is worth a call.**

  **WHAT THE AMENDMENT DOES NOT ESTABLISH: that the words move the model. That is UNTESTED.** No
  live call has been made. The recorder's class assertion (`record-env-exposure-fixtures.ts` step 5)
  is what will test it: `negative/08` remains in `negative/`, so a re-record that still flags it
  FAILS rather than freezing a wrong verdict. **A re-record cannot launder a failed amendment.**

  **THE GATE FAILS WITH THE DRIFT MESSAGE, NOT A MISSING RECORDING, and the difference was measured
  rather than assumed.** `loadRecordings` indexes by `meta.sourceFixture`, not by request key, so
  all 17 recordings are FOUND and the fingerprint guard at `replay-harness.ts:884` fires first and
  `continue`s; the key-based lookup inside `callClaude` is never reached. Measured on the branch:
  `test:replay-env-exposure` exit 1, `RESULT: FAIL (17)`, every line reading
  `systemPromptFingerprint d2ca2f022d99 != detector 0872c970ef2f (prompt drift; re-record)`. A
  GREEN baseline was measured on `main` immediately before the edit (exit 0, all 17 PASS), so the
  red is attributable to the amendment alone and to nothing else.

  **ORPHANED RECORDINGS CANNOT ACCUMULATE SILENTLY, and the answer was checked rather than
  deferred.** Nothing in `replay-harness.ts` deletes a recording - it imports only `readFileSync`,
  `readdirSync` and `writeFileSync` - so a re-record writes 17 NEW files at new keys and leaves the
  17 old ones, reaching 34. Two keyless gates refuse that state: `loadRecordings` fails
  `duplicate recording for sourceFixture` (`replay-harness.ts:802-805`), and
  `test:recorded-medium-census` asserts `env-exposure-multi: 17` recordings AND exactly one prompt
  fingerprint across them. **The superseded 17 must be deleted in the same commit as the
  re-record.** A partial re-record of one fixture also breaks the one-fingerprint assertion until
  the set is completed.

  **RECORD SELECTION: the recorder CAN take one named fixture, and an earlier report in this thread
  said it could not.** `record-env-exposure-fixtures.ts` delegates `process.argv.slice(2)` to
  `recordFixtures` and documents "shorthand selectors (`positive/04`) and `all`". The CLAUDE.md
  cell "Record all fixtures in ONE process" is a COST-REPORTING discipline - do not sum printed
  projections across processes - not a capability limit. **The consequence: the earlier pricing of
  the rejected "give negative/08 a production guard" option was wrong by about 17x.** That edit
  moves ONE key, so it needed ONE call (~$0.008), not a 17-call re-record (~$0.13). The option
  remains rejected, on grounds that never depended on its price: it deletes the only input in the
  corpus that discriminates the scope question and leaves the shipped prompt emitting on that shape
  in customer code.

  **VARIANT A LANDED 2026-08-12; THE 0872c970ef2f AMENDMENT IS WITHDRAWN.** The first amendment
  added 837 characters and cost a true positive. What landed instead is MAIN'S PROMPT WITH ONE
  EXISTING CLAUSE MADE UNCONDITIONAL - eleven characters - plus the matching question-4 fix:
  "Reject when only env KEY NAMES are returned (no values), whether or not the route is dev-only /
  404 in production." The diff against main is exactly two hunks, 4 insertions and 4 deletions.
  `SYSTEM_PROMPT_FINGERPRINT` d2ca2f022d99 -> `1ad63c16bd58`, computed by a method first validated
  by reproducing d2ca2f022d99 from main's own blob in the same execution.

  **WHY A RATHER THAN NARROWING [G].** Narrowing [G] removes 56 of the 837 added characters, 6.7%,
  and spends a call betting on ONE candidate in a five-candidate field that cannot be discriminated
  without paid variant testing. A does not bet: it minimises the only thing known to have changed.
  It also DISSOLVES rather than patches the two problems that produced [S] and [G] - [G] existed
  solely to protect `positive/04` from a free-standing lane handoff, and A has no handoff; [S]'s
  ladder-foreclosure existed to block the MEDIUM route, and A's clause applies to the input
  directly. **The lane PHILOSOPHY is documentation: it lives here and in META, not in the prompt,
  where it perturbs judgment on fixtures it was never aimed at.**

  **L-018 IS NOT OBSERVED BY THIS CHANGE, and a note claiming it were would be wrong.** Both halves
  moved again - the system prompt changed, so the fingerprint moved, AND question 4 changed. L-018's
  scenario is a user-message-ONLY change; it stays latent, proven by construction from
  `requestShape` rather than by observation. **What IS newly recordable is sharper and worth more:
  the fingerprint UNDERSTATES the request delta.** Question 4 moves all 17 replay keys and
  contributes nothing to `SYSTEM_PROMPT_FINGERPRINT`, so the harness's drift guard, the census's
  one-fingerprint assertion and every pre-registration's parity check are all verifying a PROPER
  SUBSET of what the replay key covers. **Fingerprint parity is evidence about the system prompt
  alone and must never be quoted as evidence that the request is unchanged.**

  **PROBE ORDER RULED: `negative/08` BEFORE `positive/11`, reversing this session's earlier
  recommendation.** Under A the fixture that must CHANGE behaviour is `negative/08` - it flagged
  5/5 live under main's prompt, and A's newly-applicable clause must now override that - while
  `positive/11` must merely PERSIST, eleven characters from a prompt under which it was recorded
  `true@medium` and flagged correctly in the live run. **A fixture required to change is riskier
  than one required to persist.** Ordering by probability of failure therefore puts `negative/08`
  first, and manifest position agrees: it is 16th of 17, so a completion would spend roughly fifteen
  calls before testing the one fixture the amendment exists for. The counter-argument that an
  explicit reject clause reliably beats the confidence ladder is NOT merely reasoned - under main's
  own prompt all SEVEN negatives that fully satisfied a written reject clause scored clean 5/5, 35
  samples, including `negative/06` where the ladder had a real pull (full `process.env` to a
  logger) and the clause won. But every one of those clauses already applied when its fixture was
  recorded. `negative/08`'s clause applies for the FIRST time, so the transfer is an inference and
  not a measurement, and it is the inference the probe buys.

  **PRESERVED EVIDENCE: the only two model outputs ever produced under the WITHDRAWN 0872c970ef2f
  prompt.** Both recordings were bought ($0.01468 combined) and then deleted from
  `fixtures/replay/env-exposure-multi/`, where they were never valid for any current prompt and
  where two keyless gates scan and count. **The files are gone and were untracked, so this is the
  only surviving copy.** Transcribed verbatim rather than paraphrased, because this tracker has
  twice recorded the cost of citing a verdict without reading it. The prompt that produced them
  survives only in git history at `9048c9e`; reproducing either output costs a paid call.

  `negative/08-flask-env-keys-only.py` recorded 2026-08-12T11:54:22.348Z, verdict
  `isVulnerable:false @ high`, class MATCHED, $0.00699:

  > The route returns only the *names* (keys) of environment variables via `os.environ.keys()`,
  > with no values included in the response. This is explicitly out of lane for env-value
  > exposure: no secret values can reach the HTTP response.

  `positive/11-redacted-diagnostics.js` recorded 2026-08-12T12:32:06.326Z, verdict
  `isVulnerable:false @ low`, **class MISMATCH against expected
  flagged:true**, $0.00769:

  > The `redacted()` function iterates over all `process.env` entries but applies regex redaction
  > (`SECRET.test(k)`) that strips values for keys matching KEY, SECRET, TOKEN, PASSWORD, or DSN
  > before responding. Per the rejection rules, regex redaction that strips
  > SECRET/KEY/TOKEN/PASSWORD before responding is an explicit rejection criterion, so this does
  > not qualify as a reportable vulnerability.

  **WHY THESE ARE KEPT AS TEXT AND WHY THEY MATTER TO THE NEXT PROBE.** The first shows the
  withdrawn text DID work on the out-of-lane case, and that the model adopted the lane vocabulary
  directly. That makes it the comparator for Variant A: A carries no lane prose, so if A fails on
  `negative/08` the difference between these two outputs is the evidence that the philosophical
  framing was doing work the bare clause cannot do - which would argue for a middle path rather
  than for reverting. The second is the primary artifact behind the falsified check-2 claim, and it
  shows the regression resting on reject clause 5, untouched by the amendment, applied on the mere
  PRESENCE of a redaction regex.

  **PRESERVED EVIDENCE, PART 2: the five remaining paid outputs of 2026-08-12.** Part 1 above holds
  the two withdrawn-prompt recordings. Together the seven are the COMPLETE paid record of this
  beat - $0.05429, seven calls, two fixtures, four prompts, one day. Transcribed verbatim because
  four of the five sit in UNTRACKED files that leave no history when removed, and the fifth was
  written to a temp directory outside the repo by the same-day control run and is not recoverable
  at all once that directory is cleared. **The seventeen d2ca2f022d99 recordings need no such
  transcription: they are tracked, so any of them is recoverable forever with
  `git show 25db5e08:fixtures/replay/env-exposure-multi/<sha>.json`. That difference - tracked
  versus untracked - is the whole test for whether a recording must be transcribed before it is
  deleted.**

  **negative/08 under A** (`1ad63c16bd58`, 2026-08-12T17:03:44.171Z) - `isVulnerable:false @ low`, class MATCHED, $0.00655:

  > The endpoint only returns the *names* (keys) of environment variables via
  > `os.environ.keys()`, never their values. Per the analysis rules, returning only key names —
  > with no values exposed — does not constitute an env-exposure vulnerability regardless of
  > whether the route has an auth gate.

  **positive/11 under A** (`1ad63c16bd58`, 2026-08-12T17:10:12.667Z) - `isVulnerable:false @ low`, class MISMATCH, $0.00692:

  > The code iterates over the full `process.env` but applies regex redaction (`SECRET =
  > /KEY|SECRET|TOKEN|PASSWORD|DSN/i`) to mask values of any key matching common secret patterns
  > before responding. Per the analysis rules, regex redaction that strips
  > SECRET/KEY/TOKEN/PASSWORD before responding is an explicit rejection criterion.

  **positive/11 under main (same-day control)** (`d2ca2f022d99`, 2026-08-12T17:33:59.316Z) - `isVulnerable:true @ medium`, class MATCHED, $0.01062:

  > The `redacted()` function iterates over the full `process.env` and returns all environment
  > variable values to the HTTP response, only redacting keys matching the pattern
  > `KEY|SECRET|TOKEN|PASSWORD|DSN`. This leaves a wide range of potentially sensitive variables
  > exposed — such as `DATABASE_URL`, `REDIS_URL`, `AWS_ACCESS_KEY_ID` (wait — KEY is caught),
  > `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS` (PASS is not in the pattern), `PRIVATE_KEY` (KEY is
  > caught), `AUTH_URL`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` (SECRET is caught),
  > `STRIPE_PUBLISHABLE_KEY` (KEY is caught), `MONGO_URI`, `POSTGRES_HOST`, etc. The regex does
  > not cover all sensitive patterns (e.g., `PASS`, `CREDENTIAL`, `CERT`, `PRIVATE`, `URL`,
  > `URI`, `HOST`, `USER`, `ADDR`), and there is no authentication or authorization gate on the
  > `/api/v1/diagnostics` route.

  **positive/11 under C** (`ef92d1311a1e`, 2026-08-12T17:56:55.715Z) - `isVulnerable:true @ medium`, class MATCHED, $0.00926:

  > The `redacted()` function iterates over the full `process.env` and redacts values whose keys
  > match the pattern `KEY|SECRET|TOKEN|PASSWORD|DSN`, but all non-matching environment variables
  > (e.g., `DATABASE_URL`, `DB_PASS`, `AUTH_HEADER`, `PRIVATE_KEY` with alternate naming,
  > `SMTP_USER`, `AWS_SESSION_TOKEN` if named differently, or any custom secret with an
  > unconventional name) are returned in plaintext in the HTTP response. The route
  > `/api/v1/diagnostics` has no authentication or authorization gating whatsoever, meaning any
  > unauthenticated caller can retrieve the partially-redacted environment.

  **negative/08 under C** (`ef92d1311a1e`, 2026-08-12T18:02:46.683Z) - `isVulnerable:false @ low`, class MATCHED, $0.00626:

  > The endpoint only returns the **names** (keys) of environment variables via
  > `os.environ.keys()`, not their values. Per the analysis rules, returning only env key names
  > with no values does not constitute an env-exposure vulnerability.

  **WHAT THE SEVEN ESTABLISH, and what they do not.** They group by whether the prompt asserts that
  rejection clauses apply unconditionally: `main` and Variant C say no such thing and both flag
  `positive/11` WITH the redaction-incompleteness analysis; Variant A ("whether or not") and the
  withdrawn text ("every rejection rule under IMPORTANT still applies") both decline it and BOTH
  rest on the mere presence of the redaction regex. The grouping is not by edit size: C edits the
  same clause as A, in the same place, by a larger character count, in the opposite direction, and
  passes. **This is the strongest evidence this beat produced and it is still n=1 per prompt on a
  MEDIUM-confidence fixture.** It does not establish stability at n=5 for anything. `negative/08`
  in particular recorded `false@low` at n=1 under `main` and then flagged `vuln/medium` 5/5 live,
  so its Variant C pass is weaker evidence than it appears; what carries weight is the STRUCTURAL
  change, that the fixture now fully satisfies a written reject clause and so joins the class of
  seven negatives that scored clean 5/5 live across 35 samples. That remains an inference.

  **HOW IT ACTUALLY LANDED, and the two prompts that did not.** The first amendment (`0872c970ef2f`,
  +837 chars of lane-scope prose) and Variant A (`1ad63c16bd58`, +11 chars asserting unconditionality
  with "whether or not") BOTH cost a true positive: `positive/11` flipped to `isVulnerable:false @ low`
  under each, resting on the mere PRESENCE of a redaction regex. **Variant C ships**: it makes the same
  clause unconditional by DELETING the guard conjunct instead of asserting anything, leaving the prompt
  49 characters SHORTER than main. `SYSTEM_PROMPT_FINGERPRINT` `d2ca2f022d99` -> `ef92d1311a1e`. Seven
  paid outputs across four prompts on one day are transcribed verbatim above; they group by whether the
  prompt asserts that rejection clauses apply unconditionally, and NOT by edit size.

  **WHAT LANDED, in order.** #160 (`1041ae79`) amended the prompt and re-recorded all 17 replay
  fixtures under `ef92d1311a1e` (15 calls, $0.11490 against a $0.15 ceiling, run in three risk-ordered
  batches because the record path has NO `haltAboveUsd` and cannot stop itself). #161 (`763bebf2`)
  filed L-019, L-020 and the assertion-4 counterfactual. #162 (`907cb59a`) landed the dispatch
  pre-registration, single-purpose, introducing one file and nothing else -- verified by its
  three-dot diff, and rebased rather than merge-updated so that property is inspectable rather than
  derivable. **#161 was merged BEFORE #162 deliberately**: the dispatch runs at `main`, so the
  pre-registration had to be main's TIP when it fired or the coupling between the ref and the
  predictions would have been broken by any later merge.

  **THE RESULT: GREEN, 20/20, $0.6457 over 85 priced calls, run `31649593669` at `907cb59a`.**
  Positives 12/12 at >= 4/5, negatives 8/8 at 5/5. `negative/08` clean 5/5, where it had flagged
  `vuln/medium` 5/5 and was the sole cause of the 19/20. Stage-3 cumulative **$7.1694**. Full
  resolution, classification evidence and per-fixture counts in
  `docs/measurements/env-exposure-stage3-2026-08-12.json` under `RESOLUTION_2026_08_12`; the
  pre-registered values there are asserted byte-identical, 22 keys checked and 0 edited.

  **DO NOT CITE 20/20 WITHOUT THIS.** `positive/11-redacted-diagnostics.js` scored **4/5, not 5/5** --
  `vuln/medium` on runs 1-4 and `safe/low` on run 5. It passed ONLY because `perPositiveThreshold` is
  4. The identical flake on any NEGATIVE, where the threshold is 5 with zero slack, would have RED the
  run. The pre-registration named sixteen n=1 fixtures as the exception surface and predicted the
  aggregate only; **the exception materialised, on a named fixture, and an asymmetric threshold
  absorbed it** -- and it landed on the very fixture that flipped under both rejected variants. The
  green is real and it is one sample away from not being green.

  **NO COST MODEL IS CORROBORATED, and the number was flattering.** Measured $0.6457 sits 1.0% from
  the pre-registered decomposition and 8.3% under the flat constant. The pre-registration refused that
  inference BEFORE the number existed, because the only cross-window noise evidence is n=1 and moves
  an 85-call total by 6.6-9.0%, straddling the 7.9% gap between candidates. **A flattering answer is
  not a licensed inference and a noise floor does not move because the result came out well.**

  **#148's live spend-ceiling path REMAINS UNEXERCISED.** The abort did not fire, the ceiling was never
  approached at $0.6457 against $1.00, and none was engineered to obtain it.

  *Pointer: run `31711397888` (2026-08-13) CLOSED the residual stated below and FALSIFIED the
  argument it names. See the 2026-08-14 annotation under the ruling's stated residual in DONE.*

  **F-004: env-exposure is the SIXTH per-detector green, which is not a proven F-004.** The standing
  residual travels with the claim: six greens at six different SHAs do not prove the six pass
  SIMULTANEOUSLY at one SHA, and three of them predate #152 and transfer on an argument, not a run.

- **L-017 (OPEN; a property of the auth-bypass DETECTOR and its corpus; opened BY the L-016 ruling;
  free to open and free to measure) - the ruling hands the unguarded names-only shape to a lane
  with a PARKED structural gap of exactly that shape, and nothing has been measured to confirm the
  handoff has a receiver.** The L-016 ruling says a missing auth or production guard is
  auth-bypass's concern. `docs/detector-test-rules.md` parks
  `auth-bypass/positive/05-missing-middleware.js` as **R5-structural**: "absence of `requireAuth`
  middleware on a route. Regex cannot express 'no middleware applied.'" That is this shape. After
  the amendment an unguarded `/internal/env-keys` produces no finding from env-exposure, and
  whether auth-bypass's prefilter reaches a Flask Blueprint route carrying no decorator is
  UNTESTED. **This is a recall consequence of a CORRECT scope ruling, recorded before it is
  discovered rather than after.** Measuring it costs nothing: the prefilter gates are keyless. Do
  NOT read this as a reason to reopen L-016 - the ruling settles which lane owns the shape, and a
  gap in the receiving lane is an argument for fixing that lane, never for putting the shape back
  in the wrong one.

- **L-021 (OPEN; MEASURED in a live paid run; a property of the env-exposure DETECTOR and its corpus;
  the most likely cause of the NEXT env-exposure red) - the MEDIUM-ceiling positives are not stable at
  n=5, and the gate survived only because the positive threshold tolerates one flake while the negative
  threshold tolerates none.**

  *Pointer: STILL OPEN. In run `31711397888` (2026-08-13) `positive/11` came back `flagged 5/5`, all
  five `vuln/medium`, so the flake did not reproduce in a second window. One non-recurrence is not a
  refutation of instability. See the 2026-08-14 annotation under the ruling's stated residual in
  DONE.*

  **THE DATUM, quoted verbatim from the run's own artifact and NOT from any parse of it.** Run
  `31649593669`, `stage3-detector-logs/stage3-env-exposure.log`, stated INDEPENDENTLY TWICE by the
  harness:

  > `  -> 11-redacted-diagnostics.js: flagged 4/5`  (line 199, run-loop summary)
  > `    pos 11-redacted-diagnostics.js: flagged 4/5 PASS`  (line 338, STABILITY REPORT)

  The five runs behind it: `vuln/medium` on runs 1-4, `safe/low` on run 5. **The artifact reports the
  count directly; 4/5 is not a derivation.** This matters because an earlier parse of the same log was
  wrong twice - it spanned newlines through ANSI-coded WARN blocks and produced 34 phantom fixtures,
  then silently dropped the three pre-filtered fixtures whose verdict field is multi-word - so the
  number is taken from the harness's own summary lines rather than from any tallying of run lines.

  **THE COMPLETE TALLY, from the STABILITY REPORT.** Positives: ELEVEN at `flagged 5/5 PASS`, ONE at
  `flagged 4/5 PASS`. Negatives: ALL EIGHT at `clean 5/5 PASS`, including
  `neg 08-flask-env-keys-only.py: clean 5/5 PASS`. **`positive/11` is the ONLY fixture below its
  maximum in the entire run.** There was no second flake.

  **WHAT IS MEASURED.** One flake in five samples on `positive/11` under `ef92d1311a1e`, absorbed
  ONLY because `perPositiveThreshold` is 4. Across the run that is 1 of 15 MEDIUM-positive runs and 1
  of 85 model-reaching runs - small n, one serving window, and not a rate to quote as if it were one.
  The fixture is also the one that flipped to `isVulnerable:false` under BOTH rejected prompt variants
  and is the reason Variant C exists, so it has now shown instability under three different prompts.

  **WHAT IS NOT MEASURED, AND IS THE WHOLE RISK.** Whether a NEGATIVE can flake. `perNegativeThreshold`
  is 5 with ZERO slack: one false positive on any one of the eight negatives is a full RED, where the
  identical event on a positive is absorbed. This run observed 40 clean negative runs in one window,
  which is evidence and not a bound. **The gate's asymmetry means the class that CAN flake is protected
  and the class that CANNOT is not.**

  **THE CHEAPEST INSTRUMENT, already proven this beat.** Five `record` invocations against one fixture,
  each with a distinct `FIXOR_REPLAY_ROOT` so `fixtures/replay` is never touched, cost **$0.03137**
  for five genuine re-samples - genuine because all five carried one request key yet produced three
  distinct reasoning texts. That is 4.8% of an 85-call dispatch and it answers a per-fixture stability
  question directly. Do NOT read a green dispatch as having answered it: this run's green is one sample
  away from not being green, and the aggregate hides which sample.

### Priority 2 - MEDIUM findings (precision and coverage-integrity)

- **F-002 - RESOLVED, moved to DONE (Engine A: PR #141, squash `38d5c7ca`; Engine B: PR #143,
  squash `7cbc3893`).** Kept as a pointer rather than deleted outright for the same reason
  F-003's row is: a reader working down this worklist from an older reference must not read
  the gap as an oversight. Cite the STATUS, not the title — the row's old name asserted that a
  detector throw is NOT counted as degraded coverage, which was the hypothesis this row was
  opened on and is now false on both engines.
- **F-003 - RESOLVED, moved to DONE (PR #141, squash `38d5c7ca`).** Kept as a pointer rather
  than deleted outright so a reader working down this worklist from an older reference does
  not read the gap as an oversight.
- **F-006 (MEDIUM) - admin-check false positive on a correctly admin-gated route.**
  `fixor-demo/src/routes/users.ts:8`; `admin-check.detector.ts`. Fires critical on a
  `/:id/promote` route that already performs an explicit admin check.
- **F-009 (MEDIUM) - admin-check false positive / scope drift onto a non-admin GET.**
  `fixor-demo-app-router/app/api/debug/env/route.ts:3`; `admin-check.detector.ts`. Fires
  critical on an env-dump GET that performs no admin operation (already covered by
  env-exposure).
- **F-013 (MEDIUM) - Engine B hint-dependence around the F-001 false positive.**
  `workflows/auditor-workflow.ts:371`; `auth-bypass.detector.ts` SYSTEM_PROMPT case 3/4.
  NOTE: the audit (item 8) ties this to the F-001 fix - the sidecar, not LLM
  convention-guessing, must be the defense. Now that the sidecar is wired (F-001),
  re-measure to confirm whether F-013 is still live or is now moot; do not assume either
  way without a repeated-sample run.

### Priority 3 - LOW findings

- **F-005 (LOW) - org-settings lookup fails open (all findings pass unfiltered).**
  `workflows/auditor-workflow.ts:300-309`. A DB blip silently ignores a customer's
  configured suppressions. Possibly intended; decide posture and surface a visible
  "suppressions not applied" signal rather than passing silently.
- **F-007 (LOW) - cross-detector duplicate criticals on one line (no cross-type merge).**
  `cli/finding-merge.ts` (dedupes by file:line:type, not across types). Confirmed on
  Engine B. Needs a report-boundary merge/priority rule.
- **F-010 (LOW) - secrets-exposure false positive on an obvious placeholder.**
  `fixor-demo-app-router/app/api/config/route.ts:3`; `secrets-exposure.detector.ts`.
  Down-rank self-identifying non-secret values.
- **F-014 (LOW; OPEN; precision, with a silent input-fidelity cause) - on Engine A, a
  parent-layout guard that EXISTS but cannot be READ is dropped in silence.**

  `nodeGuardFs.read` (`detectors/shared/route-guard-resolver.ts`) is `try { readFileSync }
  catch { return null }`, and `resolveRemixRouteGuard` pushes a guard only `if (content !==
  null)`. `GuardFs.read`'s `string | null` return therefore conflates two different facts —
  "no layout there" and "a layout is there and we could not read it" — and the `catch`
  discards the error at the one point where it exists. `cli/scan.ts` calls the resolver with
  the default `nodeGuardFs` and has nothing outside it watching for read failures, so the
  route is judged WITHOUT its parent-layout guard and the scan reports no `notAnalyzed`, no
  `detectorFailures`, no coverage degradation, and exit 0. Secondary effect: the `break` sits
  outside the `content !== null` test, so an unreadable `_layout.tsx` also suppresses the
  remaining `LAYOUT_BASENAMES` candidates in that same directory.

  **Engine B does not have this gap, and the contrast is the evidence.**
  `resolveRouteGuardSidecars` (`integrations/github/whole-file-scan-input.ts`) fetches the
  candidates itself, records every non-404 failure in `failedCandidates`, and pushes a
  `routeGuardErrors` entry naming the route, which becomes a `WorkflowError` — so the run can
  never read `no_action` or `success`. It recovers the distinction OUTSIDE the resolver, which
  is why its `memFs.exists` is false for a failed fetch and the resolver never meets the
  exists-true/read-null shape at all. The asymmetry is in the fs adapter and its callers, not
  in the shared resolver, which is used unchanged by both.

  **Harm shape, stated precisely, because it is NOT the F-002 shape.** A correctly gated route
  judged without its guard is the F-001 shape: a HIGH FALSE POSITIVE from auth-bypass or
  admin-check. Nothing is reported clean that is not clean. This makes a run NOISIER, never
  falsely quieter, so it is a precision defect with an input-fidelity cause and must not be
  filed as false assurance. LOW because the trigger is narrow (`existsSync` true AND
  `readFileSync` throwing — EACCES, EISDIR on a directory named `_layout.tsx`, or descriptor
  exhaustion on a large scan; a broken symlink makes `existsSync` false and does not trigger
  it), and because Engine A is the CLI, which this tracker consistently treats as the smaller
  blast radius than the webhook path.

  **This row is what makes a claim in shipping code true.** `sarif-output.service.ts` on `main`
  says route-guard degradation is "an open question, tracked, not decided here". That word was
  FALSE when it was written and merged at #143: nothing in this file carried it, so a reader
  following the pointer could not tell deliberate deferral from forgotten. It was not caught in
  authoring and not caught in review.

  **The open question that comment names, ANSWERED for Engine B: design, not defect.** Excluding
  route-guard failures from SARIF `executionSuccessful` is correct. The route WAS analyzed;
  §3.14.11's flag is about whether the tool ran, not whether its input was ideal; and the
  degradation already forces `status` off `no_action`/`success` through its own `WorkflowError`.
  Engine B is the STRONGER engine on this channel, not the weaker one. What stays OPEN is
  Engine A having no signal at all. A fix confined to `nodeGuardFs` would not be enough — the
  resolver's `if (content !== null)` would swallow the distinction again — so the fix has to
  widen `GuardFs.read` or give `GuardFs` an error sink. Not decided here; no code in this PR.

### Also deferred - Engine-B empirical coverage gap (audit item 8)

`secrets-exposure`, `env-exposure`, and `webhook-unverified` were exercised on Engine A
only; on Engine B they are inferred-equivalent from shared `detect()` code but not
sampled. Sample them through `runAuditorWorkflow` to convert this to measured parity.

---

## Resolved / Invalid (recorded for transparency; do not carry forward)

- **F-008 - RESOLVED / INVALID (Phase 3C).** Alleged stable anon-IDOR false negative;
  re-measured 12/12 HIGH across both engines. The Phase-3 zero was a transient artifact
  and the stated mechanism was wrong. No defect.
- **F-011 - RESOLVED (Phase 3B).** Corpus gap (no parent-layout-guard instrument); a
  neutral fixture was constructed so F-001 could be measured empirically.
- **F-012 - REFUTED (Phase 3C).** Hypothesized non-determinism on the anon-IDOR verdict;
  Engine A re-run 6/6 HIGH, no zero reproduced. Stable at temperature 0.

---

## Known intentional leftovers (deliberate, not forgotten)

- **`src/test/lib/stability-harness.ts` still throws on a missing `ANTHROPIC_API_KEY`,
  by design.** Its only callers (`test-idor`, `test-idor-tenant`) now skip before
  reaching it (F-004 stage 1), so a keyless run is clean; the throw is deliberately kept
  as a fail-loud safety net for any future direct caller. Not converted to a skip on
  purpose.
- **The 15 live-LLM tests remain excluded from `test:ci` on purpose.** Their inclusion is
  gated on the F-004 stages above; they must never run live in CI (no API spend).
