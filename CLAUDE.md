# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Python Environment Rules

**CRITICAL**: This project uses **UV** for all Python operations. Never use `python -m`, `pip install`, or `python script.py` directly.

### Required Commands

```bash
# All Python operations must use UV
uv run pytest                    # Run tests
uv run pytest tests/pm_agent/   # Run specific tests
uv pip install package           # Install dependencies
uv run python script.py          # Execute scripts
```

---

## Project Overview

**SuperClaude Framework v4.2.0** — An AI-enhanced development framework for Claude Code.

- **Package name**: `superclaude`
- **Python**: >=3.10 (also tested on 3.11, 3.12)
- **Build system**: hatchling (PEP 517)
- **Core value**: Transforms Claude Code into a structured development platform via behavioral instruction injection, pytest plugin integration, and PM Agent workflow automation.

---

## Project Structure

```
SuperClaude_Framework/
│
├── src/superclaude/              # Main Python package
│   ├── __init__.py
│   ├── __version__.py
│   ├── pytest_plugin.py          # Auto-loaded pytest plugin (entry point)
│   │
│   ├── pm_agent/                 # Pre/post implementation patterns
│   │   ├── confidence.py         # Pre-execution confidence check (>=90% to proceed)
│   │   ├── self_check.py         # Post-implementation validation (4 questions)
│   │   ├── reflexion.py          # Error learning and prevention
│   │   └── token_budget.py       # Token allocation by complexity
│   │
│   ├── execution/                # Parallel execution framework
│   │   ├── parallel.py           # Wave->Checkpoint->Wave pattern (3.5x speedup)
│   │   ├── reflection.py         # Meta-reasoning utilities
│   │   └── self_correction.py    # Error recovery patterns
│   │
│   ├── cli/                      # Command-line interface
│   │   ├── main.py               # `superclaude` CLI entry point
│   │   ├── doctor.py             # Health check diagnostics
│   │   ├── install_commands.py   # Slash command installer
│   │   ├── install_mcp.py        # MCP server installer
│   │   └── install_skill.py      # Skill installation
│   │
│   ├── agents/                   # Specialized AI agent definitions (Markdown)
│   │   ├── backend-architect.md, devops-architect.md, frontend-architect.md
│   │   ├── learning-guide.md, performance-engineer.md, python-expert.md
│   │   ├── quality-engineer.md, refactoring-expert.md, requirements-analyst.md
│   │   ├── root-cause-analyst.md, security-engineer.md, socratic-mentor.md
│   │   ├── system-architect.md, technical-writer.md
│   │   ├── pm-agent.md, deep-research-agent.md
│   │   └── README.md
│   │
│   ├── commands/                 # Slash commands (30 total) installed to ~/.claude/commands/sc/
│   │   ├── sc.md                 # Command dispatcher (/sc)
│   │   ├── research.md, index-repo.md, agent.md, recommend.md
│   │   ├── analyze.md, build.md, implement.md, improve.md
│   │   ├── test.md, document.md, git.md, pm.md, task.md
│   │   ├── troubleshoot.md, cleanup.md, design.md, brainstorm.md
│   │   ├── reflect.md, explain.md, estimate.md, load.md, save.md
│   │   ├── spawn.md, workflow.md, select-tool.md, spec-panel.md
│   │   ├── business-panel.md, help.md
│   │   └── README.md
│   │
│   ├── core/                     # Behavioral configuration files
│   │   ├── RULES.md              # Behavioral rules with priority system (RED/YELLOW/GREEN)
│   │   ├── FLAGS.md              # Execution mode flags (--think, --delegate, --tavily, etc.)
│   │   ├── PRINCIPLES.md         # Software engineering principles (SOLID, DRY, KISS)
│   │   ├── RESEARCH_CONFIG.md    # Research workflow configuration
│   │   ├── BUSINESS_SYMBOLS.md   # Business panel symbols
│   │   └── BUSINESS_PANEL_EXAMPLES.md
│   │
│   ├── modes/                    # Behavioral modes (Markdown)
│   │   ├── MODE_Brainstorming.md
│   │   ├── MODE_Business_Panel.md
│   │   ├── MODE_DeepResearch.md
│   │   ├── MODE_Introspection.md
│   │   ├── MODE_Orchestration.md
│   │   ├── MODE_Task_Management.md
│   │   └── MODE_Token_Efficiency.md
│   │
│   ├── mcp/                      # MCP server documentation and configs
│   │   ├── MCP_Airis-Agent.md, MCP_Context7.md, MCP_Sequential.md
│   │   ├── MCP_Tavily.md, MCP_Serena.md, MCP_Playwright.md
│   │   ├── MCP_Magic.md, MCP_Chrome-DevTools.md, MCP_Mindbase.md, MCP_Morphllm.md
│   │   └── configs/              # JSON configs for each MCP server
│   │
│   ├── hooks/
│   │   └── hooks.json            # SessionStart hook runs scripts/session-init.sh
│   │
│   ├── scripts/
│   │   └── session-init.sh       # Session initialization script
│   │
│   └── skills/
│       └── confidence-check/     # TypeScript confidence-check skill
│
├── plugins/superclaude/          # Canonical plugin source (for v5.0 plugin system)
│   ├── agents/, commands/, hooks/, scripts/, skills/
│   # NOTE: src/superclaude/{agents,commands,hooks,scripts,skills} must stay in sync
│
├── tests/
│   ├── conftest.py               # Shared fixtures (sample_context, temp_memory_dir, etc.)
│   ├── unit/                     # Unit tests (auto-marked @pytest.mark.unit)
│   │   ├── test_confidence.py
│   │   ├── test_self_check.py
│   │   ├── test_reflexion.py
│   │   ├── test_token_budget.py
│   │   └── test_cli_install.py
│   └── integration/              # Integration tests (auto-marked @pytest.mark.integration)
│       └── test_pytest_plugin.py
│
├── docs/                         # Comprehensive documentation
│   ├── Development/              # Architecture decisions and project status
│   ├── developer-guide/          # Contributing, technical architecture, testing
│   ├── getting-started/          # Installation and quick-start guides
│   ├── architecture/             # Phase completion records, migration docs
│   ├── mcp/                      # MCP integration policies
│   └── memory/                   # Cross-session memory (pm_context, reflexion, solutions_learned)
│
├── scripts/                      # Analysis and maintenance scripts
│   ├── analyze_workflow_metrics.py, ab_test_workflows.py
│   ├── build_superclaude_plugin.py
│   └── cleanup.sh, publish.sh, uninstall_legacy.sh
│
├── skills/                       # Top-level confidence-check TypeScript skill
├── .claude/settings.json         # Claude Code settings
├── .github/workflows/            # CI/CD: test.yml, publish-pypi.yml, quick-check.yml
├── .pre-commit-config.yaml       # Pre-commit hooks (ruff, etc.)
├── pyproject.toml                # Package config, pytest settings, ruff, mypy
├── Makefile                      # Development commands
├── install.sh                    # End-user installation script
├── package.json                  # NPM metadata (version must match VERSION file)
├── VERSION                       # Framework version source of truth (currently 4.2.0)
├── PLANNING.md                   # Architecture and absolute rules
├── TASK.md                       # Current tasks and priorities
├── KNOWLEDGE.md                  # Accumulated insights and troubleshooting
└── CHANGELOG.md                  # Version history (Keep a Changelog format)
```

