---
name: idea-sweep
description: Run every find-ideas preset with and without --edge (10 ideation runs), dedupe the ideas, triage each one with a quick Chrome check against the kill rule, then, after the user picks the survivors, evaluate them one at a time through the full gate funnel. Use when the user says "/idea-sweep", "run all presets", "full sweep", or wants a fresh batch of ideas found and evaluated end to end.
---

# Idea Sweep — Find, Triage, Evaluate

One pass from nothing to evaluated ideas: 10 ideation runs, a cheap triage, one stop for the user, then the full funnel on the ideas they keep.

Runs in the **main session only**: triage and the gates' browser checks need Chrome, which subagents can't drive.

## Input

`$ARGUMENTS` is optional:
- **Empty:** all presets in `pipeline.md` plus the open run, each with and without `--edge`.
- **Preset names** (e.g. `/idea-sweep marketplace-first subscription-service`): only those, both ways.
- **`--no-edge`** or **`--edge-only`:** run one side only.

## Step 1: Ideation (10 runs in parallel)

Runs = `normal` (open run, no Focus line) + every `### <name>` under `## Presets` in `pipeline.md`, each with and without edge.

1. Move the existing `.ideas/runs/` to `.ideas/runs-previous/` (replacing whatever is there), then recreate `.ideas/runs/`.
2. **Before the venue-first runs:** read `venues.md`. If it has fewer than ~8 venues that allow paid links, add more first: read candidate venues' rules pages in Chrome (forums, Facebook groups the user belongs to, Discord rules channels if visible; Reddit can't be read, ask the user to paste a sub's rules) and record each one in `venues.md` with the quoted rule and date. Send the venue-first runs `venues.md` under a `## Checked venues` heading.
3. Build each run's ideation prompt exactly as `/find-ideas` Step 1 describes (preset Brief and search budget, Founder economics, Founder edge on edge runs, Founder channel fit, Already tried). Read the find-ideas skill for the details; the do-not-repeat list is the same for all 10 runs.
4. Launch the 10 **ideation** subagents in one message, in the background. Don't do other work in the meantime; wait for the notifications.
5. For each run, write its raw output to `.ideas/runs/<run>/raw.md` and each idea to `.ideas/runs/<run>/idea-N.md` in the find-ideas file format (`<run>` is the preset name, with `-edge` appended on edge runs). Keep each idea's **Evidence** section verbatim.

## Step 2: Dedupe

Write `.ideas/runs/COMPARISON.md` (the format of the previous one in `.ideas/runs-previous/COMPARISON.md` is a good model):
- A table of runs × with/without edge, listing idea names.
- **Repeats:** ideas that came up in more than one run. Merge them into one candidate, keeping the strongest evidence from each. Note when several runs rest on the same single source (that counts as one data point).
- **Already killed:** any candidate that matches an entry in `rejected-ideas.md` or a report in `output/evaluate-idea/`. Drop it, unless it answers the reason that idea was killed; then keep it and say how.
- **With vs without edge:** two or three lines on how the batches differ.

## Step 3: Triage (Chrome)

For each remaining candidate, before any gate agent runs:

1. **Product check:** Google the exact product in the target country and language, plus "[need] gratuit / générateur / calculateur" (or the English equivalent). List the free and paid products that do the same job.
2. **Channel check** (when the idea sells through a marketplace or store): open the newest listings (the "new" sort or the store's API) and note their sales or install counts. Where an API exists (Atlassian, Forge Bazaar, etc.), use it and count properly rather than eyeballing a page.
3. **Evidence check:** open the 1–2 sources the idea leans on most and confirm the numbers it quotes.
4. Apply the kill rule under `## Founder economics` in `pipeline.md`. Competitors alone are not a kill. Kill only on rule 1, 2 or 3, and say which, with the link that shows it.

Batch Chrome actions, decline non-essential cookies, stop on a candidate once the answer is clear. Reddit can't be read; if a verdict hinges on it, note it for the user to paste.

Write the results to `output/evaluate-idea/YYYY-MM-DD-idea-sweep.md`:
- One table: candidate, run(s), triage verdict (KILL rule N / CONTINUE), the reason in one line, source link.
- For each CONTINUE: what the check found that supports it, and the open question the gates must answer.

Append each triage kill to `rejected-ideas.md`:
```
- [YYYY-MM-DD] **Idea Name** — [reason, rule N] (killed at: triage)
```

## Step 4: The one stop

Show the user the triage table in chat, short. Then `AskUserQuestion` (multiSelect) listing each CONTINUE candidate with its one-liner and the open question, recommended ones first. Nothing runs past this point without their pick. If no candidate survived, say so, give the pattern behind the kills in two or three lines, and stop.

## Step 5: Full evaluation, one at a time

For each picked candidate, in the order the user listed them (or recommended order):

1. Display `--- Evaluating [name] ([i] of [n]) ---`.
2. Invoke Skill `evaluate-idea` with the idea's file path (`.ideas/runs/<run>/idea-N.md`; for a merged repeat, write the merged version to `.ideas/runs/merged-<slug>.md` first and pass that). Carry the triage findings into `.eval/orchestrator-evidence.md` so no gate agent repeats them.
3. Invoke Skill `run-gate` with `--auto`. Follow run-gate in full, including your take after every agent and the browser checks.
4. When run-gate calls `finalize-evaluation`, skip its Step 6 prompt (the sweep decides what comes next) and move to the next candidate.
5. After each idea, add its final verdict and report path to the sweep report.

## Step 6: Wrap up

Finish the sweep report with:
- A final table: every candidate, where it died (triage or gate) or that it survived, and the report link.
- The pattern: what killed most ideas, and whether a brief in `pipeline.md` should change so ideation catches it earlier. Propose the edit; don't make it without the user's yes.

Tell the user the survivors (if any) with the next step for each (`/build-idea <report>` or the cheapest marketing test), and the report path.

## Important

- The only stop is Step 4. Don't ask between ideation runs or between gates.
- Don't run gates on a candidate the triage killed.
- Personal details stay in gitignored files (`.ideas/`, `output/`, `rejected-ideas.md`); this repo is public.
