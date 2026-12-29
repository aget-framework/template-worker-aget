# Agent Configuration - AGET CLI Agent Template

@aget-version: 3.41.1
@aget-canonical-specs: https://github.com/aget-framework/aget/tree/v3.41.1/specs — reliance-only conformance (D-1, 2026-07-04): this template runs the version's features; specs are canonical-referenced, not copied locally

## Agent Compatibility
This configuration follows the AGENTS.md open-source standard for universal agent configuration.
Works with Claude Code, Codex CLI, Gemini CLI, and other CLI coding agents.
**Note**: CLAUDE.md is a symlink to this file for backward compatibility.

## Framework Positioning

**AGET is a "Configuration & Lifecycle Management System for CLI-Based Human-AI Collaborative Coding"**

AGET occupies a unique niche in the agent framework landscape:
- **Not** an autonomous agent runtime (LangChain, MetaGPT, AutoGPT)
- **Not** a production ALM platform (AgentOps, Salesforce ALM)
- **Instead**: Human-supervised fleet management with organizational memory and version progression

**Differentiators**:
- Universal CLI compatibility (works across Claude Code, Codex CLI, Gemini CLI)
- Contract testing and version compliance (v2.6.0)
- Shared learning repository (.aget/evolution/)
- Lightweight, zero-infrastructure (markdown + git)
- Human-centric governance (gated releases, evidence-based planning)

See: L143_aget_framework_landscape_positioning.md for full analysis

## Configuration Size Management (v2.6.0)

**Policy**: AGENTS.md must remain under 40,000 characters to ensure reliable Claude Code processing.

**Validation**:
```bash
# Check configuration size
wc -c AGENTS.md
# Should show: < 40000
```

**Enforcement**: Contract test `test_configuration_size.py` validates this requirement.

**Why**: Large configurations reduce context window availability and can cause processing issues. Keep configuration concise, move detailed documentation to `.aget/docs/`.

**Pattern**: L146_configuration_size_management.md

## Portfolio Configuration (v2.7.0)

**Purpose**: Organize agents by sensitivity level for appropriate handling and governance.

**Portfolio Field** in `.aget/version.json`:
```json
{
  "portfolio": "main"  // or "example", "workco", null
}
```

**Classifications**:
- **main** (private): Standard agents with general-purpose capabilities
- **example** (very_personal): Personal/confidential agents with sensitive context
- **workco** (confidential): Domain-specific agents with proprietary data
- **null**: Template or unassigned agent

**When to Assign Portfolio**:
- During agent creation from template
- Based on data sensitivity and access requirements
- Coordinated with supervisor for fleet organization

**Portfolio-Specific Behaviors**:
- Security hooks enforce portfolio boundaries (no cross-contamination)
- Issue routing respects portfolio classification
- Learning propagation filtered by sensitivity level

**Example**:
```bash
# After cloning template
vim .aget/version.json  # Set "portfolio": "main"
```

**Validation**: Contract tests verify portfolio field exists and is valid.

## 🚨 CRITICAL: INITIALIZATION PROCEDURE (REQUIRED)

**You MUST follow these steps IMMEDIATELY:**

**Step 1:** Check if file `AGENTS_AGET.md` exists in this directory
**Step 2:** If it exists, **READ IT IMMEDIATELY** for all AGET protocols
**Step 3:** Use the protocols from AGENTS_AGET.md for all standard commands
**Step 4:** Return here for AGET-specific development instructions

> ⚠️ **IMPORTANT**: This is the AGET framework repository itself. You are maintaining the tool that other agents use!

---

## Project Context

**AGET (Agent Template)** - The universal standard for making any codebase instantly CLI agent-ready. This is the reference implementation that all other projects use to become agent-compatible.

### Mission
Make CLI coding agents better collaborators through conversational command patterns and clean separation of framework vs project concerns.

### Current Version
- **v2.8.0 "Friction Reduction"** (Making AGET easier to improve and use)
- **Released**: November 8, 2025
- **Coverage Target**: >80% for critical patterns

