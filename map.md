# Orchestrator Workflow Maps

## Setup Flow (`setup-orchestrator.md`)

```
┌─────────────────────────────────────────────────────────────────┐
│                    SETUP-ORCHESTRATOR                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 1. CHECK PREREQUISITES                                          │
│    pwd → ls .claude/commands/ → ls CLAUDE.md                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. CREATE DIRECTORIES                                           │
│    mkdir -p .claude/commands && mkdir -p data                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. CHECK EXISTING FILES                                         │
│         ┌────────────────┬────────────────┐                     │
│         │ orchestrator.md│  continue.md   │                     │
│         └───────┬────────┴───────┬────────┘                     │
│                 │                │                              │
│            EXISTS?           EXISTS?                            │
│              │                  │                               │
│              ▼                  ▼                               │
│         ASK USER          ASK USER                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. WRITE COMMAND FILES                                          │
│    ┌──────────────────────┐  ┌──────────────────────┐           │
│    │ .claude/commands/    │  │ .claude/commands/    │           │
│    │ orchestrator.md      │  │ continue.md          │           │
│    │ (main protocol)      │  │ (resume handler)     │           │
│    └──────────────────────┘  └──────────────────────┘           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. UPDATE CLAUDE.md                                             │
│    ┌─────────────────┐                                          │
│    │ Exists w/rules? │──NO──► Create with Execution Mode Rules  │
│    └────────┬────────┘                                          │
│             │YES                                                │
│             ▼                                                   │
│        Skip/Append                                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 6. INIT PROGRESS TRACKING                                       │
│    echo "..." > data/claude-progress.txt                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                         [COMPLETE]
```

---

## Main Orchestrator Flow (`orchestrator.md`)

```
┌─────────────────────────────────────────────────────────────────┐
│                      /orchestrator <task>                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 1: INITIALIZE                                             │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ mkdir -p data                                               │ │
│ │ Write orchestrator_state.json (status: "initializing")      │ │
│ │ TodoWrite(high-level task)                                  │ │
│ │ Log to claude-progress.txt                                  │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 2: EXPLORE                                                │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │     ┌──────────┐  ┌──────────┐  ┌──────────┐               │ │
│ │     │ Explore  │  │ Explore  │  │ Explore  │  (parallel)   │ │
│ │     │ Agent 1  │  │ Agent 2  │  │ Agent 3  │               │ │
│ │     └────┬─────┘  └────┬─────┘  └────┬─────┘               │ │
│ │          │             │             │                      │ │
│ │          └─────────────┼─────────────┘                      │ │
│ │                        ▼                                    │ │
│ │              Aggregate findings                             │ │
│ │              Update state → phase: "plan"                   │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 3: PLAN                                                   │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │                    ┌────────────┐                           │ │
│ │  exploration ────► │ Plan Agent │ ────► steps[]             │ │
│ │  findings          └────────────┘       (JSON)              │ │
│ │                                                             │ │
│ │  Update state:                                              │ │
│ │    plan.steps = [...]                                       │ │
│ │    plan.total_steps = N                                     │ │
│ │    phase: "implement"                                       │ │
│ │                                                             │ │
│ │  TodoWrite(all steps)                                       │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 4: IMPLEMENT (loop)                                       │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │                                                             │ │
│ │  ┌──────────────────────────────────────────────────────┐   │ │
│ │  │ 4a. cat orchestrator_state.json (MANDATORY)          │   │ │
│ │  └──────────────────────┬───────────────────────────────┘   │ │
│ │                         ▼                                   │ │
│ │  ┌──────────────────────────────────────────────────────┐   │ │
│ │  │ 4b. Task(agent_type, step[i])                        │   │ │
│ │  │     - Read files                                     │   │ │
│ │  │     - Implement                                      │   │ │
│ │  │     - Test                                           │   │ │
│ │  │     - git commit                                     │   │ │
│ │  └──────────────────────┬───────────────────────────────┘   │ │
│ │                         ▼                                   │ │
│ │  ┌──────────────────────────────────────────────────────┐   │ │
│ │  │ 4c. UPDATE STATE (BLOCKING)                          │   │ │
│ │  │     current_step_index++                             │   │ │
│ │  │     completed_steps.push(result)                     │   │ │
│ │  │     execution_log.push(entry)                        │   │ │
│ │  └──────────────────────┬───────────────────────────────┘   │ │
│ │                         ▼                                   │ │
│ │  ┌──────────────────────────────────────────────────────┐   │ │
│ │  │ 4d. current_step_index < total_steps?                │   │ │
│ │  │         │                    │                       │   │ │
│ │  │        YES                   NO                      │   │ │
│ │  │         │                    │                       │   │ │
│ │  │         ▼                    ▼                       │   │ │
│ │  │     goto 4a            goto PHASE 5                  │   │ │
│ │  └──────────────────────────────────────────────────────┘   │ │
│ │                                                             │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 5: VERIFY                                                 │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │              ┌──────────────────┐                           │ │
│ │              │ code-reviewer    │                           │ │
│ │              │     Agent        │                           │ │
│ │              └────────┬─────────┘                           │ │
│ │                       ▼                                     │ │
│ │         ┌─────────────────────────────┐                     │ │
│ │         │ approved │ issues_found     │                     │ │
│ │         └────┬─────┴──────┬───────────┘                     │ │
│ │              │            │                                 │ │
│ │              ▼            ▼                                 │ │
│ │          PHASE 6    Create fix steps → PHASE 4              │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 6: COMPLETE                                               │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ status: "completed"                                         │ │
│ │ phase: "done"                                               │ │
│ │ summary: { task, steps_completed, commits, files }          │ │
│ │ Log to claude-progress.txt                                  │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## Followup Handling (`continue.md`)

```
┌─────────────────────────────────────────────────────────────────┐
│                      /continue <request>                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: LOAD STATE (MANDATORY)                                  │
│ cat data/orchestrator_state.json                                │
│                       │                                         │
│         ┌─────────────┴─────────────┐                           │
│         │                           │                           │
│    NO_STATE_FOUND              STATE_EXISTS                     │
│         │                           │                           │
│         ▼                           ▼                           │
│   "Use /orchestrator"         Continue to STEP 2                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: CLASSIFY FOLLOWUP TYPE                                  │
│                                                                 │
│  ┌────────┬────────┬────────┬────────┬────────┬────────┐        │
│  │ TYPE A │ TYPE B │ TYPE C │ TYPE D │ TYPE E │ TYPE F │        │
│  │continue│add task│ status │ pause  │ restart│related │        │
│  └───┬────┴───┬────┴───┬────┴───┬────┴───┬────┴───┬────┘        │
│      │        │        │        │        │        │             │
│      ▼        ▼        ▼        ▼        ▼        ▼             │
└─────────────────────────────────────────────────────────────────┘

