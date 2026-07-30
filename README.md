# AGS-101: Agentic Systems from First Principles

A hands-on course that teaches people to **understand, operate, monitor, and debug LLM
agent systems** — built from first principles, with no agent frameworks until the very end.

The course is designed for *operators*: people who need to run agents in production,
read their traces, diagnose failures by symptom, and know when to stop an agent and
escalate to a human — not necessarily to build agent infrastructure from scratch.

> This is the **master repository** (private, instructor-owned). It contains everything:
> the curriculum, the instructor's live-teaching scripts, and the student-facing course
> content. The student-facing material lives entirely in `course/` and is published
> separately as its own repository (see `GIT-SETUP.md`).

---

## Teaching philosophy

1. **No frameworks until the end.** Everything is done by hand first. LangGraph, CrewAI
   and friends hide exactly the mechanics a student must see. We build by hand, then
   show what a framework automates.
2. **One change per iteration.** The core operator habit — introduced early, required
   throughout.
3. **Every lesson ends with a broken example.** Working agents look identical to everyone.
   What separates a professional is understanding how they fail.
4. **Understanding is verbal.** A concept counts as learned only when the student can
   explain it in their own words, without code in front of them.
5. **Projects are not optional.** They are what turns watching into skill.

---

## Repository map

```
ags-101-agentic-systems/
├── README.md              ← you are here (course overview, for the instructor)
├── PLAN.md                ← full 29-lesson curriculum with an operator-skills extension
├── GIT-SETUP.md           ← hosting, publishing, and how to scale to multiple students
│
├── instructor-guides/     ← PRIVATE. Live-session scripts. Never shown to students.
│   ├── README.md
│   └── guide_0_1.md … guide_1_5.md
│
└── course/                ← STUDENT-FACING PAYLOAD. This folder's contents become the
    ├── README.md             student repository (published separately).
    ├── SETUP.md
    ├── .gitignore
    ├── .env.example
    ├── theory/            ← reading material (Russian)
    ├── lessons/           ← Jupyter notebooks, self-contained (Russian)
    └── projects/          ← project briefs, added after each block
```

---

## Tech stack

- **Python + the `openai` library**, pointed at the **Google Gemini free tier**
  (Google AI Studio). Zero cost, no credit card. Only the base URL, key, and model
  name differ from stock OpenAI usage — so the code is portable to paid OpenAI later
  by changing three lines.
- **Jupyter notebooks** in VS Code for the hands-on lessons.
- **No agent frameworks** until the final block.

---

## Course structure

| Block | Focus |
|---|---|
| 0 | Setup |
| 1 | Prompting & reasoning (roles, CoT, ReAct, chaining, feedback loops) |
| 2 | Agentic workflows (chaining, routing, parallelization, evaluator-optimizer, orchestrator-workers) |
| 3 | Building agents (tools, structured outputs, state, memory, external APIs, RAG, text2SQL, evaluation) |
| 4 | Multi-agent systems |
| 5 | Operator skills (traces, failure catalog, escalation, prompt injection) |

Each block ends with a project. Full detail in `PLAN.md`.

---

## Before running the course

Pick the current stable Gemini model once and set it in every notebook — the notebooks
ship with the placeholder `ВПИСАТЬ_МОДЕЛЬ` in the `MODEL` constant, left blank on purpose
so the instructor chooses the model at course start. Check `ai.google.dev/gemini-api/docs/models`
and do a single find-and-replace across `course/lessons/`.

---

## A note on language

The **student-facing content** (`course/`, `instructor-guides/`) is written in Russian —
that is the delivery language for the current cohort, and the instructor guides contain
the exact phrasing to use while teaching. The repository-level documentation
(this file, the agent task spec) is in English.

---

## Attribution

This is an original curriculum focused on understanding, operating, monitoring, and
debugging LLM agent systems. It combines first-principles agent mechanics with an
operator-skills block (Block 5) and a frameworks epilogue.
