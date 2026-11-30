# Jason Mark Advincula — AI Systems Engineer & Full-Stack Platform Builder

**jaze.advincula@gmail.com** · Portfolio · November 2026

---

## Who I Am

I design, build, and operate AI-powered production systems — from Python content pipelines to full-stack Node.js web applications with cloud infrastructure, RBAC dashboards, and autonomous job scheduling. Over the past 7 months, I've shipped 4 live web properties powered by 6 production pipelines that orchestrate 13+ API integrations, enforce quality through 60+ automated guards and 24 hook-enforced behavioral rules, and deliver 1,100+ articles to production — across 160,000+ lines of Python and JavaScript.

I work with Claude Code (AI-assisted development) as my primary engineering tool. The architecture, decisions, quality systems, and debugging are mine. The AI provides velocity. The result: production-grade systems built at startup speed with enterprise-grade quality controls.

---

## What I Do

### AI Pipeline Engineering

I build multi-stage pipelines where each step has a specific job, a defined contract, and automated guards that catch failures before they reach production.

- **6 production pipelines** across health, automotive, entertainment, pet care, content publishing, and AdSense verticals — in Python and Node.js
- **160,000+ lines of code** — not prototypes, running production systems
- **Self-learning feedback loops** — pipelines that improve their own skill files from audit findings
- **Contract enforcement** — per-step manifests declaring what MUST be emitted, with automatic violation detection and retry-then-halt
- **Freeze-and-raise error model** — no silent skips, no fake success. Frozen articles are logged, reviewable, and resumable

### Full-Stack Web Application Engineering

I build complete web applications — backend, frontend, database, cloud infrastructure, authentication, and operations tooling.

- **Node.js/Express monorepo** — 3 Railway services (web, worker, admin), PostgreSQL, S3-compatible object storage. 200 JS files, ~31K LOC
- **RBAC dashboard** — 3 roles (readonly/operator/admin), Basic Auth with PG sessions, audit logging, CSRF protection. 6 views with real-time worker progress
- **Autonomous job scheduling** — pg-boss with 6 persistent job types, checkpoint/resume for crash recovery, atomic budget reservation system
- **Railway infrastructure-as-code** — declarative service configuration, health checks, auto-deploy from GitHub
- **Pure Node.js backup/restore** — PG to JSON to gzip to S3, no pg_dump binary required. 7-day retention via scheduled cron
- **96.6% acceptance rate** on autonomously produced content, at ~$0.015/article average
- **Google Apps Script web app** — Bootstrap 5 SPA with Google Sheets backend, two-layer auth (Google account gate + SHA-256 PIN), RBAC data isolation, CacheService provider caching (2,310 rows, 6h TTL)
- **CLASP development workflow** — version-controlled GAS project with local IDE tooling, structured push/deploy cycle instead of the web editor
- **TestResults sheet** — systematic test tracking in the spreadsheet itself (67 test steps, 14 verification functions) instead of manually copy-pasting logs from the GAS script editor
- **Pre-implementation audit** — found 6 critical contradictions, 8 architectural risks, 5 CLASP workflow gaps before writing any code

### Multi-Model AI Orchestration

I integrate and manage multiple AI services within a single production workflow, choosing the right model for each task based on benchmarked evidence.

- **13+ API integrations**: Sonar Pro (grounded research), Gemini 3.5 Flash (vision/verification), GPT-5.4 Image 2 (image transforms), DataForSEO (SERP data), OpenRouter (model routing), Firecrawl (web scraping + source research), AdPlexity Social (content opportunity discovery), SearchApi (publisher monitoring), KoalaWriter (article generation), Freepik (stock images), Cloudflare R2 (media CDN), pg-boss (job scheduling), Railway (cloud hosting)
- **43 benchmark studies** before adopting any tool — writer comparisons, vision model benchmarks, research engine evaluations, citation reliability studies, cost/quality analyses, legal ToS reviews
- **Model routing strategy** — task-appropriate model selection, not one-model-fits-all
- **Cross-session API queuing** — file-based semaphore preventing parallel sessions from burning credits on 429 retries
- **Circuit breaker per provider** with exponential backoff, Retry-After parsing, typed error classification