TYPE A: "continue"/"keep going"
┌─────────────────────────────────┐
│ Resume from current_step_index  │
│ Continue PHASE 4 loop           │
└─────────────────────────────────┘

TYPE B: "also do X"/"add Y"
┌─────────────────────────────────┐
│ 1. Add to pending_followups     │
│ 2. Plan Agent → new_steps[]     │
│ 3. Append to plan.steps         │
│ 4. Continue PHASE 4             │
└─────────────────────────────────┘

TYPE C: "what's status?"
┌─────────────────────────────────┐
│ Report: phase, steps done,      │
│ current task, blockers          │
│ Ask: continue?                  │
└─────────────────────────────────┘

TYPE D: "stop"/"pause"
┌─────────────────────────────────┐
│ status: "paused"                │
│ Confirm to user                 │
│ DO NOT continue                 │
└─────────────────────────────────┘

TYPE E: "start over"
┌─────────────────────────────────┐
│ mv state → state_<timestamp>    │
│ Tell user: use /orchestrator    │
└─────────────────────────────────┘

TYPE F: new related task
┌─────────────────────────────────┐
│ Determine: TYPE B or new task   │
│ If new → archive + fresh start  │
│ If addable → treat as TYPE B    │
└─────────────────────────────────┘
```

---

## Role Detection Matrix

```
┌─────────────────────────────────────────────────────────────────┐
│                     HOW AM I INVOKED?                           │
│                                                                 │
│            ┌────────────────────────────────────┐               │
│            │ Via Task() subagent call?          │               │
│            └──────────┬─────────────────────────┘               │
│                       │                                         │
│           ┌───────────┴───────────┐                             │
│           │                       │                             │
│          YES                      NO                            │
│           │                       │                             │
│           ▼                       ▼                             │
│   ┌───────────────┐    ┌────────────────────────┐               │
│   │   SUBAGENT    │    │ orchestrator_state.json│               │
│   │               │    │ exists & not complete? │               │
│   │ • Write code  │    └──────────┬─────────────┘               │
│   │ • Edit files  │               │                             │
│   │ • Run tests   │    ┌──────────┴──────────┐                  │
│   │ • Commit      │    │                     │                  │
│   │ • NO spawn    │   YES                    NO                 │
│   │ • NO state    │    │                     │                  │
│   └───────────────┘    ▼                     ▼                  │
│                 ┌─────────────┐      ┌─────────────┐            │
│                 │ORCHESTRATOR │      │ NORMAL MODE │            │
│                 │             │      │             │            │
│                 │ • NO code   │      │ • Free work │            │
│                 │ • Spawn     │      │ • Optional  │            │
│                 │ • State mgmt│      │   agents    │            │
│                 │ • Delegate  │      │             │            │
│                 └─────────────┘      └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

