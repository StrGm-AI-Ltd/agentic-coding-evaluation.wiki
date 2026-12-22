# ACE Wiki

**ACE (Agentic Coding Evaluation)** is a reproducible framework for evaluating AI coding agents, models, and agent harnesses under controlled conditions — built by StrGm AI Ltd. It drives a coding agent through a frozen, non-trivial build task (a small multi-service trading platform) and scores the result with an independent oracle that never trusts the agent's own word for anything.

**ACE's goal is narrower and more practical than a leaderboard: finding which model, harness mode, and hyperparameters actually get a coding task done well — on your own hardware if you're running a local model, or against whichever [external provider](User-Manual-Providers#llm-providers) you've configured.** Configure any of those per job in [Queue](User-Manual-Jobs#creating-a-job), or run a templated, repeated A/B batch in [Experiments](Features#experiments), then check [Compare](User-Manual-Results#compare) and [Groups](User-Manual-Results#groups--the-pooled-leaderboard) to see which configuration wins for your setup.

This wiki is the reference documentation for ACE: how it's built, why it's built that way, and how to actually use it.

For the project's own top-level docs, see the [repo README](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation#readme), [`docs/DESIGN.md`](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/blob/main/docs/DESIGN.md) (the authoritative, code-checked design reference), and [`DEPLOY.md`](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/blob/main/DEPLOY.md) (deploying `ace-service` + `ace-ui-vaadin` behind Caddy on a plain VM).

## Reference

* **[Architecture](Architecture)** — how ACE is actually built: the two Gradle modules, the job queue and worker model, the benchmark runner (harness modes, agents, context composition, compaction), the scoring oracle and Docker-outside-of-Docker, the LLM provider registry, Preflight, and the Vaadin front end.
* **[Features](Features)** — a comprehensive, grounded feature list: the 30-check scoring registry, gaming resistance, Judge, cross-task lessons, operator intervention, the provider registry, Groups/Compare, Experiments, and more.
* **[Design Decisions](Design-Decisions)** — the *why* behind ACE's non-obvious choices, mined from the codebase's own "why, not what" comments: why SQLite, why one run at a time, why Docker-outside-of-Docker instead of a managed container service, why API keys are stored in plain text, why budget exhaustion is a result and not an invalidation, and more.
* **[Task Ladder](Task-Ladder)** — every task "rung" ACE can run (`L1_migration_entity` … `L7_full_platform`, plus the plan-first `L3p_point_in_time`): what each one asks the agent to build, its default budget, and the exact oracle checks it's scored on.
* **[Check Registry](Check-Registry)** — every one of the 30 oracle checks (`S1`…`F9`), what each actually verifies and how, grounded in its own checker implementation.

## ACE v2

* **[ACE v2 User Stories](ACE-v2-User-Stories)** — the user stories for ACE v2, by type of user, each with its milestone. ACE v2 is a rewrite that starts from its stories. Review comments go to [#751](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/751).
* **[ACE v2 Domain Model](ACE-v2-Domain-Model)** — M1's model in detail and M2's sketch, a draft for the owner's review.
* **[ACE v2 Experiments](ACE-v2-Experiments)** — the throwaway experiments for the riskiest assumptions, and their results.
* **[ACE v2 Sandbox Research](ACE-v2-Sandbox-Research)** — open-source sandboxes compared for AD9, with a recommendation and the experiment that tests it ([#752](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/752)).

## User manual

A screenshot-driven walkthrough of the live UI, split by area:

* **[Jobs](User-Manual-Jobs)** — creating a job, the Queue, a running/finished job's live page, and the seven-tab per-task dialog (Prompt, Changes, Restart, History, Judge, Stats, Live).
* **[Providers &amp; Preflight](User-Manual-Providers)** — configuring an LLM provider (local oMLX or an external OpenAI-compatible provider like Nebius) and running Preflight.
* **[Results](User-Manual-Results)** — browsing Runs, reading a Run Detail scorecard, the Groups leaderboard, Compare, and Experiments.

## Where to look for what

| Question | Page |
|---|---|
| How does the job queue/worker actually work? | [Architecture](Architecture#3-job-queue-and-worker-model) |
| What does each oracle check verify? | [Check Registry](Check-Registry) |
| What does each task rung (L1…L7, L3p) actually ask for? | [Task Ladder](Task-Ladder) |
| Why is Docker-outside-of-Docker used instead of a managed container service? | [Design Decisions](Design-Decisions#docker-and-infrastructure) |
| How do I create a benchmark job? | [User Manual: Jobs](User-Manual-Jobs#creating-a-job) |
| How do I add an LLM provider? | [User Manual: Providers &amp; Preflight](User-Manual-Providers#llm-providers) |
| How do I compare two runs or two models? | [User Manual: Results](User-Manual-Results#compare) |
| How do I deploy ACE? | [`DEPLOY.md`](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/blob/main/DEPLOY.md) |
