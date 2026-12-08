<!--
  TaLLy template repository (early version)
  =========================================
  This is a blank task repository pre-rigged with TaLLy, an agent that takes
  a last look at a student's work before they hand it in: it checks that
  what the task asks for is there, and reports what is done, missing, or
  could not be checked. It does not grade. To create a new task from it:

  1. Replace the placeholder sections below with your task content. TaLLy is
     topic-agnostic — the task can be a programming exercise, a proof, a data
     analysis, an essay, or anything with stated deliverables.
  2. State the deliverables plainly: which files, classes, methods, sections
     or answers each exercise asks for, by name. TaLLy checks against what
     the task says and nothing else, so what is not stated is not checked.
  3. If the task has tests, say how to run them (the exact command). TaLLy
     runs them when the student's assistant is able and allowed to, and
     otherwise reports them as not checked.
  4. Keep the Checklist section up to date — TaLLy checks those items too.
  5. Do NOT ship reference solutions or a hidden rubric. TaLLy checks against
     what the student can read.
  6. Edit POLICY.md to match your course's AI policy. It ships with the strict
     default (hints and explanations only); assistants follow whatever it
     says, and fall back to the strict default where it is silent.
  7. Keep the "Take a last look with TaLLy" section and the rigging files:
     POLICY.md and AGENTS.md in the root, .agents/TALLY.md,
     .claude/CLAUDE.md, .claude/commands/tally.md and
     .github/agents/tally.md. (.claude/CLAUDE.md only imports AGENTS.md, so
     edit agent instructions in AGENTS.md.)

  Delete this comment block when the task is ready.
-->

# Task title 📝

*Introduce the task here: context, what the student will produce, and why it matters.*

### 💀 Deadline

*When the work should be completed.*

### ✅ Learning Goals

*List the concrete skills this task develops.*

1. …
2. …
3. …

### 🏛 Assignment

*The task itself: exercises, criteria, deliverables. Split into numbered exercises, and name what each one asks the student to produce.*

### 🧪 Testing

*How to run the tests, if the task has any: the exact command.*

### ❎ Checklist

- [ ] Completed all exercises to the best of your ability
- [ ] All tests pass
- [ ] Taken a last look with TaLLy (see below)
- [ ] Submitted your work

### 🔎 Take a last look with TaLLy

Before you hand in, **TaLLy** (*Take a Last Look*) can check that your work is complete. It reads the task, looks at what is in your repository, runs the task's tests if it can, and gives you a tally: what is done, what is missing, and what it could not check — ending with **Looks complete**, **Nearly there** or **Not yet**.

TaLLy is not a grader. It checks that what the task asks for is there; it does not judge how good your work is or whether your written answers are right, and your teacher may see things it does not. It will not change your files or fix anything: what help AI assistants may give with the task itself is set out in [`POLICY.md`](POLICY.md).

TaLLy works with whatever AI assistant you already use:

- **VS Code / Codespaces with Copilot:** select the **TaLLy** agent in the Copilot Chat agent picker, or just ask: *"Run TaLLy"*.
- **CLI agents (Claude Code, Codex, Gemini CLI, …):** open the agent in this repository and say *"Run TaLLy"* (in Claude Code you can also type `/tally`).
- **Web chat (ChatGPT, Claude, …):** paste the contents of [`.agents/TALLY.md`](.agents/TALLY.md) and [`POLICY.md`](POLICY.md) into the chat along with the task description and your work, then say *"Run TaLLy"*. A web chat cannot run your tests, so TaLLy will ask you to run them and paste the result.

Your assistant may ask permission to run the tests; if you say no, TaLLy tells you the command to run yourself. You can check one part (*"Run TaLLy on exercise 2"*) and run it again after you make changes. TaLLy is an early version; tell your teacher what works and what does not.