---

## State Machine

```
                    ┌──────────────┐
                    │ not_started  │
                    └──────┬───────┘
                           │ /orchestrator
                           ▼
                    ┌──────────────┐
                    │ initializing │
                    └──────┬───────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   ┌─────────┐       ┌──────────┐       ┌──────────┐
   │ explore │ ────► │   plan   │ ────► │implement │◄──┐
   └─────────┘       └──────────┘       └────┬─────┘   │
                                             │         │
                                             ▼         │
                                       ┌──────────┐    │
                                       │  verify  │────┘
                                       └────┬─────┘ issues
                                            │ approved
                                            ▼
                                       ┌──────────┐
                    ┌─────────────────►│   done   │
                    │                  └──────────┘
                    │
             ┌──────┴──────┐
             │   paused    │ (via /continue TYPE D)
             └─────────────┘
```

---

## Critical Rules Summary

```
┌─────────────────────────────────────────────────────────────────┐
│ ORCHESTRATOR                                                    │
│ ═══════════                                                     │
│ ✗ Write code       ✗ Edit files       ✗ Run tests              │
│ ✗ Git commit       ✗ Direct work                                │
│                                                                 │
│ ✓ Read state       ✓ Spawn agents     ✓ Update state           │
│ ✓ Log progress     ✓ Synthesize       ✓ Delegate               │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ SUBAGENT                                                        │
│ ════════                                                        │
│ ✓ Write code       ✓ Edit files       ✓ Run tests              │
│ ✓ Git commit       ✓ Direct work                                │
│                                                                 │
│ ✗ Spawn agents     ✗ Update state     ✗ Ask user               │
│ ✗ Exceed scope                                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ EVERY TURN CHECKLIST                                            │
│ ════════════════════                                            │
│ [ ] Read orchestrator_state.json                                │
│ [ ] About to code? → STOP, delegate                             │
│ [ ] Agent done? → Update state IMMEDIATELY                      │
│ [ ] Agent done? → Update TodoWrite                              │
│ [ ] Agent done? → Log to claude-progress.txt                    │
│ [ ] Followup? → Read state first                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## Parallelization Rules by Phase

```
┌─────────────────────────────────────────────────────────────────┐
│ PHASE          │ PARALLEL? │ LIMIT  │ CONSTRAINT               │
├────────────────┼───────────┼────────┼──────────────────────────┤
│ 1. Initialize  │    NO     │   1    │ Sequential setup         │
│ 2. Explore     │   YES     │  2-4   │ Independent searches     │
│ 3. Plan        │    NO     │   1    │ Needs all explore data   │
│ 4. Implement   │   YES*    │   N    │ Governed by dependencies │
│ 5. Verify      │    NO     │   1    │ Needs all impl complete  │
│ 6. Complete    │    NO     │   1    │ Final state update       │
└─────────────────────────────────────────────────────────────────┘

* IMPLEMENT: Steps with deps=[] or satisfied deps run in parallel
  Protocol provides dependencies[] field for this purpose
