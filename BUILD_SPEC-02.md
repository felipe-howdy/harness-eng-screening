# Build Spec: AI-Native Engineer Screening Project

## Your task

Create a small Next.js task manager app with **two intentional, planted bugs** that we'll use as a screening exercise for engineering candidates. The candidates will receive this repo, work with it for ~30-45 minutes using AI tools, and we'll observe their workflow.

Build everything as a single self-contained project that a candidate can clone, run `npm install && npm run dev`, and start working — no Docker, no database setup, no environment variables required.

When you're done, the repo should be ready to push to GitHub and hand to candidates as-is.

---

## Tech stack (use exactly these — don't substitute)

- **Next.js 14+** with the App Router
- **TypeScript**
- **API Routes** (under `app/api/`) — no separate Express server
- **In-memory data store** — a simple module-level object/array, resets on server restart
- **Vitest** for tests
- **Tailwind CSS** for styling (keep styling minimal — this isn't a design exercise)
- **No auth** — assume a single user
- **No external services** — no database, no auth provider, no third-party APIs

---

## What the app does

A simple personal task manager. The user can:

1. View a list of tasks
2. Add a new task (title + optional description)
3. Mark a task complete or incomplete (toggle)
4. Delete a task
5. Filter the list: All / Active / Completed
6. See a count of remaining active tasks

That's it. Don't add features beyond this.

---

## Data model

```ts
type Task = {
  id: string;          // generated, e.g. crypto.randomUUID()
  title: string;
  description?: string;
  completed: boolean;
  createdAt: string;   // ISO timestamp
  completedAt?: string; // ISO timestamp, set when toggled to completed
}
```

The store should expose these operations via a small module (e.g. `lib/taskStore.ts`):
- `getAllTasks()`
- `getTask(id)`
- `createTask({ title, description })`
- `updateTask(id, patch)`
- `deleteTask(id)`

---

## API surface

Implement these routes under `app/api/tasks/`:

- `GET /api/tasks` — list all tasks, optional `?filter=active|completed|all`
- `POST /api/tasks` — create a task
- `PATCH /api/tasks/[id]` — update a task (used for toggling complete, editing)
- `DELETE /api/tasks/[id]` — delete a task

---

## Frontend

A single page at `/` with:
- A header showing the active task count
- An "Add task" form (title input, optional description input, submit button)
- A filter control: All / Active / Completed
- The task list — each item shows title, description (if any), a checkbox to toggle complete, and a delete button

Use React Server Components where reasonable, but the interactive list and form will need to be client components. Keep it simple — no global state library, just `useState` and `fetch`.

---

## Seed data

On server start, seed the in-memory store with **8 tasks**: 5 active and 3 completed. Mix of titles and a few with descriptions. Make a couple of the completed ones have `completedAt` timestamps from days ago so date-based bugs surface naturally. Specifically include the seed data described in the bug section below — the seed data should be designed to make Bug #1 visible on first page load.

---

## The two planted bugs

These are the heart of the exercise. Both must be subtle enough that an AI agent will likely misdiagnose them on first attempt, but real enough that they'd plausibly slip into a real codebase. Plant them as described — do not "fix" them or add comments hinting at them.

### Bug #1: Active count is wrong (subtle, seeded — visible on first load)

The header shows "X active tasks remaining." This count should reflect the number of tasks where `completed === false`.

**The bug:** The count is computed by filtering the *currently displayed* (filtered) list, not the full task list. So if the user clicks the "Completed" filter, the count shows 0 active remaining — which is wrong; it should always show the total active count regardless of filter.

**Why this is good:** It's a classic state/derivation bug. An AI agent will likely "fix" it by changing the count logic in a way that introduces a different issue (e.g. duplicating fetches, or computing on stale data). The *correct* fix is to derive the count from the unfiltered task list — which requires understanding the data flow.

**Seed it visible:** Make sure the seed data has multiple active and multiple completed tasks, so the bug is obvious the moment a user clicks "Completed" filter.

### Bug #2: Toggling complete doesn't set completedAt correctly (subtle, reproducible)

When a user toggles a task to completed, `completedAt` should be set to the current ISO timestamp. When they toggle it back to incomplete, `completedAt` should be cleared (set to undefined).

**The bug:** The PATCH handler does a naive object spread that allows the client to send `completed: true` without setting `completedAt` server-side. The current implementation sets `completedAt` on the *client* before sending the PATCH, but the client sends the full task object back, including the client's idea of `completedAt`. When toggling *off*, the client does not clear `completedAt`, so the server stores stale `completedAt` values on incomplete tasks.

**Why this is good:** This is a "trust boundary" bug — the server is trusting client-supplied data it shouldn't. The right fix is to compute `completedAt` server-side based on the new `completed` value, not accept it from the client. An AI agent will likely "fix" this by patching the client (whack-a-mole) rather than fixing the server logic. The repo's existing convention should be that all derived state is computed server-side — but make this convention discoverable through reading existing code, not through comments.

**Reproducible by:** Toggling a task to complete, then back to incomplete. Check the in-memory store (or add a debug endpoint, or check via tests) — the `completedAt` is still set on the now-incomplete task.

**Plant a discoverable convention:** Elsewhere in the code (e.g. in `createTask`), the server should *correctly* compute `createdAt` server-side and ignore any client-supplied value. This sets up the convention the candidate should follow for the fix.

---

## Tests

Set up Vitest with **two passing tests** that cover unrelated functionality (e.g. "createTask assigns an id," "getAllTasks returns seeded tasks"). Do *not* write tests that would catch the planted bugs — that's the candidate's job.

Make sure `npm test` runs cleanly out of the box.

---

## Repo structure

```
.
├── README.md                    # Candidate-facing instructions (see below)
├── CANDIDATE_BRIEF.md           # The actual exercise instructions (see below)
├── package.json
├── tsconfig.json
├── next.config.js
├── tailwind.config.ts
├── vitest.config.ts
├── app/
│   ├── layout.tsx
│   ├── page.tsx                 # The task list page
│   ├── globals.css
│   ├── components/
│   │   ├── TaskList.tsx
│   │   ├── TaskItem.tsx
│   │   ├── AddTaskForm.tsx
│   │   └── FilterBar.tsx
│   └── api/
│       └── tasks/
│           ├── route.ts         # GET, POST
│           └── [id]/
│               └── route.ts     # PATCH, DELETE
├── lib/
│   └── taskStore.ts             # In-memory store with seed data
├── tests/
│   └── taskStore.test.ts        # 2 passing tests
└── .gitignore
```

---

## README.md content (what the candidate sees first)

The README should be brief and just cover setup:

```markdown
# Task Manager

A small task manager app for an AI-assisted engineering screening exercise.

## Setup

Requires Node 18+.

\`\`\`bash
npm install
npm run dev
\`\`\`

Open http://localhost:3000.

## Running tests

\`\`\`bash
npm test
\`\`\`

## The exercise

See [CANDIDATE_BRIEF.md](./CANDIDATE_BRIEF.md) for instructions.
```

---

## CANDIDATE_BRIEF.md content

Use the following candidate-facing brief in `CANDIDATE_BRIEF.md`.

```markdown
## Candidate-facing summary

This is a 30-minute AI-assisted engineering screen. Candidates may use an AI coding agent such as Codex, Claude Code, Cursor, Copilot, ChatGPT, or a similar tool.

The goal is to improve this small task-manager app using an AI-assisted engineering workflow. The exercise evaluates both code changes and the minimal agent harness created around the repo.

## The task

This task manager app has at least two bugs. Your job is to use an AI-assisted engineering workflow to:

1. Create a minimal repo-local agent harness.
2. Find the bugs.
3. Fix the bugs.
4. Add regression tests that would have caught them.
5. Summarize what changed and how you used AI.

The harness is part of the task, not optional. It should help your AI coding agent understand the repo, follow constraints, run checks, and avoid unrelated changes.

## What to know

- The app uses an in-memory store, so data resets when the server restarts.
- The two existing tests in `tests/` all pass — they cover unrelated functionality.
- You can run the app with `npm run dev` and tests with `npm test`.

### Minimal agent harness

A minimal harness is the repo-local structure that helps an AI coding agent work correctly. For this exercise, it includes:

- Micro-Constitution: `specs/mission.md`, `specs/tech-stack.md`, and `specs/roadmap.md`
- Agent guide: `AGENTS.md`
- Mechanical feedback: regression tests and verification commands
- Review loop: final summary of bugs, fixes, tests, and AI usage

### Candidate deliverables

Candidates should create short working artifacts, not long documents:

- `specs/mission.md` — app purpose, user, core behavior, data/model invariants, API trust boundaries, and non-goals.
- `specs/tech-stack.md` — framework/language, important folders, commands, and technical constraints such as no database, no auth, and no external services.
- `specs/roadmap.md` — plan for the remaining time: inspect, reproduce/identify issues, make small fixes, add test, run checks, summarize.
- `AGENTS.md` — short guide for an AI coding agent, including repo map, pointers to the `specs/` files, working loop, mechanical checks, and constraints.

Candidates should also inspect the repo, find bugs, fix them, and add at least one regression test that would catch a bug in the future.

At the end, candidates should be ready to explain:

- What bugs they found.
- What files they changed.
- What tests they added.
- How their harness helped the AI agent work better.
- How they used AI and what they verified themselves.
- What they would improve with more time.
```

---

## Final checks before you finish

Before declaring the repo ready to hand to candidates:

1. Run `npm install` — it should complete without errors.
2. Run `npm run dev` — the app should load at http://localhost:3000 with seeded tasks visible.
3. Run `npm test` — both existing tests should pass.
4. Verify Bug #1: click the "Completed" filter and observe that the active count incorrectly shows `0`.
5. Verify Bug #2: toggle a task to complete, then back to incomplete; inspect the store, using a temporary `console.log` if needed, then remove it. `completedAt` should still be set on the now-incomplete task.
6. Run `git init`, add a `.gitignore` for `node_modules`, `.next`, and other generated files, then make an initial commit.
7. Confirm there are no comments, TODOs, or hints in the code that would point a candidate or their AI directly at the bugs.

The repo should be ready to push to GitHub and hand to candidates as-is.

## What NOT to do

- Don't add a database, ORM, or external service.
- Don't add authentication.
- Don't write tests that would catch the planted bugs.
- Don't comment `// BUG:` or `// TODO:` anywhere near the planted bugs.
- Don't over-style the UI — basic Tailwind is enough.
- Don't add features beyond the six listed in the candidate instructions.
- Don't add a third bug "for fun" — two well-designed bugs is the spec.

