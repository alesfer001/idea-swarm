# Idea Swarm

Business idea generation and evaluation pipeline using Claude Code subagents.

## Workflow

```
/find-ideas [preset|focus] → generates 3 ideas, stores in .ideas/ (previous batch → .ideas/previous/)
                           presets live in pipeline.md, e.g. /find-ideas digital-products
/evaluate-idea 1         → normalizes idea, initializes .eval/
/run-gate market         → runs market gate
/clear                   → optional: save tokens
/run-gate product        → runs product gate
/clear
/run-gate finance → sales → legal
/clear
/finalize-evaluation     → generates final report, cleans up .eval/
/build-idea <report>     → produces executable build dossier
```

`/idea-sweep` does it all in one go: every preset plus an open run (founder edge only with `--edge`), a Chrome source pack of buyer complaints sent to every run, dedupe, a quick Chrome triage of each idea against the kill rule, one stop for the user to pick survivors, then `/evaluate-idea` + `/run-gate --auto` on each pick in turn. Main session only (Chrome).

## /find-ideas options

When the user wants new ideas, or a session ends with an idea killed and nothing left to evaluate, suggest one of these runs (and say which hasn't been run lately):

| Run | What it does |
|---|---|
| `/find-ideas` | Normal run: demand-first search across industries, no focus |
| `/find-ideas digital-products` | Templates, toolkits, downloadable packs, info products, small self-serve tools |
| `/find-ideas subscription-service` | Online services paid monthly/yearly that run with little founder time |
| `/find-ideas venue-first` | Starts from a place where buyers ask in writing and promotion is allowed |
| `/find-ideas marketplace-first` | Starts from marketplaces with public sales counts (CodeCanyon, Etsy, DriveThruRPG, plugin stores) |
| add `--edge` to any of these | Also uses the founder's background (`founder-edge.md`, local only) |
| `/find-ideas "free text"` | One-line custom focus |

Without `--edge`, ideation ignores the founder's background on purpose, to find ideas we wouldn't think of. Running a preset both ways gives two different batches. Presets live in `pipeline.md`; marketplace-first and venue-first need the main session to read blocked pages (CodeCanyon, Etsy, DriveThruRPG) in Chrome, since the agents can't. During evaluations the main session does the same (see "Orchestrator browser checks" in `/run-gate`) and saves what it reads to `.eval/orchestrator-evidence.md`, which every gate agent reads.

- `/run-gate --auto` chains all remaining gates then calls `/finalize-evaluation`
- `/run-gate market "some idea"` runs standalone (no `.eval/`, debugging only)
- `/clear` between gates is recommended — all state lives on disk in `.eval/`

## Rules

- **Reshape budget:** max 2 per idea. RESHAPE = structural change only (target user, revenue model, product shape, distribution channel). Pricing/messaging/scope tweaks = FLAG.
- **Business model:** no restrictions. SaaS, services, info products, templates, marketplaces, hybrid — all acceptable. Evaluate on demand, viability, and solo-executability.
- **Models:** ideation uses `claude-opus-5-5`; the other 20 agents use `claude-haiku-4-5-20251001`. Change via `model` field in agent frontmatter.

## Architecture

- **Skills:** `/.claude/skills/{find-ideas,idea-sweep,evaluate-idea,run-gate,finalize-evaluation,build-idea}/SKILL.md`
- **Agents:** `/.claude/agents/` — 1 ideation + 5×(analyst, contrarian, advocate) + 5 builders
- **Config:** `/pipeline.md` — gate order, reshape budget, model, **Founder economics** (passed to ideation and every gate agent: income per ongoing founder hour, Claude-speed build estimates, ads allowed, slow channels allowed, sales-heavy = FLAG if revenue is high), presets
- **Working state:** `/.ideas/` (current batch), `/.eval/` (evaluation state — ephemeral)
- **Output:** `/output/evaluate-idea/`, `/output/build-idea/`, `/rejected-ideas.md`
- **Learnings:** `/learnings.md` — which channels have and haven't worked for the founder; update after each marketing test. `/find-ideas` passes its "What this means for new ideas" section to ideation as a hard distribution constraint, and `/run-gate` passes it to the sales gate.
