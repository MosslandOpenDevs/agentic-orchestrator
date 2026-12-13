# Changelog

[한국어](CHANGELOG.ko.md) | **English**

All notable changes to the Mossland Agentic Orchestrator will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed — both paid tiers switched off: paid generation stopped (2026-12-06)

`llm.paid_tiers.debate.enabled` and `review.enabled` in `config.yaml` are now `false`. This is the first step of the foundation's 2026-12-02 decision (stop paid generation in December, archive the site read-only in January). Ledger just before: 9,258 calls / $78.44 in November (self-estimated).

- **Debates keep running, on local `gemma3:4b`.** Schedules and signal collection are unchanged. The debate log carries one degradation WARNING per run (`tier 'debate' is disabled`).
- **No new plan is promoted.** The second-pass review gives no verdict without its tier, so candidates are held at `scored`. `second_pass.enabled` stays on — turning it off would let the local scorer alone promote and auto-approve.
- **`/status` and `/usage` keep their shape.** `llm_router.paid_tiers.*.enabled` becomes `false` and `status` reads `healthy` (an all-local deployment is not degraded). `promotion_review` on `/usage` accumulates only `unavailable`, and once the earlier verdicts age out of the window its `status` turns `insufficient_data` — a consequence of this stop, not a fault.
- **The server's `MOSS_LOCAL_LLM_ONLY=false` is untouched.** The manual `ao` legacy path is still bounded only by the ledger and the budget cap.
- To resume, set both back to `true`. Five tests about what an enabled tier does now pin their own tiers (`enabled_paid_tiers`) instead of reading the shipped config, and one test asserts the shipped config spends nothing.

### Fixed — places the code comments, docs and site described an LLM setup this one is not

Found by reading each claim against the code, `config.yaml`, the production logs and the shared Ollama server (all read-only, 2026-09-11), then corrected through two pre-merge review rounds.