---

## Development Workflow

### Essential Commands

```bash
# Setup
make install          # Install in editable mode with dev dependencies
make verify           # Verify installation (package, plugin, health)

# Testing
make test             # Run full test suite
uv run pytest tests/pm_agent/ -v              # Run specific directory
uv run pytest tests/unit/test_confidence.py -v # Run specific file
uv run pytest -m confidence_check             # Run by marker
uv run pytest --cov=superclaude               # With coverage

# Code Quality
make lint             # Run ruff linter (zero errors required)
make format           # Format code with ruff
make doctor           # Health check diagnostics

# CLI Commands
superclaude install                          # Install slash commands to ~/.claude/commands/sc/
superclaude install --list                   # List available/installed commands
superclaude install --force                  # Force reinstall
superclaude update                           # Update to latest version
superclaude mcp                              # Interactive MCP server install
superclaude mcp --list                       # List available MCP servers
superclaude mcp --servers tavily context7    # Install specific servers
superclaude mcp --scope project              # Project-scoped installation
superclaude mcp --dry-run                    # Preview without installing
superclaude doctor                           # Health check
superclaude doctor --verbose                 # Detailed diagnostics

# Plugin Packaging
make build-plugin            # Build plugin artifacts into dist/
make sync-plugin-repo        # Sync artifacts into ../SuperClaude_Plugin

# Maintenance
make clean            # Remove build artifacts
make uninstall-legacy # Remove old SuperClaude files from ~/.claude
```

