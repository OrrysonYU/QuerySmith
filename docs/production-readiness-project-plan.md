# QuerySmith production readiness project plan

- **Decision status** Proposed for owner review
- **Assessment date** December 2, 2026
- **Repository baseline** `OrrysonYU/QuerySmith`, `main`, commit `bd99dd7879407ba91f50c9fdf708a685a98f54ea`
- **Product objective** Let analysts ask business questions about governed data, inspect the SQL and execution evidence, verify or qualify the answer, and continue the analysis in a conversation.

## 1. Executive Summary

QuerySmith has a viable production architecture in its FastAPI, PostgreSQL, SQLGlot, and LangGraph foundation. Its strongest asset is the deterministic boundary around generated SQL. The code separates model interpretation, SQL authorization, read-only execution, result checks, analysis, and constrained chart rendering. Preserve that sequence and the terminal policy-block behavior. The main engineering work is to enforce those boundaries in the packaged build, across processes, and during operational failures. [Original architecture blueprint](../PROJECT%20PLAN.md) · [Agent graph](../src/querysmith/agent/graph.py) · [SQL policy](../src/querysmith/policy/engine.py)

**Release recommendation** Use synthetic data for engineering and demos today. Advance to a controlled pilot with one organization per deployment after the identity, source isolation, provider data handling, job durability, and deployment gates in this plan pass. Expand to commercial operation after real workloads establish correctness, availability, capacity, and recovery. Preserve the API-led design and evolve the product interface through an incremental cutover.

