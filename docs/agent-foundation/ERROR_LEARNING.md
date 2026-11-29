# Error Learning

## Incident RCA
For: every outage or important error leaves a root cause and a prevention.
- record: repeatable errors, regressions, false assumptions, wrong routing, unexpected cost, isolation or verification failures, changes that failed on the real host
- format: what happened · why · what was changed · what prevention remains
- service incident: current health, logs around the first failure, legitimate maintenance or real outage?, repeated signatures, does the fix target the cause or just the noise?
- an automatic restart recovers, it does not explain: review the logs anyway
- destination: mechanical part → script/test; rule → `AGENTS.md` or skill; host incident, gotcha or workaround → the agent's incident log (even if environment-specific)
- acceptable workaround: disables only something non-critical, keeps main access working, documented with impact and rollback, verified on the real process; review it after every update and remove it once upstream fixed it
Verify: every recorded incident has a root cause and a concrete prevention (script, test, gate or rule).

## Diagnose with a probe first
For: failures with an unknown cause, or whose recovery did not hold. Adapted from Matt Pocock's `diagnosing-bugs` skill (github.com/mattpocock/skills, MIT).
- first build a probe: one command, already run, that goes red on this failure and green once fixed; it asserts the exact symptom, is deterministic, fast and runs unattended; theorising before it exists is the failure to avoid
- ways to build it: dry-run the failing job, replay a saved input, diff last-good against now and bisect, check dependency status pages, loop an intermittent trigger to raise its rate
- minimise: remove inputs, config and steps one at a time until each remaining element is load-bearing
- write 3-5 ranked hypotheses, each with a prediction ("if X is the cause, changing Y removes it"); a hypothesis without a prediction is discarded or sharpened
- instrument one variable at a time and tag temporary output so cleanup is one search
- prevention follows the failure type: a mechanical failure gets a deterministic check, a judgement failure gets a short rule with a completion criterion
- redact secrets before showing commands, logs or payloads
Verify: every diagnosed incident names the probe, the confirmed cause and the check or rule that now guards it, and no temporary debug output remains.
