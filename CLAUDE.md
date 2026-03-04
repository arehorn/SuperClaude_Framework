# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 🐍 Python Environment Rules

**CRITICAL**: This project uses **UV** for all Python operations. Never use `python -m`, `pip install`, or `python script.py` directly.

### Required Commands

```bash
# All Python operations must use UV
uv run pytest                    # Run tests
uv run pytest tests/pm_agent/   # Run specific tests
uv pip install package           # Install dependencies
uv run python script.py          # Execute scripts
```

### UV Installation (if not present)

```bash
# macOS/Linux (recommended)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

## 📂 Project Structure

**Current v4.2.0 Architecture**: Python package with slash commands

```
# Claude Code Configuration
.claude/
├── settings.json        # User settings (currently empty - project uses defaults)
└── skills/              # Installed skills
    └── confidence-check/

# Python Package (src/ layout)
src/superclaude/         # Core Python package
├── __init__.py          # Exports: ConfidenceChecker, SelfCheckProtocol, ReflexionPattern
├── __version__.py       # Version management
├── pytest_plugin.py     # Auto-loaded pytest integration (entry point: pytest11)
│
├── pm_agent/            # PM Agent patterns
│   ├── confidence.py    # Pre-execution confidence check
│   ├── self_check.py    # Post-implementation validation
│   ├── reflexion.py     # Error learning (solutions_learned.jsonl)
│   └── token_budget.py  # Token allocation by complexity
│
├── execution/           # Parallel execution framework
│   ├── parallel.py      # Wave→Checkpoint→Wave pattern (3.5x speedup)
│   ├── reflection.py    # Meta-reasoning
│   └── self_correction.py  # Error recovery
│
├── cli/                 # Command-line interface
│   ├── main.py          # superclaude command (click-based)
│   ├── doctor.py        # Health checks
│   ├── install_commands.py  # Slash command installer
│   ├── install_mcp.py   # MCP server installer
│   └── install_skill.py # Skill installer
│
├── agents/              # 20 specialized AI agent definitions (.md)
├── commands/            # 30 slash command definitions (.md)
├── core/                # Core config: RULES.md, FLAGS.md, PRINCIPLES.md, RESEARCH_CONFIG.md
├── hooks/               # Hook configuration (hooks.json - SessionStart hook)
├── mcp/                 # 10 MCP server docs + configs/
│   └── configs/         # JSON configs (tavily, context7, serena, etc.)
├── modes/               # 7 behavioral mode definitions (.md)
├── scripts/             # Internal utility scripts
└── skills/              # Skill implementations
    └── confidence-check/ # TypeScript confidence skill (confidence.ts)

# TypeScript Plugin Sources (v5.0 - future, not yet active)
plugins/superclaude/
├── agents/, commands/, hooks/, scripts/, skills/, modes/, core/, mcp/

# Tests
tests/
├── conftest.py          # Shared fixtures
├── unit/                # Component tests (confidence, self_check, reflexion, token_budget, cli)
└── integration/         # Plugin integration tests

# Documentation
docs/                    # 20+ subdirectories
├── user-guide/          # User documentation (+ zh, jp, kr translations)
├── developer-guide/     # Development guides
├── architecture/        # Architecture decisions
├── reference/           # API reference
├── mcp/                 # MCP server documentation
├── research/            # Research findings
├── memory/              # Session memory (solutions_learned.jsonl)
└── troubleshooting/     # Error solutions

# Build & Config
scripts/                 # Root-level build scripts
├── build_superclaude_plugin.py  # Plugin build (dist/)
├── analyze_workflow_metrics.py
├── ab_test_workflows.py
└── uninstall_legacy.sh

PLANNING.md              # Architecture, absolute rules, roadmap
TASK.md                  # Current tasks and backlog
KNOWLEDGE.md             # Accumulated insights and troubleshooting
VERSION                  # Version: 4.2.0
.pre-commit-config.yaml  # Pre-commit hooks (ruff, conventional commits, secrets detection)
.github/workflows/       # CI/CD (test.yml, publish-pypi.yml, quick-check.yml)
```

---

## 🔧 Development Workflow

### Essential Commands

```bash
# Setup
make install          # Install in editable mode with dev dependencies
make verify           # Verify installation (package, plugin, health)

