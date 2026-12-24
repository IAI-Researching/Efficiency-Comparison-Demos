# Efficiency Protocol (draft v0.1)

Efficiency-Comparison-Demos measures **what extra reasoning effort buys**: one model, one prompt, four effort levels, and the result read against tokens, cost and time. It shares the isolation setup of [Performance-Comparison-Demos](../Performance-Comparison-Demos/PROTOCOL.md) (protocol v1.1: Seatbelt sandbox, clean login-only home, no web tools, one run at a time), with the differences below.

## What a round is

- **One model, one harness, one harness version.** Four effort levels: the model's four lowest settings. If it has only four, that is all of them; otherwise its top setting is left out (GPT 6.2 Sol and Gemini 4 Neon: `low`, `medium`, `high`, `xhigh`; DeepSeek v4.1 Flash: `off`, `low`, `high`, `max`). Only the effort flag changes between runs; the prompt is byte-identical, and the model is never told its effort level.
- **Three runs per effort level** (12 runs in all), executed one at a time, with levels interleaved (lowest to highest, then repeat) so that slow drift in the provider's service does not line up with one level.
- **The video shows each level's median run** by round score, where a build that did not ship scores 0 (so a failed run is the median only if two of the level's three runs fail). All 12 runs are published.

## Results are scores, not just pass/fail