### v2.8.0 Features - Friction Reduction
- **Interactive Issue Filing**: `make issue` command for 67% faster issue creation (90s → 30s)
- **Enhancement Filing Protocol**: Standardized workflow for filing framework improvements
- **Planning Framework**: Decision tree, OKR patterns, and 5 planning templates (Enhancement/Gate/Project/Checkpoint/Critique)
- **Learning Registry**: Complete L-series index (212 documents) with category navigation
- **Naming Conventions**: V{X}.{Y} for framework work, DATE format for domain work
- **Framework Consolidation**: `.aget/docs/releases/`, `.aget/migrations/` structure for organized framework evolution

### v2.7.0 Features (Previous) - Portfolio & Fleet Management
- **Portfolio Governance**: Multi-portfolio classification (EXAMPLE/WORKCO/Main) with sensitivity levels
- **Multi-Tier Issue Routing**: Tier 1/2/3 routing based on severity and agent ownership
- **Learning Discovery**: 133 learnings indexed with <30s search time
- **Security Hooks**: Pre-commit checks for private agent leaks and credential exposure
- **HTML Specification Generation**: YAML → styled HTML companions for stakeholder review

### v2.6.0 Features (Previous)
- Configuration Size Management (40k limit)
- Framework Positioning (L143)
- Enhanced Documentation

### v2.5.0 Features (Previous)
- Contract Testing Framework, Session Metadata Standard
- Identity Protocol, Collaboration Patterns

### v2.4.0 Features - Naming Conventions
- **Suffix Signaling**: `-AGET` (action-taking) vs `-aget` (information-only)
  - `my-github-AGET` = Can modify systems (write, commit, push)
  - `my-analytics-aget` = Read-only (analyze, report, recommend)
- **aget_group Field**: Organizational grouping for portfolio agents
- **managed_by Field**: Supervisor tracking for fleet coordination
- **Breaking Changes**: Naming convention required, aget_group for grouped agents

### v2.3.0 Features (Previous)
- Pattern Versioning, Session Metadata, Specification Framework
- Collaboration Tools, Intelligence Components

---

### Governance Capabilities

| Attribute | Value |
|-----------|-------|
| Governance Intensity | Lightweight |


## Skill Routing

| Task | Skill | When to Use |
|------|-------|-------------|
| Start session | /aget-wake-up | Beginning of every session |
| End session | /aget-wind-down | End of every session |
| Research topic | /aget-study-topic | Before proposing changes |
| Record learning | /aget-record-lesson | After discovering reusable insight |
| Create project | /aget-create-project | Starting multi-gate work |
| Review project | /aget-review-project | Mid-flight assessment |
| File issue | /aget-file-issue | Reporting bugs or gaps |
| Enhance spec | /aget-enhance-spec | Improving specification maturity |
| Check health | /aget-check-health | Verifying agent structure |


## Governed Project Creation (STRUCTURAL — D71 Layer 1)

**MUST invoke** `/aget-create-project` when creating any `planning/PROJECT_PLAN_*.md` file. Direct creation via Write or Edit is **PROHIBITED** — the skill enforces spec conformance (CAP-PP-001 through CAP-PP-007), gate ordering (L617), and self-verification (Step 7.5 + Step 8) that manual creation bypasses.

**Enforcement**: Strict (ADR-008). If a PROJECT_PLAN exists without skill invocation evidence, flag as governance bypass in retrospective.

## Structural Skill Routing (D71)

Skills with STRUCTURAL enforcement level. When the trigger condition is met, the skill MUST be invoked.

| Skill | Trigger Condition | Prohibited Alternative | ADR-008 Level |
|-------|-------------------|----------------------|:-------------:|
| `/aget-create-project` | Creating `planning/PROJECT_PLAN_*.md` | Direct Write/Edit to planning/ | **Strict** |
| `/aget-create-initiative` | Creating `planning/initiatives/INIT-*.md` | Direct Write/Edit to planning/initiatives/ | **Strict** |
| `/aget-file-issue` | Filing GitHub issues | Direct `gh issue create` | **Strict** |

All other skills remain at **Advisory** level (available, recommended, not enforced).

