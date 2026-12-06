# MTGAI

MTGAI turns a setting prose document into a finished Magic: The Gathering set (cards, art, rendered card images). It is a Python 3.12 backend in `backend/mtgai/`: a multi-stage pipeline served by a local FastAPI app and driven through a browser wizard. Each project is a `.mtg` file plus a user-picked asset folder that holds every stage's output. LLM calls go through llmfacade (Anthropic or local llama.cpp models); art comes from Flux in a local ComfyUI.

## Commands

Run backend commands from `backend/` inside its venv (`uv run <cmd>`, or activate `backend/.venv`).

- Install: `uv sync --extra dev`
- Run the app: `python -m mtgai.review serve --open` (http://127.0.0.1:8080, `--port` to change). `--debug` mounts the QA/debug endpoints and panel; `--supervised` (optionally `--auto-resume`) runs the server under the crash-restart supervisor.
- Before starting the server for the user, fast-forward `master` (`git pull`) first: fixes land on `master` from parallel worktree branches, so a stale checkout makes the user re-report bugs that are already fixed. If the pull isn't clean (diverged, or uncommitted WIP that would conflict), say so and let the user decide rather than force it.
- Tests: `pytest`; one test: `pytest tests/test_validation/test_validators.py -k <name>`.
- Lint and format: `ruff check .` and `ruff format .`
- Import smoke: `python -c "import mtgai"`
- Other CLI commands: `python -m mtgai.review --help`.

## Workflow

Follow `~/.claude/CONTRIBUTING.md`. MTGAI specifics:

- Board: MTGAI (https://trello.com/b/Am3RvaZM), id `69f86a83`, remote `trello` backend. Lists: `To Do` → `Doing` → `Done`. Labels: `bug` (red), `feature` (green), `refactor` (blue), `design` (purple), `infra` (orange), `docs` (yellow). Atomic pickup: `trello --board 69f86a83 grab --from "To Do" --to "Doing"`.
- Default branch: `master`. GitHub: solo public repo, `master` unprotected, so PR + self-merge with no approval.
- Worktrees: `.trees/<short-name>`, exactly one level below `.trees/` (for branch `feat/x` use `.trees/x`, not `.trees/feat/x`). `backend/pyproject.toml` takes llmfacade as an editable path dependency at `../../LLMFacade`; from a worktree's `backend/` that resolves to `.trees/LLMFacade`, a junction to `C:\Programming\LLMFacade`. That junction is not a stale worktree: never remove it.
- Per-worktree bootstrap: copy `.env` from the root checkout to the worktree root, then `cd backend && uv sync --extra dev`. `output/` and `backend/.llmfacade/` are gitignored and start empty in a fresh worktree.
- Verification gate, from `backend/`: `ruff check .` + `ruff format .` clean; smoke `python -c "import mtgai"`; `pytest` (the validation tests in `tests/test_validation/` are the most-protected category: never let them regress). Pipeline, LLM and art changes also get a manual smoke run in the wizard (`python -m mtgai.review serve --open`).
- The `/qa-bot` skill (`.claude/skills/qa-bot/`) drives the app through Chrome against `serve --debug`, files each confirmed bug to the board (`bug` label), and farms each fix to a subagent that runs the runbook end to end (full auto self-merge) in its own worktree.

## Cost gates

- Local-model stages run on llama.cpp. A hosted model call (Anthropic, or hosted image generation) or a GPU art render (ComfyUI/Flux) runs only with the user's explicit go-ahead for that run.

## Environment

- Secrets: `.env` at the repo root holds the hosted-provider API keys; `generation/llm_client.py` and `mtgai/config.py` read it.
- Local models: llmfacade's `llamacpp` provider in managed mode lazily spawns `llama-swap`. Model registry: `backend/mtgai/settings/models.toml`. Setup, gotchas and adding a model: `learnings/local-llm-setup.md`.
- ComfyUI lives at `C:\Programming\ComfyUI` (override with `COMFYUI_ROOT`). The art stages start and kill it themselves; starting it unloads the local LLM.
- The global default preset lives in `output/settings/global.toml`; supervisor heartbeat, crash log and auto-resume state in `output/supervisor/`.

## Rules for every change

- Pydantic v2 for all data structures. StrEnum for enumerations.
- `X | Y` union syntax (not `Union[X, Y]`). `list[X]` (not `List[X]`).
- Line length 100. Imports sorted by Ruff (isort).
- Card schema is the single source of truth: `mtgai/models/card.py`. Field names match Scryfall (`oracle_text`, not `rules_text`).
- Repo-relative paths: never hardcode an absolute path like `Path("C:/Programming/MTGAI/...")` — it breaks on any other checkout / CI. `mtgai/io/paths.py` is the canonical seam: `repo_root()` (the repo root, via `Path(__file__).resolve().parents[3]` from `mtgai/io/`) and `output_root()` (`repo_root()/"output"`, the gitignored sibling of `backend/`). Library code imports these; standalone `backend/scripts/*.py` (not on the package path) inline `Path(__file__).resolve().parents[2]`. A file's own bundled assets (prompt dirs, art workflows) use `Path(__file__).resolve().parent / ...`. External tool roots stay machine-specific but read from env where trivial (e.g. `COMFYUI_ROOT` env var, default `C:/Programming/ComfyUI`).
- Stage output goes under the active project's `asset_folder` (`mtgai/io/asset_paths.set_artifact_dir()`), never a hardcoded `output/sets/<CODE>/`.
- Reminder text: not validated, not LLM-generated. Stripped + injected by `reminder_injector` after review. Validators that touch oracle text must skip parenthesized text.
- All LLM transport goes through `generation/llm_client.py` (`generate_with_tool()` / `stream_text`, on llmfacade). It already writes per-call transcripts and detects repetition loops on local models, so don't hand-roll either.
- Every LLM call's `temperature` resolves to a named constant in `generation/temperatures.py`, not a magic number. Temp 0 (`GREEDY`) is cloud-only (local greedy decode loops), and any low-temp local call pairs with a per-retry `RETRY_TEMP_STEP` bump; see `docs/llm.md`.
- AI work runs under the app-wide AI mutex (`mtgai/runtime/ai_lock.py`, one AI call at a time): wizard endpoints use `guarded_ai(...)` in `pipeline/server.py`, engine stages `ai_lock.hold(...)`. The lock is strictly non-reentrant (a nested acquire silently skips its body), so acquire once at the outermost layer. Long-running workers poll `ai_lock.is_cancelled()` at loop/call boundaries so Cancel works.
- The wizard never uses native `window.confirm/alert/prompt`: they freeze page JS and hang the Chrome QA driver. Use `window.MTGAIDialog` (`wizard_dialog.js`), and `window.MTGAILightbox` for image zoom.
- Building or modifying a wizard tab: read `plans/wizard-tab-conventions.md` first.

## Where the repo misleads

- ASD is legacy: don't use it. The toolchain is set-agnostic; ASD is not a default `--set`/`set_code` value anywhere (the CLI resolves the set code from the active project; artifact paths come from the project's `asset_folder`). It survives only as tracked files under `output/sets/ASD/` (`cards/`, `mechanics/`, `reports/`) plus incidental mentions in standalone dev scripts and old docs/learnings. Don't build on it, generate into it, or cite it as the example set. New work uses the wizard's per-project `.mtg` flow with the user-picked asset folder.
- All of `output/` is gitignored. The ASD files above stay tracked; new artifacts in `output/` won't be picked up by git.
- `mtgai/io/card_io.save_card`'s `output_root` argument (writing to `output/sets/<CODE>/cards/`) is a back-compat path for old scripts; pipeline code passes `set_dir` or relies on the active project.
- Task tracking lives on Trello. `plans/TRACKER.md` is deprecated.
- The standalone `/theme`, `/review`, `/progress` and `/booster` pages are deleted; the wizard covers them. `docs/ARCHITECTURE.md` says how to recover them from git.

## Docs

- `docs/ARCHITECTURE.md`: pipeline overview, key modules, settings, cross-cutting runtime (AI mutex, tab state, active project, progress UI, dialogs), QA/debug harness. Start here before a change that spans subsystems.
- `docs/pipeline-engine.md`: re-entrant stages, review→regen caps, live break points, history snapshots, rerun vs retry, edit cascades, server supervisor and auto-resume. Read before touching `pipeline/engine.py`, stage order, or the wizard's edit/rerun/retry flows.
- `docs/generation-stages.md`: theme extraction, mechanics, archetypes, skeleton, reprints, lands, card generation.
- `docs/validation-and-review.md`: validators, the Conformance & Interactions gate, AI design review, finalize.
- `docs/art.md`: ComfyUI lifecycle, art/render stage topology, visual references, set symbol, art prompts, character references.
- `docs/rendering.md`: frames, mana symbols, land watermarks, the rendering stage.
- `docs/llm.md`: `llm_client` and prompt caching, local models, context tiers, temperatures, repetition guard, call logs.
- `plans/wizard-tab-conventions.md`: patterns every wizard tab follows.
- `.claude/skills/qa-bot/`: QA bot method and the debug endpoint reference.
- `learnings/`: write-ups and benchmarks from earlier work (local LLM setup, Gemma loops, frame generation). `research/`: design research. `plans/`: plans, some stale.
