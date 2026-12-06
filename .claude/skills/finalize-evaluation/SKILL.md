---
name: finalize-evaluation
description: Generate the final evaluation report from completed gate results in .eval/. Reads all gate files, writes the report to output/evaluate-idea/, updates rejected-ideas.md if killed, and cleans up .eval/.
---

# Finalize Evaluation — Report Generator

You generate the final evaluation report from completed gate results. All gate data lives on disk in `.eval/` — you read it, compile the report, and clean up.

## Input

No arguments needed. Everything is read from `.eval/`.

## Prerequisites

Check `.eval/state.md` exists. If not, tell the user there's no evaluation to finalize and suggest `/evaluate-idea`.

Check the `status` field in `.eval/state.md`:
- `completed` or `killed` → proceed
- `in_progress` → tell the user the evaluation isn't done yet, show which gate is next, and suggest `/run-gate`

## Pipeline

### Step 1: Read all state from disk

Read these files:
- `.eval/state.md` — status, reshape depth, debates
- `.eval/idea.md` — final version of the idea
- `.eval/original-idea.md` — original idea as submitted
- All files in `.eval/gates/` — read both `## Summary` and `## Full Output` sections from each
- All files in `.eval/reshapes/` — reshape records (if any)

### Step 2: Determine the final verdict

Based on state.md and gate results:

- **SURVIVED** — all gates passed with PASS, no FLAGs, no debates, no reshapes
- **SURVIVED WITH FLAGS** — all gates passed but one or more returned FLAG
- **RESHAPED & SURVIVED** — reshaped one or more times, then passed all gates
- **SURVIVED AFTER DEBATE** — at least one contrarian returned KILL but the advocate overturned it
- **KILLED** — killed at a gate (contrarian KILL + advocate UPHOLD KILL)

Combine as needed (e.g., reshaped AND survived after debate AND with flags).
- **TEST FIRST** — any gate ended in OVERTURN TO TEST, or the plain answer is "only as a capped test". Give the test plan (money pass mark, period, stop rule, one change to try before stopping, cash at risk) right under the verdict, with the odds the business works if the test is run well (likely / unsure / unlikely) and the reason. Show that the test budget can reach its pass mark.

**The label must match the plain answer.** Write the plain answer to "would you back this?" first, then pick the label that agrees with it: "no" → KILLED (name the gate whose finding decides it, even if every gate returned FLAG); "only as a capped test" → TEST FIRST; "yes" → a SURVIVED variant. Never "SURVIVED" over a "don't back it" answer. With TEST FIRST and odds "unlikely", write the plain answer as "no, unless this test surprises us", so a reader sees a probable loser. (Backtest 2026-12: label and answer disagreed in 6 of 16 cases.)

### Step 3: Write the final report

Create a markdown report at `output/evaluate-idea/YYYY-MM-DD-eval-[idea-slug].md` (create directory if needed).

The report MUST contain:

1. **Original Idea (as submitted)** — from `.eval/original-idea.md`
2. **Structured Idea** — the normalized version with assumptions
3. **Final Verdict** — using the verdict determined in Step 2
4. **Gate-by-gate results** — for each gate file, read `## Full Output` and write a one-paragraph summary per agent (analyst, contrarian, advocate if present)
5. **Debates section** — for any gate where an advocate was invoked, summarize the analyst → contrarian → advocate exchange
6. **Reshape history** — from `.eval/reshapes/`, describe each reshape (what changed, why, which gate triggered it)
7. **Final version of the idea** — from `.eval/idea.md` (may differ from original if reshaped)
8. **Divergence flag** — if reshaped:
   - All reshapes got clean re-runs: note that each reshaped version was re-evaluated through a clean funnel pass from Gate 1
   - Reshape budget hit with forced FLAGs: note the budget was hit and how many reshape attempts were forced to FLAG
9. **Recommended next steps**

### Step 4: Update rejected-ideas.md (if killed)

If the idea was killed (contrarian KILL + advocate UPHOLD KILL), append to `rejected-ideas.md` in the project root:

```
- [YYYY-MM-DD] **Idea Name** — [reason] (killed at: [gate])
```

### Step 5: Clean up .eval/

**Delete the entire `.eval/` directory.** The report in `output/evaluate-idea/` is the permanent record — `.eval/` was working state only.

### Step 6: Prompt next action

Skip this step when running inside `/idea-sweep`: the sweep moves on to its next candidate.

**If SURVIVED (any variant):**

Display the verdict and report path, then use `AskUserQuestion`:
- "Build it" → suggest `/build-idea <report-path>`
- "Evaluate another idea" → suggest `/evaluate-idea`
- "Done" → stop

**If KILLED:**

Display the verdict and report path, then use `AskUserQuestion`:
- "Try a pivot" → ask for pivot description, suggest `/evaluate-idea <pivot>`
- "Generate fresh ideas" → suggest `/find-ideas`
- "Done" → stop

## Important

- This skill does NOT run any gates or invoke any analyst/contrarian/advocate agents
- All data comes from `.eval/` files on disk — do not rely on conversation context
- The `## Full Output` sections in gate files are the ONLY source of truth for what agents said
- Always clean up `.eval/` after writing the report