---

## Core Architecture

### Pytest Plugin (Auto-loaded)

Registered via `pyproject.toml` entry point — automatically active after `make install`:

```toml
[project.entry-points.pytest11]
superclaude = "superclaude.pytest_plugin"
```

**Fixtures provided** (`src/superclaude/pytest_plugin.py`):
- `confidence_checker` — `ConfidenceChecker` instance for pre-execution assessment
- `self_check_protocol` — `SelfCheckProtocol` instance for post-implementation validation
- `reflexion_pattern` — `ReflexionPattern` instance for error learning
- `token_budget` — `TokenBudgetManager` instance (respects `@pytest.mark.complexity`)
- `pm_context` — Dict with temporary memory directory structure (`memory_dir`, `pm_context`, `last_session`, `next_actions`)

**Shared fixtures** (`tests/conftest.py`):
- `sample_context` — High-confidence context dict for testing ConfidenceChecker
- `low_confidence_context` — Context with all checks disabled
- `sample_implementation` — Valid implementation dict for SelfCheckProtocol
- `failing_implementation` — Invalid implementation dict
- `temp_memory_dir` — Temporary `docs/memory/` structure

**Auto-markers** (applied by `pytest_collection_modifyitems`):
- Tests in `tests/unit/` → `@pytest.mark.unit`
- Tests in `tests/integration/` → `@pytest.mark.integration`
- Files matching `*hallucination*` → `@pytest.mark.hallucination`
- Files matching `*performance*` or `*benchmark*` → `@pytest.mark.performance`

**Pre-test hook** (`pytest_runtest_setup`): If `@pytest.mark.confidence_check` is present, automatically runs confidence assessment and skips the test if confidence < 70%.

**Post-test hook** (`pytest_runtest_makereport`): If `@pytest.mark.reflexion` is present and the test fails, automatically records the error via `ReflexionPattern.record_error()`.

---

## PM Agent — Four Core Patterns

### 1. ConfidenceChecker (`src/superclaude/pm_agent/confidence.py`)

Pre-execution confidence assessment. **Run before starting any implementation.**

**Scoring** (5 checks, 100% total):

| Check | Weight | Context key |
|-------|--------|-------------|
| No duplicate implementations | 25% | `duplicate_check_complete` |
| Architecture compliance verified | 25% | `architecture_check_complete` |
| Official documentation verified | 20% | `official_docs_verified` |
| Working OSS implementations referenced | 15% | `oss_reference_complete` |
| Root cause identified | 15% | `root_cause_identified` |

**Decision thresholds**:
- **>=90%** — High confidence: proceed with implementation
- **70–89%** — Medium confidence: present alternatives, continue investigation
- **<70%** — Low confidence: STOP, ask questions, investigate more

**ROI**: Spend 100–200 tokens on confidence check to save 5,000–50,000 tokens of wrong-direction work.

