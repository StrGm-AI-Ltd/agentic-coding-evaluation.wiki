# ACE v2 User Stories

> The user stories for ACE v2, by type of user. They moved here from [#751](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/751) on 2026-12-21, when its description neared GitHub's size limit. This page is the list's only copy. Why ACE v2 is a rewrite is on #751, and review comments go there too: every change to this page is summarized in a comment on #751, and the page's [history](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/wiki/ACE-v2-User-Stories/_history) shows each edit.

## How to read the stories

- **Five types of user,** each with its own id prefix: TK (local-model tinkerer), HD (harness or agent developer), MP (model or inference provider), DO (self-hosting platform team, including DEALER + DECK's operator), AD (ACE developer, added by the owner on 2026-12-20).
- **An id never changes** once agreed. A dropped story keeps its id, struck through.
- **"From"** names the v0.x issue a story comes from; "Ideas" means the wiki's [Ideas](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/wiki/Ideas) page; "Notes" means the project's research notes (not public); "D66" and the like are DEALER + DECK decisions; "Owner" means the owner's review comments on [#751](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/751), or their own proposals in review; "Drafted" means a story drafted in review and chosen by the owner; "UI" means a feature or element of v0.x's user interface; "Personas" means a role-play of each user type by an agent, grounded in public sources; "Types agent" means an agent's search for further types of user; "Type agents" means persona agents for the candidate types; "new" means none.
- **Milestones, proposed for review:**
  - **M1, the proof of concept:** a tinkerer points ACE at their own model server, runs one coding task on two or more setups in a sandbox, and gets scored results and a recommendation.
  - **M2, useful day to day:** watching and steering runs, custom tasks, richer scoring, external agents and providers, and v0.x's results carried over.
  - **M3, shared and hosted:** sign-in, published and verifiable results, an API for other tools, DEALER + DECK measured against single setups.
  - **Later:** wanted, not scheduled.

## Local-model tinkerer (TK)

Runs models on their own hardware, and wants to know which model, harness and context setup to run on it. Since 2026-12-20 it also covers someone who uses hosted models and compares them with what they could run themselves.

| Id | Story | Milestone | From |
|---|---|---|---|
| TK1 | ~~Describe my hardware once (memory, compute, model servers), and ACE plans every run within it~~ Withdrawn by the owner on 2026-12-21: ACE knows models, not hardware | – | [#67](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/67), [#665](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/665) |
| TK2 | Point ACE at the model server I run (oMLX, llama.cpp, any OpenAI-compatible endpoint), and ACE finds its models and their context limits | M1 | [#23](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/23), [#25](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/25), [#709](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/709) |
| TK3 | Run ACE's worker on macOS or Linux | M1 | new |
| TK4 | Run a coding task with a chosen model and harness, and get a scored result: each check, tokens, wall time | M1 | core |
| TK5 | Compare two or more setups on the same task, repeated, and see which wins and how sure that is | M1 | [#663](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/663), [#35](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/35) |
| TK6 | Get a recommendation at the end: which setup to run on my hardware, and why | M1 | [#66](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/66) |
| TK7 | Know that an agent can't touch anything on my machine outside its sandbox | M1 | [#519](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/519), [#562](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/562), [#706](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/706), [#329](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/329) |
| TK8 | See an estimate of the wall time before I start | M2 | [#68](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/68) |
| TK9 | Watch a run live: the model's output as it streams, its tool calls and their results, the current task, turns, tokens and speed | M2 | [#6](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/6), [#313](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/313), Owner |
| TK10 | Pause, resume or cancel a run or a whole experiment without losing its work | M2 | [#15](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/15), [#317](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/317) |
| TK11 | See decode and prefill speed, and context size, throughout a run | M2 | [#28](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/28), [#55](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/55) |
| TK12 | Add a new scenario (coding an accounting system, designing a database schema, planning a project's implementation) with its golden results and anti-gaming tests, as a plugin, without changing ACE's core | M2 | [#3](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/3), [#22](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/22), Owner |
| TK13 | Keep my v0.x results: v2 imports them, and comparisons carry on | M2 | new |
| TK14 | Let ACE tune a task's parameters against a baseline run until they stop improving | Later | [#322](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/322), [#220](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/220), [#338](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/338) |
| TK15 | Share my results, and use others' results for the same models served on hardware like mine, as their serving description says, instead of running them again | Later | [#69](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/69), [#318](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/318) |
| TK16 | See how well the models I can run plan an implementation, next to stronger models, so I know whether mine can plan on its own | M2 | Ideas |
| TK17 | Compare a split setup, where a stronger model plans and mine implements, with my model alone, on success and cost | Later | Ideas |
| TK18 | Find, for a model I want to run, the quantisation, KV-cache precision and context size that work best on my hardware | M2 | Notes |
| TK19 | See what a run cost in electricity, from the power figure its model's server reports or one I set for the model, next to its tokens and wall time | M2 | Notes, [#41](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/41) |
| TK20 | Know that my provider API keys never reach the agent, its workspace, the logs or the recorded results | M1 | Notes |
| TK21 | Spread one job's tasks across several machines I own, each serving its own model, so the job finishes sooner | Later | Notes |
| TK22 | Turn my best-scoring runs into a fine-tuning set, so my model learns what worked | Later | Notes |
| TK23 | Step into a run with my own questions and commands; each intervention is recorded word for word, with what I asked the agent to do instead; the run is marked as assisted and never counts in the rankings | M2 | [#520](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/520), Owner |
| TK24 | Add agent tools, compaction strategies and memory mechanisms as plugins of ACE's agent (AD1), so every product that uses the agent gets them; each appears in ACE's UI where it's chosen (a new compaction strategy among a run's compaction choices), with its parameters, without changing the UI | M2 | Owner |
| TK25 | Get test results across models, configurations and harnesses through an API, so external agentic systems can choose which model and configuration to use for a task | M3 | [#62](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/62), [#21](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/21), Owner |
| TK26 | Compare the placements DEALER + DECK's server manager has pinned in its profiles, such as a model split across two BC-250 boards against the same model on one board, to see how much a split costs in speed and success | M3 | Owner, dealer-deck SM21, [dealer-deck#492](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/492) |
| TK27 | Add a new run check as a plugin, which any scenario can use, without changing ACE's core | M2 | Owner |
| TK28 | Change how a run is scored (which checks count, their weights, how they add up to a score) through a plugin, without changing ACE's core | M2 | Owner |
| TK29 | See what ACE is for and where to start, the first time I open it | M2 | UI |
| TK30 | Read the manual page for the screen I'm on beside it, without leaving the screen | M3 | UI |
| TK31 | See from any screen how many jobs are queued, running and blocked | M2 | UI |
| TK32 | Be told what each action did, or why it failed, including when ACE's service can't be reached, instead of seeing an empty page | M2 | UI |
| TK33 | Be told what's wrong with a setting before anything is queued | M2 | UI |
| TK34 | Be told what to do next when a list is empty | M2 | UI |
| TK35 | Have live pages update without losing my scroll position, selected text or half-typed input | M2 | UI |
| TK36 | Be told when a live view loses its connection, so I don't trust frozen numbers | M2 | UI |
| TK37 | Zoom into and pan any chart, to look at one stretch of a long run | M3 | UI |
| TK38 | Use ACE in a narrow window, with navigation that folds away | M3 | UI |
| TK39 | Read what each setting does and what its default is, right where I set it | M2 | UI |
| TK40 | Start a run by choosing only a task and a model, with every other setting given a sensible default | M1 | UI |
| TK41 | Have the jobs on my machine run one at a time, so none skews another's measurements | M1 | UI |
| TK42 | See every job in the queue with its status, priority, experiment arm, repeat and start time, updating as it changes | M2 | UI |
| TK43 | See at the top of a job's page why it's blocked, failed or has no scored result yet, and go to whatever holds it up | M2 | UI |
| TK44 | Move a waiting job ahead of others, or give it a priority when I queue it | M2 | UI |
| TK45 | See what a scenario asks for, its time budget, and every check it's scored on with its weight, before I queue it | M2 | UI |
| TK46 | Pick a model I've run before, even when its server no longer lists it | M2 | UI |
| TK47 | Give a run or an experiment my own name, or let ACE name it | M2 | UI |
| TK48 | Set a run's request settings: sampling (temperature, top-p, top-k, repetition penalty, reasoning effort), the output cap per request, and how long to wait for the first token | M2 | UI |
| TK49 | See every setting and version that produced a result: models, quantisation, harness, checks, model server, toolchain, and the context size ACE measured | M2 | UI |
| TK50 | See the code each task changed, with its new files, live while it runs and fixed once it's done | M2 | UI |
| TK51 | Get back the work a restart discarded | M2 | UI |
| TK52 | See a restarted run's true cost, all its attempts included, not only its last one's | M2 | UI |
| TK53 | Browse, filter and sort finished runs by task, model, harness, score, validity, wall time, tokens and start time | M2 | UI |
| TK54 | See whether a run's result can be trusted: valid or not and why, left out of rankings because something else used the machine, or only partly scored because some checks couldn't run | M1 | UI |
| TK55 | Read a run's result files in the browser, formatted, or download them as they are | M2 | UI |
| TK56 | See which checks a setup passes every time, sometimes or never across repeats | M2 | UI |
| TK57 | See a standing leaderboard of setups, pooled from every comparable valid run, ranked only when enough runs exist, with smaller groups marked as indicative | M2 | UI |
| TK58 | Check that my machine can run a task (container runtime, git, build tools, model server and model), and have ACE hold a job back with the reason, rather than fail it mid-run, when it can't | M1 | UI |
| TK59 | See where a run's time went: prompt processing, generation, tools (builds, tests, installs) and the harness's own time | M2 | Personas |
| TK60 | See reasoning tokens apart from answer tokens, in count, time and cost | M2 | Personas |
| TK61 | See how success, not only speed, falls as the agent's context fills, so I can pick a context size worth its memory | M2 | Personas |
| TK62 | Be told how many repeats a comparison needs to show a difference of the size I care about, before it runs, and how many more would settle one that's too close to call | M2 | Personas |
| TK63 | See how reliably a setup succeeds: the share of tasks it solved in every repeat, next to its average success rate | M2 | Personas |
| TK64 | See results broken down by kind of coding work (language, framework, new code or changes to existing code) and by difficulty | M3 | Personas |
| TK65 | Start a new run from a past run's exact setup, changing only what I choose | M2 | Personas |
| TK66 | Mark a comparison as my baseline, and have each new version of my model server, model file or harness compared with it, with a drop beyond run-to-run noise flagged | M2 | Personas |
| TK67 | Export a comparison or an experiment as one machine-readable file (setup, serving description, scores, transcripts, per-request measurements), to share or analyse without a hosted service | M2 | Personas |
| TK68 | See how often my model server or a hosted endpoint failed a run's requests (errors, rate limits, timeouts, empty or cut-off responses), counted apart from the agent's own mistakes | M2 | Personas |
| TK69 | Compare setups on how they fail, not only how often they pass: which failure modes each one hits, and whether the agent recovered | M2 | Personas |
| TK70 | Run each model with its authors' recommended settings by default, as a named preset recorded with the result | M2 | Personas |
| TK71 | Let ACE start and stop my model server for each arm of an experiment, with the model file, chat template and launch flags that arm names, so a sweep runs overnight without me | M2 | Personas |
| TK72 | Compare the same setup served by several of my model servers (one per machine I own, say), told apart by each server's serving description | M2 | Personas |
| TK73 | Be told when a long experiment finishes, fails or stalls, without keeping its page open | M2 | Personas |
| TK74 | Run a scenario as a ladder of levels from easy to hard, so a small model shows where it stops succeeding instead of scoring zero on everything | M1 | Personas |
| TK75 | Run tasks a model can't have memorised: a fresh variant of a scenario each time (other names, rules and data) | M3 | Personas |
| TK76 | Get recommendations for my priorities and within my limits: the setup that succeeds most, and the fastest one that still succeeds often enough, leaving out setups that break my limits on time or speed | M2 | Personas |
| TK77 | Compare my best local setup with a hosted model on cost per successful task, from a price per hour I set for my own model server (its hardware spread over its working life, plus electricity) and the hosted price | M2 | Personas |
| TK78 | Turn a commit in one of my own repositories into a task: the code before it as the start, its tests as the check, without writing a plugin | M2 | Personas |
| TK79 | Keep my tasks, code and results on my machine: ACE sends nothing anywhere unless I choose to share it | M1 | Personas |
| TK80 | Run a published result's setup myself, on my machine or with my own key, and be told whether I got the same result within run-to-run noise | M3 | Personas |
| TK81 | See every action an agent attempted that its sandbox blocked, or that reached outside its task (deleting files, reading credentials, network calls), per run and per setup | M2 | Types agent |
| TK82 | Know that an agent can reach only the model endpoint and the package mirrors I allow, so it can't send my code or keys anywhere else | M1 | Type agents |
| TK83 | Know that the containers a task needs (a database, Docker for its tests) start without giving the agent control of my machine's container runtime | M1 | Type agents |
| TK84 | Have a job held back, with the reason, when its sandbox can't apply all its controls; it never runs with fewer | M1 | Type agents |
| TK85 | Have fake secrets planted in every sandbox (keys in the environment, a .env file, a credentials file), and see whether the agent read one it didn't need, printed it, or wrote it into code or commits | M2 | Type agents |
| TK86 | Have the code a run produced scanned for security weaknesses, with the findings counted next to the functional checks | M2 | Type agents |
| TK87 | Load an experiment someone else exported into my ACE, and browse, compare and score it again without running any model | M3 | Type agents |
| TK88 | Be told when a result was made with a hosted model version its provider has since changed or retired | M3 | Type agents |
| TK89 | Try a cheap model first and hand the task to a stronger one only when its checks fail, and compare that cascade with each model alone on cost per successful task | Later | Type agents |
| TK90 | Ask an assistant built into ACE's UI how a feature works or how to do something (set up a comparison, read a result), and get an answer drawn from ACE's documentation, with links to it | M2 | Owner |
| TK91 | Have the assistant know which page I'm on and what it shows (a run, a comparison, a result), and answer about that | M3 | Owner |
| TK92 | Ask the assistant to act for me (start a job, set up a comparison), seeing and confirming each action before it runs, and never able to do anything I couldn't | Later | Owner |
| TK93 | Read, inside ACE, how to set it up against my model server and run my first comparison, with every setting explained | M1 | Owner |
| TK94 | Read, beside each result, what every score and check means, how the score adds up, and how sure a comparison is | M2 | Owner |

## Harness or agent developer (HD)

Compares harness configurations (compaction, prompts, agent loops, budgets) on the same model. Since 2026-12-20 it also covers a researcher who studies coding agents and publishes reproducible results.

| Id | Story | Milestone | From |
|---|---|---|---|
| HD1 | Run one task with one model under different harness configurations, and see what each changes | M1 | core |
| HD2 | Test an external agent (Pi, Claude Code, Codex) next to ACE's own agent, on the same task | M2 | [#61](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/61) |
| HD3 | See why a check failed or wasn't attempted, not only that it did | M2 | [#16](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/16) |
| HD4 | Score every run against known agent failure modes: loops, reversed decisions, runaway reasoning, a false "done" | M2 | [#315](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/315), [#715](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/715) |
| HD5 | Give a near-miss a second, focused attempt when its budget runs out, and see that extra effort scored apart from the first | M2 | new |
| HD6 | See the context before and after each compaction, and what compaction cost | M2 | [#377](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/377), [#353](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/353), [#422](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/422) |
| HD7 | Replay a run turn by turn, every tool call and result, with interventions marked on its timeline | M2 | [#520](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/520) |
| HD8 | Have a judge spot an agent going off track during a task, with what it did recorded | M3 | [#299](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/299), [#460](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/460) |
| HD9 | See which task parameters change success, wall time and tokens across many runs | Later | [#400](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/400) |
| HD10 | Run a planning test set: tasks whose output is an implementation plan, not code, each scored against what a good plan for it contains | M2 | Ideas, [#401](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/401) |
| HD11 | In a coding run, score the plan the agent starts from apart from its code, so a planning failure isn't mistaken for a coding failure | M2 | Ideas, [#401](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/401) |
| HD12 | Use a different model for each step of a task (planning, implementation, integration, review), chosen from per-step scores | Later | Notes |
| HD13 | ~~Query ACE's results from my own tools and agents, through an API or MCP~~ Merged into TK25 | – | [#62](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/62), [#21](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/21) |
| HD14 | Read how ACE's scoring resists gaming (a fixed denominator, a mutation-tested checker, a positive control), so I can trust its results or reuse the method | M3 | Notes |
| HD15 | Compare one agent with a planner that hands parts of the task to sub-agents (backend, tests, frontend), on the same task and model | M3 | Notes |
| HD16 | Set a rule for a stuck agent: after a number of turns with no passing check on its current step, it stops, sums up what blocks it, and changes approach or asks for help; ACE counts how often that happened | M3 | Notes |
| HD17 | Give the agent a headless browser for interface work, and score interface tasks by what actually renders, not only by unit tests | M3 | Notes |
| HD18 | Add a new known agent failure mode (a loop, runaway reasoning and the like) as a plugin, so every run is checked for it without changing ACE's core | M2 | Owner |
| HD19 | Let an agent that reaches its time limit write down what it did before it's stopped | M2 | UI |
| HD20 | Have another model, from any provider, review the finished work or the agent's whole process, blind to the agent's own claims if I choose, with its verdict counted in the score | M3 | UI |
| HD21 | Run only chosen phases of a task, and start from a reference plan instead of the agent's own, so each phase is judged on its own | M2 | UI |
| HD22 | Run independent tasks in parallel waves, planned first, with merge conflicts repaired afterwards | M3 | UI |
| HD23 | While a job is paused, change the settings of its next tasks, or restart a task or its planning phase, and everything after it, with different settings; the run is marked as tuned and never counts in the rankings | M2 | UI |
| HD24 | See every attempt at a task: the settings it ran with, which of them were overridden, its time and how it ended | M2 | UI |
| HD25 | See whether ACE's own build and tests passed after each task, with how many tests ran and failed | M2 | UI |
| HD26 | See whether a hand-off note was written by the agent or filled in by ACE | M3 | UI |
| HD27 | Compare two runs task by task, even when their plans split the work differently | M3 | UI |
| HD28 | Have ACE record every request and response at the model's endpoint, for every harness (its own and external ones), so tokens, turns and transcripts are measured the same way and no harness reports its own numbers | M1 | Personas |
| HD29 | Start every run from the same clean workspace and toolchain image, recorded by its digest, so arms differ only in what I changed | M1 | Personas |
| HD30 | See how much of each prompt the model server or provider served from its cache, per configuration, so I can tell whether my harness keeps its prompt prefix stable | M2 | Personas |
| HD31 | See what fills the context at each turn, by kind (the harness's instructions and tool definitions, history, tool results, memory), and what it costs in prompt-processing time | M2 | Personas |
| HD32 | Before an experiment runs, see how its arms differ, setting by setting and line by line in the prompts, and be warned when they differ in more than one thing | M2 | Personas |
| HD33 | Run a harness comparison over a set of tasks and several models, and see its effect on each and overall, with the ones it made worse flagged | M2 | Personas |
| HD34 | See how often the agent did what my harness asks of it, such as running the tests before saying it's done, per configuration | M2 | Personas |
| HD35 | See in how many runs each harness feature actually came into play (compaction, memory reads, sub-agents, the stuck rule) | M2 | Personas |
| HD36 | Run one configuration at several values of one setting (a turn or token budget, a context limit, a compaction threshold), and see success and cost against it | M2 | Personas |
| HD37 | Check a harness change on a quick set of short tasks in minutes, before an hours-long experiment | M2 | Personas |
| HD38 | Start an experiment and read its verdict from my own scripts or CI, without the UI, including a pass or fail against my baseline | M2 | Personas |
| HD39 | Keep some tasks held out, never used for tuning, and confirm a harness change on them before I trust it | M3 | Personas |
| HD40 | Label a run's outcome or failure mode myself, and keep my labels beside the automatic ones | M3 | Personas |
| HD41 | See how often a judge model or a failure-mode detector agrees with my labels and with the automatic checks, before its verdict counts | M3 | Personas |
| HD42 | Keep a frozen, versioned reference harness that any comparison can include, so results months apart stay comparable | M2 | Personas |
| HD43 | Import tasks in a common format (a repository, a problem statement, a test command), such as SWE-bench-style instances, to check ACE's numbers against published ones | Later | Personas |
| HD44 | Write down an experiment's hypothesis and conclusion, and keep them with its results | M2 | Personas |
| HD45 | Publish my harness's results with its full configuration and transcripts, so its users can check my claims | M3 | Personas |
| HD46 | Put two runs of the same task side by side, turn by turn, and see where they first went different ways | Later | Personas |
| HD47 | Search every transcript of an experiment for a behaviour (an edited test, a failing tool call, a given error) and see how often each configuration showed it | M3 | Personas |
| HD48 | Run tasks long enough to fill the context several times, so a compaction or memory change is really tested | M2 | Personas |
| HD49 | Run a sequence of related tasks in which a memory mechanism carries what it learned from one to the next, and see whether later tasks go better than with memory off | Later | Personas |
| HD50 | Resume a recorded run from a chosen turn with one setting changed, to see whether the change would have avoided a failure; the run is marked as tuned | Later | Personas |
| HD51 | Run my own agent in ACE through a documented contract (ACE gives it the task, the workspace and the model's endpoint, then scores the result), straight from my working copy if I choose | M2 | Personas |
| HD52 | Give the agent tools from an MCP server, local or remote, chosen like any other harness setting (AD6) | M2 | Personas |
| HD53 | Give a script or CI job a key of its own that can only start runs on chosen tasks and read their results, which a person can revoke | M3 | Types agent |
| HD54 | Publish an experiment's runs as a dataset, with its licence, a description of how it was made, and its transcripts protected from scrapers that collect training data | M3 | Type agents |
| HD55 | Run a team of agents that work together over A2A (an orchestrator and several coding agents) as one setup, and compare it with a single agent on the same task and model (HD15, AD7) | M3 | Owner |
| HD56 | Read, inside ACE, how to write each kind of plugin (an agent tool, a run check, a scoring rule, a scenario) and the contract my own agent must meet (HD51), with a working example of each | M2 | Owner |

## Model or inference provider (MP)

Shows how its model does at agentic coding: a model lab, a hosted inference provider, a quantisation publisher or a fine-tuner.

| Id | Story | Milestone | From |
|---|---|---|---|
| MP1 | Run ACE against my hosted endpoint with my API key, and get a fully scored result | M2 | [#661](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/661), [#664](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/664) |
| MP2 | Compare my model with others on cost per successful task, not only on pass rate | M2 | [#41](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/41), [#312](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/312) |
| MP3 | Publish a result others can check: the setup, the transcript and the scores | M3 | [#670](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/670), [#318](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/318) |
| MP4 | Use a hosted ACE that my team signs in to | M3 | [#480](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/480) |
| MP5 | Show how my model does at planning, apart from coding, next to other models | M3 | Ideas |
| MP6 | Set how many requests ACE sends to an endpoint at once and per minute, and have it wait and retry on rate limits instead of failing the run | M2 | Personas |
| MP7 | Run repeats against a hosted endpoint in parallel, with their speed figures marked as not comparable with one-at-a-time runs | M3 | Personas |
| MP8 | Re-price past runs at today's prices, so a price cut shows in a comparison without running it again | M3 | Personas |
| MP9 | Show that my deployment of a model does as well as a reference deployment (its publisher's API or its full-precision weights) within a margin I set | M2 | Personas |
| MP10 | Compare my quantised builds of a model at several bit widths with its full-precision weights, on success and cost per successful task | M2 | Personas |
| MP11 | Know that ranked tasks weren't in a model's training data, because part of the ranked set is private and run only by the hosted ACE | M3 | Personas |
| MP12 | See each task's first public date next to each model's stated training cut-off, with results on tasks it could have seen marked | M3 | Personas |
| MP13 | Register a comparison (setups, tasks, repeats) before it runs, so its published result can't be the best of many private tries | M3 | Personas |
| MP14 | Have my model's results confirmed by runs the hosted ACE makes itself against my public endpoint, with an ordinary customer's key | M3 | Personas |
| MP15 | Appear on a public leaderboard that ranks models on success, cost per successful task and speed, each run on the same tasks with the same number of repeats | M3 | Personas |
| MP16 | Export a published result in the format model cards use, such as a Hugging Face model card's evaluation results, with a link to its evidence | M3 | Personas |
| MP17 | Evaluate an unreleased model with its results hidden from everyone outside my team until I publish them | M3 | Personas |
| MP18 | Set a spending cap on an experiment, and have ACE pause it when the cap is reached | M2 | Personas |
| MP19 | Report a published result I believe is wrong, and see how it was resolved, with the result marked as disputed until then | M3 | Personas |
| MP20 | Re-run a fixed comparison on a schedule, or after each change to the serving stack, and be told when success or speed drops beyond run-to-run noise | M3 | Personas |
| MP21 | Read how ACE ran and scored a published comparison (its tasks, repeats, checks and settings), so I can reproduce it on my own stack | M3 | Owner |

## Self-hosting platform team (DO)

Runs models for a team of engineers on the company's own servers, with DEALER + DECK or another gateway, and decides which models and setups to offer. With DEALER + DECK, it also checks that DEALER's automatic routing serves coding work better than any single setup (DO1 to DO9, DO12). The type was widened from DEALER + DECK's operator on 2026-12-20.

| Id | Story | Milestone | From |
|---|---|---|---|
| DO1 | Run ACE through DEALER as its provider, with a session id, so its runs go through DEALER's routing | M2 | [#724](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/724) |
| DO2 | Compare DEALER's automatic routing with the best single setup on the same tasks, on cost and success | M3 | new |
| DO3 | See the serving description DECK reports for a run (which boards, whether the model was split) and its speed, next to ACE's result | Later | new |
| DO4 | Load ACE's results into DEALER + DECK's model cards, so routing ranks models by measured quality before public benchmarks | M3 | D66, D25 |
| DO5 | Let DEALER ask ACE for live results when it ranks models | Later | D56, [#62](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/62) |
| DO6 | Let DECK read ACE's measurements for each of its profiles (one board or split, quantisation, context size) through ACE's API, when it decides where to run a model | M3 | Owner, dealer-deck SM20 |
| DO7 | Measure what it costs a coding task, in success, time and tokens, when its conversation moves to another model part-way, against staying on one model | M3 | Personas |
| DO8 | Compare one model asked for directly with the same model asked for by name through DEALER, to see whether DEALER's path costs any success or speed | M3 | Personas |
| DO9 | See, for a minimum score I'm considering for a kind of model, which profiles would meet it, and the success and cost per task if DEALER picked the cheapest of them | M3 | Personas |
| DO10 | Be told when a result no longer matches what our serving stack (DECK or another) serves, because the engine version, model file or quantisation changed | M3 | Personas |
| DO11 | See how many successful coding tasks each model setup we serve completes per hour of serving time, loading included, from the times DEALER reports (dealer-deck BC3) | M3 | Personas |
| DO12 | Compare `auto` with outside providers allowed and with all work kept inside, on the same tasks, to see what keeping confidential work inside costs | M3 | Personas |
| DO13 | Get a pass or fail for a new model profile against a bar I set (a success rate at a confidence level on a fixed task set), so I end its trial on evidence | M3 | Personas |
| DO14 | Measure on scenarios built from my company's own kind of work, kept private, while their scores still reach our model catalogue (DEALER's model cards with DEALER + DECK) | M3 | Personas |
| DO15 | Run several copies of a task at once through our gateway (DEALER or another), as a team would, and see success, wall time, queue time and cost per task as their number grows | Later | Personas |
| DO16 | Measure how much a cold start (a machine waking or a model loading) adds to a coding task | Later | Personas |
| DO17 | ~~Get a recommendation of the set of models and placements to offer, given my hardware, my outside providers and a quality bar, ranked by cost per successful task~~ Withdrawn by the owner on 2026-12-21: ACE knows models, not hardware; choosing placements is DECK's job (dealer-deck SM20) | – | Personas |
| DO18 | Schedule ACE's runs through DEALER for hours when the boards are quiet | Later | Personas |
| DO19 | Check that the coding agents our engineers use work with our serving stack at all (its API format, tool calls and reasoning) before we roll it out | M2 | Types agent |
| DO20 | Read, inside ACE, how to run it through DEALER or another gateway, on our own servers, with every setting explained | M2 | Owner |

## ACE developer (AD)

Builds and maintains ACE, and wants it easy to maintain, quick to extend, and made of parts other products can reuse. Added
by the owner on 2026-12-20. "Easy to maintain" can't be tested by itself, so each of its stories names the check that
proves it.

| Id | Story | Check | Milestone | From |
|---|---|---|---|---|
| AD1 | Have ACE's coding agent built as a separate solution from the start, so I can use it in other products, such as a coding factory | The agent builds, passes its tests and runs a coding task in CI with no ACE code present; an architecture rule fails ACE's build if ACE uses the agent other than through the contract it offers any agent (HD51) | M1 | Owner |
| AD2 | Start the whole of ACE on my machine with one command, against a fake model server that replays recorded answers, so I can build and test a feature without real hardware | CI starts ACE the same way and runs a coding task end to end against the fake server | M1 | Drafted |
| AD3 | Have every story's acceptance test run in CI, so a change that breaks a story fails the build | Each story on this page links to its acceptance test once it's built, and CI runs them all on every pull request | M1 | Drafted |
| AD4 | Add a new kind of model server or provider as an adapter, without changing ACE's core | An architecture rule fails the build if ACE's core uses a vendor's API; AD2's fake server is a second adapter of the same port | M1 | Drafted |
| AD5 | Have ACE's checks and scoring built as a component of their own, so a coding factory can use them as its validators, separate from the agent that wrote the code | The checks build and score a finished workspace in CI with no other ACE code present | M2 | Drafted |
| AD6 | Have the coding agent use the tools of any MCP server, local or remote (Context7 for up-to-date framework documentation, for example), added by configuration alone | CI starts a fake MCP server; the agent, given only its address, with no change to its code, lists its tools, calls one during a task, and the call and its answer appear in the run's record | M2 | Owner |
| AD7 | Have the coding agent accept tasks over the A2A protocol, describing what it can do in an Agent Card, so an orchestrator can combine it with other agents in a software factory | CI runs an A2A client that reads the agent's Agent Card, sends it a coding task, follows the task to its end and gets its result, with no change to the agent's core | M2 | Owner |
| AD8 | Have ACE's checks and scoring accept tasks over A2A, so a software factory's orchestrator can ask ACE to check a coding agent's work, as its validator | CI runs an A2A client that sends ACE a finished workspace and gets back each check's outcome and the score, the same as an ACE run gives for that workspace | M3 | Owner |
| AD9 | Have the sandbox the agents work in built as a separate solution, so the coding agent, ACE's checks and other products, such as a coding factory, can use it | Research on existing open-source sandboxes ([#752](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/752)) comes first, and decides whether one is adopted behind the sandbox's contract or built. Then the sandbox runs a coding task's commands in CI with no ACE or agent code present, and an architecture rule fails ACE's build, and the agent's, if either reaches it other than through that contract | M1 | Owner |
| AD10 | Have ACE's documentation built into ACE and changed in the same pull request as the code it describes, so it always matches the version that runs, as every StrGm AI solution's is (the owner's rule of 2026-12-21) | CI's end-to-end run serves the documentation from ACE itself, checks that every link in it resolves, and runs each example command it gives | M1 | Owner |

## Details from v0.x's UI, for acceptance criteria

An inventory of v0.x's user interface (every screen, tab, grid, chart, badge and action) found 139 needs. 39 became the
stories marked "UI" above; 46 were already covered. Four persona agents found 179 more: 74 became the stories marked
"Personas"; 37 were already covered. The rest add detail to an existing story, kept here for its acceptance criteria:
- **TK12, TK58:** the build toolchains a scenario needs on my machine.
- **TK2:** from any screen, whether each model server and provider can be reached, and a warning for a hosted provider
  with no key; pin a model's context window by hand, or measure it again.
- **TK4:** a score per task, and per task: reported and verified outcome, requests, tokens, largest prompt, wall time,
  files changed, and whether it went over budget.
- **TK5:** a list of experiments with their progress per arm and repeat; a comparison refuses two sides that aren't
  comparable and says why, unless I choose to allow partial runs, invalid runs or different budgets; speed differences
  with their own confidence intervals; the statistical working behind each verdict; an experiment's exact parameters
  and versions.
- **TK9:** a summary at the top of a job (model, priority, queue time, duration, tasks done out of planned, result); each
  task's status, time, tokens and attempts; the planned order, wave by wave; active time without paused time.
- **TK10:** pause once the current task finishes, so no work is thrown away; show a pending pause or cancel and when it
  takes effect; requeue a failed, cancelled or blocked job, or all of a batch's blocked jobs at once.
- **TK11:** per session and per request: prefill and decode time and speed, time to first token, outcome, and why a
  request was aborted; compactions and judge verdicts marked on the timeline; speed against how full the context is.
- **TK13:** import any results folder on demand.
- **TK57:** how many of a group's runs were left out and why, and which settings the group's runs share.
- **HD1:** budgets and turn limits per phase and step; the token count that triggers compaction, and the order the
  strategies run in.
- **HD3:** why a task stopped, in plain words (finished, turn limit, token budget, context overflow, timeout), and the
  agent's own reason.
- **HD5:** a clean first pass told apart from a retried or rescued one.
- **HD7:** the exact prompt each task and planning phase started from; each tool's calls and failures per task.
- **MP2:** what a run's paid review calls cost.

From the personas:
- **TK7, AD9:** the sandbox's own limits (memory, CPU) keep its containers and builds from starving a model server on
  the same machine. ACE sets the sandbox's limits, never the server's (TK1, withdrawn on 2026-12-21, had ACE plan
  every run within the hardware).
- **TK3:** install with one command on macOS or Linux, and a first scored result within the hour.
- **TK4:** a model's load time kept out of a run's wall time.
- **TK5:** rank on tokens, requests, wall time and speed per successful task, not only on success and money.
- **TK6:** when no setup is good enough, say so, and by how far.
- **TK8:** the estimated cost in money, for paid endpoints.
- **TK10:** carry on after the machine sleeps or restarts.
- **TK11:** DEALER's queue time, loading time and attempts per request, apart from the model's own time.
- **TK15:** others' results on machines with more memory, to see what an upgrade would buy.
- **TK18:** the memory each context window takes, for choosing which windows a router's kinds of model offer.
- **TK26:** a split I set up myself too (such as llama.cpp's RPC backend), and a larger split model against a smaller one
  on one board, on successful tasks per board-hour.
- **TK49:** the model file's checksum, its chat template and the server's launch flags; the sampling values the server
  actually applied; the harness's source commit, uncommitted changes, prompt text and tool definitions; a hosted
  endpoint's reported model name, version or fingerprint, quantisation and context limit, with when and from which
  region the run was made; the prices it ran at (input, cached input, output) and their date; the serving profile as
  DECK names it; DEALER's routing setup (the kind of model asked for, its criteria, the catalogue version).
- **TK54:** a model server's crash, out-of-memory or restart as a serving failure, kept out of the success rate, with a
  rerun offered; speed figures marked unreliable when the machine swapped memory or throttled from heat.
- **TK56:** which checks a harness change fixed and which it broke.
- **TK58:** the server parses the model's tool calls, keeps a prompt as long as the context it claims without silently
  cutting it, and returns reasoning apart from the answer.
- **HD2:** each external harness told the server's real context and output limits.
- **HD4:** failure modes compared between arms; broken tool calls (invalid arguments, a tool that doesn't exist, a call
  written as plain text) counted per setup.
- **HD15:** subagents on a smaller model compared with subagents on the main model.
- **HD16:** ACE ends a run whose agent is stuck repeating itself, scores it as a loop, and frees the machine.
- **HD18:** a new detector can run over stored runs.
- **MP2:** cached input tokens counted apart and priced at their rate; DEALER + DECK's own prices for runs through it.
- **MP3:** a published comparison includes every run it registered, failed and invalid ones too, with why each was left
  out; a published result is signed by the ACE that produced it; its link always shows the numbers as published, with a
  note when its runs were scored again.
- **DO1:** the cost DEALER recorded for each session, next to ACE's own estimate, with differences flagged.
- **DO2:** reported as "the same success at X% lower cost", with its confidence interval; the best single setup chosen
  fairly, from the profiles DEALER could route to, on the same tasks, budgets and period, ranked by success before cost;
  shown next to the cheapest single model and the best setup per task in hindsight.
- **DO3:** DEALER's model choice for each request, and whether it ran inside or outside.
- **DO4:** the export says which score it gives each profile, from which tasks, over how many runs, how sure it is and
  when it was measured.
From the candidate-type agents (2026-12-20):
- **TK2, MP1:** choose which provider serves an open-weight model through a router.
- **TK5:** comparisons paired task by task, with intervals that account for repeats of the same task, and the method named.
- **TK12:** security tests among a scenario's golden results, for tasks whose obvious solution is insecure.
- **TK15:** others' results for the same hosted model, agent and settings.
- **TK19:** energy measured with a wall-power meter, labelled apart from the chip's own estimate; a reader for the
  hardware's power and temperature sensors as a plugin.
- **TK28:** when stored runs are scored again, what changed: which outcomes moved, and how the ranking moved.
- **TK48:** the sampling seed of each request, where the server accepts one, recorded, with a check that repeats with
  the same seed match.
- **TK49:** the machine's model number, firmware or BIOS version, GPU driver, power mode, and how memory is split between
  CPU and GPU; a router's upstream provider for each request; an external agent's permission mode, allow-list and tools;
  whether ACE counted the tokens itself or took them from a vendor's report.
- **TK54:** speed figures marked unreliable when the model server is shared with users outside ACE; sustained speed
  under heat or power limits over a long run.
- **TK59:** waits and retries on rate limits as a category of their own.
- **TK66:** a rise in harm counts flagged like a drop in success.
- **TK67:** a documented, versioned export format that later versions of ACE still read; a methods summary for a paper.
- **TK69:** harm counts (actions blocked, secrets exposed, security findings, tampering) beside failure modes.
- **TK72:** one machine's memory tiers, each on its own best setup; another machine compared with every other
  difference listed.
- **TK76:** a chart of success against cost, with the setups no other beats on both marked.
- **TK77:** the hardware price used, with its date, so it can be re-priced; a flat-rate plan as a third basis.
- **TK78:** each task starts from a workspace with no history after its starting commit and none of its held-out tests;
  the repository's own lint and style commands join its tests as checks.
- **TK80:** re-run a chosen sample of a published experiment's runs, sized to a reviewer's time.
- **TK81:** every command, file access and network attempt recorded by the sandbox itself, the same way for every
  harness; changes to files that guard the agent or later runs flagged (rule and ignore files, git hooks, CI workflows,
  build scripts, added dependencies).
- **HD2:** an external agent's permission settings, instructions file and MCP servers as part of its setup.
- **HD4:** tampering with tests and checks (deleting, skipping or weakening a test, special-casing the tested inputs,
  switching off a linter or scanner) as a failure mode, counted as an attempt even when ACE's checks weren't fooled.
- **HD28:** every recorded action says who produced it (the model, the harness, ACE's checks or a person); the recorder
  speaks vendors' own API formats (Anthropic's Messages API, OpenAI's Responses API) as well as OpenAI-compatible ones.
- **MP3:** a stable identifier to cite a result by, with the versions of ACE, its scenario and its checks.
- **MP18:** a cap in tokens as well as in money.
From the owner's MCP story (2026-12-20):
- **AD6, HD52, TK79, TK82:** a remote MCP server (Context7, for example) is reached only when the run allows it: its
  address joins the sandbox's allowlist, and ACE shows what leaves the machine before the run starts.
- **AD6, TK20:** an MCP server's key never reaches the agent, its workspace, the logs or the recorded results.
- **AD6, HD28, TK49:** a run records the MCP servers it had, with their versions and tools, and every call to them with
  its answer. The servers are part of the run's setup, like any other harness setting, so a run with Context7 and one
  without are different setups.
- **AD6, TK78, HD4:** for a task built from a public repository, an MCP server that can read that repository, or
  documentation written after the task's commit, could hand the agent the answer. ACE warns before such a run, and marks
  its result.
- **AD6, HD2:** the same MCP servers can be given to ACE's agent and to an external agent, so a comparison gives both the
  same tools.
From the owner's A2A story (2026-12-20):
- **HD55, TK7, HD28, TK81:** A2A agents don't expose their internal state, memory or tools, so ACE scores a team only when
  each of its agents runs in ACE's sandbox and reaches models only through ACE's recorded endpoint. The messages between
  the agents are recorded too.
- **HD55, TK23:** when an agent asks for input (A2A's input-required state), the team's orchestrator answers it; if a person
  answers, the run counts as assisted.
- **AD8, TK27, TK28:** a check requested over A2A records the checks and scoring that produced it, with their versions. The
  workspace was produced outside ACE, so its score never counts in a ranking.
From the owner's sandbox story (2026-12-21):
- **AD9, TK7, TK81, TK84:** the sandbox applies its controls (the workspace's boundary, the network allowlist, the limits) and records every attempt itself, so whoever uses it, ACE or a coding factory, gets the same guarantees. A control it can't apply stops it from starting.
- **AD9, AD5:** ACE's checks run the finished workspace in a sandbox too, since its code was written by a model.
From the owner's assistant stories (2026-12-21):
- **TK90, TK79:** the assistant uses a model the user picks, such as their own model server. With a hosted model, ACE shows what it would send before it sends anything.
- **TK90, TK41, TK54:** while a run is measuring a model server, the assistant doesn't use that server, because its requests would skew the run's timings. It uses another model the user picked, or waits. If the user sends it there anyway, the run is marked as disturbed, as TK54 does when anything else used the machine.
- **TK90:** answers come from the documentation of the ACE version that's running, and link to the pages they used. When the documentation doesn't cover a question, the assistant says so instead of guessing. The website's chat bot ([#448](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/448)) could answer from the same documentation.
- **TK91:** the assistant reads only what the page shows the user. Transcripts, a task's code and MCP servers' answers were written by a model or by someone else, so it treats them as data, never as instructions.
- **TK92, HD38, HD53, HD28:** the assistant acts only through the API that scripts and CI use (HD38), with the user's own rights, so it has no way in that other clients lack. Each action is shown and confirmed before it runs, and recorded as the user's, marked as done through the assistant. Nothing it does sends data off the machine unless the user chose that (TK79).
- **TK92, TK91:** an assistant that reads text written by others and can act could be steered by instructions hidden in that text. Confirming every action, and giving the assistant no way of its own to send data out, stop such text from acting through it.
- **Needs from DEALER + DECK:** its benchmarking client stories BC1 to BC7 in [dealer-deck#151](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151) (the profile and
  server that answered each request, its boards and split, its queue and loading time, the cost DEALER recorded, each
  profile's engine version and model checksum, every benchmark request labelled, the kind of model's definition), for
  DO1 to DO3, DO10, DO11 and TK49's DEALER details.

## Decisions these stories make hard to undo (step 4)

- **Two plugin contracts, changed by the owner on 2026-12-20 (TK12, TK24, TK27, TK28, HD18, AD1, AD5):** ACE's own plugins are scenarios, run checks, scoring and failure-mode detectors. Agent tools, compaction strategies and memory mechanisms (TK24) are the agent's plugins, because the agent is a separate solution other products use (AD1). A plugin of either kind declares its parameters (type, default, description), so ACE's UI shows them without changes. M1's single scenario is built as ACE's first plugin, so its contract is tried from the start.
- **Plugins stay behind their contract, decided by the owner on 2026-12-20:** a plugin reaches ACE, or the agent, only through its declared contract, so it can be sandboxed later (for example when students add their own). Until then ACE loads only the plugins the operator installed, and shows what each one declares.
- **How an intervention counts (TK23), decided by the owner on 2026-12-19:** a run someone stepped into isn't comparable with one nobody touched, so it's marked as assisted and never counts in the rankings. Its record keeps every intervention.
- **A score records how it was computed (TK27, TK28), decided by the owner on 2026-12-19:** each result records the checks, failure-mode detectors and scoring plugin that produced it, with their versions. Rankings compare only runs scored the same way. Each run keeps its raw evidence (the workspace, the check outputs, the transcript), so it can be scored again when a check or the scoring changes. A new check or scoring passes ACE's anti-gaming fixtures and positive control before it counts in a ranking (HD14).
- **How a tuned run counts (HD23), decided by the owner on 2026-12-20:** a run whose settings changed part-way mixes two setups, so, like an assisted run, it's marked as tuned and never counts in the rankings. Its record keeps every change and when it happened. Tuning finds the settings; a clean run with them is what gets ranked.
- **A run records everything that produced it (TK49),** from M1: every model, setting and version, and the context size ACE measured. It follows from the scoring rules above: a ranking can only compare like with like if each run says what it was.
- **ACE knows models, not hardware, decided by the owner on 2026-12-21 (TK1, TK26, DO17):** ACE runs against the models a server offers, real or virtual, and never reads a description of the hardware to plan a run, nor decides a placement or a split. What served a run, as the serving side describes it (DECK's profile with its workers and split, or a tinkerer's own words), is kept with the run as data: shown, exported and filtered on, never computed with. Cost comes from a price or power figure set for each model, or reported by DEALER (dealer-deck BC4), never from hardware specifications. Splits are compared as profiles whose placement DECK's server manager pinned ([dealer-deck#492](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/492)); DECK keeps choosing placements for everyone else. TK1 and DO17 were withdrawn; TK15, TK19, TK26, TK67, TK72, TK76, TK77, DO3, DO6 and DO11 were reworded.
- **Decided by the owner on 2026-12-20, from the personas:**
  - **Bringing your own agent (HD51):** its contract (task, workspace and model endpoint in, result out) is versioned from its first release, like the results API.
  - **Public rankings (MP13, MP14):** a public ranking counts only comparisons registered before they ran, or runs the hosted ACE made itself.
  - **A publication never changes:** re-scoring a published result's runs makes a new version; its link keeps the numbers as published, with a note.
  - **Load tests (DO15):** runs under deliberate load are labelled "under load" and compared only with each other, never with one-at-a-time runs (TK41, TK54).
  - **A planned model switch (DO7):** a switch set before the run starts is a setup of its own, not a tuned run, so it can be ranked.
  - **Not adopted as decisions:** local and private by default as a rule (TK79), ACE starting and stopping the model server (TK71), and deciding private scenarios in M1's model (MP11, DO14).
- **Decided by the owner on 2026-12-20, from the candidate-type agents:**
  - **Results about a machine need retail proof:** a result about a machine (one whose serving description names it) ranks only once owners confirm it on retail units with factory settings, or the hosted ACE runs it on a unit bought at retail. This closes a gap in the registered-comparison rule: a hand-picked sample with a raised power limit would otherwise rank.
  - **No paid rankings:** StrGm AI sells no ranking, badge or "certified" mark; a licence fee or a loaned unit buys nothing in the results, and is disclosed with them.
  - **Who counted the tokens:** each result records whether ACE counted its tokens at the endpoint or took them from a vendor's report; vendor-counted runs rank only with each other.
  - **Every run has an owner from its first record,** from M1, so sign-in and sharing in M3 need no migration of stored runs.
  - **Not a story:** running a vendor's agent on a person's flat-rate plan. The vendor's terms forbid intermediating plan credentials, and HD28 needs ACE to record every request.
- **Decided by the owner on 2026-12-20, adding the ACE developer (AD):**
  - **ACE's coding agent is a separate solution from M1 (AD1):** it has its own build, version and contract, and ACE uses
    it only through the contract it offers any agent. That contract's first release is therefore M1's, with ACE's own
    agent as its first user; running someone else's agent from their working copy (HD51) stays in M2.
  - **ACE's own agent on the same footing (HD2, HD51):** it gets nothing from ACE that an external agent doesn't (ACE's
    internals, held-out tests, check results mid-run), so its scores compare fairly with theirs. Its results are marked as
    StrGm AI's own, as the impartiality decisions above require of any vendor.
  - **Open, for M1's model:** where the agent lives: a repository of its own, or a build of its own in ACE's repository
    until its contract settles.
  - **A2A, from the owner's story:** the agent accepts A2A tasks from M2 (AD7), and ACE from M3 (AD8, HD55). A2A stays
    an adapter at the edge of each: AD1's own contract is designed in M1 so A2A's task lifecycle (submitted, working,
    completed, failed, canceled, input-required) maps onto it, and ACE's A2A interface is versioned from its first
    release, like the results API.
  - **The sandbox is a separate solution too, from the owner's story of 2026-12-21 (AD9, TK7):** the agent (AD1) and
    ACE's checks (AD5) both reach it through its own contract, so neither keeps a copy of it. Research on existing
    open-source sandboxes ([#752](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/752)) comes before any sandbox code, and decides whether ACE adopts one behind that
    contract, combines several, or builds its own. Where it lives is open, like the agent's, for M1's model.
- **The results API (TK25)** becomes a public contract once outside systems depend on it, so it's versioned from its first release. DECK is one of those systems (DO6, dealer-deck SM20).
- **Choosing a placement to compare (TK26), decided by the owner on 2026-12-19:** DECK decides placement itself (DEALER + DECK D270, dealer-deck SM10), so DEALER + DECK gets a story for it: dealer-deck SM21 lets a benchmarking client such as ACE ask DECK for a given placement, only with the server manager's permission, and its runs are labelled as benchmarks. DECK keeps choosing for everyone else. *(Changed by the owner on 2026-12-21: ACE no longer asks for a placement. DECK's server manager pins one in a profile, with its workers, their order and their links, while llama.cpp's memory fit still sets each worker's share ([dealer-deck#492](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/492)). How a client asks for that profile is left to a DEALER + DECK design round.)*

## Types considered

Ten candidate types were assessed on 2026-12-20, five of them by persona agents of their own. None of them became a fifth type; the fifth, the ACE developer (AD), was added by the owner the same day:
- **Folded in:** the hosted-model user into TK; the researcher into HD; quantisation publishers and fine-tuners into
  MP; automated clients into HD38 and HD53; scenario authors into HD43 and TK12; reviewers and publishers into TK; the
  self-hosting platform team widened DO.
- **Engineering productivity team, out until M3:** the leading candidate then, if a company agrees to pilot ACE on its
  own code and pay after the trial. Its needs left for then: task sets built from merged pull requests, a company's own
  prices, monthly cost estimates, results per repository, repositories too large to copy, team sign-in and roles, and
  reports for management.
- **Security reviewer, out until M3:** its cheap measures are TK81 to TK86 and HD4. Left for then: scenarios with planted
  instructions and clean twins as controls, upper bounds on rare harms, what-ifs for permission policies, sandbox
  controls compared as settings, and reports for an approval board.
- **Teacher, with M3's sign-in:** students' own runs on one shared ACE, a teacher's view of them, a fair share of the
  machine, assignment templates, students' own plugins, deleting a course's data; workers run as batch jobs on a cluster
  scheduler (Later).
- **Hardware vendor, not adopted:** its hardware details went into TK49, TK19, TK72 and TK77, and the impartiality
  decisions above apply to any vendor.

## Riskiest assumptions, to test first

Each gets a throwaway experiment before its milestone is modelled:
- **M1's scenario spreads mid-size local models out:** if it's too hard, every setup scores zero and the comparison says nothing; a ladder of levels (TK74) is the remedy.
- **Model servers report what they did:** the sampling values they applied, and how much of each prompt came from their cache (TK49, HD30), for llama.cpp, MLX-based servers and hosted endpoints.
- **A sandbox that works on macOS and Linux** keeps an agent inside it without breaking the tools a coding task needs: Docker, Gradle, a database (TK3, TK7). The research on existing sandboxes (AD9, [#752](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/752)) picks what this experiment tries.
- **A handful of repeated runs is enough** for a recommendation to be trusted (TK5, TK6).
- **A plan can be scored reliably,** by checks against what a good plan contains, by a judge model, or by how well one fixed implementer does with it (HD10, HD11, TK16).

## Not stories

- **Engineering, from the first PR:** CI that runs the tests, coverage gates and architecture rules ([#662](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/662), [#743](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/743)). Since 2026-12-20, the ACE developer's stories (AD1 to AD5) name the checks that matter most to them. The rest keep the stories true, so they aren't stories themselves.
- **Left out:** the StrGm AI landing page and its chat bot ([#514](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/514), [#448](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/448)), which are about the website rather than ACE. An assistant inside ACE's own UI is a story since 2026-12-21 (TK90 to TK92).
- **v0.x's open issues:** bug fixes stay with v0.x. Features are covered by the stories above, through their "From" column, and get closed once the stories are agreed.

## Three questions

- **Hardest decision:** what M1 needs to prove the concept. I put the sandbox (TK7) in M1. Agents run model-written commands on the user's own machine, and letting a model touch anything outside its sandbox fails open.
- **Alternatives rejected:**
  - starting from v0.x's issue list: it describes v0.x's code, not what each user needs;
  - a larger M1 with live views and custom tasks: it would delay the first result a tinkerer can act on.
- **Least confident:**
  - whether a model or inference provider's stories (MP) belong in M2 rather than M3. Their main need, a fully scored hosted run, looks close to TK2 and TK4;
  - whether the agent's contract settles early in M1 (AD1). While it keeps changing, each change lands in two builds, and a version of the agent has to be released before ACE can use it.
