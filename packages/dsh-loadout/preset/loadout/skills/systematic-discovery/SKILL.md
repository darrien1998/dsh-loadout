---
name: systematic-discovery
description: Use before proposing an answer when the answer or method is unknown, the task asks for an optimum or guarantee (minimum, always, every), undocumented behavior must be reproduced or explained, or the task depends on an algorithm, library, format, error, or domain rule you cannot state precisely.
---

# Systematic Discovery

Turn "I don't know" into a checked answer, one layer at a time. Finish each layer with the result it names. When new evidence contradicts an earlier layer, return to that layer. A small unknown may need one line per layer.

## Layer 1 - Locate the answer

State the goal and how a correct answer would be recognized. Sort what you have into known (with evidence), assumed, and unknown. A memory of an unfamiliar topic and a resemblance to a familiar problem both count as assumed until something here confirms them. When a familiar method fits and each of its preconditions holds, use it and leave this skill.

Split the unknown into small questions and decide where each answer can be found:

| The answer is | First move |
| --- | --- |
| Written down: library, API, standard, error text, domain rule | Read the primary source for the version in use, then confirm it on a small case |
| Observable: it runs and nobody can explain it | Probe with controlled inputs, change one factor at a time, record every input and output |
| Held by the user: intent, policy, private data | Ask one precise question and continue with the rest |
| Not known yet: no method fits | Derive it through the layers below |

When the first move answers a question, take that answer straight to Layer 5 as the candidate.

Result: small questions, each with a place to find its answer.

## Layer 2 - Build the check

Before proposing an answer, get a way to judge it that does not depend on it: brute force on tiny inputs, a reference implementation, recorded behavior, a second independent source, or properties every correct answer must satisfy. If no check is possible, say so and treat later results as conjecture.

Result: a check that accepts a case solved by hand and rejects a deliberately wrong answer.

## Layer 3 - Shrink, then grow

Solve the smallest version that still contains the unknown: tiny sizes, one constraint at a time, extreme and degenerate inputs. Then restore difficulty one step at a time. The step that breaks the current answer shows where the unknown is.

Result: a table of small solved cases.

## Layer 4 - Find structure

Search the table for what stays constant, grows steadily, repeats, or mirrors. Try another representation: a graph, state machine, recurrence, geometry, or the problem in reverse. Compare with known problems of the same shape and name the precondition that differs. For a quantity, bound it from both sides.

Result: one or more candidates, each stated in one sentence.

## Layer 5 - Attack the candidates

For each candidate, write a prediction that fails if it is wrong, before running anything. Run the experiment whose result differs most between surviving candidates. Then try to break the leader with exhaustive small cases, random cases, and inputs at every limit the task allows. Shrink a counterexample to its smallest form and name the assumption it broke.

Result: a surviving candidate, or a minimal counterexample and the assumption it removes.

## Layer 6 - Tighten

Update the ledger and return to the layer the evidence points to. Keep the best working answer, even a slow or partial one, until a better one passes the same check. If two rounds leave the ledger unchanged, change the representation, the problem size, or the source of information, or solve a weaker version of the question. For long work, keep the ledger in a temporary file so it survives compaction.

```text
Goal: fewest presses to turn off a row of lamps; pressing lamp i flips i-1, i, i+1
Check: breadth-first search over every state, n <= 14
Known: press order is irrelevant, pressing twice cancels (flips commute)
Ruled out: "press the leftmost lit lamp" - state 100 never clears, search needs 2 presses
Candidate: fix the choice for lamp 1, then every later press is forced; try both choices
Attack: 0 mismatches in 32,766 states
Open: proof that later presses are forced; which sizes have unsolvable states
```

Result: an updated ledger and the best answer so far.

## Stop and report

Stop when the acceptance conditions pass, the remaining gap no longer affects the user's goal, or progress needs something only the user has. Give the best answer, the gap that remains, and the next experiment that would narrow it. Label the support for each conclusion:

- Proven: an argument covers every case.
- Tested: no counterexample within the stated range.
- Conjecture: consistent with the evidence, without an independent check.