```

### Explore Phase Parallelization

```
┌─────────────────────────────────────────────────────────────────┐
│                    EXPLORE (2-4 parallel)                       │
│                                                                 │
│  "Launch 2-4 in parallel if they're independent searches"       │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │ Agent 1  │  │ Agent 2  │  │ Agent 3  │  │ Agent 4  │         │
│  │ Find X   │  │ Find Y   │  │ Find Z   │  │ Find W   │         │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘         │
│       │             │             │             │               │
│       └─────────────┴──────┬──────┴─────────────┘               │
│                            ▼                                    │
│                    WAIT FOR ALL                                 │
│                    Aggregate → State Update                     │
└─────────────────────────────────────────────────────────────────┘
```

### Implement Phase: Parallelism via Dependencies

```
┌─────────────────────────────────────────────────────────────────┐
│            IMPLEMENT: DEPENDENCY-BASED PARALLELISM              │
│                                                                 │
│  Steps have dependency metadata:                                │
│                                                                 │
│  Step 1: { "id": 1, "dependencies": [] }                        │
│  Step 2: { "id": 2, "dependencies": [] }     ◄── INDEPENDENT    │
│  Step 3: { "id": 3, "dependencies": [1, 2] } ◄── DEPENDENT      │
│                                                                 │
│  EXPECTED EXECUTION:                                            │
│                                                                 │
│  ┌────────┐                                                     │
│  │ Step 1 │─────────┐                                           │
│  └────────┘         │  (run_in_background)                      │
│                     ├────► WAIT ALL ────► Step 3                │
│  ┌────────┐         │  (AgentOutputTool)                        │
│  │ Step 2 │─────────┘                                           │
│  └────────┘                                                     │
│   (parallel)                                                    │
│                                                                 │
│  Protocol provides:                                             │
│  • dependencies[] array in each step                            │
│  • run_in_background param for Task()                           │
│  • AgentOutputTool to collect results                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                 PROTOCOL LOOP (default pattern)                 │
│                                                                 │
│  The written loop is LINEAR but not MANDATORY linear:           │
│                                                                 │
│  4a. Read state                                                 │
│  4b. Launch agent                                               │
│  4c. Update state (BLOCKING = before next action)               │
│  4d. Loop if more steps                                         │
│                                                                 │
│  "BLOCKING" means: update state before proceeding               │
│  It does NOT mean: only one agent at a time                     │
│                                                                 │
│  Orchestrator CAN:                                              │
│  • Check dependencies[] to find parallelizable steps            │
│  • Launch multiple with run_in_background=true                  │
│  • Wait with AgentOutputTool(block=true)                        │
│  • Update state for all completed before next wave              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    PARALLELISM EXAMPLE                          │
│                                                                 │
│  Given steps:                                                   │
│  1: deps=[]    2: deps=[]    3: deps=[1]    4: deps=[1,2]       │
│                                                                 │
│  Wave 1:  ┌───┐  ┌───┐                                          │
│           │ 1 │  │ 2 │  (parallel, no deps)                     │
│           └─┬─┘  └─┬─┘                                          │
│             │      │                                            │
│  Wave 2:  ┌─▼─┐    │    (3 waits for 1 only)                    │
│           │ 3 │    │                                            │
│           └─┬─┘    │                                            │
│             │      │                                            │
│  Wave 3:  ┌─▼──────▼─┐  (4 waits for both 1 and 2)              │
│           │    4     │                                          │
│           └──────────┘                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tools & Capabilities by Role

```
┌─────────────────────────────────────────────────────────────────┐
│                      TOOL MATRIX                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  AGENT TYPE       │ TOOLS AVAILABLE                             │
│  ─────────────────┼───────────────────────────────────────────  │
│  Explore          │ Read, Grep, Glob, (Bash for analysis)       │
│  Plan             │ Read, Grep, Glob                            │
│  general-purpose  │ ALL (Read, Write, Edit, Bash, Git, etc.)    │
│  debugger         │ ALL                                         │
│  code-reviewer    │ Read, Grep, Glob, Bash                      │
│  test-writer      │ ALL                                         │
│  doc-writer       │ Read, Write                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   ORCHESTRATOR TOOLS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ALLOWED                      │ FORBIDDEN                       │
│  ────────────────────────────┼────────────────────────────────  │
│  Task()        (spawn agents) │ Edit        (modify files)      │
│  Bash          (cat, echo)    │ Write       (create files)      │
│  TodoWrite     (track tasks)  │ Git         (commits)           │
│  Read          (view state)   │ npm/build   (run tests)         │
│  AskUserQuestion (if blocked) │ Direct code implementation      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## External Tools & MCP Integration

```
┌─────────────────────────────────────────────────────────────────┐
│               MCP & EXTERNAL TOOL AVAILABILITY                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  The orchestrator protocol does NOT explicitly reference:       │
│                                                                 │
│  • WebSearch      - Not mentioned (subagents could use)         │
│  • WebFetch       - Not mentioned (subagents could use)         │
│  • Context7 MCP   - Not mentioned (subagents could use)         │
│  • Playwright MCP - Not mentioned (subagents could use)         │
│  • shadcn-ui MCP  - Not mentioned (subagents could use)         │
│                                                                 │
│  IMPLICIT RULE:                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Subagents with "ALL tools" can access MCP servers         │  │
│  │ Orchestrator only uses: Task, Bash(cat/echo), TodoWrite   │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  general-purpose agents → Access to WebSearch, WebFetch, MCP    │
│  Explore agents         → Primarily file search tools           │
│  Plan agents            → Read-only tools                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Token Limits by Agent