- **An embedding model nothing calls was described as loaded.** `llm/hierarchy.py`, `project/generator.py`, `config.yaml` and `CLAUDE.md` said `qwen3-embedding:0.6b` stays resident on the GPU beside `gemma3:4b` (`CLAUDE.md`: two resident models), two of them adding that any other model name would 404, and on https://ao.moss.land the `/projects` pipeline card listed it as the Embedding model and the plan modal's generation view as a model in use. No commit in the history of `src/` has ever added an embedding call (`git log -G` on `api/embed`, `embeddings.create`, `/api/embeddings` and `def embed(`); the production Ollama's `/api/tags` does not list the model and `/api/ps` shows only `gemma3:4b` loaded; and `gemma3:1b`, `llama3.2:1b`, `qwen3:1.7b`, `qwen3:4b`, `qwen3:8b`, `qwen3:14b` and `nomic-embed-text` are installed, so other names would not 404. The comments now call the model a reserved slot; the card, now a one-column grid, and the modal show `gemma3:4b` alone, as the dashboard has since d42dd01; and `CLAUDE.md` no longer names `project.llm` in `config.yaml` as the source of the project-generation models: nothing uses those keys, and `project/generator.py` and `project/parser.py` hardcode `gemma3:4b`. The `get_fallback_model` comment calling a 9B model the only always-warm local model came from the `qwen3.5:9b` consolidation (135db9c, 2026-05-01); the fallback it annotates returns `gemma3:4b`.
- **An API outage was said to degrade a paid tier to local, and the degradation to be silent.** `CLAUDE.md` ("예산 초과·API 장애 시 gemma로 자동 강등", "설계상 조용히 로컬로 강등된다 (API 장애가 토론을 죽여선 안 되므로)"), the `describe_paid_tier` and `route()` docstrings in `llm/router.py`, three comments in `providers/openai.py` (one reads `retry-once-then-fall-back-to-local`) and two comments in `tests/test_paid_tier_routing.py` said so; `config.yaml` said a spent budget SILENTLY degrades the debate, and `providers/base.py` that the router degrades silently. What `route()` does: a paid tier engages only when `MOSS_LOCAL_LLM_ONLY` is off in the process environment, the tier is enabled with a model, its provider object exists (API key present) and the budget's `can_use_api` is true, checked on every call. Otherwise the call takes local selection (`gemma3:4b`) and `_warn_tier_degraded` logs one WARNING per router instance per tier, which is one per debate run (DEBUG when the caller passed `model` or `force_local`). Once engaged, a failed call is retried `MOSS_PAID_TIER_RETRIES` times (default 2) and then raised, never run on local, and the debate phase drops that agent's response. ba3e4fd (2026-08-06 07:05 KST) wrote the outage wording in the `route()` docstring and the first `CLAUDE.md` sentence quoted above; 32252d3, at 09:11 KST, pinned the tier so API errors are retried and raised; f8125c0, at 13:41 KST, added the WARNING and in the same commit wrote the second `CLAUDE.md` sentence and the `describe_paid_tier` one, so those two were stale the day they landed. The router docstring said the API reports the reason on `/status` and `/usage`; `/status` does not read the budget, and the docstring now says so. `CLAUDE.md`'s model table gains the row it lacked: the second-pass promotion reviewer runs on `llm.paid_tiers.review` (`gpt-5.4-mini`) and holds the idea when that tier is not active or its call fails.
- **Public model lists named the wrong models, and the API in the wrong role.** Both READMEs' feature list promised a cloud API fallback (since ed86571, 2026-01-22): no router path falls back to an API; a paid tier is the first route for the calls that name it, and local is the only fallback. Their architecture diagrams said `gemma3:4b` runs all tasks (644c57d, 2026-08-05) and listed Claude, OpenAI and Gemini on the API side: the router has never had a Gemini provider (`git log -G gemini` on `llm/router.py` is empty), and the one paid model in use, `gpt-5.4-mini` for the debate and review tiers, was not named. Their paid-tier section called the debate the one task allowed onto a paid API, said nothing is spent until the debate's two switches are on, counted four debate call sites (so did the docstring of `tests/test_paid_tier_routing.py`), and said scoring runs on the paid model: the review tier has existed since e6cb6f7 (2026-08-06) and spends under its own `enabled`, there are five call sites (divergence, convergence evaluation, planning draft, planning review, plan revision; the fifth came with c4f7919, merged in #3660 on 2026-08-19), and `IdeaScorer` is `force_local`. The paid-routing header in `config.yaml` likewise said everything but the debate stays local. The overview diagram in `docs/pipeline.md` drew the local Auto-Scorer straight to `promoted (≥7.0)` and its section 2 named only local Ollama; the diagram now sends 7.0 and above through the paid second-pass review (CONFIRM to `promoted`, REJECT to `archived`, the rest held at `scored`, as a note under it spells out), the rows whose box edges were a column off line up again, and the LLM line names both models. `llm/router.py` and `llm/hierarchy.py` said the API is used for critical and final outputs: `_select_model` returns a local model for every `quality`, and `force_api` resolves through a task map that lists only local models, so only a named paid tier or an explicit Claude or OpenAI `model` reaches a paid model; the hierarchy docstring now also says the router has no Gemini provider. The `response_schema` docstring said the OpenAI path is unused in local-only production, true when d6d36b5 wrote it on 2026-08-05; both paid tiers use it now. `docs/deployment.md` put Ollama on the app server; it runs on a separate host.
- **Stale copies of the debate duration, a topic example and the convergence description.** Duration: `CLAUDE.md` said `~30분+` (612dda1, 2026-01-24), `db/restore.py` `a debate for ~30 min` (86b9baf, 2026-08-06), `docs/deployment.md` `토론 1회 ~30분` and `scripts/deploy.sh` `A debate takes ~30 min` (both 4222a19, 2026-08-05), the wedge-limit comment in `scripts/deploy.sh` a healthy run of ~30-40 min, and the `DEBATE_TIMEOUT_SECONDS` comment in `debate/multi_stage.py` that production runs five planning agents per round on local Ollama and settles around 45–50 min. The 92 production debates from 2026-08-19 06:25 UTC, the first after #3660 deployed, to 2026-09-11 00:25 UTC took 113.1–231.9 s for the three phases (median 157.5 s) and 575.7–1249.7 s for the whole cycle with clustering, scoring, second-pass review, translation and save (median 932.8 s). Two local `gemma3:4b` runs on 2026-08-05 took 571.8 s and 646.0 s for the phases and 2142.5 s and 2080.9 s for the cycle, and the next three hit the 5400 s cap. So the ~30-minute copies, close to those two local cycles, have been stale since debates moved to the paid tier on 2026-08-06, and the 45–50 min phase figure matched none of these runs. That cap bounds only the three phases, yet `config.yaml` (twice) and both READMEs called it a cycle budget or cycle timeout; they now call it the cap on the debate phases, and the `request_timeout` comment no longer justifies its value by planning prompts on a 14B fallback model, a sentence eebd8e7 wrote on 2026-05-02 about a model a3cd1ae removed 14 minutes later. Topic example: `CLAUDE.md` said Nvidia AVO took all four slots of 2026-08-22 and one SDK headline seeded eight debates, and the `_select_debate_trend` docstring four consecutive AVO debates and eight for the SDK (both 2026-08-26); in UTC, 08-22 00:25 was an Nvidia Harness trend and only 06:25, 12:25 and 18:25 were AVO, all four slots of 08-21 were the GPT-5 Agent SDK story, and that story seeded nine debates from 08-19 to 08-25 under differently worded headlines. Convergence: the module and class docstrings of `debate/multi_stage.py`, `_run_convergence_phase` and the `DebatePhase` comment in `debate/protocol.py` (all from 5e1fb6a, 2026-01-22), the `merge_threshold` comment, `CLAUDE.md` (7da6909, 2026-01-24), the convergence rows of both READMEs' debate table and the agents-page and debates-page copy on the website said the phase filters, merges, synthesizes or finds common ground. It applies agent scores and takes the top 5 (`top_ideas_to_keep`) as planning's input; nothing in the history of `src/` has ever assigned `merged_from`, `merge_threshold` is only serialized, and every idea stays in `all_ideas` for auto-scoring, where clustering groups duplicates.

Comments, docstrings, docs, user-facing copy and one layout class only: no behaviour change and no version bump. The debate section of `docs/pipeline.md` was #5095's.

### Fixed — `docs/pipeline.md` said debates run on local gemma3:4b with five planning agents a round

Found reviewing #5094, where it was out of scope. The Multi-Stage Debate section named the debate LLM as remote Ollama `gemma3:4b` plus `qwen3-embedding:0.6b`. Every agent call in `debate/multi_stage.py` routes with `paid_tier="debate"`, `llm.paid_tiers.debate` in `config.yaml` is enabled on `openai` `gpt-5.4-mini`, and no code calls an embedding model. The nine production debates that started from 2026-09-09 00:25 to 2026-09-11 00:25 UTC logged 351 `Paid tier 'debate' active: routing to openai:gpt-5.4-mini` lines, 39 each, and no `NOT active` warning. The line's `gemma3:4b` half has been wrong since the paid tier shipped in ba3e4fd (2026-08-06); its embedding half never held: 1a47bc9 (2026-05-02) put the model there, and no commit has ever added code that calls it. The line now names the tier and says four things. A call degrades to local `gemma3:4b` when the process environment lacks `MOSS_LOCAL_LLM_ONLY=false` or the tier's `enabled`, an API key or budget headroom is missing; this is judged per call, so a budget crossed mid-debate moves only the later calls, and a running PM2 app does not see an edit to `.env` alone. The WARNING that reports it is logged once per debate run, while every call routed to the tier logs an INFO line. `/usage` `llm_routing` judges all four causes, but `/status` `components.llm_router` does not read the budget and so does not show a budget degradation. An API error after the tier engages is not degraded: the call is retried up to twice by default, and only if every retry fails is that agent's response dropped.

Five other lines were false too. The PRODUCTION column of the per-round table said 5 planning agents; `debate.normal.planning_agents_per_round` has been 3 since eebd8e7 (2026-05-02), and 5 remains the code's fallback when that key is absent (`_debate_config_from_dict` in `scheduler/tasks.py`). The output line, which said a list of `Idea` objects, now names `MultiStageDebateResult`, which also carries `final_plan` (the `NO_PLAN_GENERATED` string when no non-empty draft survives). The convergence line said the phase evaluates, merges and filters; it scores the ideas and passes the top 5 (`top_ideas_to_keep`) to planning, nothing fills `merged_from` or reads `merge_threshold`, and every idea stays in the result. The topic-memory example said all four slots on 2026-08-22 carried the same story; three did (Nvidia AVO), and the day all four did (the GPT-5 Agent SDK launch) was 2026-08-21 UTC, before the memory existed (#4073, 2026-08-26), so the example now names that day. The time row said ~30 min+ for PRODUCTION; the 92 production debates from 2026-08-19 06:25 UTC, the first after #3660 added the plan revision call and the convergence token budget, to 2026-09-11 00:25 UTC took 113–232 s for the three phases and 576–1,250 s for the whole cycle including scoring, second-pass review, translation and saving, so it now says about 2–4 and 10–21 minutes. Both old figures came from d079895 (2026-01-24), for that day's local-model setup; the production debate logs, kept since 2026-08-05, record no TEST-mode run, so the TEST cell now reads unmeasured.

The rest of the section matches the code and config: 8 and 4 agents a round for divergence and convergence, 3/2/2 rounds, the TEST column's agent and round counts, the 1-hour and 6-hour schedules, and the eight-session topic memory; so do the 16/8/10 pools (`personas/catalog.py`) in the overview diagram and its note just above the section. The section states no token budgets. Docs only; no version bump.

### Housekeeping (GitHub tracker, no code change)

2026-09-11: the 12 `curated:keep` issues the owner had kept by hand on 2026-06-26 (#1, #5, #59, #62, #529, #570, #730, #731, #750, #762, #1011, #2820) are closed as not planned too, each with a note that GitHub issues are no longer a record here, that the label stays as the record of that choice, and that the issue can be reopened. No issue is open (checked 2026-09-11); `CLAUDE.md` and `docs/labels.md` now say so.

### Removed — the manual `ao backlog` GitHub-issue workflow

Owner decision, 2026-09-11: finish retiring GitHub issues as a record. #5092 retired the scheduled mirror and #5093 its transition; the last code that created, labelled, commented on or closed issues was the manual `ao backlog` command group. It is deleted, with everything only it used: `backlog.py`; `github_client.py`; the environment validators in `utils/config.py` (`EnvironmentValidationError`, `validate_backlog_environment`, `validate_environment_for_command`); the legacy four-role plan debate (`debate/debate_session.py`, `discussion_record.py`, `moderator.py`, `roles.py` and their re-exports); `trends/storage.py`, `TrendIdeaLink` and the `trends.storage` block in `config.yaml`; the RSS fetch behind its trend commands (`trends/feeds.py` with `FeedFetcher`, `TrendAnalyzer.analyze_all_periods`, `FeedConfig` in `trends/models.py`, and the `trends.periods` and `trends.fetch` blocks in `config.yaml`); `data/trends/idea_links.json`, which only it wrote, with `scripts/migrate_to_db.py`, the one-time script that read it, and the trend card's GitHub link on https://ao.moss.land to the directory that held it; and the `idea.yml` and `plan.yml` issue templates. Nothing read the four `Config.debate_*` properties or `trends.ideas` in `config.yaml`, so they go too. So does the website copy that described the deleted code: the four-role cards and rotation lines on `/debates` and `/transparency/debates`; the `/trends` schedule panel, which described the daily GitHub Actions run (the page's subtitle, which named RSS feeds as the source, now says collected signals); the agent modal's four-role badge colours and its Role Perspective card, which could only print a raw i18n key; and the i18n keys these used, with the unused `system.workflow.*`, `system.debate.*` and `providers.*` keys that described the deleted workflow. The deleted code's tests go with it: `tests/test_backlog.py`, `TestEnvironmentValidation` in `tests/test_utils.py`, `TestTheDebatePathHasNoGitHub` in `tests/test_debate_pipeline_gate.py`, which patched the deleted client, and `test_both_consumers_load_the_same_feeds` and the other `FeedFetcher` assertions in `tests/test_signals.py`. `tests/test_issue_mirror_retired.py` still fails if a scheduler file contains `github_client`, `GitHubClient` or `create_issue`. Staying: `ao init`, `step`, `loop`, `status`, `resume`, `reset` and `push`; the provider factories; the `github_issue_id` and `github_issue_url` columns and API fields; the issue-template chooser `config.yml`; and the labels on the repository.

Nobody was running it. The last issue it created is #64 (github-actions[bot], 2026-01-21T23:06Z); the Actions workflow that ran it daily at 23:00 UTC was deleted in 5e1fb6a at 2026-01-22T00:16Z. The last issue a person created with it is #22 (2026-01-08T15:37Z): its body is stamped "2026-01-09 00:37 UTC" because the CLI labelled `datetime.now()` as UTC, and that clock was on KST. Its trend-analysis paths (`analyze-trends`, `generate-trends`, and `run` with `-t` or `--analyze-trends`) have not worked since e3f5402 (2026-01-23T16:11Z) changed `TrendAnalyzer`'s constructor without updating `backlog.py`, which still passed `claude=`; built that way, the analyzer raises `TypeError` today. On the production server, checked 2026-09-11: `~/.bash_history` (324 lines, no timestamps) has no line that runs `ao`, and none containing `agentic_orchestrator`, `uv run` or `python -m`; `.agent/`, where `ao backlog run` and `process` create and remove their lock file, holds only `state.yaml.template` and has a ctime of 2026-08-03T23:08:59Z; and no other `.agent/` directory exists under `~` (searched to depth 4). None of that would show a command run as `ssh host 'cmd'`, one run by another account, or a subcommand that takes no lock: only `run` and `process` take it, so `generate`, `reject` and `setup`, which write to GitHub, leave nothing there.

The tracker was settled by hand. On 2026-09-11, between 00:53:57Z and 00:54:35Z, the owner closed #3, #12, #13, #14, #22, #36, #43, #48, #60 and #698 as `not_planned`, each with a comment pointing to https://ao.moss.land. The 12 issues still open — #1, #5, #59, #62, #529, #570, #730, #731, #750, #762, #1011 and #2820 — are every issue labelled `curated:keep`, a label the owner applied on 2026-06-26. `docs/labels.md` is now a short page on what the labels on existing issues meant.

Nothing that reads `GITHUB_TOKEN` writes to GitHub any more. It has two readers, both GETs of public data for which the token only lifts the rate limit: the deploy's CI status query and the GitHub Events signal adapter. `GITHUB_OWNER` and `GITHUB_REPO` were read only by the deleted code and leave `.env.example` and both READMEs, and `.env.example` also loses its Backlog Workflow Settings block (`IDEA_GENERATION_COUNT`, `MAX_PROMOTIONS_PER_RUN`), which nothing read. Both READMEs and `docs/deployment.md`, which called the token optional for the deploy's CI query, and `.env.example`, which called it required for the backlog workflow, now say an auto-deploy server needs it. Owner action: put a token without write access in the server's `.env`; re-register the `moss-ao-*` apps with the delete-and-start loop in CLAUDE.md (PM2 keeps the value it was started with, and `scripts/deploy.sh` reads `.env` only when `GITHUB_TOKEN` is empty); revoke the old token; then check that the next `moss-ao-signals` run's `api.github.com` lines in `logs/signals-error*.log` read `200`, not `401`. Every `moss-ao-*` app takes the token from the same `pm2 start`, so `401` means they still hold the revoked one and the next deploy's CI query will be blocked too: re-register again. Checking before revoking proves nothing: both tokens pass, and the poller queries CI only after `origin/main` moves.

The docs follow. `docs/pipeline.md` loses its `IdeaGenerator` and `TrendBasedIdeaGenerator` sections and two commands that do not exist, `agentic-orchestrator backlog generate` and `agentic-orchestrator backlog run-cycle` (the console script is `ao`), and its `agentic-orchestrator run --stage ideation` becomes `ao step`. `CLAUDE.md` loses the label-workflow section; the commands it lists as reaching the legacy paid path, which were `ao step`, `ao loop`, `ao backlog run` and `process`, are now `ao step`, `ao loop` and `ao resume`; and its idea-source table, which listed a `trend_based` source, becomes the measurement: all 3,467 ideas in the production database are `debate` (2026-09-11). Both READMEs' Human-in-the-Loop bullet, which described label promotion, now describes draft plans waiting for approval (`POST /plans/{id}/approve`), and their GitHub Events row, which claimed issue and PR analysis, now says trending repositories and releases. The descriptions of the `feeds` list in both READMEs, `CLAUDE.md`, `config.yaml` and `adapters/rss.py` no longer name trend analysis as a reader. The legacy-path descriptions in `providers/base.py`, `tests/test_paid_provider_gating.py` and `config.yaml` no longer name `ao backlog`. No version bump.

### Removed — the transitional issue-mirror retirement

`scheduler/mirror_retirement.py` is deleted, and with it everything that existed only for it: `tests/test_mirror_retirement.py`, which held every transitional test including the backlog-tick wiring; the call in `_process_backlog`; the `backlog.mirror_retirement` block in `config.yaml`; and the four `GitHubClient` features it was the only caller of — `list_issues`, `list_comments`, the `state_reason` parameter of `update_issue`, and the `GitHubIssue.comments` field with its parsing — with their tests in `tests/test_backlog.py`, which leaves `TestClientEndpoints` empty, so it goes too. Every description of the transition outside this file goes as well: the tree and PM2 rows in `CLAUDE.md`, the schedule rows in `CLAUDE.md` and `docs/pipeline.md`, the transition paragraphs in `CLAUDE.md`, `docs/labels.md` and `docs/pipeline.md`, the `GITHUB_TOKEN` rows in both READMEs that named it, and a comment in `db/models.py`. The entry below that added it stays as the record of what it was meant to do.

What it did, measured read-only after it ran (2026-09-10 22:50Z). The first backlog tick on the new code (20:45Z) moved 222 draft plans to `placeholder` — 149 seeds, 38 empty and 35 idea copies by content, the same three classes counted before the merge — and left 9 drafts, all authored plans, so `/plans/pending-approval` and `/status` `plans_open` read 9 and `plans_created` reads 50. The same tick closed 84 open bot issues as `not_planned` between 20:47:13Z and 20:52:18Z, every one with the retirement comment. 22 issues stay open: 12 `curated:keep`, 8 `source:trend`, and #12 and #698, which carry a comment from someone with standing. The first debate on the new code (18:25Z) promoted two ideas, wrote a plan row (approved, with the plan document) for the first and none for the second, and opened no issue.

It is safe to delete because nothing scheduled writes what either step looked for any more. Reclassification looked for `draft` plan rows with no plan document behind them, and nothing writes one now: the debate cycle is the only code that creates a plan row, and it creates one only when planning produced a document; backlog triage creates none. Retirement looked for open issues labelled `generated:by-orchestrator`; no scheduled process applies that label, or opens, comments on or closes an issue, any more — only the manual CLI still labels the issues it creates. One behaviour does change: the manual `ao backlog` CLI still opens issues when a person runs it, and while the transition was deployed the backlog tick would close any `[IDEA]` issue that CLI created through `generate_ideas` unless it carried `curated:keep` or someone with standing in the repository (OWNER, MEMBER, COLLABORATOR, CONTRIBUTOR) had commented on it. Such issues now stay open. Nothing the transition wrote is undone. The `placeholder` rows stay for good, with `reclassified_from` and `reclassified_reason` in their metadata, and so does everything that reads them — `PlanStatus.PLACEHOLDER` and `NON_PLAN_STATUSES`, `PlanRepository`'s default filter, the 409 on `approve` and `generate-project`, the plan modal's placeholder badge. Their description stays in `CLAUDE.md`.

`tests/test_issue_mirror_retired.py` tightens from "only the transitional module may use the GitHub issue client" to "no scheduler file does": the set of scheduler files that name `github_client` or `GitHubClient` must now be empty, and the test is renamed `test_nothing_in_the_scheduler_uses_the_issue_client`. It keeps both guards against passing by accident — at least five files read, and a matcher that catches an issue-client import. With nothing on the backlog tick able to reach GitHub, `TestTheBacklogTickCallsTriage` no longer removes `GITHUB_TOKEN` from its environment. Checked against the tree before the deletion: the tightened scan failed naming `mirror_retirement.py`, and a throwaway pytest plugin recording every `GitHubClient` construction counted one during `TestTheBacklogTickCallsTriage`. After the deletion the scan passes and the count is zero.

### Removed — the per-item GitHub issue mirror

The orchestrator opened an issue on this repository for every idea and every promoted plan, then kept machinery running to hold the tracker in step with the database: closing issues on promotion, on archive and after fourteen idle days, pausing the mirror when too many ideas were open, and offering to rewrite titles that carried markdown. None of it was a record. SQLite is, and https://ao.moss.land renders it. Owner decision, 2026-09-10: retire the mirror. The scheduled pipeline no longer creates, labels, comments on or closes any issue; the only exception, and a temporary one, is the transition below.

Gone with it: every GitHub call on the debate path (the `[Idea]` and `[Plan]` issues, their labels, the inline close on promotion); `scheduler/issue_lifecycle.py` whole — pipeline-linked closes, archive closes and the aging sweep; `backlog.max_open_ideas`, a cap whose only effect was pausing the mirror; `clean-titles --issues` and `textutil.clean_issue_title`; the `plan_authored` field on `GET /plans/pending-approval`, since every row that queue can return is now an authored plan; and on the site, every per-item GitHub link — the backlog card that left the site when clicked, the idea and plan rows, the Links cards in the detail modals, the Plan Issue button in the project header — plus "View All Issues on GitHub" and "GitHub Issues" in the storage list.

`tests/test_issue_mirror_retired.py` scans `scheduler/*.py`: only the transitional module may name `github_client` or `GitHubClient`, and `create_issue` appears nowhere. The scan also asserts that it read at least five files and that its matcher catches a GitHub import, so it cannot pass by reading nothing or matching nothing.

### Changed — a plan row means a plan document exists

A debate's planning phase writes one document. It goes to the first idea promoted in that cycle, and only that idea gets a plan row; later promotions stay `promoted` with no row. If planning wrote nothing — `None`, blank, or the `"No plan generated"` string it reports instead of an empty value, now `NO_PLAN_GENERATED` — the debate writes no plan row at all. Backlog triage writes none either: it has no planning phase, and the seed it used to write (a notice above a rendering of the idea) sat in the approval queue as if it were a draft to approve. Until now every promotion got a row: later debate promotions an empty one, triage promotions a seed. The comment that said those later promotions "reach planning through backlog triage" was wrong — triage only takes undecided ideas — and is gone.

Rows already written that way become `placeholder`: not open, not decided, not a plan (`NON_PLAN_STATUSES`). They are kept, because retention still has to see the debate sessions they point at, and `PlanRepository` leaves them out of its lists and counts, so they drop out of `GET /plans`, the approval queue, `/ideas/{id}` and its lineage, `/pipeline/live` and `/activity`. `GET /plans/{id}` and `?status=placeholder` still return them, the plan modal gives them their own badge and says there is no plan document, and `approve` and `generate-project` refuse them with 409, `force_regenerate` included. On `/status`, `plans_open` and `plans_created` keep their names and their meanings and lose the rows that were never plans: at the snapshot below, 229 → 9 open and 269 → 49 created.

Three more fixes came out of the same block. A plan write that failed left the session refusing every later statement, because its `except` did not roll back: replayed on SQLite on 2026-09-10 with the first plan flush forced to fail, the next idea was scored, reviewed and translated and then lost its row. The test that claimed to pin one plan per debate promoted nothing — its fixture had no reviewer, so the second-pass gate held every idea (replayed: 0 promoted, 0 plans); it now stubs a CONFIRM and asserts two or more promotions before counting plan rows with a raw query. And a Korean plan whose English translation comes back empty now keeps the document in `final_plan`.

### Added — a temporary transition for what the old rules left behind

`scheduler/mirror_retirement.py` runs from every backlog tick, outside the triage switch, so the deploy that ships it is what runs it and nobody has to act on the server. It does two idempotent things, each in its own session and its own `try`, so GitHub being down or unconfigured cannot stop the database step. **Plans:** a `draft` with no project whose `final_plan` is empty, starts with triage's old seed notice, or is byte-identical to its idea's description becomes `placeholder`, with `reclassified_from` and `reclassified_reason` added to its metadata; nothing is deleted, so it can be reversed. **Issues:** each open `generated:by-orchestrator` issue is closed once as `not_planned`, oldest first, with one comment linking its idea's page on ao.moss.land (the site root when no row maps to the issue). Issues labelled `curated:keep` or `source:trend` stay open, and so does any issue someone with standing in the repository (OWNER, MEMBER, COLLABORATOR, CONTRIBUTOR) has commented on — the bot's own signed lifecycle comments do not count — and so does any issue whose comments cannot be read. Labels are never sent, a marker in the comment keeps a reopened issue from being closed again, and the pass pauses a second after every write request, the close and the comment alike and whether or not it succeeded, and stops after three issues in a row whose close or comment failed. `backlog.mirror_retirement` holds the switch and the per-cycle limit (100). The follow-up PR removes the transition once it is verified in production; the module's docstring lists everything that goes with it.

Measured before merge, read-only. Plans, from `GET /plans` by status and `GET /ideas/{id}`, 2026-09-10 12:50–12:51Z: 269 rows, 229 draft and 40 approved; the drafts split into 147 seeds, 38 empty, 35 idea copies and 9 authored plans, and no approved row fell in any of the three classes. Issues, from GitHub's GraphQL API at 12:52Z: 114 open, all labelled `generated:by-orchestrator`; 92 qualify for closing and 22 stay open (12 `curated:keep`, 8 `source:trend`, 2 held only by a member's comment). These are not the numbers the transition will act on. The rule is applied to the rows as they stand when the tick runs, not to a list of ids, and the rows were moving: an earlier snapshot that hour counted 216 rows in the three classes against this one's 220, and the old lifecycle closed 13 issues at the 12:45Z backlog tick.

### Deliberately not changed

The `github_issue_id` and `github_issue_url` columns stay, and existing rows keep their values; nothing writes them and the site no longer links them. The manual `ao backlog` CLI is outside the schedule and untouched: run by hand, it still creates and labels issues, and `ao backlog setup` still creates the label registry. While the transition is deployed, though, the backlog tick closes the `[IDEA]` issues that CLI creates through `generate_ideas` (`ao backlog generate`, `run`, `process`) if nobody has commented on them; a `promote:to-plan` label does not spare them. Its trend ideas carry `source:trend` and stay open, and so does any issue the CLI has commented on itself (the `[PLAN]` issues it creates, and the ideas it plans or resets), because those comments are unsigned and posted by an account with standing. Add `curated:keep` to keep an issue open. `GITHUB_TOKEN` stays in use, read by that CLI, by the transition, by the deploy's CI status query and by the GitHub Events signal adapter (optional, for its rate limit). The issue templates under `.github/ISSUE_TEMPLATE/` are unchanged. No version bump, as with every change since 0.6.19.

### Fixed — the trend writer held the SQLite write lock across every translation, and lost the batch when one row failed

This is the defect #4989 removed from `signals/aggregator.py::_save_to_db`, still alive in the trend writer, in a job that runs twelve times a day. One cause, two failures, and the second one is silent data loss.

`TrendRepository.create()` flushes, which opens the one SQLite write transaction. The loop then awaited two translation round-trips — the next trend's name and description — before anything committed. So the write lock was held from the first row until after the last — across every remaining translation of the batch, against a `busy_timeout` of 30 seconds. How long that is was never timed: the note above the loop estimates "a couple of seconds" per pair, `_save_to_db` records ~15s per field for the same helper, and nine pairs of either is past the timeout. That is what the 30-minute signal collector was colliding with: four collection runs died in 2026-09, each at exactly HH:36:01, thirty seconds after its save began. The per-row commits in #4989 bounded the damage; this removes the contention.

And the `except ... continue` was not recovery. SQLAlchemy locks a session after a failed flush, so the first failed write turned every later row into `PendingRollbackError` and the closing `session.commit()` failed with them — the entire batch discarded. It was not silent: the failing commit took the run down and the outer handler logged `Trend analysis failed` with a traceback. But that says the cycle failed, not that a finished analysis was thrown away, and `saved_count` had been counting rows nobody stored. Reproduced by reverting the fix under the new test: one bad row out of three leaves **zero** rows in the table, and the same run shows another connection taking `database is locked`.

Both are fixed by committing at the write and rolling back before continuing. That also means a run in which every write fails now *reaches* its own summary line instead of dying at the commit — so it logs WARNING rather than reporting "Saved 0 trends to database" at INFO, quieter than the traceback it replaces.

The same missing `rollback()` is in the debate cycle's idea loop (`scheduler/tasks.py`), where it can poison the rest of a batch the same way — but adding it there is only safe once every row that loop means to keep is committed at its own write, and the plan was not. The idea is committed as `promoted`; the plan was merely flushed, so the *next* idea failing anywhere before its own row exists (the scorer, the second-pass reviewer and all three translations run first) would roll the plan back and leave a promoted idea without one. Measured on SQLite: one idea, zero plans. Both go in together, and committing the plan also closes the second long lock hold — the one spanning the GitHub call and `_auto_generate_project`.

The tests check behaviour, not source shape: a second connection tries a real write during each translation await and must not be blocked, and a deliberately failing middle row must leave the other two committed. "There is a commit inside the loop" is a property a refactor slides past; "another connection can write while this loop is awaiting" is not.

#### Corrected — a claim this repository had compiled into itself

`_save_to_db`'s docstring said the four incidents happened "while the 6-hourly debate held the write lock". The timing is right; the attribution was an inference from the clock, and nothing in this repository records which process actually held it. The docstring now says that, and names the two writers of the right shape instead of picking one: the trend save loop above (fixed here), and the debate cycle's own *idea* loop, which flushes a plan row and does not commit until the next iteration — across a GitHub call, `_auto_generate_project`, and the next idea's LLM awaits. That one is **still open**, and `CLAUDE.md` keeps saying so.

The debate's per-*message* writer does commit per row. That is the part that was actually traced, and it is not the loop that holds anything.
### Fixed — the nine-hour clock on ao.moss.land, at the two places it was actually wrong

The dashboard rendered a run 24 minutes old as "about 9 hours ago" for a KST viewer, and the parenthesised clock beside it was off by the same amount. Two independent defects produced it, and the previous fix reached neither.

**Every timestamp that leaves a row was still unmarked.** #5002 applied `utc_iso()` to the six instants a monitor reads — `/health`, `/ready`, `/status`, `/adapters` — and said so in its own message ("범위는 상태 표면으로 한정했다"). The other eleven live in `db/models.py`'s `to_dict()`, which is what serialises every signal, trend, idea, debate, message, plan and project the site renders. Those are the timestamps a *reader* sees; the status surface is the one a *monitor* sees. A marker-less ISO string is read as local time by a browser, so in KST each rendered as nine hours away from the moment it named, and never failed loudly because the value stayed plausible.

The rule now lives where the rows are serialised rather than at the call sites that answer a monitor. `GET /signals/{id}` had hand-copied the same thirteen keys in the same order as `Signal.to_dict()` — which is precisely how it drifted — and now delegates to it, so the next serialisation rule can only be got wrong once.

One field is deliberately left plain and is pinned by a test: `APIUsage.date` is a `Date`, not a `DateTime`. A calendar day has no instant to mark, and `utc_iso()` would not merely produce a bad string for one — it reads `.tzinfo`, which a `date` does not have, so it raises. A grep-driven sweep over `.isoformat()` would have 500'd `/usage`.

**And the banner was reading the wrong row.** `SignalRepository.get_recent()` ordered by `desc(Signal.score)`: the highest-scoring signal of the window, from a method named "recent", and every caller believed the name. The dashboard took row 0 as "when the pipeline last ran" and `PipelineDetail` renders the first five under the heading "Recent Signals" — both showed a row that could be a day old, marker or no marker. It now orders newest-first on `collected_at`, the same column the window already filters, which is what `IdeaRepository.get_recent()` beside it has always done. Ranking is what `min_score` is for.

The banner no longer derives its own answer at all: it reads `stats.last_signal_at`, which is `MAX(collected_at)` over the whole table rather than the head of a list, and drops one HTTP request from the dashboard's fan-out. The frontend adopts the `parseUTCDate` helper it already had — a second layer, idempotent on an already-marked string — rather than a sixth component reimplementing the rule.

`next_run` is deleted. It was fed `undefined` on every render and could only ever print "pending"; a permanent placeholder is not a status.

Pinned in two places, because the failure only reproduces in a non-UTC zone. `tests/test_status_public_surface.py` seeds one row of every model and asserts through the real endpoints that the instant coming back is the instant that went in — stapling a "Z" onto a local time satisfies a marker check and fails this one. `website/src/lib/date.test.ts` sets `process.env.TZ = 'Asia/Seoul'` in the file itself, verified to take effect even when the runner's own TZ is UTC, which `ubuntu-latest` is.

#### Deliberately not changed

`/activity`'s `time` and `/signals/timeline`'s `label` are UTC wall clocks with no slot for a marker; fixing them is a response-shape change with a frontend counterpart, not a serialisation rule. `plans/{id}/approve`'s `approved_at` is stored in a JSON column that no response emits. The `.isoformat()` calls in `trends/models.py` and `state.py` are round-tripped by `fromisoformat` in the same module — a marker there makes them aware and the next comparison against a naive `utcnow()` raises.
### Added — `/status` figures that mean what a reader takes them to mean

Three numbers on the public status endpoint answered a different question than the one asked of them, and none of the three failed loudly.

**`signals_today` is a midnight-anchored count, not a throughput figure.** It counts from 00:00 UTC, which is 09:00 in Seoul, so for the first hours of a Korean working day it reports near zero while ingestion runs perfectly. A dashboard rendering it as "24h" showed 225 against 1,402 actually collected in the preceding day — measured 2026-09-09 — and the shape of the error is "the pipeline looks dead every morning". `signals_24h` and `debates_24h` are the rolling windows, and the field names say which window they are. `signals_24h` counts on `created_at` — when AO wrote the row — which is the column `/adapters` already publishes under this exact name: one field name, one meaning, across the API. `signals_today` and `last_signal_at` stay on `collected_at`, the upstream event time, because they are already published and this change adds fields rather than redefining them. The two columns differ only for SignalMap, which sets `collected_at` to the upstream event time on purpose. The midnight pair stays: it is published, it is named honestly, and removing a key from an endpoint the links.moss.land registry points at is not a change this repository can verify the blast radius of. Fields are added here, never renamed.

**`ideas_generated` and `plans_created` are lifetime counts over tables nothing deletes from.** They only grow, so they cannot answer a liveness question — the Q2 report's own objection to cumulative counters — and under the word "Active" they were wrong by two orders of magnitude: 3,282 ideas ever created against 24 still open. `ideas_open` and `plans_open` are the counts a consumer can label truthfully.

The partition lives in `db/models.py` beside the status vocabulary it splits, because the question is now asked three times: the GitHub mirror cap, backlog triage, and this endpoint. It covers what the pipeline *writes*, not what the enum declares — `"duplicate"` is written by the debate cycle's clustering gate and is deliberately not an `IdeaStatus` member, so a partition derived from the enum alone would have counted it as open. Backlog triage keeps its own tuple rather than aliasing this one: "what may triage consume" and "what is undecided" are two questions that agree today, and coupling them would let a change to triage's appetite silently move a published figure. A test pins the agreement instead.

All three signal figures are now one pass over the table rather than three. `/adapters` computes its 24-hour window the same way, but behind a 60-second cache; `/status` is uncached and polled every 30 seconds per open tab, so the shape is borrowed and the cost is not.

### Fixed — `/pipeline/live` could never find a running debate

The "processing now" list filtered on `DebateSession.status == "in-progress"`. The scheduler writes `"active"`, and `DebateSessionStatus.ACTIVE` is `"active"`; nothing has ever written `"in-progress"`. The filter matched zero rows on every call, so a debate never appeared in the live view — including during the 45–50 minutes every six hours that `multi_stage.py` puts a production run at. The frontend had fixed *one* of its two copies of the same wrong literal, with a comment saying so (`transparency/debates/page.tsx:47`); the same page's status dropdown still offers `in-progress` and still returns nothing, and the backend filter kept it too. This fixes the backend one. It now compares against the enum rather than a hand-typed string, and bounds the query to the 90 minutes the debate task's own orphan-recovery sweep uses — without that, a SIGKILLed debate would sit in "processing now" for up to six hours with nothing on the rendered item to give it away.

### Fixed — the dashboard's "active" and its invented status breakdowns

`fetchPipeline` derived stage liveness from `ideas_generated`/`plans_created`, monotonic lifetime counts that have been above zero for months, so the Plans stage rendered "active" permanently — and the ternary meant to say otherwise returned `'idle'` from both of its branches. Stages now read the open counts, and a stage holding undecided work while nothing runs it reports `pending` rather than borrowing the word for "running right now". The fallback pipeline's third tile, `In Dev`, is gone with it: a hard-coded `count: 0` beside a hard-coded `status: 'idle'`, the same not-a-measurement as the zero boxes below. `PipelineDetail`'s `dev` branch is now unreachable.

`StatsDetail` rendered a four-box "Ideas breakdown by status" in which the lifetime total was labelled "Pending" and the other three boxes were literal zeros; Plans had the same shape. `/status` knows two things about ideas — how many have ever existed and how many are still open — so those are the two boxes. A breakdown the endpoint cannot supply is not a breakdown. The system page's `TODAY_STATS` panel, in which only two of five tiles were about today, becomes `PIPELINE` and uses the rolling windows.
### Changed — the twitter adapter is switched off, and the second Nitter path is deleted

Every Nitter mirror the adapter can reach is gone. Re-probed 2026-09-10: `nitter.net` answers HTTP 410 Gone, `nitter.privacydev.net` resolves to `disabled.privacydev.net` and refuses the connection, `nitter.poast.org` does not resolve at all.

The status codes are the weaker evidence — they move, and this repository already records `nitter.net` answering 200 to roughly 1,008 requests a day between 2026-08-11 and 08-26. What justifies the switch is the yield, which is the same under both regimes: this source has stored **zero rows in the entire 30 days the signals table retains**, while emitting about 1,440 `Error fetching` lines a day. A feed that answers 200 with nothing in it and a feed that answers 410 are indistinguishable downstream; the row count is not. Cite the rows, not the status code.

It is one line, at the root: `AdapterConfig.enabled`, which `BaseAdapter.is_enabled()` is the single reader of. The aggregator skips a disabled adapter before any network call, and `GET /adapters` publishes the same field — which matters, because the endpoint builds its own instances from its own hardcoded list, so a disable that lived in `_default_adapters()` alone would have left it reporting `enabled: true` about an adapter that never runs. No config schema, no new fail-open decision, no per-adapter registry. Re-enabling is deleting `enabled=False`.

The adapter stays *registered*: the fleet is still twelve, and one of them now says no. Deleting it would make the system silent about a source it used to have, and `/adapters` is where an operator goes to find out what happened to it. Note for whoever re-enables it: a `TWITTER_BEARER_TOKEN` alone is not enough — `fetch()` runs the Nitter path unconditionally and the API search is additive, never a replacement.

**`SocialMediaAdapter` carried a second copy of the same three dead mirrors**, five accounts deep rather than fifteen, on every cycle — so switching off the twitter adapter alone would have left roughly a quarter of the `Error fetching` lines behind (about 480 a day against twitter's 1,440). That adapter could not be disabled with it (Reddit is the rest of it), so the Nitter path is deleted outright along with the docstring's claim of a Farcaster path this module never implemented. A source-invariant test keeps it from growing back.

**`signalmap.enabled: false` was half-wired.** The guard lived inside `fetch()`, so a switched-off feed was still dispatched every cycle to return an empty result, and `is_enabled()` — which is what `/adapters` publishes — still said `true`. Two lines, currently latent since the shipped config has it on.

#### Deliberately not changed

`discord`, `lens` and `farcaster` have also stored nothing in 30 days, and they stay on: zero yield is not the same finding as a dead upstream, and nothing here has been shown dead. The reasoning is not uniform, though, and "unconfigured, so it no-ops" is only half true. `discord` really does return early without a bot token. `farcaster` still calls its Warpcast fallback without a key. `lens` has no credential at all — nothing to be unconfigured — and issues nine GraphQL POSTs every cycle regardless, so it is the one worth a measurement rather than an assumption. The `BAIR` RSS feed times out on most cycles; a timeout is weaker evidence than a 410 or an NXDOMAIN, and the four feeds already disabled in `config.yaml` were each disabled on a definitive server answer.
### Removed — numbers on the public dashboard that nothing measured

Each of these renders as a measurement and is not one. Together they are the reason a reader cannot tell which figures on ao.moss.land to trust.

**Two dollar amounts written as string literals.** `daily_budget: $50.00` against `config.yaml`'s `daily_limit_usd: 3.0`, and `used_today: $12.45` against the $0.65 `/usage` reported for the day so far when this was checked on 2026-09-09 — on a public page, with nothing computing either. (The limit is checkable from this repository; the spend is a single reading, and the day was not over.) Deleted rather than wired: the real spend is already on `/system`, which reads `/usage`, and no endpoint publishes the configured limit. `CostDashboard`'s budget bar goes for the same reason — its ceiling was `const monthlyBudget = 100`, a copy of `config.yaml` nothing kept in step, and the bar divided *today's* spend by that *monthly* ceiling while the caption under it reported the month's total.

**A consensus percentage from `Math.random()`.** `DebateEvolution` computed `50 + round * 15 + Math.random() * 10` per round, re-rolled on every render, and printed it as "Consensus: NN%". "Ideas filtered" beside it was `round > 1 ? Math.floor(proposed * 0.3) : 0` — a fixed discount on a real number from round 2 on, not a count of anything, which made "Net Ideas" a discount rather than a measurement. Both removed; the proposed count is real and stays.

**A chart that generated its own history.** `SignalTimeline` built a plausible 24-hour or 7-day histogram out of `Math.random()` and an assumption about work hours whenever `data` was absent. It never was: the only caller mounts the component behind a `timelineData ?` guard and renders its own loading state otherwise, so the generators were unreachable from the day they were written — dead code that, had anything reached it, would have drawn a normal-looking histogram out of nothing. `data` is required now, so it cannot come back by accident.

**The same four personality numbers for all 34 agents.** The agents page passed `{creativity: 7, analytical: 7, risk_tolerance: 5, collaboration: 7}` as literals — from both branches of a ternary, so the API's answer was discarded either way — and `AgentDetail` rendered them twice, as gauges and again as an ASCII "trait radar". The backend models personality as four *categorical* axes (thinking, decision, communication, action), which is what the modal now shows; the static fallback roster reports none, and absent renders as nothing rather than as a default.

**A hand-copied feed table, two pages of it.** `src/data/mock.ts` held five RSS categories totalling 16 feeds, against the 31 `config.yaml` enables. The front page's `signals.conf` panel now groups the adapters it already fetches; the trends page's five tiles have no measured counterpart and are gone. The file is deleted, along with `DebateVisualization.tsx`, its only other consumer, which nothing imported.

**An always-green RUNNING badge**, on every page, with no props and no fetch — so it read RUNNING while the API was unreachable, directly above the banner that reads `/status` and would be saying SYSTEM DEGRADED at the same moment. `SystemStatus` and `Pipeline` each had this defect and were each fixed by reading `/status`; there is nothing here for site-wide chrome to read that the banner is not already showing.

**And an "API Models" list naming three vendors** from the same mock file, one of which (Gemini) the router cannot instantiate, with nothing checking whether any of them was reachable or billing. The backend treats this ground carefully on the same public surface — `_public_router_view()` strips the per-tier `provider`/`model` binding from `/status`, while its own docstring notes the provider mix is disclosed on purpose. The front page's list was neither: not the deliberate disclosure, not the redacted binding, just a constant nobody maintained.

Two of the stale strings on `/system` are corrected rather than deleted: "GPT-4 (OpenAI)" names a model the router has not used in a year and "45+ RSS Feeds" contradicts the 31 configured. Counts and model pins are removed rather than updated — nothing keeps a number here in step, and the measured ones are on `/adapters`.

`website/src/lib/invented-numbers.test.ts` pins both patterns: no executable `Math.random()` anywhere under `src/`, and no hard-coded dollar figure in any `.tsx`.

### Fixed — the transparency page was missing the one paused stage

Its pipeline row read Signals → Trends → Ideas → Debates → Plans. Projects, which the site's own front page shows, was absent from the row entirely — the stage that is deliberately paused (`project.auto_generate.enabled: false`) was the one the page did not mention. It is in the row now, rendered like the others; the row and its arrow count are derived from one list instead of from hard-coded indices. The row still does not *say* the stage is paused, and the page's section grid still has no Projects card — both are separate changes.
### Fixed — nine places the documentation described a system this one is not

Found by reading each claim against the code rather than by anything failing. Ordered by what an operator would do wrong if they believed it.

- **`CLAUDE.md` told you to run `git clean -fdx -e data -e .env` on deploy.** Every other authority in the repository forbids `git clean` outright — the deploy section eleven pages later, `docs/deployment.md`, `scripts/deploy.sh`'s own header comment, and a test that fails if the string appears in the script — because it deletes the untracked SQLite database and `.env` (the 2026-07 incident). The one line that said otherwise was the one nearest the restore procedure.
- **The wedged-scheduler limits were stated as 30/60/90/120 in four places** — `deploy.sh`'s own `DEPLOY_SCHEDULER_STALE_MIN` comment, 300-odd lines and one function away from the `LIMITS` dict it restates, plus `CLAUDE.md` and both changelogs — while the code has been 20/45/90/120 since `226dd33` tuned signals and trends down. A test now pins the comment against the values.
- **`project.auto_generate` was documented as failing *open*** on an unreadable `config.yaml`, in `CLAUDE.md`, `docs/direction.md` and both changelogs. It fails closed: the default is `enabled: False`, only a real boolean `True` activates it, and the exception path returns the closed default. The direction document's claim was true when it was written and is dated as such rather than quietly rewritten.
- **The Ollama timeout section demonstrated a 300-second error and advised raising the timeout to 600.** The configured default is 1800, so following the advice would *lower* it by two thirds — and the other two values it recommends changing are already exactly what is configured. It now says the number in the message is whatever timeout applied to that call (per-call overrides exist; scoring passes `IdeaScorer.SCORING_TIMEOUT = 120`), and to diagnose "congestion vs wedged" before raising anything.
- **Plan → Project was still "구현 예정 (planned)"** in `docs/pipeline.md` and `docs/projects.md`, against seven modules under `project/`, two API endpoints and a config block. What is paused is the scheduler's inline call; the API and dashboard button work. `projects/` looks empty in the repository because generated projects are not committed.
- **Every TEST_MODE schedule was wrong** in `CLAUDE.md` and `docs/pipeline.md` (10min/30min/1h/30min against the actual 30min/1h/1h/1h). Signals is the one *pipeline* job whose period is identical in both modes — `health` and `deploy` match too, but those never differed — and the docs had it as the one that differed most.
- **`promote:to-plan` and `promote:to-dev` were both listed as future labels.** Both have implemented consumers inside the same `run_cycle` — `find_ideas_to_promote`, and `find_plans_to_promote` → `DevScaffolder.scaffold_from_plan`, which builds the project tree, commits it and comments on the issue. What is missing for both is a scheduler entry: `run_cycle` is reachable only from the manual `ao backlog run` / `ao backlog process`. `docs/labels.md` said this about the first label already, and was itself stale about the PM2 job that does not call it.
- **The backlog job was described as "status aggregation/reporting"** in `CLAUDE.md`'s schedule table and `docs/labels.md`. It runs backlog triage — with a second-pass reviewer inside it — plus issue lifecycle and retention.
- **`ensure_schema()` was documented as excluding one command.** It excludes two: `backup-db` and `restore-db`, neither of which may touch the schema of the database it is about to snapshot or replace.

Added, because it is a repo-wide fact with no home: `Base.metadata.create_all(checkfirst=True)` **skips an existing table entirely**, including any column or `Index()` newly declared on it. Editing `db/models.py` therefore does nothing to the production database — a distinction that would otherwise be discovered by shipping an index that only exists on fresh installs.

### Removed — the cache, and the health check that tested it against itself

`components.cache` on `/status` was hardcoded `"healthy"` from the day the API shipped (2026-01-22) until 2026-08-06 downgraded it to `"unknown"` — first a handler asserting health about something it never probed, then one honestly refusing to answer. Either way it described a subsystem with no consumers: `redis` is not a dependency and never has been, so the cache was an in-memory dict, per process, that nothing but the health probe ever touched.

The probe wrote a key, read the same key back, and logged `Cache: healthy (in-memory)` — while the cache's own `health_check()` returns `"fallback"`, a verdict the probe discarded while keeping the `type` beside it. It then stored the whole health report into that same per-process dict and exited, the job being `autorestart: false` + `cron_restart`. Nothing could ever read it: the API is a different process. That is the same structural trap that kept `last_fetch` permanently null on `/adapters`.

424 lines, one importer, no consumers. All three go.

`/system`'s component grid gets a third colour with it. It was `healthy ? green : red`, which painted every other value as an outage — including `unknown`, which the backend uses for "we did not measure this", and `disabled`, which means someone switched it off on purpose. Reporting a deliberate configuration as a failure is the same class of error as the reverse.

### Fixed — the status endpoint published instants that did not say they were UTC

`GET /status` is what the links.moss.land registry points at for this service, and the Q2 report asked it for exactly one thing: figures an outside reader can use to decide whether the pipeline is running. Measured live on 2026-09-09 it answered `"timestamp": "2026-09-09T07:26:51.117534"` — no marker — directly beside `"last_signal_at": "2026-09-09T07:05:06.668596Z"`, which had one. `components.signal_feed.last_success_at` was unmarked too, at `"2026-09-09T03:35:01.578349"`.

A marker-less ISO string is read as *local time* by a browser, so in KST each of those renders nine hours later than the moment it names: a freshness field stating the opposite of the truth, and it never fails loudly because the value stays entirely plausible.

The rule already existed as `_utc_iso()` in `api/main.py` and was applied only to timestamps read back out of the database. It moves to `timeutil.utc_iso()`, beside the `utcnow()` whose naive return value is the reason it is needed at all — naive is what the `DateTime` columns and every age comparison require, marked is what anything leaving the process as a string requires. The four instants an outside monitor reads (`/health`, `/ready`, `/status`, and `/adapters`' `probed_at`) and the two SignalMap state stamps now go through it. It stays a function of a datetime rather than a "now" helper, so that `utcnow()` remains the single patch point the tests already freeze.

`feed_report()` re-serialises `last_success_at` on the way out instead of trusting the string on disk. State files outlive the deploy, and the one that never gets rewritten belongs to a feed whose every poll is failing — precisely when someone reads that field. A stored value that will not parse now reports `null` rather than itself, which is the same 0-vs-null discipline `/adapters` already follows.

### Deliberately not changed

The other 11 `utcnow().isoformat()` call sites. None of them is on a status surface, and two would break if a marker were added blindly: `trends/models.py` uses the string as a *default for parsing*, where a `Z` would silently produce an aware datetime beside a naive `analysis_date` and raise on the next comparison, and `trends/storage.py` already appends its own. The rest stamp project-job records (`GET /jobs/{id}`, also persisted to `data/project_jobs.json`), a plan's `approved_at` audit field in a JSON column, a generated project's `.moss-project.json`, and a scheduler health dict that is written to the cache and never read. Nothing parses any of those strings today, so they can be moved later; none of them answers the question the report asked.

### Fixed — three places the system reported something untrue about its own operation

All three were found by auditing production on 2026-09-09 rather than by a failure anyone noticed. None of them raised an error, and `/status` said `operational` through all of them.

**One locked write lost the whole collection run.** `_save_to_db` flushed every signal of a batch into a single transaction and caught per-signal exceptions inside the loop. Catching is not recovering: SQLAlchemy locks a session after a failed flush, so the first failure turned the remaining several hundred signals into `PendingRollbackError` and the closing commit then discarded the run. Production hit it four times in 2026-09 (09-02 06:36, 09-05 18:36, 09-06 12:36, 09-09 00:36 UTC) after **none anywhere in the retained signals logs**, which cover 2026-08-05 and 2026-08-10 onward (08-06 to 08-09 has rotated away) — 23 days of continuous coverage before the first one — each at HH:36:01, exactly `busy_timeout` after the save began, every one while the 6-hourly debate held the write lock. Each incident wrote ~560 error lines all naming the same signal and stored nothing; 2026-09-06 12:35 has no row in the table at all.

Each signal now gets its own transaction, which is the pattern already used for debate messages, and the `except` rolls back before continuing. The blast radius of a failed write is now the row that failed. A locked database additionally stops the run instead of re-paying `busy_timeout` for every remaining row — with per-row commits that would have turned a 30-second run into a ten-minute one, and the answer is the same for all of them. Whatever committed before the stop stays committed.

**The availability report blamed us for every short outage.** `classify()` padded the netpath window by two probe intervals on each side and then required a strict majority of that padded window to be down, so an outage shorter than the padding could not reach a majority on any layer no matter what the network did, and fell through to `CAUSE_APP` — "앱/서버 (네트워크 정상)", the one verdict CLAUDE.md tells the operator to read as "the bug is ours".

Measured over 2026-08-18..09-09 the verdict was a pure function of duration with no overlap: all five outages of 3m30s or longer were called LAN, all four of 2m30s or shorter were called our bug. Every one of those four contains a sample with all four network layers down; two were all-down in every in-span sample, and the other two are recovering failures the padded window could not resolve. The window is now the outage span itself. Re-run over the same period, all nine outages attribute to the office network (8 LAN, 1 router WAN) and none to us.

`CAUSE_APP` also stops being the fall-through. It now requires positive evidence — every layer answering in every sample taken during the outage — because "the network was fine" is a claim, not a default. A partial or moving failure, which is what a router coming back mid-outage looks like, gets its own verdict instead of being filed under ours.

Two guards come with that. The window is half-open, because `Outage.end` is the first sample that *recovered* and a closed interval let a post-recovery sample testify — on 2026-08-11 19:30:37 that sample was the only one there was, the inside prober having gone quiet for the whole outage. And a verdict now needs at least `CONFIRM_SAMPLES` samples inside the span: with one sample every layer is trivially a majority, so a single dropped echo would convict a layer and a single healthy row would clear the network, on identical evidence. Fewer than that is `CAUSE_UNKNOWN`, which is what the constant is for. Neither guard changes any of the nine verdicts in the current window.

### Added — `/adapters` reports what each source actually stored

`last_fetch` occupied that slot and could never be anything but null. It lives on the adapter instance, written by `fetch_with_retry` in the signals cron process and read from a throwaway instance built inside the API process — different processes, and the cron one exits every 30 minutes. All twelve adapters rendered `never`, including the three producing hundreds of rows a day (github 744, signalmap 331, rss 282 per day), so the field taught its reader to ignore it.

That mattered because health and yield come apart silently: nitter.net answered 200 to 1,008 requests a day from 2026-08-11 (as far back as the logs reach) to 08-26 while the twitter adapter stored zero rows, and a valid response to a feed that has gone empty is indistinguishable from a healthy one. It has returned 410 Gone since 08-26, which the health probe does report — the silence was only ever about yield. Four of the twelve (twitter, discord, lens, farcaster) have stored nothing in the 30 days the signals table retains.

`last_signal_at` and `signals_24h` replace it — on the adapter itself and inside `health`, since the modal renders that dict key by key and a field left nested one level down would still have shown `null` on all twelve. Both are measured from `created_at` — when AO wrote the row — and joined on `adapter.name == signals.source`. Not `collected_at`: SignalMap deliberately sets that to the upstream event time, so grouping on it reports the publisher's clock as our ingest clock. Measured 2026-09-09 the two disagree for SignalMap by 45% over 24 hours (219 vs 398), and a backfill of older events would not move the count at all. A source that has produced nothing reads `0`, not `null` — zero is the finding, and it must not look like a missing measurement. `null` is reserved for a database that could not be read, which keeps `/adapters` answering 200 while the DB-backed endpoints 500: that difference is the documented fingerprint of a lost SQLite file, so measuring yield must not erase it.

### Fixed — 21 days of zero promotions: a gate that had never once said yes

Promotion stopped on 2026-08-05 and plan creation on 2026-08-06. Debates kept running four times a day, on the paid tier, at roughly $2.3/day, and produced ~96 ideas daily the whole time. Nothing errored. `/status` said `operational` throughout.

The cause is one object. `SecondPassReviewer` is the only door to `promoted` — both promotion paths, the debate cycle and backlog triage, require an explicit CONFIRM from it — and across its entire life it returned **3,166 DEMOTE, 2 REJECT and zero CONFIRM**. Its own independent score never exceeded 6.8 in 3,168 trials. A gate that rejects everything is indistinguishable from a strict one unless someone counts, and `GET /usage` had been counting correctly, reporting `no_confirmations`, for three weeks with nobody reading it.

It was not duplication doing this, though duplication is real and is also fixed below. Tallying every demote reason: **75.6% cited a 1-2 week MVP scope that could not be verified, 45.9% a weak direct connection to Mossland, 20.5% an over-broad proposal — and only 20.0% mentioned duplication at all.** The top two were questions the reviewer had no way to answer:

- **It was asked to judge Mossland relevance while never being told what Mossland is.** Traced exhaustively: no organization description reaches the reviewer from any scheduled path. The prompt's only org framing was the role line, "you are a Mossland new-business reviewer" — a title with no referent. Descriptions do exist in the repo, in `stages/ideation.py` and `backlog.py`, but both are reachable only from the manual `ao` CLI. The honest answer to a question you were given no basis for is "unclear", and "unclear" lands as a demote. There is now an `org_profile` in `config.yaml`, and when it is blank the prompt says so and takes the criterion off the table rather than leaving the model to resolve it.
- **It was asked to confirm only ideas already verifiable as a 1-2 week MVP** — but promotion is precisely what sends an idea to the planning stage that writes the execution plan. The prompt demanded the output of the next stage as the entry price of reaching it. It now says the scope may be absent *or* unverifiable without that being a reason to demote, and states truthfully what a confirm does buy: a plan gets written, and on the debate path the first confirm of a cycle carries the debate's own `final_plan` and — if that idea's local score also clears `auto_generate.min_score` (8.0), which half of all ideas do — is written already `approved`, with no human in the loop. Below 8.0 it is a draft in the pending-approval queue.
- **The prompt told the reviewer that a wrong demote is cheap.** The code says otherwise: backlog triage turns each DEMOTE into a strike and archives the idea permanently at two (`max_strikes: 2`). A judge handed a false cost model will not calibrate, and this one drove the error it was told was expensive to exactly zero. Both costs are now stated truthfully.

**The gate keeps its teeth.** CONFIRM is still required, absence still never promotes, a tier that degraded to a local model is still refused, and the sibling comparison stays. What changed is that the bar is now answerable and the cost model is now true.

- **Nothing-confirmed is now said out loud.** `SecondPassReviewer.log_cycle_summary` warns when a cycle reaches five or more decisive verdicts and confirms none of them, and escalates to ERROR — naming `GET /usage` → `promotion_review` — only when the rolling 7-day window agrees the gate has stopped confirming. One starved cycle on its own is not evidence: measured on 2026-08-26, the day the gate came back, three cycles confirmed 0/17, 1/12 and 2/20, and at that ~6% rate a 17-review cycle draws zero confirms about a third of the time. An ERROR per starved cycle would fire constantly and be tuned out, which is exactly the failure the signal exists to prevent. An endpoint is a pull; this is the push, from the process that did the reviewing, into the log an operator already tails when output goes quiet. Both call sites now report through it, so the two paths cannot drift apart — and the debate path stops folding "never reached the reviewer" into "reviewer unavailable", which made a cycle that asked no questions read like one whose reviewer was down.

### Fixed — the debate reopened yesterday's story, four times a day

Trends are re-analysed every two hours and the topic picker had no memory, so a loud headline kept re-entering the batch at the top and winning the 6-hourly pick again and again. Measured over 2026-08-18..26: the GPT-5 Agent SDK headline seeded **eight** separate debates, Nvidia AVO took all four slots of 08-22, Faraday three of 08-23 — while ~45 *distinct* trends landed every single day. Each rerun spent a paid debate restating the previous one, and the reviewer then, correctly, called the results re-expressions of a single axis.

`_select_debate_trend` now skips a candidate too close to a topic already debated in the last eight sessions and takes the next best instead, using the same TF-IDF space `backlog.clustering` already uses — so the words to ignore ("ai", "agent", "launch") are learned from the batch rather than hard-coded, and the rare ones ("avo", "faraday", "zcash") decide. Tuned in the opposite direction to the clustering threshold next door, deliberately: a wrong merge there deletes an idea, a wrong flag here costs the second-best trend of forty-five. If every candidate is a rerun the highest scorer still wins and logs a warning — a repeated debate is a waste, no debate is a hole in the day.

The candidate pool also went from 5 to 25. At five it was a single analysis batch, so when one story held the top of every batch there was no alternative to fall back to.

### Fixed — 830 evaluation scores stored at a fifth of their value

The convergence template asked for five `X/10` criteria and a `XX/50` total, while the weighted formula two sections below produced a mean out of 10. A model that averages instead of summing writes a /10 number under the /50 label, and nothing in the line says so. Divided by 50, `7.0/50` was stored as **1.40** beside its own criteria of [9, 7, 5, 6, 8].

These scores rank the ballot that reaches planning, so a mislabelled block silently drops out of the top-5 — the evaluator's verdict inverted, for the ideas it liked most. This does *not* explain the promotion freeze: promotion runs off `IdeaScorer`, an entirely different number. It degrades what planning is given.

Fixed at both ends. The template no longer manufactures the ambiguity: it asks for `X.X/10`, and for the criteria the rubric actually weights — it had been asking for `Innovation` and `Risk`, neither of which is in the rubric, while never asking by name for `Novelty`, which carries the largest weight at 30%. `Risk` was the worse of the two: its polarity is inverted against every other criterion and the criteria-mean fallback was averaging it in as though higher were better.

And the parser no longer takes a declared denominator on trust. It reads the block's own criterion lines first — both correct readings normalise to their mean, so in a coherent block the losing reading misses by ~0.8x the total and the margin is unmistakable; a block that contradicts itself produces two near-equal distances and defers to the label rather than guessing. Replayed over every evaluation block of the last 25 days, old parser against new: **10,530 blocks, 830 changed, every one of them `/50`-labelled** — 819 fivefold corrections and 11 recoveries of blocks left unscored because a small `/50` total fell under the 1.0 floor. **None of the 7,105 `/10`-labelled totals changes.**

### Fixed — backlog triage paid for work it then threw away

`backlog.triage.per_run` is 25 and `backlog.second_pass.max_reviews_per_cycle` is 20, and nothing connected the two numbers. Promotion needs a second-pass verdict, and the local scorer proposes promotion for very nearly everything it sees, so almost every triage candidate wants one — measured, all 25 candidates of a full cycle did. The loop discovered the allowance was spent one idea at a time, *after* paying for a local scoring call each time, and discarded the result. The pattern is deterministic in a fortnight of logs: `examined=25` always produced exactly five held ideas, six times a day, on a GPU shared with two other services.

Triage now stops when the allowance is spent instead of scoring ideas it could only hold. Stopping strands nothing, because the candidate feed is oldest-first: the untouched tail keeps its place and is examined first next cycle. That was already true of the old behaviour and is measurable — of 269 ideas ever held, only three were held in a second cycle, which is also why the "ideas never converge" reading of this defect does not survive contact with the data. What was actually broken was the waste, and its invisibility.

Made visible too: the summary line now reports held and deferred counts, which were collected and never printed, and the two hold reasons are no longer conflated — "the reviewer had no verdict" (an outage, retry) and "the allowance is spent" (rationing, stop) used to share one log line whose text was an or-list of both. The sizing rule was corrected in the same pass, across the docstring, `config.yaml`, `CLAUDE.md` and `docs/pipeline.md`, which had drifted apart: the divisor is `min(per_run, max_reviews_per_cycle)`, not `per_run`; daily production is ~96 ideas of which about half are deduplicated at birth, not the ~40 it claimed; and **a review is not a decision** — a DEMOTE is only a strike, so an idea costs `max_strikes` reviews to reach `archived`. That puts the real floor at ~60 terminal decisions/day against ~50 arriving, a 1.2x margin rather than the 2.4x the review count alone suggests.

### Deliberately not changed

- **`project.auto_generate.enabled` stays `false`.** It was paused on 2026-08-06 "while the debate diversity gate is verified", and restoring promotions is not that verification. Promotions restore plans; projects stay at zero until someone watches a live debate end to end and turns the switch back on deliberately. That is the point of the switch.
- **The local scorer's threshold was not lowered and the reviewer was not disabled.** Both would have restored the number without fixing anything; the reviewer's judgement about the ideas it was shown was largely correct.
- **The local scorer still barely discriminates** — 561 of 1,128 ideas over three weeks scored exactly 8.0, nine distinct values in all. That is why the second pass exists, and it is a separate piece of work.
- **Backlog triage can still leave an idea unresolved.** When `max_reviews_per_cycle` (20) is spent before `per_run` (25) candidates are examined, the remainder take no strike and no status change, which contradicts the module's own bounded-backlog invariant. It is masked today because demotes archive everything, and it self-heals while the backlog drains, but it will surface once confirmations resume. Fixing it means choosing between raising the cap and spending a strike on an idea nobody reviewed — a policy call, not a bug fix.
- **No model or context-window changes.** The shared Ollama host serves one model instance at a time and a distinct `num_ctx` is a distinct instance; pinning either would evict the resident instance for every other service on that box.


### Fixed — defects found reviewing the fixes above

The branch was reviewed adversarially before merge; these are its own bugs, caught before they shipped. All six were reproduced directly, not inferred.

- **The evaluation template's own required closing section erased the top scores.** The template requires a `### Final Analysis` whose "Top 3 Ideas" lines open as `**Idea 3** is the strongest...` — read as a block header by the new parser, that sentence became the last block for idea 3, and it carries no score, so last-one-wins deleted the real one. Reproduced: a five-idea ballot scored `{1: 7.4, 2: 5.0, 3: 9.2, 4: 6.0, 5: 4.0}` without the closing section and `{2: 5.0, 4: 6.0, 5: 4.0}` with it — the 9.2 vanished, and an idea with no scores falls to the `total_score == 0.0` sentinel and drops out of planning. The bias is the sharp end: the ideas named in "Top 3" are the highest-scoring ones, so the erasure hit exactly what planning most needed. A block header now requires a real separator (`### Idea 3: …`, `**Idea 3**: …`), which a sentence does not have, and the closing section is cut off before blocks are split at all — which also stops a `**Idea 4** and **Idea 6** overlap; combined Total Score: 35/50` consolidation note from silently overwriting idea 4's score.
- **Common `Total Score` shapes went unparsed**, and every miss is an idea ending the debate unscored: `**Total Score:** 41/50` (colon inside the emphasis) and `Total Score = 41/50` both returned nothing. Separately, the criteria fallback knew only the output template's names (`Innovation`, `Risk`) and not the weighted rubric's own (`Novelty`, `Mossland Relevance`) — which the same prompt uses two sections earlier — so a block written in rubric names produced a partial mean that dropped the highest-weighted criterion.
- **A maintainer's "Quote reply" was read as the bot talking to itself.** GitHub's quote reply copies the quoted comment verbatim, so an owner answering the lifecycle's verdict carries its signature inside their own body; a substring test saw that and closed the issue. Because the DB row never changes, reopening it just got it closed again four hours later. The signature is now tested against what the person wrote, with quoted lines removed.
- **The trend-name cleaner cut ordinary prose.** The rule was a closing quote followed by a comma, with nothing checking what came next — so `"Proof of Play", a Verifiable Session Attestation Layer for Mossland Quests` became `"Proof of Play`, and `The rise of “AI agents”, DePIN, and RWA tokenization` became `The rise of “AI agents`. That writes straight to `trends.name` on every analysis cycle with no copy of the original kept. The comma must now be followed by the start of another serialized value (a quote or a digit), and a cut that would leave less than the project's own 30-character floor is refused.
- **The new promotion-gate report was blind to half the verdicts.** Backlog triage nests the verdict under `triage`; the debate path writes it at the top level. Reading only the triage shape made the one report that exists to make the gate visible miss every debate-time review — and in a mixed population that is worse than blind, because triage demotes alongside unseen debate confirmations read as a gate confirming nothing at all. It now reads both shapes.
- **A revision could replace a finished plan with an outline.** Section coverage was substring matching, so a one-line reply that merely *named* the six sections scored a perfect 6/6 — and the revision prompt hands the model that exact list. A section now has to open a line, and a revision also has to be substantially as long as what it replaces, since a skeleton of six real headings over "TBD" is 165 characters against a 14,000-character plan.
- **The title cleaner moved emphasis into the middle of a title.** `_WRAPPED` matched an opening marker against a *different* run's closing one, so `**Real-Time** MOC Treasury Dashboard for **DAO Voters**` came out as `Real-Time** MOC Treasury Dashboard for **DAO Voters` — worse than not cleaning, and a fixed point, so the damage was permanent across all four write paths. The wrapped body may no longer contain the marker again.
- **`--limit 0` meant no limit** in the backfill — the most cautious-looking input a person could type would have swept the whole table, and with `--issues` renamed every open bot issue. Also corrected: `clean_issue_title` was not a fixed point (`**Idea:** X` needed two passes, so the command that exists to fix `[Idea] Idea:` titles left them one short and a second run renamed the same public issue again), and `list_comments` returns oldest-first, not newest as its docstring claimed.

### Fixed — surfaces that quietly stated the wrong thing

- **79.5% of the plans table was idea text, and the human approval queue was raw JSON.** Backlog triage has no planning phase, so it cannot produce a plan; it copied `idea.description` into `final_plan`. That field holds the raw model response — a fenced JSON blob — so 35 of 44 plans were byte-identical to their idea and all 20 rows in `GET /plans/pending-approval` opened with `{"idea_title": ...`, presented to a person as something to approve. The row cannot simply be skipped: `run_issue_lifecycle` closes a promoted idea's issue only once a plan exists for it. So it now writes an honest placeholder instead — the existing `_format_idea_summary` renders the blob into readable markdown, a header states plainly that nothing has been authored yet, and `extra_metadata.plan_authored` lets the queue say which rows are seeds. Rows predating the flag report `null` rather than `true`: unknown and authored are different answers, and 35 of the 44 are in fact seeds.
- **`/activity` showed twelve-day-old rows as if they had just happened.** Every row rendered `%H:%M:%S`. The feed is not a 24-hour window — it takes the most recent rows of each table, so it stretches back as far as whatever stopped moving. During the promotion stall the newest plan was twelve days old and the feed printed "08:45:09", which reads as this morning: the dashboard built to show whether the pipeline is moving was stating the opposite of the truth, in the one place someone would look for it. Today keeps the bare clock time; anything older carries its date.
- **Serialized objects leaked into trend names.** One live name ran 1,050 characters and contained `"keywords": [...], "score": 8.7` verbatim. Two details only visible against production: the leaks use typographic quotes (`Web3”, “keywords”: […]`), so a straight-quote rule matches none of them, and not every leak is a keyed object — one was a bare list tail. The rule is therefore a closing quote followed by a comma, which is unusual in prose and reliably where the leak begins. Length is bounded on a word boundary, because a name cut mid-word reads as corruption rather than cleanup.
- **A stranger's spam comment pinned bot issues open permanently.** The exemption test was `issue.comments > 0`, which handed a veto over closing to anyone on the internet: #3309, #3311, #3312 and #3529 are archived in the database and open on GitHub forever because a passer-by left sales spam or a `/claim` bot reply — two of those comments byte-identical, 32 seconds apart, same account. It now reads `author_association`, and fails toward leaving the issue open: if the comments cannot be read, the issue is spared. A missed close costs one stale issue; a wrong close buries a real conversation under a bot's verdict. The lifecycle's own comments are excluded by signature, or every issue the bot ever touched would exempt itself.
- **Divergence round 1 had no differentiation pressure at all.** Both channels key off `previous_ideas`, which is empty on the first round, so the prompt's "be clearly different from these" block and the similarity feedback go quiet together and all eight agents anchor on the same seed. Measured across 54 debates: round 1 titles sit at 0.300 pairwise Jaccard against 0.177 and 0.178 in rounds 2 and 3 (permutation test, p < 0.00005), and 65.8% of round 1 output is discarded as duplicate after being generated on the paid tier. Round 1 agents now each get a distinct vantage point — end-user, protocol, business model, adversarial, measurement, integration, operations, the underserved — orthogonal to the SCAMPER technique already assigned by the same index: the technique says how to think, the angle says what to look at. No extra call and no added latency. Later rounds are untouched: they already have the stronger channel, and round 3 is the most diverse output a debate produces.

### Added
- **`clean-titles`, a backfill for titles already stored.** The write-side fix only cleans new rows; 240 ideas, 8 plans and 29 trend names were already dirty, plus 431 public issues. Dry run by default, idempotent, and it never blanks a field — a title that is *only* markup is left alone and counted, because a visible `## Idea:` is worse than a clean title and better than no title at all. Renaming GitHub issues is a separate `--issues` opt-in, since that is an outward-facing action against a public repository while the database rewrite is not.

### Fixed — debate content quality (2026-08-18 audit)

An audit of live production found the pipeline running flawlessly and producing measurably worse output than it was built to produce. 51 consecutive debates completed, no errors, no alerts, the paid tier billing normally — and underneath that, six defects that all share one property: **their failure output is indistinguishable from their success output**, so nothing anywhere could report them. They are listed worst-first by effect on what the system actually writes.

- **The convergence evaluation was truncated every single time, and the score parser filled the resulting blanks with other ideas' numbers.** Two defects that hid each other: the truncation left ideas unscored, and the parser scored them anyway, so the database always looked like a complete 24-idea ballot.

  `max_tokens_per_response` was a real field, used on every LLM call, that the config loader never read — the only way to change it was to edit a dataclass default. 24 ideas × 5 criteria × "50+ characters of reasoning" does not fit in 2000 tokens. Across all 416 paid evaluations, *none* reached the closing analysis the template requires and the length distribution had a coefficient of variation of 0.031 — the signature of a hard cap, not of finishing. Per-round scoring coverage was 100% / 57.6% / **1.6%**, and round 3 is measurably the least duplicative output a debate produces (title Jaccard 0.178 against round 1's 0.300), so the most differentiated ideas were the ones systematically excluded. A local-model control session reached idea 23, proving the cap and not the workload was binding. Evaluation budget now scales with the ballot, and both numbers are reachable from `config.yaml`.

  The parser searched the *whole document* per idea with three patterns. Its title pattern took the first number after the title, which the template guarantees is the Feasibility line rather than the total — 86.4% of stored scores were a single criterion (one evaluator wrote `Total Score: 5.15/10` and 7.0 was stored, its Feasibility). Its other two patterns were anchored to nothing, so every idea the evaluator never reached inherited Idea 1's number: 51.5% of stored (idea, evaluator) pairs were a score for a different idea. Both were reproduced byte-for-byte by re-running the shipped regexes against live messages. Scores now come only from the `### Idea N` block written about that idea, normalising `/50` and `/10`; the two unanchored fallbacks are deleted, because leaving an idea unscored is strictly better than attributing someone else's score to it — and inventing those scores is what made a truncated evaluation look complete. An evaluation covering fewer ideas than it was given now logs a warning, which is the only available signal: the response is a well-formed 200 and the provider exposes no finish reason.

- **Three prompts read keys that `Idea.to_dict()` has never emitted.** `dict.get` returned the default silently every time, so the strings were always well-formed and nothing looked wrong. Every evaluation prompt said `Proposer: Unknown`. Every second-round evaluator saw `Score: N/A` and re-scored blind to what round one had decided. And the planning prompt asked each idea for a `summary` that nothing supplied, falling back to `content[:200]` — on a JSON idea that is the opening brace and part of the title, which is what the planning agents were given to write the final plan from. `Idea` now carries a real `summary` drawn from the idea JSON, and a test pins the contract structurally rather than by asserting strings, because the strings were never malformed.

- **The planning review round could not change the plan.** 162 reviews, 141 of them `[Needs Revision]`, zero approvals — and `final_plan` was byte-identical to the longest draft in all 54 debates, because `feedback` was unpacked from the result tuple and never read again. The reviews were not low quality; one flagged a headline metric as "a marketing claim, not an engineering target" and asked for the missing baseline. Reviews now feed a revision pass that replaces the draft, and a revision that carries fewer required sections than the draft is refused, so a model answering with a changelog cannot make the output worse than doing nothing. Draft selection also moved from `max(drafts, key=len)` — under an inline comment claiming it took "the first comprehensive one", which it did not; the longest draft was not the first one in 63% of debates — to required-section coverage, so structure wins instead of verbosity.

- **The debate opened on the lowest-scoring trend of the batch, 59 times out of 59.** Three correct-looking pieces composed into it: the analyzer emits trends score-descending, the writer stamped `analyzed_at = utcnow()` *inside* the save loop (two bilingual translations apart, so every row landed seconds after the last), and `get_latest` orders by `(analyzed_at DESC, score DESC)`. With every timestamp distinct the score tiebreak is unreachable and the batch comes back exactly reversed, handing the highest-scoring trend the oldest stamp. Checked across 152 batches: highest picked 0 times, lowest picked 59. On 2026-08-18 a 9.8-scored trend was passed over for an 8.7. The writer now stamps once per batch — which also fixes backlog triage, reading the same call for its re-scoring context — and topic selection picks by score rather than by position, since the 583 existing rows keep their drifted stamps.

- **19.0% of idea titles carried leaked markdown, and 431 public GitHub issues read `[Idea] Idea: ...`.** Titles are never rendered as markdown: they go into an `<h3>` as a text node and into GitHub issue titles, which render no markdown at all. The main source was a prompt rule ordering models to start the title with `` `## Idea: [Title]` ``; git archaeology dates it to a commit written when the prompt was pure markdown, two hours before JSON output was introduced in a commit that carried the now-obsolete rule along unchanged. Models obeyed it by putting the heading *inside* the JSON string value — all 183 affected titles match the model's own output byte-for-byte, with no case of the database corrupting a clean one. Two independent sources followed: the translator (57 ideas had a clean English title and a dirty Korean one, so fixing the prompt alone would have left `title_ko` broken) and an uncleaned f-string in backlog triage producing `Plan: ## Mossland ...`. Three sources is why cleaning now lives in one function every writer calls. `Plan:` and `계획:` are deliberately preserved — those distinguish a plan from the idea it came from.

  On the frontend, `stripMarkdown` could not match a heading behind that `Plan: ` prefix at all. More to the point, `getLocalizedText` was duplicated across eight files and each title site had to remember to wrap it in `stripMarkdown` separately — so `ideas/page.tsx` wrapped plan titles on line 561 and left idea titles unwrapped on line 507, having fixed the identical bug 54 lines below without applying it above. One `localizedTitle` call now does both steps across all 19 title sites, so there is no second step to forget. Existing rows are unchanged; this makes new writes clean.

### Added
- **`GET /usage` reports the promotion gate's verdict tally (`promotion_review`).** Promotion sat at exactly zero for twelve days: 1,219 ideas created after 2026-08-06 and none promoted, while 613 of 614 archived ideas had scored *above* the promotion threshold. Nothing was broken in a way any surface could report — the second-pass reviewer returned a verdict for every idea, wrote it to `extra_metadata.triage.second_pass`, and nothing anywhere read it. `/status` said `operational` throughout, because a gate that rejects everything and a gate that is merely strict produce identical output everywhere except the tally nobody kept. Whether those rejections were correct is a separate question and deliberately not answered here; the point is that it was unanswerable. This follows the precedent already set for the empty spend ledger, in the same endpoint, for the same reason. `unavailable` is excluded from the confirm rate because it means the reviewer could not be reached — counting it would report a provider outage as a rejecting gate — and small samples report `insufficient_data` rather than crying wolf.
- **`GET /plans/pending-approval` reports the size of the queue instead of the size of the page,** and accepts `offset`. `total` was `len(result)`, so `?limit=5` answered "5 pending" when 39 plans were waiting: on the one endpoint whose entire purpose is telling a human how much is backed up, the queue could not appear to grow no matter how long it got, and anything past the first page was unreachable.

### Security
- **Model-written build and test code can no longer execute on the orchestrator host.** `project.build_gate.enabled` is false in the shipped config and code fallback, and malformed auto-generation settings normalize to false. Re-enabling requires a local-Unix-socket rootless Docker worker with cgroup v2/systemd and built-in seccomp, plus a pre-pulled digest-pinned image; remote Docker contexts fail closed. Before generated bytes are copied, both inspect state and live `/proc`/cgroup values must prove `network=none`, distinct numeric non-root supervisor/execution users, zero capabilities, no-new-privileges, read-only root/input, exact bounded tmpfs, and memory/swap/CPU/PID/file/whole-gate limits. Only the exact files written by the current generation enter the sanitized snapshot; cross-process serialization, a TTL supervisor, and exact-name cleanup bound aggregate use and make the container disposable after process crashes as well as normal failures. Host secrets are not forwarded and output is bounded. Dependency setup requires an integrity lockfile and trusted image-baked npm/Hardhat cache, then uses `npm ci --offline --ignore-scripts` with no host/online fallback. Only deterministic generator-owned build/typecheck/test commands are accepted; no-op replacements, lifecycle hooks, uncovered source trees, and publication of an unverified artifact fail closed. The current generator does not yet emit those locks/caches, so the gate intentionally remains disabled and would fail closed if enabled early. Generated pytest host execution is removed, scaffold host `solc`/`esbuild` checks are disabled, and Claude Code CLI use is opt-in rather than the provider default.
- **The Projects page published the app server's filesystem layout, including the account it runs as.** `Project.directory_path` stores the absolute path the scaffold wrote to — `/home/<account>/agentic-orchestrator/projects/<name>` — and `to_dict()` is the body of `GET /projects` and `/projects/{id}`, so ao.moss.land printed it verbatim under "Project Path" in front of a public repository. The same string reached `GET /jobs/{id}`, which is unauthenticated, through `ProjectGenerationResult.to_dict()`. That is precisely the class of identifier the rest of this repo keeps in the gitignored `CLAUDE.local.md`, and it had been sitting on the public dashboard the whole time. Both serialisers now emit the repo-relative form (`projects/<name>`) via one shared helper; the column keeps the real path, because the scaffold, the build gate and git all need it. Narrowing at serialisation rather than at write time means every row written before the fix is covered with no migration.

  Redacting the path field alone would have been theatre, because the failure message sitting next to it spells the same path out: every filesystem and subprocess error stringifies as `[Errno 2] No such file or directory: '/home/<account>/…/projects/<name>/src/backend/main.py'`, and `ProjectGenerationResult.error` is stored on the job and returned by that same unauthenticated `/jobs/{id}`. `redact_paths()` now reduces absolute paths inside free text the same way — `projects/<name>/…` when it is inside the generated tree, an elided `.../<leaf>` otherwise — so a failed generation still says *which* file and why, without saying where the checkout lives. Applied to the job error and to the two `str(e)` values on `/adapters`; URLs are left intact, and it errs toward over-redacting.

  Two latent versions of the same shape were closed while tracing it. `OllamaProvider.generate()` deliberately reduces an HTTP failure to its status code, because httpx's `HTTPStatusError` reads `... for url '<base_url>/api/generate'` and `base_url` is the office LAN Ollama host — but `generate_stream()` and `chat()` interpolated the exception whole. Neither is on the scheduled path today (the pipeline reaches Ollama only through `generate()`), so nothing was published; they are now consistent with `generate()` rather than one refactor away from mattering. And `docs/reviews/2026-08-05-…md` carried 77 links rooted at a reviewer's laptop (`/Users/<name>/…`), now repo-relative — which also makes them resolve on GitHub.

  Finally, CI now greps every tracked file for the five identifier classes that belong in the gitignored `CLAUDE.local.md` (app-server account in a home path, developer home path, office LAN address, tailnet address, SSH key name). Two PRs on 2026-08-07 removed those by hand, and this change came close to reintroducing the account name — in the tests and changelog written to *describe* removing it. The fixtures are deliberately synthetic (`appuser`, and RFC 5737 TEST-NET-1 for the address, which can never resolve to a real host), and the guard is mutation-verified against all five. 31 tests, including one that pins httpx's message format so the redaction guards cannot quietly stop being load-bearing.

- **The public dashboard's plan proxies spent the operator's API key for anonymous callers.** v0.6.7 put `MOSS_API_KEY` behind Next.js server routes so the browser would never see it — but keeping a key secret is not keeping its authority: `/proxy/plans/{id}/approve` and `/proxy/plans/{id}/generate-project` accepted unauthenticated POSTs and made the request with the key attached, and ao.moss.land has no user accounts. Anyone could approve plans and start LLM project generations at will (GPU time the debate pipeline needs, plus DB and disk writes). The approve proxy had no caller anywhere in the UI and is deleted; generate-project is off unless `MOSS_ENABLE_BROWSER_PROJECT_GENERATION=1`, and when enabled requires a same-origin browser request and rate-limits to the one concurrent generation the backend allows. Be precise about what that buys: the same-origin check is CSRF protection for browsers, not authentication — a non-browser client sets its own headers — so with the flag on, an anonymous caller can still drive generation at the rate limit. The default-deny flag is the control that matters.
- **Stored XSS through debate messages.** Ideas, plans and debate content are LLM output written from RSS items and GitHub issues, and they were rendered by piping `marked.parse()` straight into `dangerouslySetInnerHTML`. `marked` does not sanitize (its `sanitize` option was removed in v5) and no sanitizer was installed, so raw HTML in a model response executed on our origin. Two token-level guards now cover every render path: raw HTML is escaped to visible text, and link/image URLs are limited to safe schemes — marked's `cleanUrl` only runs `encodeURI`, which leaves `javascript:` intact. 12 regression tests cover the payloads.
- **Generated project's docker-compose published PostgreSQL with hardcoded superuser credentials** (`postgres/postgres` on `5432:5432`). Port no longer published; credentials must come from the environment.
- **Next.js 16.2.9 → 16.3.0 and sharp 0.34.5 → 0.35.3**, both reported high by `npm audit --omit=dev` (middleware/proxy bypass, Server Action DoS and SSRF, cache confusion; sharp's inherited libvips CVEs). Declared floors raised so a resolve without the lockfile cannot land back on a vulnerable version.
- **nanoid 3.3.17 → 3.3.18** (transitive, via postcss), reported high by `npm audit --omit=dev` (GHSA-2v37-7h3g-55p8: custom generators can loop indefinitely when size is zero). The advisory landed between merges and turned the audit gate red for every PR — and since the deploy gate requires green CI, it was about to block all deploys. Floor declared in `overrides` per the same rule as above.

### Fixed
- **Recurring status-report signals re-inserted the same subject dozens of times a day, because their identity followed the volatile numbers in their titles.** A signal's id is a content hash of `source:title:url` unless the adapter supplies `external_id` — and GitHub trending, Coingecko movers and onchain TVL all interpolate values that move every 30-minute poll (star counts, percentages, prices) into the title. Every tick therefore minted a "new" id, the cross-run dedup in `_save_to_db` never matched, and the same subject landed again and again: measured over 7 days of production, 88.2% of coingecko rows, 94.8% of onchain rows and 23.8% of github rows were repeats of a subject already stored (`deepseek-ai/deepseek-harness` alone: 36 rows in one day, one per tick, differing only in the star count) — ~2,050 redundant rows/week feeding the 48h trend-analysis window with the same repos and coins over and over. These signals now carry a synthesized `external_id` — subject (+ direction where an up-move and a down-move are different news) + UTC day bucket, built by one documented helper (`recurring_key` in `adapters/base.py`) — so identity is "subject X was in state S today": one row per subject per day, recurrence across days still visible, and the volatile numbers stay in the title and `raw_data` where they are information rather than identity. One-time events got their natural keys instead, with no day bucket: a GitHub release is `release:{repo}:{tag}`, a whale transaction is its tx hash. Titles, scoring and the RSS/SignalMap identity rules are untouched; existing duplicate rows age out via the 30-day cleanup. 16 tests, including an end-to-end one pinning that two ticks of a star-count-churned title store exactly one row.
- **The project detail view showed its markdown instead of rendering it, and offered a button that could only ever 404.** Three separate things on one screen. The idea summary is a markdown list (`- **Core Analysis**: …`) and was dropped into a `<p>` as a text node, so every reader saw the asterisks and the bullets collapsed into one wall of prose — while the sanitized `MarkdownContent` renderer used by the debate views sat one import away. The plan title had the same problem one level up: the translator sometimes keeps the heading marker, and `plan.title_ko` arrives as `## 계획: …`, which an `<h3>` renders complete with its `##`; a new `stripMarkdown` flattens markdown for the places that render a string as-is (title sites), distinct from `renderMarkdown` for the places that render markup. And "View Code on GitHub" linked to `.../tree/main/projects/<name>`, which cannot exist: `projects/` is in `.gitignore` and `git.auto_push` is off, so a generated scaffold never leaves the app server — the button is gone and the Plan issue, the one GitHub destination a project actually has, is no longer duplicated in both the header and the footer. 5 tests on `stripMarkdown`.

- **A SignalMap feed that fails every poll no longer reports as one that has not run yet.** Found on the first live deploy: the upstream manifest returned a transient `504`, the adapter did exactly the right thing (no cursor advance, no success stamp, error recorded) — and `GET /status` said `"unknown" / "never synced"` because the never-synced branch was checked before `last_error`. The two are not alternatives: a feed whose every poll fails has no epoch either. `/adapters` carried the 504 the whole time, so the information existed and simply was not in the summary an operator reads. That is the exact failure mode this adapter was written to eliminate, reproduced one layer up in its own reporting. `last_error` is now checked first and outranks a stale watermark (our poll being broken is newer and more actionable than their collector being quiet), and the reason is collapsed to one bounded line because `/status` is public and read at a glance. 3 tests.

### Added
- **Availability monitoring for the office line the app server sits behind.** ao.moss.land 504'd for ~16 minutes on 2026-08-04 and again on 2026-08-06. Both were reconstructed after the fact by hand-mining nginx's error log, which logrotate discards after 14 days — and neither could have been caught live, because the app server is an office VM reachable only over the tailnet: when the line drops, the one host that knows is the one that just lost its ability to say so. PM2, the host and the database were all healthy throughout; only the path was gone. `scripts/monitor/` therefore splits the measurement across both failure domains. `probe_uptime.py` runs on the Lightsail nginx host — outside the office network, so it keeps recording through an outage — and posts to Discord only on a state *change*, so a healthy month is silent. `probe_netpath.py` runs on the office VM and walks the path outward every 30s (default gateway → `1.1.1.1` by raw IP → DNS through systemd-resolved → `tailscale ping` to Lightsail); it never alerts, because it sits on the failing side of the link it measures. That layering is what turns "504" into a cause: gateway up with `1.1.1.1` down is the ISP, DNS failing alone is the resolver, and **every layer up during an outage exonerates the network and makes the bug ours**. `report.py` joins the two on time and attributes each outage to the outermost failing layer, requiring a *majority* of the window so one lost ICMP echo cannot rename a 16-minute outage. Confirmed outages need two consecutive failed samples and single-sample blips are counted separately: clustering nginx's log over 2026-08-04..06 yields 19 error clusters but only 2 real outages, and conflating them turns "twice in three days" into "six times a day", after which nobody believes the numbers. The alert threshold is the same constant, so the report and the alerts cannot disagree. Both probes run from the user crontab (the office VM has no sudo) with `flock` against overlap, and nginx log retention went 14 → 90 days so the corroborating evidence outlives the incident.
- **SignalMap signal feed — a 12th adapter, and the first one reading another Mossland service instead of a third-party API.** SignalMap published its export layer on 2026-08-06 (`/api/signal/v1/*`; the older `/api/ao/v1/*` paths still serve the same bytes), and it owns the canonical entity/topic/event IDs that Media, Alpha and the map all index. AO consumes them and mints none. The adapter is small; almost all of it exists because of failure modes that look exactly like success:
  - **The cursor needs its tiebreak.** The wire cursor is `"<updatedAt>|<id>"`, and on the first publish all 11,859 records carry the *same* `updatedAt` — the epoch. Paging on the timestamp alone returns page 1 forever or skips the rest of the tie. Verified against the live feed: `cursor.next` is exclusive, `limit` clamps silently at 2000, and walking `cursor.next` covers the corpus exactly once. The adapter returns the server's opaque string and never reconstructs one.
  - **A new `epoch` invalidates every stored revision.** The revision ledger is per-server; when the publisher recreates it, every record comes back at `revision: 1`. A consumer gating writes on "incoming revision > stored revision" would then ignore every future update *forever*, while its polls keep returning 200 with zero new records and nothing anywhere goes red. An epoch change drops the cursor and forces a full resync; the revision comparison itself stays strictly monotonic, because the two defenses do not substitute for each other.
  - **`sourceWatermark` is the only liveness signal that works.** `generatedAt` moves on every republish whether or not upstream collection is alive, and record counts do not fall when a collector dies — they stop rising, which is indistinguishable from a quiet day. A frozen watermark is not. It surfaces as a WARNING and as `components.signal_feed` on `GET /status`, config- and state-level only (no network, no DB — that endpoint is public and hot), and like `llm_router` it never changes the top-level status: a stale upstream degrades idea quality, it does not take the site down.
  - **Mid-publish reads are refused.** Data files are written before the manifest, so a read landing mid-publish can splice two releases; the feed reports that as `verified: false` (body and `x-signalmap-export-verified` header, either one vetoing). The run aborts without advancing the cursor *and without recording a successful poll*, so the retry is the next tick rather than four hours later.
  - **Record identity now follows the publisher.** `SignalData.id` was a hash of `source:title:url` — correct for an append-only feed like RSS, wrong for a source that revises records in place. SignalMap republishes the same `id` with `revision + 1` when a canonical topic is attached later, so one upstream title edit would land as a second, unrelated-looking row. New optional `SignalData.external_id` takes over identity when a source publishes one; dedup and the existing-row check follow it, and a higher revision now refreshes the stored row instead of being skipped. Canonical links only ever gain ground — a revision with no canonical match cannot erase one already recorded. Every other adapter keeps first-write-wins byte for byte.
  - **Three publisher rules are enforced at ingest rather than trusted downstream.** Only `canonical.*` IDs become foreign keys (cluster ids change on re-clustering; raw labels are kept under `unstable_labels` so the key name itself says not to join on it, and `null` entries are placeholders aligned with the raw list, not ids). Records flagged `policy.politicalSafety` are **dropped, not sanitized** — their `evidence.claims` ship empty by design and re-deriving positions from title+summary is exactly what the flag forbids, while every downstream AO stage is "hand text to a model and ask what it means"; not ingesting them is the only version of that rule a later prompt change cannot break. And `stance` is stored as an opaque label flagged `stance_axis_required`, because it is a position on a cluster's dividing axis and means nothing without `axis.statement` — and nothing aggregable at all when `axis.comparable` is false.
  - `collected_at` is the upstream event time, not the poll time: a backfill would otherwise present six months of video as signals collected today and every time-windowed query downstream would believe it. Records past `max_age_days` are still *walked* — the cursor has to pass over them to reach the tail — but not stored. Cursor state is a file (`data/signalmap_state.json`) written atomically per page, so losing it degrades to "resync from the start" (idempotent, thanks to the publisher's stable ids) and never to "silently skip".
  - **The cursor may only ever sit past records the aggregator actually received**, which took three fixes an adversarial review found before this shipped. A mid-walk HTTP failure now returns the pages already walked (`success` with an `error`, the same shape RSSAdapter uses) instead of discarding them under an already-advanced cursor — reproduced against the real module, two records vanished permanently because `cursor.next` is exclusive and they are never re-offered. `asyncio.wait_for`'s expiry arrives as `CancelledError`, which derives from `BaseException` and so could never reach `except Exception`: the one failure the per-page cursor exists to survive was the one leaving no trace at all, and it now rolls the cursor back to where the run started and re-raises. And a mid-walk epoch change no longer stamps a successful poll — in steady state that stamp throttled the resync it promises out for four hours, during which the manifest is never re-read and the epoch gate cannot fire.
  - **A new epoch also has to unstick the revision gate itself**, not just the cursor. A recreated ledger sends every record back at `revision: 1`, which is *lower* than what is stored, so the strictly-monotonic refresh test would refuse that update and every one after it — the exact failure the epoch gate exists to prevent, reproduced one level down. The epoch is therefore carried onto each signal beside its revision, and a change of epoch means "not comparable; the incoming record is the current truth". Within one epoch the comparison stays strict. The dedup pass keeps the higher revision when one walk carries two versions of a record, and sources that publish no revision keep first-seen-wins byte for byte.
  - 77 tests in `tests/test_signalmap.py`. Config in `config.yaml`'s new `signalmap:` section; contract, operations and the reasoning behind each default in **`docs/signalmap.md`**.

- **`docs/direction.md` — a proposed long-term direction for AO, and a list of what not to build.** AO's product model is still "autonomous micro-service idea factory"; the proposal is to fix it as a *decision-preparation workbench*: one Case becomes a versioned Decision Packet with sourced evidence, alternatives including the status quo, recorded dissent, stop/rollback conditions and KPI ownership — and AO stops immediately before the official decision, which Agora or a named authority makes. The document's diagnosis of the current code was verified claim by claim against `8a677be` and several parts of the original draft were corrected in the process, in both directions: the manual approve endpoint does not record an API key (it verifies a single shared secret and discards it — there is no actor identity to persist, so adding an `approved_by` column today would have nothing to write into it); `project.auto_generate.enabled: false` gates exactly one call site, so the API and dashboard button still generate while generation is nominally paused (it failed *open* on an unreadable config.yaml when this was written; it now fails closed); "just wire the existing consensus check" is a no-op, because it counts `VOTE` messages and the planning phase structurally cannot emit them; and no status column in the schema is an enum at all. Success is measured as Cases whose outcome was verified, not ideas generated — and the first completion line is one real Case unbroken from source to human decision to measured outcome.
- **Backlog triage promotions now take the same two signatures debates do.** The second-pass review shipped for the debate path only — and triage is the *bigger* promoter: 25 ideas every four hours against a debate's handful. So the inversion the review exists to fix (a capable model's work graded by a 4B local scorer) stayed in place exactly where it did the most work. Live evidence from 2026-08-06: 44 promoted ideas in the DB and a triage run reporting `2 promoted`, all decided by the same scorer that returned *exactly* 8.00 for sixteen consecutive ideas. Triage now runs promotion candidates through `SecondPassReviewer`: CONFIRM promotes, DEMOTE holds and counts a strike (a real verdict still drives the idea toward a terminal state), REJECT archives, and **UNAVAILABLE neither promotes nor strikes** — an outage must not promote unvetted ideas, and must not archive them by attrition either, the same contract as the scorer fallback. Only promotions are gated; paying to review a rejection would be waste. Running triage without a reviewer is still possible but no longer silent: it logs a WARNING naming what that means. 6 new tests; the gate and the UNAVAILABLE contract are both mutation-verified.

- **Theme grouping: five wordings of one idea no longer become five plans.** The first live run of the diversity gate (2026-08-06) reduced 24 debate ideas to 16 representatives, but four of those 16 were the same OpenZeppelin/Slither contract scanner and three more were the same TEE attestation service. That is the tight threshold working as designed — merging there *deletes* an idea, since only the representative proceeds, so it is precision-first and deliberately under-merges. The fix is a second, looser grouping used for a decision that is **recoverable**: `theme_threshold` (0.12, measured — it yields 9 themes on that batch and picks out exactly the groups a human does; 0.08 over-merges into a 7-member blob) caps promotions at **one per theme per cycle**. A wrongly-grouped idea keeps its row, its issue and its backlog place; it just waits a cycle. The reviewer is also now shown its same-theme siblings, so it can reject redundancy directly instead of judging each variation in isolation and finding each one individually reasonable. Set `theme_threshold: 0` to disable.
- **`second_pass.max_reviews_per_cycle` 8 → 20.** Measured on the same run: all 16 representatives scored *exactly* 8.00 from the local scorer — not inflation, zero discrimination — so all 16 were promotion candidates, but the cap of 8 left half unreviewed and therefore held. A review costs **$0.00049** (8 reviews added $0.0039 to a $0.4459 debate), so covering a whole batch costs under a cent.

- **Second-pass promotion review — the strong model's work is no longer graded only by the weak one.** The pipeline had an inversion: debates run on gpt-5.4-mini, but the gate deciding whether their output became a plan (and then a scaffolded project) was a local gemma3:4b re-score. On 2026-08-05 that scorer returned 8.0 for twenty-two consecutive ideas, several of them near-duplicates, and three each scaffolded a project. Promotion now takes two signatures: the local scorer still grades everything (free, and a fine filter for obvious rejects), and only ideas it wants to **promote** go to the paid reviewer (`scoring/second_pass.py`, new `review` paid tier), which sees the idea plus the local verdict and returns CONFIRM / DEMOTE / REJECT with a reason. The prompt states the local scorer's inflation explicitly so the reviewer does not anchor on it.
  - **When the reviewer cannot run, the idea is HELD, never promoted.** No key, exhausted budget, provider outage, unparseable reply, per-cycle budget spent — every one of those lands on `scored`, where triage can re-offer it later. Auto-approval and project generation are downstream of promotion, so a silent reviewer can never let an unvetted idea reach either. A response that **degraded to a local model is also refused**: the paid tier degrades to local by design, and a local answer here is the first opinion twice, not a second one.
  - Cost is small because the funnel is narrow: ~11 cluster representatives per debate, of which only promotion candidates are reviewed (`min_local_score`, `max_reviews_per_cycle`) — roughly $0.03 a debate.
  - 25 new tests (`tests/test_second_pass_review.py` + 5 in `tests/test_debate_pipeline_gate.py`). The integration tests caught a real hole while being written: with the per-cycle review budget spent, candidates were being promoted **unreviewed** — the exact failure the gate exists to prevent. Fixed, and mutation-verified along with the two other safety properties (treating UNAVAILABLE as promotable, and accepting a locally-degraded review).

### Tests
- **The diversity gate's wiring is now covered, not just its algorithm.** `tests/test_idea_clustering.py` proved the clustering module sound in isolation, but every bug the gate exists to fix was a *wiring* bug — `result.all_ideas` ignoring the already-computed `selected_ideas`, and one `final_plan` document copied byte-identically into every promoted plan. New `tests/test_debate_pipeline_gate.py` (9 tests) drives the real `_auto_score_and_save_ideas` over the real 24 golden ideas against an in-memory DB with a scripted scorer and no GitHub client — so it also runs while the shared GPU is unavailable. It pins: only representatives are scored, losers are persisted as `duplicate` rows pointing at a live representative and are never mirrored to GitHub, the whole batch is accounted for, at most one plan carries the debate document, a plan without the document is never auto-approved, disabling the gate is a true no-op, and a clustering failure falls open to the pre-gate behavior instead of taking the debate down. Mutation-verified: reverting the gate to `all_ideas`, restoring the `final_plan` copy, and skipping duplicate persistence each fail their corresponding test.

### Fixed
- **The paid debate tier had been silently inert for a day, and nothing could have told you.** v0.6.19 shipped `llm.paid_tiers.debate` (gpt-5.4-mini) and the server's `.env` said `MOSS_LOCAL_LLM_ONLY=false`, but the running PM2 processes still carried `true`: `/usage` recorded $0.4459 on 2026-08-05 (the tier's one and only run) and $0.00 after, while every debate went back to local gemma3:4b — the exact quality ceiling the tier exists to remove. Two independent defects.
  - **The documented way to refresh PM2's env does not refresh it.** `pm2 restart ecosystem.config.js --update-env` was the operator command in CLAUDE.md and docs/deployment.md. Measured on PM2 7.0.3 with probe variables: given a **config file**, PM2 applies only the file's `env:` blocks and does *not* merge the calling shell's environment; given an **app name** (`pm2 restart moss-ao-api --update-env`), it does. Keys that live only in `.env` — `MOSS_LOCAL_LLM_ONLY`, `GITHUB_TOKEN` — reach apps solely through the inline loader writing into the `pm2` CLI's `process.env`, i.e. the snapshot taken at `pm2 start`. So the one documented form was precisely the one that could never update them, and `scripts/deploy.sh` deliberately restarts *without* `--update-env` (2026-08-05 cron_restart contamination), so no deploy refreshed them either. Both docs now prescribe delete-then-re-register, the same cure this repo already documents for cron contamination — and so does `scripts/deploy.sh`'s recurring `REMINDER ecosystem.config.js changed` line, which is the *only* channel that tells an operator what to run and was still printing the broken command every 5 minutes; `tests/test_deploy.py` now pins that any mention of `--update-env` there must be a warning, never a prescription. The recipe also loops the delete: `pm2 delete a b c` stops at the first name that does not exist and `moss-ao-deploy` is absent without `MOSS_AO_AUTO_DEPLOY=1`, so the one-liner form silently left `moss-ao-debate`/`web`/`api` — the paid-tier consumer and the process that reports on it — un-deleted with their stale env.
  - **Every missing precondition degraded to local without saying so.** That fallback is correct — an API outage must not kill the debate — but it made "never enabled" and "working perfectly" indistinguishable: no error, no alert, `/status` healthy, and the only evidence an empty ledger. The degradation stays; the silence does not (see Added).

### Added
- **A paid tier that no-ops is now visible without reading logs.** Three observers, one shared source of truth (`describe_paid_tier()` in `llm/router.py`), so runtime and reporting cannot drift: the router logs `Paid tier 'debate' requested but NOT active — ... Reason: <cause>` at **WARNING** (once per process — one debate routes ~38 calls — and at DEBUG when the *caller* opted out via `model`/`force_local`, so ordinary behavior does not erode the warning channel); `GET /status` reports `components.llm_router` as `{status, local_only, degraded_tiers, paid_tiers{...}}`, derived from config and env with no network or DB access since that endpoint is public and hot; and `GET /usage` adds an `llm_routing` block that *does* consult the budget, so `$0.00` finally distinguishes "nothing needed to spend" from "the tier is dead". Top-level `/status` still tracks only the database — a dead tier is a quality problem, not an outage, and must not page as one. Reasons are ordered by the switch an operator must flip first: kill switch → `enabled` → model/provider → API key → budget. The report iterates whatever `llm.paid_tiers` contains, so v0.6.22's `review` tier is covered with no code change. config.yaml is parsed **once per process**, not per request: `/status` is public, uncached and `async def` on a single-instance app, and re-parsing 22 KB of YAML there cost ~8 ms of blocking event-loop CPU — several times the rest of the handler. Only the file parse is cached; `local_only`, the API key and the budget are still read live, so flipping the kill switch shows up on the next request. 22 new tests across `tests/test_paid_tier_routing.py` and `tests/test_api.py`, including that the report never leaks the API key value it derives presence from, that the parse happens once for 10 requests, and that caching it does not freeze the verdict. Reason precedence is mutation-verified (swapping any two arms fails a test).
- **Daily budget $2.00 → $3.00.** Four scheduled debates cost ~$1.78, so the old cap left ~$0.21 — about two legacy `ao` completions (`gpt-5.2-chat-latest` is 3.3x the debate model per token) from putting the rest of the day's debates back on local gemma. $3.00 covers the debates plus retries and a manual session, and stays under the unchanged $100 monthly cap (31 x $3 = $93).

### Fixed
- **`ready` now means the project actually builds.** A generated project's status was decided by `unresolved = [files that FAILED verification]`, and `CodeVerifier` returns SKIPPED — not FAILED — when a language's toolchain is missing. The production host has node but no `tsc`, `esbuild` or `solc`, so every TypeScript and Solidity file in every generated project came back SKIPPED, `unresolved` was empty, and the project was marked **ready** having had nothing checked at all. New `project/build_gate.py` runs the real toolchain (`npm install` → `build` → `typecheck` → `test`, across every workspace that has a `package.json`), and only a clean pass earns `ready`; a failure, a missing toolchain, or the gate switched off all land on `ready_with_warnings`. Files are still delivered and the [Plan] issue still closes either way — the difference is whether we claim it compiles. `install` deliberately does **not** count as verification: it can succeed on a project with no build script at all, which is the same conflation one level up (caught by a test while writing them). `npm` runs with `--ignore-scripts` because a generated `package.json` can name any dependency and install hooks would execute arbitrary registry code on a box hosting 37 other projects; every step has a hard timeout and truncated output. 17 new tests, most of them against the real `npm` binary rather than a mock; the SKIPPED-is-not-PASSED rule, the install-is-not-verification rule and the `--ignore-scripts` guard are each mutation-verified.

- **Removed `SCORING_NUM_CTX = 4096`, which had become the problem it was added to solve.** v0.6.18 pinned idea scoring to a 4k context believing that 16k loads on the shared Ollama hung indefinitely while a resident 4k answered instantly. Re-measured on 2026-08-06 jointly with the other team on that host: a **non-resident context loads in 4.46 s and completes normally** — the hang did not reproduce, and 16384 actually uses *less* VRAM than 8192 (2.89 GB vs 3.03 GB). The host serves exactly **one model instance at a time**, so each distinct `num_ctx` is a distinct instance and any per-task pin evicts whatever is resident: with both services converged on 16384, our scoring calls were the one thing still flipping the instance back to 4k and forcing a reload each way. One context size for the whole pipeline is now the rule, and a test pins that invariant (`test_no_task_pins_its_own_num_ctx`) rather than pinning the old constant. Also measured while verifying: the host **does serialize** (a 5-token request fired 3 s into a 2000-token generation took 8.09 s against a 0.50 s baseline), but at 198 tok/s and our cadence the combined duty cycle is ~2–3%, so serialization costs seconds occasionally rather than the 1800 s stalls — removing it entirely needs `OLLAMA_NUM_PARALLEL` on a host neither team can reach.
- **One failed frontend build wedged the deployer permanently.** Builds stage into `website/.next.new` so a failure can never leave the live `.next` half-written — but the staging dir was only created when it was *absent*, so a failed build's remains, build cache included, were inherited by every build after it. Proven on the server: the identical 379-package install failed with the leftover in place and succeeded the moment the directory was removed. The staging dir is now cleared before every build, and the warm-cache seed always runs instead of being skipped whenever a leftover existed.
- **Every deploy failed, and then its rollback failed, because `npm ci` dropped the devDependencies `next build` needs.** The poller inherits `NODE_ENV=production` from PM2 and npm reads that as `--omit=dev`, so the install landed 45 of 382 packages and the build died on `Can't resolve '@vercel/turbopack/postcss'`. The rollback rebuilt the previous commit exactly the same way, so it failed too and every tick logged `CRITICAL rollback did not come back healthy`. Nothing reached users — builds go to a staging dir and are swapped in whole, so a failed build never touches the live `.next`, and the running processes kept serving the last good bundle — but auto-deploy was wedged. Fixed in two places on purpose: `scripts/deploy.sh` passes `--include=dev`, and `website/.npmrc` pins `include=dev`. The second is the one that unsticks a server already in the loop: bash parses the whole script at startup, so even the deploy carrying the fix runs the *old* deploy.sh — while the checkout, `.npmrc` included, is already the new commit by the time `npm ci` runs.
- **One wedged GPU could stop backlog triage and every back-end deploy for hours.** On 2026-08-06 the shared Ollama box's model runner hung: `/api/version`, `/api/tags` and `/api/ps` answered in 0.1s and reported `gemma3:4b` resident, while *every* generate returned nothing — on any model, at any context size, and with zero bytes from a streaming request, so nothing was merely slow. Three separate defects turned that one outage into a multi-hour compound failure, and each is fixed independently:
  - **Scoring inherited the debate's 1800s timeout.** `throttling.ollama.request_timeout` is a single global sized for the longest task, so a scoring call — a ~2.5k-token prompt capped at 1,024 output tokens, normally seconds — waited 30 minutes to learn the backend was dead. With `max_concurrent_requests: 1` that serialised into 30 min/idea: the 00:45 run had 14 ideas, needed ~7 hours, would have overlapped the next 4-hourly tick, and consumed **zero**. `generate()` now takes a per-call `timeout` threaded through `router.route()` (all four Ollama paths, including both fallbacks — a drop in any one silently restores the hang), and `IdeaScorer.SCORING_TIMEOUT = 120` pins scoring to its own budget. The clock covers only the HTTP request; throttle waits and the concurrency slot are acquired first, so a call merely queued behind a debate is not penalised.
  - **Triage had no circuit breaker.** Every idea failed identically and the run kept going, multiplying one dead backend by `per_run`. After `max_consecutive_scorer_failures` (default 3) consecutive scorer-unavailable results the run now **probes the backend directly** and aborts only if that probe also fails. The probe is what makes the breaker safe: `score_idea` catches a per-idea parse failure and returns the *same* flat 5.0 with no reasoning that a dead transport does, and the skip path writes nothing to the row — so a bare consecutive count would have aborted every future run at the same three unscoreable head-of-queue ideas and the backlog would never have drained again, which is precisely the failure that produced the 2,866-issue flood. A responding backend means those ideas are the problem, not the GPU: the run continues and the rest of the quota is consumed. Consecutive, not cumulative — an isolated hiccup resets the counter.
  - **deploy.sh treated "running" as "working".** These jobs do not crash on a hung backend; they sit in an HTTP wait, `online` the whole time, and the busy-scheduler guard deferred unconditionally — so merged commits sat undeployed behind a process that could never finish its own cron interval (`scheduler busy (moss-ao-backlog) -- deferring` every 5 minutes for hours). The guard now ages each job against a per-job limit (20/45/90/120 min for signals/trends/backlog/debate, generously above real runtimes — debate's own ~30 min against 120) and past it treats the job as wedged rather than busy: the deploy proceeds and an alert fires. Staleness is per job, so a wedged backlog never excuses a genuinely running debate. Unknown age and unparseable pm2 output both count as busy — the guard fails toward deferring, never toward deploying underneath live work. `DEPLOY_SCHEDULER_STALE_MIN` overrides all four limits.

  Three defects found by adversarial review of this change *before* merge, each now fixed and pinned: the `moss-ao-signals` staleness limit was 30 min against a 30 min cron period, and since `cron_restart` resets `pm_uptime` it could never be reached — a wedged signals job would have gone on blocking deploys forever, i.e. the very bug being fixed (a source invariant now checks every limit against the *active* schedule); the "wedged, proceeding" log line and its webhook fired before the busy check, the readiness guard and `--check`, so it announced a deploy on the paths that then defer, re-alerting every 5 minutes (it is now emitted only once the deploy really is going ahead); and `scheduler_state` guarded only `json.load`, so pm2 output that parsed but was the wrong shape fell through to a fail-*open* `|| echo` and would have deployed underneath a live debate (the whole body is now guarded, and the fallback replaces the output rather than appending a second line to it).

  The immediate outage was cleared remotely with `keep_alive: 0` — the control plane was healthy throughout and only the runner was stuck. **`num_ctx` was not implicated either way**: the v0.6.18 pin was verified correct end to end, and it is being removed for an unrelated and better reason (see the `SCORING_NUM_CTX` entry above). A first draft of this entry argued the pin was worth keeping on the strength of a post-recovery measurement — 411 ms at 4096 against 8.5 s at 16384 — which was a warm resident instance timed against a cold load, i.e. not a comparison at all; the joint re-measurement with the other team on that host supersedes it, and scoring no longer pins a context size. The breaker's backend probe deliberately sends no `num_ctx` for the same reason. 19 new tests across `tests/test_deploy.py`, `tests/test_backlog_triage.py` and `tests/test_trend_json_parsing.py`.
- **A deploy that cannot check CI no longer fails silently forever.** `ci_conclusion` collapsed every non-answer into `unknown`, and the gate logged one line — "CI: status unavailable (network/API)" — and deferred. That is correct for a network blip and catastrophic for the other cause: without a token the query goes out anonymous, GitHub rate-limits the server's shared IP with a 403, and *every* subsequent tick defers too. Deploys stop permanently and the only symptom is a log line that reads like transient noise. Three changes: `ci_conclusion` now distinguishes **401/403 (`unauthorized`)** from a transient failure by reading the HTTP status, and an `unauthorized` result logs an explicit "DEPLOYS ARE BLOCKED" with the cause and the fix and fires the alert webhook; a genuinely undeterminable status is counted per target SHA, and once `DEPLOY_CI_UNKNOWN_ALERT` ticks (default 3, i.e. ~15 minutes) have failed in a row it escalates to `ERROR` plus an alert instead of staying quiet; and `GITHUB_TOKEN` is read out of `.env` when absent from the environment, so a manual `bash scripts/deploy.sh` over SSH authenticates like the PM2 poller does (the poller inherits it via `ecosystem.config.js`; an SSH session does not, which is how this was found). The dotenv read is a targeted key lookup, not a `source` — deploy.sh must not inherit whatever else lives in that file. 5 new tests; all three guards mutation-verified by reverting each one and confirming its test fails.

- **A failed debate turn no longer silently becomes a gemma turn.** When a paid-tier call failed, the router fell through to its generic handler and reran the request on local Ollama — so one debate round could mix gpt-5.4-mini and gemma3:4b output with nothing in the logs saying so, and the retry landed on the very congested GPU path the tier exists to escape (three debates died there on 2026-08-05). A pinned tier now retries **itself** (`MOSS_PAID_TIER_RETRIES`, default 2, short backoff) and then raises; the scheduler's next cron tick is the real retry. Untagged calls keep their local fallback unchanged.
- **`throttling.ollama.max_concurrent_requests` was dead config.** No semaphore existed anywhere: the throttle held its lock only to update state and released it before the HTTP call, so it spaced request *starts* by `min_request_interval` and then let every caller sit on the GPU at once. A divergence round fans out 8 agents through `asyncio.gather` — all 8 reached the single shared GPU together, which is the load pattern behind the KV-cache stalls. Requests now hold an in-flight slot for the duration of the HTTP call, on both the generate and chat paths; an explicit `0` still means "no cap" rather than deadlock. Measured with a fake transport: 8 concurrent agents at limit 1 peak at 1 in flight (previously 8).

### Added
- **Debate diversity gate — one debate no longer ships one idea 24 times.** On 2026-08-05 a single debate emitted 24 ideas of which 8 were the same payment gateway in 8 wordings; all 24 title strings were distinct, so the 6-token prefix fingerprint caught none of them, three same-theme ideas were each promoted, and each scaffolded a project whose plan document was **byte-identical** (three plans of exactly 16,453 chars). Four root causes, all fixed:
  - **The creativity technique was assigned per ROUND, not per agent** (`protocol.py`): the key was `round_num` alone, so all 8 agents of a round received the same SCAMPER/lateral prompt — and since the round runs concurrently off one `self.ideas` snapshot, nothing else told them apart either. A capable model given identical instructions returns identical thinking; gemma3:4b's incoherence had been supplying diversity by accident. Now each agent draws its own technique and the assignment rotates by round, so 8 agents span all six techniques instead of one.
  - **A clustering gate before scoring, DB and GitHub** (new `scheduler/idea_clustering.py`): hand-rolled TF-IDF cosine with greedy max-degree star clustering — stdlib only, deterministic, O(n²). Chosen over three alternatives by measuring all four against the incident's own 24 ideas: at `threshold: 0.18` it yields pairwise precision **1.00** (11 clusters, zero cross-theme merges) and collapses the 8-member gateway theme to exactly one representative. **Tune on precision, never on cluster count** — the 6-7 themes an eyeball count expects *are* reachable at 0.11-0.14, but only by merging distinct ideas (precision 0.60-0.79), and a merged idea is deleted for good because only the representative proceeds. A `min_shared_terms: 2` rail makes a mis-set threshold survivable: 24 unrelated ideas stay 24 clusters even at threshold 0.04, where the unguarded version collapses them to 15.
  - **Non-representatives are kept, not dropped**: they are stored as `duplicate` rows carrying `duplicate_of`, outside backlog triage's queue, with no GitHub issue and no LLM score. A wrong merge is therefore auditable and reversible rather than a silent deletion.
  - **One plan (and one project) per debate**: the planning phase produces exactly one `final_plan` document, and it was being copied into every promoted idea's plan. It now goes to the first promotion only; auto-approval additionally requires the plan document to be present, so a later promotion can no longer scaffold a project from an empty plan.
- 14 new tests in `tests/test_idea_clustering.py` replay the incident from `tests/data/golden_debate_x402.json` (the real 24 ideas) with no external effects, and pin the precision guards, the low-threshold rail, degenerate batches (n=0,1,2) and determinism.
- **Debates now run on gpt-5.4-mini via a paid-tier allowlist — the rest of the pipeline stays local and free.** The debate was the one task where local gemma3:4b visibly capped quality (score inflation — 88% of triaged ideas promoted; generic "Mossland X + Y Implementation" titles) and the one most exposed to the shared GPU's congestion (it needs 16k context locally; both debates failed on 2026-08-05 for exactly that reason). New config `llm.paid_tiers`: a call site may name a tier (`route(..., paid_tier="debate")`, tagged at all four debate call sites — divergence, convergence, planning, quality gate); the router honors it only when the tier is enabled in config, the provider is initialized, and the budget has headroom. **Two independent switches must both be on before a cent is spent**: server `.env` `MOSS_LOCAL_LLM_ONLY=false` (enables paid providers at all) and the tier's `enabled: true` in config (names who may use them) — flipping the env flag alone provably spends nothing (pinned by test: no `force_api` callers exist, and `_select_model` prefers local everywhere). Every missing precondition — tier disabled, no provider/key, exhausted budget, `force_local`, explicit `model` — silently degrades the debate to local gemma rather than killing it. Budget raised $1→$2/day, $30→$45/month — and made those numbers real: the `budget:` block in config.yaml had never been read (limits came only from `DAILY_BUDGET_USD`/`MONTHLY_BUDGET_USD`, whose defaults happened to match the file), so raising it would have changed nothing and the tier would have silently degraded to local part-way through each day. config.yaml is now the source of truth, env vars still override. Ceiling is 38 paid calls per debate (divergence 8×3, convergence 4×2, planning 3+3, plus syntheses/quality) ≈ $0.30-0.50, tracked in the existing `api_usage` table and `/usage` endpoint; `gpt-5.4-mini` registered in the hierarchy and the pricing table at $0.75/$4.50 per M.
- **OpenAI provider: `max_tokens` → `max_completion_tokens`.** GPT-5-family models reject the legacy parameter with a 400 — verified live against gpt-5.4-mini before shipping (a $0.0001 probe; temperature is accepted). Without this the paid tier would have been a silent no-op: the router catches the 400 and falls back to local gemma on every call. Pre-merge adversarial review (14 agents) caught four more before merge, all fixed here: the sync OpenAI SDK client was being called straight from a coroutine (blocking the event loop and serializing each debate round's concurrent agents — now offloaded with `asyncio.to_thread`); the SDK's default `max_retries=2` silently re-sends on timeouts and 429/5xx while OpenAI bills every attempt and only the returned one reaches `record_usage` (now `max_retries=0` — the router already retries once and then falls back to local); an empty-but-billed completion (GPT-5 reasoning tokens can consume `max_completion_tokens` and return `finish_reason="length"` with no text) was passed through as an empty debate turn (now raises so the router falls back); and a malformed tier value in YAML (`debate: true`) would raise `AttributeError` outside the try block on every debate call, killing the debate instead of degrading it (now dropped at load). 21 tests in `tests/test_paid_tier_routing.py` pin the safety contract (flag-alone spends nothing, every degradation path, registry/pricing entries, the provider parameter, and a source invariant that all four debate call sites carry the tier tag).

### Removed
- **Removed the generated project committed to `src/projects/` in January.** It arrived via the scaffold's `_git_commit_and_push`, which ran unconditionally after every generation until v0.6.15 disabled it — the same path that produced the server's local commits on main. Nothing in the repo referenced it, it sat outside the `output_dir` the generator actually writes to, and generated projects are gitignored by design ("regenerated from plans on demand; keeping them out of git avoids repo bloat"). It also could not be built: no lockfiles, so `npm ci` failed before anything else, and 211 TypeScript errors across its backend and frontend. Recoverable from history at `958f8ea` if a sample of generator output is ever wanted.

### Fixed
- **The auto-deploy could not build the dashboard, and the reason was in the poller's own environment.** `moss-ao-deploy` runs with `NODE_ENV=production`, which npm reads as `--omit=dev`, so `npm ci` skipped postcss, @tailwindcss/postcss and typescript -- exited 0 with 45 packages instead of 382 -- and `next build` then died on "Can't resolve '@vercel/turbopack/postcss'". It stayed hidden because `npm ci` only runs when `website/package*.json` changes, and the server's node_modules had been installed by hand long before; the first dependency bump in months is what fired it. The install now passes `--include=dev` explicitly. The staged-build and rollback guards did their job throughout -- the failed build never reached the live `.next` and ao.moss.land kept serving.
- **A deploy that cannot check CI no longer fails silently forever.** `ci_conclusion` collapsed every non-answer into `unknown`, and the gate logged one line — "CI: status unavailable (network/API)" — and deferred. That is correct for a network blip and catastrophic for the other cause: without a token the query goes out anonymous, GitHub rate-limits the server's shared IP with a 403, and *every* subsequent tick defers too. Deploys stop permanently and the only symptom is a log line that reads like transient noise. Three changes: `ci_conclusion` now distinguishes **401/403 (`unauthorized`)** from a transient failure by reading the HTTP status, and an `unauthorized` result logs an explicit "DEPLOYS ARE BLOCKED" with the cause and the fix and fires the alert webhook; a genuinely undeterminable status is counted per target SHA, and once `DEPLOY_CI_UNKNOWN_ALERT` ticks (default 3, i.e. ~15 minutes) have failed in a row it escalates to `ERROR` plus an alert instead of staying quiet; and `GITHUB_TOKEN` is read out of `.env` when absent from the environment, so a manual `bash scripts/deploy.sh` over SSH authenticates like the PM2 poller does (the poller inherits it via `ecosystem.config.js`; an SSH session does not, which is how this was found). The dotenv read is a targeted key lookup, not a `source` — deploy.sh must not inherit whatever else lives in that file. 5 new tests; all three guards mutation-verified by reverting each one and confirming its test fails.
- **A failed debate turn no longer silently becomes a gemma turn.** When a paid-tier call failed, the router fell through to its generic handler and reran the request on local Ollama — so one debate round could mix gpt-5.4-mini and gemma3:4b output with nothing in the logs saying so, and the retry landed on the very congested GPU path the tier exists to escape (three debates died there on 2026-08-05). A pinned tier now retries **itself** (`MOSS_PAID_TIER_RETRIES`, default 2, short backoff) and then raises; the scheduler's next cron tick is the real retry. Untagged calls keep their local fallback unchanged.
- **`throttling.ollama.max_concurrent_requests` was dead config.** No semaphore existed anywhere: the throttle held its lock only to update state and released it before the HTTP call, so it spaced request *starts* by `min_request_interval` and then let every caller sit on the GPU at once. A divergence round fans out 8 agents through `asyncio.gather` — all 8 reached the single shared GPU together, which is the load pattern behind the KV-cache stalls. Requests now hold an in-flight slot for the duration of the HTTP call, on both the generate and chat paths; an explicit `0` still means "no cap" rather than deadlock. Measured with a fake transport: 8 concurrent agents at limit 1 peak at 1 in flight (previously 8).

### Tests
- **The diversity gate's wiring is now covered, not just its algorithm.** `tests/test_idea_clustering.py` proved the clustering module sound in isolation, but every bug the gate exists to fix was a *wiring* bug — `result.all_ideas` ignoring the already-computed `selected_ideas`, and one `final_plan` document copied byte-identically into every promoted plan. New `tests/test_debate_pipeline_gate.py` (9 tests) drives the real `_auto_score_and_save_ideas` over the real 24 golden ideas against an in-memory DB with a scripted scorer and no GitHub client — so it also runs while the shared GPU is unavailable. It pins: only representatives are scored, losers are persisted as `duplicate` rows pointing at a live representative and are never mirrored to GitHub, the whole batch is accounted for, at most one plan carries the debate document, a plan without the document is never auto-approved, disabling the gate is a true no-op, and a clustering failure falls open to the pre-gate behavior instead of taking the debate down. Mutation-verified: reverting the gate to `all_ideas`, restoring the `final_plan` copy, and skipping duplicate persistence each fail their corresponding test.

## [0.6.18] - 2026-08-05
- **Restoring the database is a command now, not a runbook.** `restore-db` validates the snapshot, refuses while another process is writing, copies the current database aside so the restore itself is reversible, removes the WAL sidecars, swaps the file in atomically and verifies the result: `python -m agentic_orchestrator.scheduler restore-db [--list] [--from SNAPSHOT]`. The step it exists to enforce is deleting `orchestrator.db-wal` first. With a writer that did not close cleanly -- a crash or an OOM kill, i.e. the situation you are in when you reach for a backup -- copying a snapshot over the database file makes SQLite replay the old WAL on top of it: the restore silently does not happen and `PRAGMA integrity_check` still reports "ok". `tests/test_restore.py::TestTheHazard` reproduces exactly that (a 1-row snapshot restoring as 401 rows, integrity ok) so the reason for each guard stays visible.

### Changed
- `project.auto_generate.enabled: false` — paused until the diversity gate has been verified against a live debate. Re-enable after that.
- **Monthly API budget $45 → $100.** The v0.6.19 pair was inconsistent: at $2/day the monthly cap must clear $62 (daily × 31) or the month dies before the day does. Measured cost of one debate on gpt-5.4-mini is **$0.446** (38 calls, 273k input / 54k output — debate context accumulates across rounds, so input dominates), i.e. ~$1.78/day and ~$54/month at 4 debates/day; the old $45 cap would have bitten around day 25 and silently degraded every later debate to local gemma. $100 covers the measured usage plus manual runs.
- **The dashboard no longer invents data.** `ScoreBreakdown` drew each idea's per-dimension scores as `overall + Math.random() * 1.5`, re-rolled on every render and printed to one decimal beside the real weights; `TrendSparkline` invented a seven-day signal history the same way and derived "momentum" and "velocity" from it; `IdeaDetail` passed a consensus percentage of `70 + 5 per debate, capped at 95`. None of it exists in the database, and it was rendered on pages titled "transparency". The generators are gone; the components render what they are given, with an explicit "not recorded" note otherwise. The fetchers also fell back to demo fixtures not only on API failure but on a legitimately empty list, with nothing marking the result synthetic — empty is now empty. The footer's "System Online" badge and the dashboard's "SYSTEM ONLINE" banner were literal text shown regardless of state; both report what `/status` actually said, including "unknown".
- **Frontend/backend contract drift.** `fetchIdeas`/`fetchPlans` replaced the backend UUID with `index + 1`, so the Backlog page's detail button always 404'd. `IdeaCard`'s status map used the demo vocabulary, so seven of eight real `IdeaStatus` values — including `rejected` and `archived` — rendered as a grey "Backlog" chip. Debate views tested for `in-progress`, a status the backend has never emitted (it is `active`), which left live mode permanently off and made the transparency page's "in progress" filter return zero rows. `PlanDetail`'s `regenerate --force` button sent `force_regenerate: false`; a failed job poll left the spinner running forever; a `ready_with_warnings` project rendered a blank panel.
- **CI now covers the dashboard and installs from a lockfile.** `uv.lock` is committed and CI installs with `uv sync --frozen`, the same lock production installs from — previously each resolved its own graph from mostly lower-bound pins, so CI, a fresh deploy and a rollback of one commit could run different packages. A new `website` job runs lint, typecheck, tests, build and a production-only audit; the three generated packages currently in the tree fail `npm ci` outright and CI stayed green. Actions are pinned to commit SHAs and the workflow declares `contents: read`. The stale `pnpm-lock.yaml` (referencing a removed dependency, so the documented `pnpm install` failed immediately) is deleted and the READMEs follow the deploy path's `npm ci`.
- **An `ecosystem.config.js` change could sit unapplied indefinitely.** PM2 process definitions are deliberately not re-registered by the deployer (doing that from inside a PM2-managed process is the 2026-08-05 cron-contamination incident), but the reminder was a single log line on the deploy that carried the change — HEAD then moved past it and every later tick was a silent no-op. The pending change is recorded in `logs/.ecosystem-pending` now and re-logged on every run until an operator applies it and removes the file.
- OpenGraph metadata pointed at `/og-image.png`, which existed neither in `public/` nor as a route, so every social share fetched a 404. Generated by `app/opengraph-image.tsx` now.

### Fixed


- **A deploy killed mid-flight can no longer masquerade as a success.** `git reset --hard` advances HEAD *before* the build and health check run, so a poller killed in between (PM2 `max_memory_restart` sends SIGKILL, OOM, reboot) left HEAD at the new commit with the old build still live — and every later tick compared HEAD to `origin/main`, read "up to date", and hid the failure forever. `scripts/deploy.sh` now keeps its own state: the SHA of the last **successful** deploy in `.git/moss-ao-deployed-sha` (inside the git dir, where `reset --hard` cannot reach), written only after the health check passes. That state — not HEAD — is the tick baseline; when it disagrees with HEAD the deploy is treated as unfinished and retried, and the change-classification diff is the union of `state..target` and `HEAD..target` so a half-finished deploy still rebuilds everything it owes. Rollback now also returns to the last *known-good* SHA rather than the pre-tick HEAD, which after a crash may itself be the broken commit.
- **Server-local commits are no longer silently destroyed.** The dirty-tree guard only caught uncommitted edits; a commit made by hand on the server was thrown away by `reset --hard` without a word. A `git merge-base --is-ancestor HEAD origin/main` guard now aborts the deploy (with the offending commits listed and a webhook alert) whenever HEAD is ahead of or diverged from the remote; `--force` remains the deliberate override.
- **Failed deploys back off instead of re-running the full cycle every 5 minutes.** Each attempt at a target SHA is journaled in `.git/moss-ao-deploy-attempt` *before* any work starts — so even a SIGKILLed attempt counts — and further attempts at the same SHA wait `DEPLOY_RETRY_BASE_MIN × 2^(n-1)` minutes (default 5, capped at `DEPLOY_RETRY_MAX_MIN`, default 60) instead of repeating the forced DB snapshot, build, double restart, rollback and webhook alert on every tick. A new commit on the remote resets the journal immediately; `--force` ignores the wait; success clears it.
- **The frontend build is atomic.** `npm run build` used to write straight into `website/.next` while moss-ao-web was serving from it, so a failed or killed build left the live dir half-written. The deploy now builds into a staging dir (`website/.next.new` — `next.config.ts` honours `NEXT_DIST_DIR`, unset everywhere else) and swaps it in with two renames immediately before the web restart, only after the whole build succeeded. Stale `.next/types` from the old commit are dropped pre-build (they are typecheck-only and would fail the staged build when a page is deleted), and the previous build cache is seeded into the staging dir so builds stay incremental. Verified against a real Next 16 build: the staged build serves correctly after the rename and the build does not dirty any tracked file.
- **A SIGKILLed poller no longer wedges the deploy lock for 90 minutes.** SIGKILL skips bash's EXIT trap, so the lock directory survived and every tick until the `DEPLOY_LOCK_STALE_MIN` age-out was skipped. The lock now records its owner's PID; a lock whose owner is no longer alive is reclaimed on the very next tick, with the age check kept as a backstop for unreadable PID files. On the prevention side, the poller's `max_memory_restart` goes from 1G to 3G in `ecosystem.config.js` — the Next.js build runs inside the poller's memory budget and 1G was close enough to invite exactly that SIGKILL.
- **deploy.sh is safe to self-deploy.** The whole script body now lives in `main()`, invoked on the last line. bash reads scripts incrementally, so without the wrapper an in-place update of the running file could have bash continue at a byte offset of the new content. (Same construction, for the same reason, as mossland-website-2026's autodeploy.sh.)
- **Detail-route share metadata now follows the unified family convention** (PR #2922 review, P2-1). The four `/{ideas,plans,projects,signals}/[id]` routes still returned their pre-#2922 metadata — `Plan - MOSS.AO`, `siteName: 'MOSS.AO'`, `twitter:card summary` — and, because Next.js merges metadata shallowly (a child `openGraph` replaces the root object wholesale), every deep link also dropped the shared og:image. The convention now lives in one place (`website/src/lib/metadata.ts`), the root title is a `default`/`template` pair so child routes stay unbranded (`Plan` renders as `Plan — MOSS.AO · Mossland`), and all four routes build their metadata via `detailMetadata()`. Verified against the built app: detail pages now serve the templated title, `og:site_name Mossland`, `summary_large_image`, and an absolute og:image URL. The `/og-image.png` asset itself landed separately in 0.6.17 (PR #2953), so every detail route now serves the same existing image.
- **Ecosystem bar accessibility** (PR #2922 review, P3-1/P3-2). The site name and its role concatenated in the accessible name — the visual gap was CSS margin only, so screen readers, voice control, and text search saw "BRIDGEGovernance OS"; an explicit space text node makes it "BRIDGE Governance OS". The two external links (BRIDGE, Algora) now disclose their new-tab behavior with a visible `↗` marker plus localized screen-reader text (`ecosystem.newTab`: EN "opens in new tab" / KO "새 탭에서 열림", W3C technique H83).
- **Idea scoring pinned to the 4k Ollama context — backlog triage no longer starves when the shared GPU can't load 16k.** The v0.6.15 fix made every request send `num_ctx` (default 16384) because trend prompts overflow 4k. But each distinct `num_ctx` is its own model instance server-side, and on 2026-08-05 afternoon the congested shared GPU hung **every** 16k/8k KV-cache load for ~30 min (per-call 1800s timeouts) while the already-resident 4k instance kept answering in <1s — the 12:25 debate failed after 90 min, the 16:15 trend run saved 0 trends, and the first aggressive-consumption triage tick (16:45, 25 ideas selected) got 1 idea skipped per 30 min. The triage fallback detector did exactly its job (timeouts → `scorer_unavailable`, zero strikes handed out — live-verified at 17:15/17:45), but consumption was effectively zero. Scoring's prompt (~2.5k tokens) + 1,024-token output fit 4,096 with headroom, so `IdeaScorer` now passes `SCORING_NUM_CTX = 4096`: triage keeps consuming even when big-context loads hang. Plumbing follows the v0.6.15 schema lesson — `num_ctx` is forwarded per-call through `route()` → all three `_call_ollama` sites (both fallbacks included) → the provider payload, where a per-call value beats the throttle default; 4 new tests pin the payload override, the None-keeps-default path, the router plumb, and the scorer's constant. Big-context tasks (trends/debates) still need the 16k instance and still require the GPU box itself to recover — that part is infra, not code.
- **Follow-up from an adversarial review of the fixes above.** Sixteen defects the first pass introduced or failed to close, each verified by an independent refutation attempt before being accepted. The load-bearing ones: the markdown sanitizer left image `alt` unescaped (marked escapes `title` but not `alt`), a zero-click XSS since the attacker also controls `src`; and it validated URL schemes against the raw string, so `javascript&#58;alert(1)` — no literal colon — read as scheme-less and came back to life when the HTML parser decoded the attribute. `PRAGMA journal_mode=WAL` ran before `busy_timeout` and SQLite does not run the busy handler for a journal-mode change, so the one-time migration of the still-`delete`-mode production database would have raised out of the connection hook on the first contended connect, taking `ensure_schema()` and every request with it. Committing `uv.lock` while the deploy script still ran a non-frozen `uv sync` meant one re-resolution would dirty a tracked file and the dirty-tree guard would then abort every 5-minute tick until a human intervened; the same commit left `uv.lock` out of the change classifier, so a lock-only dependency bump was classified "docs only" and never installed at all. Recording a pending `ecosystem.config.js` change used an unguarded append that could abort a deploy after the checkout moved but before the build. The QA gate was made unpassable in its default configuration while the max-revisions branch still routed failures to DONE, so the net effect was five wasted regeneration cycles before the same wrong outcome. `backup-db` reported a corrupt database as "nothing to snapshot", which let the deploy proceed without a restore point in exactly the state that needs one. The dashboard still printed a fabricated `Confidence: MED (±0.8)`, a hard-coded `uptime: 99.9%`, a `RUNNING` badge that stayed green through a total outage, and a `last_run` read off the viewer's own clock. Three tests were vacuous (they passed against the pre-fix code) and were rewritten until removing the fix fails them.
- **Three more from the same review, found by working through the findings it flagged but did not have budget to verify.** A database outage would have put the deployer in a loop: `/ready` fails, the deploy rolls back, and five minutes later it tries the same commit again — restarting the API every tick for the length of an unrelated outage. The deployer now distinguishes the three states (ready / up-but-not-ready / down) and defers on the middle one, where a deploy can neither be verified nor help. `_get_existing_project` selected with no ordering, and retrying a failed generation now leaves two rows for one plan, so the stale `error` record could shadow the successful one and re-trigger generation indefinitely. And enforcing the Ollama concurrency cap is a real behaviour change: debate rounds fire their agents with `asyncio.gather`, and `max_concurrent_requests: 1` had never been read before, so this genuinely serializes them where it previously did not. Output is unaffected; wall-clock is not. config.yaml now says so and names the knob to relax if debates approach the 90-minute cycle budget.
- **The rest of the review's backlog, worked through by hand.** `/status` reported `cache` and `llm_router` as healthy while probing neither; they now say `unknown`, which is what the endpoint actually knows (the 5-minute scheduler check is what measures the router). The dashboard printed `total_adapters: 9` against a backend that registers 11, and gave pulsing green "online" dots to every configured LLM — including `qwen3-embedding:0.6b`, which is not installed on the production host and which no code path calls. The backlog's "In Development" tab had a count but no render branch, so selecting it showed an empty page whatever the count claimed; it is gone, and the "In Development" stat tile now counts generated projects instead of the hard-coded 0 it always reported. `PlanDetail`'s plan badge keyed on `in-review`, a status the backend has never emitted. A project row stuck at `generating` — which nothing clears when the run that claimed it is killed — blocked that plan from ever generating again; it now expires after two hours, and the panel watches it with a bounded poll instead of spinning forever. Demo signals written by the migration script claimed `source="rss"`, hiding them in exactly the source-mix statistics its own docstring worried about, and their id overflowed the declared column width.
- **Every database Session in a process shared one connection, and therefore one transaction.** File SQLite used `StaticPool`, so a rollback in any request discarded every other request's uncommitted writes, and a long project generation held the whole API inside its transaction. `StaticPool` is now limited to `:memory:` (where the connection *is* the database); file databases pool normally and get `journal_mode=WAL` plus a 30s `busy_timeout`. **Restore procedure changed**: delete `data/orchestrator.db-wal`/`-shm` before copying a snapshot over, or SQLite replays the old WAL onto the restored file.
- **Time decay was corrupting the stored signal score to weight nothing.** `_apply_time_decay_to_signals` multiplied `Signal.score` in place and let the trend task commit it, so a signal older than 48h decayed again every two hours (1.0 → 0.2 → 0.04 → …), permanently rewriting the value the API sorts and filters on — while the decayed number never reached the analyzer, because `FeedItem` has no score field. The weight is transient now and is applied *before* batch selection, where it actually decides which signals the LLM sees. The freshness histogram read `s.metadata`, which on a declarative model is SQLAlchemy's `MetaData`, so it always reported 100% fresh. Scores already decayed in production cannot be recovered from the code change; they are replaced as signals turn over.
- **Auto-deploy had three fail-open paths.** A commit with zero check runs was logged as "no checks reported -- proceeding" and deployed unverified, though that state is usually just CI not having registered yet; `skipped`/`stale` conclusions counted as green because they were merely absent from the failure list; and a failed pre-deploy DB snapshot only warned, so a change could be applied with no restore point. All three now defer or refuse. `backup-db` exits 2 for "nothing to snapshot" so an empty database stays benign, and `DEPLOY_REQUIRE_CI_JOBS` can pin the exact jobs that must have passed.
- **The post-deploy health check verified liveness, not readiness.** `/health` answers 200 whenever the process is up — it did so throughout the 2026-07 incident while every DB-backed endpoint returned 500 — so a deploy that broke the database would have been recorded as `DEPLOYED`. New `/ready` endpoint reads a real table and answers 503 when it cannot; the deployer gates on that.
- **Retention pruned nothing, silently.** Old trends and debate sessions are referenced by surviving Ideas and Plans with no `ON DELETE` policy, so the sweep raised `FOREIGN KEY constraint failed` — and because both sweeps shared one transaction, one failure rolled back both, every four hours, behind a single warning line. Referenced parents are provenance (`/ideas/{id}/lineage` walks them) and are kept and counted; unreferenced rows are pruned; each sweep gets its own transaction.
- **QA passed projects that had nothing to check.** A missing implementation directory, no test files, pytest not installed and no reachable reviewer all reported pass/7.0 — the default required score — so an empty project scored 7.0/10 and was routed to DONE. The gate now passes only on positive evidence. Separately, it ran model-written tests with `python -m pytest` in the orchestrator's own environment (pytest executes arbitrary code at collection time, before any assertion); execution is now opt-in via `MOSS_RUN_GENERATED_TESTS` and off by default. Reachable only from the manual `ao` CLI, which is why this never caused an incident.
- **Retrying a failed project generation did nothing and reported success.** The API allows an `error` project to be retried, but the scaffold returned early for *any* existing row — `success=True`, `project_path=None`, no work done — and the background job recorded that as "completed".
- **Manual plan approval lost its audit trail.** `extra_metadata` is a plain JSON column, not `MutableDict`, so SQLAlchemy never saw the in-place mutation and `manually_approved`/`approved_at` were dropped for every pipeline-created plan. The background generation task also closed its session only on the success path, leaking a connection and an open transaction per failure.
- **`?limit=-1` bypassed the documented pagination caps.** Limits declared only an upper bound and SQLite reads `LIMIT -1` as no limit, so a single request could serialize every matching row. All limits now require `ge=1`.
- **`/adapters` was an unauthenticated third-party fan-out.** Every request built all eleven adapters and awaited their external health probes sequentially, each with a ~10s timeout. Probes now run concurrently under a 5s per-probe budget behind a 60s shared cache.
- **Ollama reported healthy when it was unreachable.** `health_check` called a helper that swallows every network, HTTP and JSON error into an empty list, then returned `"healthy"` unconditionally. It now reports `error` when the fetch fails and `degraded` when the server lacks the model everything runs on; the scheduler's health task also read a `models` key that `health_check` has never returned, so it always logged 0 models. The interval throttle computed its wait under the lock but claimed the slot only after sleeping, so concurrent callers woke together and it throttled nothing; slots are reserved in the same critical section now. `max_concurrent_requests`, documented in config.yaml as "1 = sequential only", was read by nothing and is now a real semaphore.
- **A malformed response from a sister service blanked every page.** `NpcCityStrip` cast `npc.moss.land`'s payload straight to `Headline[]`, so a *successful* reply in an unexpected shape (`{"headlines": {}}`) threw on `.length`/`.slice` outside the fetch's try/catch. It is a server component in the root layout with no boundary above it. Every field is validated now, unusable records are dropped, and a `global-error.tsx` backstops the root layout.
- **`SignalStorage` reads were unusable.** They returned live ORM rows from sessions that commit and close on exit, so the first attribute access raised `DetachedInstanceError`; `backup_signals(include_raw=True)` was separately a no-op. Both fixed.
- **Re-running the data migration duplicated demo signals.** They had no dedupe key and claimed `source="rss"`, making them indistinguishable from collected signals in source-mix statistics. Now opt-in (`--with-sample-signals`), marked with a `demo:` id prefix, and idempotent.

### Tests
- 57 new tests in `tests/test_paid_provider_gating.py`: the kill switch at construction (all three factories, `dry_run` exemption, unset/typo'd values failing closed, recognized off-values), the router and the factories provably reading one flag one way, the legacy path metered exactly once (`complete()` and `chat()`, dry-run and zero-token CLI responses skipped, the router path asserted *not* double-counted), the budget ceiling (refusal before the request rather than after, the numbers named in the message, `QuotaExhaustedError` subclassing, no retry on a spent budget), both fail-open paths (unreachable ledger, unreadable status), Gemini's overridden `complete()` metering the model that actually answered in its multi-level fallback chain, and source invariants (every paid factory calls the gate; paid providers are constructed nowhere outside the factories except the router, which guards itself; the three reported sites still route through factories). Pre-merge adversarial review (25 agents, 19 findings, 8 surviving refutation) added the last three groups and fixed what they exposed: **every behavioural test stubbed `_budget_controller`**, so the one seam where the guards meet the real `BudgetController` was never executed — the feature could have been inert end to end with all tests green; the Gemini test covered only the fallback branch and never asserted the budget gate; and `test_router_path_is_not_double_counted` never constructed a router and covered only OpenAI. There are now real-SQLite-ledger tests (a billed completion lands in `api_usage` with the right cost, a really-spent budget refuses, the lazy import seam resolves, the controller is built once per provider) and a real-`HybridLLMRouter` test parameterized over both paid providers. Mutation-verified twice: removing the gate and the metering fails 10 tests; reverting the CLI exemption and making the ledger inert fails 5.
- 15 new tests in `tests/test_deploy.py`, same run-the-real-script harness: deploy state (recorded only on success, docs-only syncs included; the crashed-deploy retry), the local-commit guard (block + `--force` override + the commit survives), failure backoff (skip inside the window, retry after it, journal growth on a second failure, immediate reset on a new commit, `--force` bypass), the staged web build (promoted on success, live `.next` untouched on failure), lock ownership (dead owner reclaimed immediately, live owner respected), a source invariant that the script body is wrapped in `main()`, and an ecosystem invariant pinning the poller's 3G memory headroom. All mutation-verified: 14 of the 15 fail against the pre-hardening script/config (the 15th, live-lock-respected, is an invariant that must hold on both).
- `tests/test_website_share_metadata.py` (17 tests): source-level pins for the share-metadata convention and the ecosystem-bar accessibility fixes, in the same spirit as test_deploy.py pinning "`git clean` appears nowhere in deploy.sh" — the website has no JS test runner, so the guards fail on the commit that reintroduces inline share metadata or drops the separator/new-tab hint, not on the next visual QA pass. The og:image pin was hardened during the pre-merge adversarial review: it now asserts the `images: [OG_IMAGE]` usage inside `detailMetadata()` — the bare URL-constant check stayed green under a mutation that removed the usage.
## [0.6.19] - 2026-08-06


## [0.6.17] - 2026-08-05

### Changed
- **Triage tuned for a lower open-issue steady state — the first live day proved the defaults too timid.** v0.6.16 shipped with `min_age_hours: 24`, which quarantined every idea for a full day: the 12:00 UTC backlog tick ran against a backlog whose newest-to-oldest ideas were all under 24h old and consumed **exactly zero** — the whole day's production sat untouchable until D+1. Tuning (config + code defaults + docs, all in sync): `per_run` 15 → **25** (capacity 150 touches/day ≥ 75 decisions/day vs ~40/day produced; a debate's ~20-idea burst drains within two cycles), `min_age_hours` 24 → **6** (trends refresh every 2h, so a 6h-old idea already faces a materially different context; ideas are now decided the same day), and the aging-sweep backstop `max_age_days` 30 → **14** (with decision-based closes as the normal path, the timer only catches orphan issues with no DB row behind them). Expected steady state: ~15–25 in-flight [Idea] issues on top of the 62-issue human-curated keep-set (12 `curated:keep`, 43 `source:trend`, 7 with human comments), so ~80–90 open total, down from the ~100–150 the v0.6.16 defaults implied. `max_strikes` stays 2 — gemma3:4b score noise is real and the 6–7 band deserves its second look.

### Fixed
- **Auto-deploy no longer stamps its own cron onto api/web.** PM2 injects a managed process's config keys (`cron_restart`, `autorestart`, …) into its environment as plain variables, and `pm2 restart --update-env` merges the caller's environment into the target app's stored definition — so every deploy run by the `moss-ao-deploy` poller (cron `4-59/5 * * * *`) stamped that cron onto `moss-ao-api`/`moss-ao-web`, force-restarting both every 5 minutes (2026-08-05: 59 restarts over ~5 h; re-registering cleanly did not stick because the next deploy re-applied it — PM2 never re-reads `ecosystem.config.js` on restart, upstream #3742/#4504). The mechanism was reproduced with a scratch PM2 app before fixing. `deploy.sh` now scrubs the known injected config-key variables (`cron_restart` and 8 siblings) at startup and restarts without `--update-env` (which was also leaking deploy-only env such as `GITHUB_TOKEN` into the apps); app env comes solely from `ecosystem.config.js` at registration time. Note `pm2 restart X --cron-restart 0` does **not** clear a stored cron in PM2 7.0.3 — delete + re-register is the only reliable cleanup; detection one-liner and full incident writeup in `docs/deployment.md`. `TestPm2EnvHygiene` (real deploy runs with all nine scrub-list keys injected; also pins that a deploy only ever uses `pm2 jlist`/plain `restart` — never `start`/`save`, and `--update-env` on *any* verb) and a source invariant fail against the pre-fix script; an ecosystem-registration invariant separately guards `ecosystem.config.js` itself (api/web: no `cron_restart`, `autorestart: true`) against a future config regression — it passes pre-fix, since the file was never wrong. The guards were hardened after an adversarial review demonstrated by mutation that the originals missed `--update-env` on non-restart verbs and detected only 2 of the 9 scrubbed keys.

- **Social share cards get their image — `/og-image.png` was a 404.** `layout.tsx` has declared `/og-image.png` (1200×630) as the OG/Twitter image ever since the share metadata was added, but the file never existed in `website/public/` — https://ao.moss.land/og-image.png returned 404, so every share card rendered imageless (0.6.15's `metadataBase` fix made the URL *resolve* correctly, to an asset that wasn't there; PR #2950 extends the same reference to every detail route). Added the asset: a 1200×630 terminal-window card on `#0d1117` — MOSS :: AO wordmark in the site's `#39ff14`/`#00ffff`, JetBrains Mono, "Agentic Orchestrator · Mossland" tagline, `signals → trends → debate → ideas → plans` status line — 57 KB. `scripts/generate_og_image.py` regenerates it byte-for-byte (Pillow; fetches the same JetBrains Mono the site uses via next/font), so future design edits don't start from a screenshot.

## [0.6.16] - 2026-08-05

### Added
- **Backlog triage — idea production finally has a matching consumer.** Debates produce ~40 ideas/day, but only auto-promoted ones (score ≥ 7 at debate time) ever left the backlog; the other ~85% sat in `scored` forever — nothing in the codebase read that status again — and their GitHub issues waited for the 30-day aging timer. Production had no consumer, so the open-issue count could only climb (the mechanism behind the 2,866-issue flood repeating in slow motion). New `scheduler/backlog_triage.py`, run from the backlog cycle (4h) right before the issue lifecycle:
  - Re-scores the **oldest** `scored`/`pending` ideas (quota `per_run`, default 15; ideas younger than `min_age_hours` are left alone) against **today's** trends, not the trends of the debate that produced them.
  - Re-score ≥ promote threshold → `promoted` + a **draft** plan for human approval via `POST /plans/{id}/approve` — never auto-approved, and no new [Plan] issue; the existing lifecycle closes the [Idea] issue as `completed`. Re-score < archive threshold → `archived` with the verdict recorded in `extra_metadata.triage`. Middle band → one strike; at `max_strikes` (default 2) the idea archives anyway ("re-evaluated N times, never promotable").
  - Every idea therefore reaches `promoted|archived` within at most `max_strikes` touches, bounding the open backlog at production_rate × days-to-decision (~100–150 open issues at current rates) instead of unbounded growth. Sizing rule documented in config: `per_run × 6 runs/day` must exceed daily idea production (15×6 = 90 touches/day ≥ 45 decisions/day vs ~40 produced).
  - Triage writes **only to the DB** (SQLite stays the source of truth); closing mirror issues is the issue lifecycle's job. The scorer's transport-error fallback (flat 5.0, empty reasoning) is detected and skipped without a strike — an Ollama outage must not archive ideas by attrition. To make that discrimination real, `IdeaScore` now carries the model's `reasoning` through (`_parse_score_response` used to discard it, which would have made the reasoning check vacuous and misclassified every genuine 5/5/5/5 verdict as an outage — caught in pre-merge adversarial review, pinned by a test against the real class, not the test double). Config: `backlog.triage` (enabled/per_run/min_age_hours/max_strikes). 12 new tests in `tests/test_backlog_triage.py`.
- **Issue lifecycle: archived reconciliation.** A DB-`archived` idea whose mirror issue is still open now closes as `not_planned` with the triage verdict in a comment ("Backlog triage re-scored this idea at 3.1/10 — archived (…)"). Human engagement overrides the bot exactly like the aging sweep: `curated:keep`/`source:trend` labels and any comment keep the issue open. This is also what makes triage crash-safe: decisions land in the DB even when GitHub is down, and the next backlog cycle reconciles the mirror. `_close_issue` now closes **before** commenting: comment-first had a poison window (comment lands, close fails on a 5xx/rate-limit — GitHub calls have no retry) where the bot's own verdict comment would read as human engagement and permanently block every future auto-close of that issue — caught in pre-merge adversarial review; the partial-failure path is now tested including recovery on the next cycle. 6 new tests. The 30-day aging sweep remains as the backstop for issues with no DB row (e.g. the pre-restore era); the normal path is now a decision with a stated reason, not a silence timer.

### Fixed
- **`backlog.max_open_ideas` was a delayed kill switch for the GitHub mirror.** The cap compared against `count_all()` — every idea ever created — but ideas are never deleted (the retention sweep prunes trends and debate sessions only), so at ~40 ideas/day the count would have crossed 800 within ~3 weeks of the 2026-08-05 DB restore and silently stopped all [Idea]/[Plan] issue creation, permanently. It now counts OPEN (scored/pending, i.e. awaiting a triage decision) ideas, matching its name and its documented intent; with triage draining the backlog it becomes the emergency valve it was meant to be.
- Docs-only deploys no longer take a pre-deploy DB snapshot. Nothing restarts on a docs sync and `reset --hard` cannot touch the untracked DB, so the snapshot protected nothing — while each one rotated the 7-slot backup window, meaning a burst of docs merges could churn days of restore points into minutes. Code deploys still snapshot first. Gate mutation-verified.
## [0.6.15] - 2026-08-05

### Fixed
- **Scaffold no longer pushes to origin/main from the production server.** `_git_commit_and_push` ran unconditionally after every generated project — `git add` + `commit` + `git push origin main` on whatever checkout the scheduler runs in. It has only been failing (with warning spam) since /projects/ became gitignored; before that this path is exactly where the server's local "feat: generate production-quality code…" commits on main came from. config.yaml has carried `git.auto_push: false` all along — nothing read it. The scaffold now honors it (default false, fail-closed when config is unreadable, explicit constructor argument wins), and the gate placement itself is pinned by a test.
- **Idea scoring joins structured outputs.** The score parser had the same fenced-JSON fragility as trends, with a worse blast radius: its except-path *invents* a neutral 5.0 score, so a parse failure silently files every idea in the backlog band regardless of quality. The route now attaches `SCORE_RESPONSE_SCHEMA` (grammar-enforced; all four dimensions required) and a 1,024-token output budget; the neutral fallback remains as a transport-error path only.
- **Social-share previews pointed at localhost.** `metadataBase` was never set, so Next.js resolved the relative `og-image.png` against `http://localhost:3000` in production builds — every OG/Twitter card for ao.moss.land carried a localhost image URL (visible in the served HTML). Set to `https://ao.moss.land`.
- Documentation told two lies about the embedding model, now corrected in CLAUDE.md and code comments: no code path calls an embedding API (signal "semantic dedup" is title-token Jaccard, `signals/aggregator.py::_is_semantic_duplicate`), and the production Ollama host does not have `qwen3-embedding:0.6b` pulled. The hierarchy entry stays as an explicitly-labeled reserved slot.

### Added
- **GitHub issue lifecycle — the tracker now circulates instead of only accumulating.** The orchestrator created an issue per idea and per promoted plan but nothing ever closed one: 0.07% closure rate, 2,866 open issues by 2026-06, two manual mass-cleanups since. `GitHubClient` always had `update_issue`/`add_comment`; no scheduled task called them. New `scheduler/issue_lifecycle.py`, run from the backlog cycle (4h), adds the missing half:
  - **Pipeline-linked closes** (`state_reason=completed`): when an idea is promoted and its plan is created, the `[Idea]` issue gets a comment linking the `[Plan]` issue, labels move to `status:planned`+`processed:to-plan`, and it closes — inline at promotion time, with a reconciliation sweep retrying anything GitHub dropped. When a project is generated from a plan (auto ≥ 8.0 or via `POST /plans/{id}/approve`), the `[Plan]` issue closes naming the project. Reconciliation reads DB truth (`ideas.github_issue_id`/`plans.github_issue_id`), so manual API-path promotions are covered too.
  - **Aging sweep** (`state_reason=not_planned`): bot-generated issues older than `backlog.issue_lifecycle.max_age_days` (default 30) with zero comments close automatically. The orchestrator never comments on open issues, so one comment means human interest and exempts the issue; `curated:keep` (new label, added to `Labels`/`ensure_labels_exist`) and `source:trend` are never aged out — the 2026-06 curated keep-set stays pinned.
  - **Archived ideas (score < 4.0) no longer get an issue at all** — dead-on-arrival issues were pure tracker noise; the DB row is the record.
  - Guardrails: closes capped per run (`max_closes_per_run`, default 50), the sweep uses the **list API** because this repo's search index silently omits issues (#36/#43/#60/#668 historically), every close is best-effort (a GitHub failure logs and moves on, never breaking the backlog cycle), and everything is visibility-only — DB rows untouched, closed issues reopenable. Disable via `backlog.issue_lifecycle.enabled: false`. 20 new tests in `tests/test_issue_lifecycle.py` cover the age-out decision matrix, both reconciliation directions against a real in-memory DB, budget enforcement, error counting, PR filtering in `list_issues`, and `state_reason` plumbing.
- **Structured outputs for trend analysis.** Ollama has enforced JSON schemas at the decoding level since v0.5.0 (Dec 2024) — the `format` field constrains sampling so invalid tokens *cannot be emitted* — and the production server (0.32.5) has had the capability all along; the code simply never used it. The provider now accepts `format_schema`, the router plumbs `response_schema` through every Ollama call site (including both fallback paths, where a dropped schema would fail silently), and the trend-analysis call attaches `TrendAnalyzer.TRENDS_RESPONSE_SCHEMA`. E2E on the production box: the first response token is `{`, smart quotes now appear only *inside* string values where they are legal, strict `json.loads` passes with no lenient repair, and content quality holds (700-950-char summaries at the same temperature). The lenient parser stays as defense in depth — schema-valid is not semantically-valid, and a `max_tokens` cut can still truncate the document. A schema-vs-parser consistency test guards that every field the parser reads exists in the schema, so the grammar can never forbid a field the pipeline stores. 7 new tests; the three-hop plumbing (provider payload, router forward, analyzer attach) is mutation-verified hop by hop.

### Fixed
- **Debate idea titles could again be raw JSON fragments** (`[Idea] "Decentralized Oracle Integration (Chainlink)",` — issues #2903/#2906/#2910/#2912 from the 2026-08-05 cycle). When the idea JSON fails to parse (typically a truncated generation), the text fallback scans raw lines for a title. The #2870 noise filter rejected `"key": value` property lines but not **bare string values** — array elements such as tech-stack or roadmap entries — so the first sufficiently long element became the issue title, quotes and trailing comma included. `_is_json_noise_line` now also rejects any line that begins with a straight double quote (curly-quoted “real” titles are unaffected — LLMs use those decoratively, never as JSON delimiters), and the chosen fallback title is defensively stripped of wrapping quotes and trailing commas. 12 new tests in `tests/test_title_extraction.py` pin the exact production shapes, including a truncated-JSON body whose only long lines are array elements.
- **Prompt-echo duplicates.** The divergence prompt's "Good examples" line embedded two complete, Mossland-plausible titles — and gemma3:4b copies them: "GPT-5 Based DeFi Position Auto-Rebalancing Agent Development" was recreated 129× historically and again on 2026-08-05 (#2894/#2895) the first cycle after the DB (and with it the dedup fingerprint history) was rebuilt empty; "Real-time Metaverse Asset Value Tracker" reappeared as #2902. The prompt now teaches the title *pattern* ([specific tech/protocol] + [what it does] + [for whom]) instead of giving copyable titles, and explicitly forbids reusing any title seen in the discussion, background, or instructions.
- **Trend analysis produced 0 trends — every cycle, silently.** Two stacked defects, both confirmed against the live server on 2026-08-05. First: no Ollama request ever sent `num_ctx`, so the shared server loaded gemma3:4b at its own 4096 default; the trends prompt alone is ~3,300 tokens, and generation stopped at exactly `prompt_eval + eval == 4096` with `done_reason="length"` — which the provider then discarded, so nothing was ever logged. Second: the JSON extractor demanded a *closed* ` ```json ` fence (truncation eats the closing fence) and `json.loads` has no tolerance for gemma3's habit of using curly “smart quotes” as string delimiters — observed even in complete, non-truncated responses. Either defect alone discarded the whole response; the numbered-list text fallback then matched nothing, yielding `Saved 0 trends`.
- Fixes, each mutation-verified: every generate/chat/stream call now sends `num_ctx` (default 16384, configurable via `throttling.ollama.num_ctx`); the trend call sets an explicit `max_tokens=4096` output budget; `OllamaResponse` now carries `done_reason` and a `truncated` property, and a truncated generation logs a WARNING with token counts instead of passing silently; parsing is layered — strict fence → balanced-brace slice (string-aware) → lenient re-parse with smart-quote normalization and trailing-comma stripping (repairs run only after strict parsing fails, so well-formed content is never altered) → object-by-object salvage of the `"trends"` array, which recovers the complete leading objects from a truncated tail. An "after-```json-to-end" layer was tried and removed: salvage provably covers it.
- End-to-end verified on the production box before merge: the same live prompt that previously died at 4096 (`eval=798`, reason=`length`, 0 trends) now completes naturally (`eval=1397`, reason=`stop`) and parses into scored trends.
- `tests/test_trend_json_parsing.py` (24 tests) pins both halves: payload options (`num_ctx` always present, configurable; `max_tokens` → `num_predict`), truncation detection and its warning, and a parser gauntlet including the exact production failure shape (prose preamble + fence + smart quotes + truncation). Six mutations — dropping `num_ctx`, dropping `done_reason`, disabling quote normalization, disabling salvage, silencing the warning, removing the analyzer's `max_tokens` — each fail their corresponding tests.
- `scripts/deploy.sh` now picks its dependency installer from what the checkout actually is: `uv sync` when `uv.lock` is present or `.venv/pyvenv.cfg` records a uv-built environment, `pip install -e .` otherwise. Found by inspecting the production box rather than by testing: its `.venv` is uv-managed and contains no `pip` at all, so the original `pip install -e .` would have failed on the one machine this script exists for — and only on commits that touch `pyproject.toml`, which is exactly when a rollback is least welcome. The lockfile is untracked there, so the choice is a property of the machine and not of the commit. Both branches and the uv-sync failure path are covered, and the detection was mutation-verified in both directions (forcing uv on, forcing it off).

### Added
- **Pull-based auto-deploy** (`scripts/deploy.sh` + the opt-in `moss-ao-deploy` PM2 job): the production server now follows `main` on its own, every 5 minutes, instead of a human running `git pull` + `npm run build` + `pm2 restart` by hand. Push-from-CI was not an option and the reason is worth recording: the app server has no public inbound route (it is reachable only inside the Tailscale tailnet, with the public `ao.moss.land` Nginx proxying in from a separate Lightsail box), this repository is public — where a self-hosted runner would let a fork PR execute code on an internal machine — and the account operating it holds `MAINTAIN`, not admin, so registering runners or Actions secrets returns 403. Pulling needs none of that: a public repo fetches anonymously, so the server opens no port, holds no deploy key, and requires no GitHub-side configuration at all. Tailscale stays what it already was — the human admin path — and is not part of the deploy path.
- The deployer only does the work the diff calls for: `pip install -e .` when `pyproject.toml` moved, `npm ci` when the lockfile moved, `npm run build` for any `website/` change (`NEXT_PUBLIC_*` is baked in at build time, so restarting alone would keep serving the old bundle), and a restart of `moss-ao-api` / `moss-ao-web` only. The scheduler jobs are deliberately *not* restarted: signals/trends/debate/backlog/health each spawn a fresh `.venv/bin/python` on every cron tick, so they pick up new code by themselves, and restarting them would only kill work in flight. A docs-only commit therefore restarts nothing.
- Guards, each of which exists because the unguarded version has a specific failure: deploy only commits GitHub Actions reports green (pending defers to the next tick; an unreachable API also defers rather than deploying blind); abort when tracked files were hand-edited on the server, which `git reset --hard` would otherwise discard silently; defer back-end deploys while a debate is running (~30 min) since reinstalling packages under a live import can break it, while front-end-only changes proceed; a stale-tolerant lock so overlapping ticks cannot interleave; a forced DB snapshot before every deploy; and automatic rollback — *including a rebuild*, so the restored commit is served consistently — when the build or the post-deploy health check fails.
- `docs/deployment.md`: install, configuration (`MOSS_AO_AUTO_DEPLOY`, `DEPLOY_*`), day-to-day operation, manual rollback, troubleshooting, and what it would take to move to instant GitHub Actions + Tailscale deploys (tailnet admin for `tag:ci` and an OAuth client, repo admin for secrets) — with the note that even then the workflow should call this same script, so guards and rollback do not fork into two implementations.

### Changed
- `ecosystem.config.js`: removed the `pm2 deploy` block. It had never been runnable — it named a host that does not exist (`server1.moss.land`), the wrong repository (`mossland/` rather than `MosslandOpenDevs/`) and a `requirements.txt` this project does not have — and it could not work in principle, since nothing outside the tailnet can SSH into the app server. Leaving it in place implied a deployment path that did not exist.

### Tests
- Added `tests/test_deploy.py` (29 tests). The deploy script is what stands between `git push` and production, so it is tested by running it: each test builds a throwaway origin/checkout pair and puts stub `pm2`, `npm` and `curl` executables first on `PATH`, so the real script takes its real code paths against fake infrastructure. Covered: the no-op fast path (it runs every 5 minutes — it must stay silent and free), per-path build/restart selection, every guard above, rollback after a failed health check and after a failed build, and the `CRITICAL` case where the rollback itself does not come back healthy.
- The load-bearing test is that untracked server state survives a deploy: `data/orchestrator.db`, `data/backup/`, `.env` and `website/.env.local` all live untracked on the server, and the 2026-07 outage was that DB going missing. `git reset --hard` leaves them alone and `git clean` destroys them, so the invariant is pinned twice — behaviourally (the files are still there afterwards) and statically (`git clean` appears nowhere in the script's code).
- All six ways this can regress were mutation-verified against a copy of the script — adding `git clean`, dropping the dirty-tree guard, dropping the rollback, ignoring a red CI verdict, dropping the busy-scheduler guard, and losing the no-op fast path — and in each case the corresponding test was confirmed to fail.
- Added `tests/test_version_resolution.py` (10 tests) covering the version-resolution *logic* in `__init__.py`, which 0.6.12's `TestVersionReporting` could not distinguish — those tests assert the surfaces (`/health`, `/`, `/openapi.json`) agree with `__version__`, but every one of them still passes if the resolver is changed to consult installed metadata **before** the source tree. That was verified by mutation, and it matters because metadata-first silently reintroduces the drift 0.6.12 fixed: `importlib.metadata` returns the snapshot taken at `pip install` time, so an editable install whose checkout has since been bumped keeps reporting the old version — and `git pull` + `pm2 restart` with no reinstall is the documented deploy flow. Now covered: source-tree-beats-metadata precedence, the metadata fallback for wheel installs, the `0.0.0+unknown` sentinel *and* its warning log, the `[project].name` guard that stops a foreign `pyproject.toml` from being adopted when the package sits in site-packages, and graceful degradation on a malformed / version-less / missing `pyproject.toml` (resolution must degrade, never raise on import). A positive control asserts a synthetic tree with a matching name *is* adopted, so the negative cases cannot pass for the wrong reason.
- Extended the no-hardcoded-literal guard to `__init__.py` as well as `api/main.py`, so re-hardcoding is caught at the commit that introduces it rather than at the next version bump.
- All 10 tests were mutation-verified: each of the 9 ways this logic can regress — including re-hardcoding `__version__` itself, the obvious way to undo the fix — was applied to a copy of the source, and the corresponding test was confirmed to fail.
- The suite is install-shape agnostic, verified against all three: a bare `PYTHONPATH=./src` run, CI's `pip install -e ".[dev]"`, and a non-editable `pip install .`. Under the last one the imported package is the site-packages copy, not the checkout, so `parents[2]` is the venv directory and declining the source tree is *correct*; the one assertion that only makes sense against this checkout skips there with that reason rather than reporting a phantom drift bug.

## [0.6.14] - 2026-08-04

### Documentation
- **README restructured — 375 lines to 266, 38 headings to 16.** The v0.6.13 accuracy pass fixed the facts but kept the shape it found, and adding the six previously-undocumented adapters in the existing one-h3-per-adapter style left `## Signal Sources` as eleven consecutive two-bullet subsections. The file had one heading every 9.9 lines. Nothing verified was removed; the same facts are now carried by two tables.
  - `## Signal Sources`: eleven h3 stubs become one table with a new **Auth** column, so the credential each adapter needs (`TWITTER_BEARER_TOKEN`, `DISCORD_BOT_TOKEN`, `NEYNAR_API_KEY`, or none) is visible at a glance instead of buried in prose. All tracked-entity counts kept.
  - `## Multi-Stage Debate System`: four h3 subsections become one table, and it now states **pool size vs agents per round** in adjacent columns (16/8/10 pools, 8/4/3 per round from `debate.normal.*_agents_per_round`) rather than leaving a reader to reconcile two numbers from different sections.
  - `## Dashboard`, `### PM2 Commands` and `## Development` lose their h3 children, which were mostly one-command fences.
- **The README named twelve agent personas that do not exist.** `Innovator`, `Skeptic`, `Pragmatist`, `Synthesizer`, `Evaluator`, `Prioritizer`, `Risk Assessor` and `Resource Planner` return zero matches in `personas/catalog.py`; the real roster is Frontend/Backend/Blockchain engineers, VCs and accelerator mentors, CPO/Leads/QA/DevRel. The v0.6.13 pass corrected the phase *counts* and never checked the *names*. Both the debate table and the architecture diagram now list the real role families.
- **The architecture diagram was stale and structurally broken.** It drew 5 adapters while the text said 11, and 20 of its 35 English lines (22 of 35 in Korean) were the wrong display width, so the box borders did not line up. Redrawn at exactly 75 display columns on all 27 lines in **both** files, verified programmatically with East-Asian width accounted for, and now naming all 11 adapters.
- Deduplicated the adapter list, which had appeared in four places (Key Features bullet, architecture diagram, Signal Sources, Project Structure tree). The Key Features bullet now links to `#signal-sources` instead of re-listing eleven proper nouns; the Project Structure tree collapses the eleven adapter files to one annotated line.
- Trimmed the `## Related Mossland Projects` bullets, which carried the file's longest line by a wide margin (372 chars against a 257-char runner-up). The `` (`alpha.moss.land`) `` / `` (`signalmap.moss.land`) `` parentheticals restated the href verbatim and appeared nowhere else in either README, and the alpha-mcp reference moves to its own sub-bullet. All four links preserved.
- EN/KO line parity holds: both files are 267 lines with identical heading line numbers.

## [0.6.13] - 2026-08-04

### Fixed
- **Issue bodies no longer break mid-JSON.** `_auto_score_and_save_ideas` built the GitHub issue body from `idea_content[:500]`. Debate output is a fenced ```` ```json ```` object, so that slice cut the block open and every following section — Auto-Score Results, Decision, Context — rendered inside the unclosed code span. **12 still-open issues** are in that state, 7 of them `curated:keep` (#529, #570, #583, #668, #698, #730, #731, #750, #762, #1011, #1252, #2437), verified by scanning every open issue for an odd fence count. The DB `summary`/`summary_ko` columns were truncated the same way; `description` was always intact, so nothing was lost. `_format_idea_summary()` now parses the JSON and lays it out as markdown, falling back to `_truncate_markdown()`, which cuts on a paragraph/line/sentence boundary and closes any fence it would otherwise leave open. Both paths honour the length bound. Existing issue bodies are untouched; backfilling them needs the production DB.
- **Markdown no longer leaks into issue titles.** Titles were cleaned with `title.replace("#", "")`, which left emphasis markers intact — GitHub renders no markdown in titles, so 27 open issues read `[IDEA] **Foo**` with literal asterisks. `_clean_issue_title()` now strips `*`, `` ` `` and `_` and collapses the whitespace left behind, at all four issue-title construction sites. (The 27 existing titles were corrected directly on the tracker.)
- **`status == "archived"` created an off-taxonomy label.** The branch appended the raw string `"archived"` while its two sibling branches used `Labels` constants, so a resumed pipeline would create a stray `archived` label outside the registry. Added `Labels.STATUS_ARCHIVED = "status:archived"` — documented since the beginning, never actually defined — to `ALL_LABELS` and used it.
- **`website/src/lib/version.ts` was still on 0.6.10**, three releases behind, despite its own comment instructing that it be kept in sync. 0.6.11 and 0.6.12 both bumped `pyproject.toml` without it.
- **Restored EN/KO README line parity**, which 0.6.11 broke by one line: an explanatory paragraph landed as 4 lines in English and 3 in Korean. The Korean paragraph is rewrapped to 4 lines with identical content; both files are 375 lines with identical heading positions again.

### Documentation
- **`docs/labels.md` rewritten against the real registry.** It documented three labels that exist nowhere in the code (`status:promoted`, `status:archived`, `source:debate`) and omitted four that are in active use (`processed:to-plan`, `curated:keep`, `rejected`, `reject:plan`). Its "Setting Up Labels" block created the three phantom labels and missed most real ones; it now points at `ao backlog setup`, which is generated from `Labels.ALL_LABELS`.
  - `promote:to-plan` was filed under "Future / Not yet implemented". Its consumer (`find_ideas_to_promote` -> `BacklogOrchestrator.run_cycle`) is fully implemented and last ran on 2026-01-04; what is missing is a scheduler entry, since `run_cycle` is reachable only from `ao backlog run` / `ao backlog process` and no PM2 job calls it. (`moss-ao-backlog` is a different task.)
  - Documented the **two conflicting meanings** of `promote:to-plan`: the docs and issue template call it a human approval gate, while `scheduler/tasks.py` applies it automatically at score >= 7.0. Scheduling the consumer before resolving that would generate every plan twice and remove the human gate. Recorded as a decision for a maintainer, deliberately not resolved here.
  - Recorded why the six `promote:to-plan` issues carry no `status:` label — `find_ideas_to_promote()` queries `[type:idea, promote:to-plan]`, so adding `status:backlog` would double-count them across two queues meant to be exclusive. They are correct as they are.

### Housekeeping (GitHub tracker, no code change)
- Deleted the 9 unused GitHub default labels (`bug`, `documentation`, `duplicate`, `enhancement`, `good first issue`, `help wanted`, `invalid`, `question`, `wontfix`) — all verified at 0 usage across 2,868 issues and every PR. The label set is now exactly the 11 the taxonomy defines.
- Closed #65 and #66 as duplicates: both are backfill artifacts labelled `type:idea` whose bodies are the planning documents for #12 and #10, with titles duplicating ideas #11 and #7. Originals and plans all remain open.
- Collapsed three promotional comments as spam (#583, #1252, #2437). Minimising retains the comment, so the "has a non-bot comment" protection on the 2026-06 keep-set is unaffected — re-verified afterwards.

## [0.6.12] - 2026-08-04

### Fixed
- **Two API routes were permanently unreachable due to registration order.** Starlette/FastAPI matches routes in the order they are registered, so a literal path declared *after* a same-prefix parameterized route can never be reached:
  - `GET /signals/timeline` was registered after `GET /signals/{signal_id}`, so every request bound `signal_id="timeline"` and returned `404 Signal not found`. The System page's signal timeline widget (`website/src/app/system/page.tsx` → `components/visualization/SignalTimeline.tsx`, via `getSignalTimeline()`) had therefore never rendered data.
  - `GET /plans/pending-approval` was registered after `GET /plans/{plan_id}`, breaking the manual plan-approval workflow documented in CLAUDE.md — it returned `404 Plan not found: pending-approval`.

  Both literal routes now precede their parameterized siblings. The handlers themselves are unchanged, and the frontend `SignalTimelineResponse` type already matched the payload the timeline handler emits.
- **`/adapters` omitted `CoingeckoAdapter`**, listing 10 of the 11 adapters that `signals/aggregator.py` actually registers. The adapter is now enumerated, and its `TRACKED_COINS` attribute feeds the shared `sources`/`source_count` contract that the other adapters use.
- **API version strings had drifted three ways**: `FastAPI(version=...)` and `/health` reported `0.5.0`, `/` reported `0.6.0`, and `__init__.py` (which backs `cli --version`) reported `0.3.0` — while `pyproject.toml` declared `0.6.10`. `__version__` now resolves from **the source tree's `pyproject.toml` first**, falling back to installed distribution metadata and then to a logged-warning `0.0.0+unknown`; all three API call sites read from it.
  - Reading installed metadata alone would not have been enough. `importlib.metadata` returns a snapshot taken at `pip install` time, so it goes stale on the very commit that bumps the version. More importantly, every PM2 app in `ecosystem.config.js` launches `.venv/bin/python` with `PYTHONPATH: './src'` — the code being served is the **working tree**, not an installed copy — so a venv without dist-info would have silently published `0.0.0+unknown` on `/health`, `/` and `/openapi.json`. Reading the checkout first keeps the documented deploy flow (`git pull` + `pm2 restart`, CLAUDE.md) accurate with no reinstall step.

### Tests
- Added `tests/test_api.py::TestLiteralRouteOrdering` — asserts `/signals/timeline` and `/plans/pending-approval` return their intended payload *shape and counts* (not the single-resource handler's), that the parameterized siblings still route and still 404 on unknown ids, and a table-wide `test_no_literal_route_is_shadowed` guard that walks every registered route and fails if any literal path is shadowed by an earlier parameterized one — blocking this whole bug class from recurring. The guard compares **HTTP methods as well as paths**: Starlette keeps scanning past a path match whose method does not match, so routes sharing no verb cannot shadow each other and must not be flagged.
- Added `TestVersionReporting` (`/health`, `/`, `/openapi.json` and the package version all agree with `pyproject.toml`) and `TestAdaptersEndpoint` (the `/adapters` listing must equal the aggregator's registered set). `/adapters` calls `health_check()` on all 11 adapters and many of those issue real outbound HTTP, so both tests stub `health_check` to keep the suite hermetic.

## [0.6.11] - 2026-08-04

### Changed
- **One canonical RSS feed list.** Signal collection and trend analysis were reading two different, silently diverging lists: `config.yaml` `trends.feeds` (16 feeds) fed only the trend path (`trends/feeds.py`), while signal collection used 32 feeds hardcoded in `adapters/rss.py` `DEFAULT_FEEDS`, because `signals/aggregator.py` constructs `RSSAdapter()` with no `feeds=` argument. The merged union (35 entries) now lives in a new **top-level `feeds:` section of `config.yaml`**, which both consumers read. Feeds can be added, fixed, or disabled without a code change or redeploy.
  - `RSSAdapter.DEFAULT_FEEDS` is replaced by `RSSAdapter.load_configured_feeds()` plus a 5-feed `FALLBACK_FEEDS` used only when no config can be read (logged as a warning). The legacy `trends.feeds` location is still read as a fallback, with a deprecation warning, so a deployment carrying a locally modified `config.yaml` keeps working.
  - Feed entries accept `enabled: false`, honoured by both consumers at load time so disabled feeds never reach the fetch loop.
  - Merging added 2 live sources that existed only in `config.yaml` (arXiv AI, The Hacker News) and de-duplicated 8 hosts the two lists carried under different URLs — including Hacker News, which both lists had via different hosts (`hnrss.org` mirror vs the official `news.ycombinator.com`; the official one was kept). Where the two disagreed on scope, the topic-specific feed was kept (e.g. TechCrunch AI over TechCrunch all).
- **4 dead feeds disabled rather than deleted**, with the observed failure recorded inline: Chainlink (200 but redirects to an HTML page), Polygon (404), Paradigm (525), a16z Crypto (404). All four were in the hardcoded list and had been fetched — and failing — on every 30-minute signal run. No publisher-provided replacement feed exists; verified 2026-08-04.

### Fixed
- **A malformed `feeds:` section degrades instead of taking down signal collection.** Because `RSSAdapter` is constructed inside `SignalAggregator._default_adapters()`, an `AttributeError` from the feed loader propagated out of `SignalAggregator()` itself — so a `feeds:` written as a flat list or a scalar (a plausible hand-edit of the very file operators are now told to edit) would have stopped **all 11 adapters** from collecting, not just RSS, on every 30-minute cycle. Both consumers now reject a non-mapping `feeds:` with a warning and fall back, matching the loader's documented contract, which already degraded gracefully for an unreadable or syntactically broken config.
- **`custom_feeds` no longer mutates a shared list.** `RSSAdapter.__init__` assigned `self.feeds = feeds or self.DEFAULT_FEEDS` and then appended `custom_feeds` to it, mutating the class-level default (or the caller's list) for the lifetime of the process. The feed list is now copied before appending.

### Documentation
- **CLAUDE.md accuracy pass**, matching the README pass in #1935:
  - Its project-structure tree placed the signal adapters at `signals/adapters/`; the real location is `src/agentic_orchestrator/adapters/`. The tree now shows the actual layout, including the previously undocumented `trends/` package.
  - `rss.py` was described as "RSS 피드 (28개 소스)" — a number that matched neither list.
  - **Persona pool size vs agents-per-round is now stated explicitly** in both CLAUDE.md and the READMEs. `personas/catalog.py` defines pools of 16/8/10 (34 total) while `config.yaml` `debate.normal` runs 8/4/3 per round, `multi_stage.py` `_select_agents_for_round()` drawing a diversity-balanced subset each round. Both numbers are correct; documenting only one made the two documents look contradictory.
- New `## RSS 피드 소스` section in CLAUDE.md documenting the canonical `feeds:` contract, the per-feed keys, and why the split existed.

## [0.6.10] - 2026-07-02

### Fixed
- **`/status` no longer hard-500s when the database is broken** (2026-07 incident: every DB-backed endpoint on ao.moss.land returned 500 while `/health` stayed 200 — the production SQLite file had been lost/emptied, and `system_status()` ran its stat queries *before* any health check, so the prepared `degraded` branch was unreachable). The stat queries now double as the health probe: on failure the endpoint returns 200 with `status="degraded"`, `components.database.status="unhealthy"`, and zeroed stats, preserving the `{ stats: { agents_active, ideas_generated, debates_today } }` contract the moss.land governance widget consumes (MosslandOpenDevs/pixel-agent-lab#1, cause 2).

### Added
- **Startup schema self-heal** (`db/connection.py` `ensure_schema()`): the API (via a FastAPI lifespan hook) and every scheduler CLI command except `backup-db` now run the idempotent `create_tables()` (`CREATE TABLE IF NOT EXISTS`) before serving/working, with a short retry so simultaneously booting PM2 processes cannot fail each other on the boot-time CREATE race. A missing or emptied SQLite file degrades to an empty-but-working database that the signal/debate pipeline repopulates on its own, instead of "no such table" 500s on every DB-backed endpoint until an operator intervenes. `backup-db` is deliberately excluded — a backup command must never mutate the database it snapshots.
- **Rolling local DB backups** (`db/backup.py`): the 5-minute health task now snapshots `data/orchestrator.db` into `data/backup/` (gitignored) at a ~24h cadence, keeping the newest 7. Hardened against every reviewed failure mode:
  - Snapshots use the sqlite3 online-backup API copied **incrementally** (`pages`/`sleep`) so concurrent writers are not starved during a large copy (the production DB does not run WAL), with a 30s busy timeout.
  - Each snapshot is written to a `.tmp` name and **renamed into place only after `PRAGMA quick_check` passes** — an unclean death mid-copy or a corrupt source can never leave a garbage file that gates the interval or occupies a retention slot, and a failed attempt is retried on the next 5-minute tick instead of silently skipping a day.
  - **Regression-aware pruning**: if the history tables (ideas/plans/debate_sessions — the ones the pipeline cannot regenerate) shrank below 50% of the newest existing snapshot, the new snapshot is still written but pruning is suspended with a loud error. Without this, a wiped database auto-refilled by the 30-minute signals task would look "meaningful" again and daily rotation would destroy the last pre-incident backups within `keep` days.
  - Backups are skipped when the database is missing, empty, dataless, or fails the integrity check. Manual trigger: `python -m agentic_orchestrator.scheduler backup-db`.

### Tests
- Added `tests/test_db_resilience.py` (30 tests): /status degradation + widget contract, lifespan self-heal (including a broken-DB startup), snapshot/skip/prune/interval behavior, first-ever-backup paths, partial-copy cleanup + retry-next-tick, integrity-failure discard, regression-aware pruning, `ensure_schema` retry semantics, and scheduler-CLI dispatch guarantees (schema-heal ordering, `backup-db` read-only exclusion, non-zero exit).

### Operator notes
- **Restoring after DB loss**: stop the writers (`pm2 stop moss-ao-signals moss-ao-trends moss-ao-debate moss-ao-backlog`), copy the newest `data/backup/orchestrator-*.db` over `data/orchestrator.db`, then restart. Until a backup exists there is nothing to restore — the pipeline will repopulate an empty database over time.
- Never clean the deploy directory with `git clean -fdx` without excluding the data directory (`git clean -fdx -e data -e .env`); the production database has never been tracked in git.

---

## [0.6.9] - 2026-06-27

### Added
- **Code-generation verification gate** (`project/verifier.py`, `project/repair.py`): generated source is now verified and auto-repaired before it is written to disk and committed. The scaffold runs a per-file pipeline — deterministic repair → verify → (optional) one LLM repair retry that feeds the diagnostics back to the model — across Solidity, Python, and TypeScript/JavaScript.
  - **`CodeVerifier`**: Python via the built-in `compile()` (always available); Solidity via conservative static checks (missing `pragma`, invalid `.length()` calls, truncation detected by brace/paren imbalance) plus optional `solc` for import-free contracts; TS/JS via optional `esbuild` syntax checks. A missing toolchain degrades to a `SKIPPED` result, never a false failure. String/comment contents are never misread thanks to a small Solidity tokenizer.
  - **`CodeRepairer`**: deterministic fixes for the bug classes seen in generator output — adds missing SPDX/`pragma`, rewrites invalid `.length()` to the `.length` property, replaces the removed `now` global with `block.timestamp`, normalizes OpenZeppelin v5 idioms to the pinned v4 (`utils/` → `security/` imports, drops the v5 `Ownable(...)` base call), and injects `@openzeppelin/contracts` into `contracts/package.json` when any contract imports it. Fixes run only outside string literals and comments.
- **`ready_with_warnings` project status**: projects whose code could not be fully repaired are marked `ready_with_warnings` (instead of silently `ready`) and never block delivery. The per-file verification summary is persisted to `Project.extra_metadata["verification"]`, a one-line summary to `generation_log` and `.moss-project.json`, and surfaced in the Projects UI (badge color + a "Code Verification" panel in the project detail modal).

### Fixed
- **LLM-path contracts were missing the Hardhat toolchain**: `generate_smart_contracts_full()` emitted `.sol` files (plus a deploy script and tests that assume Hardhat) but no `contracts/package.json` or `hardhat.config.ts`, so `hardhat compile` could never resolve imports. Both are now emitted, with `@openzeppelin/contracts` pinned.
- **Hardhat templates** (`project/templates.py`, fallback contract in `project/generator.py`): the contracts `package.json` template now declares `@openzeppelin/contracts@^4.9.6`, and the fallback `Main` contract uses the OZ v4 no-arg `Ownable` constructor (it previously mixed v4 import paths with a v5 `Ownable(msg.sender)` call and could not compile against a single OZ version).

### Tests
- Added `tests/test_project_verifier.py`, `tests/test_project_repair.py`, and `tests/test_project_verification_gate.py` (34 new tests) covering the verifier, deterministic repairer, dependency injection, and the scaffold gate's deterministic and LLM-retry paths.

---

## [0.6.8] - 2026-04-30

### Security
- **Removed residual hardcoded Tailscale IP from source files**: `e0a4f4e` had stripped the internal Ollama IP from `ecosystem.config.js`, but the same address remained in `OllamaConfig.base_url`, the `os.getenv("OLLAMA_HOST", ...)` fallback, and a comment in `ollama.py`, plus a comment in `hierarchy.py`. All four references replaced with `localhost`/generic wording so the public repo no longer leaks internal network topology. (commit `8e2c9c2`)

### Fixed
- **Scheduler honors `OLLAMA_HOST` again**: After the security cleanup in `e0a4f4e`, PM2-spawned debate / trends / backlog workers were silently falling back to `http://localhost:11434` and returning HTTP 404 on every model call (the planning phase produced 17-character empty plans as a result). `ecosystem.config.js` now ships an inline `.env` parser that runs before the `env:` blocks are evaluated, so `OLLAMA_HOST` from `.env` is picked up without requiring the operator to export it in the shell first. No new dependency added (intentionally avoided `dotenv` package). (commit `48cf50f`)

### Added
- **`qwen2.5:14b` as the new top-tier local planner**: pulled on the remote Ollama server and registered in `LLMHierarchy.LOCAL_MODELS` with `tier=FREE`. `TASK_MODEL_MAP` now prefers it for `final_plan`, `quality_check`, `technical_review`, `moderation`, and `final_decision`, with `qwen3.5:9b` as the automatic fallback. Older models stay in place for divergence/translation/classification where extra parameters do not help. (commit `a8b3aea`)

### Operator notes
- Set `OLLAMA_HOST=http://<your-ollama-host>:11434` in `.env` (gitignored). Without it, all Ollama-backed work will hit `localhost`.
- `qwen2.5:14b` (~9 GB) must be present on the remote Ollama server. Pull via `curl -X POST $OLLAMA_HOST/api/pull -d '{"name":"qwen2.5:14b"}'`.

---

## [0.6.7] - 2026-04-13

### Security
- **API authentication on mutating endpoints**: `POST /plans/{id}/approve` and `POST /plans/{id}/generate-project` now require an `X-API-Key` header matching the `MOSS_API_KEY` env var. When the key is unset the endpoints fail closed with HTTP 503 (operator must opt in).
- **CORS hardening**: Replaced `allow_origins=["*"] + allow_credentials=True` with a whitelist read from `MOSS_CORS_ORIGINS` (default: `https://ao.moss.land,http://localhost:3000,http://127.0.0.1:3000`). Methods and headers reduced to the set actually used.
- **Server-side proxy for the Generate Project button**: Added `/proxy/plans/[id]/generate-project` and `/proxy/plans/[id]/approve` Next.js route handlers under `website/src/app/proxy/...`. The browser calls the proxy, which injects the API key server-side. The key never reaches the browser.
- **Path traversal & symlink hardening in project generator** (`project/templates.py`, `project/scaffold.py`): LLM-supplied file paths are validated via a new `_safe_relative_path()` helper that rejects `..`, absolute paths, control characters, Windows drive letters, and back-slashes. Each resolved path is re-checked against the project root and parent directories are inspected for symlinks before writing. Project name slugification consolidated into `slugify_project_name()`.
- **`.gitignore` hardening**: Explicitly ignore `data/orchestrator.db`, SQLite WAL/journal/SHM siblings, `data/backup/`, and `data/jobs.json` so they cannot be committed by accident (previously relied on staying untracked).

### Changed
- Pruned 15 expired trend snapshots under `data/trends/2026/01/` (90-day retention policy).
- `.env.example` and `website/.env.local` document the new `MOSS_API_KEY`, `MOSS_CORS_ORIGINS`, and `MOSS_BACKEND_URL` variables.

---

## [0.6.6] - 2026-02-01

### Added
- **Threads Adapter**: New signal adapter for Meta Threads (`threads.py`) — scrapes public profile pages to collect posts from tracked accounts (`@choi.openai`, `@unclejobs.ai`, `@feelfree_ai`) using embedded JSON extraction via httpx (no external library needed)
- Registered Threads adapter in aggregator, API `/adapters` endpoint, and adapter exports

---

## [0.6.5] - 2026-02-01

### Fixed

#### Backend Stability & Performance (System Audit)
- **Ollama Throttle Lock Bottleneck (H3)**: Lock is now released during `asyncio.sleep()` in `_wait_for_throttle`, preventing all coroutines from serializing when multiple agents request LLM simultaneously
- **Debate Timeout (H4)**: Added 45-minute overall timeout (`DEBATE_TIMEOUT_SECONDS`) to prevent infinite-running debates in production mode
- **API Error Response Consistency (H5)**: Replaced dict-based error returns (`{"error": "..."}`) with proper `HTTPException(status_code=404)` for debate detail, idea detail, idea lineage, and plan detail endpoints
- **Duplicate Project Generation (M1)**: Added duplicate check in `_create_project_record()` - returns existing project ID if one already exists with "generating" or "ready" status for the same plan
- **Job State Persistence (M2)**: Project generation job statuses now persist to `data/project_jobs.json` and survive server restarts
- **Plan Detail Missing `title_ko` (M3)**: Added `title_ko` and `final_plan_ko` fields to `/plans/{id}` response
- **Signal Pagination (M5)**: Replaced Python-level slicing with SQL `LIMIT/OFFSET` in `SignalRepository.get_recent()` and added `count_recent_filtered()` for accurate totals
- **Debate Pagination**: Debates endpoint now uses SQL-level pagination via `get_all_sessions()`
- **LLM Fallback Infinite Loop (L2)**: Fallback now wrapped in try/except - raises immediately if fallback also fails
- **Score Default 5.0 (L3)**: Removed arbitrary 5.0 default score when extraction fails; now logs warning and skips instead

### Changed
- **Config test_mode Unified (H2)**: Set `debate.test_mode: false` to match `throttling.test_mode: false` (production mode)
- **print → logger (L1)**: Replaced all `print()` calls with `logger.error()`/`logger.info()` in `ollama.py`, `router.py`, `aggregator.py`

---

## [0.6.4] - 2026-01-25

### Added

#### Dynamic Detail Pages for External Link Access
- **Direct URL Access**: External links now resolve to dedicated detail pages
  - `/signals/{id}` - Signal detail page
  - `/ideas/{id}` - Idea detail page
  - `/plans/{id}` - Plan detail page
  - `/projects/{id}` - Project detail page
- **SEO-Optimized Metadata**: Open Graph and Twitter card support for link sharing
- **New Backend Endpoint**: `GET /signals/{signal_id}` for single signal retrieval
- **Shared Layout Component**: `DetailPageLayout` with navigation, loading/error states
- **Multilingual Support**: Full EN/KO localization for detail pages

---

## [0.6.3] - 2026-01-25

### Added

#### Production-Quality Code Generation
- **Enhanced Plan Parser**: Deep LLM parsing with comprehensive extraction
  - New dataclasses: `DataEntity`, `ExternalService`, `UIComponent`, `SmartContractSpec`
  - `parse_deep_with_llm()` for detailed entity, service, and component extraction
  - External service detection (Twitter API, Coingecko, Etherscan, WebSocket, etc.)
- **Full Project Generator**: Production-ready code instead of scaffolds
  - `generate_full_project()` - Main entry point for high-quality generation
  - Complete FastAPI/Express backend with business logic
  - Complete Next.js/React frontend with all pages and components
  - Solidity smart contracts with Hardhat test framework
  - External service integration layers
  - Database schemas and migrations
  - Docker configuration

#### Priority-Based Project Generation
- **Auto-Generation for High-Priority Plans**: Score >= 8.0
  - Plans auto-approved and project generation triggered
  - Configurable threshold via `config.yaml` (`project.auto_generate.min_score`)
- **Manual Approval for Lower-Priority Plans**: Score < 8.0
  - Plans created with "draft" status
  - Requires manual approval before project generation

#### New API Endpoints for Manual Control
- `POST /plans/{plan_id}/approve` - Manually approve draft plans
  - Option to trigger project generation immediately (`generate_project=true`)
  - Allows users to control which low-scoring plans get developed
- `GET /plans/pending-approval` - List draft plans awaiting manual approval
  - Shows idea scores for decision context

### Changed
- Commit message updated from "scaffold" to "production-quality code"
- Project generation pipeline now produces complete, runnable code

---

## [0.6.2] - 2026-01-25

### Added

#### Pipeline Projects Stage
- **Pipeline Modal Support**: Projects stage now fully supported in pipeline status modal
  - Fetch and display projects with status badges
  - "View All Projects" button navigates to `/projects`
  - Empty state with helpful guidance
- **View Code on GitHub Button**: New prominent button in ProjectDetail modal
  - Links directly to project code directory: `github.com/.../tree/main/projects/{project-name}`
  - Separate from Issue link for clarity

#### Auto-Push to GitHub
- **Automatic Git Commit/Push**: Generated projects are now auto-committed and pushed
  - After scaffold generation, automatically runs `git add`, `git commit`, `git push`
  - Commit message: `feat: auto-generate project scaffold for {project-name}`
  - Push failure doesn't block project creation (warning logged)

### Fixed
- **PipelineDetail Projects Stage**: Fixed modal showing only "#" text when clicking Projects
  - Added `projects` stageId handling in data fetch
  - Added proper description, empty state emoji, and navigation

---

## [0.6.1] - 2026-01-25

### Added

#### Projects UI Integration
- **Projects Page**: New `/projects` page with status filtering (all/ready/generating/error)
  - Tech stack badges (frontend/backend/blockchain)
  - Directory path display
  - Files generated count
  - Click to open project detail modal
- **Dashboard Integration**: "Recent Projects" section showing latest 5 projects
  - Direct link to `/projects` page
  - Status indicators and tech stack display
- **Ideas Page Projects Tab**: Projects section added to Ideas page for quick access

### Fixed
- **API Client Timeout**: Increased timeout from 3s to 10s to handle network latency
  - Resolves "Using mock stats/pipeline due to API error" warnings
  - Prevents premature request abortion on slower connections
- **Projects Table Creation**: Fixed 500 error on `/projects` endpoint
  - Created missing `projects` table in database
  - Table now auto-created with other models

### Technical
- Added `ProjectsSection` component for reusable project list display
- Updated `ApiClient` with 10-second timeout (AbortController)
- Database migrations ensure `projects` table exists

---

## [0.6.0] "Project Generator" - 2026-01-25

### Added

#### Plan → Project Automatic Generation
- **Project Scaffold Module**: New `project/` package for automatic project generation from approved Plans
  - `parser.py` - Parses Plan markdown into structured data (TechStack, APIEndpoint, ProjectTask)
  - `templates.py` - Tech stack templates (Next.js, React, Vue, FastAPI, Express, Hardhat, Anchor)
  - `generator.py` - LLM-based code generation with task-specific model routing
  - `scaffold.py` - Orchestrates the full project generation pipeline
- **Task-Specific LLM Models**: Different models for different tasks
  - `glm-4.7-flash` - Fast plan parsing and structure extraction
  - `qwen2.5:32b` - Main code generation (components, APIs, models)
  - `llama3.3:70b` - Complex architecture design
  - `phi4:14b` - Simple tasks and fallback
- **Hybrid Trigger System**:
  - **Auto-generation**: Plans with score ≥ 8.0 automatically generate projects
  - **Manual button**: Lower-scored plans can trigger generation via UI
- **Database Schema**: Added `projects` table
  - `plan_id`, `name`, `directory_path`, `tech_stack` (JSON), `status`, `files_generated`
- **Project Repository**: Full CRUD operations for projects

#### New API Endpoints
- `POST /plans/{plan_id}/generate-project` - Trigger async project generation
- `GET /plans/{plan_id}/project` - Get project for a specific plan
- `GET /projects` - List all generated projects
- `GET /projects/{project_id}` - Project details
- `GET /jobs/{job_id}` - Check async job status

#### Frontend Updates
- **Generate Project Button**: Added to `PlanDetail.tsx` for approved plans
- **Project Status Display**: Shows generating spinner, ready state with tech stack badges, error state with retry
- **Job Polling**: Automatic status polling during generation
- **API Client Methods**: `generateProject()`, `getProjects()`, `getProjectDetail()`, `getJobStatus()`, `getPlanProject()`

### Changed
- Scheduler now integrates project auto-generation after debate completion
- Plan creation now properly saves `final_plan` and `final_plan_ko` content
- Pipeline flow extended: Ideas → Plans → Projects (for score ≥ 8.0)

### Configuration
New `project` section in `config.yaml`:
```yaml
project:
  auto_generate:
    enabled: true
    min_score: 8.0
    max_concurrent: 1
  llm:
    parsing: "glm-4.7-flash"
    code_generation: "qwen2.5:32b"
    architecture: "llama3.3:70b"
    fallback: "phi4:14b"
  output_dir: "projects"
```

### Technical
- Added `ProjectScaffold`, `ProjectCodeGenerator`, `PlanParser`, `TemplateManager` classes
- Added `Project` model and `ProjectRepository` to database layer
- Added `_auto_generate_project()` and `_load_project_config()` to scheduler
- Modified `_auto_score_and_save_ideas()` to pass `final_plan_content` for project generation
- Added `ApiProject`, `GenerateProjectResponse`, `ProjectJobStatus` TypeScript types

---

## [0.5.1] "Bilingual" - 2026-01-24

### Added

#### Bilingual Content Support (EN/KO)
- **Bidirectional Translation**: ContentTranslator now detects source language and translates accordingly
  - Korean content → English (main field) + Korean (`*_ko` field)
  - English content → English (main field) + Korean translation (`*_ko` field)
- **Database Schema**: Added Korean fields to Ideas and Plans
  - `Idea`: `title_ko`, `summary_ko`, `description_ko`
  - `Plan`: `title_ko`, `final_plan_ko`
- **Frontend Localization**: UI respects EN/KO toggle for all content display
  - Ideas list, detail modal
  - Plans list, detail modal
  - Trends list, detail modal
- **Migration Script**: `migrate_bilingual.py` to backfill existing data with translations
- **IdeaContent Component**: Structured JSON idea display with sections:
  - Core Analysis with colored borders
  - Opportunity/Risk grid with visual indicators
  - Proposal with feature lists and tech stack badges
  - Roadmap timeline
  - KPIs with target metrics

### Fixed
- **TrendHeatmap Size**: Reduced cell height from `aspect-square` to `h-6` for better fit
- **AdapterDetailModal**: Fixed empty modal on first open - now auto-selects first adapter
- **Trend Analysis**: Changed LLM prompt to generate English-only content (Korean via translation)
- **Pipeline Modal**: Fixed VIEW ALL button for signals and trends stages
- **Date Locale Display**: Fixed dates showing Korean format in EN locale
  - Updated `date.ts` with `toBrowserLocale()` helper (en→en-US, ko→ko-KR)
  - Default locale changed from 'ko-KR' to 'en'
  - All date formatting functions now respect user locale
- **Debate JSON Content**: Fixed raw JSON displaying in debate modals
  - Added `extractReadableContent()` helper to parse JSON and extract readable fields
  - Applied to LiveDebateViewer, DebateConversation, DebateTimeline components
- **Markdown Rendering**: Added markdown support in debate messages
  - Created `MarkdownContent` component using `marked` library
  - `**bold**` renders as cyan text, `*italic*` as purple
  - Styled lists, code blocks, headers, blockquotes

### Technical
- Added `ContentTranslator` class with `ensure_bilingual()`, `translate_to_english()`, `translate_to_korean()` methods
- Added `_detect_language()` helper for Korean/English detection
- Updated `_auto_score_and_save_ideas()` to use bilingual translation
- Added `getLocalizedText()` helper to frontend components
- Added `IdeaContent.tsx` component for structured JSON parsing and display
- Disabled signal translation for performance (signals are English-only)

---

## [0.5.0] - 2026-01-24

### Added

#### Enhanced Creativity Framework (Phase 1)
- **SCAMPER Creativity Prompts**: Divergence phase now uses structured SCAMPER techniques
  - Round 1: Substitute & Combine (replace components, merge concepts)
  - Round 2: Adapt & Modify (cross-industry inspiration, scale changes)
  - Round 3: Put to Other Use, Eliminate & Reverse (paradox thinking)
- **Lateral Thinking Prompts**: Alternating creativity techniques per round
  - Blue Sky Thinking (constraint-free imagination)
  - Paradox Approach (reverse problem solving)
  - Cross-Domain Innovation (industry pattern borrowing)
- **Higher Temperature**: Divergence temperature increased to 0.95 (from 0.9) for more creative outputs

#### Coingecko Market Adapter
- **Trending Coins**: Real-time search trend detection
- **Top Movers**: Top 5 gainers and losers (24h, >10% change threshold)
- **Volume Spikes**: Unusual trading activity detection (volume >50% of market cap)
- **Global Market Stats**: Total market cap changes, BTC dominance alerts
- **Tracked Coins**: 16 specific coins including MOC (Mossland)

#### Signal Time Decay
- **Freshness Weighting**: Signal scores now decay based on age
  - 0-1 hours: 100% weight
  - 1-6 hours: 90% weight
  - 6-12 hours: 80% weight
  - 12-24 hours: 60% weight
  - 24-48 hours: 40% weight
  - 48+ hours: 20% weight
- **Decay Logging**: Debug info shows decay distribution per analysis cycle

#### Dashboard UX Improvements
- **Skeleton Loaders**: Trends page and Ideas page now show proper loading skeletons
  - Trend cards with score, title, keywords placeholders
  - Pipeline view with stage indicators
  - List items with badge and content placeholders

### Changed
- Signal aggregator now includes Coingecko adapter by default
- Trend analysis applies time decay before processing signals

### Technical
- Added `SCAMPER_TECHNIQUES` and `LATERAL_THINKING` dictionaries to `DebateProtocol`
- Added `get_creativity_technique()` method to `DebateProtocol`
- Added `CoingeckoAdapter` class with trending, movers, global stats, tracked coins methods
- Added `_calculate_time_decay()` and `_apply_time_decay_to_signals()` functions to scheduler
- Added `TrendSkeleton`, `PipelineSkeleton`, `ListItemSkeleton`, `ListSkeleton` React components

---

## [0.4.2] - 2026-01-24

### Added

#### Idea Creativity & Diversity Improvements
- **Diversity-Aware Agent Selection**: Personality-axis balanced selection ensures diverse agent types in each debate round
- **Challenger Role Guarantee**: Each round now includes at least one challenger-type agent to prevent groupthink
- **Idea Similarity Feedback**: Agents receive Jaccard similarity scores and differentiation hints when generating ideas
- **Enhanced Novelty Weight**: Convergence phase now weights novelty at 30% (up from 20%) as the most important criterion

#### Signal Quality Improvements
- **Content Validation Layer**: Filters signals by minimum length, language (Korean/English), and spam patterns
- **Semantic Duplicate Removal**: Jaccard similarity-based deduplication removes semantically similar content from different sources
- **Engagement Thresholds**: Social adapters now filter low-engagement posts (Reddit: 10+ score, 3+ comments; Farcaster: 3+ likes or 1+ recast)
- **Sentiment Analysis**: Keyword-based sentiment detection (positive/negative/neutral) integrated into signal scoring

### Changed
- Signal deduplication now uses 3-phase approach: hash dedup → content validation → semantic dedup
- Convergence evaluation criteria restructured with explicit weighted scoring formula
- Twitter API search now filters tweets by engagement metrics

### Technical
- Added `_select_agents_with_diversity()`, `_ensure_challenger_presence()` methods to `MultiStageDebate`
- Added `_calculate_idea_similarity()`, `_get_similarity_feedback()` methods for differentiation hints
- Added `_validate_signal_content()`, `_is_semantic_duplicate()` methods to `SignalAggregator`
- Added `_analyze_sentiment()`, `_score_sentiment()` methods to `SignalScorer`
- Added `_meets_engagement_threshold()` methods to social adapters

---

## [0.4.1] - 2026-01-24

### Added

#### Expanded Signal Adapters (9 Adapters Total)
- **Twitter/X Adapter**: Nitter RSS pool with 10 instances, 20+ tracked accounts
- **Discord Adapter**: Bot API and webhook support, 7 tracked servers
- **Lens Protocol Adapter**: GraphQL API, 10 tracked profiles
- **Farcaster Adapter**: Neynar API, 10 tracked users and channels
- **OnChain Enhancements**: DEX volume, whale alerts, stablecoin flows via DefiLlama

#### Idea Quality Improvements
- **JSON Output Format**: Structured LLM responses for better parsing
- **Content Validation**: Required sections with minimum character counts
- **Title Quality Scoring**: 0-10 scale based on length, tech keywords, Mossland relevance

#### Dashboard UX Improvements
- **Adapter Detail Modal**: Click signals.conf to view detailed adapter info with health status
- **Skeleton Loading**: Activity feed now shows skeleton animation while loading
- **Real Activity Data**: `/activity` API returns actual DB data instead of mock timestamps

#### New API Endpoints
- `GET /adapters` - List all signal adapters with status, sources, and health info

### Changed
- Activity feed no longer uses mock data; displays real timestamps (HH:MM:SS format)
- Dashboard loads activity data with skeleton loading state

### Technical
- Added `AdapterInfo` type and `fetchAdapters()` API client method
- Added `isLoading` prop to `ActivityFeed` component

---

## [0.4.0] "Signal Storm" - 2026-01-22

### Added

#### Multi-Stage Debate System (34 Agents)
- **3 Debate Phases**: Divergence (12 agents) → Convergence (12 agents) → Planning (10 agents)
- **4-Axis Personality System**: Creativity, Analytical, Risk Tolerance, Collaboration (0-10 scale)
- **Debate Protocol**: `debate/protocol.py` - phases, message types, configuration
- **Multi-Stage Orchestration**: `debate/multi_stage.py` - complete debate flow management

#### Diverse Signal Sources (5 Adapters)
- **RSS Adapter**: 17 feeds across AI, Crypto, Finance, Security, Dev categories
- **GitHub Events Adapter**: Repository activity, trending projects, issue/PR analysis
- **On-Chain Adapter**: MOC token transactions, smart contract events, DeFi metrics
- **Social Media Adapter**: X (Twitter) mentions, community sentiment analysis
- **News API Adapter**: Real-time news aggregation, keyword-based filtering

#### Hybrid LLM Router
- **Local Models**: Ollama integration (Qwen 32B, Llama 3, Mistral)
- **Cloud APIs**: Claude, GPT-4, Gemini fallback
- **Intelligent Routing**: Automatic fallback between local and cloud
- **Budget Management**: Cost tracking and limits

#### PM2 Process Management
- **6 Services**: signals (30min), debate (6hr), backlog (daily), web, api, health (5min)
- **Scheduler Module**: `scheduler/tasks.py` - async task implementations
- **CLI Entry Point**: `scheduler/__main__.py` - command line interface
- **Ecosystem Config**: `ecosystem.config.js` - PM2 configuration

#### FastAPI Backend
- **REST API**: `/health`, `/status`, `/signals`, `/debates`, `/agents`, `/docs`
- **API Module**: `api/main.py` - FastAPI application
- **Port 3001**: Separate from web dashboard

#### CLI-Style Web Interface
- **Retro Terminal Theme**: JetBrains Mono font, scanlines, glow effects
- **Terminal Components**: `TerminalWindow.tsx`, status indicators
- **Agents Page**: `/agents` - displays all 34 agent personas
- **Mobile Responsive**: Adapted for all screen sizes

### Changed

- Dashboard redesigned with CLI/terminal aesthetic
- Navigation updated with `$` prompt style
- Footer updated with version "Signal Storm"
- Replaced GitHub Actions scheduling with PM2

### Removed

- `.github/workflows/backlog.yml` - replaced by PM2 moss-ao-backlog
- `.github/workflows/orchestrator.yml` - replaced by PM2 moss-ao-debate

### Technical Details

- Python 3.12 required for API server
- Virtual environment setup: `.venv/`
- Service names prefixed with `moss-ao-` to avoid conflicts

## [0.4.0] - 2026-01-04

### Added

#### Multi-Agent Debate System for PLAN Generation
- **4 Debate Roles**: Founder, VC (a16z/Sequoia level), Accelerator (YC/Techstars level), Founder Friend
- **3 AI Providers**: Claude, ChatGPT, Gemini rotate roles each round for diverse perspectives
- **Role Rotation**: Each round assigns different AI to different roles
- **Early Termination**: Debate ends when founder judges "Sufficiently Improved" or max 5 rounds
- **Discussion Records**: Full debate history saved as collapsible GitHub comments

#### Debate Module (`src/agentic_orchestrator/debate/`)
- `roles.py` - Role definitions with bilingual prompts (English + Korean)
- `moderator.py` - Round rotation matrix and termination logic
- `debate_session.py` - Full debate session orchestration
- `discussion_record.py` - GitHub comment formatting

#### Plan Rejection Workflow
- **`reject:plan` Label**: Reject a PLAN and regenerate from original idea
- **`ao backlog reject <plan_number>`**: CLI command to reject plans
- **Automatic Reset**: Rejected plan closes, original idea gets `promote:to-plan` restored

#### Bilingual Support
- All debate prompts in English with Korean translation request
- Discussion records display in "English / 한국어" format
- Plan extraction uses `[PLAN_START]`/`[PLAN_END]` markers for reliability

### Changed

- PlanGenerator now uses multi-agent debate when all 3 providers available
- Falls back to single-agent generation if providers unavailable
- Rejection processing runs before promotion processing in `run_cycle()`
- `_find_existing_plan_for_idea()` only searches open issues (ignores closed/rejected)

### Configuration

New `debate` section in `config.yaml`:
```yaml
debate:
  enabled: true
  max_rounds: 5
  min_rounds: 1
  require_all_approval: false
```

## [0.3.0] - 2026-01-04

### Added

#### Trend-Based Idea Generation
- **RSS Feed Integration**: Fetches articles from 17 RSS feeds across 5 categories (AI, Crypto, Finance, Security, Dev)
- **Trend Analysis**: Uses Claude to identify trending topics from news articles
- **Multi-Period Analysis**: Analyzes trends over 24 hours, 1 week, and 1 month periods
- **Trend-Based Ideas**: Generates Web3 micro-service ideas based on current trends
- **Trend Storage**: Stores trend analysis results as Markdown files with YAML frontmatter

#### New Trends Module
- `FeedFetcher` - RSS/Atom feed parsing with feedparser
- `TrendAnalyzer` - LLM-based trend extraction using Claude
- `TrendStorage` - Markdown file storage in `data/trends/YYYY/MM/`
- `TrendBasedIdeaGenerator` - Generates ideas from trending topics

#### New Labels
- `source:trend` - Tags ideas generated from trend analysis

#### New CLI Commands
- `ao backlog analyze-trends` - Fetch and analyze RSS feeds
- `ao backlog generate-trends` - Generate trend-based ideas
- `ao backlog trends-status` - Show trend analysis history

#### Updated CLI
- `ao backlog run` now supports `--trend-ideas` and `--analyze-trends` options
- `ao backlog status` shows trend-based idea count

#### GitHub Actions
- Schedule changed to 8 AM KST (23:00 UTC) daily
- New `run-with-trends` command (default daily run)
- Added `generate-trends`, `analyze-trends`, `trends-status` commands

### Changed

- Default daily run: 1 traditional idea + 2 trend-based ideas with trend analysis
- Trend data stored in `data/trends/` directory (90-day retention)

### Configuration

New `trends` section in `config.yaml`:
```yaml
trends:
  ideas:
    traditional_count: 1
    trend_based_count: 2
  periods: [24h, 1w, 1m]
  storage:
    directory: data/trends
    retention_days: 90
  feeds:
    ai: [OpenAI News, Google Blog, arXiv AI, TechCrunch, Hacker News]
    crypto: [CoinDesk, Cointelegraph, Decrypt, The Defiant, CryptoSlate]
    finance: [CNBC Finance]
    security: [The Hacker News, Krebs on Security]
    dev: [The Verge, Ars Technica, Stack Overflow Blog]
```

### Dependencies

- Added `feedparser>=6.0.0` for RSS/Atom parsing

## [0.2.1] - 2025-01-04

### Added

#### Stability Improvements
- **Idempotency Protection**: Prevents duplicate plan/dev creation by checking labels and existing artifacts
- **Lock Timeout Mechanism**: Detects and removes stale locks from crashed processes
- **Environment Validation**: Early validation of required environment variables with helpful error messages
- **Partial Failure Rollback**: Automatically closes plan issues if subsequent operations fail

#### New Tests
- 22 new tests for v0.2.1 features (idempotency, lock timeout, environment validation, rollback)
- Total test count increased from 83 to 105

### Changed

- Lock file now includes PID and timestamp for stale lock detection
- Config.get() now properly supports nested key lookups with defaults
- CLI commands validate environment before execution

### Technical Details

- Lock timeout defaults to 300 seconds (configurable via config.yaml)
- Process liveness check using signal 0
- Rollback adds `rollback:failed` label to closed issues

## [0.2.0] - 2025-01-03

### Added

#### Backlog-Based Workflow
- **GitHub Issues as UI/DB**: Ideas and plans are now stored as GitHub Issues
- **Human-in-the-Loop**: Label-based promotion system for stage transitions
- **GitHubClient**: Full GitHub API integration for Issues and Labels
- **BacklogOrchestrator**: New orchestrator for backlog-based workflow

#### Promotion System
- `promote:to-plan` label for promoting ideas to planning stage
- `promote:to-dev` label for promoting plans to development stage
- `processed:to-plan` and `processed:to-dev` labels for tracking
- Automatic label management after processing

#### New CLI Commands
- `ao backlog run`: Run full orchestration cycle
- `ao backlog generate`: Generate new idea issues
- `ao backlog process`: Process pending promotions
- `ao backlog status`: Show backlog status
- `ao backlog setup`: Set up required labels in repository

#### GitHub Integration
- Issue templates for ideas (`idea.yml`) and plans (`plan.yml`)
- Scheduled workflow (`backlog.yml`) for automated execution
- Labels documentation (`docs/labels.md`)

#### Concurrency Control
- File-based locking to prevent simultaneous runs
- Duplicate prevention via processed labels
- Safe for cron/scheduled execution

### Changed

- Workflow model changed from auto-progression to human-guided
- README.md rewritten for backlog-based workflow
- Updated `.env.example` with GitHub configuration variables

### Technical Details

- Uses `httpx` for async-capable HTTP client
- 83 unit tests passing
- Full dry-run support for testing

## [0.1.0] - 2025-01-03

### Added

#### Core Orchestrator
- State machine with stages: IDEATION → PLANNING_DRAFT → PLANNING_REVIEW → DEV → QA → DONE
- YAML-based state persistence (`.agent/state.yaml`)
- Iteration tracking with configurable limits for planning and development cycles
- Quality metrics tracking (review scores, test results)

#### LLM Provider Adapters
- **Claude Provider**: Supports both CLI mode (Claude Code) and API mode
- **OpenAI Provider**: GPT models for independent review (default: gpt-5.2-chat-latest)
- **Gemini Provider**: Fast agentic tasks (default: gemini-3-flash-preview)
- Automatic retry with exponential backoff for rate limits
- Fallback model support for all providers
- Quota exhaustion detection with proper error handling

#### Stage Handlers
- **Ideation**: Generates Web3 service ideas for Mossland ecosystem
- **Planning Draft**: Creates PRD, Architecture, Tasks, Acceptance Criteria
- **Planning Review**: External review using OpenAI/Gemini
- **Development**: Implements features using Claude Code
- **Quality Assurance**: Runs tests, code review, security checks
- **Done**: Creates completion report

#### CLI Commands
- `ao init`: Initialize new project
- `ao step`: Execute single pipeline step
- `ao loop`: Run in continuous mode with guardrails
- `ao status`: Show current status (supports --json)
- `ao resume`: Resume from paused state
- `ao reset`: Reset orchestrator state
- `ao push`: Push changes to remote

#### Error Handling
- Rate limit detection with automatic wait-and-retry
- Quota exhaustion alerts (`alerts/quota.md`)
- Sensitive data masking in logs and commits
- Maximum retry limits to prevent infinite loops

#### Infrastructure
- Prompt templates for all stages
- GitHub Actions CI workflow (test, lint)
- GitHub Actions orchestrator workflow (scheduled/manual)
- Comprehensive unit tests

### Configuration
- Environment variables via `.env`
- YAML configuration (`config.yaml`)
- Dry-run mode for testing
- Pinned model versions for reproducibility

## [Unreleased]

### Planned
- Enhanced smart contract development support
- Multi-project orchestration
- Web dashboard for monitoring
- Slack/Discord notifications
- Cost tracking and budget limits

---

Authoring: **AI-assisted · human-reviewed** (the December 2026 entry on paid generation) · [AI-Generated Content Labelling Policy v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)