Each benchmark has a **graded score** with no fixed ceiling, so extra effort has room to show. For Last Rampart it is the mean number of waves held over five undisclosed seeds (see the benchmark's `prompt.md`). The pass/fail shell checks still run and are recorded.

## Attempt policy: every run counts (differs from Performance-Comparison-Demos)

In Performance-Comparison-Demos a failed attempt is archived and re-run. Here a run that fails its checks is **a result, not a retry**: shipping a broken deliverable at low effort is exactly what this repo measures. A failed run is published with its tokens, cost and time, scored `0`, and shown as "did not ship".

Only launches the agent did not end itself are retried (revoked login, sandbox or orchestrator fault, an overlapping job), and each is listed in `attempt_notes` and archived outside the repository, as in Performance-Comparison-Demos.

## Efficiency figures

Per run: total tokens (uncached input, cache reads, cache writes, output), API-equivalent cost from the official list price on the day of the round (`Media/scripts/pricing.json`), wall-clock time, and the score. Per level: the median of each. The headline figure is **score per dollar** and the score-versus-cost curve across the four levels.

## Secret seeds

Scoring seeds live in the git-ignored `baseline/secret_seeds.json`. Every model on a benchmark is graded on the same seeds, so they stay undisclosed until the **last planned round on that benchmark** is graded, and are then published with its results (decided 2026-11-20). Until then, anyone can re-run the published strategies against the reference engine on their own seeds.

## Grader changes

- **2026-11-20, Last Rampart, during the Sol round.** The rules-conformance check compared the model's `score` exactly. The prompt says "rounded to 2 decimals" without naming a method, and `Math.round(x * 100) / 100` and `Number(x.toFixed(2))` give results 0.01 apart when the exact value ends in 5 at the third decimal (45.925 gives 45.93 or 45.92). The check now requires the fall tick and log hash to match exactly and allows the score to differ by at most 0.01. All 12 Sol runs were re-graded with the fixed grader (`baseline/regrade.py`, recorded under `regrades` in each `metrics.json`); one result changed: Sol high run 3, from "did not ship" to 45.61 waves held (its fall tick and hash had matched).
- **2026-11-20, Last Rampart, during the Neon round.** Three Neon runs failed rules conformance with simulators that follow the rules correctly. The cause was the view handed to the strategy: the prompt lists `EnemyView.slowed` without a type, and says "All quantities are integers", but the reference passed `true`/`false`. Neon's simulators pass `1`/`0` or the remaining slow ticks, and Neon's strategies test `slowed === 0`, so the same strategy made different choices in the reference than in the model's own simulator. That broke the conformance check, and it also skewed the strategy score.

  An audit then played one fixed probe game, whose choices never depend on the view, through all 19 simulators of both rounds. It compared every field of every `plan()` and `target()` call against the reference. Two fields differ in ways the prompt allows:
  - `slowed`, as above.
  - `state.slots[].x/y`: three Sol simulators give tile numbers, the reference gives centi-tiles.

  Every other field matched in all 19.

  `score.py` now detects which reading the model's own simulator uses and gives the strategy that same view in the reference, for both the conformance check and the strategy score. A strategy is therefore always graded with the view its author wrote it for. The prompt is unchanged, so every model still gets byte-identical text. The model never sees the grader, so no run needed repeating.

  All 19 runs were re-graded:
  - The 12 Sol results are unchanged.
  - Neon low run 2, medium run 1 and high run 2 went from "did not ship" to 38.18, 45.01 and 45.56 waves held.
  - Neon medium run 2 went from 45.69 to 45.65, now scored with its own reading.

  `audit_views.py` in the benchmark folder repeats the audit for any deliverable. Every future conformance failure is checked with it before it is counted as the model's fault.
- **2026-11-21, Last Rampart, during the DeepSeek round.** The runtime check "WebGL Canvas-Only 3D Frame Progression" compares two canvas captures 0.6 s apart and needs them to differ. It took them right after the countdown, at about sim 0.3 s and 0.9 s. In Last Rampart nothing has to move then: wave 1 starts at sim 1.0 s (tick 20) and the camera is fixed. DeepSeek v4.1 Flash high run 1 drew the board correctly but added no idle animation, so both captures were identical and it failed. Its strategy matched the reference.

  The check now waits until the scrubber reaches sim 1.5 s, when wave 1's enemies are walking, and then takes the same two captures (`verify_runtime.py`, `MOTION_FROM`). `baseline/regrade_runtime.py` re-ran only this check on all 29 recorded runs and left every other recorded check as it was:
  - DeepSeek high run 1: "did not ship" to 45.65 waves held (that round was later withdrawn, see the note of 2026-12-14).
  - Neon high run 2 and Neon xhigh run 3: 45.56 and 46.01 to "did not ship". Both pages show the HUD and dock over an empty background: the board, path, turrets and enemies never appear, at 1920×1080 or at 1280×650, in the grader's Chrome or with GPU (Metal) rendering. Neon high run 1, loaded the same way, shows the full board. The old capture window only passed them because the wave number changed from 0 to 1 at sim 1.0 s.
  - The other 26 runs are unchanged.

  Neon high's median moves from 45.47 (run 1) to 45.14 (run 3); Neon xhigh's median is unchanged (47.83, run 2).
- **2026-12-14, Last Rampart: DeepSeek v4.1 Flash round withdrawn.** DeepSeek updated v4.1 Flash after its round of 2026-11-21 (DeepSeek CLI 0.2.2-rc.5), which had stopped after run 2 of each level. The 8 runs were removed from the repository (they remain in git history) and replaced by a fresh full round of the updated model on DeepSeek CLI 0.3.0-rc.2, three runs per level.

## Host software change: Node.js (2026-11-29)

Node.js was first installed on the benchmark Mac on 2026-11-29 (version 26.13.1, updated to 26.14.0 on 2026-12-10). It is on the path the sandbox gives every agent. The prompt, graders and hidden seeds did not change.

- **Without Node.js:** GPT 6.2 Sol, Gemini 4 Neon, Claude Opus 5.5, Gemini 4 Hydrogen, Claude Sonnet 5.5, Claude Fable 5.2, Kimi K3.1 Pro, GPT 6.2 Astra and Gemini 4 Carbon (99 runs, 2026-11-20 to 2026-11-28). In 62 of them the log shows the agent looking for Node.js and not finding it. Some used another JavaScript engine already on the Mac instead.
- **With Node.js:** Showdown Match 2, MiniMax M4, GPT 6.3 Astra, DeepSeek v4.1 Flash (December round), Gemini Helium, Claude Sonnet 5.6 and Claude Opus 5.6.

**Why it matters:** many agents write a program that searches for a better strategy before they ship. Node.js makes that easier to set up and may let the search cover more in the same time. The size of any effect on scores has not been measured.

**How to read the results:** no round spans the change, so comparisons between effort levels of one model are unaffected. Compare models across the two groups with caution.

## Claude Sonnet 5.6 round: run order and token counts (2026-12-22)

- **Deviation: run order.** The 12 runs were done level by level (low, medium, high, xhigh; three runs each), not interleaved as described above, with pauses between some runs, on 2026-12-21 and 2026-12-22. A slow drift in the provider's service could therefore line up with effort level. All runs used Claude Code 2.1.354.
- **Setup fault.** The first launch of xhigh run 1 was cut off when the benchmark login expired. It was archived and re-run, as the attempt policy allows.
- **Token counts.** All three xhigh runs reached Claude Code's automatic context compaction. Its tokens (about 0.38M per run, mostly cache reads) are missing from `telemetry.json` but are recorded in each run's `raw_output.json`, under `modelUsage`. Including them raises the list-price cost of the three runs by $0.15 to $0.16 each: $7.11, $7.47 and $6.74.
- **Log edit (2026-12-23).** One account email address in each of the raw logs of xhigh runs 1 and 3 was replaced with `[EMAIL_REDACTED]`, and the log hashes in their `metrics.json` were updated to match. The pages, scores and other telemetry did not change.

## Claude Opus 5.6 round: setup faults, one replaced run and token counts (2026-12-24)

- **Run order.** The 12 runs were interleaved as described above (low, medium, high, xhigh, then repeated) on 2026-12-23 and 2026-12-24, except the redone medium run 3, which ran last. All 12 published runs used Claude Code 2.1.357.
- **Setup faults.** The first launches of medium run 1 and medium run 3 were cut off when the benchmark login expired. Both were archived and re-run, as the attempt policy allows.
- **Replaced run: medium run 3.** Claude Code updated itself from 2.1.357 to 2.1.358 before medium run 3 was re-launched, so that build ran to its end on the wrong version. It passed 21 of 21 checks with a score of 49.20 and was published first (commit `a663db7`, whose message wrongly says 2.1.357). By owner decision, made after that score was known, it was redone on 2.1.357 so the whole round uses one version. The redone run stands, whatever its score: PASS, 21 of 21 checks, 49.49. It is recorded as attempt 2. The level's median is 49.46; with the first build it would have been 49.32.
- **Version lock.** From high run 3 on, the runner starts a fixed copy of the round's Claude Code version, so an automatic update cannot change it.
- **Token counts.** xhigh runs 1 and 2 reached Claude Code's automatic context compaction. Its tokens (about 0.37M per run, mostly cache reads) are missing from `telemetry.json` but are recorded in each run's `raw_output.json`, under `modelUsage`. Including them raises the list-price cost of those runs by $0.22 and $0.18, to $13.76 and $12.65.

## Showdown Match 2: each AI at its maximum effort (registered 2026-11-29, before the first run)

A one-off cross-lab match on Last Rampart, fixed in writing here before any of its runs started.

- **Settings.** GPT 6.2 Astra at `max` (Codex CLI); Claude Fable 5.2 at `max` (Claude Code); Gemini 4 Neon at `xhigh`, the highest Neon setting Antigravity offers. Excluded on purpose: Codex `ultra` (maximum reasoning plus automatic task delegation) and Antigravity's "Orchestrator (Neon)", because both run several agents.
- **Model keys.** `claude-fable-5.2-max`, `codex-gpt-6.2-astra-max`, `gemini-4-neon-xhigh`, in their own benchmark folder (amendment 1), so the earlier Last Rampart rounds stay as they were.
- **Runs.** Three per AI, nine in all, one at a time, interleaved Fable, Astra, Neon, then repeated, in one queue. Harness versions are the latest published on 2026-11-29: Codex CLI 0.172.0, Claude Code 2.1.332, Antigravity CLI 1.5.20. They are recorded when the queue starts, and the queue stops if one changes.
- **Same rules as every round.** The prompt is byte-identical, scoring uses the same five hidden seeds, and a build that fails a check scores 0 with its cost still counting. A finished build is never retried. Only infrastructure faults are retried, and they are logged in `attempt_notes`.
- **Selection rule.** The video features each AI's middle run by round score. All nine runs are published.
- **Call rule.** The video names a leader only if the leader's lowest-scoring run beats every rival's highest-scoring run. Otherwise it reports the result as too close to call on three runs.
- **Comparison with Match 1.** Astra and Fable are compared with their Match 1 settings (high and xhigh). Neon repeats its Match 1 setting, so the difference between its two rounds is reported as round-to-round drift at an unchanged setting.
- **Cost.** List prices are re-checked on the day of the runs. Any deviation from this plan is listed in the video description.

**Amendment 1 (2026-11-29, before any Match 2 run started).** The queue was stopped while it was still waiting at the login check, so no run had begun. Match 2 now also asks for higher presentation quality:
- **Separate benchmark.** Match 2 runs in `strategy-planning/last-rampart-showdown`. Its `prompt.md` is Last Rampart's `prompt.md` byte for byte (sha256 `6f852f51cad5…`), followed by a new section 8, "Presentation Quality" (whole file sha256 `ecfd47d1a19b…`). Section 8 asks for lighting, materials, models, effects and environment detail, and states that sections 1 to 7 take precedence and that scoring is unchanged. Last Rampart's own `prompt.md` is not edited.
- **Same grader and seeds.** `evaluate.py`, `score.py`, `audit_views.py` and `reference/engine.js` are identical copies, and the hidden seeds are the same file. As a check, Claude Fable 5.2 xhigh run 1 from Match 1 re-grades at 47.64 with the copy, the same as its recorded score.
- **Comparison with Match 1.** Match 2 builds differ from Match 1 in effort setting, prompt (section 8), date and harness version. The video reports Match 1 to Match 2 differences as a combined change, not as the effect of effort alone, and Neon's difference is no longer called drift at an unchanged setting.
- **Capture.** Match 2 builds are recorded at higher quality on the video side (pixel density, GPU rendering, stills). That changes how the builds are filmed, not what they do.

**Amendment 2 (2026-11-29, before any Match 2 run started).** Still no run has begun: the queue has been on hold since amendment 1. Match 2 is now the "Last Rampart Grand Final, Season 1", and it is played on new maps.
- **New public replay seed.** The showdown `prompt.md` names seed `1129` wherever it named seed `42` as the displayed replay, the conformance seed and the `BENCH_REPORT` field (lines 3, 7, 19, 20, 140, 416 and 417; whole file sha256 `eb69f1d5c689…`). Self-check vectors A (seed `42`) and B (seed `7`) are unchanged, because the rules are unchanged. `1129` is the date of this amendment, chosen before any strategy was run on it.
- **Five new hidden scoring seeds, and a new hidden conformance seed.** They were drawn with Python's `secrets` module and none repeats a seed used before. They live in the git-ignored `baseline/secret_seeds.last-rampart-showdown.json`, which also holds a random nonce. Commitment: the file's sha256 is `cd31a79c01866e21313bdf59fdbb756dcda3bc01fd1487ab694be976d6002917`. The file is published with the results. This replaces "the same five hidden seeds" in the registration above and "the hidden seeds are the same file" in amendment 1.
- **Grader.** `score.py` reads the public seed from the seeds file (key `public`, 42 when absent) and `audit_views.py` simulates on 1129. Nothing else changed, and `reference/engine.js` is untouched. The runner picks `baseline/secret_seeds.<benchmark folder>.json` when it exists, so Last Rampart's own rounds keep their seeds.
- **Check.** With the old seeds file, the changed `score.py` gives all nine round-one builds below their recorded scores. With the new file, all nine pass conformance on seed 1129 and on the new hidden seed.
- **Comparison with round one.** Round-one scores stay as published. For the Grand Final, the round-one builds are also scored on the new maps, so the video compares like with like. Those figures were computed before any Grand Final run:

| Round-one setting | Run 1 | Run 2 | Run 3 | Middle, new maps | Middle, as published |
|---|---|---|---|---|---|
| Claude Fable 5.2 xhigh | 48.44 | 48.25 | 46.85 | 48.25 | 47.64 |
| Gemini 4 Neon xhigh | 48.57 | 47.76 | 46.67 | 47.76 | 47.83 |
| GPT 6.2 Astra high | 46.45 | 45.19 | 47.03 | 46.45 | 45.85 |

- **Unchanged.** Settings, model keys, run count and order, version pin, selection rule, call rule, attempt policy and cost rules.
- **Correction to "no run has begun".** The attempts ledger shows one launch: Claude Fable 5.2 max, run 1, at 2026-11-29 23:43 UTC, under the amendment-1 prompt. The owner put the queue on hold minutes later and the process was stopped. It produced no deliverable and nothing from it was kept or looked at. Run 1 for Fable therefore starts as attempt 2, with this noted in its `attempt_notes`. No build had finished, and no Grand Final score existed, when the new maps were chosen.
- **Deviation: run order (2026-11-30, 04:58).** After Fable runs 1 and 2, Astra run 1 and Neon run 1 had finished and Astra run 2 was building, the owner moved Claude Fable 5.2 max run 3 to the end of the queue and holds it until the owner approves it. Order from here: Astra 2, Neon 2, Astra 3, Neon 3, then Fable 3. All other rules are unchanged. This deviation is listed in the video description.
- **Fable max run 3 (2026-12-04).** Fable max run 3 was re-run on the pinned Claude Code 2.1.332 by owner decision; earlier attempts of that run are not kept. The result of the final attempt stands: PASS, 21 of 21 checks, 49.84 waves. Fable's three builds are 49.52, 48.60 and 49.84, so its middle build is run 1 (49.52). The call rule is met: Fable's lowest build (48.60) is above Astra's highest (48.07) and Neon's highest (46.90).
