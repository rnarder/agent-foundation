# Writing for Agents

Applies to anything an agent loads: the main instructions file (`AGENTS.md`), skill descriptions, skills, and docs reached through a pointer. Adapted from Matt Pocock's `writing-for-agents` and `retro` skills (github.com/mattpocock/skills, MIT).

## Two budgets
For: knowing what each added line costs.
- context load: always-loaded text (instructions file, skill descriptions) costs tokens and attention every turn, used or not; measure it with a script and set a limit
- cognitive load: what the human must remember exists; spend it only where human judgement matters
Verify: a script reports the always-loaded size and fails above the limit.

## Pointers and hierarchy
For: material that is reached when needed and not loaded when not.
- a pointer names what the material is and the condition for opening it; put the trigger word first and use one trigger per distinct branch (synonyms are one branch written twice)
- if the agent misses a must-have doc, sharpen the pointer wording first; inline the content only if that fails
- keep in the main file what every branch needs; put reference that only some branches use behind a pointer
- keep a concept's definition, rules and exceptions under one heading
Verify: every pointer states what it opens and when; no long reference block sits above the steps that need attention.

## Steps and completion criteria
For: preventing a step from being closed too early.
- every step ends on a condition the agent can check ("every X listed has Y", a command and its expected output), not on "understood" or "reviewed"
- the strongest criteria are both checkable and exhaustive
Verify: for each step, a reviewer can tell done from not done.

## Pruning
For: keeping instructions short and live.
- one meaning, one place; duplication costs tokens and inflates a rule's weight
- do not cache what the environment already answers (`--help`, config files, directory listings); document the unwritten convention, the reason and the gotcha
- remove no-ops: instructions the model already follows by default; test by running the document without the sentence, and delete the whole sentence when it fails the test
- prefer a concrete instruction to a bare prohibition, since a prohibition brings the banned behaviour into context; keep safety red lines as they are
- re-check old lines when touching a document; additions feel safe and removals feel risky, which builds stale layers
Verify: each line either changes behaviour or records something the agent cannot look up.

## Mechanical rules become checks
For: not accumulating prose rules for what a script can enforce.
- if a violation has a fixed pattern (format, banned call, path, limit), build a deterministic check (gate, test, linter, health contract); keep prose for judgement calls
- if a check already exists but is unwired or silently broken, that is the finding
Verify: each recurring mechanical error has a check on the real path.