```
┌─────────────────────────────────────────────────────────────────┐
│                    TOKEN BUDGET LIMITS                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  AGENT TYPE       │ TOKEN LIMIT  │ PURPOSE                      │
│  ─────────────────┼──────────────┼────────────────────────────  │
│  Explore          │     800      │ Keep searches focused        │
│  Plan             │    1200      │ Detailed step breakdown      │
│  Implement        │    1500      │ Full implementation work     │
│  code-reviewer    │    1000      │ Review & test results        │
│  Plan (continue)  │    1000      │ Add steps to existing        │
│  Impl (continue)  │    1500      │ Same as regular impl         │
│                                                                 │
│  NOTE: These are OUTPUT limits specified in prompts,            │
│        not hard system limits                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Model Selection

```
┌─────────────────────────────────────────────────────────────────┐
│                     MODEL PREFERENCES                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  orchestrator.md uses: model="opus" for all agents              │
│  continue.md uses:     model="sonnet" for all agents            │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  ORCHESTRATOR.MD                                        │    │
│  │  Task(subagent_type="Explore", model="opus", ...)       │    │
│  │  Task(subagent_type="Plan", model="opus", ...)          │    │
│  │  Task(subagent_type="...", model="opus", ...)           │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  CONTINUE.MD                                            │    │
│  │  Task(subagent_type="Plan", model="sonnet", ...)        │    │
│  │  Task(subagent_type="...", model="sonnet", ...)         │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  RATIONALE: Initial run uses Opus (highest quality),            │
│             Continuations use Sonnet (faster, cheaper)          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Concurrency Constraints Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                  CONCURRENCY AT A GLANCE                        │
└─────────────────────────────────────────────────────────────────┘

     EXPLORE            PLAN             IMPLEMENT           VERIFY
    ┌───────┐         ┌───────┐         ┌───────┐         ┌───────┐
    │ ║ ║ ║ │   ───►  │   ║   │   ───►  │ ║ ║   │   ───►  │   ║   │
    │ ║ ║ ║ │         │   ║   │         │ ║ ║ ║ │         │   ║   │
    └───────┘         └───────┘         │ ║   ║ │         └───────┘
     2-4 ║             1 only           │ ║ ║ ║ │          1 only
     parallel                           └───────┘
                                         N parallel
                                         (by deps[])

  SYNC POINTS:

  ┌─────────────────────────────────────────────────────────────┐
  │  "State Updates Are BLOCKING"                               │
  │                                                             │
  │  Meaning: Update state BEFORE next action                   │
  │  NOT meaning: Only one agent at a time                      │
  │                                                             │
  │  Wave execution:                                            │
  │  1. Launch all steps with satisfied deps (parallel)         │
  │  2. Wait for wave completion (AgentOutputTool)              │
  │  3. Update state for all completed                          │
  │  4. Next wave                                               │
  └─────────────────────────────────────────────────────────────┘
```

---

## File Artifacts

```
data/
├── orchestrator_state.json      # Live state (JSON)
├── orchestrator_state_*.json    # Archived states
└── claude-progress.txt          # Human-readable log

.claude/commands/
├── orchestrator.md              # Main protocol
└── continue.md                  # Resume handler

CLAUDE.md                        # Execution Mode Rules section
```
