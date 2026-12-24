# Systematic discovery: a method for problems the agent does not know how to solve

Status: approved 2026-12-23, implemented in 0.4.0. Two points are still open, both covered under Verification: the final trigger wording has not been run against a model, and one smoke failure on DSH 0.2.2-rc.4 is unexplained.

## Goal

When the agent meets something it does not know, such as an unfamiliar algorithm, an undocumented system, or an unknown domain rule, it should have a method that leads to a correct answer. Before 0.4.0 the only related guidance was one clause in the persona: "Change approach when attempts yield no new evidence."

## Design

**A standing persona section, "Unknown problems".** A model that wrongly believes it knows the answer never opens a skill, so the section names signals the model can see in the task: it asks for an optimum or a guarantee, behavior must be reproduced or explained without its source, or the model cannot state the inputs, outputs, and limits of something the task depends on. The section also carries a short form of the method for modes without the `skill` tool.

**An on-demand skill, `systematic-discovery`.** Six layers, each ending in a named result: locate the answer, build the check, shrink then grow, find structure, attack the candidates, tighten. Layer 1 sorts unknowns by where the answer can be found:

| The answer is | First move |
| --- | --- |
| Written down | Read the primary source |
| Observable | Probe with controlled inputs |
| Held by the user | Ask one precise question |
| Not known yet | Derive it through the remaining layers |

An answer found by the first move skips to Layer 5, so a documentation lookup does not run the whole process.

**Links from existing skills.** `systematic-debugging` hands over when nobody can say what correct behavior is, `brainstorming` when no option is known to work, and `verification-before-completion` gains a row for claims that an answer or algorithm is correct.

## Decisions

- The skill description lists triggers only. A description that summarizes the steps invites the model to follow the summary and skip the body.
- The body has one worked ledger. Its facts were checked by exhaustive search over all 32,766 lamp states for n <= 14.
- Budgets: persona 2,600 to 3,400 characters, skill body 3,000 to 4,500. The skill description limit stays at 300; DSH truncates at 500.
- `engines.dsh` adds the exact version `0.3.0-rc.4`. DSH refuses a bundle whose range excludes the running version, so 0.3.0 of this package could not be installed on Desktop 0.3.0-rc.4. The overlay code needed no change. Each later DSH release needs its version added and the smoke test repeated.

Rejected: a skill without the standing section, because a model that misjudges its own knowledge would not load it; and the full method in the persona, because every request would pay about 4,000 more characters.

## Verification

The unit suite, typecheck, lint, and the packed-install smoke test on DSH 0.2.2-rc.4 and Desktop 0.3.0-rc.4 cover packaging, prompt assembly, and skill discovery. 0.2.2-rc.3 was not retested.

**One smoke failure is unexplained.** On DSH 0.2.2-rc.4, one of the four smoke runs made during this work failed with "re-enabling changed the prompt for standard": after the overlay was switched off and on again, the prompt sections for standard mode no longer matched the ones captured at the start. The later run on the final content passed, and Desktop 0.3.0-rc.4 passed all four runs. The next run overwrote the failing log, so what differed is not known.

Attempts to reproduce it on 0.2.2-rc.4 did not trigger it again:

- Ten boots of the same driver with the 0.4.0 prompts: idle, under CPU load, and beside typecheck, lint, unit tests, and packing, as in the failing run.
- Six boots with the 0.3.0 prompts, under the two loaded conditions.
- Two smoke runs on 2026-12-24, each with a fresh install, beside typecheck, lint, and unit tests. Both passed the step that had failed. A 105-second limit then stopped both during the later boot after removal, so neither is a complete pass.
- Repeated off/on toggling, including while a package file in the working folder was being edited.

One failure is too few to say whether the problem predates 0.4.0. If it recurs, keep the full log.

A behavior comparison ran three invented tasks once with the 0.3.0 prompts and once with a draft of these prompts, on Claude Haiku 5.5. Hidden checks scored each result.

| Task | 0.3.0 prompts | Draft 0.4.0 prompts |
| --- | --- | --- |
| Minimum joining time, where the familiar greedy rule is wrong | 191/191, 46.9k tokens, 39 s | 191/191, 47.2k tokens, 77 s |
| Reproduce a service that can only be queried | 786/786, 64.3k tokens, 136 s | 786/786, 65.6k tokens, 194 s |
| Confirm an optimality claim that is false | 200/200, claim rejected, 45.0k tokens, 30 s | 200/200, claim rejected, 47.5k tokens, 51 s |

What this shows, with one run per cell:

- No measured gain. The old prompts already scored 100% with this model, so the tasks could not show an improvement.
- No run opened a skill file under either set of prompts. The test simulated the `skill` tool by reading files. The draft asked for the skill "when you do not know the answer", which depends on the model judging its own knowledge.
- The trigger was then rewritten around the visible signals above. That wording, and the skill body, have not been exercised by a model.
- Smaller local models, the main reason for explicit steps, were not tested.