### LLM Output Quality Management

I treat LLM output quality as a systems problem, not a prompting problem. When an LLM gets something wrong, the fix is architectural — a guard, a trust cascade, a correction chain — not a prompt tweak.

- **Manufacturer trust cascade** — 6-layer provenance chain ensuring verified specs can't be overridden by LLM hallucination at any pipeline stage
- **Correction chain preservation** — snapshot/restore across 5 stages preventing downstream LLM rewrites from reverting upstream corrections
- **Binary LLM gate** — gate checks content quality only (factual accuracy, hedging, completeness). Structure and links handled by deterministic layer. "Verifiers prescribe, pipeline applies"
- **Hedging module with prescriptive fixes** — prevents qualifier stacking, anti-fabrication guard, current date injection for temporal claims
- **Graceful link degradation** — deterministic fix-then-remove pipeline, zero API cost. Floor: 2 conforming links across 2 sections
- **Editorial gates** — hard score thresholds + zero T1 survivors + image completeness. Not advisory — articles don't ship without passing
- **Self-learning audit loop** — Claude-driven post-batch audit routes findings to skill files, strengthens patterns on recurrence, caps growth to prevent context bloat

### Quality & Reliability Engineering

Every guard in my systems traces to a real incident. Every behavioral rule exists because something broke and I designed a systemic fix.

- **60+ named guards** across 10 categories (content integrity, factcheck, structural QA, image sourcing, editorial, compliance, config gates, preflight, compare variant, slug consistency)
- **1,141 automated tests** — 1,041 smoke tests (grown from 102 through regression prevention) + 105 acceptance tests (3-tier: smoke, PG, Railway)
- **PII detection and auto-censoring** — 7 prompt locations, manufacturer badge exclusion, PIL fallback, batch audit tooling
- **Preflight checks** — catches discontinued vehicles, market availability issues, and year-model mismatches before spending on research APIs
- **Source pack quality gate** — early exit before write cost if sources are thin. Broader enrichment retry. Skip (not hold) if still insufficient
- **Cost-aware retry system** — per-article hard cap, hold-reason-proportional cooldowns, repeat-hold auto-skip, 30-day abandon cooldown

### Process Automation & Governance

I build systems that enforce quality not through discipline but through architecture.

- **24 behavioral rules** — each hook-enforced, each traceable to a specific production incident
- **Plan-mode enforcement** — hard-blocks shipping until all 24 rules are acknowledged in the plan
- **Stop-hook enforcement** — blocks session end until documentation is updated
- **15 slash-command skills** — operational tooling for deploy, audit, sync, reporting
- **Batch orchestration** — staggered multi-article execution, progress reporters, predeploy audits, deploy manifests
- **Auto-generated changelogs** — pre-push hook produces CHANGELOG.md and README.md updates on every git push

### Production Deployment & Operations

I don't just build pipelines — I deploy them and operate the resulting products.

- **4 live production web properties** across automotive, entertainment, health, and content publishing
- **1,100+ articles deployed** across all properties
- **Railway cloud infrastructure** — 3 Express services + PostgreSQL + S3 bucket, infrastructure-as-code, auto-deploy
- **Cloudflare R2 media hosting** — 2 buckets, automated upload, image optimization (1600px cap, PNG optimize)
- **Astro static sites** — schema.org structured data, responsive image CDN
- **n8n Cloud pipeline integration** — TV pipeline rebuilt natively (364 nodes, 9 SplitInBatches loops), 11 operational standards codified
- **3 operating guides + 7 PDFs** for operator handoff — setup, operations, recovery documentation
- **Deploy automation** — slash-command skills for batch deployment with eligibility guards

### Research & Evaluation

I evaluate before I adopt. Every tool choice is backed by data.