```python
checker = ConfidenceChecker()
confidence = checker.assess({
    "test_name": "test_feature",
    "test_file": __file__,
    "duplicate_check_complete": True,
    "architecture_check_complete": True,
    "official_docs_verified": True,
    "oss_reference_complete": True,
    "root_cause_identified": True,
})
# Returns 0.0–1.0; use checker.get_recommendation(confidence) for guidance
```

### 2. SelfCheckProtocol (`src/superclaude/pm_agent/self_check.py`)

Post-implementation validation. **Run after completing implementation.**

**The Four Questions**:
1. Are all tests passing? (provide actual output, not just a claim)
2. Are all requirements met? (list each item as done/missing)
3. No assumptions without verification? (show documentation consulted)
4. Is there evidence? (test results, list of code changes, lint/typecheck output)

**7 Hallucination Red Flags** detected automatically:
- "Tests pass" without showing output
- "Everything works" without evidence
- "Implementation complete" with failing tests
- Skipping or ignoring error messages and warnings
- Hiding failures
- "Probably works" / uncertainty language

```python
protocol = SelfCheckProtocol()
passed, issues = protocol.validate({
    "tests_passed": True,
    "test_output": "5 passed in 0.42s",
    "requirements": ["Feature A", "Feature B"],
    "requirements_met": ["Feature A", "Feature B"],
    "assumptions": ["API returns JSON"],
    "assumptions_verified": ["API returns JSON"],
    "evidence": {
        "test_results": "All passing",
        "code_changes": ["module.py"],
        "validation": "ruff check passed",
    },
})
assert passed, f"Self-check failed: {issues}"
```

### 3. ReflexionPattern (`src/superclaude/pm_agent/reflexion.py`)

Cross-session error learning and prevention.

**Storage**:
- `docs/memory/solutions_learned.jsonl` — Append-only error log (primary lookup)
- `docs/mistakes/[test-name]-YYYY-MM-DD.md` — Detailed analysis documents (when root cause provided)

**Error signature matching**: Uses word-overlap similarity (threshold 0.7) after normalizing numbers.

**Process**:
1. Error detected → check `solutions_learned.jsonl` for similar signatures
2. If match found → apply known solution (0 additional tokens)
3. If new error → investigate, call `record_error()`, document for future sessions

```python
reflexion = ReflexionPattern()  # Defaults to docs/memory/ in cwd

# Check for known solution before investigating
solution = reflexion.get_solution({
    "error_type": "AssertionError",
    "error_message": "Expected 5, got 3",
})

# Record new error with analysis
reflexion.record_error({
    "test_name": "test_pagination",
    "error_type": "AssertionError",
    "error_message": "Expected 5, got 3",
    "root_cause": "Off-by-one in pagination logic",
    "solution": "Use 0-based indexing consistently",
    "prevention": "Add boundary condition tests",
    "lesson": "Always test first and last page",
})
```

### 4. TokenBudgetManager (`src/superclaude/pm_agent/token_budget.py`)

Token allocation by task complexity.

| Complexity | Limit | Use Case |
|------------|-------|----------|
| `simple` | 200 | Typo fix, trivial change |
| `medium` | 1,000 | Bug fix, small feature |
| `complex` | 2,500 | Large feature, refactoring |

```python
manager = TokenBudgetManager(complexity="medium")
manager.allocate(500)        # Returns True/False
manager.remaining            # Tokens left (property)
manager.remaining_tokens()   # Same (backward-compat method)
manager.reset()              # Reset used counter
```

---

## Testing with PM Agent

