# Parallelization Analysis: Auto-Claude Multi-Agent Architecture

This document provides a comprehensive analysis of how parallelization is implemented in Auto-Claude, covering parallel agent execution, synchronization, worktree management, task assignment, merging, and cleanup.

---

## Table of Contents

1. [Overview](#overview)
2. [Parallel Execution of Coding Agents](#parallel-execution-of-coding-agents)
3. [Synchronized Data Locking](#synchronized-data-locking)
4. [Communication Between Parallel Agents](#communication-between-parallel-agents)
5. [Agent Spawning and Cleanup](#agent-spawning-and-cleanup)
6. [Git Worktree Management](#git-worktree-management)
7. [Task Assignment and Locking](#task-assignment-and-locking)
8. [Pushing, Pulling, and Conflict Resolution](#pushing-pulling-and-conflict-resolution)
9. [Merge Orchestration](#merge-orchestration)
10. [Cleanup Mechanisms](#cleanup-mechanisms)
11. [State Management](#state-management)
12. [Key Files Reference](#key-files-reference)

---

## Overview

Auto-Claude implements a multi-layered parallelization architecture:

1. **SDK-Level Parallelism**: The Claude Agent SDK handles parallel execution of subagents automatically when the orchestrator invokes multiple Task tools
2. **Worktree-Based Isolation**: Each spec gets its own git worktree (`auto-claude/{spec-name}`) for isolated development
3. **File-Based Locking**: Cross-process synchronization using platform-specific file locks
4. **Semantic Merge System**: Deterministic auto-merging with AI fallback for complex conflicts

---

## Parallel Execution of Coding Agents

### SDK Subagent Architecture

**Primary File**: `apps/backend/runners/github/services/parallel_orchestrator_reviewer.py`

The Claude Agent SDK provides native support for parallel agent execution through `AgentDefinition`:

```python
from claude_agent_sdk import AgentDefinition

# Define specialist agents (lines 193-249)
{
    "security-reviewer": AgentDefinition(
        description="Security specialist...",
        prompt=security_prompt,
        tools=["Read", "Grep", "Glob"],
        model="inherit",  # Use same model as orchestrator
    ),
    "quality-reviewer": AgentDefinition(...),
    "logic-reviewer": AgentDefinition(...),
    "codebase-fit-reviewer": AgentDefinition(...),
    "ai-triage-reviewer": AgentDefinition(...),
}
```

**Execution Flow**:
1. Orchestrator analyzes the PR/task
2. Orchestrator invokes multiple specialist agents via Task tool
3. SDK automatically handles parallel execution
4. Results are synthesized into final output

### Coder Agent Loop

**Primary File**: `apps/backend/agents/coder.py`

The main coder agent (`run_autonomous_agent()`) operates sequentially through subtasks but can spawn subagents for parallel work:

```python
# Line 286-292: Create client with agent type
client = create_client(
    project_dir,
    spec_dir,
    phase_model,
    agent_type="planner" if first_run else "coder",
    max_thinking_tokens=phase_thinking_budget,
)
```

The agent decides when to spawn subagents based on task complexity. This is AI-driven, not programmatic.

---

## Synchronized Data Locking

### Cross-Platform File Locking

**Primary File**: `apps/backend/runners/github/file_lock.py`

Auto-Claude implements thread-safe and process-safe file locking:

```python
# Platform detection (line 34)
_IS_WINDOWS = os.name == "nt"

def _try_lock(fd: int, exclusive: bool) -> None:
    if _IS_WINDOWS:
        # Windows: msvcrt.locking() (line 58)
        msvcrt.locking(fd, msvcrt.LK_NBLCK, _WINDOWS_LOCK_SIZE)
    else:
        # Unix: fcntl.flock() (lines 66-67)
        lock_mode = fcntl.LOCK_EX if exclusive else fcntl.LOCK_SH
        fcntl.flock(fd, lock_mode | fcntl.LOCK_NB)
```

**Lock Types**:
- `FileLock`: Basic file locking with timeout support
- `locked_write()`: Atomic write with locking (lines 255-318)
- `locked_read()`: Shared lock for concurrent reading (lines 320-355)
- `locked_json_update()`: Atomic read-modify-write for JSON (lines 403-481)

### Merge Lock

**Primary File**: `apps/backend/core/workspace/models.py`

```python
class MergeLock:
    """Prevents concurrent merges using file-based locking."""

    def __init__(self, project_dir: Path, spec_name: str):
        self.lock_file = self.lock_dir / f"merge-{spec_name}.lock"

    def __enter__(self):
        # Try to create lock file exclusively (lines 87-92)
        fd = os.open(str(self.lock_file), os.O_CREAT | os.O_EXCL | os.O_WRONLY, 0o644)
        # Write PID to lock file for stale detection (line 96)
        self.lock_file.write_text(str(os.getpid()))
```

**Features**:
- 30-second timeout for lock acquisition
- Stale lock detection via PID checking
- Automatic cleanup on context exit

### Spec Number Lock

**Primary File**: `apps/backend/core/workspace/models.py` (lines 146-276)

Prevents race conditions when creating specs across main project and worktrees:

```python
class SpecNumberLock:
    """Atomic spec directory creation with global numbering."""

    def get_next_spec_number(self) -> int:
        # 1. Scan main project specs
        main_specs_dir = self.project_dir / ".auto-claude" / "specs"
        max_number = self._scan_specs_dir(main_specs_dir)

        # 2. Scan all worktree specs
        for worktree in worktrees_dir.iterdir():
            worktree_specs = worktree / ".auto-claude" / "specs"
            max_number = max(max_number, self._scan_specs_dir(worktree_specs))

        return max_number + 1
```

### Async Merge Lock

**Primary File**: `apps/backend/core/worktree.py` (line 185)

```python
class WorktreeManager:
    def __init__(self, project_dir: Path, base_branch: str | None = None):
        self._merge_lock = asyncio.Lock()  # Prevents concurrent merges
```

---

## Communication Between Parallel Agents

### Memory System (Graphiti)

**Primary Files**:
- `apps/backend/integrations/graphiti/queries_pkg/graphiti.py`
- `apps/backend/agents/memory_manager.py`

Parallel agents communicate through a shared knowledge graph:

```python
from integrations.graphiti.memory import get_graphiti_memory

# Agents retrieve cross-session context
memory = get_graphiti_memory(spec_dir, project_dir)
context = memory.get_context_for_session("Implementing feature X")

# Agents store insights for other agents
memory.add_session_insight("Pattern: use React hooks for state")
```

### Implementation Plan State

**Primary Files**:
- `apps/backend/implementation_plan/plan.py`
- `apps/backend/implementation_plan/subtask.py`

The `implementation_plan.json` serves as a shared state store:

```python
# Atomic async save (lines 122-155)
async def async_save(self, path: Path) -> None:
    """
    Async version with rollback on failure.
    Runs file I/O in thread pool to avoid blocking event loop.
    """
    old_state = self.to_dict()  # Capture for rollback

    self._update_timestamps_and_status()
    data = self.to_dict()

    loop = asyncio.get_running_loop()
    try:
        await loop.run_in_executor(None, partial_write)
    except Exception:
        # Restore state on failure
        restored = self.from_dict(old_state)
        for field in fields(self):
            setattr(self, field.name, getattr(restored, field.name))
        raise
```

### Subtask Status Tool

**Primary File**: `apps/backend/agents/tools_pkg/tools/subtask.py`

Agents update shared state via the `update_subtask_status` tool:

```python
@tool("update_subtask_status", ...)
async def update_subtask_status(args: dict[str, Any]) -> dict[str, Any]:
    subtask_id = args["subtask_id"]
    status = args["status"]  # pending, in_progress, completed, failed

    # Atomic write to prevent corruption (line 132)
    write_json_atomic(plan_file, plan, indent=2)
```

---

## Agent Spawning and Cleanup

### Specialist Agent Spawning

**Primary File**: `apps/backend/runners/github/services/parallel_orchestrator_reviewer.py`

Specialist agents are defined declaratively and spawned by the SDK:

```python
def _define_specialist_agents(self) -> dict[str, AgentDefinition]:
    return {
        "security-reviewer": AgentDefinition(
            description="...",
            prompt=self._load_prompt("pr_security_agent.md"),
            tools=["Read", "Grep", "Glob"],
            model="inherit",
        ),
        # ... other agents
    }

# Client creation with agents (lines 341-365)
client = create_client(
    project_dir=project_root,
    agents=self._define_specialist_agents(),  # SDK manages lifecycle
    output_format={"type": "json_schema", ...},
)
```

### PR Worktree Cleanup

**Primary File**: `apps/backend/runners/github/services/parallel_orchestrator_reviewer.py`

```python
async def review(self, context: PRContext) -> PRReviewResult:
    worktree_path: Path | None = None
    try:
        # Create temporary worktree
        worktree_path = self._create_pr_worktree(head_sha, context.pr_number)
        # ... review logic ...
    finally:
        # Always cleanup, even on error (lines 768-771)
        if worktree_path:
            self._cleanup_pr_worktree(worktree_path)
```

Stale worktree cleanup on startup:

```python
def _cleanup_stale_pr_worktrees(self) -> None:
    """Clean up orphaned, expired, and excess PR review worktrees."""
    stats = self.worktree_manager.cleanup_worktrees()
    # Removes orphaned (no git ref), expired (too old), excess (over limit)
```

---

## Git Worktree Management

### Architecture

**Primary File**: `apps/backend/core/worktree.py`

```
main (user's branch)
└── auto-claude/{spec-name}  ← spec branch (isolated worktree)
```

Each spec gets:
- **Worktree path**: `.auto-claude/worktrees/tasks/{spec-name}/`
- **Branch name**: `auto-claude/{spec-name}`

### Worktree Creation

```python
def create_worktree(self, spec_name: str) -> WorktreeInfo:
    worktree_path = self.get_worktree_path(spec_name)
    branch_name = self.get_branch_name(spec_name)  # "auto-claude/{spec_name}"

    # Check for branch namespace conflicts (lines 484-495)
    conflicting_branch = self._check_branch_namespace_conflict()
    if conflicting_branch:
        raise WorktreeError(f"Branch '{conflicting_branch}' blocks creating '{branch_name}'")

    # Fetch latest from remote (lines 506-511)
    fetch_result = self._run_git(["fetch", "origin", self.base_branch])

    # Prefer remote ref as source of truth (lines 515-526)
    start_point = f"origin/{self.base_branch}" if remote_exists else self.base_branch

    # Create worktree with new branch (lines 529-536)
    result = self._run_git([
        "worktree", "add", "-b", branch_name, str(worktree_path), start_point
    ])
```

### Worktree Lifecycle

```python
# Get or create (line 548-563)
def get_or_create_worktree(self, spec_name: str) -> WorktreeInfo

# Remove with optional branch deletion (lines 565-590)
def remove_worktree(self, spec_name: str, delete_branch: bool = False)

# Merge back to base (lines 592-692)
def merge_worktree(self, spec_name: str, delete_after: bool = False, no_commit: bool = False)

# List all worktrees (lines 713-736)
def list_all_worktrees(self) -> list[WorktreeInfo]
```

---

## Task Assignment and Locking

### Subtask Status Tracking

**Primary File**: `apps/backend/implementation_plan/subtask.py`

```python
class SubtaskStatus(Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"

@dataclass
class Subtask:
    id: str
    status: SubtaskStatus = SubtaskStatus.PENDING
    session_id: int | None = None  # Which session is working on this

    def start(self, session_id: int):
        self.status = SubtaskStatus.IN_PROGRESS
        self.started_at = datetime.now().isoformat()
        self.session_id = session_id
```

### Task Assignment Flow

**Primary File**: `apps/backend/agents/coder.py`

```python
# Get next available subtask (line 246-248)
next_subtask = get_next_subtask(spec_dir)
subtask_id = next_subtask.get("id") if next_subtask else None
phase_name = next_subtask.get("phase_name") if next_subtask else None

# Track recovery attempts (lines 374-379)
attempt_count = recovery_manager.get_attempt_count(subtask_id)
recovery_hints = recovery_manager.get_recovery_hints(subtask_id) if attempt_count > 0 else None
```

### Phase Dependencies

**Primary File**: `apps/backend/implementation_plan/plan.py`

```python
def get_available_phases(self) -> list[Phase]:
    """Get phases whose dependencies are satisfied."""
    completed_phases = {p.phase for p in self.phases if p.is_complete()}
    available = []

    for phase in self.phases:
        if phase.is_complete():
            continue
        # Check if all dependencies are completed
        deps_met = all(d in completed_phases for d in phase.depends_on)
        if deps_met:
            available.append(phase)

    return available

def get_next_subtask(self) -> tuple[Phase, Subtask] | None:
    """Get the next subtask to work on, respecting dependencies."""
    for phase in self.get_available_phases():
        pending = phase.get_pending_subtasks()
        if pending:
            return phase, pending[0]
    return None
```

### Parallel Task Limits

**Primary File**: `apps/backend/core/workspace/git_utils.py`

```python
# Constants for merge limits (lines 52-54)
MAX_FILE_LINES_FOR_AI = 5000  # Skip AI for files larger than this
MAX_PARALLEL_AI_MERGES = 5    # Limit concurrent AI merge operations
```

---

## Pushing, Pulling, and Conflict Resolution

### Push with Retry

**Primary File**: `apps/backend/core/worktree.py`

```python
def push_branch(self, spec_name: str, force: bool = False) -> PushBranchResult:
    # Retry logic with exponential backoff (lines 904-926)
    max_retries = 3
    result, last_error = _with_retry(
        operation=do_push,
        max_retries=max_retries,
        is_retryable=_is_retryable_network_error,  # Connection, timeout, etc.
    )

def _with_retry(operation, max_retries=3, is_retryable=None, on_retry=None):
    for attempt in range(1, max_retries + 1):
        success, result, error = operation()
        if success:
            return result, ""
        if is_retryable and attempt < max_retries and is_retryable(error):
            backoff = 2 ** (attempt - 1)  # Exponential: 1s, 2s, 4s
            time.sleep(backoff)
            continue
        break
    return None, last_error
```

### PR Creation

```python
def create_pull_request(self, spec_name: str, ...) -> PullRequestResult:
    # Uses gh CLI with retry logic
    gh_args = ["gh", "pr", "create", "--base", target, "--head", info.branch, ...]

    def is_pr_retryable(stderr: str) -> bool:
        return _is_retryable_network_error(stderr) or _is_retryable_http_error(stderr)

    result, last_error = _with_retry(
        operation=do_create_pr,
        max_retries=max_retries,
        is_retryable=is_pr_retryable,
    )
```

### Conflict Detection with Git

**Primary File**: `apps/backend/core/workspace/git_utils.py`

```python
def create_conflict_file_with_git(
    main_content: str,
    worktree_content: str,
    base_content: str | None,
    project_dir: Path,
) -> tuple[str | None, bool]:
    """Use git merge-file to create a file with conflict markers."""

    # Three-way merge (lines 570-576)
    result = run_git(
        ["merge-file", "-p", main_path, base_path, wt_path],
        cwd=project_dir,
    )

    merged_content = result.stdout
    had_conflicts = result.returncode == 1  # 0=clean, 1=conflicts

    return merged_content, had_conflicts
```

---

## Merge Orchestration

### Multi-Task Merge Pipeline

**Primary File**: `apps/backend/merge/orchestrator.py`

```python
class MergeOrchestrator:
    def __init__(self, ...):
        # Initialize components
        self.analyzer = SemanticAnalyzer()
        self.conflict_detector = ConflictDetector()
        self.auto_merger = AutoMerger()
        self.evolution_tracker = FileEvolutionTracker(...)

    def merge_tasks(self, requests: list[TaskMergeRequest], target_branch: str = "main"):
        """Merge multiple tasks' changes."""

        # Sort by priority (higher first) - line 407
        requests = sorted(requests, key=lambda r: -r.priority)

        # Refresh evolution data for all tasks (lines 410-416)
        for request in requests:
            self.evolution_tracker.refresh_from_git(
                request.task_id, request.worktree_path, target_branch=target_branch
            )

        # Find all files modified by any task (lines 418-420)
        task_ids = [r.task_id for r in requests]
        file_tasks = self.evolution_tracker.get_files_modified_by_tasks(task_ids)

        # Process each file (lines 422-467)
        for file_path, modifying_tasks in file_tasks.items():
            result = self._merge_file(file_path, snapshots, target_branch)
```

### Merge Decision Types

```python
class MergeDecision(Enum):
    AUTO_MERGED = "auto_merged"       # Deterministic merge succeeded
    AI_MERGED = "ai_merged"           # AI resolved conflicts
    DIRECT_COPY = "direct_copy"       # Single source, copy directly
    NEEDS_HUMAN_REVIEW = "needs_human_review"
    FAILED = "failed"
```

### Auto-Merger Strategies

**Primary Directory**: `apps/backend/merge/auto_merger/`

```
auto_merger/
├── merger.py          # Main orchestrator
├── context.py         # Merge context management
├── helpers.py         # Utilities
└── strategies/
    ├── append.py      # Append-only changes (imports, exports)
    ├── import_merge.py # Import statement merging
    ├── hooks.py       # React hooks ordering
    ├── ordering.py    # Function ordering
    ├── props.py       # Props/interface merging
    └── base.py        # Base strategy class
```

### AI-Based Conflict Resolution

**Primary Directory**: `apps/backend/merge/ai_resolver/`

```python
# When auto-merger fails, fall back to AI (orchestrator.py lines 186-194)
@property
def conflict_resolver(self) -> ConflictResolver:
    if self._conflict_resolver is None:
        self._conflict_resolver = ConflictResolver(
            auto_merger=self.auto_merger,
            ai_resolver=self.ai_resolver if self.enable_ai else None,
            enable_ai=self.enable_ai,
        )
    return self._conflict_resolver
```

---

## Cleanup Mechanisms

### Worktree Cleanup

**Primary File**: `apps/backend/core/worktree.py`

```python
def cleanup_all(self) -> None:
    """Remove all worktrees and their branches."""
    for worktree in self.list_all_worktrees():
        self.remove_worktree(worktree.spec_name, delete_branch=True)

def cleanup_stale_worktrees(self) -> None:
    """Remove worktrees that aren't registered with git."""
    # Get list of registered worktrees
    result = self._run_git(["worktree", "list", "--porcelain"])
    registered_paths = {Path(line.split(" ", 1)[1]) for line in result.stdout.split("\n") if line.startswith("worktree ")}

    # Remove unregistered directories
    for item in self.worktrees_dir.iterdir():
        if item.is_dir() and item not in registered_paths:
            shutil.rmtree(item, ignore_errors=True)

    self._run_git(["worktree", "prune"])

def cleanup_old_worktrees(self, days_threshold: int = 30, dry_run: bool = False):
    """Remove worktrees older than threshold."""
    old_worktrees = self.get_old_worktrees(days_threshold=days_threshold, include_stats=True)
    # Groups by age: recent (<7d), week_old (7-30d), month_old (30-90d), very_old (>90d)
```

### Lock File Cleanup

**Primary File**: `apps/backend/runners/github/file_lock.py`

```python
def _release_lock(self) -> None:
    """Release the file lock."""
    if self._fd is not None:
        try:
            _unlock(self._fd)
            os.close(self._fd)
        except Exception:
            pass  # Best effort cleanup
        finally:
            self._fd = None

    # Clean up lock file (lines 185-190)
    if self._lock_file and self._lock_file.exists():
        try:
            self._lock_file.unlink()
        except Exception:
            pass  # Best effort cleanup
```

### Stale Lock Detection

**Primary File**: `apps/backend/core/workspace/models.py`

```python
# MergeLock and SpecNumberLock detect stale locks (lines 100-121)
try:
    pid = int(self.lock_file.read_text().strip())
    try:
        os.kill(pid, 0)  # Check if process exists
        is_running = True
    except (OSError, ProcessLookupError):
        is_running = False

    if not is_running:
        # Stale lock - remove it
        self.lock_file.unlink()
        continue
except (ValueError, ProcessLookupError):
    # Invalid PID - remove stale lock
    self.lock_file.unlink()
```

---

## State Management

### Per-Spec State (Isolated in Worktree)

Each spec maintains isolated state in its worktree:

| File | Purpose |
|------|---------|
| `spec.md` | Feature specification |
| `requirements.json` | Structured user requirements |
| `context.json` | Discovered codebase context |
| `implementation_plan.json` | Subtask-based plan with status |
| `qa_report.md` | QA validation results |
| `QA_FIX_REQUEST.md` | Issues to fix |
| `graphiti/` | Memory data for this spec |

### Per-Session State

**Primary File**: `apps/backend/agents/coder.py`

```python
# Session-level tracking
iteration = 0  # Session counter
current_log_phase = LogPhase.CODING
is_planning_phase = False
planning_retry_context: str | None = None

# Per-session context
commit_before = get_latest_commit(project_dir)
commit_count_before = get_commit_count(project_dir)
```

### Per-Subtask State

```python
@dataclass
class Subtask:
    id: str
    status: SubtaskStatus
    started_at: str | None = None
    completed_at: str | None = None
    session_id: int | None = None  # Which session completed this
    critique_result: dict | None = None
```

### Recovery State

**Primary File**: `apps/backend/recovery.py`

```python
class RecoveryManager:
    """Tracks recovery state across sessions."""

    def get_attempt_count(self, subtask_id: str) -> int
    def get_recovery_hints(self, subtask_id: str) -> str | None
    def mark_subtask_stuck(self, subtask_id: str, reason: str)
    def get_stuck_subtasks(self) -> list[dict]
```

### Orchestration-Level State

**Primary File**: `apps/backend/runners/github/rate_limiter.py`

```python
class RateLimiter:
    """Singleton managing GitHub and AI cost limits."""

    _instance: RateLimiter | None = None  # Singleton

    # Request statistics (lines 317-321)
    github_requests = 0
    github_rate_limited = 0
    github_errors = 0
    start_time = datetime.now()

    # Cost tracking
    cost_tracker = CostTracker(cost_limit=cost_limit)
```

### Status Manager (UI Integration)

```python
class StatusManager:
    """Tracks state for ccstatusline integration."""

    def set_active(self, spec_name: str, state: BuildState)
    def update_subtasks(self, completed: int, total: int, in_progress: int)
    def update_session(self, session_num: int)
    def update_phase(self, name: str, current: int, total: int)
```

---

## Key Files Reference

### Core Parallelization

| File | Description |
|------|-------------|
| `core/worktree.py` | Git worktree management (1405 lines) |
| `core/workspace/models.py` | MergeLock, SpecNumberLock, data classes |
| `core/workspace/git_utils.py` | Git utilities, merge constants |
| `runners/github/file_lock.py` | Cross-platform file locking |
| `runners/github/rate_limiter.py` | Rate limiting and cost tracking |

### Parallel Agents

| File | Description |
|------|-------------|
| `runners/github/services/parallel_orchestrator_reviewer.py` | SDK subagent PR reviewer |
| `runners/github/services/parallel_followup_reviewer.py` | Follow-up PR reviewer |
| `agents/coder.py` | Main autonomous agent loop |
| `agents/session.py` | Session management |

### Task Management

| File | Description |
|------|-------------|
| `implementation_plan/plan.py` | Implementation plan with async save |
| `implementation_plan/subtask.py` | Subtask model with status |
| `implementation_plan/phase.py` | Phase with dependencies |
| `agents/tools_pkg/tools/subtask.py` | Subtask status update tool |

### Merge System

| File | Description |
|------|-------------|
| `merge/orchestrator.py` | Main merge coordinator |
| `merge/conflict_detector.py` | Conflict detection |
| `merge/conflict_resolver.py` | Conflict resolution |
| `merge/auto_merger/` | Deterministic merge strategies |
| `merge/ai_resolver/` | AI-based conflict resolution |
| `merge/file_evolution/` | File change tracking |

### Memory & Recovery

| File | Description |
|------|-------------|
| `agents/memory_manager.py` | Session memory orchestration |
| `integrations/graphiti/` | Knowledge graph memory |
| `recovery.py` | Recovery state management |

---

## Summary

Auto-Claude's parallelization architecture is built on several key principles:

1. **Isolation**: Each spec gets its own worktree, preventing interference between parallel work
2. **Atomic Operations**: File locks and atomic writes prevent data corruption
3. **SDK-Driven Parallelism**: The Claude Agent SDK handles parallel subagent execution automatically
4. **Semantic Merging**: Deterministic strategies with AI fallback minimize manual conflict resolution
5. **Robust Recovery**: Stale lock detection, retry logic, and state rollback ensure reliability
6. **Cost Control**: Rate limiting protects against API overuse

The system prioritizes safety (isolation, locking) while maximizing efficiency (parallel execution, semantic analysis). State is carefully partitioned between spec-level (isolated), session-level (ephemeral), and orchestration-level (singleton) scopes.