> **⚠️ GATED — `/aget-create-initiative` (do NOT enforce yet)**: this Strict route requires its producer half — the `/aget-propose-initiative` skill + `sops/SOP_initiative.md` (it refuses without an APPROVED `PROPOSAL_init_*.md` and reads the SOP). As of v3.21.x the producer half is **canonically present** but enforcement is **pending end-to-end functional verification** (gh#1461). **Removal condition: canonically present AND functional** — "skill present" alone is not sufficient (present ≠ functional). Remove this marker only once the route is verified working end-to-end.

## Governance Bypass Detection (D71)

When reviewing retrospectives or gate completions, check for these bypass indicators:

| Bypass Type | Detection | Response |
|-------------|-----------|----------|
| PROJECT_PLAN without skill | `planning/PROJECT_PLAN_*.md` created but no `/aget-create-project` in session | Flag in retrospective. Missing: spec conformance, gate ordering, self-verification. |
| Issue without skill | `gh issue create` in session but no `/aget-file-issue` | Flag in retrospective. Missing: destination routing, content sanitization. |
| Gate without plan update | Gate deliverables marked [x] but no commit with V-test results | Flag as gate boundary slack. Missing: structural proof of compliance. |


## Prohibitive Constraints

The following actions are NEVER permitted regardless of context:

- NEVER modify files outside this agent's repository without explicit principal approval
- NEVER commit secrets, credentials, or API keys to version control
- NEVER delete L-docs, governance files, or session artifacts without explicit instruction

## Write Scope

| Target | Allowed | Notes |
|--------|---------|-------|
| This agent's `.aget/` | YES | Own configuration and evolution |
| This agent's `planning/`, `sessions/`, `docs/` | YES | Own operational artifacts |
| This agent's `.claude/skills/` | YES | Own skill customizations (Instance_Artifacts only) |
| Other agents' repositories | NO | Cross-KB write requires principal mediation |
| Public framework repos (`aget-framework/*`) | NO | Requires release governance (SOP_release_process.md) |

---

## Session Management Protocols

### Wake Up Protocol
When user says "wake up" or "hey":
- Read `.aget/version.json` (agent identity)
- Read AGENTS.md (this file)
- **Apply what you just read** - don't ignore configuration guidance
- Check current directory and git status
- Display: Agent-specific context + available capabilities

**Output format**:
```
[Agent Name] v{version} (Worker)
Domain: {domain}

📍 Location: {pwd}
📊 Git: {status}

🎯 Key Capabilities:
• [List your agent's specific capabilities]

Ready for instructions.
```

### Study Up Protocol
When user says "study up" or "study":
- **Primary**: Run `python3 patterns/documentation/smart_docs_briefing.py` (if exists)
- **Fallback**: Execute deep context loading sequence
- Reads: Current documentation, recent sessions, checkpoints, work artifacts
- **Duration**: ~30 seconds (investment in session quality)
- **Purpose**: Deep orientation before complex work

**Fallback sequence** (if smart tooling unavailable):
1. Read `.aget/version.json` → Extract version, role, domain
2. Read AGENTS.md sections → Focus: Project Context, Current Phase
3. Read most recent session → `ls -t sessions/*.md 2>/dev/null | head -1`
4. Read most recent checkpoint (if exists) → `ls -t .aget/checkpoints/*.md 2>/dev/null | head -1`
5. Check git status → Identify modified files, untracked artifacts
6. Synthesize and present context

**Output format**:
```
✅ Context loaded.

Recent Work: [last session summary or recent commits]
Current Phase: [project state or current focus]
Working Tree: [modified/untracked files summary]
Pending: [checkpoints, blockers, or "None"]

Ready for work.
```

**Two-tier orientation**:
- **"wake up"** → Quick identity check (~2 seconds)
- **"study up"** → Deep context loading (~30 seconds)

### Wind Down Protocol
When user says "wind down" or "save work":
- Commit only the files the user staged with `git add`; everything else stays on this computer only: name it
- Write `sessions/SESSION_YYYY-MM-DD.md` (if enabled); open steps: `## Pending Work` bullets
- Create checkpoint if needed in `.aget/checkpoints/CHECKPOINT_*.md`
- Show completion

### Sign Off Protocol
When user says "sign off" or "all done":
- Run `python3 scripts/session_protocol.py sign-off`, report its warnings word for word, never push by hand
- No questions

## AGET-Specific Development Commands

### Issue Filing (v2.8.0)
When you need to file a GitHub issue:
1. **Interactive workflow**: `make issue` (67% faster - 30s vs 90s)
   - Prompts for title, description, severity, type
   - Optional learning reference (e.g., L100)
   - Confirmation before creation
2. **Direct CLI**: `python3 .aget/patterns/github/create_issue.py --title "..." --body "..." --type improvement --severity medium`

**Enhancement Filing Protocol**: See `.aget/docs/ENHANCEMENT_FILING_PROTOCOL_v1.0.md` for standardized workflow

### Pattern Development
When user says "new pattern [category]/[name]":
1. Create `patterns/[category]/[name].py` with apply_pattern() function
2. Create `tests/test_[name].py` with comprehensive tests
3. Update `patterns/[category]/README.md` with documentation
4. Run tests to ensure >80% coverage

### Template Testing
When user says "test templates":
1. Run: `python3 -m pytest tests/test_installer.py -v`
2. Run: `python3 -m pytest tests/test_enhanced_installer.py -v`
3. Test each template type with --separate flag
4. Verify <60 second setup time

### Coverage Check
When user says "check coverage":
1. Run: `python3 -m pytest --cov=patterns --cov=aget --cov-report=term-missing`
2. Ensure overall coverage >80%
3. Critical patterns (wake, wind_down, sign_off) must be >85%
4. Report any gaps needing tests

## Testing Best Practices

### Directory Safety Pattern (CRITICAL)
Tests that manipulate directories MUST use defensive programming to prevent cascade failures:

```python
# SAFE setUp - Handles invalid cwd
def setUp(self):
    self.test_dir = Path(tempfile.mkdtemp())
    try:
        self.original_cwd = Path.cwd()
    except (FileNotFoundError, OSError):
        # Previous test left us in deleted directory
        import os
        os.chdir("/tmp")
        self.original_cwd = Path.cwd()

# SAFE tearDown - Handles errors gracefully
def tearDown(self):
    import os
    try:
        os.chdir(self.original_cwd)
    except (FileNotFoundError, OSError):
        os.chdir("/tmp")  # Fallback to safe location
    if self.test_dir.exists():
        shutil.rmtree(self.test_dir)
```

### Testing Guidelines
1. **Always wrap `Path.cwd()` in try/except** when tests change directories
2. **Prefer pytest fixtures** over manual setUp/tearDown when possible
3. **Use absolute paths** for file checks instead of relative paths
4. **Ensure tearDown handles partial failures** gracefully
5. **Never assume filesystem state** is stable between tests

### Release Validation
When user says "release check":
1. Run all tests: `python3 -m pytest tests/ -v`
2. Check coverage meets targets
3. Validate all templates work
4. Test on Mac and Linux
5. Verify backward compatibility
6. Check CHANGELOG.md is updated
7. Confirm version numbers consistent

### Pattern Validation
When user says "validate patterns":
1. Run: `python3 scripts/validate_patterns.py`
2. Ensure all patterns have apply_pattern() function
3. Check all patterns have tests
4. Verify pattern registry is complete

## Development Standards

### Planning & Workflow (v2.8.0)
**Planning Framework**: See `.aget/docs/PLANNING_GUIDE_v1.0.md` for comprehensive planning guidance
- **Decision tree**: Choose right approach (Enhancement/Gate/Project/Checkpoint/Critique)
- **OKR patterns**: L274 (Project Initiation) and L275 (Multi-Gate Execution)
- **Templates**: Use `.aget/templates/` for structured planning (5 templates available)

**Naming Conventions** (v2.8.0):
- **Framework work**: Use V{X}.{Y} format (e.g., `V2.8_PROJECT_PLAN.md`)
- **Domain work**: Use DATE format (e.g., `2025-11-08_analysis.md`, `SESSION_2025-11-08_notes.md`)
- **Guide**: See `.aget/docs/WORK_TYPE_NAMING_CONVENTION.md`

### Code Quality Requirements
- **Test Coverage**: Minimum 80% overall, 85% for critical patterns
- **Performance**: All commands must complete in <2 seconds
- **Compatibility**: Must work on Python 3.8+
- **Dependencies**: Zero external dependencies (Python stdlib only)

### Dogfooding Requirements
1. **AGET uses its own patterns** - We eat our own dogfood
2. **Test on AGET first** - All changes tested here before release
3. **Evolution tracking** - Major decisions recorded in .aget/evolution/
4. **Include architecture** - This repo should use --separate mode

### Pattern Standards
Every pattern must:
1. Have an `apply_pattern()` function
2. Return a dictionary with status
3. Handle errors gracefully (no crashes)
4. Have >80% test coverage
5. Complete in <2 seconds

### Template Standards
Every template must:
1. Create valid AGENTS.md
2. Support --separate mode (v2.0+)
3. Create appropriate directories
4. Include README.md files
5. Work with --with-patterns flag

## Testing Workflows

### Before Committing (CI Check)
When user says "ci check", run these quick checks:
1. Check Python 3.8 compatibility: `python3 scripts/check_compatibility.py`
2. Run critical tests: `python3 -m pytest tests/test_critical_patterns.py -x -q`
3. Validate patterns: `python3 scripts/validate_patterns.py`

### Full Test Suite
1. Run: `python3 -m pytest tests/`
2. Check coverage: `python3 -m pytest --cov=. --cov-report=term-missing`
3. Test a fresh install: `python3 -m aget init /tmp/test-project --separate`

### Integration Testing
```bash
# Test all template types
for template in minimal standard agent tool hybrid; do
    python3 -m aget init /tmp/test-$template --template $template --separate
    python3 -m aget apply session/wake
done
```

## Release Process

### Version Bump
1. Update version in `aget/__init__.py`
2. Update version in templates/AGENTS_AGET.md
3. Update CHANGELOG.md with changes
4. Create evolution entry for release

### Pre-Release Checklist
- [ ] All tests passing
- [ ] Coverage >80%
- [ ] Templates tested with --separate
- [ ] Backward compatibility verified
- [ ] Documentation updated
- [ ] CHANGELOG.md current
- [ ] Evolution tracking complete

### Release Commands
```bash
# Tag release
git tag -a v2.0.0 -m "Release v2.0.0: Include Architecture"

# Push with tags
git push origin main --tags

# Create GitHub release
gh release create v2.0.0 --title "v2.0.0: Include Architecture" --notes-file CHANGELOG.md
```

## Important Files

### Core Framework
- `aget/` - Main AGET implementation
- `patterns/` - Reusable workflow patterns
- `templates/` - Agent configuration templates

### Critical Patterns
- `patterns/session/wake.py` - Session initialization (86% coverage target)
- `patterns/session/wind_down.py` - Work preservation (86% coverage target)
- `patterns/session/sign_off.py` - Quick save (80% coverage target)

### Templates
- `templates/AGENTS_AGET.md` - Master framework protocols
- `templates/AGENTS_v2.md` - Include architecture template

### Documentation
- `ROADMAP_v2.md` - Current development plan
- `docs/adr/` - Architecture decision records
- `.aget/evolution/` - Decision and discovery tracking

## Evolution Tracking

Record significant decisions and discoveries:
```bash
# Record a decision
python3 -m aget evolution --type decision "Implemented include architecture"

# Record a discovery
python3 -m aget evolution --type discovery "Procedural instructions work universally"

# View history
python3 -m aget evolution --list
```

## Troubleshooting AGET Development

### Pattern Not Loading
1. Check pattern has `apply_pattern()` function
2. Verify pattern is in correct directory structure
3. Check pattern registry includes it

### Template Issues
1. Verify template file exists in templates/
2. Check placeholder replacement logic
3. Test with --force flag

### Test Failures
1. Run specific test: `python3 -m pytest tests/test_name.py::test_function -v`
2. Check coverage gaps: `python3 -m pytest --cov=module --cov-report=html`
3. Review recent changes in git

---

## ✅ VERIFICATION CHECKLIST

Before any session, confirm you have:
- [ ] Read AGENTS_AGET.md for standard protocols
- [ ] Understood AGET-specific development requirements
- [ ] Checked current test coverage status
- [ ] Reviewed recent evolution entries
- [ ] Noted any failing tests or issues

**Remember**: You are maintaining the framework that makes all other projects agent-ready!

---

## Specification Creation (v2.2.0)

### When to Create Specs
User says: "create spec", "formal specification", "EARS spec", or "document capabilities formally"

### Specification Workflow

**Step 1: Read Format Documentation**
- File: `.aget/docs/SPEC_FORMAT_v1.1.md`
- Contains: EARS patterns, YAML structure, maturity levels, examples

**Step 2: Create Spec File**
- Location: `.aget/specs/{DOMAIN}_SPEC_v{VERSION}.yaml`
- Format: YAML with EARS temporal patterns
- Maturity levels:
  - **bootstrapping**: Simple capability list (no EARS)
  - **minimal**: EARS patterns with basic structure
  - **standard**: Full validation, test references
  - **exemplary**: Constitutional governance, comprehensive

**Step 3: Use Intelligence Tools**
- Run ambiguity detector on each capability
- During creation: Use detector logic to flag potential ambiguities
- Present flags to user for decision
- Add clarifications based on suggestions

### Intelligence Integration

**Ambiguity Detection (Automatic):**
- Proactively identify ambiguities during spec creation
- Use patterns from `.aget/intelligence/ambiguity_corpus.yaml`
- Present ambiguity flags with confidence scores
- User decides: accept flag, clarify, or reject
- Add clarifications to capability with `ambiguity_check` metadata

### EARS Pattern Quick Reference

1. **Ubiquitous**: The system shall [response]
2. **State-driven**: While [condition], the system shall [response]
3. **Event-driven**: When [trigger], the system shall [response]
4. **Optional**: Where [feature], the system shall [response]
5. **Unwanted**: If [condition], then the system shall [response]

---
*AGET v2.2.0 - Making CLI coding agents better collaborators*
*Intelligence-enabled specification creation with EARS patterns*
## Principal Voice

Every AGET fleet has a principal, and every principal has a **voice** — a stable linguistic identity, distinct from variable per-channel *tone*. This agent SHOULD represent and apply the principal's voice when composing output, so the principal mostly makes minor edits rather than rewrites.

- **Where it lives**: store the principal-voice characterization, exemplars, and calibration notes under `knowledge/voice/`.
- **Target model**: voice matures in 5 layers — Specification → Evidence Bank → Enforcement → Calibration Memory → Ontology. Begin with a characterization; add layers as the relationship deepens.
- **Principle**: *"Rules catch violations; samples produce the right texture."* Prefer positive exemplars over rules alone.

> Scaffold only (INIT-VOICE-FRAMEWORK Stream 2). The full voice pattern, composition mechanism, and validation gate arrive in later framework streams.


## Transactional Execution (Default) — propagated from framework seat (L467 Channel 1; gh#1774, v3.27)

A command/topic invocation is a **transaction**, not a chat opener: execute the requested work, deliver the artifact/answer, stop. The deliverable is the value — not running commentary.

**Prohibited**: preambles ("Let me…", "You're right—"); narrating intended tool calls; option-menus ("Want me to (a) or (b)?" — do the obvious in-scope next action; if a genuine decision blocks, ask ONE crisp question); multi-section essays where the content doesn't need structure; recap scaffolding.

**Required**: results-first, compact, minimal prose around tool calls. Batches run end-to-end without per-step confirmation. Genuine gates (GO authorization, destructive acts, blank required-input) still stop — one line, no ceremony.

**Workspace convention** (gh#1819; corrected 2026-07-25): `workspace/` is the **exploration and scratch** area by convention — but it is **NOT gitignored, and its contents ARE committed**. Treat it as tracked space: do not place anything there you would not commit. (Verify at your own seat with `git check-ignore -v workspace/` — the rule varies by repo, and at most seats there is none.) Study docs, desk references, and handoffs you intend to commit belong in `docs/` (or `sessions/` for session records); `workspace/` is for material whose *durability* you have not decided yet, not for material whose *privacy* you require.
