---
name: idea-sweep
description: Run the open run and every find-ideas preset (founder edge only on request), dedupe the ideas, triage each one with a quick Chrome check against the kill rule, then, after the user picks the survivors, evaluate them one at a time through the full gate funnel. Use when the user says "/idea-sweep", "run all presets", "full sweep", or wants a fresh batch of ideas found and evaluated end to end.
---

# Idea Sweep — Find, Triage, Evaluate

One pass from nothing to evaluated ideas: one ideation run per preset plus an open run, a cheap triage, one stop for the user, then the full funnel on the ideas they keep.

Runs in the **main session only**: triage and the gates' browser checks need Chrome, which subagents can't drive.

## Input

`$ARGUMENTS` is optional:
- **Empty:** all presets in `pipeline.md` plus the open run, without `--edge`.
- **Preset names** (e.g. `/idea-sweep marketplace-first price-gap`): only those.
- **`--edge`:** also run each one with the founder's background (`founder-edge.md`). Off by default: in the 2026-11-28 sweeps, edge runs found 2 ideas in 5 runs and neither used the edge; the niches it points to were already mined out.

## Step 1: Ideation (all runs in parallel)

Runs = `normal` (open run, no Focus line) + every `### <name>` under `## Presets` in `pipeline.md`; with `--edge`, each one also with edge.

1. Move the existing `.ideas/runs/` to `.ideas/runs-previous/` (replacing whatever is there), then recreate `.ideas/runs/`.
2. **Before the venue-first runs:** read `venues.md`. If it has fewer than ~8 venues that allow paid links, add more first: read candidate venues' rules pages in Chrome (forums, Facebook groups the user belongs to, Discord rules channels if visible; Reddit can't be read, ask the user to paste a sub's rules) and record each one in `venues.md` with the quoted rule and date. Send the venue-first runs `venues.md` under a `## Checked venues` heading.
3. **Source pack (Chrome).** Agents can't read Etsy, Reddit or most app-store review pages, and their WebSearch mostly returns listicles. Before launching, spend about 20 minutes in Chrome collecting raw buyer complaints and sales data, and write them to `.ideas/runs/SOURCE-PACK.md` (each item: URL, what it is, the numbers or a short quote under 15 words):
   - 1–3 star reviews of the top apps in 2–3 app stores (Shopify, WordPress.org, Chrome Web Store, Atlassian), sorted by rating;
   - the most-voted open or "accepted but not shipped" requests on 2–3 vendor idea boards (Xero, Shopify, Notion, HubSpot);
   - Etsy and Gumroad listings with visible sales in 2–3 categories, newest and best-selling;
   - Reddit threads only if the user pastes them.

   Collect with a script where the site allows it (WordPress.org reviews, Shopify app reviews, Discourse boards' JSON, Gumroad Discover with `&sort=most_reviewed`) and use Chrome only for pages that block scripts: Chrome's JavaScript tool returns about 1,000 characters per call. Etsy search pages show no sales or review counts; only listing and shop pages do.

   Vary the stores and boards between sweeps (note which were used at the top of the file). Send the pack to every run under a `## Source pack` heading, with: "Start from these sources before searching; they were read in a browser and outrank search snippets."
4. Build each run's ideation prompt exactly as `/find-ideas` Step 1 describes (preset Brief and search budget, Founder economics, Founder edge on edge runs, Founder channel fit, Already tried). Read the find-ideas skill for the details; the do-not-repeat list is the same for every run.
5. Launch all **ideation** subagents in one message, in the background. Don't do other work in the meantime; wait for the notifications.
6. For each run, write its raw output to `.ideas/runs/<run>/raw.md` and each idea to `.ideas/runs/<run>/idea-N.md` in the find-ideas file format (`<run>` is the preset name, with `-edge` appended on edge runs). Keep each idea's **Evidence** section verbatim.

## Step 2: Dedupe

Write `.ideas/runs/COMPARISON.md` (the format of the previous one in `.ideas/runs-previous/COMPARISON.md` is a good model):
- A table of runs (and with/without edge, if `--edge` was given), listing idea names.
- **Repeats:** ideas that came up in more than one run. Merge them into one candidate, keeping the strongest evidence from each. Note when several runs rest on the same single source (that counts as one data point).
- **Already killed:** any candidate that matches an entry in `rejected-ideas.md` or a report in `output/evaluate-idea/`. Drop it, unless it answers the reason that idea was killed; then keep it and say how.
- **With vs without edge** (only with `--edge`): two or three lines on how the batches differ.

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
