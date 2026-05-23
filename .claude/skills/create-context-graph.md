# Skill: Create Context Graph Codebase

## Project Overview

**create-context-graph** is an interactive CLI scaffolding tool that generates domain-specific context graph applications with AI agents and Neo4j knowledge graphs. Think `create-next-app` but for AI agents with graph memory. Invoked via `uvx create-context-graph` or `npx create-context-graph`.

Given a domain (e.g., "healthcare", "wildlife-management") and an agent framework (e.g., PydanticAI, Claude Agent SDK), it generates a complete full-stack application:
- **FastAPI backend** with a configured AI agent and domain-specific tools
- **Next.js + Chakra UI v3 + NVL frontend** with interactive graph visualization
- **Neo4j schema** with domain-appropriate constraints
- **Synthetic fixture data** (entities, relationships, documents, decision traces)
- **SaaS data connectors** for importing real data from external services

---

## Architecture Overview

```
src/create_context_graph/
├── cli.py              # Click CLI entry point (interactive wizard + flag modes)
├── wizard.py           # 7-step Questionary interactive wizard
├── config.py           # ProjectConfig Pydantic model with all configuration options
├── ontology.py         # YAML domain ontology loader, validation, and code generation
├── custom_domain.py    # LLM-powered custom domain YAML generation
├── renderer.py         # Jinja2 template engine for project scaffolding
├── generator.py        # LLM-powered synthetic data pipeline (4 stages)
├── name_pools.py       # Realistic name pools and value generators for static fallback
├── ingest.py           # Neo4j ingestion via neo4j-agent-memory or direct driver
├── neo4j_validator.py  # Neo4j connection testing
├── connectors/         # SaaS data connectors (13 services)
│   ├── __init__.py     # BaseConnector ABC, NormalizedData model, registry
│   ├── github_connector.py
│   ├── notion_connector.py
│   ├── jira_connector.py
│   ├── slack_connector.py
│   ├── gmail_connector.py
│   ├── gcal_connector.py
│   ├── salesforce_connector.py
│   ├── linear_connector.py
│   ├── google_workspace_connector.py
│   ├── claude_code_connector.py
│   ├── claude_ai_connector.py
│   ├── chatgpt_connector.py
│   ├── local_file_connector.py
│   └── oauth.py        # Shared OAuth2 flow + gws CLI helpers
├── domains/            # 27 YAML ontology definitions + _base.yaml
├── fixtures/           # Pre-generated JSON fixture files per domain
└── templates/          # Jinja2 templates for generated projects
    ├── base/           # .env, .env.example, Makefile, docker-compose, README, .gitignore
    ├── backend/
    │   ├── shared/     # FastAPI main, config, neo4j client, GDS, vector, models, routes
    │   ├── agents/     # Per-framework agent.py.j2 (8 frameworks)
    │   └── connectors/ # Generated connector modules + import_data.py
    ├── frontend/       # Next.js + Chakra UI v3 + NVL components
    └── cypher/         # Schema constraints + GDS projections
```

### Key Source Files

| File | Purpose |
|------|---------|
| `cli.py` | Click CLI entry point. Interactive wizard mode (no flags) or flag-based mode. Handles `--dry-run`, `--list-domains`, `--self-hosted`, `--demo-data`, connector selection. |
| `config.py` | `ProjectConfig` Pydantic model — source of truth for scaffolding. Contains `SUPPORTED_FRAMEWORKS`, `FRAMEWORK_DISPLAY_NAMES`, `FRAMEWORK_DEPENDENCIES`. |
| `ontology.py` | Loads and validates YAML domain files. Merges `_base.yaml` POLE+O types into domain ontologies. Generates Cypher, Pydantic models, and agent tool definitions. |
| `renderer.py` | Jinja2 template engine. Renders project scaffold from `ProjectConfig` + ontology context. Handles JSX/Python escaping via `{% raw %}` blocks. |
| `generator.py` | 4-stage synthetic data pipeline: entities → relationships → documents → decision traces. Static fallback via `name_pools.py` when no LLM key. Post-generation validation with `_validate_and_clamp()`. |
| `ingest.py` | Dual ingestion: tries `neo4j-agent-memory` MemoryClient first, falls back to direct Neo4j driver. Tags entities with `domain` property for cross-domain isolation. |
| `connectors/__init__.py` | `BaseConnector` ABC with `authenticate()`, `fetch()`, `get_credential_prompts()`. `NormalizedData` Pydantic model. `@register_connector` decorator for registry. |

---