```python
@pytest.mark.confidence_check
def test_feature(confidence_checker):
    """Pre-execution: auto-skips if confidence < 70%"""
    context = {
        "test_name": "test_feature",
        "test_file": __file__,
        "duplicate_check_complete": True,
        "architecture_check_complete": True,
        "official_docs_verified": True,
        "oss_reference_complete": True,
        "root_cause_identified": True,
    }
    assert confidence_checker.assess(context) >= 0.7


@pytest.mark.self_check
def test_implementation(self_check_protocol):
    """Post-implementation: validates evidence"""
    passed, issues = self_check_protocol.validate({
        "tests_passed": True,
        "test_output": "5 passed",
        "requirements": ["A", "B"],
        "requirements_met": ["A", "B"],
        "assumptions": [],
        "assumptions_verified": [],
        "evidence": {
            "test_results": "passed",
            "code_changes": ["module.py"],
            "validation": "ruff ok",
        },
    })
    assert passed, f"Validation failed: {issues}"


@pytest.mark.reflexion
def test_error_learning(reflexion_pattern):
    """If test fails, records error for future prevention"""
    pass


@pytest.mark.complexity("medium")  # simple: 200, medium: 1000, complex: 2500
def test_with_budget(token_budget):
    """Token budget fixture respects complexity marker"""
    assert token_budget.limit == 1000
```

---

## Parallel Execution Framework

`src/superclaude/execution/parallel.py` implements the **Wave -> Checkpoint -> Wave** pattern.

```python
from superclaude.execution.parallel import ParallelExecutor, Task

executor = ParallelExecutor(max_workers=10)

tasks = [
    # Wave 1: Independent reads (run in parallel — no depends_on)
    Task("read1", "Read config.py", lambda: read("config.py"), []),
    Task("read2", "Read utils.py",  lambda: read("utils.py"),  []),
    Task("read3", "Read main.py",   lambda: read("main.py"),   []),
    # Checkpoint: Analysis depends on all three reads
    Task("analyze", "Analyze", lambda: analyze(), ["read1", "read2", "read3"]),
    # Wave 2: Edits run in parallel after analysis
    Task("edit1", "Edit config.py", lambda: edit("config.py"), ["analyze"]),
    Task("edit2", "Edit utils.py",  lambda: edit("utils.py"),  ["analyze"]),
]

plan = executor.plan(tasks)    # Detects parallel groups via topological sort
results = executor.execute(plan)
```

**Convenience utilities**:
- `parallel_file_operations(files, operation)` — Runs one operation on many files in parallel
- `should_parallelize(items, threshold=3)` — Returns True when count >= threshold

---

## Slash Commands

Commands are installed to `~/.claude/commands/sc/` and invoked with the `/sc:` prefix.

**Install/update**:
```bash
superclaude install         # Install all 30 commands
superclaude install --force # Force reinstall/update
# Restart Claude Code after installing to activate commands
```

**Command reference** (30 commands):

| Command | Purpose |
|---------|---------|
| `/sc:analyze` | Code analysis and review |
| `/sc:build` | Build/compile operations |
| `/sc:implement` | Feature implementation |
| `/sc:improve` | Code quality improvements |
| `/sc:test` | Test generation and execution |
| `/sc:document` | Documentation generation |
| `/sc:git` | Git operations |
| `/sc:pm` | PM Agent workflow |
| `/sc:task` | Task management |
| `/sc:troubleshoot` | Debugging and issue resolution |
| `/sc:research` | Deep web research (parallel search) |
| `/sc:index-repo` | Repository indexing for context optimization |
| `/sc:agent` | Launch specialized AI agents |
| `/sc:design` | Architecture and system design |
| `/sc:brainstorm` | Collaborative idea exploration |
| `/sc:reflect` | Introspection and learning |
| `/sc:explain` | Code explanation |
| `/sc:estimate` | Effort estimation |
| `/sc:load` | Load cross-session context |
| `/sc:save` | Save session context |
| `/sc:spawn` | Spawn sub-agents |
| `/sc:workflow` | Workflow automation |
| `/sc:cleanup` | Workspace cleanup |
| `/sc:recommend` | Command recommendations |
| `/sc:spec-panel` | Specification review panel |
| `/sc:business-panel` | Business requirements panel |
| `/sc:select-tool` | Tool selection guidance |
| `/sc:help` | Full help with all flags |
| `/sc` | Command dispatcher / list |

---

## Specialized AI Agents

Located in `src/superclaude/agents/`. Invoked via `/sc:agent [name]` or auto-activated by context keywords. Manual override: `@agent-security "review auth"` routes directly.

