# ryu-lang

A programming language built to learn how languages work. `PLAN.md` defines the stages and when each one is done.

## Quiz gate

The maintainer makes the design decisions and learns by answering quizzes. The agent writes the code. Every part of the implementation passes through the **quiz gate**, in this order:

1. **Explain** the concept the part depends on. Read `learning/MISSION.md` for the goal and cite a source from `learning/RESOURCES.md`.
2. **Quiz** the maintainer on that concept, then wait for the answers. Ask questions that need reasoning about a concrete ryu-lang program, and keep the options alike in length so that the format gives nothing away.
3. **Mark** the answers. For each wrong one, explain the misunderstanding and ask a new question on the same point. The gate opens when every point has been answered correctly.
4. **Implement** the part with its tests, and commit it.
5. **Record** what the maintainer demonstrated in `learning/learning-records/`.

Documentation, repository setup, and language design discussions need no quiz.

## Conventions

- Everything in the repository is in English, including commits and issues. Reply in the language the maintainer uses.
- One unit of work per commit, with a Conventional Commits message.

## Agent skills

### Issue tracker

Issues live in GitHub Issues, with one milestone per stage. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels, unchanged. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context. See `docs/agents/domain.md`.
