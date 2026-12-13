# Mossland Agentic Orchestrator

<!-- opendevs-badges:start -->
[![Lifecycle: Lab](https://img.shields.io/badge/Lifecycle-Lab-eab308?style=flat)](https://links.moss.land/ecosystem-registry.json)
[![CI](https://github.com/MosslandOpenDevs/agentic-orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/MosslandOpenDevs/agentic-orchestrator/actions/workflows/ci.yml)
[![Website: ao.moss.land](https://img.shields.io/badge/Website-ao.moss.land-2563eb?style=flat)](https://ao.moss.land/)
[![License: MIT](https://img.shields.io/badge/License-MIT-64748b?style=flat)](https://github.com/MosslandOpenDevs/agentic-orchestrator/blob/main/LICENSE)
<!-- opendevs-badges:end -->

> **Status of this repository:** **`Lifecycle: Lab`** (실험, best-effort) — per [MIP-1](https://agora.moss.land/proposals/6a85129f8be190cf5d2ebcc1), ratified 2026-09-02, and the [links.moss.land registry](https://links.moss.land/ecosystem-registry.json) entry `ao`. May change or stop without notice.

[한국어](README.ko.md) | **English**

An autonomous multi-agent orchestration system for discovering, planning, and implementing micro Web3 services for the Mossland ecosystem.

**Version**: v0.6.19

## Key Features

- **Multi-Stage Debate**: 34 AI agents with diverse personas debate through 3 phases (Divergence → Convergence → Planning)
- **[Diverse Signal Sources](#signal-sources)**: 12 adapters across RSS, GitHub, on-chain, social, news, market data, and SignalMap's canonical narrative store
- **Hybrid LLM Routing**: local Ollama models, plus opt-in paid API tiers for the debate and the second-pass promotion review
- **Human-in-the-Loop**: plans below the auto-approval score are saved as drafts and wait for a person to approve them (`POST /plans/{id}/approve`)
- **PM2 Scheduling**: Automated task scheduling with PM2 (signals, trends, debates, backlog, health checks)
- **CLI-Style Dashboard**: Retro terminal-themed web interface at https://ao.moss.land
- **REST API**: FastAPI backend for programmatic access
- **DB Resilience**: a lost or emptied SQLite file degrades gracefully instead of taking every endpoint down — startup schema self-heal, `/status` degradation, and integrity-checked rolling backups (~daily, 7 kept, regression-aware retention)
- **Self-Deploying**: production follows `main` on its own — a 5-minute pull loop gated on green CI, with pre-deploy DB snapshots and automatic rollback ([Deployment](#deployment))
- **Structured LLM Output**: trend analysis and idea scoring enforce JSON schemas at decode time (Ollama `format`), with truncation detection and salvage parsing behind them

## Dashboard

A Next.js CLI-style dashboard for monitoring the orchestrator in real time, live at **https://ao.moss.land**. To run it locally: `cd website && npm ci && npm run dev`, then open http://localhost:3000.

| Page | Description |
|------|-------------|
| `/` | Dashboard with pipeline, activity feed, and statistics |
| `/trends` | Trend analysis results from signal sources |
| `/backlog` | Ideas and plans backlog |
| `/system` | System architecture and multi-agent debate visualization |
| `/agents` | 34 AI agent personas across 3 debate phases |

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│  SIGNAL COLLECTION - 12 adapters                                        │
│  RSS, GitHub Events, On-Chain, Social, News API, Twitter/X,             │
│  Discord, Lens, Farcaster, Coingecko, Threads, SignalMap                │
│                                    │                                    │
│                                    ▼                                    │
│                        ┌───────────────────────┐                        │
│                        │  Signal Aggregator    │                        │
│                        │  + Scorer             │                        │
│                        └───────────┬───────────┘                        │
├────────────────────────────────────┼────────────────────────────────────┤
│                                    ▼                                    │
│                     MULTI-STAGE DEBATE (34 agents)                      │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ Phase 1: DIVERGENCE   (16)  Engineers, Designers, PMs, Marketers  │  │
│  │ Phase 2: CONVERGENCE   (8)  VCs, Mentors, Founders, Experts       │  │
│  │ Phase 3: PLANNING     (10)  CPO, PMs, Leads, UX, QA, DevRel       │  │
│  └───────────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────────┤
│                   LLM ROUTER (Ollama-only by default)                   │
│  ┌─────────────────────────────┐    ┌────────────────────────────────┐  │
│  │ Local (Ollama)              │    │ Paid tiers (opt-in via flag)   │  │
│  │ - gemma3:4b (other tasks)   │    │ - debate, review: gpt-5.4-mini │  │
│  │ - JSON schemas enforced     │    │ Disabled when                  │  │
│  │   at decode time (format)   │    │ MOSS_LOCAL_LLM_ONLY=true       │  │
│  └─────────────────────────────┘    └────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

## Quick Start

### 1. Installation

```bash
# Clone and install
git clone https://github.com/MosslandOpenDevs/agentic-orchestrator.git
cd agentic-orchestrator

# Create Python virtual environment (Python 3.12 or newer required)
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e .

# Configure environment
cp .env.example .env
# Edit .env with your API keys
```

### 2. Start Services with PM2

```bash
# Install PM2 globally
npm install -g pm2

# Build the dashboard first (moss-ao-web runs `next start`, which needs a build)
cd website && npm ci && npm run build && cd ..

# Start all services
pm2 start ecosystem.config.js

# Or start specific services
pm2 start ecosystem.config.js --only moss-ao-web
pm2 start ecosystem.config.js --only moss-ao-api
```

Once PM2 is up, the dashboard is at http://localhost:3000 and the API reference at http://localhost:3001/docs.

## PM2 Services

| Service | Schedule | Description |
|---------|----------|-------------|
| `moss-ao-signals` | Every 30 min | Collect signals from all adapters |
| `moss-ao-trends` | Every 2 hours | Analyze signals into trends (local LLM) |
| `moss-ao-debate` | Every 6 hours | Run multi-stage AI debate |
| `moss-ao-backlog` | Every 4 hours | Process pending backlog items |
| `moss-ao-web` | Always on | Next.js dashboard (port 3000) |
| `moss-ao-api` | Always on | FastAPI backend (port 3001) |
| `moss-ao-health` | Every 5 min | Health monitoring + rolling DB backup (~daily) |
| `moss-ao-deploy` | Every 5 min | Pull-based auto-deploy, opt-in ([docs/deployment.md](docs/deployment.md)) |

```bash
pm2 status                  # all services
pm2 logs moss-ao-api        # tail one service
pm2 restart moss-ao-web     # restart one service
pm2 stop all                # stop everything
pm2 monit                   # resource monitor
```

## Deployment

Production deploys itself: the opt-in `moss-ao-deploy` job fetches `main` every
5 minutes and acts only when it moved — deploying commits GitHub Actions has
passed, after a DB snapshot, building only what the diff touches, and rolling
back (rebuild included) if the post-deploy health check fails. `git clean` is
never used, so untracked server state (`data/orchestrator.db`, `.env`) survives
every deploy. Back-end deploys wait while a debate is running; docs-only
commits restart nothing.

```bash
bash scripts/deploy.sh --check   # dry run: report what would happen
bash scripts/deploy.sh           # deploy now, without waiting for the next tick
```

Deploys are deliberately conservative about what counts as a green light: a
commit with no CI checks reported yet, or whose checks all skipped, defers to
the next tick rather than shipping unverified; a failed pre-deploy DB snapshot
refuses outright rather than deploying with no way back; and if the API is up
but failing readiness (a database problem), the deploy defers instead of
restarting and rolling back every five minutes for the length of the outage.

Setup, configuration, and troubleshooting: [docs/deployment.md](docs/deployment.md).

## Database Backup and Restore

The database is a single SQLite file that is deliberately never in git, so
`data/backup/` holds rolling snapshots — one roughly every 24 hours, newest
seven kept, taken by the health check and forced before every code deploy.

Restore with the command, not by copying files:

```bash
python -m agentic_orchestrator.scheduler restore-db --list   # what is available
python -m agentic_orchestrator.scheduler restore-db          # newest, or --from PATH
```

It validates the snapshot, refuses while another process is writing, keeps the
database it replaces (so the restore is itself reversible), and removes the WAL
sidecars before swapping the file in.

> **Do not `cp` a snapshot over `data/orchestrator.db`.** The database runs in
> WAL mode. If the writer did not exit cleanly — a crash or an OOM kill, which
> is the situation you are in when you reach for a backup — `orchestrator.db-wal`
> survives, and SQLite replays it on top of whatever you just copied in. The
> restore silently does not happen and `PRAGMA integrity_check` still reports
> `ok`. `tests/test_restore.py::TestTheHazard` reproduces exactly that.

## API Endpoints

The FastAPI backend provides REST API access:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Liveness — the process is up (does not touch the database) |
| `/ready` | GET | Readiness — reads a real table; 503 when it cannot. What the deployer gates on |
| `/status` | GET | System status |
| `/signals` | GET | List recent signals |
| `/debates` | GET | List debate results |
| `/agents` | GET | List agent personas |
| `/docs` | GET | Swagger documentation |

## Multi-Stage Debate System

Every debate runs three phases. **Pool** is the persona pool size (`personas/catalog.py`);
each round draws a smaller, personality-balanced subset — the **Per round** column, sized
by `debate.normal.*_agents_per_round` in `config.yaml`.

| Phase | Pool | Per round | Purpose | Personas |
|-------|------|-----------|---------|----------|
| 1. Divergence | 16 | 8 | Generate diverse ideas and perspectives | Frontend / Backend / Blockchain engineers, Security Researcher, DevOps, Product and UX Designers, Product Managers, Growth Marketer, Brand Strategist, Business Analyst, Community Manager |
| 2. Convergence | 8 | 4 | Score ideas; the top 5 feed planning | Crypto VC and Traditional VC partners, two Accelerator Mentors, serial and first-time founders, Tech and Market Domain Experts |
| 3. Planning | 10 | 3 | Create actionable implementation plans | CPO, Senior PM, Technical Lead, Frontend / Backend / Blockchain Leads, UX Researcher, QA Lead, Developer Relations, Project Manager |

### Which model runs a debate

> **As of 2026-12-06 both paid tiers are switched off** (`llm.paid_tiers.debate.enabled`
> and `review.enabled` are `false` in `config.yaml` — paid generation is stopped). Debates
> run on local `gemma3:4b`; the second-pass review does not run, so promotion candidates are
> held at `scored` and no new plan is promoted. What follows describes the tiers when enabled.

The debate is one of two paid-API tiers in `llm.paid_tiers` (the other,
`review`, is the second-pass promotion review), and it takes **two
independent switches** to get there. Both must be on before a cent is spent on the debate:

1. `MOSS_LOCAL_LLM_ONLY=false` in `.env` — while it is unset or true (the
   default) the router does not even construct the paid providers, and a caller
   asking for `force_api` is ignored.
2. `llm.paid_tiers.debate.enabled: true` in `config.yaml`, which names the model
   (currently `gpt-5.4-mini`). The five debate call sites (divergence,
   convergence, planning draft, planning review, plan revision) carry
   `paid_tier=debate`; nothing else does.

With both on, divergence / convergence / planning run on that model; the idea
scoring that follows the debate stays local. With either off — or no provider
configured, or the budget spent, or an explicit local model requested — the
debate **degrades to local `gemma3:4b` rather than failing**. An API error after
the tier has engaged is different: the call is retried and then fails, and the
debate goes on without that response. Everything else in the pipeline (trends,
translation, idea scoring) is local regardless, with one exception: the
second-pass review that must confirm every promotion, in both the debate cycle
and backlog triage, runs on its own tier, `llm.paid_tiers.review`, behind the
same `MOSS_LOCAL_LLM_ONLY` switch. When that tier is not active or its call
fails, the review counts as no verdict and the idea is held rather than promoted.

Two consequences worth knowing:

- **Cost is real when the tier is on.** `budget` in `config.yaml` is the source
  of truth for the daily and monthly caps (env still overrides), and exhausting
  it degrades debates back to local rather than stopping them.
- **On local, throughput is bounded by one GPU.** `throttling.ollama`
  (`min_request_interval`, `max_concurrent_requests`) decides how fast a round
  may issue requests, and both are enforced — so a local-mode debate is
  materially slower than a paid one. If it approaches the 90-minute cap on
  the debate phases, those are the knobs.

Every persona also carries a 4-axis personality profile scored 0-10. Balancing a round's
subset across these axes is what stops it from being eight agents of one temperament.

- **Creativity**: Innovation vs. Convention
- **Analytical**: Data-driven vs. Intuitive
- **Risk Tolerance**: Aggressive vs. Conservative
- **Collaboration**: Team-oriented vs. Independent

## Signal Sources

Twelve adapters are registered; **eleven feed the collector** — `Twitter / X` was switched
off on 2026-09-10 (see below). All are configured in `config.yaml`. **Auth** names the
credential an adapter needs; `—` means it works with no credential at all.

| Adapter | What it pulls | Tracked scope | Auth |
|---------|---------------|---------------|------|
| RSS | Feed articles across AI, Crypto, Finance, Security, Dev | 31 active feeds (listed below) | — |
| GitHub Events | Trending repositories and releases | — | — |
| On-Chain | Whale transaction alerts, DEX volume and stablecoin flows (DefiLlama), DeFi protocol metrics | — | — |
| Social Media | Reddit posts, community sentiment analysis | 11 subreddits | — |
| News API | Real-time news aggregation, keyword-based filtering | — | — |
| Twitter / X | Account timelines via a Nitter RSS instance pool — **disabled 2026-09-10**: every mirror in the pool is gone and it stored no rows in 30 days | 19 accounts (incl. `MosslandMOC`) | `TWITTER_BEARER_TOKEN` (optional — adds API v2 keyword search; not enough on its own to revive it) |
| Discord | Announcement-channel messages | 7 servers (Ethereum, Polygon, Arbitrum, Optimism, Aave, Uniswap, OpenAI) | `DISCORD_BOT_TOKEN` |
| Lens Protocol | GraphQL API — popular publications, profile posts, trending topics | 10 profiles | — |
| Farcaster | Casts via the Neynar API, Warpcast public API fallback | 10 users, 10 channels | `NEYNAR_API_KEY` |
| Coingecko | Trending coins, top gainers/losers, global market stats | 16 coins incl. Mossland (MOC) | — |
| Threads | Public profile scraping of Meta Threads accounts | 3 accounts | — |
| SignalMap | Published export feed of another Mossland service — Korean YouTube narrative summaries and market pulses, carrying **canonical** topic/entity/event IDs that AO consumes and never mints | 6,747 signals + 5,112 pulses, cursor-paged | `SIGNALMAP_EXPORT_TOKEN` (optional — the export is currently open) |

RSS feeds live in the top-level `feeds:` section of `config.yaml`, which signal collection
reads. Add or fix feeds there; no code change is needed.

- **AI** (9): OpenAI News, Google AI, arXiv AI, TechCrunch AI, Hacker News, Hugging Face, DeepMind, BAIR, Lil'Log
- **Crypto** (7): CoinDesk, Cointelegraph, Decrypt, The Defiant, CryptoSlate, Ethereum Blog, Solana
- **Finance** (3): CNBC Business News, CNBC Finance, Bloomberg Tech
- **Security** (4): The Hacker News, Krebs on Security, Trail of Bits, Schneier
- **Dev** (8): The Verge, Ars Technica, Stack Overflow Blog, GitHub Blog, Meta Engineering, Netflix Tech, Cloudflare, AWS Blog

Four more crypto feeds (Chainlink, Polygon, Paradigm, a16z Crypto) are kept with
`enabled: false` — their URLs are dead and no replacement feed is published.

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GITHUB_TOKEN` | Raises GitHub's rate limit for the deploy's CI status query and the GitHub Events signal adapter. Both only read public data, so the token needs no write access | On an auto-deploy server (`DEPLOY_REQUIRE_CI=1`, the default) |
| `ANTHROPIC_API_KEY` | Claude API key | For cloud mode |
| `OPENAI_API_KEY` | OpenAI API key | For cloud mode |
| `GEMINI_API_KEY` | Gemini API key | For cloud mode |
| `OLLAMA_HOST` | Ollama server URL | For local mode |
| `MOSS_LOCAL_LLM_ONLY` | Pin the LLM router to Ollama. Defaults to `true`; set `false` to enable the cloud keys above | No (default `true`) |
| `MOSS_API_KEY` | Shared secret required on the mutating API routes (`X-API-Key`). Unset means those routes answer 503 | For writes |
| `MOSS_ENABLE_BROWSER_PROJECT_GENERATION` | Let the public dashboard's generate button spend `MOSS_API_KEY`. Off by default: the site has no user accounts, so on means any visitor can start a generation | No (default off) |
| `MOSS_RUN_GENERATED_TESTS` | Legacy switch; ignored. Model-written tests can no longer run in the orchestrator process | No effect |

## Project Structure

```
agentic-orchestrator/
├── ecosystem.config.js      # PM2 configuration
├── .venv/                   # Python virtual environment
├── src/agentic_orchestrator/
│   ├── adapters/            # 12 signal sources: rss, github_events, onchain,
│   │                        #   social, news, twitter, discord, lens,
│   │                        #   farcaster, coingecko, threads, signalmap
│   ├── api/                 # FastAPI backend
│   │   └── main.py
│   ├── db/                  # Database models, repositories & rolling backups
│   ├── debate/              # Multi-stage debate system
│   │   ├── protocol.py
│   │   └── multi_stage.py
│   ├── llm/                 # LLM routing
│   │   └── router.py
│   ├── personas/            # 34 agent definitions
│   ├── providers/           # LLM providers (Ollama, APIs)
│   ├── scheduler/           # PM2 task implementations
│   │   ├── __main__.py
│   │   └── tasks.py
│   └── signals/             # Signal processing
├── website/                 # Next.js dashboard
│   ├── src/
│   │   ├── app/             # Pages
│   │   └── components/      # React components
│   └── package.json
└── logs/                    # PM2 log files
```

## Development

Dependencies are locked. CI and production both install from `uv.lock`, so a
given commit resolves to one dependency graph everywhere:

```bash
uv sync --frozen --extra dev      # or: pip install -e ".[dev]"
uv run pytest tests/ -v
```

The dashboard has its own checks, and CI runs all of them — a broken build used
to surface only on the production server, mid-deploy:

```bash
cd website
npm ci
npm run lint && npm run typecheck && npm test && npm run build
```

```bash
# Scheduler tasks, run by hand
python -m agentic_orchestrator.scheduler signal-collect
python -m agentic_orchestrator.scheduler analyze-trends    # local LLM
python -m agentic_orchestrator.scheduler run-debate
python -m agentic_orchestrator.scheduler process-backlog
python -m agentic_orchestrator.scheduler health-check
python -m agentic_orchestrator.scheduler backup-db         # snapshot into data/backup/, auto ~daily
python -m agentic_orchestrator.scheduler restore-db --list # restore from a snapshot (see above)
```

## License

MIT License - see [LICENSE](LICENSE) for details.

## Related Mossland Projects

- **[Alpha](https://alpha.moss.land?utm_source=github&utm_medium=referral&utm_campaign=ao-readme)** — Korean crypto × AI media + community. Channel stance, daily AI briefs, RAG Q&A, AI personas, and a 12-tool MCP server.
  - [`MosslandOpenDevs/alpha-mcp`](https://github.com/MosslandOpenDevs/alpha-mcp) — install for Claude, Cursor and Cline
- **[SignalMap](https://signalmap.moss.land)** — multi-source narrative pipeline (Korean YouTube + news + macro). The canonical entity/topic/event store Alpha consumes.
- **[Mossland Projects index](https://github.com/mossland/Projects)** — full ecosystem timeline since 2018.

---

*Built for the Mossland ecosystem - human-guided, AI-powered innovation.*

---

Authoring: **AI-assisted · human-reviewed** (the December 2026 update on paid generation) · [AI-Generated Content Labelling Policy v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)