| Agent | Trigger Context |
|-------|----------------|
| `backend-architect` | API design, database, server-side |
| `frontend-architect` | UI components, CSS, React/Vue/Angular |
| `devops-architect` | CI/CD, Docker, Kubernetes, deployment |
| `security-engineer` | Auth, vulnerabilities, OWASP, encryption |
| `performance-engineer` | Profiling, optimization, benchmarking |
| `quality-engineer` | Testing strategy, code review, QA |
| `python-expert` | Python patterns, async, type hints |
| `refactoring-expert` | Code restructuring, design patterns |
| `requirements-analyst` | Requirements elicitation, user stories |
| `root-cause-analyst` | Debugging, failure investigation |
| `system-architect` | High-level architecture, system design |
| `technical-writer` | Documentation, README, API docs |
| `learning-guide` | Teaching, code explanation, mentoring |
| `socratic-mentor` | Guided discovery, questioning technique |
| `pm-agent` | PM Agent workflow, confidence checking |
| `deep-research-agent` | Autonomous web research |

---

## Behavioral Modes

Located in `src/superclaude/modes/`. Automatically activated by context:

| Mode | Trigger | Behavior |
|------|---------|---------|
| `Brainstorming` | Vague requests, "thinking about", "not sure" | Collaborative discovery, probing questions |
| `Introspection` | Self-analysis, error recovery, meta-cognition | Transparent reasoning (markers: thinking, target, lightning) |
| `Task Management` | >3 steps, >2 directories, complex scope | Orchestrate via delegation, TodoWrite |
| `Orchestration` | Multi-tool ops, parallel execution opportunities | Optimize tool selection, batch operations |
| `Token Efficiency` | Context >75%, `--uc` flag, large-scale ops | Symbol communication, 30–50% token reduction |
| `DeepResearch` | Research queries, web search requests | Parallel search, evidence-based findings |
| `Business Panel` | Business requirements, stakeholder analysis | Multi-perspective business analysis |

---

## Flags System

Located in `src/superclaude/core/FLAGS.md`. Modify Claude's execution behavior.

### Analysis Depth
- `--think` — Standard structured analysis (~4K tokens), enables Sequential
- `--think-hard` — Deep analysis (~10K tokens), enables Sequential + Context7
- `--ultrathink` — Maximum depth (~32K tokens), enables all MCP servers

### MCP Server Activation
- `--c7` / `--context7` — Official documentation lookup (library imports, framework questions)
- `--seq` / `--sequential` — Multi-step reasoning (complex debugging, architecture)
- `--magic` — UI component generation (UI requests, design systems)
- `--morph` / `--morphllm` — Bulk code transformations (pattern-based edits)
- `--serena` — Semantic code analysis, session persistence
- `--play` / `--playwright` — Browser automation, E2E testing
- `--chrome` / `--devtools` — Performance auditing, debugging
- `--tavily` — Web search, real-time information
- `--all-mcp` — Enable all MCP servers
- `--no-mcp` — Disable all MCP servers (native tools + WebSearch only)

### Execution Control
- `--delegate [auto|files|folders]` — Sub-agent parallel processing (trigger: >7 dirs or >50 files)
- `--concurrency [n]` — Max concurrent operations (1–15)
- `--loop` — Iterative improvement cycles
- `--iterations [n]` — Improvement cycle count (1–10)
- `--validate` — Pre-execution risk assessment (trigger: risk score >0.7)
- `--safe-mode` — Maximum validation, conservative execution

### Output
- `--uc` / `--ultracompressed` — 30–50% token reduction via symbol communication
- `--scope [file|module|project|system]` — Analysis boundary
- `--focus [performance|security|quality|architecture|accessibility|testing]` — Domain focus

**Priority rules**: `--safe-mode > --validate > optimization flags`; `--no-mcp` overrides all individual MCP flags; `--ultrathink > --think-hard > --think`.

---

## MCP Server Integration

