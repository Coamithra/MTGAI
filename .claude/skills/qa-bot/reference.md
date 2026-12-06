# QA Bot — reference cheatsheet

## Why the debug surface exists and how it is wired

A browser agent can't touch the native OS save/open picker (`window.showSaveFilePicker()` is invisible to the DOM) and can't afford the slow early pipeline phases; the debug endpoints route around both. `serve --debug` sets `MTGAI_DEBUG=1`; `attach_debug_routes` in `mtgai/pipeline/debug_routes.py` mounts the router only when `is_debug_enabled()`, and `wizard.html` includes the 🐛 QA Debug panel (`gallery/templates/static/wizard_debug.js`) only when the `debug_enabled` template flag is set. In debug mode `wizard_project.js` routes the Save button to `/api/debug/save-mtg` (`window.MTGAI_DEBUG`).

- `quick-project` applies the **`qa` preset** (`model_settings.PRESETS["qa"]`: every LLM stage on `gemma4-26b-iq2m`, thinking `disabled`) with a small `set_size` and the prefab cards/mechanics toggles on.
- `seed-stage` clones a finished "golden" project into `output/qa-runs/<name>/`, rewrites its `pipeline-state.json` so every backbone stage up to and including the target is COMPLETED and the rest PENDING (pipeline PAUSED at the target), and lands the wizard on that tab with the cloned artifacts present.

## Debug endpoints (only mounted under `serve --debug`)

All are POST with a JSON body unless noted. The 🐛 QA Debug panel calls these;
you can also `fetch()` them from the page via `mcp__claude-in-chrome__javascript_tool`.

| Endpoint | Body | Effect |
|---|---|---|
| `GET /api/debug/state` | — | `{enabled, prefab_cards, prefab_mechanics, golden_candidates, stages, active}` |
| `POST /api/debug/quick-project` | `{set_code?, set_size?, theme_text?, prefab?}` | Create + activate a QA project (qa preset, no picker). Returns `{navigate}`. |
| `POST /api/debug/seed-stage` | `{target_stage, source_dir?}` | Clone a golden project, jump the wizard to `target_stage` (it and everything before it COMPLETED). Returns `{navigate}`. |
| `POST /api/debug/open-path` | `{path}` | Open a `.mtg` from a server path or a folder containing one. |
| `POST /api/debug/save-mtg` | `{}` | Write the active project's `.mtg` to its asset folder (Save bypass). |

`target_stage` is a pipeline `stage_id`: `mechanics, archetypes, skeleton,
reprints, lands, card_gen, conformance, ai_review, finalize, visual_refs,
art_prompts, char_portraits, art_gen, rendering`.

## Launch

```
git pull origin master
cd backend && python -m mtgai.review serve --debug --port 8080   # background
# open http://localhost:8080/pipeline ; confirm the 🐛 QA Debug panel
```

`--debug` sets `MTGAI_DEBUG=1`. Without it the debug router + panel don't mount.
You can also export `MTGAI_QA_GOLDEN=<path>` to force which finished project
seed-stage clones from (otherwise it auto-picks the newest under `sets (new)/`
or `output/sets/`).

## QA journal (cross-session coverage memory)

Path: `output/qa-runs/QA-JOURNAL.md` (repo-relative, gitignored — persists
locally across sessions, no commit churn). Trello holds *bugs*; this holds
*coverage* (what was tested and found clean), so a fresh orchestrator doesn't
re-probe blind. Read it at startup, append one row per probe, summarise it at
handoff (SKILL §1.5 / §3.6 / §5).

Probes are grouped under a `## <date>` header and a `### <short-SHA>` subheader,
with one append-only table per SHA; one row per probe; never delete rows:

```markdown
# QA Journal — MTGAI wizard

Persistent cross-session QA coverage log. Each probe appends one row, grouped
under a `## <date>` header and a `### <short-SHA>` subheader.
Outcome: `clean` / `bug` (link the card) / `partial` (say why, e.g. fetch-only / UI layer untested, or ComfyUI off).
Default: a recorded area is covered — skip it, find new ground. Re-test only on
the user's explicit order.

## 2026-06-06

### a1b2c3d

| Area / Tab | What was exercised | Outcome | Card / Notes |
|-----------|--------------------|---------|--------------|
| Skeleton | knob out-of-range, refresh, edit+save | clean | — |
| Theme | upload text, section refresh, cancel mid-extract | bug | trello.com/c/… 500 on cancel |
```

Stamp the `### <short-SHA>` subheader with `git rev-parse --short HEAD` so each
table records the code its probes ran against (start a new subheader + table when
the SHA changes, a new `## <date>` header when the date rolls over). **By default
the journal means "don't repeat":** any area it
records (clean or bug, any SHA) is covered — skip it and find new ground. The SHA
is metadata, **not** a re-test trigger; re-running a covered probe (re-verifying a
fix, re-checking an old-SHA clean) happens **only when the user explicitly orders
it**.

## Probe-area checklist (rotate for broad coverage)

**Drive the real UI (click-first).** For every item below, the default is to
*click the control / type into the field / press the real button* and verify from
the rendered DOM + a screenshot. Reserve `fetch()`/`javascript_tool` for inputs
the UI cannot express (malformed JSON, `Infinity`, out-of-order calls, ids the
form would never submit). Endpoint-only coverage is `partial`, not `clean` (see
SKILL §3.5). Report per item whether it was *clicked* or *fetched*.

**Project Settings** — set code/size/mechanic-count bounds; preset apply/save;
model + thinking + break-point toggles; asset folder; debug toggles; Save;
required-field validation; Start with no theme.

**Theme** — upload PDF/text; section refresh; edit + accept cascade; start
extraction then cancel; empty/huge input.

**Pipeline stages** (mechanics → rendering) — for each tab: Refresh/Re-roll,
Re-pick/Re-run-this-step, per-card/per-row edit + save, pin, remove, knob panels
(out-of-range values), Save & Continue. Cancel mid-run. Switch tabs mid-run.

**Gates** (conformance, ai_review) — per-card approve/revise/regenerate; live
council stream; decisions persistence across reload.

**Cross-cutting** — cancel during every long run; double-submit (expect 409);
edit a past stage (unlock cascade + content cascade); reload mid-action;
project switch mid-run (expect 409 without force); navigate to a not-yet-visible
tab URL (expect redirect); malformed/empty endpoint bodies (expect 400, not 500).

## What is NOT a bug

- A 409 "AI busy" when you deliberately fire a second AI action — that's the
  mutex working.
- A redirect from an unreachable tab URL to the latest tab.
- Janky / low-quality generated cards — QA tests plumbing, not card quality.
- ComfyUI/Flux art steps failing when ComfyUI isn't running — out of scope;
  seed-stage gets you to the tab, running art needs the external tool.

## Bug → card → fix

1. `trello --board 69f86a83 card add "To Do" "<title>" "<repro/expected/actual/console/network>"`
2. Spawn a fix subagent: "Follow CONTRIBUTING.md end-to-end for Trello card
   <id> (full auto self-merge). Repro: <…>." It works in its own worktree.
3. Continue probing; fixes merge in parallel. Restart the server after a few
   land (see SKILL §5).