# Testing
make test             # Run full test suite
uv run pytest tests/pm_agent/ -v              # Run specific directory
uv run pytest tests/test_file.py -v           # Run specific file
uv run pytest -m confidence_check             # Run by marker
uv run pytest --cov=superclaude               # With coverage

# Code Quality
make lint             # Run ruff linter
make format           # Format code with ruff
make doctor           # Health check diagnostics

# CLI Operations
superclaude install                          # Install slash commands to ~/.claude/commands/sc/
superclaude install --list                   # List all available commands
superclaude install --force                  # Force reinstall
superclaude update                           # Update commands to latest version
superclaude install-skill confidence-check   # Install a skill
superclaude doctor                           # Health check
superclaude --version                        # Show version

# MCP Servers
superclaude mcp                              # Interactive install (gateway default)
superclaude mcp --list                       # List available servers
superclaude mcp --servers airis-mcp-gateway  # Install AIRIS Gateway (recommended)
superclaude mcp --servers tavily context7    # Install individual servers
superclaude mcp --scope project              # Project-scoped installation
superclaude mcp --dry-run                    # Preview without installing

# Plugin Packaging (v5.0 prep)
make build-plugin            # Build plugin artefacts into dist/
make sync-plugin-repo        # Sync artefacts into ../SuperClaude_Plugin