**Recommended**: Use **airis-mcp-gateway** for unified MCP management (requires Docker).

```bash
superclaude mcp                              # Interactive install (gateway default)
superclaude mcp --list                       # List available servers
superclaude mcp --servers tavily context7    # Install individual servers
superclaude mcp --scope project              # Project-scoped installation
superclaude mcp --dry-run                    # Preview without installing
```

**AIRIS MCP Gateway** (`localhost:9400`):
- Single SSE endpoint with 60+ tools
- HOT/COLD tool management for 98% token reduction
- Includes: Tavily, Context7, Sequential, Serena, Mindbase, Playwright, Magic, Chrome DevTools, Morphllm

**Individual server matrix**:

| Server | Flag | Primary Use |
|--------|------|-------------|
| Tavily | `--tavily` | Web search, real-time info |
| Context7 | `--c7` | Official documentation |
| Sequential | `--seq` | Structured multi-step reasoning |
| Serena | `--serena` | Session persistence, semantic search |
| Mindbase | (gateway) | Cross-session learning |
| Playwright | `--play` | Browser automation, E2E testing |
| Magic | `--magic` | UI component generation |
| Chrome DevTools | `--chrome` | Performance, debugging |
| Morphllm | `--morph` | Bulk code transformations |

---

## Git Workflow

**Branch structure**: `master` (production) <- `integration` (testing) <- `feature/*`, `fix/*`, `docs/*`

**Standard workflow**:
```bash
git checkout -b feature/your-feature  # Branch from integration
# Develop with tests
uv run pytest
git commit -m "feat: description"     # Conventional commits
# Create PR to integration -> validate -> merge to master
```

**Conventional commit types**:
- `feat:` — New feature
- `fix:` — Bug fix
- `docs:` — Documentation
- `refactor:` — Code restructuring
- `test:` — Adding/updating tests
- `chore:` — Maintenance (version bumps, deps)

**Never commit**: `__pycache__/`, `*.pyc`, `.venv/`, `venv/`, API keys, secrets, `.env` files

### Parallel Development with Git Worktrees

When running multiple Claude Code sessions simultaneously, use `git worktree` to avoid conflicts:

```bash
git worktree add ../SuperClaude_Framework-integration integration
git worktree add ../SuperClaude_Framework-feature feature/pm-agent
# Each session works in its own worktree — no branch conflicts
git worktree remove ../SuperClaude_Framework-integration  # cleanup
```

---

## Code Quality Standards

```bash
# Linting (ruff — zero errors required)
make lint                            # ruff check .
# Formatting
make format                          # ruff format .
# Test coverage (target >80%)
uv run pytest --cov=superclaude --cov-report=term
```

**Tool configuration** (all in `pyproject.toml`):
- `ruff`: line-length 88, Python 3.10 target, rules E/F/I/N/W (E501 ignored — handled by formatter)
- `black`: line-length 88, Python 3.10–3.12
- `mypy`: Python 3.10, gradual typing (`disallow_untyped_defs = false`)
- `pytest`: strict markers, `--tb=short`, test paths = `tests/`

---

## CI/CD

GitHub Actions workflows (`.github/workflows/`):

| Workflow | Trigger | Jobs |
|----------|---------|------|
| `test.yml` | push/PR to master/integration | Tests (3.10–3.12), Lint, Plugin check, Doctor check |
| `publish-pypi.yml` | Release events | PyPI publication |
| `quick-check.yml` | PRs | Fast feedback |
| `readme-quality-check.yml` | PRs | README validation |

The test workflow runs 4 parallel jobs: tests on Python 3.10/3.11/3.12, linting, pytest plugin verification, and `superclaude doctor`. Coverage uploaded to Codecov (3.10 only).

---

## Version Management

Three sources must stay in sync:

| File | Role |
|------|------|
| `VERSION` | Framework version (source of truth, e.g., `4.2.0`) |
| `pyproject.toml` | Python package version |
| `package.json` | NPM metadata version |
| `src/superclaude/__version__.py` | Runtime version string |