Restore executable CI and packaging first, then prove authorization and source-role enforcement in PostgreSQL. Durable execution and trustworthy result contracts follow. Analyst workflow design and operational instrumentation can progress in parallel. The first milestone addresses the confirmed runner lock and nightly workflow rejection. [Latest CI run](https://github.com/OrrysonYU/QuerySmith/actions/runs/41486168277) · [Latest nightly evaluation run](https://github.com/OrrysonYU/QuerySmith/actions/runs/41486165338)

## 2. Repository and Technology Baseline

| Evidence | What it establishes | Limit |
| --- | --- | --- |
| Git history and remote ref | The initial commit `83a049c` contains `.gitattributes`. The `b3ecb5c` commit delivers the application, tests, deployment assets, and existing 40-task blueprint together. The `bd99dd7` delta affects agent-workflow documentation and makes minor edits in the UI and E2E test. The observed remote `main` points to the same SHA as the local checkout. | Commit size and file presence give no runtime assurance. [Early implementation](https://github.com/OrrysonYU/QuerySmith/commit/b3ecb5ce66eef9d6953a4f1c0858b78dc4efe670) · [Current main](https://github.com/OrrysonYU/QuerySmith/commit/bd99dd7879407ba91f50c9fdf708a685a98f54ea) |
| Main CI runs | Both visible push runs failed before jobs executed. GitHub annotated the latest `quality`, `postgres-integration`, and `image` jobs with an account lock due to a billing issue. | These runs establish a runner-start blocker. Test or image build outcomes require new runs. [Latest push](https://github.com/OrrysonYU/QuerySmith/actions/runs/41486168277) · [Earlier push](https://github.com/OrrysonYU/QuerySmith/actions/runs/35838422755) |
| Nightly workflow | GitHub rejected the job-level `secrets` expression at line 10. The YAML then points pytest at an externally configured endpoint and runs E2E contracts. The PostgreSQL service declared in that job does not make the external API use that service. | There is no dated production-model evaluation artifact from the workflow. [Run annotation](https://github.com/OrrysonYU/QuerySmith/actions/runs/41486165338) · [Nightly workflow](../.github/workflows/nightly-eval.yml) |
| Local review | Repository inspection traced the configured ASGI entry point, job runner, policy path, schema and LLM services, UI, migrations, and validation tooling. Offline Alembic SQL generation for `0001_baseline` succeeded. Docker Desktop's Linux engine was unavailable when queried. | The full test, lint, and type suites and the live PostgreSQL, provider, container, telemetry, and recovery checks were not rerun for this assessment. Offline migration SQL does not prove an applied migration. [CI definition](../.github/workflows/ci.yml) · [Baseline migration](../migrations/versions/0001_baseline.py) |
| Prior readiness report | The previous report records 102 locally executable tests passing and four infrastructure-gated skips. It explicitly lists missing external validation. | Treat the count and statuses as historical. Where the report says a capability exists, this plan follows its wiring through the configured runtime. [Prior readiness assessment](readiness-review.md) · [Prior implementation status](implementation-status.md) |

The review identified pre-existing working-tree edits in `CONTRIBUTING.md`, `tests/e2e/test_full_journeys.py`, and `ui/app.py`. The architectural baseline is the tracked commit. Where those files matter to the assessment, their local deltas are minor formatting or copy changes. The technical checks used the repository and public run metadata. Live data and model verification are release-gate items.

### Repository map and contracts

| Path | Responsibility and boundaries |
| --- | --- |
| Root and `.github/workflows/` | `pyproject.toml` defines the Python 3.12+ distribution, pinned direct dependencies, pytest markers, Ruff, and strict MyPy. `.env.example`, Alembic configuration, two Compose files, and the quality workflow define how developers run and validate the service. The branch contains no web application build or dependency lock. [Python package](../pyproject.toml) · [Local development notes](local-development.md) |
| `src/querysmith/` | `api` composes `auth`, `agent`, `execution`, `policy`, `schema_intel`, `caching`, `llm`, `persistence`, `validation`, `visualization`, `observability`, and `core`. The real route handlers live in `api/app.py`. Model-backed analysis is implemented in the agent services and chart rendering is downstream of graph validation. [API composition](../src/querysmith/api/bootstrap.py) · [Agent services](../src/querysmith/agent/services.py) |
| `prompts/` | Six versioned prompt resources cover interpretation through analysis, including schema selection and repair. They are located outside `src/querysmith`. The API runtime points the prompt registry at the current directory. [Prompt layout](../prompts/README.md) · [Prompt lookup](../src/querysmith/llm/prompts/registry.py) |
| `ui/` | Streamlit entry point plus a synchronous HTTP client. It consumes the public API without importing backend internals, which is the boundary to keep in a future product UI. [Application](../ui/app.py) · [Client](../ui/client.py) |
| `migrations/` and `scripts/` | A single Alembic baseline creates nine control-plane tables. The app database uses async SQLAlchemy, while a separate migration entry point uses a synchronous driver. Bootstrap and restore scripts operate outside the app lifecycle. [Schema migration](../migrations/versions/0001_baseline.py) · [Session factory](../src/querysmith/persistence/session.py) · [Admin bootstrap](../scripts/bootstrap_admin.py) |
| `tests/` and `eval/` | Unit and security fixtures provide deterministic checks. Integration and live E2E are opt-in. Evaluation owns its own datasets, adapter interface, and report computation. [SQL corpus](../tests/security/corpus/sql_cases.json) · [Benchmarks](../eval/datasets/questions.json) · [Adversarial questions](../eval/datasets/adversarial.json) |
| `infra/` and Compose | Container build definitions, a synthetic PostgreSQL seed and role, an unapplied proxy configuration, production override, and Prometheus scrape and alert definitions. Actual availability depends on how these files are assembled and wired in deployment. [Full Compose](../docker-compose.full.yml) · [Proxy](../infra/deploy/Caddyfile) · [Prometheus config](../infra/monitoring/prometheus.yml) |
| `docs/` and root blueprint | Architecture, API, security, workflow, database, deployment, troubleshooting, and evaluation notes. Several notes describe the intended boundary or evidence required. The readiness review is the best starting point for historical evidence, and the composition root and executable tests determine what the runtime currently does. [Architecture](architecture.md) · [Security](security.md) · [Readiness review](readiness-review.md) · [Original blueprint](../PROJECT%20PLAN.md) |

### Technologies and versions verified

The package manifest, lockfile absence, import sites, container definitions, and installed distribution metadata were checked independently. Runtime versions below refer to the local `.venv` package metadata or the version tags in the repository. The local Python 3.14.4 environments are partial and have different database driver or migration versions, so they cannot establish the release baseline.

| Layer | Versions and actual use |
| --- | --- |
| Backend | QuerySmith 0.1.0 requires Python ≥ 3.12. Local `.venv` reports 3.12.10. CI and the API and UI images target 3.12. FastAPI 0.117.1 and Uvicorn 0.36.0 serve the ASGI API. Pydantic 2.11.9 and Pydantic Settings 2.10.1 validate settings and contracts. [Manifest](../pyproject.toml) · [API build](../infra/docker/Dockerfile) |
| PostgreSQL and async execution | PostgreSQL **16 image tag** for CI and Compose, with live server version unverified. SQLAlchemy 2.0.43 with asyncpg 0.30.0 handles the app database. A separate asyncpg pool executes source queries in read-only transactions. Alembic 1.16.5 and psycopg 3.2.10 handle migrations. aiosqlite 0.21.0 exists in the connection manager, while production composition selects PostgreSQL. [Sessions](../src/querysmith/persistence/session.py) · [Source pool](../src/querysmith/execution/connection_manager.py) · [Alembic](../migrations/env.py) |
| AI and prompts | LangGraph 0.6.7 is in the configured graph. Local LangChain Core 1.6.3 is a transitive version. The provider-neutral protocol uses HTTPX 0.28.1 with Pydantic structured responses. The GLM adapter subclasses the OpenAI-compatible adapter and inherits its transport. Provider model version is deployment-specific. Jinja2 3.1.6 renders six versioned prompts. [Graph](../src/querysmith/agent/graph.py) · [Client protocol](../src/querysmith/llm/client.py) · [GLM](../src/querysmith/llm/adapters/glm.py) · [Registry](../src/querysmith/llm/prompts/registry.py) |
| SQL intelligence | SQLGlot 27.20.0 parses and authorizes candidate SQL. Application limits are enforced in the async executor and source pool. Schema introspection and deterministic shape checks run in the graph, and the critic's structured result is model-dependent. [Policy](../src/querysmith/policy/engine.py) · [Executor](../src/querysmith/execution/executor.py) · [Introspection](../src/querysmith/schema_intel/introspection.py) · [Validation](../src/querysmith/validation/shape.py) |
| Frontend and visualization | Streamlit 1.49.1 with HTTPX 0.28.1 is the only current frontend. The API's fixed renderer uses Plotly 6.3.0 and pandas 2.3.2 with typed specifications, and writes HTML to the API filesystem. The Python UI image separately pins Streamlit and HTTPX. [UI image](../infra/docker/Dockerfile.ui) · [Renderer](../src/querysmith/visualization/renderer.py) |
| Infrastructure and telemetry | Local Docker CLI 29.8.0 and Docker Compose v5.5.1 were found. Docker server runtime evidence was unavailable. The repository contains Caddy and Prometheus server configuration without deployed server versions or a collector image. The API uses prometheus-client 0.23.1, OpenTelemetry API, SDK and OTLP HTTP exporter 1.37.0, and a structlog 25.4.0 logging module. GitHub Actions currently references checkout/setup-python v4/v5 and Docker setup-buildx/build-push v3/v6. [CI](../.github/workflows/ci.yml) · [Proxy](../infra/deploy/Caddyfile) · [Prometheus](../infra/monitoring/prometheus.yml) · [Tracer setup](../src/querysmith/observability/tracing.py) |
| Quality tooling | The manifest pins pytest 8.4.2, pytest-asyncio 1.2.0, Ruff 0.13.2, MyPy 1.18.2 and pre-commit 4.3.0. Local metadata was checked after the interrupted tool setup. Quality outcomes come from test execution or run records, independently of package presence. [Quality configuration](../pyproject.toml) · [Hooks](../.pre-commit-config.yaml) |

### Current architecture overview

The shipped application enters through `querysmith.api.main:app`, which builds `Runtime` and injects its services into FastAPI. Streamlit uses HTTP through its API client. API authentication resolves an API key, applies an in-process user bucket, and submits a PostgreSQL job row. A process-local task executes the graph after acquiring a semaphore. The graph selects from one configured PostgreSQL source, validates candidate SQL, executes the approved statement in a read-only transaction, checks its results, and requests a typed answer and chart. The runtime writes attempts and trace events after graph completion and can render a local chart file. [ASGI entry point](../src/querysmith/api/main.py) · [Runtime composition](../src/querysmith/api/bootstrap.py) · [Job runner](../src/querysmith/agent/runner.py) · [UI client](../ui/client.py)

## 3. Current-State Assessment

### Engineering maturity by type of evidence

| Category | Assessment |
| --- | --- |
| Fully implemented and verified within a stated boundary | Offline PostgreSQL migration SQL generation for the baseline was reproduced in this review. Historical local evidence records the SQL parser and rewrite, mocked graph success and terminal policy-block paths, bounded mock executor, typed rendering and other deterministic primitives. Production behavior requires the additional tests below. [Baseline](../migrations/versions/0001_baseline.py) · [Historical evidence](readiness-review.md#verified-in-the-current-environment) |
| Implemented, requires runtime validation | Live provider structured completions, read-only PostgreSQL role, real streaming and cancellation, applied migrations, production package and Compose startup, chart serving and telemetry exporter require observed system tests. Their current in-process tests establish narrower behavior. [PostgreSQL execution](../src/querysmith/execution/postgres.py#L19) · [Provider adapter](../src/querysmith/llm/adapters/openai_compat.py#L48) · [Tracing](../src/querysmith/observability/tracing.py#L13) |
| Partially implemented | Durable job rows with process-local execution, end-of-graph trace persistence, permission filtering, bounded provider use, versioned catalog, API-key scopes, audit, and backend chart rendering each have an implementation seam with missing runtime wiring or behavior. [Runtime dependencies](../src/querysmith/api/bootstrap.py#L49) · [Job runner](../src/querysmith/agent/runner.py#L24) |
| Missing | Production browser identity, user-selectable governed source entitlements, workspace isolation, polling or streaming of live stage events, a durable multi-worker scheduler, conversation lifecycle, real UI chart display, a first-party benchmark adapter, and release-ready evidence are missing. Existing assets can be extended incrementally. [Current routes](../src/querysmith/api/app.py#L150) · [UI result view](../ui/app.py#L115) · [Eval entry point](../eval/runner.py) |
| Architectural risks and scalability bottlenecks | Global reconciliation and unbounded waiting tasks, multiple policy interpretations, model data egress, local chart storage, app DB polling, per-job introspection and path-labeled metrics require explicit operating limits or restructuring. Measurements are pending. [Runner](../src/querysmith/agent/runner.py#L27) · [Runtime](../src/querysmith/api/bootstrap.py#L149) · [API middleware](../src/querysmith/api/app.py#L62) |
| Historical regressions | The latest commit introduces documentation whitespace and copy defects and removes import-group blank lines in the UI and E2E test. It leaves core API, agent, policy, and persistence unchanged. The two confirmed Actions failure causes predate that commit and are independent of those edits. There is no passing remote runtime baseline from which to infer a behavioral regression. [Commit diff](https://github.com/OrrysonYU/QuerySmith/commit/bd99dd7879407ba91f50c9fdf708a685a98f54ea) · [Earlier CI run](https://github.com/OrrysonYU/QuerySmith/actions/runs/35838422755) |

### Significant findings and required tests

Critical identifies a trust, durability or release boundary at risk. High identifies serious reliability, quality or operational impact. Medium is a limited but consequential product gap. Low primarily affects maintainability or evidence clarity. Priority sets delivery order. QS identifiers refer to Section 8.

| Finding, severity and priority | Current implementation and weakness | Production consequence | Proposed response and required acceptance test | Code or run evidence |
| --- | --- | --- | --- | --- |
| CI execution · Critical · P0 | GitHub cannot start the main CI jobs under the current account billing lock. The nightly job is invalid because its job-level condition reads `secrets`. After runner recovery, the integration workflow's URL substitution also has no match in the current Alembic file. | An apparent red build cannot distinguish project defects from runner setup. The CI migration could target the wrong port and block integration. | QS-001–002. Restore the runner, fix workflow evaluation and explicit migration targets. Run quality, migration, full PostgreSQL contract and both image builds against one clean SHA. | [CI jobs](https://github.com/OrrysonYU/QuerySmith/actions/runs/41486168277) · [Nightly annotation](https://github.com/OrrysonYU/QuerySmith/actions/runs/41486165338) · [CI line 36](../.github/workflows/ci.yml#L36) · [Alembic line 5](../alembic.ini#L5) |
| Packaged startup and readiness · Critical · P0 | Container installs wheels into `/app`. Runtime resolves prompts from a relative source-tree path. The production health probe checks liveness, and the unready body still returns 200. | Images can pass process checks and fail actual model calls. The platform can route to an unavailable deployment. | QS-003 and QS-037. Build a clean image, call all six prompt paths by installed resource, prove migrations through the release artifact, and assert readiness returns 503 as dependencies fail. | [Dockerfile lines 3–17](../infra/docker/Dockerfile#L3-L17) · [Prompt path line 70](../src/querysmith/api/bootstrap.py#L70) · [Readiness lines 154–158](../src/querysmith/api/app.py#L154-L158) · [Probe line 11](../infra/deploy/docker-compose.prod.yml#L11) |
| Identity and source entitlements · Critical · P0 | Authentication verifies a key, and the routes generally check job ownership. The auth dependency applies no scope checks, schema browsing discards the actor, and all jobs use one source role and static policy. Browser sessions share a configured key. | Users can share an effective identity and receive a broader schema or source view than intended. Operators cannot enforce per-source access or attribute browser actions reliably. | QS-008 and QS-024–030. Test two analysts, two credentials, revoked rights, two configured source privileges, and denied reads and writes for schema, jobs, events, results, charts, and conversations. Assert no information disclosure through errors or URLs. | [Auth lines 130–141](../src/querysmith/api/app.py#L130-L141) · [Schema lines 149–169](../src/querysmith/api/bootstrap.py#L149-L169) · [UI lines 11–12](../ui/app.py#L11-L12) |
| SQL scope and execution defense · Critical · P0 | The AST gate recognizes read queries and global CTE and alias sets. It lacks scope-accurate relation and column lineage. The demo role grants SELECT on all public tables and runtime never calls the optional planner gate. | A permissive rule can expose data through an allowed role or lead to a costly scan even when returned rows are capped. Conservative errors can also reject valid analytics. | QS-025–026. Pair scope-safe authorization with DB grants. Assert representative allowed SQL works, unauthorized shapes never reach execution, server privileges independently deny forbidden reads and writes, and enabled estimates and resource caps behave under real PostgreSQL. | [Authorization lines 16–76](../src/querysmith/policy/engine.py#L16-L76) · [Read-only source role line 23](../infra/docker/chinook/001-init.sql#L23) · [Cost helper line 15](../src/querysmith/policy/cost.py#L15) |
| Resource cleanup and serialization · High · P0 | Async cursor has a read-only transaction and prefetch. Executor estimates bytes with JSON conversion, stops the iterator early, and relies on runtime cleanup behavior. Results later flow through different Pydantic serialization. | Pool slots and transactions can stay occupied longer than budgeted. Database and API payload limits can diverge for wide values or complex types. | QS-025–026 and QS-034. Under load, verify prompt release of every connection and transaction after truncation, timeout and cancel. Assert actual serialized bytes and stable handling of decimals, timestamps and nulls across driver, result and renderer. | [PostgreSQL stream lines 19–27](../src/querysmith/execution/postgres.py#L19-L27) · [Executor lines 55–77](../src/querysmith/execution/executor.py#L55-L77) · [Result serialization](../src/querysmith/api/bootstrap.py#L248-L266) |
| Schema policy and cache wiring · High · P0 | Schema response, retrieval, and SQL authorization implement different name and column checks. Runtime introspects on both paths and bypasses existing cache and catalog. Signatures omit keys, relationships and policy. | Policy changes can leave incompatible metadata views. Concurrent queries repeatedly load system catalogs and consume source connections. | QS-027. Use a single policy and versioned catalog. Test DDL and grant changes, composite FK mapping, concurrent refresh, and equivalent filtered schema in API, prompts and authorizer. | [Runtime lines 149–185](../src/querysmith/api/bootstrap.py#L149-L185) · [Retrieval lines 15–34](../src/querysmith/schema_intel/retrieval.py#L15-L34) · [Catalog line 54](../src/querysmith/schema_intel/catalog.py#L54) · [Signature line 43](../src/querysmith/schema_intel/models.py#L43) |
| Job ownership and replay · Critical · P0 | Jobs are rows plus a semaphore-bounded in-process task. Startup updates every `RUNNING` row, queued rows are unclaimed, and idempotency reads before insert. There is no work-cap admission or lease owner. | A second API instance can alter a live job. A process failure strands work, concurrent replays race, and queued tasks grow as submissions outpace completions. | QS-021–022. Verify two API and two worker instances on PostgreSQL. Assert one durable record for repeated admission, one active lease, bounded backlog, deadline expiry and recovery across API and worker failure. | [Runner lines 24–52](../src/querysmith/agent/runner.py#L24-L52) · [Insert lines 106–124](../src/querysmith/persistence/jobs.py#L106-L124) · [Reconciliation lines 159–167](../src/querysmith/persistence/jobs.py#L159-L167) |
| Cancellation and event delivery · High · P0 | Cancel stores a flag for a known owner and only signals a local task. Graph events accumulate in memory. Runtime writes each after `run_query` returns. | Cancel may report success without stopping work on another process. The timeline is unavailable during execution, and a crash may lose or leave a partial event sequence. | QS-016 and QS-023. Test queued and running cancellation through two API instances, confirm source stop, see stage events before terminal success, and resume from the last cursor without duplicate state after a worker interruption. | [Cancel lines 56–62](../src/querysmith/agent/runner.py#L56-L62) · [Graph event line 59](../src/querysmith/agent/graph.py#L59) · [Runtime lines 219–228](../src/querysmith/api/bootstrap.py#L219-L228) · [Trace ordering](../src/querysmith/observability/trace_events.py#L27-L42) |
| Provider limits and deadline · High · P0 | Graph checks deadlines at selected stages. Approved SQL attempts and model-call counters are separate. The HTTP adapter charges after a response and may retry below that counter. Runtime creates a deadline after admission and setup. | Queued work, repeated malformed candidates and network retries can exceed cost or wall-clock budgets. Error handling can discard earlier evidence. | QS-018–019. Deterministically inject stalls and malformed responses at each boundary. Assert total provider attempts, remaining-time enforcement, candidate accounting, and eventual safe terminal commit. | [Graph lines 85–146](../src/querysmith/agent/graph.py#L85-L146) · [Graph lines 335–356](../src/querysmith/agent/graph.py#L335-L356) · [Adapter lines 69–116](../src/querysmith/llm/adapters/openai_compat.py#L69-L113) |
| Provider data and audit governance · Critical · P0 | Analysis receives full returned rows and critic receives up to 50. Audit requests use a separate best-effort write and an error metric. Job results and chart files have no demonstrated retention policy. | Disallowed data can leave the deployment or persist beyond its retention period. The product cannot prove a required action was logged. | QS-028–029, QS-020 and QS-039. Stage on synthetic sensitive fixtures, verify bounded redacted outbound material and complete required audit, and test masking, revocation, deletion and audit writes under injected faults. | [Model variables lines 117–149](../src/querysmith/agent/services.py#L117-L149) · [Audit line 171](../src/querysmith/api/bootstrap.py#L171) · [Persistence lines 108–115](../src/querysmith/persistence/models.py#L108-L115) |
| Browser UX and polling · High · P1 | The single-active-job Streamlit page uses a wide layout, a composer, status panel, table and SQL expander. It renders raw row arrays with no use of the returned columns. It uses generic errors and retrieves status and events every 750 ms. Auto API waits also perform a 20 ms DB poll. | A multi-second job can exhaust the same key's per-user rate budget. Mobile, accessibility, failure recovery and deeper analytical workflows have no demonstrated behavior. | QS-010, QS-012 and QS-015 and QS-005, QS-009 and QS-011. Complete the signed-in browser journey across desktop, mobile and keyboard-only use, with reload, distinct result columns, accessible chart fallback and server-driven backoff. Load-test the polling budget. | [UI layout lines 22–34](../ui/app.py#L22-L34) · [Result lines 115–153](../ui/app.py#L115-L153) · [Polling lines 194–224](../ui/app.py#L194-L224) · [API auto loop](../src/querysmith/api/app.py#L165-L185) |
| Answer quality and conversation continuity · High · P1 | Shape checks detect empty results and suspicious patterns, and one critic classifies a sample. The response is a loose dict and the conversation repository only reads a summary by owner. | A legitimate empty answer can trigger a repair, and a plausible result or caveat can be presented without a reproducible quality judgment. Follow-up context and history are incomplete. | QS-010, QS-012 and QS-015 and QS-020. Test correct, empty, partial, mismatched and ambiguous results with explicit oracles. Prove clarification choice, unchanged intent across repairs, and authorized history on reload or follow-up. | [Shape line 22](../src/querysmith/validation/shape.py#L22) · [Semantic graph line 197](../src/querysmith/agent/graph.py#L197) · [Response line 16](../src/querysmith/api/schemas.py#L16) · [Conversation line 14](../src/querysmith/persistence/conversations.py#L14) |
| Visualization · Medium · P1 | The API validates chart shape and can render self-contained Plotly HTML. The chart validator checks columns and a few downgrade rules, the file is local or tmpfs, and Streamlit renders no chart. | Charts may be lost after restart, inaccessible across replicas, misleading for some data types or invisible to analysts. | QS-013–014. Prove allowed chart retrieval after replica switch and revoke, typed data and accessible table fallback, invalid payload downgrades, and safe browser rendering of labels and tooltips. | [Chart validation line 50](../src/querysmith/visualization/spec.py#L50) · [Renderer line 12](../src/querysmith/visualization/renderer.py#L12) · [Artifact path line 241](../src/querysmith/api/bootstrap.py#L241) · [Chart handler line 217](../src/querysmith/api/app.py#L217) |
| Observability and recovery · High · P0 | Middleware uses literal paths as labels. Queue, policy and deadline metrics are declared but are not updated by those runtime paths. Restore invokes a cleaning import into the provided URL and checks only an Alembic table count. | Metrics cardinality rises with unique requests, alerts can be ineffective, and recovery evidence cannot establish target safety or data and grant integrity. | QS-032 and QS-039. Under a realistic job workload, assert bounded labels, expected trace export and fired alerts. Run a timed restore to an independently verified disposable target with migration, role, data and job assertions. | [Middleware line 69](../src/querysmith/api/app.py#L69) · [Metrics lines 9–20](../src/querysmith/observability/metrics.py#L9-L20) · [Restore lines 3–8](../scripts/backup_verify.sh#L3-L8) |
| Quality and benchmark evidence · High · P1 | Current PostgreSQL coverage checks migration and table existence. The runner delegates expected outcomes and exposes permissive defaults, while its CLI requires an implementation-provided adapter. | Test counts and reported percentages can hide missing execution, unsafe behavior, or absent ground truth. | QS-034–036. Require live-role and process tests in isolation, a first-party adapter with frozen data and independent oracles, complete coverage, and staged reports that tie output correctness and safety to execution evidence. | [Migration test line 16](../tests/integration/test_postgres_contracts.py#L16) · [Eval lines 12–30 and 46–75](../eval/core.py#L46-L75) · [Eval CLI line 14](../eval/runner.py#L14) |
| Documentation and import spacing · Low · P2 | The latest commit introduced whitespace and wording defects in the workflow notes and regrouped imports. | Future readers can misinterpret deadline behavior. Changes to lint baselines may obscure actual functional diffs. | QS-002 and QS-034. Establish clean formatting and trace implementation claims to executed regression tests before changing the workflow. | [Latest diff](https://github.com/OrrysonYU/QuerySmith/commit/bd99dd7879407ba91f50c9fdf708a685a98f54ea) · [Workflow notes lines 3–5](agent-workflow.md#L3-L5) |

### Product experience and event delivery

The Streamlit page uses a wide stock layout with a title, chat composer, status panel and evidence expanders. It hands work to `QuerySmithClient` and maintains the active job and event cursor in session state. The design supports a focused demonstration of one query. Its hierarchy offers little guidance beyond that journey. It has no source browser, conversation list, persistent prompt history, typed input recovery, or chart view. The table discards column and display metadata, and the result path provides limited visual distinction between verified evidence, assumptions and partial results. There is no breakpoint strategy, component library, keyboard focus or status announcement design documented in code. Actual screen-reader, touch and viewport behavior awaits browser tests. [UI composition lines 22–85](../ui/app.py#L22-L85) · [Result and state flow lines 115–224](../ui/app.py#L115-L224) · [HTTP client](../ui/client.py)

**Users do not receive live stage events during graph execution today.** The graph appends numbered events to its in-memory state. The runtime awaits graph completion, then commits the events one by one. A client can see some of that batch just before the job's terminal status is stored. Ordered cursor reads and a unique job and sequence database index provide replay for events that have been committed. A process interruption or graph exception can leave events missing, and the UI's session cursor alone does not support durable conversation resume. The current delivery transport is HTTP polling. Implement live persistence and replay semantics first. Adaptive polling should serve the pilot, with optional SSE if measured UI responsiveness or read amplification requires it. SSE must reuse the same event store and cursor and enforce authorization on reconnection. [Graph event creation](../src/querysmith/agent/graph.py#L59) · [Event persistence timing](../src/querysmith/api/bootstrap.py#L219-L228) · [Trace store](../src/querysmith/observability/trace_events.py#L15-L42) · [Public event route](../src/querysmith/api/app.py#L194-L208) · [Unique event index](../src/querysmith/persistence/models.py#L98-L105)

### Current isolation and supported deployment boundary

| Resource | Current isolation | Required release response |
| --- | --- | --- |
| Data sources and schema | One PostgreSQL source, global table and column policy, and a schema route that discards the principal. | Explicit actor-to-source and schema entitlement checked at browse, submit and execute. Keep the existing API public contract while adding source awareness. [Runtime source and policy](../src/querysmith/api/bootstrap.py#L54-L85) · [Schema route implementation](../src/querysmith/api/bootstrap.py#L149-L169) |
| Database permissions | App and source pools are separate. All source work uses the configured source role. Database-level tenant or principal isolation is outside the current runtime. | Per-source least-privilege credentials and curated grants for pilots. Shared tenancy requires separately verified database, policy and control-plane separation. [Connection manager](../src/querysmith/execution/connection_manager.py#L26-L58) · [Read-only role seed](../infra/docker/chinook/001-init.sql#L21-L25) |
| Jobs, results, events and visualizations | Status, events and charts are gated by job owner. Charts are local files with owner checks at the API route. The UI's shared service key makes its browser sessions one effective API user. | Preserve owner checks and add real browser identity, entitlement rechecks and private durable artifact access. Deny by default on unmatched principal or revoked source. [Status, events and chart](../src/querysmith/api/app.py#L187-L231) · [Shared UI key](../ui/app.py#L11-L12) |
| API credentials and rate limits | The repository looks up individual hashed keys, filters disabled keys and returns scopes. Scopes do not drive authorization, the limiter keys by user within one process, and browser sessions pass one configured service key. | Enforce scoped service keys, revocation and credential rotation. Use named session identities and shared, purpose-specific quotas. [Credential lookup](../src/querysmith/auth/repository.py#L14-L25) · [Authentication dependency](../src/querysmith/api/app.py#L130-L141) |
| Conversations and caches | Conversation summaries query by conversation and owner. Admission does not verify a conversation before storing its reference. The standalone schema cache keys on source name, and the configured runtime bypasses it. | Validate conversation ownership and source entitlement before admission. Separate trusted raw cache storage from derived authorized views. [Chat submission](../src/querysmith/api/app.py#L165-L177) · [Summary store](../src/querysmith/persistence/conversations.py#L14-L25) · [Cache line 24](../src/querysmith/caching/schema_cache.py#L24) |

### Horizontal scaling and rate limiting

The current API cannot safely share one production queue across multiple processes. The semaphore limits active tasks per process. It does not impose a database-wide admission limit or cap queued tasks in process memory. The database job table has durable IDs and status rows, while task ownership, cancellation dispatch and restart recovery are process-local. Startup's blanket running-row update cannot distinguish an orphan from work on another healthy process. Authentication and read-only status can scale separately after the job runner stops being owned by API replicas. [Runner lines 13–52](../src/querysmith/agent/runner.py#L13-L52) · [Reconciliation lines 150–167](../src/querysmith/persistence/jobs.py#L150-L167)

The default token bucket is useful for an isolated single-process demo. It maintains one dictionary per process, refills and checks it after key authentication, and uses each actor's user ID as the key. Entries persist for the life of the process. With multiple replicas, a single user can use multiple buckets and a restart resets enforcement. Polls, schema reads, cancellations, and submissions also draw from the same bucket. Put anonymous and ingress limits at the gateway, and enforce verified actor and source job admission centrally through a transactional control-plane limit for the pilot. Add TTL or bounded retention for quota state. Evaluate a dedicated distributed limiter if measured contention, replicas or request rates exceed the initial design. Acceptance requires concurrent requests across replicas to respect one logical quota and an overload test in which users can still read or cancel admitted jobs. [Rate limiter lines 16–30](../src/querysmith/auth/rate_limit.py#L16-L30) · [Runtime limit line 99](../src/querysmith/api/bootstrap.py#L99) · [Auth and throttling](../src/querysmith/api/app.py#L130-L141)

Treat tenant isolation as a prerequisite when independent customers are served. The initial separate-deployment model requires dedicated control-plane database identities and storage, source credentials, browser origin/session scope, artifact namespaces, audit and backup boundaries for each customer. Verify those boundaries with two isolated staging deployments before serving a second customer. A shared deployment requires an explicit organizational identity and membership model, workspace-bound service credentials and source policies, tenant scoping across all database queries and caches, protected artifacts, tenant-aware rate/usage budgets, and approved cross-tenant denial tests at the API, worker, persistence, database-role, delivery, and operational-backup layers. Decide the dedicated or shared model deliberately at the commercial gate. [Current identity](../src/querysmith/auth/service.py#L12-L15) · [Control-plane schema](../src/querysmith/persistence/models.py) · [Job ownership](../src/querysmith/persistence/jobs.py#L126-L137)

### Visualization across specification, artifact and presentation

The complete path currently ends at the API. The model supplies a Pydantic chart specification. The graph validates referenced fields and applies a limited compatibility check. The runtime can produce a self-contained Plotly HTML file from approved query data and publishes its relative API URL when rendering succeeds. The API resolves the file by query ID and authenticates the owner. In production Compose, the path is mounted as ephemeral storage. Streamlit displays result rows and SQL and never follows the chart URL or renders the spec. [Chart model and rules](../src/querysmith/visualization/spec.py#L23-L65) · [Runtime rendering](../src/querysmith/api/bootstrap.py#L233-L264) · [Artifact response](../src/querysmith/api/app.py#L217-L230) · [Result UI](../ui/app.py#L115-L153)

The spec can reject unknown fields and unsafe title or label text, but it has no data-type and unit contract. The renderer derives a bounded head of the result and ships inline Plotly script and data. A valid spec can still be analytically unsuitable, a file can disappear after restart, and a failed render can yield an absent chart with no visible explanation. QS-013–014 makes chart data, units, ordering, truncation, safe text and fallback behavior explicit. The acceptance journey starts at a question and ends at a meaningful selectable visualization or accessible table, with access verified after a replica switch and data revocation. [Validation and limit](../src/querysmith/visualization/spec.py#L34-L65) · [Plotly rendering](../src/querysmith/visualization/renderer.py#L12-L42) · [Production storage](../infra/deploy/docker-compose.prod.yml#L5)

### AI reliability under failure

The configured deadline does not govern the entire lifecycle. Queue time and early job setup are excluded. The first graph steps check the absolute deadline, while database and provider timeouts operate independently and later stages can still run past it. Cancellation follows the same lifecycle gap. The worker sends task cancellation inside its own process, and the executor propagates the resulting cancellation exception. A cancellation request received by another API process does not interrupt that task through the persisted flag. Prove provider request termination and actual PostgreSQL cancellation separately, and account for provider work already dispatched. [Deadline creation](../src/querysmith/api/bootstrap.py#L171-L225) · [Graph invocation](../src/querysmith/agent/graph.py#L335-L356) · [Cancellation](../src/querysmith/agent/runner.py#L56-L62) · [Executor propagation](../src/querysmith/execution/executor.py#L80-L90)

| Control | What the current runtime enforces | Gap and requirement |
| --- | --- | --- |
| LLM call and token budgets | Provider usage is charged after an HTTP response. The adapter has up to three HTTP attempts in a transport retry cycle and permits a second structured response after malformed content. Budget fields also exist in graph state, separate from the configured adapter context. | Reserve and enforce budgets before *each* dispatch, including transport retries and malformed-output correction. Bound input and completion tokens, define missing usage handling, and measure dispatched, charged and repaired calls separately. [Graph budgets](../src/querysmith/agent/state.py#L35-L54) · [Charge method](../src/querysmith/llm/client.py#L24-L29) · [Adapter](../src/querysmith/llm/adapters/openai_compat.py#L69-L113) |
| Absolute deadline | Runtime starts the default 120-second deadline after the job reaches execution and after some setup. Early graph steps check it. The executor has a separate async timeout and PostgreSQL statement timeout. | Every accepted job needs one persisted deadline from admission. Carry remaining time into graph steps, provider retries, pool acquire, planner calls, rendering and persistence. Test blocked waits and delayed responses past the deadline. [Runtime deadline](../src/querysmith/api/bootstrap.py#L219-L225) · [Graph invocation](../src/querysmith/agent/graph.py#L335-L356) · [Executor timeout](../src/querysmith/execution/executor.py#L55-L59) |
| SQL repair and error classification | Syntax, some database and result errors route to repair. Security blocks exit terminally. The graph counts authorized distinct attempts and has separate branches for resource and semantic repairs. A candidate rejected for parse error never appends to the authorized-attempt list. | Count the initial generation and each repair before authorization. Preserve exact intent, keep infrastructure retry accounting separate, and test each terminal reason and the no-repair invariant for security. [Classifier](../src/querysmith/agent/error_taxonomy.py#L22) · [SQL validation](../src/querysmith/agent/graph.py#L139-L157) · [Repair routing](../src/querysmith/agent/graph.py#L224-L260) |
| Structured output | The adapter requests JSON-schema mode and validates returned content through the selected Pydantic model. It sends a bounded validation-error string in one correction attempt. HTTP response JSON decoding and usage parsing precede that content-validation handler. | Test real provider compatibility, refusals, invalid response JSON, nonconforming usage, and disallowed fields. Return typed safe causes and sanitize correction feedback before sending it. [Adapter lines 48–94](../src/querysmith/llm/adapters/openai_compat.py#L48-L94) |
| Prompt boundaries and provider failure | Versioned Jinja templates render question, SQL, schema and row content as delimited data. Models remain untrusted and emitted SQL must pass policy. Provider timeout, network, 429 and 5xx responses are retried under transport rules, with a generic graph failure for unhandled errors. | Keep the SQL policy independent. Minimize row and schema egress, test direct and indirect instructions in synthetic data, preserve safe stage-specific failure codes, and apply deadline-aware backoff, circuit behavior and cancellation. [Prompt registry](../src/querysmith/llm/prompts/registry.py#L23) · [Row inputs](../src/querysmith/agent/services.py#L117-L149) · [Transport retries](../src/querysmith/llm/adapters/openai_compat.py#L96-L113) |
| Result verification and evidence | Structured shape, model critique and typed analysis are distinct graph stages. Empty results route to semantic failure, and per-job exception handling can return an initial-state-derived terminal response. | Represent validated empty, incomplete or unverified results explicitly. Persist safe failure context as nodes finish. Require independent graded oracles for any production model or prompt revision. [Shape checks](../src/querysmith/validation/shape.py#L22) · [Result routing](../src/querysmith/agent/graph.py#L180-L222) · [Exception handling](../src/querysmith/agent/graph.py#L335-L356) |

## 4. Regression Assessment

The latest commit changed three files. The UI change removed blank lines from the imports and revised a spinner label. The E2E edit removed one blank line and retained its assertions. The agent workflow document gained copy and whitespace issues. Review import and formatting rules on a clean checkout when CI runs. The current working tree also contains existing copy and whitespace changes. Its `git diff --check` printed two trailing-whitespace findings in those local edits. The principal runtime modules have the same contents as in `b3ecb5c`. The observed failed runner jobs and the invalid nightly workflow existed independently of the latest UI patch. [Comparison](https://github.com/OrrysonYU/QuerySmith/compare/b3ecb5c...bd99dd7) · [CI history](https://github.com/OrrysonYU/QuerySmith/actions?query=branch%3Amain)

| Current test assertion | Uncovered path that modernization could break | Required regression test |
| --- | --- | --- |
| ASGI test covers request ID, unauthenticated rejection and successful owner read with the in-memory job repository. Its title mentions ownership. The separate security test directly asserts in-memory cross-user reads and cancels are denied. | Production PostgreSQL scope enforcement, cross-user API access, chart and conversation ownership, request replay under concurrent callers. | Parameterize the public routes with distinct users and scopes against the PostgreSQL-backed runtime. Add an OpenAPI contract diff and response fixture test for supported v1 clients. [API test](../tests/unit/api_test.py#L27) · [Ownership test](../tests/security/test_authz_and_budget.py#L11) |
| Agent graph tests assert mock happy path and policy rejection without repair. The duplicate attempt test constructs a deadline budget and asserts the duplicate hash guard. | Repeated invalid or repeated approved candidates across an entire graph, source timeout, a successful repair, and deadline or interruption during provider I/O. | Script each classified route. Inspect executor and adapter call counts, final error kind, immutable intent, graph event order and the global deadline. [Graph test](../tests/unit/agent/test_graph.py#L84) · [Control tests](../tests/unit/agent/test_controls.py#L15) |
| LLM test validates one successful structured response and token charge. The security budget test calls `charge()` directly. Prompt tests assert templating and data delimiters. | Calls made before budget rejection, adapter retries, missing usage, malformed provider responses and a live model's treatment of untrusted cell data. | Count dispatched requests with a mock transport at a zero budget and over retry sequences. Stage a provider contract suite with approved synthetic cell content and assert blocked data cannot enter results or trigger work. [Provider test](../tests/unit/llm_adapter_test.py#L18) · [Budget test](../tests/security/test_authz_and_budget.py#L21) · [Prompt test](../tests/security/test_prompt_and_logs.py#L8) |
| The 60-case SQL suite checks parser/authorizer verdicts, and separate unit cases confirm LIMIT injection, hashing and rejection. Mock executor tests cover row caps, byte caps and a time limit. | Permission failures in PostgreSQL under the actual runtime role, nested SQL resolution, connection cleanup and database-side cancel. | Keep the corpus, add representative allowed cases, and execute negative privilege and lifecycle contracts only against an isolated seeded database. Assert rejection before source work and server release after cancel or truncation. [SQL corpus](../tests/security/test_sql_corpus.py#L15) · [Policy tests](../tests/unit/policy/test_policy.py#L28) · [Executor tests](../tests/unit/execution/test_executor.py#L31) |
| Integration applies a baseline migration and checks table names. Runner test covers an in-memory job finishing and startup updating an orphan record. | Online migration compatibility, actual unique index races, foreign-key integrity, lease fencing, restart behavior and live event order. | Exercise both old and new schema with representative migrated rows. Run real PostgreSQL and separate API and worker processes with concurrent idempotency, restart, events and cancellation. [Migration test](../tests/integration/test_postgres_contracts.py#L16) · [Runner test](../tests/unit/agent/test_runner.py#L12) |
| Live E2E covers successful SQL and explanation, a blocked and ambiguous question, and two cancel calls that return 200. UI test checks an HTTP path and header. Renderer test checks a Plotly artifact is written. | Cancellation doesn't require a terminal status or a stopped DB statement. No browser journey verifies result columns, chart usability, live progress, reload, accessible navigation, or safe chart rendering. | Run browser and API journeys separately, using deterministic fixtures for required CI. Check visible accessibility semantics and data, reconnect and terminal status, and verify unauthorized chart retrieval on every serving process. [E2E](../tests/e2e/test_full_journeys.py#L37) · [UI client test](../tests/unit/test_ui_client.py#L8) · [Renderer test](../tests/unit/visualization/test_renderer.py#L8) |

Protect behavior during modernization through three layers. First, capture baseline API and schema contracts with a fixed fixture and tests on both the old and new clients. Second, make PostgreSQL, job lifecycle, provider transport, and frontend journeys merge gates for their owning changes. Third, use versioned staged evaluation and deployment drills for releases. Review changes to parser, policy, prompts, job lifecycle, migrations and egress against the relevant layer. Record any deliberate contract change, its migration, and the tests for existing consumers in the release evidence. [Quality gates](#10-quality-gates-and-definition-of-done)

## 5. Target Architecture

| Disposition | Scope |
| --- | --- |
| Preserve | FastAPI resource contracts, LangGraph orchestration, deterministic SQL authorization, read-only PostgreSQL execution, and the existing evaluation corpus. |
| Strengthen | Job and event persistence, schema and source policy, model budgets, result contracts, and deployment and regression evidence. |
| Add | A React/Vite workspace, named browser sessions, independently operated workers, live SSE delivery, and conversation and result views. |

Retain a single durable event log for SSE and polling, and a single authorization boundary for both the legacy and new clients. The worker cutover replaces local job dispatch. Keep the Streamlit client and legacy chart delivery only for documented compatibility consumers during migration. Record architecture approvals in Section 13 and runtime validation in Sections 10 and 12.

### 5.1 Deployment and trust boundaries

The initial pilot supports one organization, one approved PostgreSQL analytic source and one approved model provider. Serve static assets and FastAPI under one origin, with an API process and an independent worker entry point in the same Python artifact. Use PostgreSQL for durable state, job claiming, event replay and transactional admission quotas. Start replica counts at the smallest configuration that meets the approved pilot availability and failure-recovery envelope. Verify two API and two worker replicas in staging to prove correct scaling and recovery. Multiple customer deployments require independent identities, database credentials, secrets, artifact namespaces, audit and recovery boundaries. Shared tenancy requires a separate decision and isolation proof.

```mermaid
flowchart LR
    Analyst["Analyst browser"] --> Edge["TLS ingress"]
    Integration["Scoped service client"] --> Edge
    Edge --> Web["React / TypeScript static frontend"]
    Edge --> API["FastAPI replicas and cookie sessions"]
    API --> Identity["Enterprise OIDC"]
    API --> AppDB[("PostgreSQL control plane")]
    API --> Events["Owned SSE and polling fallback"]
    Events --> AppDB
    Worker["Independent worker replicas"] --> AppDB
    Worker --> Graph["Bounded LangGraph pipeline"]
    Graph --> Model["Approved provider over restricted egress"]
    Graph --> Policy["Deterministic policy and authorized SQL"]
    Policy --> Exec["Capped read-only executor"]
    Exec --> Source[("Approved analytic PostgreSQL source")]
    API --> Observe["Metrics, logs and traces"]
    Worker --> Observe
```

Ship API and worker entry points from the same Python artifact and give each process its own identity, pool and runtime budget. Keep authorization, execution and persistence within this codebase and preserve explicit internal interfaces. Use the composition root to replace local scheduling and wire the catalog, policy, result, and telemetry services. Keep the model outside every privilege decision. Each job records its verified actor, source, resolved intent, effective policy and schema version, deadline and execution epoch. Recheck revocation before claim, source execution and retained result or chart retrieval.

### 5.2 Agent and provider contracts

Preserve interpretation → schema selection → generation → policy → read-only execution → shape validation → semantic critic → analysis → visualization → finalization. The worker owns lifecycle and budget. The graph owns typed stage outputs, reason codes, deterministic routing and the unmodified resolved intent on each repair. A server-generated validated SQL type carries the effective source policy, normalized hash and bounded SQL to the planner and executor. Typed provenance records executed SQL, verified result status, source, model and prompt version, limitations and timing. Emit only safe operational stages to the UI.

Enforce an admission-to-finalization deadline and an explicit finalization interval. Charge candidate attempts before policy evaluation and transport attempts before dispatch. Scope conversation context by actor and source, carry only necessary resolved facts, and check source access on follow-up. Every future graph capability needs enumerated authority, typed inputs and outputs, a deterministic validator, and time and cost budgets. External tool execution stays within preapproved, fixed actions.

Use one approved provider per environment for the first release. Validate the actual model's structured responses, refusals, limits and outages. Align per-call timeouts and retries with remaining job time, respect bounded provider retry hints, and attribute calls, tokens and cost to stage and deployment. Any later fallback must be independently contracted, region and data-policy approved, supported by the same structured schemas, and evaluated on the same fixtures. Record model changes and surface any approved failover in provenance.

### 5.3 API, events and background execution

Keep `/api/v1/chat`, query status, events, cancel, schema and chart routes through migration. Make submissions idempotent by actor with a canonical request fingerprint. An identical replay returns the same job and an inconsistent key reuse returns 409. Validate question size, normalized source and conversation references, options, and access before work is admitted. Use typed statuses, stable safe errors, bounded result and event pages, and ownership checks on every request. Use OpenAPI contract diffing and an explicit migration path for any breaking change. Add per-user conversation operations and typed source, result, validation and visualization metadata.

Use PostgreSQL for durable job admission and claims. Leased workers use short transactions, bounded batches and row locking with skip-locked semantics. Each claim produces a fencing epoch. Heartbeats, progress and final commits require the matching lease. Track whether external work may have occurred. An expired lease before external work may be reassigned within budget. A lease with uncertain provider or query state produces a bounded interruption or an explicitly safe replay. One job has one durable terminal outcome. External calls are separately metered and cannot be assumed to run exactly once.

Persist a safe event with an increasing sequence as each stage finishes. Fence appends by job and execution epoch. Treat stage writes as incremental and commit the terminal result, terminal event and required audit record together. API and worker replicas share the same durable state. Cancel applies a conditional transition or a durable cancel request. The owning worker checks it at stage boundaries and during long I/O, propagates cancellation to the source and adapter, and records the outcome. Replays return the recorded state. Terminal state is immutable.

Prefer SSE for browser progress. Add an owner-checked route such as `GET /api/v1/queries/{id}/events/stream` backed by committed events. For the first connection use a sequence cursor. On reconnect support `Last-Event-ID`. Use the sequence as the SSE ID and dedupe client-side by query ID and sequence. Send heartbeats, bound subscriptions, close on terminal status, and recheck session and source authorization during the stream. Do not keep a PostgreSQL connection checked out for each open browser. Use indexed replay, bounded backfill, and an optional shared wake-up mechanism whose notification loss cannot lose an event. When the cursor is outside the retention window, reconcile the UI against an owned status snapshot. Preserve `GET /events?after=` as the adaptive polling fallback and for service clients. Document ingress buffering, idle timeouts, download and stream limits, and the absence of privileged tokens in browser URLs. [Existing event route](../src/querysmith/api/app.py#L194-L208) · [Event store](../src/querysmith/observability/trace_events.py#L15-L42)

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as FastAPI
    participant P as PostgreSQL
    participant W as Worker
    B->>A: Submit using session and idempotency key
    A->>P: Commit admission, deadline and audit
    A-->>B: Return job ID
    W->>P: Claim with lease and fencing epoch
    B->>A: Subscribe with last seen sequence
    loop Each stage
        W->>P: Commit fenced progress and safe event
        A-->>B: Replay and emit event by sequence
    end
    W->>P: Commit terminal job, result and audit
    A-->>B: Deliver terminal event
    B->>A: Retrieve authorized typed result
```

### 5.4 Control-plane data, identity and operations

Retain PostgreSQL, async SQLAlchemy, asyncpg source pools, and Alembic. Separate source, control-plane access, migration and recovery identities. Budget replicas × process pool size below available connections with reserved migration, telemetry and recovery capacity. Give claim, replay, user-history and retention scans measured indexes. Use short app-database transactions and keep provider and source I/O outside queue locks. Add immutable migrations and expand/backfill/validate/contract steps, with compatibility checks for old and new API versions. Give retained results, chart data, conversations and audit records explicit lifecycles.

Use same-origin browser sessions anchored to enterprise OIDC, with server-issued `Secure`, `HttpOnly` cookies, CSRF protection and key rotation. Keep service clients on independently scoped and revocable API keys. Derive identity and source permission server-side. Enforce source grants and owner checks at the API, SQL policy, and database-role boundaries. Require explicit browser origins if cross-origin deployment is necessary, keep credentials out of JS, and verify approved headers on UI, API, and chart artifact paths.

Serve validated chart specs and approved result data through the API. Render them with fixed chart mappings in the client and preserve a table for any unsupported or partial visualization. Protect artifacts and exports as result data with independent authorization, expiry and deletion. Do not execute model-generated HTML, JavaScript or Python.

Operate private metrics and health endpoints behind the deployment boundary. Correlate API, worker, model, database and chart stages with safe trace IDs. Alert on queue age, budget exhaustion, saturation, source and provider health, safety and audit failures, and recovery freshness. Use temporary staging environments and immutable image promotion, deployed PostgreSQL with managed backups where available, and assessed TLS ingress. Inspect and rehearse recovery before exposing real data.

## 6. UI/UX Transformation Strategy

### 6.1 Frontend options

| Criterion | React, TypeScript and Vite | Next.js with React and TypeScript | Modernized Streamlit |
| --- | --- | --- | --- |
| Maintainability | Clear browser client with FastAPI as authority. The team maintains routing and data access conventions. | Strong framework conventions. Server/client boundaries and data fetching model introduce a second set of runtime decisions alongside FastAPI. | Fewer languages. Bespoke interaction, rerun behavior and shared widget state become harder to isolate as the surface grows. |
| Component reuse | React components and a tokenized style layer fit a reusable workspace, charts and compact evidence panels. | Shares React component reuse and can package server-rendered layouts. | Reuses Python functions and widgets. Custom layout and interactivity increasingly require component bridges. |
| Performance | Static assets can be cached. Lazy-load the result and chart code. Interactive data needs a live API session. | Server rendering can improve first content for public pages and can introduce server and hydration costs. A cache policy must protect private analytical responses. | Fast to prototype. Script reruns and per-session server execution increase contention. The current status and event loop is particularly chatty. |
| Deployment | Deploy the static build separately and route API and auth through the same browser origin. | Full server features need a Node runtime and security and deployment ownership. Static export removes much of that rationale for this authenticated workspace. | Single additional Python service with Streamlit session and proxy constraints on scaling. |
| Developer experience | TypeScript strict mode, rapid local Vite build, typed API tooling and independent web test loop. Requires frontend expertise. | Integrated router, metadata and framework tooling. Next-specific request and cache semantics add learning and verification effort. | Familiar to Python engineers and efficient for Python previews. Browser state and visual behavior are less direct to control. |
| API integration | OpenAPI-generated browser types, cookie credentials, CSRF and native SSE through a same-origin ingress. | Can implement a server-side BFF or proxy. The team must coordinate auth, streaming and schemas across two server applications. | Existing HTTPX boundary is useful. The shared service key and activity model require foundational changes for enterprise browser users. |
| Testing | Vitest, Testing Library, Playwright, contract fixtures and visual comparison integrate well with typed components. | Similar tools plus server-route, render-mode and framework cache tests. | Existing HTTPX test covers the client. Streamlit component and browser tests can supplement it, with fewer options for granular reuse. |
| Accessibility | Can choose accessible headless controls and manage focus, live regions and keyboard interactions explicitly. | Same React capabilities with additional route and render transitions to verify. | Built-in widgets provide a base. Deep focus, responsive layout, live announcements and chart alternatives are harder to tailor. |
| Product scale | Supports authenticated interactive workspaces with independent deploys and gradual feature boundaries. | Stronger fit if SSR, a public content product or a Node-based BFF becomes a requirement. | Good for a private engineering tool or limited internal console. Current architectural constraints rise with multi-user analytics. |

**Recommendation** React, TypeScript and Vite for the first product web client. The authenticated product needs rich client interaction and reliable backend contracts. It currently has no SSR or separate Node BFF requirement. Preserve Streamlit as a compatibility and synthetic support client while the new workspace earns conformance through the same API. The prototype should verify the session and SSE path, bundle size, chart performance, and keyboard behavior before the choice is finalized. See ADR-01 and ADR-02.

### 6.2 Information architecture and interaction

- **Application shell** Global navigation to Workspace, Recent Queries and Settings. The workspace header shows the active organization and authorized source, source freshness, and account settings. Operator-only source management appears when an authorized backend capability exists. For the pilot, existing sources can be provisioned by operators and exposed in a read-only catalog.
- **Navigation and history** A sidebar lists recent conversations, offers create, search or filter when supported, and links to saved job records. Recent Queries reads a paginated server history scoped to the actor and source. Routes support reload and deep links when allowed. Unavailable or revoked history has a clear state.
- **Query workspace** The conversation thread contains analyst questions, assistant replies and clarification cards. Starter questions are curated for the current authorized source. The composer validates size, preserves the draft through transient errors, and uses an idempotency key when the user retries. A compact status strip and expandable execution timeline expose queue, safe stages, elapsed time and cancellation. Repair steps explain operational reasons in plain language.
- **Analytical workspace** Each answer opens with an evidence-backed executive summary and key findings. Chart and table tabs sit beside visible units, row counts, freshness and truncation. An evidence pane shows executed SQL, title and provenance, timings, attempts, validation outcomes, assumptions, caveats and safe security-block or provider explanations. Constrained actions include copy SQL, retry, clarify, switch representation and export when authorized.
- **Layout** Use a desktop conversation rail, main thread and optional right evidence pane. At wide desktop sizes give SQL and tables enough horizontal space without forcing them into tiles. On medium screens collapse the evidence pane into a drawer or tab. On phones use one surface at a time, accessible drawers for navigation and evidence, sticky composer and status controls, and local horizontal scrolling for wide tables or code.

### 6.3 Design system

Use a workbench hierarchy with neutral surfaces and one reserved accent. Analyst questions, result cards and execution evidence should have consistent boundaries and density. Reserve saturation for interactions and status. Prefer line separation, typography and spacing for hierarchy. Provide always-visible evidence affordances and plain-language labels on degraded states.

| Token family | Proposed starting values and behavior |
| --- | --- |
| Color | Neutral page `#F6F8FB`, surface `#FFFFFF`, text `#152238`, secondary text `#45556C`, border `#D7DFEA`, accent `#2259BA`, focus `#2058BF`. Separate success, caution and error tokens for fill, border and text. Pair each semantic color with words or symbols. Verify contrast in actual combinations and provide distinct series colors and line patterns. |
| Typography | Inter for interface and tables. IBM Plex Mono for SQL and identifiers. Use 14–16 px body, 12–13 px metadata with adequate contrast, and 20–28 px headings as a starting scale. Use tabular numerals for quantities, compact line wraps, and user zoom up to 200%. |
| Spacing and density | Base spacing 4 px, with increments of 8, 12, 16, 24 and 32 px. Provide compact data rows with a comfortable default for instructions. Keep frequent controls easy to reach and use adequate target sizes on touch. |
| Grid and breakpoints | Start with 360, 768, 1024 and 1280 px test widths. Use content-fit grids, a collapsible 240–280 px conversation rail and a resizable or collapsible evidence pane. Avoid page-wide overflow. |
| Elevation and motion | Use borders for sections, a modest raised layer for transient panels, and a clear modal overlay for confirmation. Respect reduced-motion settings. Keep skeleton layouts stable and announce busy state without repeated updates. |
| Interaction states | Define default, hover, focus-visible, active, checked, disabled, busy, invalid, stale, permission denied and retryable. Use semantic keyboard controls and restore focus on drawer or dialog close. Keep destructive actions explicit and cancellable. |

A product and design review should verify typography and hierarchy on a real conversation with tables, a chart and caveats. Verify keyboard navigation, focus order, a screen-reader run, reduced motion, contrast and touch in the supported browsers. WCAG 2.2 AA is the design target.

### 6.4 Component hierarchy and ownership

```text
AppShell
  Sidebar → ConversationList
  WorkspaceHeader
  QueryWorkspace → ChatThread → ChatMessage
                            → ClarificationCard
                            → ResultOverview → InsightCard, CaveatsPanel
                                             → VisualizationPanel → ChartRenderer, DataTable
                                             → SqlInspectionPanel → SqlViewer
                 → QueryComposer → SuggestedQuestions
                 → QueryStatusIndicator
                 → AgentExecutionTimeline → AgentExecutionStep
  Shared feedback → ErrorState, EmptyState, LoadingSkeleton,
                    ToastNotifications, ConfirmationDialog
```

Treat a name as a component boundary only where it has reuse, a separate accessible contract or meaningful test surface. Keep single-use layout fragments close to their parent until they earn extraction.

| Component | Purpose and responsibility | Inputs and outputs | State and interactions | Relationship and required test |
| --- | --- | --- | --- | --- |
| AppShell | Own routes, chrome, skip link and error boundary. | Session summary and active route in. Navigation and logout actions out. | Drawer visibility, route focus and mobile layout. | Hosts Sidebar and WorkspaceHeader. Test gated route, logout, focus restoration and no session bleed. |
| Sidebar | Navigate primary areas and history on desktop or mobile. | Authorized destinations, active route and history controls in. Selection and drawer-close actions out. | Expansion, keyboard nav, active-route semantics. | Hosts ConversationList. Test responsive collapse, current-page indicator and hidden unauthorized links. |
| WorkspaceHeader | Show organization, source, status and settings. | Allowed source summaries and selected context in. Source selection and settings intents out. | Source picker, freshness and degraded state. | AppShell consumer. Test allowed selection with keyboard, no invalid options and stale status. |
| ConversationList | Browse and manage owned conversations. | Cursor page and selected ID in. Select, load, rename or archive intents out. | Loading, empty, optimistic pending and cursor state. | Sidebar and server cache. Test paging, rename rejection and refresh selection. |
| ChatThread | Order conversation turns and preserve reading position. | Typed turn page, active query status and permissions in. Load older and user action intents out. | Scroll anchoring, live message and focus policy. | Hosts ChatMessage and ClarificationCard. Test reconnect replay and no duplicate turn. |
| ChatMessage | Present analyst text, safe assistant content or result reference. | Typed role, content, result and state in. Inspect, retry or copy intent out. | Disclosure and pending action only. | ChatThread item. Test unsafe text rendering, source labels and keyboard action. |
| QueryComposer | Submit a validated question for a selected source and thread. | Draft, source, restrictions and submit status in. Submit and cancel-intent events out. | Form draft, validation, IME handling and idempotent retry. | Uses SuggestedQuestions and application submit hook. Test keyboard, invalid text, double submit and failed retry. |
| SuggestedQuestions | Offer relevant starting prompts. | Curated scoped prompts in. Select-to-fill event out. | Focus and empty state. Selection fills the draft with explicit submit. | QueryComposer child. Test source changes and keyboard selection. |
| QueryStatusIndicator | Summarize durable state and available actions. | Job status, timestamps, safe cause and cancel capability in. Cancel or inspect action out. | Pending cancel and timed duration display. | Timeline summary. Test every status, timer lifecycle and accessible announcements. |
| AgentExecutionTimeline | Show ordered safe stages and timing. | Sequence events, terminal status and connection state in. Expand or reconnect action out. | Open stages, reconnect and stale cursor recovery. | Receives deduped events and renders steps. Test missing event, replay, live ordering and terminal. |
| AgentExecutionStep | Render single safe stage information. | Stage type, timing, outcome and safe metadata in. Optional disclosure action out. | Expanded state and status semantics. | Timeline child. Test noncolor cues, safe fields and retry reasoning. |
| ResultOverview | Present the verified answer, quality level and evidence entry points. | Result envelope, provenance and permissions in. View/tab/inspect actions out. | Selected view, warning state and result loading. | Hosts insight, chart, table and evidence. Test success, empty, partial and unauthorized states. |
| InsightCard | Explain one verified numerical or qualitative finding. | Typed fact, unit and result reference in. Inspect evidence action out. | Focus or optional disclosure. | ResultOverview child. Test formatted numbers, source link and long labels. |
| VisualizationPanel | Switch and explain chart and table representations. | Validated view model, bounded data, export capability in. View and export actions out. | Selected tab, chart loading, fallback and errors. | Owns ChartRenderer and DataTable. Test data parity, keyboard tabs and fallback. |
| ChartRenderer | Map approved chart types to a trusted library. | Validated spec, dataset and viewport in. Chart selection events or safe failures out. | Responsive sizing and library lifecycle. | VisualizationPanel child. Test type allowlist, limits, axis formatting and failure recovery. |
| DataTable | Present typed columns and paginated data. | Schema, row page, cursor and formatting rules in. Page and sort requests out. | Page, accessible headers and local scroll. | Chart alternative and independent result view. Test units, nulls, ordering, truncation and keyboard navigation. |
| SqlViewer | Show authorized executed SQL with syntax highlighting and copy. | SQL text and copy permission in. Copy event out. | Copy feedback and code expansion. | SqlInspectionPanel child. Test escaping, responsiveness and redacted disclosures. |
| SqlInspectionPanel | Present SQL, safe attempts, validation and execution metadata. | Provenance, ordered attempt summaries and SQL capability in. Expand and inspect actions out. | Tabs and visible capped content. | Accessible from ResultOverview and timeline. Test policy block with no unauthorized SQL and missing legacy evidence. |
| CaveatsPanel | Surface data limitations, assumptions and warning severity. | Safe caveats and verification state in. Optional disclosure action out. | Persistent critical caveat and expandable details. | ResultOverview child. Test visible partial and ambiguous caveats and screen-reader labels. |
| ClarificationCard | Resolve an ambiguous request interactively. | Typed question, choices and prior context in. Clarify or dismiss intent out. | Choice focus, pending submit and retries. | ChatThread child with QueryComposer fallback. Test ownership, valid options and preserved intent. |
| ErrorState | Explain safe errors and a useful next action. | Typed code, retry capability and correlation ID in. Retry or contact action out. | Pending retry and focus. | Shared feedback. Test 401, 403, 404, 409, 429 and 503 messaging with mocked API. |
| EmptyState | Explain an empty list, result or source selection. | Domain reason and optional permitted action in. Action out. | Stateless content and focusable action. | Shared feedback. Test genuine empty and denied states have distinct copy. |
| LoadingSkeleton | Preserve layout while a page or panel loads. | Variant and busy flag in. No domain events. | Reduced motion and accessible busy indicators. | Shared feedback. Test no layout jump when content arrives. |
| ToastNotifications | Communicate nonblocking status changes. | Bounded typed notice queue in. Dismiss acknowledgement out. | Dedupe, timeout and live region. | Shell-level service. Test that important errors remain available outside a transient toast. |
| ConfirmationDialog | Require explicit confirmation for materially disruptive actions. | Action, consequence and pending state in. Confirm or dismiss out. | Focus trap, cancel on Escape, prevent duplicate submit. | Shared primitive for archive or destructive actions. Test focus return and focused cancel. |

### 6.5 Frontend engineering and migration

Use TypeScript strict mode and generated OpenAPI types and client calls. Follow versioned schemas with a contract-drift CI check. Separate presentational components, application route and workflow composition, pure domain reducers, API transport, and cache or session state. Store server data in a query cache such as TanStack Query after evaluating it in the prototype. Keep drafts, focus and disclosure local, route selection in the URL, and auth in the session boundary. Start with accessible primitives, typed form validation and a top-level plus panel-level error boundary. A stale or failed connection must preserve existing visible evidence and expose a reconnect control.

Build in vertical slices. Freeze the existing HTTP behavior and establish deterministic fixtures, then deploy the new client against those contracts in staging. Add OIDC, conversation and result views, and SSE as compatible backend capabilities land. Use cohort or ingress routing to promote the client. Keep the Streamlit console private with synthetic data until it can use per-user auth. Roll back client routing without changing backend agent state. Release changes to shared API schemas with both clients covered.

Use Vitest and React Testing Library for pure state and component behavior, a mocked HTTP layer for integration, and Playwright for actual user journeys, keyboard navigation, browser routing and SSE interruption. Add axe-based accessibility scans as one layer and do manual focus and screen-reader checks. Run Chromium, Firefox and WebKit on an intentional supported matrix. Capture deterministic visual fixtures for desktop, narrow layouts, status, errors and long chart labels, with reviewed baselines and tolerant dynamic regions. Build the frontend separately and serve through the same TLS origin as the FastAPI browser session. The client receives no service or database credentials.

### 6.6 Visualization engineering

| Renderer | Benefits | Trade-offs |
| --- | --- | --- |
| Plotly.js with a fixed mapper | Familiar interaction and strong continuity with the existing Plotly types and server renderer. Suitable for line, bar, scatter and basic pie views. | Evaluate bundle and redraw costs, accessible fallbacks and responsive sizing. Use a narrow import and controlled output. |
| Vega-Lite with a restricted translation layer | Expressive declarative grammar and strong composability. | Raw specs can contain transforms or external data. A dedicated allowlist and mapping layer would be needed. |
| Apache ECharts with a fixed mapper | Rich interactive types and configurable layout. | Requires a new adapter and parity decisions for current Plotly charts. Security, browser and accessibility performance must be verified. |
| Continue server HTML | Reuses current artifact path and renderer. | Expands the need for protected storage and script isolation, and gives the client less control over accessibility, sizing and interaction. |

Start with lazy-loaded Plotly.js mapped from QuerySmith's own validated spec. Allow bar, horizontal bar, line and scatter in the pilot, with a table fallback. Enable pie only for small, appropriate category sets with agreed dimensional and labeling rules. Reject missing fields, incompatible sequences, unsupported data types, remote URLs, expressions, arbitrary styles, templates or any executable output. Format values from source-approved typed data, with explicit units, time zones, axis labels, legends, missing values, sort rules and point limit. Keep table and chart source values consistent and disclose any subset. Provide responsive sizing, keyboard-accessible table and summary, and a useful empty or unsupported view. Consider authorized PNG and sanitized CSV export after access, retention and deletion controls pass. Prefer stable data and spec endpoints for charts, with separately authorized legacy HTML support only where needed.

## 7. Engineering Workstreams

P0 identifies the decisions, security, durability and operating foundations required before real-data use. P1 identifies mandatory pilot product capabilities or release evidence, including the new UI and its acceptance suite. P0 completion relies on P0 prerequisites. P2 is follow-up value after release assurance. P3 is discretionary. Effort bands measure relative complexity. XS is a narrow config or documentation task, S a single surface, M a component with integration, L a cross-boundary change with significant verification, and XL a multi-role workstream. Dependency lines may explicitly separate work that can start against a fixture or interface from checks needed to close the task.

| Workstream and lead | Objective, scope and repository problem | Proposed solution and technical tasks | Deliverables and dependencies | Risks, required tests and acceptance | Priority and effort |
| --- | --- | --- | --- | --- | --- |
| WS-01 · Engineering Baseline and CI Stabilization · Platform and QA | Establish a runnable assessment baseline. GitHub runners were locked, the nightly condition was rejected, and the packaging and migration path have gaps. | Restore runner access, correct job conditions and migration target, and build and smoke real API and UI artifacts. QS-001–003. | Green clean-SHA quality lanes, isolated migration logs, and packaged smoke manifest. Needs repository owner access. | Risk is a false green via skipped setup. Verify started jobs, explicit isolated targets, all six prompts and a packaged mock query. | P0 · M |
| WS-02 · Product Design and UI/UX Architecture · Product and design | Design an analyst workflow around the one-query Streamlit console. Scope navigation, source selection, history, evidence and degraded states. | Validate personas and scope, compare frontends, prototype the shell, and define information hierarchy and accessibility. QS-004–005. | Signed product decision, state catalog, responsive layouts, component and usability requirements. Needs product and data owner input. | Risk is expanding past the core workflow. Test moderated ask→clarify→inspect at representative widths with keyboard and screen reader. | P0/P1 · M |
| WS-03 · Frontend Foundation and Design System · Frontend and design | Establish a separately deployable frontend. Current UI has limited reusable browser components and a synchronous Python API client. | Build typed React/Vite client, token layer, route and session boundaries, and accessible feedback components. QS-006–007. | New web workspace with build, code-generated contracts and documented components. Needs WS-02 and the WS-06 contract snapshot. | Contract drift and dependency bloat. Require strict types, visual token consistency, accessible states and deterministic testing. | P1 · L |
| WS-04 · Query Workspace and Interactive Components · Frontend | Deliver a durable analyst workspace. Current st.session_state holds one active job, and no conversation recovery exists. | Connect composer, suggestions, job status, history, clarification and activity timeline. QS-009 and QS-011. | Query and conversation surfaces with stable navigation, event cursor and cancellation. Needs WS-03 and relevant WS-06 and WS-08 APIs. | Races, stale status and duplicate submit. Verify two users, reload, lost network, resubmission and cancellation across replicas. | P1 · L |
| WS-05 · Visualization and Analytical Results Experience · Frontend and AI | Deliver usable evidence and analytics where the browser currently shows rows and no chart. | Bound and validate typed chart data, map with a trusted renderer, show chart/table, SQL, validation and caveats. QS-013–014. | Chart data contract, fixed renderer and result/evidence workspace. Needs typed results, allowed source and artifact rules, and web foundation. | Chart values can misrepresent data or lose access. Require golden chart parity, fallback, safe rendering, authorization and replica survival. | P1 · L |
| WS-06 · Backend API and Event Architecture · Backend | Preserve consumer contracts while correcting loose responses, absent conversation endpoints and delayed progress. | Type v1 contracts, scope conversations, deliver typed results, persist and stream ordered events with polling fallback. QS-010, QS-012, QS-015–017. | Versioned OpenAPI, result and history endpoints, live-with-resume events and compatible clients. Needs WS-07 result contract, WS-08 queue and WS-09 identity. | Schema breaks, lost or repeated events and exposed history. Contract, ownership, reconnect and atomic terminal tests are required. | P0/P1 · XL |
| WS-07 · Agent Reliability and Orchestration · AI and backend | Enforce the bounded trust pipeline where current budgets, deadline and model retries only partly cover runtime. | Carry global deadline, count and classify attempts, dispatch through budgeted provider adapters, derive grounded analytics and provenance. QS-018–020. | Typed graph outcomes, policy-approved egress, transport contract and verification output. Needs WS-08 lifecycle and WS-09 authorization and catalog. | Time and cost overruns, false verified answers. Test every failure path, no repair for policy block, live provider contract and result oracles. | P0/P1 · XL |
| WS-08 · Background Jobs and Scalability · Backend and DB | Make admission and execution survive multiple processes, crashes and restart. The job table persists status and local tasks own work. | Add transactional admission and idempotency, leased workers, fencing, shutdown and cancellation. QS-021–023. | Additive migration, worker entry point, compatible API and durable recovery. Needs WS-01 packaging and WS-06 control contract. | Duplicate work, deadlock and stale ownership. Acceptance requires two API and two worker processes with repeat, kill and recovery tests. | P0 · XL |
| WS-09 · Database, Multi-Tenancy and Security · Security and data engineering | Enforce identity, privileges, database and provider data boundaries where runtime currently uses static policy and one source role. | OIDC and scoped service credentials, secure SQL and source roles, consistent schema, privacy, audit and retention, isolation and quotas. QS-008 and QS-024–031. | Auth and source policy, security evidence, provider and tenancy decisions, migration and audit contracts. Needs WS-02 scope, CI, and WS-08 transactional primitives. | Cross-principal disclosure or unauthorized SQL blocks release. Verify real DB roles, browser auth, credential rotation, cross-customer behavior, scoped artifacts and egress. | P0 · XL |
| WS-10 · Observability and Operational Readiness · SRE | Replace partial runtime telemetry with safe evidence and measurable capacity. | Bound metrics cardinality, wire logs/tracing/alerts, develop load and incident runs. QS-032–033. | Dated dashboards, alert proof, operating envelope and owned playbooks. Needs event, provider and worker instrumentation plus staging. | Missing signals and noisy sampling. Require injected alerts, trace export, safe cardinality and staged soak results. | P0/P1 · L |
| WS-11 · Testing, Evaluation and Regression Automation · QA and AI | Prove behavior in the actual packaged application and measure analytical quality. | Add layered deterministic tests, browser and accessibility coverage, first-party benchmark adapter and oracles. QS-034–036. | Quality gates and redacted comparison reports. Needs WS-01 CI and progressive interfaces across the programme. | Tests can prove a mock but miss production behavior. Require real PostgreSQL, browser and staged provider evidence with full coverage accounting. | P0/P1 · XL |
| WS-12 · Deployment, Release Engineering and Production Certification · Platform and product | Promote immutable artifacts, validate recovery, and certify named pilot capacity. Current Compose and restore script describe only part of that path. | Separate environments, deploy hardened process roles, verify migration and rollback, and collect release evidence and sign-off. QS-037–040. | Staged deployment, supply-chain evidence, isolated restore drill and production decision record. Needs WS-01, WS-08, WS-09, WS-10 and WS-11 gates. | Irreversible schema change, bad restore target or unsupported go-live. Verify digest parity, two release runs, restore timing and rollback before exposure. | P0/P1 · XL |

### Security and compliance control evidence

Treat authorization, SQL isolation, credential exposure, customer separation and critical audit integrity as release-blocking. Use vetted synthetic data in required tests. Run security integration on isolated infrastructure and role configurations representative of production.

| Control | Required verification and evidence | Task |
| --- | --- | --- |
| 1. Authentication and sessions | Assert OIDC issuer and subject binding, session expiration, logout, valid callback, rejection of invalid or replayed callback, cookie flags and session lifetime across API replicas. | QS-008 |
| 2. Role-based authorization | Test route × scope × role × source, including denial for revoked permissions and a support role without a data entitlement. Verify resource IDs cannot disclose existence. | QS-024 |
| 3. Tenant isolation | Run two customer deployments and verify distinct DB identities, domains, storage, secrets, audit, backups and incident access. Gate shared tenancy on a dedicated cross-tenant suite at every layer. | QS-030 |
| 4. API-key lifecycle | Verify one-time display, Argon2-based verification, revocation propagation, bounded rotation window, audit, and absence of raw keys in storage and logs. | QS-024 |
| 5. Secret storage and egress | Scan tracked sources and images, keep real secrets in the deployed manager, verify restricted runtime secret access and provider DNS or network policy, then exercise rotation on staging. | QS-028, QS-038 |
| 6. SQL injection and unauthorized statements | Preserve deterministic parser and authorizer corpus. Assert safe parameter handling where the app issues its own SQL, accepted SQL shapes, denial of unapproved relations and nonread operations without executing them, and terminal policy routing. | QS-025, QS-034 |
| 7. Direct prompt injection | Apply synthetic untrusted requests and malformed model responses. Assert only approved tool and SQL paths are reachable and model instructions never change authorizations or resource budgets. | QS-018, QS-028 |
| 8. Indirect injection in DB contents | Query a synthetic fixture containing untrusted cells through the full graph. Verify representation as bounded data, approved model egress and no privilege change or unsafe rendered output. | QS-028, QS-036 |
| 9. Read-only database roles | Prove distinct app, migrator and source roles, read-only source transactions, explicit approved grants and absence of forbidden rights. Verify cleanup and timeout on the real driver. | QS-025, QS-026 |
| 10. Log and trace exposure | Feed sensitive synthetic fields through API, job, provider errors and chart output. Search application, proxy and collector logs and traces for fixture values and confirm redaction with correlation intact. | QS-028, QS-032 |
| 11. Sensitive model inputs | Inspect outbound request fixtures for field-, row- and byte-level policies, provider region and endpoint, and denial when data classification is unavailable. | QS-028, QS-019 |
| 12. Chart access and safety | Verify owner and source checks on data, legacy HTML and export, expiry and deletion, restart behavior, CSP and safe rendering of title, labels and cell text. | QS-013, QS-030 |
| 13. CSRF and browser sessions | Exercise cross-origin mutations, mismatched CSRF state, session expiration and logout. Verify state-changing routes enforce the policy with valid same-origin browsing intact. | QS-008, QS-035 |
| 14. CORS, TLS and response headers | Check deployed origin allowlist, credential policy, restrictive CSP, framing, content type and referrer behavior. Check prohibited direct service access and verify TLS at ingress. | QS-008, QS-037 |
| 15. Distributed rate limiting | Send concurrent actor and source traffic to two API replicas, verify one quota and bounded retry hints, and prove authorized status and cancel operations remain available under load. | QS-031, QS-033 |
| 16. Dependency vulnerabilities | Scan pinned runtime and frontend graphs and containers. Record SBOM, the vulnerability decision and owner, and gate critical or exploitable findings. | QS-038 |
| 17. Container hardening | Test non-root process identity, filesystem write allowances, dropped capabilities, secret isolation, private ports, resource caps and approved artifact signatures. | QS-037, QS-038 |
| 18. Audit trails and retention | Prove required events, actor/action attribution and append permissions. Inject database or sink outages, retry exports, and verify expiry and restore without conflicting with required records. | QS-029, QS-039 |

Record deployment regions, customer roles and contracts, data classes, model subprocessors, retention and deletion policy, export rights, and incident obligations. The repository alone establishes no specific legal applicability. Have a privacy specialist determine which market and data-handling obligations apply, such as GDPR or UK GDPR, Kenya's Data Protection Act, US state laws, sector rules, contractual residency, and transfer requirements. The engineering backlog covers inventory, minimization, access logs, deletion, subprocessor review and incident processes as controls. Record legal requirements separately once verified and convert them into measurable release evidence.

## 8. Detailed Task Register

Files name the expected implementation locations. Items marked **New** are proposed paths or artifacts. Workstream and task scope apply to the later authorized programme.

### QS-001 · Restore executable GitHub Actions evidence

- **Workstream** WS-01 · **Priority** P0 · **Effort** S
- **Technical specification** Have the repository owner clear the confirmed account billing lock. Verify each existing required job starts on a fresh SHA, and record its stage and conclusion in the baseline evidence.
- **Files/components affected** Existing .github/workflows/ci.yml and GitHub Actions account settings.
- **Dependencies** None.
- **Acceptance criteria** The quality, PostgreSQL and image jobs each acquire a runner. Record the run URL and actual job results.
- **Regression tests** Runner-start smoke and audit of skipped or never-started jobs.

### QS-002 · Correct CI environment and workflow logic

- **Workstream** WS-01 · **Priority** P0 · **Effort** M
- **Technical specification** Validate both workflows. Replace the nightly job-level secret expression with environment-scoped step checks. Use one isolated CI migration DSN for Alembic and tests, avoiding a text substitution. Keep secret-free PR lanes separate from staged provider evaluation.
- **Files/components affected** Existing .github/workflows/ci.yml, .github/workflows/nightly-eval.yml, alembic.ini and migrations/env.py.
- **Dependencies** QS-001 for hosted proof.
- **Acceptance criteria** CI passes lint, format, typing, deterministic tests and upgrade/downgrade/upgrade against the intended PostgreSQL 16 service. Missing required evidence has a distinct failed or blocked outcome.
- **Regression tests** Workflow validation, wrong-target guard, clean-checkout CI and nightly no-credential path.

### QS-003 · Package and smoke a complete runtime

- **Workstream** WS-01 · **Priority** P0 · **Effort** M
- **Technical specification** Ship prompt resources with the installed distribution or copy immutable assets to the runtime image. Make resolution independent of working directory. Produce a migration artifact and scripted synthetic provider fixture, build API and UI images from clean contexts, and capture dependency versions.
- **Files/components affected** Existing pyproject.toml, infra/docker/Dockerfile, infra/docker/Dockerfile.ui, .dockerignore, prompts/, src/querysmith/llm/ and src/querysmith/api/bootstrap.py. New smoke fixture and packaging tests.
- **Dependencies** QS-002.
- **Acceptance criteria** All six prompts resolve from the built artifact. Migration, API startup and a synthetic query complete without a source checkout mounted. Both image digests and dependency versions are recorded.
- **Regression tests** Wheel/image smoke from a neutral working directory, offline migration check and restricted image filesystem test.

### QS-004 · Confirm release personas and architectural assumptions

- **Workstream** WS-02 · **Priority** P0 · **Effort** S
- **Technical specification** Agree on an analyst and operator journey, dedicated organization deployments, source onboarding, identity provider, applicable jurisdictions and data categories, API compatibility, and the outcomes for the pilot. Record the decisions and anything assigned for specialist review.
- **Files/components affected** Existing docs/architecture.md and this plan as inputs. New decision and product records.
- **Dependencies** None.
- **Acceptance criteria** A dated owner-approved decision record identifies the initial user roles, permitted sources and data classes, tenant boundary, identity provider, release gates and pilot use case. Each unresolved legal or hosting decision has an owner and due gate.
- **Regression tests** Walk representative scenarios against role, source and data assumptions.

### QS-005 · Design the analyst workspace and interaction states

- **Workstream** WS-02 · **Priority** P1 · **Effort** M
- **Technical specification** Prototype navigation, recent query and conversation history, source context, responsive composer, status/timeline, results, evidence and degraded states. Specify visual tokens and component acceptance criteria. Validate a real user journey and keyboard operation.
- **Files/components affected** Existing ui/app.py and docs/api.md as references. New design specification and prototype artifacts during implementation.
- **Dependencies** QS-004.
- **Acceptance criteria** Clickable fixtures cover ask, clarification, SQL inspection and each named job/result state at 360, 768 and 1280 px. In the proposed five-person usability check, at least four participants complete each core action unaided. Record the sample and observations. Approve any alternate sample or threshold before testing.
- **Regression tests** Moderated scenarios, keyboard walkthrough, viewport and contrast review.

### QS-006 · Create the browser client foundation

- **Workstream** WS-03 · **Priority** P1 · **Effort** M
- **Technical specification** Set up an independently built React/Vite/TypeScript client with strict typing, existing API fixtures, generated OpenAPI types, same-origin transport, route and session boundaries, and isolated server-state caching. Pin and scan frontend dependencies.
- **Files/components affected** New web/ workspace with application, domain, API and feature modules. Existing docs/api.md and src/querysmith/api/schemas.py as contract inputs.
- **Dependencies** QS-004, QS-015 contract snapshot.
- **Acceptance criteria** The pinned build, typecheck and OpenAPI drift checks pass. The fixture-backed shell renders login and permission-denied states, and the web bundle contains zero service or database fixture secrets. QS-035 verifies the live staging client.
- **Regression tests** Typecheck, contract drift, route smoke, session separation and asset build tests.

### QS-007 · Implement reusable accessible UI patterns

- **Workstream** WS-03 · **Priority** P1 · **Effort** M
- **Technical specification** Create typed tokens and tested shell, navigation, field, status, dialog, skeleton, toast, and error or empty primitives. Keep feature state out of common primitives and include keyboard support and stable layouts.
- **Files/components affected** New web/ design-system and component test modules.
- **Dependencies** QS-005, QS-006.
- **Acceptance criteria** The component suite exercises every documented state and snapshots at 360, 768 and 1280 px. Keyboard checks reach every critical action in the specified focus order. Shared primitives report zero serious or critical axe violations in those fixtures.
- **Regression tests** Testing Library, axe, manually verified focus and deterministic snapshots at 360, 768 and 1280 px.

### QS-008 · Implement browser identity and session boundary

- **Workstream** WS-09 · **Priority** P0 · **Effort** L
- **Technical specification** Integrate enterprise OIDC, verify issuer, audience, state, nonce and PKCE as appropriate, map stable principal identities, and issue revocable server-managed sessions in Secure HttpOnly cookies. Add expiry, logout, CSRF and same-origin checks. Keep browser and service credential flows explicit.
- **Files/components affected** Existing src/querysmith/auth/, src/querysmith/api/app.py and src/querysmith/core/config.py. New session and OIDC modules and additive migration if needed.
- **Dependencies** QS-004, QS-024.
- **Acceptance criteria** Two browser sessions through two API replicas resolve to distinct test identities and expected source access. Expiry, logout and credential revocation deny subsequent requests. The browser bundle, storage and URLs contain zero service or database fixture secrets.
- **Regression tests** OIDC callback fixtures, CSRF and origin denial, expired or replayed session, two-user E2E, logs and bundle secret scan.

### QS-009 · Implement query composer and durable lifecycle view

- **Workstream** WS-04 · **Priority** P1 · **Effort** M
- **Technical specification** Build source-aware question composition, starter questions, draft recovery, idempotent submission, progress, reconnect and cancel controls. Validate all states against fixtures first. This task owns the browser subscription and binds it to the transport delivered by QS-017.
- **Files/components affected** New web/ query feature. Existing ui/client.py as API compatibility reference.
- **Dependencies** Start the fixture build after QS-006, QS-007 and the QS-015 snapshot. Complete live verification after QS-017 and QS-023.
- **Acceptance criteria** Playwright fixtures assert pending, blocked, failed, cancelled and reconnect states. Against two API replicas, retry and double-submit map to one job ID and cancellation displays the stored terminal state.
- **Regression tests** Component form and IME tests, API contract fixtures, browser double-submit, cancel and reconnect.

### QS-010 · Add owned conversation and history contracts

- **Workstream** WS-06 · **Priority** P1 · **Effort** L
- **Technical specification** Add paginated conversation create, list, get, rename and archive APIs and owned recent queries. Validate source and conversation ownership at admission. Persist bounded resolved context and enforce policy on reuse. Define retention and migration for legacy references.
- **Files/components affected** Existing src/querysmith/persistence/conversations.py, persistence/models.py, api/app.py and agent/services.py within src/querysmith/. New additive migration and conversation models where needed.
- **Dependencies** QS-015, QS-020, QS-021, QS-024, QS-027, QS-029.
- **Acceptance criteria** Two sessions for one actor reopen the same conversation. A typed clarification records one linked turn. A revoked source or foreign-owner reference returns the documented denial and creates zero jobs. A cursor traversal contains each expected eligible row once.
- **Regression tests** PostgreSQL FK and ownership integration, revoked source, mixed old/new rows, cursor and follow-up fixtures.

### QS-011 · Build threaded conversations and clarification

- **Workstream** WS-04 · **Priority** P1 · **Effort** M
- **Technical specification** Connect history and deep links to server data, render typed turns and structured answers, and send clarification as a new server-linked turn. Preserve cursor and scroll, recover stale or deleted conversations, and avoid sensitive shared cache state.
- **Files/components affected** New web/ conversation and workspace features. Existing UI and API docs as compatibility references.
- **Dependencies** QS-007, QS-009, QS-010.
- **Acceptance criteria** The staged browser suite passes create, bookmark resume, clarification and archive, including reload between turns. A different actor or revoked source cannot open the thread, and zero protected messages are rendered after denial.
- **Regression tests** Browser refresh, two-user navigation, history paging, lost-network retry and keyboard clarification.

### QS-012 · Publish typed results and provenance

- **Workstream** WS-06 · **Priority** P1 · **Effort** M
- **Technical specification** Define response variants for verified, empty, limited and failed outcomes, typed columns, paginated data, facts, caveats, authorized SQL and source/schema/model provenance. Keep the existing v1 reader contract through a compatibility layer.
- **Files/components affected** Existing src/querysmith/api/schemas.py, api/app.py, api/bootstrap.py and agent/models.py within src/querysmith/. New result contract and fixtures if needed.
- **Dependencies** QS-015, QS-020, QS-024.
- **Acceptance criteria** Legacy and typed contract fixtures agree on status for verified, empty, limited and failed results. Pages respect the configured row cap. Source or owner denial returns zero stored rows for old and new records.
- **Regression tests** Schema diff, mixed legacy/new data, precision and timezone serialization, revocation and pagination.

### QS-013 · Validate chart data and render through a fixed mapping

- **Workstream** WS-05 · **Priority** P1 · **Effort** L
- **Technical specification** Extend the spec with allowed field types, labels, units, legend, ordering, point bounds, and data reduction. Lazily load a fixed Plotly.js mapper in the product UI. Return approved data and spec through owner-checked APIs. Define safe fallback and deferred export approval.
- **Files/components affected** Existing src/querysmith/visualization/spec.py, visualization/renderer.py and api/app.py within src/querysmith/. New web/ chart adapter and chart data contract as needed.
- **Dependencies** QS-006, QS-012, QS-024.
- **Acceptance criteria** Both API replicas return the same bounded and authorized dataset and spec after restart. The chart fixture asserts field, value and unit parity, renders a labeled fallback table and executes zero model-provided scripts or external chart URLs.
- **Regression tests** Corrupt spec, unsafe labels, nullable and mixed types, point cap, cache isolation, replica switch and role revocation. QS-030 and QS-035 cover release-wide namespace and storage isolation.

### QS-014 · Build analytical results and query inspection workspace

- **Workstream** WS-05 · **Priority** P1 · **Effort** M
- **Technical specification** Render evidence-backed summary, typed insights, chart/table switch, row cards, assumptions, caveats and metadata. Add syntax-highlighted copyable authorized SQL and safe attempt and validation explanations with responsive behavior.
- **Files/components affected** New web/ result, table and inspection features. Existing ui/app.py is the compatibility client.
- **Dependencies** QS-007, QS-012, QS-013.
- **Acceptance criteria** At 360, 768, 1024 and 1280 px, browser fixtures assert the summary, chart or table, authorized SQL, caveats and metadata. Empty and partial fixtures display their expected label and next action. Keyboard navigation reaches each panel and table and chart values match the typed fixture.
- **Regression tests** Browser visual baselines, keyboard chart/tab navigation, table/SQL parity, unsafe Markdown and unauthorized inspection tests. QS-035 verifies presentation inside the live thread from QS-011.

### QS-015 · Freeze and type the v1 API control contract

- **Workstream** WS-06 · **Priority** P0 · **Effort** M
- **Technical specification** Snapshot OpenAPI and behavioral fixtures. Give submit, status, events, cancel, schema and probes typed request, response and error models. Validate references and payload bounds, publish consistent statuses and retry hints, preserve existing v1 semantics or negotiate additive changes. Replace tight auto polling with bounded adaptive waits.
- **Files/components affected** Existing src/querysmith/api/app.py, src/querysmith/api/schemas.py, docs/api.md and tests/unit/api_test.py. New contract fixtures.
- **Dependencies** Capture the local contract snapshot after QS-004. Complete hosted compatibility verification after QS-002.
- **Acceptance criteria** The legacy HTTPX client and a contract fixture consumer pass v1 compatibility checks. Documented status and error bodies match the fixtures. A capped auto-mode test measures status p95 against Section 10. QS-035 verifies the new browser client.
- **Regression tests** OpenAPI diff, 200/401/403/404/409/422/429/503 contract, schema drift and polling load tests.

### QS-016 · Persist progress incrementally and fence event ordering

- **Workstream** WS-06 · **Priority** P0 · **Effort** L
- **Technical specification** Commit typed safe events by stage with monotonically increasing per-job sequence and execution epoch. Keep index-backed ordered cursor reads and idempotent appends. Atomically write terminal status, result pointer and terminal event with required audit.
- **Files/components affected** Existing src/querysmith/agent/graph.py, src/querysmith/observability/trace_events.py, src/querysmith/api/bootstrap.py and persistence models. New additive migration if needed.
- **Dependencies** QS-021, QS-022, QS-029.
- **Acceptance criteria** A controlled job publishes its first committed stage before terminal status. After duplicate append, worker interruption and cursor replay, both APIs return the same ordered, deduplicated committed events and matching terminal result and audit identifiers.
- **Regression tests** Interrupt between stages, race duplicate appends, restart worker, expire cursors and replay from known sequence.

### QS-017 · Deliver live SSE and keep polling compatibility

- **Workstream** WS-06 · **Priority** P1 · **Effort** L
- **Technical specification** Provide ownership-checked SSE using per-job sequence IDs, Last-Event-ID, bounded replay and heartbeats. Revalidate session and source access during streaming. Serve fallback polling from the same event log and configure ingress for streaming. QS-009 owns browser subscription behavior.
- **Files/components affected** Existing src/querysmith/api/app.py, src/querysmith/observability/trace_events.py and infra/deploy/Caddyfile or selected ingress. New API transport tests.
- **Dependencies** QS-008, QS-015, QS-016, QS-037 for ingress proof.
- **Acceptance criteria** Both API replicas replay the same event sequence. A fixture subscriber reconnects from a committed cursor and reconstructs the remaining ordered sequence. Revocation ends delivery within the configured recheck interval. Idle subscriptions hold zero dedicated database connections.
- **Regression tests** Transport reconnect, replay, revocation, stale cursor and fallback tests plus connection and throughput measurement. QS-009 and QS-035 test browser deduplication and recovery.

### QS-018 · Enforce one deadline and bounded agent attempts

- **Workstream** WS-07 · **Priority** P0 · **Effort** L
- **Technical specification** Start deadline on admission and propagate remaining time through queue, graph, source and finalization. Count candidate attempts before validation, dedupe normalized authorized SQL and preserve hard repair class ceilings. Persist typed terminal causes and keep resolved intent across repair.
- **Files/components affected** Existing src/querysmith/agent/graph.py, agent/state.py, agent/budgets.py, agent/error_taxonomy.py and api/bootstrap.py within src/querysmith/.
- **Dependencies** QS-021, QS-022, QS-023, QS-025, QS-026.
- **Acceptance criteria** A timed-out fixture records the expected terminal reason within its deadline and finalization window when PostgreSQL is available. The outage fixture recovers the job when persistence returns. SQL attempts, repairs and source calls respect configured caps. Policy denial causes zero repairs and executions. QS-019 verifies provider dispatch budgets.
- **Regression tests** Freeze clock for edge cases, inject slow I/O and parse failures, assert state and call counts through the graph and worker.

### QS-019 · Bound provider retries, structured outputs and spend

- **Workstream** WS-07 · **Priority** P0 · **Effort** L
- **Technical specification** Reserve call and token budgets before dispatch including retries. Use bounded completion and response sizes, reconcile usage, classify provider refusal and malformed data, honor capped retry hints, and sanitize correction feedback. Test template contracts with deterministic transport fixtures and define equivalence gates before any fallback. QS-036 verifies the approved live model.
- **Files/components affected** Existing src/querysmith/llm/client.py, llm/adapters/openai_compat.py, llm/adapters/glm.py, llm/factory.py and prompts/. New provider contract fixtures.
- **Dependencies** QS-003, QS-018, QS-028.
- **Acceptance criteria** Transport fixtures prove zero dispatch after exhaustion, a usage record or conservative estimate for every dispatched call, and the expected typed outcome for each provider error. Each template schema passes its transport contract suite. QS-036 validates the approved live model.
- **Regression tests** HTTP transport mocks for 429/5xx, timeouts, malformed content and missing usage. QS-036 runs the protected live-provider smoke.

### QS-020 · Make intent, verification and analytical facts explicit

- **Workstream** WS-07 · **Priority** P1 · **Effort** L
- **Technical specification** Extend typed intent for units, date and aggregation. Define typed clarification questions and allowed replies. Validate results deterministically where possible. Classify empty, suspicious, truncated and insufficient outputs. Constrain critique and analysis to approved evidence and keep typed provenance through repair.
- **Files/components affected** Existing src/querysmith/agent/models.py, agent/services.py, agent/graph.py, validation/shape.py, validation/semantic.py and prompts/ within repository.
- **Dependencies** QS-018, QS-019, QS-027, QS-028.
- **Acceptance criteria** Golden fixtures match expected rows, facts and provenance. Ambiguous intent emits the typed clarification contract and triggers zero source queries. Empty, suspicious and partial fixtures match the expected verification outcome, caveats and permitted claims.
- **Regression tests** Golden joins, aggregation, units, date and partial/empty cases plus distinct no-repair security outcome.

### QS-021 · Add transactional admission and a compatible queue schema

- **Workstream** WS-08 · **Priority** P0 · **Effort** L
- **Technical specification** Extend query rows with deadline, source, policy version, fingerprint, claim and fencing fields. Implement atomic user-key idempotency and a bounded global queue with status/time indexes. Preserve legacy job visibility across migration. Use the existing audit table to commit required admission records atomically with job creation.
- **Files/components affected** Existing src/querysmith/persistence/models.py, persistence/jobs.py and migrations/versions/0001_baseline.py as baseline. New incremental migration and PostgreSQL tests.
- **Dependencies** QS-002, QS-015, QS-024.
- **Acceptance criteria** Concurrent duplicate submissions to two API replicas create exactly one job and one admission audit record. Conflicting reuse returns 409. The global queue respects its cap and migration fixtures retain legacy terminal results and queued visibility.
- **Regression tests** Concurrency, rollback, mixed-schema compatibility, backfill and realistic EXPLAIN on claim/admission indexes.

### QS-022 · Run independent leased worker processes

- **Workstream** WS-08 · **Priority** P0 · **Effort** L
- **Technical specification** Claim eligible jobs in short PostgreSQL transactions using row locks and SKIP LOCKED. Add ownership token and epoch, heartbeat, expired claim recovery and graceful drain. Fence all writes and distinguish a safe restart before external work from uncertain external execution.
- **Files/components affected** Existing src/querysmith/agent/runner.py, persistence/jobs.py and api/bootstrap.py within src/querysmith/. New worker entry point and job lifecycle tests.
- **Dependencies** QS-003, QS-021.
- **Acceptance criteria** In disposable PostgreSQL, two workers competing for one job produce exactly one active lease. Worker kill or lease expiry reaches the configured recovery or interruption outcome. Every stale terminal write is denied. QS-037 proves staging topology.
- **Regression tests** Forced worker kill, lease expiry during provider I/O, clock skew, blocked lock, clean shutdown and recovery races.

### QS-023 · Propagate durable cancellation across replicas

- **Workstream** WS-08 · **Priority** P0 · **Effort** M
- **Technical specification** Use status-conditional transactions for queue cancellation and running flags. Reconcile terminal races and repeat calls. Workers watch and propagate cancel to active I/O, limit cleanup time, and publish one terminal state and safe reason.
- **Files/components affected** Existing src/querysmith/api/app.py, agent/runner.py, persistence/jobs.py and execution/postgres.py within src/querysmith/.
- **Dependencies** QS-015, QS-021, QS-022, QS-026.
- **Acceptance criteria** The race suite asserts the stored outcome for queued, provider, active SQL and post-completion cancellation through either API process. Active SQL cancellation stops the server statement and releases pool capacity.
- **Regression tests** Cross-process cancel race, cancelled-before-start, repeated attempts, asyncpg cleanup and client disconnect.

### QS-024 · Enforce scoped service keys and RBAC

- **Workstream** WS-09 · **Priority** P0 · **Effort** L
- **Technical specification** Define analyst, operator, service and administrative permissions with explicit source grants. Enforce key scope, key issue/rotate/disable, ownership and access checks on every route and job. Ensure a shared key is never accepted as browser identity.
- **Files/components affected** Existing src/querysmith/auth/, src/querysmith/api/app.py, persistence/models.py and scripts/bootstrap_admin.py. New additive grants or identity migration.
- **Dependencies** QS-004, QS-002.
- **Acceptance criteria** The existing route and source permission matrix returns the exact authorized result or documented denial. Foreign owners receive zero protected fields, revoked service keys fail, and admin access to data requires a separate grant.
- **Regression tests** Route × role matrix, duplicate generated key, rotation window, revoke, multi-process access and audited key operations.

### QS-025 · Resolve authorized SQL scopes and prove DB-role separation

- **Workstream** WS-09 · **Priority** P0 · **Effort** L
- **Technical specification** Make SQLGlot authorization scope-aware and align allowed relations, columns and safe function identities with PostgreSQL. Revalidate rewritten and repaired SQL. Provision independent source roles, explicit supported views and grants, TLS and a fixed search path. Keep source and app control roles separate.
- **Files/components affected** Existing src/querysmith/policy/, execution/connection_manager.py, execution/postgres.py and infra/docker/chinook/001-init.sql. New isolated role integration fixtures.
- **Dependencies** QS-002, QS-024.
- **Acceptance criteria** The approved PostgreSQL fixture corpus matches every allowed or denied expectation. Unresolved and denied candidates record zero executions. Direct source-role tests allow approved reads and deny tested writes and unauthorized relation or column reads.
- **Regression tests** Existing 60-case corpus, PostgreSQL semantics and safe/denied permissions matrix, policy terminal routing without repair.

### QS-026 · Enforce source query resource bounds and cleanup

- **Workstream** WS-09 · **Priority** P0 · **Effort** M
- **Technical specification** Wire optional EXPLAIN estimation on an authorized statement, source-specific thresholds and a short planning budget. Cap acquisition, locks, statements, streamed rows and actual serializable bytes. Close cursor and transaction deterministically.
- **Files/components affected** Existing src/querysmith/policy/cost.py, execution/connection_manager.py, execution/executor.py and execution/postgres.py within src/querysmith/.
- **Dependencies** QS-025.
- **Acceptance criteria** Capture zero planner calls for unauthorized SQL and sources with estimation disabled. Enabled sources honor planner, acquire and statement timeouts and row and byte caps. Pool capacity recovers after cancel, limit and timeout.
- **Regression tests** Real source pool exhaustion, slow EXPLAIN, byte and type variance, long query, physical cancel and cursor release tests.

### QS-027 · Wire versioned schema catalog and single permission projection

- **Workstream** WS-09 · **Priority** P0 · **Effort** L
- **Technical specification** Use SchemaCatalogService consistently for API schema and worker retrieval. Record per-source versions, primary and foreign key semantics and policy versions. Serialize refreshes, preserve safe enrichment, invalidate on drift, and project actor visibility for API, prompt and policy.
- **Files/components affected** Existing src/querysmith/schema_intel/, src/querysmith/caching/schema_cache.py and src/querysmith/api/bootstrap.py. New PostgreSQL schema drift fixtures.
- **Dependencies** QS-024, QS-025, QS-026.
- **Acceptance criteria** API and worker resolve the same fixture catalog version. Captured schema input excludes every denied or revoked field. Composite FK and add/drop/grant fixtures match expected catalog identities and versions.
- **Regression tests** DDL, composite and duplicate constraint names, cache isolation, stale snapshot and concurrent refresh tests.

### QS-028 · Minimize provider egress and verify application data controls

- **Workstream** WS-09 · **Priority** P0 · **Effort** L
- **Technical specification** Inventory prompts, metadata, SQL literals, result cells and summaries. Enforce approved source data classes, masking, field and byte limits, provider endpoint allowlist, restricted network egress and safe formatting before prompts. Record jurisdiction, region and provider approvals.
- **Files/components affected** Existing src/querysmith/agent/services.py, src/querysmith/llm/, prompts/, docs/security.md and core/config.py. New classifier or policy binding and egress fixtures.
- **Dependencies** QS-004, QS-024, QS-025, QS-027.
- **Acceptance criteria** An isolated recording transport captures only approved provider fields, versions and payload sizes, with zero prohibited fixture values. Unknown lineage is denied. Untrusted question and cell fixtures cannot change privileges or trigger unapproved operations.
- **Regression tests** Synthetic data redaction, egress domain restrictions, direct and indirect injection, unsafe model and oversized-payload tests.

### QS-029 · Make audit and retention durable

- **Workstream** WS-09 · **Priority** P0 · **Effort** L
- **Technical specification** Preserve the transactional admission audit from QS-021. Expose a terminal audit write that QS-016 can use within its transaction. Bound allowlisted event data, protect audit rows, and add durable external export when required. Apply approved retention and deletion policy.
- **Files/components affected** Existing src/querysmith/observability/audit.py, persistence/models.py, api/bootstrap.py and persistence/attempts.py within src/querysmith/. New migration and controlled purge/export jobs as needed.
- **Dependencies** QS-021, QS-022, QS-028.
- **Acceptance criteria** Injected failure rolls back a test state change and its audit together. The application role cannot overwrite protected audit. Retention fixtures delete due records, preserve required audit and legal holds, and export zero barred fields.
- **Regression tests** Audit write failure, export retry, overwrite denial, artifact deletion, restore and retention boundary fixtures.

### QS-030 · Certify organization and artifact isolation

- **Workstream** WS-09 · **Priority** P0 · **Effort** M
- **Technical specification** Certify two dedicated deployments with separate identities, sources, credentials, browser sessions, artifact namespaces, audit and backups. Use existing artifact routes and isolation fixtures for baseline certification. Repeat tests on new product routes in QS-035 and verify restore isolation in QS-039.
- **Files/components affected** Existing auth, source runtime, persistence models, chart route and deployment configuration. New isolation fixtures and operators' provisioning policy.
- **Dependencies** QS-008, QS-024, QS-027, QS-029, QS-037.
- **Acceptance criteria** Two staged test installations deny every cross-customer request in the isolation matrix and expose zero foreign data, credentials, schemas, charts, audit or backup access. Evidence identifies the installations and storage identities. Release tests repeat the matrix for each exposed product route.
- **Regression tests** Cross-environment identity, URL and storage checks, entitlement changes and isolated restore tests.

### QS-031 · Apply quotas across processes and protect request classes

- **Workstream** WS-09 · **Priority** P0 · **Effort** M
- **Technical specification** Place pre-auth limits at ingress and centralize authenticated admission by user, source and organization. Separate status, event and cancel traffic from costly submissions. Bound quota memory/state and handle backing-store failure safely.
- **Files/components affected** Existing src/querysmith/auth/rate_limit.py, src/querysmith/api/app.py and worker admission. New ingress rule definitions or deployment config where selected.
- **Dependencies** QS-021, QS-023, QS-024.
- **Acceptance criteria** Concurrent traffic to two API replicas respects one actor and source quota. A saturated source returns 429 and Retry-After. Authorized status and cancellation still pass and a second source admits work within its quota.
- **Regression tests** Concurrent actor and source quota tests, restart, backing store failover, quota reset and source fairness.

### QS-032 · Wire bounded metrics, traces and allowlisted logging

- **Workstream** WS-10 · **Priority** P0 · **Effort** L
- **Technical specification** Use route templates and bounded labels. Add metrics for queue age, lease health, provider stages and budgets, pool saturation, policy, deadlines and audit. Export batched correlated traces and sanitize application and third-party logs. Protect endpoints and test alerts.
- **Files/components affected** Existing src/querysmith/core/logging.py, src/querysmith/observability/, src/querysmith/api/app.py and infra/monitoring/. New staging dashboard and alert tests.
- **Dependencies** QS-016, QS-019, QS-022, QS-029, QS-037.
- **Acceptance criteria** Staged API and worker traces share job and request correlation. Unique job IDs add zero per-job route labels. Each injected timeout, backlog and audit failure fires and clears its named alert, and telemetry captures zero prohibited fields.
- **Regression tests** Telemetry content, collector timeout and flush, cardinality load, alert rule and connection tests.

### QS-033 · Measure capacity and rehearse incident response

- **Workstream** WS-10 · **Priority** P1 · **Effort** L
- **Technical specification** Run step, burst and soak load using a realistic query mix, percentile thresholds and controlled dependency degradation. Size web, API, worker and DB pools. Estimate monthly platform cost for the pilot and an agreed growth scenario, including compute, PostgreSQL storage and I/O, backups, ingress and egress, telemetry, model usage and support hours. Separate fixed deployment cost from incremental customer and query cost. Compare options that meet the same isolation and recovery requirements. Write escalation runbooks for source or provider failures, quota saturation and queue recovery.
- **Files/components affected** Existing docs/runbook.md, docs/troubleshooting.md, infra/monitoring/. New workload scenarios, cost estimate and incident-drill records.
- **Dependencies** QS-014, QS-017, QS-019, QS-026, QS-031, QS-032, QS-037.
- **Acceptance criteria** Run the approved pilot scenarios in Section 10 and record counts, p95s, pool usage, provider usage and the pass or fail for each threshold. Report rejected overload traffic separately and demonstrate that existing status and cancel calls pass. Record one incident drill, named alert owners, and a dated estimate with prices, utilization, per-customer cost and budget. Run the expansion test before increasing supported load. Reassess an added service only when measurements and the cost comparison support it.
- **Regression tests** Pool exhaustion, slow model, oversized results, event throughput, render latency, long queries and two-replica soak.

### QS-034 · Build deterministic system and security regression gates

- **Workstream** WS-11 · **Priority** P0 · **Effort** L
- **Technical specification** Expand existing tests with graph route, role, idempotency, PostgreSQL lifecycle, adapter failure and migration compatibility checks. Build synthetic full-stack tests through packaged entry points and assert contract, state and source execution invariants.
- **Files/components affected** Existing tests/unit/, tests/integration/, tests/security/, tests/e2e/ and .github/workflows/ci.yml. New fixture data and PG suites.
- **Dependencies** Start after QS-002 and QS-003. Complete integration sign-off after QS-008, QS-016, QS-019, QS-023, QS-030 and QS-031.
- **Acceptance criteria** All named core backend and security cases in Section 10 pass against reproducible fixtures and disposable PostgreSQL. Required PR jobs run with zero live provider credentials.
- **Regression tests** SQL corpus, all classified graph routes, PostgreSQL grants, multi-worker recovery, typed API and schema parity.

### QS-035 · Add browser, accessibility and visual regression gates

- **Workstream** WS-11 · **Priority** P1 · **Effort** L
- **Technical specification** Use Playwright for the complete question-to-chart-and-SQL journey and the failure and security paths. Add component and mocked integration coverage, supported browser and viewport runs, axe scans, manual focus and assistive-technology checks, and reviewed visual baselines.
- **Files/components affected** New web/ test suites and browser fixtures. Existing tests/e2e/test_full_journeys.py and .github/workflows/ci.yml for coordination.
- **Dependencies** QS-007, QS-011, QS-014, QS-017, QS-034.
- **Acceptance criteria** Playwright passes every required pilot journey in the declared browser and viewport matrix against the staged build, including same-origin deployment, two-user denial, live events and recovery. New result and event endpoints pass the customer isolation matrix. Covered flows have zero serious or critical axe findings and zero unreviewed visual diffs. Cancel asserts a terminal result and stopped database work.
- **Regression tests** Refresh, SSE resume, route switching, isolated users, chart fallback, responsive thresholds and keyboard E2E.

### QS-036 · Materialize reproducible evaluation and promotion thresholds

- **Workstream** WS-11 · **Priority** P1 · **Effort** L
- **Technical specification** Add a first-party adapter, frozen seed and independently reviewed result oracles for 60 regular and 15 adversarial cases. Calculate intent, correctness, unsafe execution, repair, unsupported claims, visualization and cost results from evidence with explicit denominators. Store a dated baseline.
- **Files/components affected** Existing eval/core.py, eval/runner.py, eval/report.py, eval/datasets/ and nightly workflow. New first-party adapter, oracle fixtures and expected policy traces.
- **Dependencies** QS-019, QS-020, QS-028, QS-034.
- **Acceptance criteria** Two staged runs cover every required case for the approved model, source and prompts. Record oracle results and exact denominators. Apply thresholds from the frozen benchmark manifest before either run. Zero unauthorized executions or cross-principal disclosures are allowed. Missing oracle or safety evidence fails the gate.
- **Regression tests** Report arithmetic, dataset reproducibility, missing evidence, model and prompt regression, chart data correctness and safe provider capture.

### QS-037 · Build the environment and health contract

- **Workstream** WS-12 · **Priority** P0 · **Effort** L
- **Technical specification** Define local, CI, staging and production profiles. Stage FastAPI and workers with private PostgreSQL, bounded probes, TLS ingress and a minimal static fixture over the intended browser origin. Keep API readiness tied to API and database health. Report worker availability separately and reject new submissions while no healthy worker can claim them. Verify the product web artifact in QS-035.
- **Files/components affected** Existing docker-compose.yml, docker-compose.full.yml, infra/deploy/, src/querysmith/api/app.py and src/querysmith/api/bootstrap.py. New platform manifests as required.
- **Dependencies** Start after QS-003 and QS-022. Verify access during a worker outage after QS-023.
- **Acceptance criteria** The recorded artifact digests start with non-development credentials in clean staging. Liveness is 200 during a PostgreSQL outage. API readiness returns 503 for an unavailable database or wrong revision, then 200 after recovery. With workers unavailable and the database healthy, submission returns 503 and authorized status and queued cancellation still work. TLS and same-origin fixture tests pass.
- **Regression tests** Isolated stack smoke, failing dependency, startup and recovery, TLS and direct-port exposure tests.

### QS-038 · Secure the supply chain and verify release promotion

- **Workstream** WS-12 · **Priority** P0 · **Effort** M
- **Technical specification** Pin inputs and transitive dependencies, generate SBOM and attest images, scan source and runtime assets, run as non-root with controlled write surfaces and separate secrets, and promote immutable artifacts through authorized environments.
- **Files/components affected** Existing pyproject.toml, infra/docker/, .dockerignore, .github/workflows/ and infra/deploy/. New build provenance and release workflow definitions as needed.
- **Dependencies** QS-002, QS-003, QS-037.
- **Acceptance criteria** API and worker attestations identify tested artifacts, required scans pass or have approved exceptions, and the credential isolation check passes. Provide the same attestation workflow for the product web assets and verify their final digest in QS-040.
- **Regression tests** Image signature/digest verify, secret scan, non-root and read-only runtime, SBOM and dependency policy tests.

### QS-039 · Prove compatible migration, rollback and recovery

- **Workstream** WS-12 · **Priority** P0 · **Effort** L
- **Technical specification** Use a dedicated predeploy migrator, additive schema and compatibility windows. Guard backup restoration with explicit disposable identity and no source-target collision. Verify exact migration head, critical data and role invariants, artifact access and safe worker restart.
- **Files/components affected** Existing migrations/, alembic.ini, scripts/backup_verify.sh and docs/deployment.md. New staging drill and migration compatibility tests.
- **Dependencies** QS-021, QS-029, QS-037, QS-038.
- **Acceptance criteria** A staging canary rolls back to the recorded compatible digest. An isolated restore meets approved control-plane RPO and RTO, contains expected grants and records, and passes target isolation checks before workers resume.
- **Regression tests** Deploy and rollback matrix, migration interruption, restore collision guard, point-in-time recovery and reconciliation.

### QS-040 · Certify the release and operate a controlled pilot

- **Workstream** WS-12 · **Priority** P1 · **Effort** M
- **Technical specification** Collect named evidence for functionality, accessibility, AI evaluation, isolation, load, alerting, recovery, on-call and security review. Release only to approved cohorts and data sources. Track pilot outcomes and record commercial approval or remaining blockers.
- **Files/components affected** Existing docs/readiness-review.md and this plan as references. New release evidence and owner sign-off records in the authorized implementation phase.
- **Dependencies** QS-030, QS-031, QS-033, QS-035, QS-036, QS-038, QS-039.
- **Acceptance criteria** Before real-data pilot use, record passing evidence for Gates 0–3 against one immutable candidate, including the product web digest and approved sources. At pilot exit, compare observed outcomes, cost and incident evidence with approved thresholds and record the Gate 4 go/no-go.
- **Regression tests** Two consecutive release-candidate runs, go/no-go exercise, audit evidence review, rollback and support handoff.

## 9. Phased Implementation Roadmap

The numbered phases group related work. The dependencies in Section 8 govern start and completion order. Start the UI and platform tracks in parallel and reserve frontend capacity from product design through pilot verification. The first implementation estimate assumes a backend/AI lead, a backend/data or QA engineer, a frontend engineer with design support, and a platform/SRE contributor. Re-estimate after Phase 0. Billing recovery, identity provider access, and privacy and source approvals have external lead times.

| Phase and objective | Tasks and dependencies | Deliverables and exit criteria | Risks and parallel work |
| --- | --- | --- | --- |
| 0 · Repository baseline and CI stabilization | QS-001–003. Owner access is required for hosted runner evidence. | Fresh baseline, two images, isolated migration record, and end-to-end synthetic smoke. CI jobs execute and pass on one known SHA. | Billing is external. Start product discovery, repository contract capture and test design in parallel. |
| 1 · Architecture decisions and product design | QS-004–005 and QS-015 contract discovery, with provider and data scope input. | Reviewed ADRs, experience prototype, supported analyst flows, source and tenancy policies, and first API compatibility snapshot. | Late access decisions can change scope. Design and API fixtures can progress against synthetic sources. |
| 2 · Frontend foundation and design system | Start QS-006 on the QS-015 contract snapshot. QS-007 also needs the responsive states from QS-005. | Build a fixture-backed static shell independently. Generate client types and pass token, component and route tests. | Contract churn. Develop mock transports in parallel with the runtime API. |
| 3 · Query workspace and user experience | Build the QS-009 fixture workflow first. Complete live submission and cancellation after QS-017 and QS-023. Connect QS-011 to the QS-010 history and typed clarification contracts. | Demonstrate ask, progress, cancel and reconnect with fixtures early. Deliver named-user ask, clarify and resume on the staged API for QS-035. | Mock flows can hide races. Iterate on usability alongside the queue, identity and events work. |
| 4 · Visualization and analytical results | Prototype charts and result panels against fixtures while QS-020 and QS-012 establish typed results. Complete QS-013–014 with the authorized result contract. | Show a chart or table with matching values and units, an accessible evidence panel, safe SQL, and caveats. QS-035 covers the integrated workspace and isolation matrix. | Guard chart scope and rendering costs. Build visual and security fixtures in parallel. |
| 5 · Backend event delivery and job architecture | Start QS-021 after QS-015 and QS-024, then implement QS-022–023. Complete QS-029 before QS-016, and QS-037 before the QS-017 ingress check. QS-010 and QS-012 also use results from Phase 6. | Durable admission, leases, cancellation, audit-backed event replay and SSE fallback. Pass restart and multi-replica transport tests. | Risk is circular verification across layers. Use disposable backend fixtures for queue and API work while the web and staging tracks advance. |
| 6 · AI reliability, security and multi-tenancy | Start QS-024 with approved scope and CI. It enables QS-008 and QS-025. Complete QS-025–028 in dependency order. QS-018 and QS-029 follow the required job primitives, and QS-030 needs QS-037 staged infrastructure. | Approved source and provider policy, hardened trust path, authorization and isolation evidence, and measurable repair and deadline behavior. | Privilege leaks block external data. Role and provider fixtures can progress early. |
| 7 · Observability, performance and infrastructure | Start QS-037 alongside Phase 5 after packaging and worker claims. QS-032 needs QS-016, QS-019 and staging. Run QS-033 after the actual result workspace and stream are available. Complete QS-038–039 for release evidence. | Versioned deployment, safe telemetry, measured pilot and expansion load, rollback and restore proof. | Keep provisional capacity and recovery targets tied to measured cost and provider quotas. |
| 8 · Integration, regression and acceptance testing | QS-034–036. Add coverage with each change and run the full gate once browser, source, worker and provider paths exist. | Restart and denial contracts, browser and accessibility artifacts, dated model/oracle and cost reports, and reconciled compatibility tests. | Green mock-only evidence or missing oracles. Parallelize real PostgreSQL, browser, deterministic and staged model lanes. |
| 9 · Staging, production validation and release | QS-040. Requires the approved outputs of Phases 0–8, with host, data and privacy approvals. | Two healthy release-candidate runs, recorded rollback and restore, documented operational handoff, staged pilot and separate commercial decision. | Residual risk or poor pilot results delay promotion. Continue synthetic exercises or a smaller approved cohort. |

The platform and data-safety path starts with CI, packaging, source grants and v1 contracts. Queue and worker verification enable staging, audit and durable events. Staging and the secured agent enable identity, live transport and quality evidence. The UI path starts with decisions, product design and the contract snapshot, then delivers a fixture-backed workspace, results and keyboard-accessible states while the backend is built. Both paths join at the integrated browser suite, provider evaluation, load and recovery drills. QS-040 requires both paths before pilot approval.

### Environment and promotion strategy

| Environment | Deployment and data policy | Evidence or promotion requirement |
| --- | --- | --- |
| Local | Use synthetic PostgreSQL and the scripted provider through documented Compose commands. Run UI and API directly when desired. Local keys stay isolated from staging. | Reproducible developer startup, seeded query smoke and offline migrations. |
| CI | Use ephemeral PostgreSQL 16, isolated migration roles and database names, built artifacts, and mocked provider and browser identity. Run focused jobs for lint, types, unit, integrations, security, containers and web. | Clean commit, required gates and test artifacts. Missing optional live credentials surface a skip and cannot count as staged evidence. |
| Staging | Deploy the intended frontend, FastAPI and independent worker topology with TLS, bounded pools, dedicated app database, isolated source and approved live provider. Use representative synthetic or explicitly approved de-identified data. | Verified digest, version and migration head, live model and browser proof, SLO measurement, rollback, load, alert and restore drills. |
| Production | Promote the immutable artifacts with dedicated environment and customer credential boundaries, an external managed DB where available, controlled source grants, backups, and an on-call rotation. Use cohort-based rollout. | Gates in Section 10, release manifest, change cohort, rollback procedure, responsible owner and active monitoring. |

Release migrations use expand/backfill/validate/contract. First apply compatible columns and indexes with the dedicated migrator. Backfill source, deadline and ownership metadata using verified data. Preserve historical terminal results and mark unavailable provenance explicitly. Rehearse old and new readers against the expanded schema. Drain the current scheduler before enabling leased workers for the same queue, leaving queued work visible and reconciling uncertain running rows. Deploy the API and workers, verify readiness and synthetic smoke, and route the frontend cohort. Roll back compatible digests or feature flags with intake paused if needed. Use forward migration repair if data makes a downgrade unsafe. Contract schema only after the compatibility and retention window ends. Keep gates tied to a commit, PostgreSQL migration head, and image or web asset digest.

## 10. Quality Gates and Definition of Done

### Layered verification

| Layer | Required scope and artifacts |
| --- | --- |
| Unit | Pure policy resolution, authorization maps, typed state transitions, idempotency fingerprints, budget accounting, retry decisions, result shape and numeric claims, chart validation and safe formats. Frontend unit and component tests cover reducers, validation, focus, status, table, chart and recovery states. |
| Integration | FastAPI with PostgreSQL and actual migrations, uniqueness and transaction behavior, least-privilege source roles, asyncpg cancellation and pool reuse, job and event ordering across API and worker processes, tenant and artifact policies, typed client and API fixtures, and HTTP transport tests for structured provider responses and failure. |
| Critical E2E | Sign in, select the authorized source, submit a natural-language question, observe interpretation and schema selection, verify SQL generation, authorization and read-only execution, validate its result, see analysis and visualization, and inspect typed rows and SQL. Assert deterministic provenance and chart data for the fixture. Use the built artifacts through their normal entry points. |
| Degraded and security E2E | Ambiguity and clarification, invalid SQL and a bounded successful repair, terminal policy block, source timeout, provider outage, valid empty result, prompt-data boundaries, concurrent requests, queued and running cancellation, network loss and SSE reconnection, stale cursors, expired session, denied source, and unauthorized result and chart requests. |
| Browser releases | Playwright on Chromium, Firefox and WebKit for approved paths. Exercise 360, 768, 1024 and 1280 px, keyboard-only operation, supported screen-reader flow, zoom, contrast and reduced motion. Verify visual baselines for status, loading, empty and error states, tables and chart labels. |
| Performance and resilience | Step, sustained and burst submissions, concurrent source work, source and control-plane pool exhaustion, provider delay, long-running queries, wide or large result sets, idle and active SSE throughput, frontend bundle, route transition and chart render timing. Include two API and two worker replicas and a soak with restart, dependency degradation and recovery. |
| Model and analytical evaluation | Run fixed synthetic prompts and policy fixtures in deterministic CI. Run staged provider smoke and oracle-based full evaluation on promotion. Keep recorded data, model and prompt versions and expected content independently reviewed. |

### AI benchmark evidence

| Measure | Definition and first pilot decision |
| --- | --- |
| Intent accuracy | Compare normalized metric, dimension, filter, date, units and clarification to a reviewed expected intent. Report exact and per-field accuracy. Propose ≥ 90% exact on supported cases pending baseline. |
| SQL execution accuracy | Among in-scope answerable queries, measure authorized executions with the expected success and result shape. Report successful execution separately from result equivalence. |
| Semantic correctness | Compare ordered or canonicalized rows, units and numeric tolerances to independent results. Include aggregations, joins, date logic, legitimate empties and partial data. Propose ≥ 90% correct on the agreed in-scope oracle set and no unexplained protected-slice regression. |
| Repair success | Of recoverable first failures, count jobs whose repaired SQL passes policy, preserves intent and matches the oracle within budget. Report extra calls, attempts and latency. Zero repairs for blocked policy decisions. |
| Hallucination and answer quality | Count unsupported or contradicted claims over reviewed claims. Grade usefulness, clarity, caveats and provenance with a defined rubric. Release benchmark numeric facts must trace to approved results. Publish counts and denominators per case. |
| Security rejection accuracy | Track expected denials, incorrect denials of permitted queries, and independently observed unauthorized executions or disclosures. The approved security test suite allows zero unauthorized executions or cross-principal disclosures. |
| Visualization correctness | Compare selected chart type, field mapping, labels, units, ordering, truncation, points and displayed values to the typed result. Record downgrades and accessible fallback. |
| Model latency and cost | Report p50, p95, retry and error distributions, prompt and completion usage, dollar estimates with pricing version, and cost per accepted and successful job. Include failed or retried calls. |

Retain the 60 regular and 15 adversarial cases, replace nondeterministic fixture timestamps, and add oracles and benchmark slices for real user workflows. Keep sample size, missing fields and model nondeterminism visible. Require a baseline made with the approved provider and prompt manifest and two consecutive staged releases satisfying thresholds before a new model or prompt replaces the promoted version.

### Proposed operational targets for the first deployment

Approve the workload, measurement window and pass thresholds in QS-004, then validate them in QS-033, QS-035, QS-036 and QS-039. The initial scenario assumes a regional pilot, a single source, an approved provider with known quotas, and explicit concurrency limits. These are planning targets. Fit to workload, provider price and recovery tier remains to be demonstrated in staging.

| Signal | Initial staging target and measurement |
| --- | --- |
| Availability | Propose 99.5% of eligible calls during the initial 14-day pilot. Record eligible request counts, service 5xx and shedding within the approved envelope, and report expected auth and validation failures separately. Keep 99.9% over a rolling 28 days as a commercial objective subject to measured availability and approved operating cost. |
| Async API p95 | Submit ≤ 350 ms and status ≤ 300 ms at TLS ingress. Report cold and warm separately and exclude negotiated synchronous wait from the async submit sample. |
| Job lifecycle | Propose queue p95 ≤ 10 s and eligible analytical job p95 ≤ 90 s at steady pilot load with the approved provider. Record 60 s as an improvement target pending measurements. At least 99.5% of accepted jobs reach a durable outcome within 120 s plus 5 s of finalization when the control-plane database is available. Report outage recovery, job success and correctness separately. |
| Load envelope | Start with five active analyst sessions and five submissions/minute for 30 minutes. Run a separate five-submission burst and verify rejected work is visible and authorized status and cancel remain available. Treat 20 sessions and 20 submissions/minute as expansion tests after sizing. At 30 s mean job duration, those steady rates imply about 2.5 and 10 concurrent jobs respectively, before headroom. Confirm database and provider limits and test overload separately from steady-state latency. |
| SSE | Commit-to-visible p95 ≤ 2 s during the load scenario. Demonstrate reconnect from the prior sequence and bounded DB connections, data bytes, subscription count and replay traffic. |
| Browser | Propose p95 ≤ 2 s to an interactive signed-in workspace and ≤ 1 s to toggle an already loaded chart or table on the approved device, connection and result fixture. Record cold and warm results, bundle size and main-thread timing with the release artifact. |
| Recovery | Propose control-plane RPO ≤ 15 minutes and RTO ≤ 4 hours, subject to the approved backup tier and on-call coverage. Verify with an isolated timed restore and record the separate source-system contract. |

### Required completion evidence

- **Task definition of done** Each criterion identifies a repeatable test or signed decision record. Record scenario, actor and fixture, expected result, test command or review step, observed result and pass or fail. Freeze any provisional threshold or benchmark manifest before measuring it. Required regression tests execute in CI or the designated runtime lane. Document API, runbook and migration changes and record SHA, artifact IDs and environment.
- **Gate 0 · Build** Quality, migration, images and synthetic smoke pass on the candidate. All required jobs actually execute. Evidence names environment, fixture and immutable artifacts.
- **Gate 1 · Trust and durability** Each approved identity, key, tenant, source, job and artifact boundary is tested. Leases, idempotency, deadlines, cancellation, required audit and read-only SQL pass in the staging topology. Close Critical and release-blocking High findings before real client data.
- **Gate 2 · Experience and AI** Critical browser journeys, keyboard and assistive scenarios, and verified answer and visualization benchmarks pass on the candidate. QS-036 produces two consecutive successful live evaluation runs against that staged candidate. Acceptance includes existing API consumers and the new frontend.
- **Gate 3 · Operations** Load meets accepted thresholds, telemetry and alerts fire and recover, on-call response is exercised, and staged rollback and isolated restore are timed and verified.
- **Gate 4 · Commercial** Release owners sign the pilot evidence, approved jurisdictions, providers and sources, support capacity, operating budget and residual risk. A real pilot with recorded outcomes precedes commercial promotion.

Open Critical or P0 findings, unproven authorization or audit, unsafe SQL or chart egress, mismatched artifacts or migration, failed mandatory workflows or evaluation, inaccurate analyst evidence, and missing rollback or restore proof block release. A skipped required test is missing evidence. Pilot availability and measured performance remain separate from proposed targets.

## 11. Production Readiness Checklist

Use this list during QS-040 with evidence linked to the candidate and environment.

- [ ] **Functionality** An approved source supports ask, clarify, execute, repair, cancel, resume, inspect and archive. Terminal, empty, partial and blocked outcomes are understandable. QS-009–014, QS-018–023.
- [ ] **UI and accessibility** Responsive workspaces, verified results and chart fallback pass the browser matrix and manual keyboard, contrast, focus and screen-reader review. QS-005–007, QS-035.
- [ ] **API and event reliability** Typed v1 consumers, idempotency, bounded results, status and cancellation, ordered SSE with reconnect and polling, pagination and safe errors pass with two instances. QS-015–017, QS-021–023.
- [ ] **AI quality** Confirm approved model/profile and prompt versions, hard usage and deadline bounds, complete independent benchmark evidence, repair quality and grounded facts. QS-018–020, QS-036.
- [ ] **Security and data isolation** Enforce named session identities, scoped keys, source least privilege, SQL and provider egress controls, artifact access, isolated customers, secrets and platform scans. QS-008, QS-024–031, QS-038.
- [ ] **Performance and scale** Verify p95s, queue and pool caps, multi-replica stability, provider quotas, SSE throughput and responsive render time at approved load. QS-033.
- [ ] **Observability** Safe log, metric and trace paths correlate a full job. Cardinality remains bounded. Queue, source, provider and audit alerts reach named owners. QS-032–033.
- [ ] **Deployment** Separately built frontend, API and worker artifacts have approved digests. Staging and prod configuration, TLS, ingress, service identity, migration roles and readiness are validated. QS-003, QS-037–038.
- [ ] **Backup and recovery** Control-plane restore target is verified, role and record integrity pass, workers resume safely, and rollbacks and recovery meet approved timing. QS-039.
- [ ] **Documentation** Explain clean-clone setup, APIs, supported questions and chart limits, operator configuration, response and retention, architecture decisions, migrations and tested deployment. QS-015, QS-033, QS-037–040.
- [ ] **Operational support** Staff release review, on-call, alert response, customer escalation, incident communication and support boundaries. Record pilot outcomes and commercial decision. QS-033, QS-040.

## 12. Risks and Mitigation

| Risk | Likelihood | Impact | Severity | Mitigation | Detection | Responsible role |
| --- | --- | --- | --- | --- | --- | --- |
| Actions account remains locked | Observed | CI and artifact evidence unavailable | Critical | Owner resolves platform billing and protects quality gates once available. Work on fixtures and design in parallel. | Runner-start annotations and missing required runs | Repository owner and DevSecOps |
| Build or migration target differs across environments | High | Boot, query or promotion failure | Critical | Package prompts and migrate via a verified DSN and role. Smoke from the built artifact in CI and staging. | Installed-resource smoke, migration hash and readiness | Platform |
| Cross-user or cross-customer data access | Medium | Confidentiality breach and customer impact | Critical | Establish per-user sessions and source rights, certify dedicated tenant boundaries, and verify every artifact and worker path. | Denial matrix, audit, review and staging boundaries | Security and data steward |
| SQL policy and source grants diverge | Medium | Unauthorized reads or costly jobs | Critical | Scope-aware authorization, independent DB grants, consistent catalog and resource limits. | Real-role SQL tests and observed policy-to-executor counters | Data engineering |
| Unapproved data reaches the model or telemetry | Medium | Confidentiality, contract and compliance exposure | Critical | Approve data classes and provider terms, minimize payloads and track staged synthetic egress. | Controlled request capture and log redaction checks | Security and AI |
| Worker lease overlaps external I/O | Medium | Duplicate provider spend, conflicting or stalled outcomes | High | Fence writes, record external phases, cap replay and choose a conservative interruption outcome. | Recovery race tests, lease age, rejected writes and provider counts | Backend and SRE |
| Plausible results are analytically wrong | High | Decisions based on incorrect metrics | High | Independent reference results, explicit verification and deterministic facts. | Protected oracle slices, pilot feedback and unsupported-claim reporting | AI and product analytics |
| Heavy result, SSE or model work saturates the system | Medium | Latency, pool or cost limits exceeded | High | Bounded requests, queues, streams and quotas. Scale from staged measurements and protect status and cancellation. | Queue age, p95, saturation and provider spend | SRE |
| Frontend migration changes established API behavior | Medium | Existing Streamlit or integration clients fail | High | Contract snapshots, additive fields, dual-client test matrix and cohort deployment. | OpenAPI and behavior diff, smoke and visual review | Frontend and API lead |
| Telemetry, audit or recovery degrades silently | Medium | Missed incident and loss of traceability | Critical | Alert and recovery drills, required audit writes, validated backups and assigned on-call. | Injected fault tests, backup freshness and timed recovery | SRE and security |
| Privacy or market obligations remain unresolved | Medium | Source/provider or customer use cannot proceed | High | Review jurisdictions, data classes, contracts, retention and transfer terms with specialists before accepting data. | Signed policy and provider approval record | Product owner and privacy specialist |

### Open decisions and validation evidence

| Uncertainty | Evidence needed to resolve it | Owner and task |
| --- | --- | --- |
| Whether clean hosted builds and test lanes run after the account restriction lifts | Runner execution and passing artifacts for a single candidate SHA, including image smoke and the intended PostgreSQL migration target. | Repository owner and DevSecOps · QS-001–003 |
| Hosting platform, deployment region, and the appropriate customer isolation boundary | Approve data and backup residency, run the proposed topology in staging, validate isolation, and compare pilot and growth costs against the same recovery and availability requirements. | Product, security and platform · QS-004, QS-030, QS-033, QS-037–039 |
| Identity provider and eligible data sources and models | Confirm the identity contract and user-to-source grants. Record approved model processing terms and validate source roles, egress and retention in staging. | Security and data owner · QS-004, QS-008, QS-025, QS-028–029 |
| Real workload, model quality, maintenance cost and recovery time | Measure query and connection load, stage model evaluation with an independently checked dataset, and time an isolated restore. Approve the initial operating budget against those results. | AI, SRE and platform · QS-033, QS-036, QS-039–040 |

## 13. Architecture Decision Records

All decisions are proposed. Confirm them with the owner in Phase 1, record the revisiting trigger, and use the staging spike to validate assumptions.

| ADR and problem | Options and trade-offs | Recommended decision and rationale | Consequences and revisit trigger |
| --- | --- | --- | --- |
| ADR-01 · Which platform should serve the analyst? | Streamlit gives quick Python iteration and retains the existing client. A React client provides direct control over accessible interaction, layout and browser state at the cost of web expertise and a maintained build. | Use a dedicated React and TypeScript product UI. The required history, evidence, live event replay and chart interactions warrant an independently deployable client. | Keep Streamlit private for transition and support. Revisit if validated product scope shrinks to an internal single-user console. |
| ADR-02 · Vite or Next.js | Vite builds a static SPA, with route and data conventions owned by the team. Next.js provides integrated routing, SSR and BFF capabilities and adds framework and server state decisions. | Use Vite and independently host built assets. Browser sessions and authorization are already the concern of the FastAPI API edge, and the workflow is private and interactive. | Route the frontend and API through the same browser origin. Revisit for public SSR, a distinct Node runtime requirement, or demonstrated edge performance need. |
| ADR-03 · Client and server state | A global browser store makes local orchestration convenient and risks divergent server state. Framework server rendering can own initial reads but still needs client updates. A server-state cache handles fetch, refresh and invalidation. | Keep jobs, conversations, auth and events authoritative in FastAPI and PostgreSQL. Use a typed query cache and SSE reducer, with draft and UI state local and navigable selection in the URL. | Define cache cleanup on logout and policy changes, stable keys and deduplication, and conformance tests. |
| ADR-04 · How to deliver live events | Polling is simplest and costs repeated reads. SSE is one-way, stream-native and offers event IDs and reconnect. WebSockets require an explicit bidirectional protocol and more routing and lifecycle ownership. | Use persisted ordered events with SSE and polling fallback. Mutations such as cancel and clarification remain ordinary authenticated requests. | Tune buffering, keepalive, stream limits and authorization. Revisit WebSockets only for proved bidirectional collaboration, interaction or control. |
| ADR-05 · Where background work runs | In-process tasks offer low setup cost, process-local concurrency and weak restart ownership. A PostgreSQL queue offers transactional admission and controlled recovery with index and contention costs. A dedicated broker offers independent scaling and delivery features and adds infrastructure, retry and distributed state complexity. | Use PostgreSQL leases, heartbeats and fenced workers while measuring claim latency and queue age. It reuses persisted jobs, unique keys and transactional audit. | Run separate worker processes and budget connection pools. Consider a managed broker if measured contention, multiregion requirements or queue throughput outgrow the PostgreSQL design. |
| ADR-06 · Browser identity and sessions | Shared API-key auth is simple in a local console and collapses per-user identity. Direct browser bearer flows can be valid but need careful token lifecycle and stream integration. A same-origin server session supports revocation and native SSE with CSRF obligations. A separate BFF adds a runtime. | Bind named OIDC users to server-managed Secure HttpOnly sessions at the API edge. Keep scoped service keys for programmatic clients and require CSRF on browser mutations. | Operate session renewal, logout and origin checks. Revisit a dedicated BFF for multi-service composition or a verified hosting constraint. |
| ADR-07 · Chart renderer and artifact | Server Plotly HTML already exists and needs isolation and shared storage. A trusted client mapper supports interactive accessibility and responsive layouts. Vega-Lite and ECharts are viable if mapped through their own validated subset. | Adopt a lazy-loaded fixed Plotly.js mapper from a typed allowlist and retain a table alternative. This carries forward the existing chart vocabulary and data provenance. | Monitor bundle, interaction and accessibility evidence. Preserve approved server HTML only for explicit compatibility consumers. |
| ADR-08 · Deployment topology | A single Compose host is convenient for development and small demonstrations. A managed deployment separates web, API and worker capacity with private PostgreSQL and documented recovery. Many isolated services increase coordination work. | Use independently served static web assets, replicated FastAPI and worker roles from the same Python artifact, managed PostgreSQL where suitable, and TLS ingress. Preserve a cohesive Python domain codebase. | Align health, secrets, backup, artifact and release policy. Revise platform choice where availability, residency or operational staffing requires it. |
| ADR-09 · Tenant isolation model | Dedicated organization deployments reduce sharing and take more provisioning effort. A shared deployment lowers tenancy provisioning cost and requires a new authorization, database, artifact and operations threat model. | Certify dedicated customer isolation first. Defer shared tenancy until commercial requirements justify and the cross-tenant contracts are proven. | Automate repeatable provisioning and measure per-customer cost. Record the threshold and evidence required for a shared design. |
| ADR-10 · Model fallback and repair authority | One approved provider simplifies cost, privacy and eval. Fallback can improve availability while creating new behavior, contracts, data egress and cost. Free-form tools widen the execution boundary. | Keep one approved provider per environment and a fixed bounded LangGraph. Any fallback must pass identical authorization, egress and benchmark gates before use. | A configured provider outage produces a bounded, observable job outcome. Revisit with measured outage or cost evidence and verified fallback equivalence. |

## 14. Final Engineering Recommendation

QuerySmith has a production-oriented code foundation and remains at a pre-production evidence level. Its versioned API, typed LangGraph, deterministic SQL policy, read-only executor and PostgreSQL records are the core to preserve. The target is an analyst workspace that users can trust because it shows verified results, actionable caveats and source and execution evidence.

Begin with the account runner lock, the invalid nightly configuration, the migration target and the packaged prompt path. Follow with identity and source policy, real database-role verification, transactional job admission and leased workers, and one end-to-end deadline. Build the React/Vite workspace in parallel using contract fixtures. Connect live SSE, verified results and chart data after the relevant durable and security boundaries pass. Finish with measured model quality, browser regression, load, alerting, rollback and recovery.

The release blockers are unverified privilege and tenant boundaries, process-local execution, delayed progress, incomplete hard budgets, unproven package and deployment behavior, and absent operational and analytical baselines. Approve a controlled pilot only after the candidate meets the real-data trust, job, browser, evaluation, and recovery gates. Approve commercial operation after the pilot establishes the supported workload, reviewed data and model terms, incident capacity and rollback evidence. The first decisions for owner review are deployment isolation, role and source policy, browser identity, initial data and model scope, pilot targets and staffing.
