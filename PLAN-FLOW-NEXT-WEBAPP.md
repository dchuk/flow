# Flow-Next Web App: Implementation Plan

> A Next.js 16 web application providing a Kanban-based UI for AI-assisted project development using the flow-next plugin and Claude Agent SDK.

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Architecture Overview](#2-architecture-overview)
3. [Technology Stack](#3-technology-stack)
4. [Kanban Board Design](#4-kanban-board-design)
5. [Plugin Integration Strategy](#5-plugin-integration-strategy)
6. [Command Prompts System](#6-command-prompts-system)
7. [flowctl-ts: Optimized TypeScript Port](#7-flowctl-ts-optimized-typescript-port)
8. [Job Queue with Liteque](#8-job-queue-with-liteque)
9. [Agent Integration Layer](#9-agent-integration-layer)
10. [Real-Time Log Streaming](#10-real-time-log-streaming)
11. [Database Schema](#11-database-schema)
12. [Next.js 16 Application Structure](#12-nextjs-16-application-structure)
13. [Frontend Components](#13-frontend-components)
14. [Notification System](#14-notification-system)
15. [Automated Documentation](#15-automated-documentation)
16. [Deployment Architecture](#16-deployment-architecture)
17. [Development Phases](#17-development-phases)
18. [Risk Analysis](#18-risk-analysis)

---

## 1. Executive Summary

Build a TypeScript/Next.js 16 web application that provides a visual Kanban interface on top of the flow-next plugin, enabling users to manage AI-assisted project development from idea inception through autonomous implementation and review.

### Core Workflow

```
Ideas → Spec Interview → Spec Review → Ralph (Autonomous Work) → Implementation Review → Done
```

### Key Principles

1. **Plugin Integrity**: Skills and agents remain in the standard Claude Code plugin structure—invoked via Claude Agent SDK
2. **Editable Prompts**: Command prompts stored in SQLite with version history and a UI editor
3. **SQLite-Only**: No Redis—SQLite for all data storage and job queuing via Liteque
4. **File-Based Streaming**: Real-time log streaming via file watching with chokidar
5. **GUI-Optimized State**: JSON-based state files for structured parsing (optimized from original markdown-heavy approach)
6. **Self-Hostable**: Docker-based deployment for VPS or homelab

### What's New in This Port

The flowctl-ts implementation is **optimized for GUI interfaces**, not just CLI usage:

| Original (flowctl.py) | Optimized (flowctl-ts) |
|----------------------|------------------------|
| Markdown specs with freeform sections | JSON specs with structured fields + markdown content |
| Markdown task files | JSON task metadata + separate markdown description |
| Text-based logs | JSONL structured logs with typed entries |
| Print statements for output | Event emitters for real-time UI updates |
| CLI-focused error messages | Error objects with codes for UI handling |

---

## 2. Architecture Overview

### System Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       Next.js 16 App (App Router)                        │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                     Frontend (React 19.2)                          │  │
│  │  Kanban Board │ Interview Wizard │ Log Viewer │ Prompt Editor     │  │
│  │                    (View Transitions enabled)                      │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │         Server Actions + Route Handlers + Cache Components         │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌───────────────────────┐  │
│  │  Liteque Queue  │  │  Command        │  │  flowctl-ts           │  │
│  │  (SQLite-based) │  │  Prompts (DB)   │  │  (JSON state files)   │  │
│  └─────────────────┘  └─────────────────┘  └───────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
              │                    │                      │
              ▼                    ▼                      ▼
┌─────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│    SQLite DB    │    │  Claude Agent SDK   │    │  Target Repository  │
│  (better-sqlite3│    │                     │    │                     │
│   + Drizzle)    │    │  Invokes with:      │    │  .claude/plugins/   │
│                 │    │  --plugin-dir ──────┼───▶│    flow-next/       │
│  - projects     │    │                     │    │      skills/        │
│  - jobs (queue) │    │                     │    │      agents/        │
│  - prompts      │    │                     │    │                     │
│  - users        │    │                     │    │  .flow/             │
│  - notifications│    │                     │    │    state.json       │
└─────────────────┘    └─────────────────────┘    │    epics/           │
                                                  │    tasks/           │
                                                  │    logs/            │
                                                  └─────────────────────┘
```

### Data Flow

1. **User creates idea** → Stored in SQLite `projects` table
2. **User drags to "Ready for Spec"** → Liteque job queued
3. **Worker invokes Claude Agent SDK** → Plugin directory specified, skills discovered
4. **Interview questions generated** → Parsed from JSON response, stored in SQLite
5. **User answers questions** → Answers stored, spec generated as structured JSON
6. **Ralph autonomous loop** → Background job iterates until complete
7. **Logs streamed** → Written to JSONL files, watched via chokidar, streamed via SSE
8. **Artifacts generated** → Changelog, PR description created automatically

---

## 3. Technology Stack

| Layer | Technology | Version | Rationale |
|-------|------------|---------|-----------|
| **Framework** | Next.js | 16.x | Cache Components, Turbopack, proxy.ts, React 19.2 |
| **Runtime** | Node.js | ≥20.9.0 | Required by Next.js 16 |
| **Language** | TypeScript | 5.x | Strict mode, full type safety |
| **React** | React | 19.2 | View Transitions, useEffectEvent |
| **UI Framework** | Tailwind CSS | 4.x | Utility-first, responsive |
| **Components** | shadcn/ui | Latest | Accessible, customizable |
| **Drag-and-Drop** | @dnd-kit/core | 6.x | Modern, accessible, touch-friendly |
| **State** | Zustand + TanStack Query | 5.x | Client state + server sync |
| **Database** | SQLite | via better-sqlite3 | Zero-dependency, single file |
| **ORM** | Drizzle ORM | Latest | Type-safe, excellent SQLite support |
| **Job Queue** | Liteque | Latest | Simple, TypeScript-native, Zod validation |
| **Agent SDK** | @anthropic-ai/claude-agent-sdk | Latest | Official Claude Code integration |
| **File Watching** | chokidar | 4.x | Cross-platform, efficient |
| **Notifications** | Web Push + ntfy.sh | - | Browser + mobile native |

### Next.js 16 Features We'll Use

| Feature | Usage |
|---------|-------|
| **Cache Components** | `"use cache"` for expensive data fetches (project lists, specs) |
| **Turbopack** | Default bundler, faster dev/build |
| **proxy.ts** | Network boundary for API routes |
| **Async Params** | All route params awaited |
| **View Transitions** | Smooth Kanban card animations |
| **DevTools MCP** | AI-assisted debugging in development |

---

## 4. Kanban Board Design

### Column Definitions

| Column | Status Code | Description | Auto-Trigger |
|--------|-------------|-------------|--------------|
| **Ideas** | `idea` | Raw feature concepts | None |
| **Ready for Spec** | `spec_pending` | Queued for interview | Start interview job |
| **Answers Needed** | `spec_interview` | Questions ready | Show wizard |
| **Spec Review** | `spec_review` | Spec complete | Enable review |
| **Ready for Ralph** | `ralph_pending` | Approved spec | Enable start |
| **Ralph Working** | `ralph_active` | Autonomous loop | Show live logs |
| **Work Review** | `impl_review` | Implementation done | Enable merge |
| **Done** | `done` | Completed | Archive |

### Card Data Model

```typescript
// src/types/project.ts

export type CardStatus =
  | 'idea'
  | 'spec_pending'
  | 'spec_interview'
  | 'spec_review'
  | 'ralph_pending'
  | 'ralph_active'
  | 'impl_review'
  | 'done';

export type Priority = 'low' | 'medium' | 'high' | 'critical';

export interface Project {
  id: string;
  title: string;
  description: string;
  status: CardStatus;
  priority: Priority;
  position: number;

  // Repository
  repoId: string;

  // Flow-next state
  epicId: string | null;
  branch: string | null;

  // Session tracking
  interviewSessionId: string | null;
  ralphJobId: string | null;
  ralphIteration: number | null;
  ralphStatus: 'running' | 'paused' | 'blocked' | 'completed' | 'failed' | null;

  // Review verdicts
  specReviewVerdict: ReviewVerdict | null;
  implReviewVerdict: ReviewVerdict | null;

  // Artifacts
  pullRequestUrl: string | null;
  changelogEntry: string | null;

  // Timestamps
  createdAt: Date;
  updatedAt: Date;
}

export type ReviewVerdict = 'SHIP' | 'NEEDS_WORK' | 'MAJOR_RETHINK';
```

---

## 5. Plugin Integration Strategy

### Critical Principle

**Skills and agents MUST remain in the standard Claude Code plugin directory.** The web app does not embed or manage skill prompts—it only tells the Claude Agent SDK where to find them.

### Directory Structure (Unchanged)

```
# Plugin location (one of these)
~/.flow-app/plugins/flow-next/       # App-managed copy
~/.claude/plugins/flow-next/         # Global install
{repo}/.claude/plugins/flow-next/    # Per-repo symlink

# Plugin contents (managed by flow-next, not this app)
flow-next/
├── skills/
│   ├── flow-next-plan/
│   ├── flow-next-work/
│   ├── flow-next-interview/
│   └── ...
├── agents/
│   ├── repo-scout.md
│   ├── practice-scout.md
│   └── ...
└── commands/
    └── flow-next/
        └── ...
```

### SDK Invocation Pattern

```typescript
// src/lib/sdk/runner.ts
import { query } from '@anthropic-ai/claude-agent-sdk';

export interface AgentRunOptions {
  repoPath: string;
  prompt: string;
  onMessage?: (message: SDKMessage) => void;
  maxTurns?: number;
  permissionMode?: 'default' | 'acceptEdits' | 'bypassPermissions';
}

export async function runAgent(options: AgentRunOptions): Promise<AgentResult> {
  const {
    repoPath,
    prompt,
    onMessage,
    maxTurns = 100,
    permissionMode = 'acceptEdits',
  } = options;

  const pluginDir = getPluginDir(); // Resolved from env or default

  const result = query({
    prompt,
    options: {
      cwd: repoPath,
      pluginDir,
      allowedTools: [
        'Read', 'Write', 'Edit', 'Glob', 'Grep',
        'Bash', 'Task', 'Skill', 'WebSearch', 'WebFetch',
      ],
      maxTurns,
      permissionMode,
    },
  });

  let sessionId: string | undefined;
  let finalResult: string = '';

  for await (const message of result) {
    // Capture session ID for resumption
    if (message.type === 'system' && message.subtype === 'init') {
      sessionId = message.session_id;
    }

    // Callback for real-time updates
    onMessage?.(message);

    // Capture final output
    if (message.type === 'result') {
      finalResult = message.result;
    }
  }

  return { sessionId, result: finalResult };
}

function getPluginDir(): string {
  return process.env.FLOW_PLUGIN_DIR
    ?? path.join(os.homedir(), '.flow-app', 'plugins', 'flow-next');
}
```

---

## 6. Command Prompts System

### Design

Command prompts are the orchestration layer—they tell Claude what to do. These are stored in SQLite with:
- Version history for rollback
- Template variables for dynamic content
- UI editor for customization

### Database Tables

```typescript
// Part of src/lib/db/schema.ts

export const commandPrompts = sqliteTable('command_prompts', {
  id: text('id').primaryKey(),
  slug: text('slug').unique().notNull(),
  name: text('name').notNull(),
  description: text('description'),
  prompt: text('prompt').notNull(),
  variables: text('variables').default('[]'), // JSON array
  isSystem: integer('is_system', { mode: 'boolean' }).default(true),
  version: integer('version').default(1),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
  updatedAt: integer('updated_at', { mode: 'timestamp' }).notNull(),
});

export const promptHistory = sqliteTable('prompt_history', {
  id: text('id').primaryKey(),
  promptId: text('prompt_id').references(() => commandPrompts.id).notNull(),
  prompt: text('prompt').notNull(),
  version: integer('version').notNull(),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
});
```

### Default Prompts

```typescript
// src/lib/db/seeds/prompts.ts

export const DEFAULT_PROMPTS: PromptSeed[] = [
  {
    slug: 'interview',
    name: 'Specification Interview',
    description: 'Generate interview questions to refine a feature specification',
    variables: ['title', 'description', 'repoPath'],
    prompt: `You are an expert software architect conducting a specification interview.

## Project
Title: {{title}}
Description: {{description}}
Repository: {{repoPath}}

## Instructions
Use the Skill tool to invoke 'flow-next-interview'.

The skill will:
1. Explore the codebase to understand existing patterns
2. Generate targeted questions across categories (scope, architecture, edge cases, etc.)
3. Use structured output for each question

Output questions as a JSON array for the UI to render.`,
  },
  {
    slug: 'plan',
    name: 'Plan Generation',
    description: 'Create an epic with dependency-ordered tasks',
    variables: ['title', 'spec', 'repoPath', 'epicId'],
    prompt: `Create an implementation plan for this feature.

## Feature
Title: {{title}}
Epic ID: {{epicId}}

## Specification
{{spec}}

## Instructions
Use the Skill tool to invoke 'flow-next-plan'.

The skill runs parallel research agents and generates tasks in .flow/.
Output structured JSON for the epic and task metadata.`,
  },
  {
    slug: 'work',
    name: 'Task Implementation',
    description: 'Implement a specific task',
    variables: ['taskId', 'taskTitle', 'description', 'acceptance', 'repoPath'],
    prompt: `Implement this task.

## Task
ID: {{taskId}}
Title: {{taskTitle}}

## Description
{{description}}

## Acceptance Criteria
{{acceptance}}

## Instructions
Use the Skill tool to invoke 'flow-next-work' with task ID {{taskId}}.
Follow the skill's guidance to complete implementation.`,
  },
  {
    slug: 'plan-review',
    name: 'Plan Review',
    description: 'Carmack-level review of implementation plan',
    variables: ['epicId', 'spec', 'repoPath'],
    prompt: `Review this implementation plan (Carmack-level).

## Epic: {{epicId}}

## Specification
{{spec}}

## Instructions
Use the Skill tool to invoke 'flow-next-plan-review'.
Return verdict as JSON: { "verdict": "SHIP" | "NEEDS_WORK" | "MAJOR_RETHINK", "feedback": "..." }`,
  },
  {
    slug: 'impl-review',
    name: 'Implementation Review',
    description: 'Carmack-level review of completed implementation',
    variables: ['epicId', 'branch', 'repoPath'],
    prompt: `Review this implementation (Carmack-level).

## Epic: {{epicId}}
## Branch: {{branch}}

## Instructions
Use the Skill tool to invoke 'flow-next-impl-review'.
Return verdict as JSON: { "verdict": "SHIP" | "NEEDS_WORK" | "MAJOR_RETHINK", "feedback": "..." }`,
  },
];
```

### Prompt Renderer

```typescript
// src/lib/prompts/render.ts

export async function renderPrompt(
  slug: string,
  variables: Record<string, string>
): Promise<string> {
  const prompt = await db.query.commandPrompts.findFirst({
    where: eq(commandPrompts.slug, slug),
  });

  if (!prompt) throw new PromptNotFoundError(slug);

  return prompt.prompt.replace(
    /\{\{(\w+)\}\}/g,
    (_, key) => variables[key] ?? `{{${key}}}`
  );
}
```

---

## 7. flowctl-ts: Optimized TypeScript Port

### Design Philosophy

The original `flowctl.py` was designed for CLI usage with markdown files. This port is **optimized for GUI interfaces**:

| Aspect | Original | Optimized |
|--------|----------|-----------|
| **Epic metadata** | JSON file | JSON file (same) |
| **Spec content** | Markdown file | JSON with structured sections + markdown content |
| **Task metadata** | JSON file | JSON file (same) |
| **Task description** | Markdown file | JSON with structured fields |
| **Logs** | Print statements | JSONL files with typed entries |
| **Errors** | String messages | Error objects with codes |
| **Output** | Console text | Event emitters for UI |

### Directory Structure

```
src/lib/flowctl/
├── index.ts                 # Public API
├── types.ts                 # All TypeScript types
├── errors.ts                # Typed error classes
├── events.ts                # Event emitter for UI updates
│
├── state/
│   ├── init.ts              # Initialize .flow/
│   ├── config.ts            # .flow/state.json management
│   └── migrate.ts           # Schema migrations
│
├── epic/
│   ├── create.ts
│   ├── read.ts
│   ├── update.ts
│   ├── close.ts
│   └── list.ts
│
├── task/
│   ├── create.ts
│   ├── read.ts
│   ├── update.ts
│   ├── transition.ts
│   └── list.ts
│
├── spec/
│   ├── read.ts
│   ├── write.ts
│   └── schema.ts            # Spec JSON schema
│
├── workflow/
│   ├── next.ts              # Get next action
│   ├── ready.ts             # Check dependencies
│   └── graph.ts             # Dependency utilities
│
├── memory/
│   ├── init.ts
│   ├── add.ts
│   ├── search.ts
│   └── types.ts
│
├── log/
│   ├── writer.ts            # JSONL log writer
│   ├── reader.ts            # Log file reader
│   └── types.ts             # Log entry types
│
└── utils/
    ├── id.ts                # ID generation
    ├── git.ts               # Git operations
    └── fs.ts                # File helpers
```

### Core Types

```typescript
// src/lib/flowctl/types.ts

// ============================================================================
// State Management
// ============================================================================

export interface FlowState {
  schemaVersion: 3;
  initialized: Date;
  config: FlowConfig;
}

export interface FlowConfig {
  memory: { enabled: boolean };
  review: { backend: 'codex' | 'export' | 'none' };
  logging: { level: 'debug' | 'info' | 'warn' | 'error' };
}

// ============================================================================
// Epic (GUI-Optimized)
// ============================================================================

export interface Epic {
  id: string;                          // fn-N-xxx
  title: string;
  status: EpicStatus;
  createdAt: string;                   // ISO 8601
  updatedAt: string;
  assignee: string | null;

  // Review state
  planReview: ReviewState | null;

  // Git integration
  branch: string | null;

  // Relationships
  dependsOn: string[];                 // Other epic IDs

  // Computed (not stored, calculated on read)
  taskCount?: number;
  completedTaskCount?: number;
  progress?: number;                   // 0-100
}

export type EpicStatus = 'planning' | 'ready' | 'in_progress' | 'review' | 'done';

export interface ReviewState {
  verdict: ReviewVerdict;
  feedback: string;
  reviewedAt: string;
  reviewedBy: string | null;           // 'codex', 'user', etc.
}

export type ReviewVerdict = 'SHIP' | 'NEEDS_WORK' | 'MAJOR_RETHINK';

// ============================================================================
// Spec (GUI-Optimized: Structured JSON instead of freeform markdown)
// ============================================================================

export interface Spec {
  epicId: string;
  version: number;
  updatedAt: string;

  // Structured sections (parsed, not freeform)
  summary: string;
  goals: string[];
  nonGoals: string[];
  technicalApproach: string;           // Can contain markdown
  risks: Risk[];
  acceptanceCriteria: AcceptanceCriterion[];

  // Raw markdown for anything that doesn't fit above
  additionalNotes: string | null;
}

export interface Risk {
  id: string;
  description: string;
  severity: 'low' | 'medium' | 'high';
  mitigation: string;
}

export interface AcceptanceCriterion {
  id: string;
  description: string;
  testable: boolean;
}

// ============================================================================
// Task (GUI-Optimized)
// ============================================================================

export interface Task {
  id: string;                          // fn-N-xxx.M
  epicId: string;
  title: string;
  status: TaskStatus;
  priority: number;                    // Lower = higher priority

  // Timing
  createdAt: string;
  updatedAt: string;
  startedAt: string | null;
  completedAt: string | null;

  // Assignment
  assignee: string | null;

  // Dependencies
  dependsOn: string[];                 // Other task IDs

  // Content (structured, not markdown file)
  description: string;                 // Can contain markdown
  acceptance: string[];                // List of criteria
  implementation: TaskImplementation | null;
}

export type TaskStatus = 'todo' | 'in_progress' | 'blocked' | 'done';

export interface TaskImplementation {
  summary: string;
  evidence: Evidence[];
  completedAt: string;
}

export interface Evidence {
  type: 'commit' | 'test' | 'link' | 'note';
  value: string;
  description: string | null;
}

// ============================================================================
// Logging (JSONL format for streaming)
// ============================================================================

export interface LogEntry {
  timestamp: string;                   // ISO 8601
  level: 'debug' | 'info' | 'warn' | 'error';
  source: 'flowctl' | 'sdk' | 'ralph' | 'system';
  message: string;

  // Structured data (optional)
  data?: Record<string, unknown>;

  // Context
  epicId?: string;
  taskId?: string;
  jobId?: string;
}

// ============================================================================
// Memory System
// ============================================================================

export interface MemoryEntry {
  id: string;
  type: 'pitfall' | 'convention' | 'decision';
  content: string;
  source: string | null;               // Review ID, manual, etc.
  createdAt: string;
  tags: string[];
}

// ============================================================================
// Workflow
// ============================================================================

export interface NextAction {
  type: 'plan_review' | 'work' | 'impl_review' | 'none';
  epicId?: string;
  taskId?: string;
  reason: string;
}
```

### .flow/ Directory Structure (Optimized)

```
.flow/
├── state.json                    # Global state + config
├── epics/
│   ├── fn-1-abc.json            # Epic metadata
│   ├── fn-1-abc.spec.json       # Structured spec (NEW: was .md)
│   ├── fn-2-xyz.json
│   └── fn-2-xyz.spec.json
├── tasks/
│   ├── fn-1-abc.1.json          # Task with embedded description (NEW: no separate .md)
│   ├── fn-1-abc.2.json
│   └── ...
├── logs/
│   ├── fn-1-abc.jsonl           # JSONL logs per epic (NEW)
│   └── ...
└── memory/
    ├── index.json               # Memory entry index (NEW)
    ├── pitfalls.json            # Structured entries (was .md)
    ├── conventions.json
    └── decisions.json
```

### Public API

```typescript
// src/lib/flowctl/index.ts

import { EventEmitter } from 'events';

// Event emitter for UI updates
export const flowEvents = new EventEmitter();

// ============================================================================
// Initialization
// ============================================================================

export async function initFlow(repoPath: string): Promise<FlowState>;
export async function detectFlow(repoPath: string): Promise<boolean>;
export async function getState(repoPath: string): Promise<FlowState>;
export async function updateConfig(repoPath: string, updates: Partial<FlowConfig>): Promise<FlowState>;

// ============================================================================
// Epic Operations
// ============================================================================

export async function createEpic(repoPath: string, title: string): Promise<Epic>;
export async function getEpic(repoPath: string, epicId: string): Promise<Epic>;
export async function listEpics(repoPath: string, filter?: EpicFilter): Promise<Epic[]>;
export async function updateEpic(repoPath: string, epicId: string, updates: Partial<Epic>): Promise<Epic>;
export async function closeEpic(repoPath: string, epicId: string): Promise<Epic>;

export interface EpicFilter {
  status?: EpicStatus | EpicStatus[];
  assignee?: string;
}

// ============================================================================
// Spec Operations (Structured JSON)
// ============================================================================

export async function getSpec(repoPath: string, epicId: string): Promise<Spec>;
export async function setSpec(repoPath: string, epicId: string, spec: Omit<Spec, 'epicId' | 'version' | 'updatedAt'>): Promise<Spec>;
export async function updateSpec(repoPath: string, epicId: string, updates: Partial<Spec>): Promise<Spec>;

// ============================================================================
// Task Operations
// ============================================================================

export async function createTask(repoPath: string, epicId: string, task: CreateTaskInput): Promise<Task>;
export async function getTask(repoPath: string, taskId: string): Promise<Task>;
export async function listTasks(repoPath: string, epicId: string): Promise<Task[]>;
export async function updateTask(repoPath: string, taskId: string, updates: Partial<Task>): Promise<Task>;

// State transitions
export async function startTask(repoPath: string, taskId: string): Promise<Task>;
export async function blockTask(repoPath: string, taskId: string, reason: string): Promise<Task>;
export async function completeTask(repoPath: string, taskId: string, implementation: TaskImplementation): Promise<Task>;

export interface CreateTaskInput {
  title: string;
  description: string;
  acceptance: string[];
  priority?: number;
  dependsOn?: string[];
}

// ============================================================================
// Workflow
// ============================================================================

export async function getNextAction(repoPath: string, epicId?: string): Promise<NextAction>;
export async function isTaskReady(repoPath: string, taskId: string): Promise<boolean>;
export async function getTaskDependencyGraph(repoPath: string, epicId: string): Promise<Map<string, string[]>>;

// ============================================================================
// Logging (JSONL)
// ============================================================================

export async function appendLog(repoPath: string, epicId: string, entry: Omit<LogEntry, 'timestamp'>): Promise<void>;
export async function readLogs(repoPath: string, epicId: string, options?: LogReadOptions): Promise<LogEntry[]>;
export async function tailLogs(repoPath: string, epicId: string, callback: (entry: LogEntry) => void): Promise<() => void>;

export interface LogReadOptions {
  since?: Date;
  level?: LogEntry['level'];
  limit?: number;
}

// ============================================================================
// Memory
// ============================================================================

export async function initMemory(repoPath: string): Promise<void>;
export async function addMemory(repoPath: string, entry: Omit<MemoryEntry, 'id' | 'createdAt'>): Promise<MemoryEntry>;
export async function searchMemory(repoPath: string, query: string): Promise<MemoryEntry[]>;
export async function listMemory(repoPath: string, type?: MemoryEntry['type']): Promise<MemoryEntry[]>;

// ============================================================================
// Git Utilities
// ============================================================================

export async function createBranch(repoPath: string, name: string): Promise<void>;
export async function getCurrentBranch(repoPath: string): Promise<string>;
export async function getChangedFiles(repoPath: string, base?: string): Promise<string[]>;
export async function getRecentCommits(repoPath: string, count?: number): Promise<Commit[]>;

export interface Commit {
  hash: string;
  message: string;
  author: string;
  date: string;
}
```

### ID Generation

```typescript
// src/lib/flowctl/utils/id.ts

const SUFFIX_CHARS = 'abcdefghijklmnopqrstuvwxyz0123456789';

export function generateSuffix(length = 3): string {
  const array = new Uint8Array(length);
  crypto.getRandomValues(array);
  return Array.from(array, (b) => SUFFIX_CHARS[b % SUFFIX_CHARS.length]).join('');
}

export async function nextEpicId(repoPath: string): Promise<string> {
  const epics = await listEpicFiles(repoPath);
  const maxNum = epics.reduce((max, file) => {
    const match = file.match(/^fn-(\d+)-/);
    return match ? Math.max(max, parseInt(match[1], 10)) : max;
  }, 0);
  return `fn-${maxNum + 1}-${generateSuffix()}`;
}

export function nextTaskId(epicId: string, existingTasks: Task[]): string {
  const maxNum = existingTasks.reduce((max, task) => {
    const match = task.id.match(/\.(\d+)$/);
    return match ? Math.max(max, parseInt(match[1], 10)) : max;
  }, 0);
  return `${epicId}.${maxNum + 1}`;
}
```

### Event Emitter for UI Updates

```typescript
// src/lib/flowctl/events.ts

import { EventEmitter } from 'events';

export const flowEvents = new EventEmitter();

export type FlowEvent =
  | { type: 'epic:created'; epic: Epic }
  | { type: 'epic:updated'; epic: Epic }
  | { type: 'epic:closed'; epicId: string }
  | { type: 'task:created'; task: Task }
  | { type: 'task:started'; task: Task }
  | { type: 'task:completed'; task: Task }
  | { type: 'task:blocked'; task: Task; reason: string }
  | { type: 'spec:updated'; epicId: string; spec: Spec }
  | { type: 'log:appended'; epicId: string; entry: LogEntry };

export function emit(event: FlowEvent): void {
  flowEvents.emit(event.type, event);
  flowEvents.emit('*', event); // Wildcard listener
}

// Usage in UI
flowEvents.on('*', (event: FlowEvent) => {
  // Update UI state
});
```

---

## 8. Job Queue with Liteque

### Setup

```typescript
// src/lib/queue/setup.ts

import { buildDBClient, SqliteQueue, Runner } from 'liteque';
import { z } from 'zod';
import path from 'path';

const DATA_DIR = process.env.DATA_DIR ?? './data';
const db = buildDBClient({
  path: path.join(DATA_DIR, 'queue.db'),
  runMigrations: true,
});

// ============================================================================
// Job Schemas (Zod validation)
// ============================================================================

const InterviewJobSchema = z.object({
  projectId: z.string().uuid(),
  repoPath: z.string(),
  title: z.string(),
  description: z.string(),
});

const RalphJobSchema = z.object({
  projectId: z.string().uuid(),
  repoPath: z.string(),
  epicId: z.string(),
  config: z.object({
    maxIterations: z.number().default(25),
    branchMode: z.enum(['new', 'current']).default('new'),
  }),
});

const ReviewJobSchema = z.object({
  projectId: z.string().uuid(),
  repoPath: z.string(),
  epicId: z.string(),
  type: z.enum(['plan', 'impl']),
});

// ============================================================================
// Queues
// ============================================================================

export const interviewQueue = new SqliteQueue({
  db,
  name: 'interview',
  validator: InterviewJobSchema,
  defaultJobArgs: { numRetries: 2 },
});

export const ralphQueue = new SqliteQueue({
  db,
  name: 'ralph',
  validator: RalphJobSchema,
  defaultJobArgs: { numRetries: 1 },
  keepFailedJobs: true,
});

export const reviewQueue = new SqliteQueue({
  db,
  name: 'review',
  validator: ReviewJobSchema,
  defaultJobArgs: { numRetries: 2 },
});

export type InterviewJob = z.infer<typeof InterviewJobSchema>;
export type RalphJob = z.infer<typeof RalphJobSchema>;
export type ReviewJob = z.infer<typeof ReviewJobSchema>;
```

### Runners

```typescript
// src/lib/queue/runners.ts

import { Runner } from 'liteque';
import { interviewQueue, ralphQueue, reviewQueue } from './setup';
import { handleInterview } from './handlers/interview';
import { handleRalph } from './handlers/ralph';
import { handleReview } from './handlers/review';

export const interviewRunner = new Runner({
  queue: interviewQueue,
  concurrency: 2,
  pollIntervalMs: 1000,
  timeoutSecs: 600, // 10 minutes
  run: handleInterview,
  onComplete: async (job) => {
    console.log(`Interview completed: ${job.projectId}`);
  },
  onError: async (job, error) => {
    console.error(`Interview failed: ${job.projectId}`, error);
  },
});

export const ralphRunner = new Runner({
  queue: ralphQueue,
  concurrency: 1, // Only one Ralph at a time
  pollIntervalMs: 2000,
  timeoutSecs: 3600, // 1 hour
  run: handleRalph,
  onComplete: async (job) => {
    console.log(`Ralph completed: ${job.epicId}`);
  },
  onError: async (job, error) => {
    console.error(`Ralph failed: ${job.epicId}`, error);
  },
});

export const reviewRunner = new Runner({
  queue: reviewQueue,
  concurrency: 2,
  pollIntervalMs: 1000,
  timeoutSecs: 300, // 5 minutes
  run: handleReview,
});

// Start all runners
export function startWorkers(): void {
  interviewRunner.start();
  ralphRunner.start();
  reviewRunner.start();
  console.log('Queue workers started');
}

// Graceful shutdown
export async function stopWorkers(): Promise<void> {
  await Promise.all([
    interviewRunner.stop(),
    ralphRunner.stop(),
    reviewRunner.stop(),
  ]);
  console.log('Queue workers stopped');
}
```

### Interview Handler

```typescript
// src/lib/queue/handlers/interview.ts

import { runAgent } from '@/lib/sdk/runner';
import { renderPrompt } from '@/lib/prompts/render';
import * as flowctl from '@/lib/flowctl';
import { db } from '@/lib/db';
import { projects, interviewQuestions } from '@/lib/db/schema';
import type { InterviewJob } from '../setup';

export async function handleInterview(job: InterviewJob): Promise<void> {
  const { projectId, repoPath, title, description } = job;

  // Initialize .flow/ if needed
  if (!(await flowctl.detectFlow(repoPath))) {
    await flowctl.initFlow(repoPath);
  }

  // Render prompt
  const prompt = await renderPrompt('interview', {
    title,
    description,
    repoPath,
  });

  // Create log file
  const epic = await flowctl.createEpic(repoPath, title);

  // Update project with epic ID
  await db.update(projects)
    .set({ epicId: epic.id, status: 'spec_interview' })
    .where(eq(projects.id, projectId));

  // Run Claude
  const questions: InterviewQuestion[] = [];

  await runAgent({
    repoPath,
    prompt,
    maxTurns: 50,
    onMessage: async (message) => {
      // Log all messages
      await flowctl.appendLog(repoPath, epic.id, {
        level: 'debug',
        source: 'sdk',
        message: JSON.stringify(message).slice(0, 500),
      });

      // Extract questions from assistant responses
      if (message.type === 'assistant') {
        const extracted = extractQuestions(message.message.content);
        questions.push(...extracted);
      }
    },
  });

  // Save questions to database
  if (questions.length > 0) {
    await db.insert(interviewQuestions).values(
      questions.map((q, i) => ({
        id: crypto.randomUUID(),
        projectId,
        category: q.category,
        question: q.question,
        required: q.required ?? true,
        orderIndex: i,
      }))
    );
  }

  await flowctl.appendLog(repoPath, epic.id, {
    level: 'info',
    source: 'flowctl',
    message: `Interview complete: ${questions.length} questions generated`,
  });
}

interface InterviewQuestion {
  category: string;
  question: string;
  required?: boolean;
}

function extractQuestions(content: string | ContentBlock[]): InterviewQuestion[] {
  const text = typeof content === 'string'
    ? content
    : content.filter((b) => b.type === 'text').map((b) => b.text).join('');

  // Look for JSON array in response
  const match = text.match(/```json\n([\s\S]*?)\n```/);
  if (!match) return [];

  try {
    return JSON.parse(match[1]);
  } catch {
    return [];
  }
}
```

### Ralph Handler

```typescript
// src/lib/queue/handlers/ralph.ts

import { runAgent } from '@/lib/sdk/runner';
import { renderPrompt } from '@/lib/prompts/render';
import * as flowctl from '@/lib/flowctl';
import { db } from '@/lib/db';
import { projects } from '@/lib/db/schema';
import type { RalphJob } from '../setup';

export async function handleRalph(job: RalphJob): Promise<{ iterations: number; status: string }> {
  const { projectId, repoPath, epicId, config } = job;
  const { maxIterations } = config;

  let iteration = 0;

  while (iteration < maxIterations) {
    iteration++;

    // Update progress
    await db.update(projects)
      .set({ ralphIteration: iteration, ralphStatus: 'running' })
      .where(eq(projects.id, projectId));

    await flowctl.appendLog(repoPath, epicId, {
      level: 'info',
      source: 'ralph',
      message: `Starting iteration ${iteration}/${maxIterations}`,
    });

    // Get next action
    const action = await flowctl.getNextAction(repoPath, epicId);

    await flowctl.appendLog(repoPath, epicId, {
      level: 'info',
      source: 'ralph',
      message: `Next action: ${action.type}`,
      data: action,
    });

    if (action.type === 'none') {
      await flowctl.closeEpic(repoPath, epicId);
      await db.update(projects)
        .set({ status: 'done', ralphStatus: 'completed' })
        .where(eq(projects.id, projectId));
      return { iterations: iteration, status: 'completed' };
    }

    if (action.type === 'work' && action.taskId) {
      const task = await flowctl.getTask(repoPath, action.taskId);

      const prompt = await renderPrompt('work', {
        taskId: task.id,
        taskTitle: task.title,
        description: task.description,
        acceptance: task.acceptance.join('\n- '),
        repoPath,
      });

      await flowctl.startTask(repoPath, task.id);

      let summary = '';

      await runAgent({
        repoPath,
        prompt,
        maxTurns: 50,
        permissionMode: 'acceptEdits',
        onMessage: async (message) => {
          await flowctl.appendLog(repoPath, epicId, {
            level: 'debug',
            source: 'sdk',
            message: summarizeMessage(message),
            taskId: task.id,
          });

          if (message.type === 'assistant') {
            summary = extractText(message);
          }
        },
      });

      await flowctl.completeTask(repoPath, task.id, {
        summary,
        evidence: [],
        completedAt: new Date().toISOString(),
      });
    }

    if (action.type === 'impl_review') {
      // Queue review job
      await reviewQueue.enqueue({
        projectId,
        repoPath,
        epicId,
        type: 'impl',
      });

      // Wait for review (in real implementation, this would be event-driven)
      await db.update(projects)
        .set({ status: 'impl_review', ralphStatus: 'paused' })
        .where(eq(projects.id, projectId));

      return { iterations: iteration, status: 'awaiting_review' };
    }
  }

  return { iterations: iteration, status: 'max_iterations' };
}

function summarizeMessage(message: SDKMessage): string {
  if (message.type === 'assistant') {
    const text = extractText(message);
    return text.slice(0, 200) + (text.length > 200 ? '...' : '');
  }
  if (message.type === 'tool_use') {
    return `Tool: ${message.tool_name}`;
  }
  return message.type;
}
```

---

## 9. Agent Integration Layer

### SDK Runner with Logging

```typescript
// src/lib/sdk/runner.ts

import { query, type Message as SDKMessage } from '@anthropic-ai/claude-agent-sdk';
import * as flowctl from '@/lib/flowctl';

export interface AgentRunOptions {
  repoPath: string;
  prompt: string;
  epicId?: string;
  onMessage?: (message: SDKMessage) => Promise<void>;
  maxTurns?: number;
  permissionMode?: 'default' | 'acceptEdits' | 'bypassPermissions';
}

export interface AgentResult {
  sessionId?: string;
  result: string;
}

export async function runAgent(options: AgentRunOptions): Promise<AgentResult> {
  const {
    repoPath,
    prompt,
    epicId,
    onMessage,
    maxTurns = 100,
    permissionMode = 'acceptEdits',
  } = options;

  const pluginDir = process.env.FLOW_PLUGIN_DIR
    ?? path.join(os.homedir(), '.flow-app', 'plugins', 'flow-next');

  const result = query({
    prompt,
    options: {
      cwd: repoPath,
      pluginDir,
      allowedTools: [
        'Read', 'Write', 'Edit', 'Glob', 'Grep',
        'Bash', 'Task', 'Skill', 'WebSearch', 'WebFetch',
      ],
      maxTurns,
      permissionMode,
    },
  });

  let sessionId: string | undefined;
  let finalResult = '';

  for await (const message of result) {
    // Capture session ID
    if (message.type === 'system' && message.subtype === 'init') {
      sessionId = message.session_id;
    }

    // Log to .flow/ if epic specified
    if (epicId) {
      await flowctl.appendLog(repoPath, epicId, {
        level: 'debug',
        source: 'sdk',
        message: JSON.stringify(message).slice(0, 1000),
      });
    }

    // Callback for custom handling
    await onMessage?.(message);

    // Capture final result
    if (message.type === 'result') {
      finalResult = message.result;
    }
  }

  return { sessionId, result: finalResult };
}

export function extractText(message: SDKMessage): string {
  if (message.type !== 'assistant') return '';

  const content = message.message.content;
  if (typeof content === 'string') return content;

  return content
    .filter((block) => block.type === 'text')
    .map((block) => block.text)
    .join('');
}
```

---

## 10. Real-Time Log Streaming

### Log Writer (JSONL)

```typescript
// src/lib/flowctl/log/writer.ts

import fs from 'fs/promises';
import path from 'path';
import type { LogEntry } from '../types';

export async function appendLog(
  repoPath: string,
  epicId: string,
  entry: Omit<LogEntry, 'timestamp'>
): Promise<void> {
  const logDir = path.join(repoPath, '.flow', 'logs');
  await fs.mkdir(logDir, { recursive: true });

  const logFile = path.join(logDir, `${epicId}.jsonl`);

  const fullEntry: LogEntry = {
    ...entry,
    timestamp: new Date().toISOString(),
    epicId,
  };

  await fs.appendFile(logFile, JSON.stringify(fullEntry) + '\n');
}
```

### File Watcher + SSE

```typescript
// src/app/api/logs/[epicId]/stream/route.ts

import { type NextRequest } from 'next/server';
import chokidar from 'chokidar';
import fs from 'fs/promises';
import path from 'path';

export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ epicId: string }> }
) {
  const { epicId } = await params;
  const repoPath = request.nextUrl.searchParams.get('repo');

  if (!repoPath) {
    return new Response('Missing repo parameter', { status: 400 });
  }

  const logFile = path.join(repoPath, '.flow', 'logs', `${epicId}.jsonl`);
  const encoder = new TextEncoder();

  let watcher: chokidar.FSWatcher | null = null;
  let isActive = true;
  let bytesRead = 0;

  request.signal.addEventListener('abort', () => {
    isActive = false;
    watcher?.close();
  });

  const stream = new ReadableStream({
    async start(controller) {
      // Read existing content
      try {
        const content = await fs.readFile(logFile, 'utf-8');
        bytesRead = Buffer.byteLength(content);

        for (const line of content.split('\n').filter(Boolean)) {
          controller.enqueue(encoder.encode(`data: ${line}\n\n`));
        }
      } catch {
        // File doesn't exist yet
      }

      // Watch for changes
      watcher = chokidar.watch(logFile, {
        persistent: true,
        awaitWriteFinish: { stabilityThreshold: 50, pollInterval: 25 },
      });

      watcher.on('change', async () => {
        if (!isActive) return;

        try {
          const handle = await fs.open(logFile, 'r');
          const stats = await handle.stat();

          if (stats.size > bytesRead) {
            const buffer = Buffer.alloc(stats.size - bytesRead);
            await handle.read(buffer, 0, buffer.length, bytesRead);
            bytesRead = stats.size;

            for (const line of buffer.toString('utf-8').split('\n').filter(Boolean)) {
              controller.enqueue(encoder.encode(`data: ${line}\n\n`));
            }
          }

          await handle.close();
        } catch (error) {
          console.error('Log read error:', error);
        }
      });

      // Keep-alive
      const ping = setInterval(() => {
        if (isActive) {
          controller.enqueue(encoder.encode(': ping\n\n'));
        } else {
          clearInterval(ping);
        }
      }, 30000);
    },
  });

  return new Response(stream, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
    },
  });
}
```

### Frontend Hook

```typescript
// src/hooks/use-log-stream.ts

import { useEffect, useState, useCallback } from 'react';
import type { LogEntry } from '@/lib/flowctl/types';

export function useLogStream(epicId: string | null, repoPath: string | null) {
  const [logs, setLogs] = useState<LogEntry[]>([]);
  const [isConnected, setIsConnected] = useState(false);

  useEffect(() => {
    if (!epicId || !repoPath) return;

    const url = `/api/logs/${epicId}/stream?repo=${encodeURIComponent(repoPath)}`;
    const eventSource = new EventSource(url);

    eventSource.onopen = () => setIsConnected(true);

    eventSource.onmessage = (event) => {
      try {
        const entry = JSON.parse(event.data) as LogEntry;
        setLogs((prev) => [...prev, entry]);
      } catch {
        // Ignore parse errors (ping messages)
      }
    };

    eventSource.onerror = () => {
      setIsConnected(false);
    };

    return () => {
      eventSource.close();
    };
  }, [epicId, repoPath]);

  const clear = useCallback(() => setLogs([]), []);

  return { logs, isConnected, clear };
}
```

---

## 11. Database Schema

```typescript
// src/lib/db/schema.ts

import { sqliteTable, text, integer, index } from 'drizzle-orm/sqlite-core';
import { relations } from 'drizzle-orm';

// ============================================================================
// Users
// ============================================================================

export const users = sqliteTable('users', {
  id: text('id').primaryKey(),
  email: text('email').unique().notNull(),
  name: text('name'),
  ntfyTopic: text('ntfy_topic'),
  pushSubscriptions: text('push_subscriptions').default('[]'),
  preferences: text('preferences').default('{}'),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
});

// ============================================================================
// Repositories
// ============================================================================

export const repos = sqliteTable('repos', {
  id: text('id').primaryKey(),
  name: text('name').notNull(),
  path: text('path').unique().notNull(),
  defaultBranch: text('default_branch').default('main'),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
});

// ============================================================================
// Projects (Kanban Cards)
// ============================================================================

export const projects = sqliteTable('projects', {
  id: text('id').primaryKey(),
  title: text('title').notNull(),
  description: text('description'),
  status: text('status').notNull().default('idea'),
  priority: text('priority').default('medium'),
  position: integer('position').default(0),

  repoId: text('repo_id').references(() => repos.id),
  epicId: text('epic_id'),
  branch: text('branch'),

  interviewSessionId: text('interview_session_id'),

  ralphJobId: text('ralph_job_id'),
  ralphIteration: integer('ralph_iteration'),
  ralphStatus: text('ralph_status'),

  specReviewVerdict: text('spec_review_verdict'),
  implReviewVerdict: text('impl_review_verdict'),

  pullRequestUrl: text('pull_request_url'),
  changelogEntry: text('changelog_entry'),

  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
  updatedAt: integer('updated_at', { mode: 'timestamp' }).notNull(),
}, (t) => ({
  statusIdx: index('idx_projects_status').on(t.status),
}));

// ============================================================================
// Interview Questions
// ============================================================================

export const interviewQuestions = sqliteTable('interview_questions', {
  id: text('id').primaryKey(),
  projectId: text('project_id').references(() => projects.id).notNull(),
  category: text('category').notNull(),
  question: text('question').notNull(),
  required: integer('required', { mode: 'boolean' }).default(true),
  answer: text('answer'),
  answeredAt: integer('answered_at', { mode: 'timestamp' }),
  orderIndex: integer('order_index').default(0),
});

// ============================================================================
// Command Prompts
// ============================================================================

export const commandPrompts = sqliteTable('command_prompts', {
  id: text('id').primaryKey(),
  slug: text('slug').unique().notNull(),
  name: text('name').notNull(),
  description: text('description'),
  prompt: text('prompt').notNull(),
  variables: text('variables').default('[]'),
  isSystem: integer('is_system', { mode: 'boolean' }).default(true),
  version: integer('version').default(1),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
  updatedAt: integer('updated_at', { mode: 'timestamp' }).notNull(),
});

export const promptHistory = sqliteTable('prompt_history', {
  id: text('id').primaryKey(),
  promptId: text('prompt_id').references(() => commandPrompts.id).notNull(),
  prompt: text('prompt').notNull(),
  version: integer('version').notNull(),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
});

// ============================================================================
// Notifications
// ============================================================================

export const notifications = sqliteTable('notifications', {
  id: text('id').primaryKey(),
  userId: text('user_id').references(() => users.id).notNull(),
  projectId: text('project_id').references(() => projects.id),
  type: text('type').notNull(),
  title: text('title').notNull(),
  body: text('body'),
  actionUrl: text('action_url'),
  read: integer('read', { mode: 'boolean' }).default(false),
  createdAt: integer('created_at', { mode: 'timestamp' }).notNull(),
});

// ============================================================================
// Relations
// ============================================================================

export const projectsRelations = relations(projects, ({ one, many }) => ({
  repo: one(repos, { fields: [projects.repoId], references: [repos.id] }),
  questions: many(interviewQuestions),
}));

export const questionsRelations = relations(interviewQuestions, ({ one }) => ({
  project: one(projects, { fields: [interviewQuestions.projectId], references: [projects.id] }),
}));
```

---

## 12. Next.js 16 Application Structure

```
src/
├── app/
│   ├── layout.tsx                     # Root layout with providers
│   ├── page.tsx                       # Redirect to /board
│   ├── proxy.ts                       # Network boundary (replaces middleware)
│   │
│   ├── (board)/
│   │   ├── layout.tsx                 # Board layout with sidebar
│   │   ├── page.tsx                   # Main Kanban view
│   │   └── [projectId]/
│   │       ├── page.tsx               # Project detail
│   │       ├── interview/
│   │       │   └── page.tsx           # Interview wizard
│   │       └── logs/
│   │           └── page.tsx           # Full log viewer
│   │
│   ├── settings/
│   │   ├── page.tsx                   # Settings overview
│   │   ├── repos/
│   │   │   └── page.tsx               # Repository management
│   │   ├── prompts/
│   │   │   ├── page.tsx               # Prompt list
│   │   │   └── [slug]/
│   │   │       └── page.tsx           # Prompt editor
│   │   └── notifications/
│   │       └── page.tsx               # Notification preferences
│   │
│   └── api/
│       ├── logs/
│       │   └── [epicId]/
│       │       └── stream/
│       │           └── route.ts       # SSE log streaming
│       ├── webhooks/
│       │   └── route.ts               # External webhooks
│       └── health/
│           └── route.ts               # Health check
│
├── actions/
│   ├── projects.ts                    # Project CRUD
│   ├── interview.ts                   # Interview flow
│   ├── ralph.ts                       # Ralph control
│   ├── prompts.ts                     # Prompt management
│   └── notifications.ts               # Notification actions
│
├── components/
│   ├── ui/                            # shadcn/ui primitives
│   ├── kanban/                        # Board components
│   ├── project/                       # Project detail components
│   ├── interview/                     # Wizard components
│   ├── logs/                          # Log viewer components
│   ├── prompts/                       # Prompt editor components
│   └── shared/                        # Shared components
│
├── hooks/
│   ├── use-log-stream.ts
│   ├── use-project.ts
│   └── use-notifications.ts
│
├── lib/
│   ├── flowctl/                       # Optimized TypeScript port
│   ├── queue/                         # Liteque setup + handlers
│   ├── sdk/                           # Claude Agent SDK wrapper
│   ├── prompts/                       # Prompt rendering
│   ├── db/                            # Drizzle schema + client
│   └── notifications/                 # Push notification utilities
│
└── types/
    └── index.ts                       # Shared TypeScript types
```

### proxy.ts (Replaces middleware.ts)

```typescript
// src/app/proxy.ts

import { type NextRequest, NextResponse } from 'next/server';

export function proxy(request: NextRequest) {
  // Add CORS headers for API routes
  if (request.nextUrl.pathname.startsWith('/api/')) {
    const response = NextResponse.next();
    response.headers.set('Access-Control-Allow-Origin', '*');
    return response;
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/api/:path*'],
};
```

### Cache Components Example

```typescript
// src/app/(board)/page.tsx

import { Suspense } from 'react';
import { KanbanBoard } from '@/components/kanban/board';
import { getProjects } from '@/actions/projects';

// Cache the project list
async function ProjectList() {
  'use cache';

  const projects = await getProjects();
  return <KanbanBoard projects={projects} />;
}

export default function BoardPage() {
  return (
    <Suspense fallback={<BoardSkeleton />}>
      <ProjectList />
    </Suspense>
  );
}
```

---

## 13. Frontend Components

### Kanban Board with View Transitions

```typescript
// src/components/kanban/board.tsx
'use client';

import { useState, unstable_ViewTransition as ViewTransition } from 'react';
import {
  DndContext,
  DragOverlay,
  closestCorners,
  PointerSensor,
  TouchSensor,
  useSensor,
  useSensors,
} from '@dnd-kit/core';
import { KanbanColumn } from './column';
import { ProjectCard } from './card';
import { moveProject } from '@/actions/projects';
import type { Project, CardStatus } from '@/types';

const COLUMNS: { id: CardStatus; title: string }[] = [
  { id: 'idea', title: 'Ideas' },
  { id: 'spec_pending', title: 'Ready for Spec' },
  { id: 'spec_interview', title: 'Answers Needed' },
  { id: 'spec_review', title: 'Spec Review' },
  { id: 'ralph_pending', title: 'Ready for Ralph' },
  { id: 'ralph_active', title: 'Ralph Working' },
  { id: 'impl_review', title: 'Work Review' },
];

export function KanbanBoard({ projects }: { projects: Project[] }) {
  const [activeId, setActiveId] = useState<string | null>(null);

  const sensors = useSensors(
    useSensor(PointerSensor, { activationConstraint: { distance: 8 } }),
    useSensor(TouchSensor, { activationConstraint: { delay: 200, tolerance: 8 } })
  );

  const activeProject = projects.find((p) => p.id === activeId);

  async function handleDragEnd(event: DragEndEvent) {
    const { active, over } = event;
    setActiveId(null);

    if (!over) return;

    const projectId = active.id as string;
    const newStatus = over.id as CardStatus;
    const project = projects.find((p) => p.id === projectId);

    if (project && project.status !== newStatus) {
      // Use View Transition for smooth animation
      ViewTransition.startTransition(async () => {
        await moveProject(projectId, newStatus);
      });
    }
  }

  return (
    <DndContext
      sensors={sensors}
      collisionDetection={closestCorners}
      onDragStart={(e) => setActiveId(e.active.id as string)}
      onDragEnd={handleDragEnd}
    >
      <div className="flex gap-4 p-4 overflow-x-auto min-h-screen">
        {COLUMNS.map((col) => (
          <KanbanColumn
            key={col.id}
            id={col.id}
            title={col.title}
            projects={projects.filter((p) => p.status === col.id)}
          />
        ))}
      </div>

      <DragOverlay>
        {activeProject && <ProjectCard project={activeProject} isDragging />}
      </DragOverlay>
    </DndContext>
  );
}
```

### Log Viewer

```typescript
// src/components/logs/log-viewer.tsx
'use client';

import { useVirtualizer } from '@tanstack/react-virtual';
import { useRef } from 'react';
import { useLogStream } from '@/hooks/use-log-stream';
import { LogEntry } from './log-entry';
import { Badge } from '@/components/ui/badge';
import { cn } from '@/lib/utils';

interface LogViewerProps {
  epicId: string;
  repoPath: string;
}

export function LogViewer({ epicId, repoPath }: LogViewerProps) {
  const { logs, isConnected } = useLogStream(epicId, repoPath);
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: logs.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 24,
    overscan: 20,
  });

  return (
    <div className="flex flex-col h-full">
      <div className="flex items-center justify-between p-2 border-b">
        <span className="text-sm text-muted-foreground">
          {logs.length} entries
        </span>
        <Badge variant={isConnected ? 'default' : 'secondary'}>
          {isConnected ? 'Live' : 'Disconnected'}
        </Badge>
      </div>

      <div
        ref={parentRef}
        className="flex-1 overflow-auto font-mono text-xs bg-slate-950 text-slate-100 p-2"
      >
        <div
          style={{
            height: `${virtualizer.getTotalSize()}px`,
            position: 'relative',
          }}
        >
          {virtualizer.getVirtualItems().map((virtualRow) => (
            <div
              key={virtualRow.key}
              style={{
                position: 'absolute',
                top: 0,
                left: 0,
                width: '100%',
                transform: `translateY(${virtualRow.start}px)`,
              }}
            >
              <LogEntry entry={logs[virtualRow.index]} />
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

---

## 14. Notification System

### Types

```typescript
// src/lib/notifications/types.ts

export type NotificationType =
  | 'interview_ready'
  | 'spec_review'
  | 'ralph_blocked'
  | 'ralph_complete'
  | 'impl_review'
  | 'pr_ready';

export interface NotificationPayload {
  type: NotificationType;
  title: string;
  body: string;
  projectId?: string;
  actionUrl?: string;
  priority?: 'low' | 'default' | 'high';
}
```

### Web Push

```typescript
// src/lib/notifications/web-push.ts

import webpush from 'web-push';

webpush.setVapidDetails(
  `mailto:${process.env.VAPID_EMAIL}`,
  process.env.VAPID_PUBLIC_KEY!,
  process.env.VAPID_PRIVATE_KEY!
);

export async function sendPush(
  subscription: PushSubscription,
  payload: NotificationPayload
): Promise<void> {
  await webpush.sendNotification(
    subscription,
    JSON.stringify(payload)
  );
}
```

### ntfy.sh

```typescript
// src/lib/notifications/ntfy.ts

const NTFY_SERVER = process.env.NTFY_SERVER ?? 'https://ntfy.sh';

export async function sendNtfy(
  topic: string,
  payload: NotificationPayload
): Promise<void> {
  await fetch(`${NTFY_SERVER}/${topic}`, {
    method: 'POST',
    headers: {
      'Title': payload.title,
      'Priority': payload.priority ?? 'default',
      ...(payload.actionUrl && { 'Click': payload.actionUrl }),
    },
    body: payload.body,
  });
}
```

---

## 15. Automated Documentation

### Changelog Generator

```typescript
// src/lib/artifacts/changelog.ts

import { runAgent } from '@/lib/sdk/runner';
import * as flowctl from '@/lib/flowctl';
import { exec } from '@/lib/utils/exec';

export async function generateChangelog(
  repoPath: string,
  epicId: string,
  branch: string
): Promise<string> {
  const commits = await exec(
    `git log main..${branch} --pretty=format:"%s"`,
    { cwd: repoPath }
  );

  const spec = await flowctl.getSpec(repoPath, epicId);

  const { result } = await runAgent({
    repoPath,
    prompt: `Generate a changelog entry.

## Spec Summary
${spec.summary}

## Goals
${spec.goals.join('\n')}

## Commits
${commits}

Output 2-4 bullet points focusing on user-facing changes. Use past tense.`,
    maxTurns: 5,
  });

  return result;
}
```

---

## 16. Deployment Architecture

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=file:/data/flow-app.db
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - FLOW_PLUGIN_DIR=/plugins/flow-next
      - VAPID_EMAIL=${VAPID_EMAIL}
      - VAPID_PUBLIC_KEY=${VAPID_PUBLIC_KEY}
      - VAPID_PRIVATE_KEY=${VAPID_PRIVATE_KEY}
    volumes:
      - app-data:/data
      - ${REPOS_PATH:-./repos}:/repos:rw
      - ./plugins/flow-next:/plugins/flow-next:ro
    restart: unless-stopped

volumes:
  app-data:
```

### Dockerfile

```dockerfile
FROM node:22-alpine AS base
RUN corepack enable

FROM base AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN pnpm build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

---

## 17. Development Phases

### Phase 1: Foundation
- [ ] Next.js 16 project setup with Turbopack
- [ ] Drizzle ORM + SQLite schema
- [ ] Basic Kanban UI with @dnd-kit
- [ ] Project CRUD (ideas only)
- [ ] Repository management

### Phase 2: flowctl-ts Core
- [ ] State initialization (.flow/)
- [ ] Epic CRUD with JSON files
- [ ] Task CRUD with structured JSON
- [ ] Spec read/write (structured JSON)
- [ ] JSONL logging system

### Phase 3: Command Prompts
- [ ] Database schema + seeds
- [ ] Prompt renderer with variables
- [ ] Prompt editor UI
- [ ] Version history

### Phase 4: Job Queue
- [ ] Liteque setup
- [ ] Interview handler
- [ ] Ralph handler
- [ ] Review handler
- [ ] Worker startup/shutdown

### Phase 5: Log Streaming
- [ ] chokidar file watcher
- [ ] SSE route handler
- [ ] Log viewer component
- [ ] useLogStream hook

### Phase 6: Interview Flow
- [ ] Claude SDK integration
- [ ] Question extraction
- [ ] Interview wizard UI
- [ ] Spec generation

### Phase 7: Ralph Integration
- [ ] Ralph job orchestration
- [ ] Progress tracking
- [ ] Pause/resume/stop controls
- [ ] Status display

### Phase 8: Reviews & Artifacts
- [ ] Spec review flow
- [ ] Impl review flow
- [ ] Changelog generation
- [ ] PR creation

### Phase 9: Notifications
- [ ] Web Push setup
- [ ] ntfy.sh integration
- [ ] Notification triggers
- [ ] Preferences UI

### Phase 10: Polish
- [ ] Mobile responsive
- [ ] Error handling
- [ ] Loading states
- [ ] Docker deployment

---

## 18. Risk Analysis

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Claude SDK changes | Medium | High | Pin versions, abstract wrapper |
| Next.js 16 breaking changes | Low | Medium | Follow upgrade guides |
| Long-running Ralph jobs | High | Medium | Timeouts, checkpoints, resume |
| SQLite concurrency | Low | Medium | WAL mode, single writer |
| File watching edge cases | Low | Low | Fallback polling |

---

## Summary

This plan describes a **Next.js 16 web application** with:

- **Kanban UI** for visual project management
- **Liteque** for simple SQLite-based job queuing
- **flowctl-ts** optimized for GUI (JSON state, JSONL logs, event emitters)
- **Claude Agent SDK** integration with plugin directory passthrough
- **File-based log streaming** via chokidar + SSE
- **Editable command prompts** in SQLite with version history

The key optimization over the original flow-next plugin is the shift from markdown-centric CLI output to **structured JSON** for all state and logs, enabling efficient parsing and real-time UI updates.

---

## References

- [Next.js 16 Release](https://nextjs.org/blog/next-16)
- [Liteque](https://github.com/karakeep-app/liteque)
- [@anthropic-ai/claude-agent-sdk](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk)
- [Drizzle ORM](https://orm.drizzle.team/)
- [shadcn/ui](https://ui.shadcn.com/)
- [@dnd-kit](https://dndkit.com/)
- [chokidar](https://github.com/paulmillr/chokidar)