- **43 benchmark studies** across vision models, image editing, masking tools, writer models, proofreading approaches, research engines, API costs, writing standards, citation reliability, keyword prediction, throughput analysis
- **Data-driven rejections** — Firecrawl as Sonar replacement (6-46% null rates), Stability AI (cost/quality inferior), KoalaImages (ghost-404 bug), LLM-native citations (11-33% hallucination rate)
- **Data-driven adoptions** — GPT Image 2 (0% moderation-block vs Gemini's 22-33%), rembg for exteriors, Gemini 3.5 Flash for vision verification, V4 Flash + Gemini 2.5 Flash hybrid for content production
- **Feasibility validation** — 1,000 articles/day throughput study, per-article cost model ($0.006-0.013 validated), API rate limit analysis
- **Legal evaluation** — TMDB terms-of-service analysis before API adoption
- **Pre-implementation auditing** — HMO project audited against plan before writing any code: surfaced 6 contradictions, 8 risks, 5 workflow gaps across 3 review rounds

### Debugging AI Systems

I debug at the interaction level — where LLM behavior, pipeline architecture, and production data intersect.

- **5-fix iteration chains** — systematic narrowing from wrong hypothesis (R2 timeouts) to confirmed root cause (vision provider degradation) to production fix (model swap + circuit breaker)
- **Multi-bug compound diagnosis** — editorial score ceiling traced through 3 bugs across 6 pipeline layers
- **JSONB serialization root causes** — pg-boss v12 cancel bug traced through 3 investigation rounds to array destructuring mismatch
- **Environment variable diagnostics** — worker status-only mode traced to ENABLE_SCHEDULER flag, 4-phase hardening shipped
- **LLM behavioral pattern identification** — correction reversion, hedging over-application, structure destruction during rewrites, HP suppression chains
- **Production incident response** — Together AI degradation handled live during 50-article batch with zero failures via circuit breaker + model fallback

---

## How I Work

### AI-Assisted Development

I use Claude Code (Anthropic Claude Opus 4.6, 1M context) as my primary engineering tool. This isn't "asking AI to write code" — it's a collaborative development model where I provide:

- **Architecture and system design** — pipeline structure, guard placement, trust hierarchies, data flow, service topology
- **Quality governance** — 24 behavioral rules that constrain how the AI operates during development
- **Domain modeling** — editorial policies, compliance rules, trust cascades, content methodology, RBAC permissions
- **Debugging and root-cause analysis** — tracing failures through multi-stage pipelines, identifying LLM behavioral patterns, JSONB serialization issues, environment variable diagnostics
- **Evaluation and decision-making** — 43 benchmark studies, cost/quality trade-offs, tool selection

The AI provides implementation velocity. I provide the judgment that makes the velocity safe.

### Incident-Driven Engineering

Every rule, guard, and process in my systems exists because something failed in production. I don't design for hypothetical risks — I build defenses against observed failure modes.

Examples:
- BR#10 (Subagent Verification) — created after an AI subagent claimed 3 deliverables complete when none existed on disk
- BR#13 (No Fabrication) — created after an API returning HTTP 200 was reported as success without checking actual outcomes
- BR#20 (Background Task Monitoring) — created after statistically confirming that 3/7 pipeline runs died without polling vs 4/4 survived with 3-minute monitoring
- BR#24 (Surface Contradictions) — created after implementation built git-based publishing despite the plan specifying S3 storage, across multiple "exhaustive" reviews

### Cost-Conscious Engineering

I track costs per article, per step, and per API call. Optimization is continuous:

- **100x image cost reduction** — KoalaImages ($0.716/image) replaced with direct Gemini ($0.0003/image) after discovering ghost-404 bug
- **94% vision cost reduction** — 2-pass Qwen+Opus ($3.98/article) replaced with Gemini Flash ($0.23/article)
- **20x fewer verification calls** — serial per-candidate verification replaced with batched rank-verify
- **Cross-session API queuing** — prevents parallel sessions from wasting credits on 429 retries and cache misses
- Production article cost range: **$0.015–$6.24** depending on project and complexity
- VOL system validated at **< 52% of daily budget ceiling** ($0.006-$0.013 per article)
- **$0 infrastructure for HMO** — Google Sheets as database, CacheService instead of Redis, in-app renewal management instead of email quotas, SHA-256 auth without external providers. Deliberate zero-cost architecture for a small-team tool (<10 agents)

---

## Technical Skills

### Languages & Frameworks
Python, JavaScript/Node.js, HTML/CSS, Astro.js, Express.js, EJS, FastAPI, Pydantic v2, httpx (async), Google Apps Script

### AI/ML Services
Claude (Opus/Sonnet/Haiku), Gemini (3.5 Flash, 2.5 Flash, vision), GPT-5.4 Image 2, Sonar Pro, OpenRouter, Qwen (3.5 vision), KoalaWriter, rembg, SAM2

### Databases & Storage
PostgreSQL (16 migrations, pg-boss job queue), SQLite (4 databases), Google Sheets (structured backend), Cloudflare R2 (media CDN), Railway S3-compatible bucket

### Infrastructure & Cloud
Railway (3 services + PG + bucket, IaC), Cloudflare R2/Workers, n8n Cloud (364-node pipeline), GitHub (auto-deploy), Google Apps Script (CLASP deployment)

### APIs & Integrations
AdPlexity Social, SearchApi.io, Firecrawl, DataForSEO, Freepik API, portalocker (cross-process locking)

### Tools & Practices
Claude Code (AI-assisted development), CLASP (GAS local development), MCP servers (built custom Freepik MCP), Git (automated changelogs), CI/quality hooks (8 Python hooks, plan-mode enforcement), RBAC (3-role system), pg-boss scheduling, file-based memory systems, batch orchestration, structured logging (Pino + AsyncLocalStorage)

---

## By the Numbers

| Metric | Value |
|--------|-------|
| Production pipelines | 6 (Python + Node.js) |
| Total lines of code | 160,000+ |
| Pipeline steps (combined) | 45+ |
| Production web properties | 4 |
| Articles deployed | 1,100+ |
| Automated tests | 1,141 |
| Pipeline guards | 60+ |
| Behavioral rules (hook-enforced) | 24 |
| Benchmark studies | 43 |
| API integrations | 13+ |
| PostgreSQL migrations | 16 |
| Railway services | 5 (3 apps + PG + bucket) |
| Operating guides + PDFs | 3 + 7 |
| Slash-command skills | 15 |
| Development period | 7 months |

---

## Projects

| Project | What It Is | Scale |
|---------|-----------|-------|
| **VOL** | Full-stack automated content publishing system. Node.js/Express, PostgreSQL, S3, RBAC dashboard, pg-boss scheduling, Railway infrastructure. Discovery pipeline + article production + validation + autonomous publication. 96.6% acceptance rate. | 86 published, 105 tests, 31K LOC |
| **AUTO** | Vehicle reviews pipeline. 11 steps, compare flow (dual editorial voices), manufacturer trust cascade, 60+ guards, AI image transforms + PII censoring. | 422 posts, 1,041 tests |
| **SW** | Health content pipeline. 14 steps, contract enforcement, self-learning audit loop, Google Ads compliance, Astro publishing. | 518 posts |
| **TV** | Entertainment pipeline. 8 steps, 3-tier fact verification, franchise H2 handling, 14 model benchmarks. n8n Cloud rebuild (364 nodes). | 93 articles |
| **HMO** | HMO Insurance Agent Portal. Google Apps Script web app for Maxicare agents — client management, policy renewals, quote pipeline, provider directory search. Bootstrap 5 SPA, Google Sheets backend. Zero-cost architecture with CLASP development workflow, TestResults sheet for systematic test tracking, and pre-implementation audit process. | Phase 3.5A deployed, 67 test steps passed, 14 verification functions, 8 deployments |
| **ADS** | AdSense approval framework (own initiative). Community mining, Life Coherence personas, organic authenticity, YMYL classification. | 10-step pipeline |
| **DF** | Pet health content. SW adaptation with breed discriminators, wave-based image sourcing, welfare gates. | 8 batch runs |

---

*Jason Mark Advincula · jaze.advincula@gmail.com · November 2026*