# Maintenance
make clean            # Remove build artifacts
make uninstall-legacy # Remove old SuperClaude files from ~/.claude
```

> **Note**: Use `make install` (not `make dev`) — the Makefile target is named `install`.

---

## 📦 Core Architecture

### Pytest Plugin (Auto-loaded)

Registered via `pyproject.toml` entry point (`[project.entry-points.pytest11]`), automatically available after `make install`. No import needed in test files.

**Fixtures provided**:
- `confidence_checker` — Pre-execution confidence assessment
- `self_check_protocol` — Post-implementation validation
- `reflexion_pattern` — Error learning and prevention
- `token_budget` — Token allocation by complexity level
- `pm_context` — Combined PM Agent context

**Auto-markers** (applied by directory):
- Tests in `tests/unit/` → `@pytest.mark.unit`
- Tests in `tests/integration/` → `@pytest.mark.integration`
- Files matching `*hallucination*` → `@pytest.mark.hallucination`
- Files matching `*performance*` → `@pytest.mark.performance`

**Custom markers**:
- `@pytest.mark.confidence_check` — Pre-execution check (skips if < 70%)
- `@pytest.mark.self_check` — Post-implementation validation
- `@pytest.mark.reflexion` — Records errors for future prevention
- `@pytest.mark.complexity("simple"|"medium"|"complex")` — Token budget allocation

### PM Agent - Three Core Patterns

**1. ConfidenceChecker** (`src/superclaude/pm_agent/confidence.py`)

Pre-execution confidence assessment. Run before starting any implementation.

| Confidence | Action |
|-----------|--------|
| ≥ 90% | Proceed with implementation |
| 70–89% | Present alternatives, continue investigating |
| < 70% | STOP — ask questions, investigate more |

Scoring breakdown (checks are currently placeholder-based, relying on context flags):

| Check | Weight | Context Key |
|-------|--------|-------------|
| No duplicate implementations | 25% | `duplicate_check_complete` |
| Architecture compliance | 25% | `architecture_check_complete` |
| Official documentation verified | 20% | `official_docs_verified` or `has_official_docs` |
| Working OSS implementations referenced | 15% | `oss_reference_complete` |
| Root cause identified | 15% | `root_cause_identified` |

**ROI**: Spend 100–200 tokens on confidence check → save 5,000–50,000 tokens on wrong-direction work.

**2. SelfCheckProtocol** (`src/superclaude/pm_agent/self_check.py`)

Post-implementation evidence-based validation. The Four Questions:
1. Are all tests passing? (require actual output)
2. Are all requirements met? (list each)
3. No assumptions without verification? (show docs)
4. Is there evidence? (test results, code changes, validation)

**3. ReflexionPattern** (`src/superclaude/pm_agent/reflexion.py`)

Error learning and cross-session prevention. Persists learned solutions to `docs/memory/solutions_learned.jsonl`.

### Parallel Execution

**Wave → Checkpoint → Wave pattern** (`src/superclaude/execution/parallel.py`):
- 3.5x faster than sequential execution
- Automatic dependency analysis

```python
# Wave 1: Independent reads (parallel)
[Read(file1), Read(file2), Read(file3)]
# Checkpoint: Analyze all results together
analyze_files(...)
# Wave 2: Independent edits (parallel)
[Edit(file1), Edit(file2), Edit(file3)]
```

Use when: reading multiple files, editing multiple unrelated files, parallel searches.
Do NOT use when: operations have dependencies, building context step-by-step.

### Slash Commands (v4.2.0)

Installed to `~/.claude/commands/sc/` via `superclaude install`. Use the `/sc:<name>` format in Claude Code.

**Full list of 30 available commands**:

| Command | Purpose |
|---------|---------|
| `/sc:agent` | Spawn specialized AI agents |
| `/sc:analyze` | Deep code/system analysis |
| `/sc:brainstorm` | Structured ideation sessions |
| `/sc:build` | Build and compilation workflows |
| `/sc:business-panel` | Business expert panel simulation |
| `/sc:cleanup` | Code and repo cleanup |
| `/sc:design` | Architecture and system design |
| `/sc:document` | Generate documentation |
| `/sc:estimate` | Effort and complexity estimation |
| `/sc:explain` | Explain code or concepts |
| `/sc:git` | Git workflow automation |
| `/sc:help` | Show available commands |
| `/sc:implement` | Implement features with PM Agent checks |
| `/sc:improve` | Iterative improvement workflows |
| `/sc:index` | Index repository contents |
| `/sc:index-repo` | Deep repository indexing |
| `/sc:load` | Load context or sessions |
| `/sc:pm` | Project management operations |
| `/sc:recommend` | Get recommendations and options |
| `/sc:reflect` | Retrospective and learning |
| `/sc:research` | Deep research workflows |
| `/sc:save` | Save session state |
| `/sc:sc` | SuperClaude meta-commands |
| `/sc:select-tool` | Tool selection assistance |
| `/sc:spawn` | Spawn parallel sub-agents |
| `/sc:spec-panel` | Specification review panel |
| `/sc:task` | Task management |
| `/sc:test` | Test generation and execution |
| `/sc:troubleshoot` | Systematic debugging |
| `/sc:workflow` | Multi-step workflow orchestration |

### Specialized Agents (20)

Defined in `src/superclaude/agents/`, invoked via `/sc:agent`:

- `backend-architect` — Backend system design
- `business-panel-experts` — Multi-expert business analysis
- `deep-research` / `deep-research-agent` — In-depth research
- `devops-architect` — Infrastructure and CI/CD
- `frontend-architect` — UI/UX architecture
- `learning-guide` — Educational assistance
- `performance-engineer` — Performance optimization
- `pm-agent` — Project management
- `python-expert` — Python-specific expertise
- `quality-engineer` — QA and testing
- `refactoring-expert` — Code refactoring
- `repo-index` — Repository indexing
- `requirements-analyst` — Requirements analysis
- `root-cause-analyst` — Bug root cause analysis
- `security-engineer` — Security review
- `self-review` — Self-critique and validation
- `socratic-mentor` — Guided learning via Socratic method
- `system-architect` — Holistic system design
- `technical-writer` — Documentation generation

### Behavioral Modes (7)

Defined in `src/superclaude/modes/`. Activated contextually or via commands:

| Mode | Description |
|------|-------------|
| `Brainstorming` | Open-ended ideation and creative exploration |
| `Business_Panel` | Multi-expert business perspective simulation |
| `DeepResearch` | Comprehensive research with citations |
| `Introspection` | Self-analysis and meta-reasoning |
| `Orchestration` | Multi-agent coordination |
| `Task_Management` | Structured task tracking and planning |
| `Token_Efficiency` | Minimize token usage (30–50% reduction) |

---

## 🧪 Testing with PM Agent

### Example Test Patterns

```python
@pytest.mark.confidence_check
def test_feature(confidence_checker):
    """Pre-execution confidence check - skips if < 70%"""
    context = {
        "test_name": "test_feature",
        "duplicate_check_complete": True,
        "architecture_check_complete": True,
        "official_docs_verified": True,
        "oss_reference_complete": True,
        "root_cause_identified": True,
    }
    assert confidence_checker.assess(context) >= 0.7