## Key Design Patterns

### Domain-agnostic templates driven by YAML ontologies
No per-domain template directories. The ontology YAML drives all domain customization via Jinja2 context variables. Only `backend/agents/{framework}/agent.py.j2` varies by framework — everything else is shared.

### Two-layer ontology inheritance
`_base.yaml` defines shared POLE+O entity types (Person, Organization, Location, Event, Object). Domain YAMLs declare `inherits: _base` and add domain-specific entity types. The `ontology.py` loader merges base entities/relationships into each domain.

### Jinja2 + JSX/Python escaping with `{% raw %}` blocks
Templates containing JSX curly braces or Python dict literals must use `{% raw %}...{% endraw %}` blocks to avoid conflicts with Jinja2's `{{ }}` syntax:
```
{% raw %}JSX code with {curly} braces{% endraw %}{{ jinja_var }}{% raw %}more JSX{% endraw %}
```

### Dual ingestion backends
`ingest.py` tries `neo4j-agent-memory` MemoryClient first, falls back to direct `neo4j` driver. NAMS ingest uses a hybrid write shape: entities via `add_entity`, relationships encoded as fenced `ccg-edges` YAML blocks in the entity description, documents dual-tracked as entities + messages.

### Tool return type convention
All agent tools must return `str` (JSON-serialized via `json.dumps(result, default=str)`), not raw `list[dict]`. The `default=str` handler ensures Neo4j-specific types (datetime, spatial) serialize correctly. Raw objects cause silent serialization failures across frameworks.

### Thread-safe async bridging for sync frameworks
CrewAI and Strands run in worker threads via `asyncio.to_thread()`. The `_run_sync()` helper uses `asyncio.run_coroutine_threadsafe()` to schedule async calls on the main event loop with a 30s timeout. Google ADK uses `nest_asyncio` for same-thread reentrant calls.

### Bounded agentic loops
Claude Agent SDK and Anthropic Tools use agentic loops bounded to 15 iterations with a 60s timeout per API call. Prevents infinite loops.

---

## Domain Ontology YAML Schema

Each domain YAML in `src/create_context_graph/domains/` must contain:

```yaml
inherits: _base                    # Merge base POLE+O types

domain:
  id: healthcare                   # Kebab-case identifier
  name: Healthcare                 # Display name
  description: "..."               # Domain description
  tagline: "AI-powered ..."       # Short tagline
  emoji: "\U0001F3E5"             # Unicode emoji

entity_types:                      # Domain-specific entity types
  - label: Patient
    pole_type: PERSON              # PERSON | ORGANIZATION | LOCATION | EVENT | OBJECT
    subtype: PATIENT
    color: "#06b6d4"               # Hex color for visualization
    icon: user                     # Lucide icon name
    properties:
      - name: patient_id
        type: string               # string | integer | float | boolean | date | datetime | point
        required: true
        unique: true
      - name: blood_type
        type: string
        enum: ["A+", "A-", "B+"]  # YAML booleans must be quoted: ["true", "false"]

relationships:                     # Domain-specific relationships
  - type: DIAGNOSED_WITH
    source: Patient
    target: Diagnosis

document_templates:                # Templates for synthetic documents
  - id: clinical_note
    name: Clinical Note
    description: "..."
    count: 5
    prompt_template: "..."
    required_entities: [Patient, Provider]

decision_traces:                   # Agent reasoning chains
  - id: treatment_decision
    task: "Select treatment plan"
    steps:
      - thought: "..."
        action: "..."
    outcome_template: "..."

demo_scenarios:                    # Demo chat prompts
  - name: Patient Lookup
    prompts: ["Find patient ...", "Show their diagnoses"]

agent_tools:                       # Cypher-backed tools for the agent
  - name: search_patients
    description: "Search for patients by name"
    cypher: |
      MATCH (p:Patient) WHERE p.name CONTAINS $query RETURN p LIMIT 10
    parameters:
      - name: query
        type: string
        description: "Search term"

system_prompt: |                   # Multi-line agent system prompt
  You are an AI clinical intelligence assistant...

visualization:                     # Frontend graph visualization config
  node_colors: { Patient: "#06b6d4" }
  node_sizes: { Patient: 25 }
  default_cypher: "MATCH (p:Patient)-[r]-(n) RETURN p, r, n LIMIT 100"
```

Property types: `string`, `integer`, `float`, `boolean`, `date`, `datetime`, `point`

---

## Framework Support

8 supported agent frameworks:

| Framework | Template Directory | Pattern | Streaming |
|-----------|-------------------|---------|-----------|
| **PydanticAI** | `pydanticai/` | `@agent.tool` decorator + `RunContext[AgentDeps]` | Full (`agent.run_stream()`) |
| **Claude Agent SDK** | `claude_agent_sdk/` | Dict-based TOOLS list + bounded agentic loop (max 15 iter) | Full (`client.messages.stream()`) |
| **OpenAI Agents SDK** | `openai_agents/` | `@function_tool` decorator + `Runner.run()` | Full (`Runner.run_streamed()`) |
| **LangGraph** | `langgraph/` | `@tool` + `create_react_agent()` | Full (`graph.astream_events()`) |
| **CrewAI** | `crewai/` | `Agent` + `Task` + `Crew` with `@tool`, `run_coroutine_threadsafe` bridging | Tools only |
| **AWS Strands** | `strands/` | `Agent` with `@tool`, Anthropic model, `run_coroutine_threadsafe` bridging | Tools only |
| **Google ADK** | `google_adk/` | `Agent` + `FunctionTool`, Gemini model | Full (`runner.run_async()`) |
| **Anthropic Tools** | `anthropic_tools/` | Modular `@register_tool` registry + bounded API loop (max 15 iter) | Full (`client.messages.stream()`) |

Default framework: **AWS Strands**

---

## Common Tasks

### Adding a new domain
1. Create `src/create_context_graph/domains/{domain-id}.yaml` following the ontology schema above
2. Generate fixture data: run the CLI with `--demo-data` or use `generator.py` directly
3. Copy the fixture to `src/create_context_graph/fixtures/{domain-id}.json`
4. Verify: `pytest tests/test_ontology.py::TestLoadAllDomains -v`

### Adding a new agent framework
1. Create `src/create_context_graph/templates/backend/agents/{framework_key}/agent.py.j2` (use underscores for directory name; hyphens in config key are auto-converted via `fw_key = framework.replace("-", "_")`)
2. Add the framework key to `SUPPORTED_FRAMEWORKS`, `FRAMEWORK_DISPLAY_NAMES`, and `FRAMEWORK_DEPENDENCIES` in `config.py`
3. Template must export `async def handle_message(message, session_id) -> dict` returning `{"response": str, "session_id": str, "graph_data": dict | None, "entities_extracted": list, "preferences_detected": list}`
4. Import `store_message, get_context, resolve_session_id` from `app.memory`
5. Pass `tool_name=` kwarg to `execute_cypher()` calls for tool call visualization
6. Use `{% raw %}...{% endraw %}` blocks for Python dict literals in the template
7. Use `{% for tool in agent_tools %}` to generate domain-specific tools from ontology
8. Optionally add `handle_message_stream()` for text streaming support
9. Add tests to `test_renderer.py`, `test_cli.py`, and `test_generated_project.py`

### Adding a new SaaS connector
1. Create `src/create_context_graph/connectors/{service}_connector.py` implementing `BaseConnector`
2. Use `@register_connector("service-id")` decorator to register it
3. Implement `authenticate(credentials)`, `fetch(**kwargs) -> NormalizedData`, and `get_credential_prompts()`
4. Add the import to `connectors/__init__.py`
5. Create `src/create_context_graph/templates/backend/connectors/{service}_connector.py.j2` (standalone version for generated projects)
6. Update `import_data.py.j2` to handle the new connector
7. Add tests to `test_connectors.py`

### Running tests
```bash
# Setup
uv venv && uv pip install -e ".[dev]"

# Fast unit tests (no external deps required)
pytest tests/ -v

# Full suite including slow + matrix tests
pytest tests/ -v --tb=short --slow

# Domain x framework matrix only (176 combos)
pytest tests/test_matrix.py -v --tb=short --slow

# Tests with coverage
pytest tests/ -v --cov=create_context_graph --cov-report=html

# Integration tests (requires running Neo4j)
pytest tests/test_integration.py --integration -v

# E2E smoke tests (requires Neo4j + API keys)
make smoke-test
```

---

## Testing Strategy

### Test Structure