**Semantic versioning**: Major (breaking API) / Minor (new features) / Patch (bug fixes)

---

## Key Documentation Files

| File | Purpose |
|------|---------|
| `PLANNING.md` | Architecture, design principles, absolute rules — **read at session start** |
| `TASK.md` | Current tasks and priorities |
| `KNOWLEDGE.md` | Accumulated insights, troubleshooting, lessons learned |
| `CHANGELOG.md` | Version history (Keep a Changelog format) |
| `CONTRIBUTING.md` | Contribution guidelines |
| `DELETION_RATIONALE.md` | Rationale for removed files/features |
| `docs/developer-guide/` | Technical architecture, contributing, testing guides |
| `docs/getting-started/` | Installation, quick-start |
| `docs/memory/` | Cross-session memory (pm_context.md, reflexion.jsonl, solutions_learned.jsonl) |

---

## Core Development Principles

### 1. Evidence-Based Development
**Never guess** — verify with official docs (Context7 MCP, WebFetch, WebSearch) before implementing. All claims must be verifiable through tests or documentation.

### 2. Confidence-First Implementation
Check confidence BEFORE starting: >=90% proceed, 70–89% present alternatives and continue investigating, <70% STOP and ask questions.

### 3. Parallel-First Execution
Use **Wave -> Checkpoint -> Wave** pattern (3.5x faster than sequential):
```
Wave 1: [Read file1, Read file2, Read file3]  <- all in parallel
Checkpoint: Analyze all files together
Wave 2: [Edit file1, Edit file2, Edit file3]  <- all in parallel
```

### 4. Token Efficiency
- Simple (typo): 200 tokens
- Medium (bug fix): 1,000 tokens
- Complex (feature): 2,500 tokens
- Confidence check ROI: spend 100–200 to save 5,000–50,000

### 5. No Hallucinations
Use `SelfCheckProtocol` after every implementation. All claims require actual test output and evidence. Never use uncertainty language ("probably works", "should be fine").

---

## Absolute Rules

1. **Always use UV** — never `python -m pytest`, `pip install`, or `python script.py` directly
2. **Feature branches only** — never commit directly to `master`
3. **Tests required** — all new features need unit and/or integration tests
4. **Conventional commits** — `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`
5. **No partial features** — start = finish; no TODO stubs for core functionality
6. **Sync plugin sources** — `src/superclaude/` and `plugins/superclaude/` must stay in sync when modifying agents/commands/hooks/scripts/skills
7. **No secrets in commits** — no API keys, `.env` files, or credentials
8. **Read before editing** — always read existing code and docs before modifying

---

## Installation Methods

### End-User Installation

```bash
# Option 1: pipx (recommended)
pipx install superclaude
superclaude install

# Option 2: From source
git clone https://github.com/SuperClaude-Org/SuperClaude_Framework.git
cd SuperClaude_Framework
./install.sh
```

### Development Mode

```bash
make install   # uv pip install -e ".[dev]"
make verify    # checks package, pytest plugin, and health
make test      # run full test suite
make doctor    # health check
```

---

## Roadmap

### v4.2.0 (Current — 2026-01-18)
- Python package with pytest plugin (auto-loaded via entry points)
- PM Agent patterns: confidence, self-check, reflexion, token budget
- Parallel execution framework (Wave -> Checkpoint -> Wave)
- 30 slash commands with `/sc:` prefix namespace
- 14+ specialized AI agents, 7 behavioral modes
- AIRIS MCP Gateway option (requires Docker)
- MCP installer with 10 individual server options

### v4.3.0 (Planned)
- Complete placeholder implementations in `confidence.py` (actual duplicate/architecture/OSS checks)
- Comprehensive test coverage (>80%)
- Enhanced MCP server integration
- Documentation improvements

### v5.0 (Future)
- TypeScript plugin system (issue #419)
- Plugin marketplace and project-local `.claude-plugin/` detection
- Enhanced reflexion with mindbase semantic search
- Advanced parallel execution patterns