@pytest.mark.self_check
def test_implementation(self_check_protocol):
    """Post-implementation validation with evidence"""
    implementation = {"code": "...", "tests": [...]}
    passed, issues = self_check_protocol.validate(implementation)
    assert passed, f"Validation failed: {issues}"

@pytest.mark.reflexion
def test_error_learning(reflexion_pattern):
    """If test fails, reflexion records error for future prevention"""
    pass

@pytest.mark.complexity("medium")  # simple: 200, medium: 1000, complex: 2500
def test_with_budget(token_budget):
    """Token budget allocation by complexity level"""
    assert token_budget.limit == 1000
```

---

## 🌿 Git Workflow

**Branch structure**: `master` (production) ← `integration` (testing) ← `feature/*`, `fix/*`, `docs/*`

**Standard workflow**:
1. Create branch from `integration`: `git checkout -b feature/your-feature`
2. Develop with tests: `uv run pytest`
3. Commit: `git commit -m "feat: description"` (conventional commits)
4. Merge to `integration` → validate → merge to `master`

**Conventional commit types**: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`

**Never commit**: `__pycache__/`, `*.pyc`, `.venv/`, API keys, secrets, personal files

**Current branch**: See git status in session start output

### Parallel Development with Git Worktrees

**CRITICAL**: When running multiple Claude Code sessions in parallel, use `git worktree` to avoid conflicts.

```bash
# Create worktree for integration branch
cd ~/github/SuperClaude_Framework
git worktree add ../SuperClaude_Framework-integration integration

# Create worktree for feature branch
git worktree add ../SuperClaude_Framework-feature feature/pm-agent

# Cleanup
git worktree remove ../SuperClaude_Framework-integration
```

---

## 📝 Key Documentation Files

| File | Purpose |
|------|---------|
| **PLANNING.md** | Architecture, design principles, absolute rules, roadmap |
| **TASK.md** | Current tasks, priorities, and backlog |
| **KNOWLEDGE.md** | Accumulated insights, troubleshooting, best practices |
| **CONTRIBUTING.md** | Contribution guidelines |

Additional docs in `docs/user-guide/`, `docs/developer-guide/`, `docs/reference/`

---

## 💡 Core Development Principles

### 1. Evidence-Based Development

**Never guess** — verify with official docs (Context7 MCP, WebFetch, WebSearch) before implementation. Check existing code (Glob/Grep) before adding anything new.

Hallucination red flags — never say these without evidence:
- "Tests pass" (without showing output)
- "Everything works" (without evidence)
- "Implementation complete" (with failing tests)
- "Probably works" language

### 2. Confidence-First Implementation

Check confidence BEFORE starting: ≥90% proceed, 70–89% present alternatives, <70% ask questions.
**ROI**: Spend 100–200 tokens to save 5,000–50,000 tokens on wrong-direction work.

### 3. Parallel-First Execution

Use **Wave → Checkpoint → Wave** pattern (3.5x faster). Batch all independent reads and writes.

### 4. Token Efficiency

- Simple (typo/comment): 200 tokens
- Medium (bug fix): 1,000 tokens
- Complex (new feature): 2,500 tokens
- Confidence check ROI: 25–250x

### 5. The Four Questions (Anti-Hallucination)

Before claiming completion, answer with evidence:
1. Are all tests passing? (show actual output)
2. Are all requirements met? (list each requirement)
3. No assumptions without verification? (show documentation)
4. Is there evidence? (test results, code changes, validation)

---

## 🔧 MCP Server Integration

**Recommended**: Use **airis-mcp-gateway** for unified MCP management (requires Docker).

```bash
superclaude mcp  # Interactive install, gateway is default
```

**All available MCP servers** (defined in `src/superclaude/mcp/`):

| Server | Purpose | Priority |
|--------|---------|----------|
| **airis-mcp-gateway** | Unified gateway: 60+ tools, 98% token reduction, Web UI | Recommended |
| **tavily** | Web search for Deep Research | High |
| **context7** | Official documentation (prevent hallucination) | High |
| **sequential** | Token-efficient reasoning (30–50% reduction) | High |
| **serena** | Session persistence and code understanding | High |
| **mindbase** | Cross-session learning memory | High |
| **playwright** | Browser automation | Optional |
| **magic** | UI components | Optional |
| **chrome-devtools** | Browser performance profiling | Optional |
| **morphllm** | LLM routing and optimization | Optional |
| **airis-agent** | Agent orchestration | Optional |

**Gateway Benefits**: 60+ tools via single SSE endpoint, 98% token reduction, Web UI dashboard.

Always prefer MCP tools over speculation for documentation/research.

---

## 🚀 Development & Installation

### Standard Installation

```bash
# Option 1: pipx (recommended for users)
pipx install superclaude
superclaude install          # Install slash commands to ~/.claude/commands/sc/
superclaude mcp              # Install MCP servers (optional)

# Option 2: Direct from repo with install script
git clone https://github.com/SuperClaude-Org/SuperClaude_Framework.git
cd SuperClaude_Framework
./install.sh

# Option 3: Development mode (for contributors)
make install                 # Install in editable mode with dev deps (NOT 'make dev')
make verify                  # Verify installation
```

### Plugin System (v5.0 - Not Yet Available)

The TypeScript plugin system (`plugins/superclaude/`, marketplace) is planned for v5.0.
See `docs/plugin-reorg.md` and issue [#419](https://github.com/SuperClaude-Org/SuperClaude_Framework/issues/419).

---

## 📊 Package Information

**Package name**: `superclaude`
**Version**: 4.2.0 (see `VERSION` file and `pyproject.toml`)
**Python**: >=3.10
**Build system**: hatchling (PEP 517)
**License**: MIT

**Entry points** (`pyproject.toml`):
- CLI: `superclaude` → `superclaude.cli.main:main`
- Pytest plugin: `superclaude` → `superclaude.pytest_plugin` (auto-loaded by pytest)

**Core dependencies**: pytest>=7.0.0, click>=8.0.0, rich>=13.0.0

**Dev dependencies**: pytest-cov, pytest-benchmark, scipy, black, ruff, mypy

---

## 🚧 Known Issues & Open Tasks

See **TASK.md** for full backlog. Key open items (as of v4.2.0):

1. **Placeholder implementations** — `confidence.py` methods `_no_duplicates()`, `_architecture_compliant()`, `_has_oss_reference()`, `_root_cause_identified()` are stubs that rely on context dict flags rather than actual code analysis
2. **Test coverage** — Currently low; target >80% for v4.3.0
3. **Mindbase integration** — Planned for `reflexion.py` cross-session memory (`reflexion.py` line 173)
4. **package.json version** — Shows 4.1.7, differs from pyproject.toml 4.2.0 (known inconsistency)
5. **sys.path hack** — `cli/main.py` line 13 has `sys.path.insert(0, ...)` that shouldn't be needed with proper installation
6. **CLI enhancements** — `superclaude init`, `superclaude check`, `superclaude validate` planned

---

## 🗺️ Roadmap

### v4.2.0 (Current)
- ✅ Python package with pytest plugin auto-discovery
- ✅ PM Agent patterns (confidence, self-check, reflexion, token budget)
- ✅ Parallel execution framework (Wave→Checkpoint→Wave)
- ✅ CLI tools with 30 slash commands
- ✅ AIRIS MCP Gateway integration
- ✅ 20 specialized AI agents
- ✅ 7 behavioral modes
- ✅ Explicit command boundaries and handoff instructions

### v4.3.0 (Next)
- [ ] Complete confidence.py placeholder implementations with real code search
- [ ] Test coverage >80%
- [ ] Enhanced MCP server integration
- [ ] Improved documentation

### v5.0 (Future)
- [ ] TypeScript plugin system (issue [#419](https://github.com/SuperClaude-Org/SuperClaude_Framework/issues/419))
- [ ] Plugin marketplace and distribution
- [ ] Project-local `.claude-plugin/` detection and auto-loading
- [ ] Enhanced reflexion with Mindbase cross-session memory
- [ ] Advanced parallel execution patterns with automatic dependency detection