| Test File | Count | What It Tests | External Deps |
|-----------|-------|---------------|---------------|
| `test_config.py` | 26 | Config model, framework aliases, API key handling | None |
| `test_ontology.py` | ~50 | Ontology loading, all 27 domains validate, enum sanitization, Cypher validation | None |
| `test_renderer.py` | 64 | Template rendering, all 8 frameworks, feature flags | None |
| `test_generator.py` | 14 | Data generation pipeline, static fallback | None |
| `test_cli.py` | 54 | CLI integration, domain/framework combos, validation | None |
| `test_custom_domain.py` | 17 | Custom domain generation with mocked LLM | None |
| `test_connectors.py` | 125 | SaaS connectors with mocked APIs | None |
| `test_chat_import.py` | 78 | Chat history import parsers (Claude AI, ChatGPT) | None |
| `test_generated_project.py` | 192 | Deep validation: Python/TS/Cypher syntax, memory, streaming, async bridging | None |
| `test_fixtures.py` | 88 | Schema alignment, agent tool property refs, data quality | None |
| `test_security.py` | ~20 | Cypher injection prevention, parameterization, static analysis | None |
| `test_doc_snippets.py` | 8 | Documentation validation: YAML examples, CLI flags, Cypher snippets | None |
| `test_frontend_logic.py` | 25 | SSE event parsing, thinking/response split, event type contracts | None |
| `test_matrix.py` | 176 | Domain x framework full matrix (slow) | None |
| `test_performance.py` | 27 | Timed generation across all domains (slow) | None |
| `test_generated_tests.py` | 5 | Scaffold + install + run generated test suite (slow) | None |
| `test_integration.py` | 7 | Schema DDL, fixture ingestion, agent tool queries | Neo4j |

Unit tests do **not** require Neo4j or any API keys. All tests use `tmp_path` fixtures for output. Integration tests require `--integration` flag and a running Neo4j instance.

### Makefile Targets

| Target | Description |
|--------|-------------|
| `make test` | Fast unit tests (~955 tests, no external deps) |
| `make test-slow` | Full suite including matrix + perf + generated project tests (~1,165 tests) |
| `make test-matrix` | Domain x framework matrix only (176 combos) |
| `make test-coverage` | Tests with HTML coverage report |
| `make test-functional` | Functional tests for local-file connector |
| `make smoke-test` | E2E smoke tests for 3 frameworks (requires Neo4j + API keys) |
| `make lint` | Run ruff linter on `src/` and `tests/` |
| `make scaffold` | Scaffold a test project to `/tmp/test-scaffold` |

---

## Important File Locations

| Resource | Path |
|----------|------|
| Detailed documentation | `CLAUDE.md` (source of truth for design decisions and conventions) |
| Domain ontologies | `src/create_context_graph/domains/` (27 YAML files + `_base.yaml`) |
| Pre-generated fixtures | `src/create_context_graph/fixtures/` (JSON per domain) |
| Agent templates | `src/create_context_graph/templates/backend/agents/` (8 framework dirs) |
| Frontend templates | `src/create_context_graph/templates/frontend/` |
| Backend shared templates | `src/create_context_graph/templates/backend/shared/` |
| SaaS connectors | `src/create_context_graph/connectors/` (13 services) |
| Test suite | `tests/` (unit, matrix, integration, performance, security) |
| E2E smoke test script | `scripts/e2e_smoke_test.py` |
| Fixture regeneration | `scripts/regenerate_fixtures.py` |
| CI pipeline | `.github/workflows/ci.yml` |
| Docusaurus docs | `docs/` |
| Changelog | `CHANGELOG.md` |
| Roadmap | `ROADMAP.md` |
| Contributing guide | `CONTRIBUTING.md` |

---

## CI Pipeline

GitHub Actions (`.github/workflows/ci.yml`):

| Job | Trigger | Description |
|-----|---------|-------------|
| **test** | All pushes + PRs | Unit tests on Python 3.11 and 3.12 |
| **lint** | All pushes + PRs | Ruff linter on `src/` and `tests/` |
| **matrix** | Push to `main` only | Full suite + 176 domain x framework matrix |
| **smoke-test** | Push to `main` only | Neo4j integration + E2E scaffold/start/chat for all 8 frameworks |

Separate publish workflows (`publish-pypi.yml`, `publish-npm.yml`) trigger on version tags (`v*`).

---

## Dependencies

- **Core:** click, questionary, rich, jinja2, pyyaml, pydantic, neo4j
- **Optional:** anthropic, openai (LLM data generation), neo4j-agent-memory (memory-aware ingestion)
- **Connectors (optional):** PyGithub, notion-client, atlassian-python-api, slack-sdk, google-api-python-client, simple-salesforce (Linear/Claude Code/ChatGPT use stdlib only)
- **Dev:** pytest, pytest-cov, pytest-asyncio
- **Build:** hatchling (src layout, bundles YAML/JSON/Jinja2 files)
