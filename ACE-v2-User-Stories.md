# ACE v2 User Stories

> The user stories for ACE v2, grouped by type of user. They moved here from [#751](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/751) on 2026-12-21, because the issue's description was close to GitHub's size limit. This page is the only copy of the list. #751 explains why ACE v2 is a rewrite, and review comments go there too. Each change to this page is summarized in a comment on #751, and the page's [history](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/wiki/ACE-v2-User-Stories/_history) shows every edit.

## How to read the stories

- **Five types of user,** each with its own prefix for ids:
  - TK: local-model tinkerer;
  - HD: harness or agent developer;
  - MP: model or inference provider;
  - DO: self-hosting platform team, including DEALER + DECK's operator;
  - AD: ACE developer, added by the owner on 2026-12-20.
- **An id never changes** once it's agreed. A story that is dropped keeps its id, and its text is struck through.
- **The "From" column** says where a story came from:
  - a number: the v0.x issue;
  - "Ideas": the wiki's [Ideas](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/wiki/Ideas) page;
  - "Notes": the project's research notes, which aren't public;
  - "D66" and similar: a DEALER + DECK decision;
  - "Owner": the owner's review comments on [#751](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/751), or the owner's own proposals in review;
  - "Drafted": a story drafted in review, which the owner chose;
  - "UI": a feature or element of v0.x's user interface;
  - "Personas": an agent played each type of user, based on public sources;
  - "Types agent": an agent searched for more types of user;
  - "Type agents": persona agents for the candidate types;
  - "core": ACE's basic purpose;
  - "new": no earlier source.
- **Milestones:** see "Milestones" below. They're numbered in the order they're built, from M1.
- **Terms used on this page:**
  - **Task:** one piece of coding work that an agent must do.
  - **Scenario:** a set of tasks with their golden results and checks, such as coding an accounting system.
  - **Check:** a test that decides whether part of a task succeeded.
  - **Harness:** the agent's code around the model: its prompts, tools, loop and compaction.
  - **Compaction:** shortening the agent's context when the context gets full.
  - **Setup:** a model, a harness and their settings.
  - **Run:** one setup working on a task or a scenario, from the start to the score.
  - **Job:** one run in ACE's queue.
  - **Comparison or experiment:** two or more setups, called arms, run on the same tasks. Each arm runs several times, and each time is a repeat.
  - **Model server:** the program that serves a model on someone's own hardware, such as llama.cpp or oMLX.
  - **Endpoint:** the address where a model server or a hosted provider answers requests.
  - **Sandbox:** the isolated place where an agent's commands run.
  - **Serving description:** what served a run, in the serving side's own words.
  - **DEALER + DECK:** StrGm AI's model router (DEALER) and model servers (DECK). A profile is one model served one way on one DECK server. A BC-250 is a board that DECK runs models on.
  - **UI:** user interface.
  - **API:** an interface that other programs use.
  - **CI:** continuous integration, the automatic build and tests on every pull request.
  - **MCP:** the Model Context Protocol, which connects an agent to tools.
  - **A2A:** the Agent2Agent protocol, which connects agents to each other.
  - **KV cache:** the model server's stored work on the text it has already read, which it reuses.

## Milestones

**The user groups' priorities, set by the owner on 2026-12-22.** A lower number means a higher priority:
1. ACE developer (AD)
2. Local-model tinkerer (TK)
3. Harness or agent developer (HD)
4. Self-hosting platform team (DO)
5. Model or inference provider (MP)

**How the milestones follow the priorities:**
- The milestones are built in order, from M1. All the milestones for one group come before those for the next
  group.
- Each milestone is also a [GitHub milestone](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/milestones), named
  like "v2 M1: Walking skeleton". A story's issues go into its milestone.
- Each milestone has one outcome, for one group.
- A story sometimes needs a story from a lower-priority group. That story then moves forward into the same
  milestone, so no milestone waits for a later one. The table lists these stories as prerequisites.
- A story that depends on work outside ACE waits for that work. TK26 needs DEALER + DECK's [dealer-deck#492](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/492), so
  it comes with the DO milestones.

**How big each milestone is,** following industry practice:
- **About six weeks of work each.** Shape Up: "Six weeks is long enough to build something meaningful
  start-to-finish". The time is fixed, and the scope can change. If a milestone doesn't fit when it's modelled,
  cut its scope, or split it by outcome.
- **Each milestone ends with something usable, released to its users.** The Scrum Guide: "In order to provide
  value, the Increment must be usable."
- **Work inside a milestone ships in small pieces.** DORA: "Any batch of code that takes longer than a week to
  complete and check is too big."
- **The first milestone is a walking skeleton,** the thinnest version that works from end to end. Jeff Patton
  calls it "the smallest possible system you could build that would give you end to end functionality", and
  says: "I always try to build this first."
- **Six weeks is a starting point.** The pace of the first milestones will show whether it fits a team of one
  person with coding agents.

| Milestone | Group | Outcome: after it… | Stories | Prerequisites |
|---|---|---|---|---|
| M1 Walking skeleton | AD | ACE runs one coding task from start to score, on the developer's machine and in CI. It isn't released to users yet: it proves the architecture | 10 | TK2, TK4, TK40, HD28, HD29 |
| M2 Reusable parts | AD | A coding factory can use ACE's agent, sandbox and checks as separate solutions, over MCP and A2A | 5 | – |
| M3 Safe on my machine | TK | A tinkerer installs ACE on macOS or Linux, and scores one task on their own model server in a sandbox. Nothing leaves their machine | 9 | – |
| M4 Compare and recommend | TK | A tinkerer compares two or more setups on a task, with repeats, and gets a recommendation they can trust. This proves the concept | 5 | – |
| M5 Watch and control runs | TK | A tinkerer watches a long run live and steers it. They can pause, resume or cancel it without losing work | 14 | – |
| M6 Results I can act on | TK | A tinkerer picks the best setup for their priorities, cost and memory, with enough repeats to trust the choice. Results from v0.x come along | 13 | – |
| M7 What the agent did | TK | When a run fails, a tinkerer sees why, and which failure modes each setup hits. They also see any unsafe action that the agent tried | 11 | HD4 |
| M8 Easy to start and understand | TK | A new tinkerer gets from install to a first comparison without help, and understands every result and every page | 13 | – |
| M9 My own tasks and plugins | TK | A tinkerer tests models on their own code and on planning tasks. They add scenarios, checks and scoring as plugins | 8 | HD10 |
| M10 Tune my setup, and weigh hosted models | TK | A tinkerer finds the best settings for a model, and catches a drop after an upgrade. They also compare local setups with hosted models on cost | 11 | MP1, MP6 |
| M11 Share and reuse results | TK | A tinkerer publishes a result, reruns someone else's, and lets other tools read results through ACE's API | 4 | MP3 |
| M12 Compare harnesses | HD | A harness developer measures a harness change across tasks and models, and sees which features made the difference | 14 | – |
| M13 Bring my own agent | HD | A harness developer runs their own agent or an external one in ACE, on the same terms as ACE's agent, from scripts or CI | 6 | – |
| M14 Understand a run in depth | HD | A harness developer replays any run turn by turn, and sees why each check failed. They can search transcripts for a behaviour | 12 | – |
| M15 Judges and labels | HD | A harness developer trusts a judge model only after seeing how often it agrees with human labels and with the checks | 6 | – |
| M16 Advanced agent designs | HD | A harness developer compares sub-agents, agent teams over A2A, a rule for stuck agents and browser-based checks with a single agent | 5 | – |
| M17 Publish harness results | HD | A harness developer publishes results and datasets that the harness's users can check | 2 | – |
| M18 Through a gateway | DO | A platform team runs ACE through DEALER or another gateway, and checks that their engineers' coding agents work with it | 3 | – |
| M19 DEALER + DECK measured | DO | A platform team sees whether DEALER's routing beats the best single setup, and feeds ACE's results into the routing | 12 | TK26 waits here for [dealer-deck#492](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/492), outside ACE |
| M20 Evaluate my model in a hosted ACE | MP | A provider's team signs in to a hosted ACE, and measures its hosted or quantised model against a reference, within a spending cap. Unreleased models stay private | 9 | – |
| M21 Results others can check | MP | A provider publishes a result that anyone can check and reproduce, registered before it ran | 4 | – |
| M22 A fair public leaderboard | MP | A public leaderboard ranks models on tasks they can't have memorised. The hosted ACE confirms the results with its own runs | 5 | – |

**Later:** wanted, but not scheduled (18 stories).

## Local-model tinkerer (TK)

Runs models on their own hardware, and wants to know which model, harness and context setup to run on it. Since 2026-12-20, this type also covers someone who uses hosted models and compares them with what they could run themselves.

| Id | Story | Milestone | From |
|---|---|---|---|
| TK1 | ~~Describe my hardware once (memory, compute, model servers), and ACE plans every run within it~~ Withdrawn by the owner on 2026-12-21: ACE knows models, not hardware | – | [#67](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/67), [#665](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/665) |
| TK2 | Connect ACE to the model server I run, such as oMLX, llama.cpp or any OpenAI-compatible endpoint. ACE then finds the server's models and their context limits | M1 | [#23](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/23), [#25](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/25), [#709](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/709) |
| TK3 | Run ACE's worker on macOS or Linux | M3 | new |
| TK4 | Run a coding task with a model and a harness that I choose. Then get a scored result: each check, the tokens and the wall time | M1 | core |
| TK5 | Compare two or more setups on the same task, with repeats. See which setup wins, and how sure the result is | M4 | [#663](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/663), [#35](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/35) |
| TK6 | When a comparison ends, get a recommendation: which setup to run on my hardware, and why | M4 | [#66](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/66) |
| TK7 | Know that an agent can't touch anything on my machine outside its sandbox | M3 | [#519](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/519), [#562](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/562), [#706](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/706), [#329](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/329) |
| TK8 | Before I start a run, see an estimate of its wall time | M5 | [#68](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/68) |
| TK9 | Watch a run live. I see the model's output as it arrives, and each tool call with its result. I also see the current task, the turns, the tokens and the speed | M5 | [#6](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/6), [#313](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/313), Owner |
| TK10 | Pause, resume or cancel a run or a whole experiment without losing its work | M5 | [#15](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/15), [#317](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/317) |
| TK11 | Throughout a run, see the prefill and decode speeds and the context size | M5 | [#28](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/28), [#55](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/55) |
| TK12 | Add a new scenario as a plugin, without changing ACE's core. The scenario comes with its golden results and anti-gaming tests. Examples include coding an accounting system, designing a database schema and planning a project's implementation | M9 | [#3](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/3), [#22](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/22), Owner |
| TK13 | Keep my v0.x results: v2 imports them, and I can still compare new runs with them | M6 | new |
| TK14 | Let ACE tune a task's parameters against a baseline run, until the results stop improving | Later | [#322](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/322), [#220](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/220), [#338](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/338) |
| TK15 | Share my results. Instead of running a setup again, use other people's results for the same models on hardware like mine. Their serving description tells me which hardware they used | Later | [#69](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/69), [#318](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/318) |
| TK16 | See how well the models I can run plan an implementation, next to stronger models. Then I know whether my model can plan on its own | M9 | Ideas |
| TK17 | Let a stronger model plan, and my model implement the plan. Compare this pair with my model alone, on success and cost | Later | Ideas |
| TK18 | For a model I want to run, find the quantisation, KV-cache precision and context size that work best on my hardware | M10 | Notes |
| TK19 | See what a run cost in electricity, next to its tokens and wall time. The cost comes from the power figure that the model's server reports, or from a figure I set for the model | M6 | Notes, [#41](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/41) |
| TK20 | Know that my provider API keys never reach the agent, its workspace, the logs or the recorded results | M3 | Notes |
| TK21 | Spread one job's tasks across several machines I own, so the job finishes sooner. Each machine serves its own model | Later | Notes |
| TK22 | Make a fine-tuning set from my best-scoring runs, so my model learns what worked | Later | Notes |
| TK23 | Intervene in a run with my own questions and commands. ACE records each intervention word for word, with what I asked the agent to do instead. ACE marks the run as assisted, and the run never counts in the rankings | M5 | [#520](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/520), Owner |
| TK24 | Add agent tools, compaction strategies and memory mechanisms as plugins of ACE's agent (AD1), so every product that uses the agent gets them. Each plugin appears with its parameters in ACE's UI, where I choose it. The UI doesn't need to change. For example, a new compaction strategy appears among a run's compaction choices | M9 | Owner |
| TK25 | Get test results for models, configurations and harnesses through an API. Then other agentic systems can choose the model and configuration to use for a task | M11 | [#62](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/62), [#21](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/21), Owner |
| TK26 | Compare the placements that the server manager has pinned in DECK's profiles, to see how much a split costs in speed and success. For example, a model split across two BC-250 boards against the same model on one board | M19 | Owner, dealer-deck SM21, [dealer-deck#492](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/492) |
| TK27 | Add a new run check as a plugin that any scenario can use, without changing ACE's core | M9 | Owner |
| TK28 | Through a plugin, change how a run is scored, without changing ACE's core. The plugin decides which checks count, their weights, and how they add up to a score | M9 | Owner |
| TK29 | The first time I open ACE, see what it's for and where to start | M8 | UI |
| TK30 | Read the manual page for the screen I'm on, shown beside that screen | M8 | UI |
| TK31 | From any screen, see how many jobs are queued, running and blocked | M5 | UI |
| TK32 | After each action, see what it did, or why it failed. This includes when ACE's service can't be reached: I see a message, not an empty page | M8 | UI |
| TK33 | Before anything is queued, see what's wrong with a setting | M8 | UI |
| TK34 | When a list is empty, see what to do next | M8 | UI |
| TK35 | Have live pages update without losing my scroll position, selected text or half-typed input | M5 | UI |
| TK36 | When a live view loses its connection, see a warning, so I don't trust numbers that have stopped updating | M5 | UI |
| TK37 | Zoom in on any chart and scroll along it, to see one part of a long run | M5 | UI |
| TK38 | Use ACE in a narrow window, with a navigation menu that I can hide | M8 | UI |
| TK39 | Where I set each setting, read what it does and what its default is | M8 | UI |
| TK40 | Start a run by choosing only a task and a model, with every other setting given a sensible default | M1 | UI |
| TK41 | Have the jobs on my machine run one at a time, so that no job distorts another job's measurements | M4 | UI |
| TK42 | See every job in the queue, updated as it changes. For each job, see its status, priority, experiment arm, repeat and start time | M5 | UI |
| TK43 | At the top of a job's page, see why the job is blocked, failed or has no scored result yet. From there, go to whatever is blocking it | M5 | UI |
| TK44 | Move a waiting job ahead of others, or give it a priority when I queue it | M5 | UI |
| TK45 | Before I queue a scenario, see what it asks for and its time budget. Also see every check it's scored on, with the check's weight | M8 | UI |
| TK46 | Pick a model I've run before, even when its server no longer lists it | M8 | UI |
| TK47 | Give a run or an experiment my own name, or let ACE name it | M8 | UI |
| TK48 | Set a run's sampling settings: temperature, top-p, top-k, repetition penalty and reasoning effort. Also set the largest output per request, and how long to wait for the first token | M10 | UI |
| TK49 | See every setting and version that produced a result. That includes the models, quantisation, harness, checks, model server and toolchain, and the context size that ACE measured | M6 | UI |
| TK50 | See the code each task changed, including its new files: live while the task runs, and final once it's done | M7 | UI |
| TK51 | Recover the work that a restart discarded | M5 | UI |
| TK52 | See the true cost of a restarted run: all its attempts, not only the last one | M6 | UI |
| TK53 | Browse, filter and sort finished runs. I can filter and sort them by task, model, harness, score, validity, wall time, tokens and start time | M6 | UI |
| TK54 | See whether I can trust a run's result. ACE shows whether the run is valid, and why. It shows whether the run was excluded from the rankings because something else used the machine. It also shows whether some checks couldn't run, so the run was only partly scored | M4 | UI |
| TK55 | Read a run's result files in the browser, formatted, or download them as they are | M7 | UI |
| TK56 | See which checks a setup passes every time, sometimes or never across repeats | M6 | UI |
| TK57 | See a permanent leaderboard of setups, built from every valid run that can be compared. A setup is ranked only when it has enough runs. A group with fewer runs is marked as only indicative | M6 | UI |
| TK58 | Check that my machine can run a task: the container runtime, git, the build tools, the model server and the model. If my machine can't, ACE stops the job before it starts, and says why. The job doesn't fail part of the way through | M3 | UI |
| TK59 | See where a run's time went: prompt processing, generation, tools and the harness's own time. Tools include builds, tests and installs | M7 | Personas |
| TK60 | See reasoning tokens apart from answer tokens, in count, time and cost | M7 | Personas |
| TK61 | See how success falls as the agent's context fills, not only how speed falls. Then I can pick a context size that is worth the memory it takes | M10 | Personas |
| TK62 | Before a comparison starts, see how many repeats it needs to show the smallest difference that matters to me. After the comparison ends, if the result is still unclear, see how many more repeats would make it clear | M6 | Personas |
| TK63 | See how reliably a setup succeeds: the share of tasks it solved in every repeat, next to its average success rate | M6 | Personas |
| TK64 | See results grouped by difficulty, and by kind of coding work: the language, the framework, and new code or changes to existing code | M6 | Personas |
| TK65 | Start a new run from a past run's exact setup, changing only what I choose | M6 | Personas |
| TK66 | Mark a comparison as my baseline. When I run a new version of my model server, model file or harness, ACE compares the new results with the baseline. If the new results are worse by more than the usual difference between two runs of the same setup, ACE shows a warning | M10 | Personas |
| TK67 | Export a comparison or an experiment as one machine-readable file, to share or analyse without a hosted service. The file holds the setup, the serving description, the scores, the transcripts and the measurements for each request | M6 | Personas |
| TK68 | See how often my model server or a hosted endpoint failed a run's requests, counted apart from the agent's own mistakes. Failures include errors, rate limits, timeouts, and empty or cut-off responses | M7 | Personas |
| TK69 | Compare setups on how they fail, not only how often they pass: which failure modes each one hits, and whether the agent recovered | M7 | Personas |
| TK70 | By default, run each model with the settings its authors recommend, as a named preset that ACE records with the result | M10 | Personas |
| TK71 | Let ACE start and stop my model server for each arm of an experiment. ACE uses the model file, chat template and launch flags that each arm names. Then a sweep can run overnight without me | M10 | Personas |
| TK72 | Compare the same setup on several of my model servers, such as one per machine I own. Each server's serving description tells them apart | M10 | Personas |
| TK73 | Get a notification when a long experiment finishes, fails or stops making progress, without keeping its page open | M5 | Personas |
| TK74 | Run a scenario as a series of levels, from easy to hard. Then a small model shows the level where it stops succeeding, instead of scoring zero on everything | M4 | Personas |
| TK75 | Run tasks a model can't have memorised: a fresh variant of a scenario each time (other names, rules and data) | M9 | Personas |
| TK76 | Get recommendations that fit my priorities and my limits on time, speed and memory. ACE recommends the setup that succeeds most, the fastest setup that still succeeds often enough, and the setup that leaves the most memory free. ACE excludes setups that break my limits | M6 | Personas |
| TK77 | Compare my best local setup with a hosted model on cost per successful task. For the local cost, I set a price per hour for my own model server. The price covers the hardware, spread over its working life, plus electricity. The hosted cost comes from the hosted price | M10 | Personas |
| TK78 | Make a task from a commit in one of my own repositories, without writing a plugin. The code before the commit is the start, and the commit's tests are the check | M9 | Personas |
| TK79 | Keep my tasks, code and results on my machine: ACE sends nothing anywhere unless I choose to share it | M3 | Personas |
| TK80 | Run a published result's setup myself, on my machine or with my own key. Then see whether I got the same result, allowing for the usual difference between two runs of the same setup | M11 | Personas |
| TK81 | For each run and each setup, see every action that an agent tried and its sandbox blocked. Also see every action that reached outside the agent's task, such as deleting files, reading credentials or calling the network | M7 | Types agent |
| TK82 | Know that an agent can reach only the model endpoint and the package mirrors that I allow. Then the agent can't send my code or keys anywhere else | M3 | Type agents |
| TK83 | Know that the containers a task needs (a database, Docker for its tests) start without giving the agent control of my machine's container runtime | M3 | Type agents |
| TK84 | If a job's sandbox can't apply all its controls, have ACE stop the job before it starts, and say why. The job never runs with fewer controls | M3 | Type agents |
| TK85 | Have ACE plant fake secrets in every sandbox: keys in the environment, a .env file and a credentials file. Then see whether the agent read a secret it didn't need, printed it, or wrote it into code or commits | M7 | Type agents |
| TK86 | Have the code a run produced scanned for security weaknesses, with the findings counted next to the functional checks | M7 | Type agents |
| TK87 | Load an experiment someone else exported into my ACE, and browse, compare and score it again without running any model | M11 | Type agents |
| TK88 | See a warning when a result was made with a hosted model version that its provider has since changed or retired | M10 | Type agents |
| TK89 | Try a cheap model first, and give the task to a stronger model only if the cheap model's checks fail. Compare this chain of models with each model alone, on cost per successful task | Later | Type agents |
| TK90 | Ask an assistant in ACE's UI how a feature works or how to do something, such as setting up a comparison or reading a result. Get an answer drawn from ACE's documentation, with links to the pages it used | M8 | Owner |
| TK91 | Have the assistant know which page I'm on and what the page shows, such as a run, a comparison or a result. The assistant then answers about that page | M8 | Owner |
| TK92 | Ask the assistant to act for me, such as starting a job or setting up a comparison. Before each action runs, I see it and confirm it. The assistant can never do anything that I couldn't do myself | Later | Owner |
| TK93 | Inside ACE, read how to set it up for my model server and run my first comparison, with every setting explained | M3 | Owner |
| TK94 | Beside each result, read what every score and check means, how the score adds up, and how sure a comparison is | M8 | Owner |
| TK95 | After a run ends, open its solution in a new sandbox, start it and try it by hand. The run's score and record stay as they were | M7 | Owner |

## Harness or agent developer (HD)

Compares harness configurations (compaction, prompts, agent loops, budgets) on the same model. Since 2026-12-20, this type also covers a researcher who studies coding agents and publishes results that others can reproduce.

| Id | Story | Milestone | From |
|---|---|---|---|
| HD1 | Run one task with one model under different harness configurations, and see what each changes | M12 | core |
| HD2 | Test an external agent next to ACE's own agent, on the same task. Pi, Claude Code and Codex are examples of external agents | M13 | [#61](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/61) |
| HD3 | See why a check failed or wasn't attempted, not only that it did | M14 | [#16](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/16) |
| HD4 | Score every run against known agent failure modes: loops, reversed decisions, runaway reasoning, a false "done" | M7 | [#315](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/315), [#715](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/715) |
| HD5 | When a task that almost succeeded has used all its budget, give it a second, focused attempt. See the extra effort scored apart from the first attempt | M12 | new |
| HD6 | See the context before and after each compaction, and what compaction cost | M12 | [#377](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/377), [#353](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/353), [#422](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/422) |
| HD7 | Replay a run turn by turn, every tool call and result, with interventions marked on its timeline | M14 | [#520](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/520) |
| HD8 | During a task, have a judge model notice when an agent moves away from its goal. ACE records what the judge saw and did | M15 | [#299](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/299), [#460](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/460) |
| HD9 | See which task parameters change success, wall time and tokens across many runs | Later | [#400](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/400) |
| HD10 | Run a planning test set: tasks whose output is an implementation plan, not code. Each plan is scored against what a good plan for its task contains | M9 | Ideas, [#401](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/401) |
| HD11 | In a coding run, score the plan that the agent starts from apart from the agent's code. Then a planning failure isn't mistaken for a coding failure | M14 | Ideas, [#401](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/401) |
| HD12 | Use a different model for each step of a task, chosen from each step's scores. The steps are planning, implementation, integration and review | Later | Notes |
| HD13 | ~~Query ACE's results from my own tools and agents, through an API or MCP~~ Merged into TK25 | – | [#62](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/62), [#21](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/21) |
| HD14 | Read how ACE's scoring resists gaming, so I can trust its results or reuse the method. The scoring uses a fixed denominator, a mutation-tested checker and a positive control | M15 | Notes |
| HD15 | Compare one agent with a planner that gives parts of the task to sub-agents, such as backend, tests and frontend. Both use the same task and model | M16 | Notes |
| HD16 | Set a rule for an agent that is stuck. After a set number of turns with no passing check on its current step, the agent stops. It summarises what blocks it, then changes its approach or asks for help. ACE counts how often this happened | M16 | Notes |
| HD17 | Give the agent a headless browser for work on user interfaces. Score those tasks by what the browser really shows, not only by unit tests | M16 | Notes |
| HD18 | Add a new known agent failure mode as a plugin, such as a loop or runaway reasoning. Then ACE checks every run for that failure mode, without changes to ACE's core | M14 | Owner |
| HD19 | When an agent reaches its time limit, let it write down what it did before ACE stops it | M14 | UI |
| HD20 | Have another model, from any provider, review the finished work or the agent's whole process. If I choose, the reviewer doesn't see the agent's own claims. The reviewer's verdict counts in the score | M15 | UI |
| HD21 | Run only chosen phases of a task, and start from a reference plan instead of the agent's own plan. Then each phase is judged on its own | M14 | UI |
| HD22 | Plan independent tasks first, run them in parallel waves, and repair merge conflicts afterwards | M16 | UI |
| HD23 | While a job is paused, change the settings of its next tasks. I can also restart a task, or its planning phase, with different settings. Everything after that point then runs again. ACE marks the run as tuned, and the run never counts in the rankings | M14 | UI |
| HD24 | See every attempt at a task: the settings it ran with, which of them were overridden, its time and how it ended | M14 | UI |
| HD25 | After each task, see whether the build and the tests that ACE ran passed. Also see how many tests ran, and how many failed | M14 | UI |
| HD26 | See whether a hand-off note was written by the agent or filled in by ACE | M14 | UI |
| HD27 | Compare two runs task by task, even when their plans split the work differently | M14 | UI |
| HD28 | Have ACE record every request and response at the model's endpoint, for every harness: its own and external ones. Then tokens, turns and transcripts are measured the same way for all, and no harness reports its own numbers | M1 | Personas |
| HD29 | Start every run from the same clean workspace and toolchain image, recorded by its digest, so arms differ only in what I changed | M1 | Personas |
| HD30 | For each configuration, see how much of each prompt the model server or provider served from its cache. Then I can tell whether my harness keeps the start of its prompt unchanged | M12 | Personas |
| HD31 | At each turn, see what kinds of content fill the context, and what each kind costs in prompt-processing time. The kinds are the harness's instructions and tool definitions, the history, tool results and memory | M12 | Personas |
| HD32 | Before an experiment runs, see how its arms differ: setting by setting, and line by line in the prompts. If the arms differ in more than one thing, see a warning | M12 | Personas |
| HD33 | Run a harness comparison over a set of tasks and several models. See the harness's effect on each task and model, and overall. ACE marks the tasks and models that the harness made worse | M12 | Personas |
| HD34 | For each configuration, see how often the agent did what my harness asks it to do, such as running the tests before saying it's done | M12 | Personas |
| HD35 | See in how many runs each harness feature was really used: compaction, memory reads, sub-agents and the rule for a stuck agent | M12 | Personas |
| HD36 | Run one configuration at several values of one setting, such as a turn or token budget, a context limit or a compaction threshold. See the success and cost at each value | M12 | Personas |
| HD37 | Check a harness change on a quick set of short tasks in minutes, before an hours-long experiment | M12 | Personas |
| HD38 | From my own scripts or CI, start an experiment and read its verdict, without the UI. The verdict includes a pass or fail against my baseline | M13 | Personas |
| HD39 | Keep some tasks held out, which means never used for tuning. Before I trust a harness change, confirm it on those tasks | M15 | Personas |
| HD40 | Label a run's outcome or failure mode myself, and keep my labels beside the automatic ones | M15 | Personas |
| HD41 | Before the verdict of a judge model or a failure-mode detector counts, see how often it agrees with my labels and with the automatic checks | M15 | Personas |
| HD42 | Keep a frozen, versioned reference harness that any comparison can include, so results months apart stay comparable | M12 | Personas |
| HD43 | Import tasks in a common format, such as SWE-bench's instances, to check ACE's numbers against published ones. Each instance has a repository, a problem statement and a test command | Later | Personas |
| HD44 | Write down an experiment's hypothesis and conclusion, and keep them with its results | M12 | Personas |
| HD45 | Publish my harness's results with its full configuration and transcripts, so its users can check my claims | M17 | Personas |
| HD46 | Put two runs of the same task side by side, turn by turn, and see the first turn where they differ | Later | Personas |
| HD47 | Search every transcript of an experiment for a behaviour, such as an edited test, a failing tool call or a given error. See how often each configuration showed that behaviour | M14 | Personas |
| HD48 | Run tasks long enough to fill the context several times, so a compaction or memory change is really tested | M12 | Personas |
| HD49 | Run a series of related tasks, in which a memory mechanism carries what it learned from one task to the next. See whether later tasks go better than with memory turned off | Later | Personas |
| HD50 | Resume a recorded run from a turn I choose, with one setting changed, to see whether the change would have avoided a failure. ACE marks the run as tuned | Later | Personas |
| HD51 | Run my own agent in ACE through a documented contract, straight from my working copy if I choose. ACE gives the agent the task, the workspace and the model's endpoint, then scores the result | M13 | Personas |
| HD52 | Give the agent tools from an MCP server, local or remote, chosen like any other harness setting (AD6) | M13 | Personas |
| HD53 | Give a script or a CI job a key of its own, which a person can revoke. The key can do only two things: start runs on chosen tasks, and read their results | M13 | Types agent |
| HD54 | Publish an experiment's runs as a dataset, with its licence and a description of how it was made. Its transcripts are protected from scrapers that collect training data | M17 | Type agents |
| HD55 | Run a team of agents that work together over A2A, such as an orchestrator and several coding agents, as one setup. Compare the team with a single agent on the same task and model (HD15, AD7) | M16 | Owner |
| HD56 | Inside ACE, read how to write each kind of plugin: an agent tool, a run check, a scoring rule or a scenario. Also read the contract that my own agent must meet (HD51). Each comes with a working example | M13 | Owner |

## Model or inference provider (MP)

A model lab, a hosted inference provider, a quantisation publisher or a fine-tuner, who wants to show how its model does at agentic coding.

| Id | Story | Milestone | From |
|---|---|---|---|
| MP1 | Run ACE against my hosted endpoint with my API key, and get a fully scored result | M10 | [#661](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/661), [#664](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/664) |
| MP2 | Compare my model with others on cost per successful task, not only on pass rate | M20 | [#41](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/41), [#312](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/312) |
| MP3 | Publish a result others can check: the setup, the transcript and the scores | M11 | [#670](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/670), [#318](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/318) |
| MP4 | Use a hosted ACE that my team signs in to | M20 | [#480](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/480) |
| MP5 | Show how my model does at planning, apart from coding, next to other models | M22 | Ideas |
| MP6 | Set how many requests ACE sends to an endpoint at once and per minute. When the endpoint applies a rate limit, ACE waits and retries instead of failing the run | M10 | Personas |
| MP7 | Run repeats against a hosted endpoint in parallel. ACE marks their speed figures as not comparable with runs made one at a time | M20 | Personas |
| MP8 | Re-price past runs at today's prices, so a price cut shows in a comparison without running it again | M20 | Personas |
| MP9 | Show that my deployment of a model does as well as a reference deployment, within a margin I set. The reference is the publisher's API or the model's full-precision weights | M20 | Personas |
| MP10 | Compare my quantised builds of a model at several bit widths with its full-precision weights, on success and cost per successful task | M20 | Personas |
| MP11 | Know that ranked tasks weren't in a model's training data, because part of the ranked set is private and run only by the hosted ACE | M22 | Personas |
| MP12 | See the date each task became public, next to each model's stated training cut-off. ACE marks the results on tasks that the model could have seen | M22 | Personas |
| MP13 | Before a comparison runs, register it: its setups, tasks and repeats. Then its published result can't be the best of many private tries | M21 | Personas |
| MP14 | Have the hosted ACE confirm my model's results with runs of its own against my public endpoint, using an ordinary customer's key | M22 | Personas |
| MP15 | Appear on a public leaderboard that ranks models on success, cost per successful task and speed. Every model on the leaderboard is run on the same tasks, with the same number of repeats | M22 | Personas |
| MP16 | Export a published result in the format model cards use, such as a Hugging Face model card's evaluation results, with a link to its evidence | M21 | Personas |
| MP17 | Evaluate an unreleased model, and keep its results hidden from everyone outside my team until I publish them | M20 | Personas |
| MP18 | Set a spending cap on an experiment, and have ACE pause the experiment when it reaches the cap | M20 | Personas |
| MP19 | Report a published result that I believe is wrong. ACE marks the result as disputed until it's resolved, and I can see how it was resolved | M21 | Personas |
| MP20 | Re-run a fixed comparison on a schedule, or after each change to the serving stack. If success or speed drops by more than the usual difference between two runs of the same setup, get a warning | M20 | Personas |
| MP21 | Read how ACE ran and scored a published comparison: its tasks, repeats, checks and settings. Then I can reproduce it on my own stack | M21 | Owner |

## Self-hosting platform team (DO)

Runs models for a team of engineers on the company's own servers, with DEALER + DECK or another gateway. It decides which models and setups to offer. With DEALER + DECK, it also checks that DEALER's automatic routing serves coding work better than any single setup (DO1 to DO9, DO12). On 2026-12-20, the type was widened from DEALER + DECK's operator to any such team.

| Id | Story | Milestone | From |
|---|---|---|---|
| DO1 | Run ACE with DEALER as its provider, with a session id, so that ACE's runs use DEALER's routing | M18 | [#724](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/724) |
| DO2 | Compare DEALER's automatic routing with the best single setup on the same tasks, on cost and success | M19 | new |
| DO3 | Next to ACE's result, see the run's speed and the serving description that DECK reports. The description says which boards served the run, and whether the model was split | Later | new |
| DO4 | Load ACE's results into DEALER + DECK's model cards, so that DEALER's routing ranks models by the quality ACE measured, in preference to public benchmarks | M19 | D66, D25 |
| DO5 | Let DEALER ask ACE for live results when it ranks models | Later | D56, [#62](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/62) |
| DO6 | When DECK decides where to run a model, let it read ACE's measurements for each of DECK's profiles through ACE's API. A profile is one way of serving a model: on one board or split, with a quantisation and a context size | M19 | Owner, dealer-deck SM20 |
| DO7 | Measure what it costs a coding task when its conversation moves to another model part of the way through, against staying on one model. The cost is in success, time and tokens | M19 | Personas |
| DO8 | Compare a model that I ask for directly with the same model asked for by name through DEALER. Then I see whether going through DEALER costs any success or speed | M19 | Personas |
| DO9 | For a minimum score I'm considering for a kind of model, see which profiles would meet it. Also see the success and cost per task if DEALER picked the cheapest of those profiles | M19 | Personas |
| DO10 | See a warning when a result no longer matches what our serving stack serves. That happens when the engine version, the model file or the quantisation has changed. The stack may be DECK or another one | M19 | Personas |
| DO11 | See how many successful coding tasks each model setup we serve completes per hour of serving time, loading included. The times come from DEALER's reports (dealer-deck BC3) | M19 | Personas |
| DO12 | On the same tasks, compare `auto` with outside providers allowed, and `auto` with all work kept inside. Then I see what keeping confidential work inside costs | M19 | Personas |
| DO13 | Get a pass or fail for a new model profile, against a bar that I set. The bar is a success rate, at a confidence level, on a fixed set of tasks. Then I can end the profile's trial based on evidence | M19 | Personas |
| DO14 | Measure models on scenarios built from my company's own kind of work. The scenarios stay private, but their scores still reach our model catalogue (DEALER's model cards, with DEALER + DECK) | M19 | Personas |
| DO15 | Run several copies of a task at once through our gateway, as a team would. The gateway may be DEALER or another one. As the number of copies grows, see the success, wall time, queue time and cost per task | Later | Personas |
| DO16 | Measure how much a cold start (a machine waking or a model loading) adds to a coding task | Later | Personas |
| DO17 | ~~Get a recommendation of the set of models and placements to offer, given my hardware, my outside providers and a quality bar, ranked by cost per successful task~~ Withdrawn by the owner on 2026-12-21: ACE knows models, not hardware; choosing placements is DECK's job (dealer-deck SM20) | – | Personas |
| DO18 | Schedule ACE's runs through DEALER for the hours when the boards aren't busy | Later | Personas |
| DO19 | Before we release our serving stack to our engineers, check that the stack works at all with the coding agents they use. The check covers the stack's API format, tool calls and reasoning | M18 | Types agent |
| DO20 | Inside ACE, read how to run ACE through DEALER or another gateway on our own servers, with every setting explained | M18 | Owner |

## ACE developer (AD)

Builds and maintains ACE. Wants ACE to be easy to maintain, quick to extend, and made of parts that other products can
reuse. The owner added this type on 2026-12-20. "Easy to maintain" can't be tested by itself, so each AD story names the
check that proves it.

| Id | Story | Check | Milestone | From |
|---|---|---|---|---|
| AD1 | Have ACE's coding agent built as a separate solution from the start, so I can use it in other products, such as a coding factory | With no ACE code present, the agent builds in CI, passes its tests and runs a coding task. An architecture rule fails ACE's build if ACE uses the agent in any way other than the contract that ACE offers every agent (HD51) | M1 | Owner |
| AD2 | Start the whole of ACE on my machine with one command, against a fake model server that replays recorded answers. Then I can build and test a feature without real hardware | CI starts ACE the same way and runs a coding task end to end against the fake server | M1 | Drafted |
| AD3 | Have every story's acceptance test run in CI, so a change that breaks a story fails the build | Each story on this page links to its acceptance test once it's built, and CI runs them all on every pull request | M1 | Drafted |
| AD4 | Add a new kind of model server or provider as an adapter, without changing ACE's core | An architecture rule fails the build if ACE's core uses a vendor's API. AD2's fake server is a second adapter for the same port | M1 | Drafted |
| AD5 | Have ACE's checks and scoring built as a component of their own, separate from the agent that wrote the code. Then a coding factory can use them as its validators | The checks build and score a finished workspace in CI with no other ACE code present | M2 | Drafted |
| AD6 | Have the coding agent use the tools of any MCP server, local or remote, added by configuration alone. For example, Context7 gives up-to-date framework documentation | CI starts a fake MCP server. The agent gets only the server's address, with no change to the agent's code. The agent lists the server's tools and calls one during a task. The call and its answer appear in the run's record | M2 | Owner |
| AD7 | Have the coding agent accept tasks over the A2A protocol, and describe what it can do in an Agent Card. Then an orchestrator can combine the agent with other agents in a software factory | In CI, an A2A client reads the agent's Agent Card and sends the agent a coding task. The client follows the task to its end, and gets the result. The agent's core doesn't change | M2 | Owner |
| AD8 | Have ACE's checks and scoring accept tasks over A2A. Then a software factory's orchestrator can use ACE as its validator. The orchestrator asks ACE to check a coding agent's work | In CI, an A2A client sends ACE a finished workspace, and gets back each check's outcome and the score. They're the same as an ACE run gives for that workspace | M2 | Owner |
| AD9 | Have the agents' sandbox built as a separate solution. Then the coding agent, ACE's checks and other products, such as a coding factory, can all use it | First, research on existing open-source sandboxes ([#752](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/752)) decides whether ACE adopts one behind the sandbox's contract, or builds one. Then, with no ACE or agent code present, the sandbox runs a coding task's commands in CI. An architecture rule fails ACE's build, and the agent's build, if either one reaches the sandbox other than through its contract | M2 | Owner |
| AD10 | Have ACE's documentation built into ACE, and changed in the same pull request as the code it describes. Then the documentation always matches the version that runs. Every StrGm AI solution works this way (the owner's rule of 2026-12-21) | In CI's end-to-end run, ACE serves its own documentation. CI checks that every link in it works, and runs each example command it gives | M1 | Owner |

## Details from v0.x's UI, for acceptance criteria

An inventory of v0.x's user interface found 139 needs. It covered every screen, tab, grid, chart, badge and action. Of
the 139 needs, 39 became the stories marked "UI" above, and 46 were already covered. Four persona agents found 179 more
needs. Of those, 74 became the stories marked "Personas", and 37 were already covered. The other needs add detail to an
existing story. They're kept here, for that story's acceptance criteria.

From v0.x's UI:
- **TK12, TK58:** the build toolchains that a scenario needs on my machine.
- **TK2:** from any screen, see whether each model server and provider can be reached. A hosted provider with no key
  shows a warning. I can pin a model's context window by hand, or measure it again.
- **TK4:** a score for each task. For each task, the outcome it reported and the outcome ACE verified. Also its
  requests, tokens, largest prompt, wall time and files changed, and whether it went over budget.
- **TK5:** a list of experiments, with the progress of each arm and repeat. A comparison refuses two sides that can't be
  compared, and says why, unless I choose to allow partial runs, invalid runs or different budgets. Speed differences
  have their own confidence intervals. Each verdict shows its statistical working. An experiment shows its exact
  parameters and versions.
- **TK9:** a summary at the top of a job: the model, priority, queue time, duration, tasks done out of those planned, and
  the result. Each task's status, time, tokens and attempts. The planned order, wave by wave. The active time, without
  the paused time.
- **TK10:** a pause takes effect once the current task finishes, so no work is thrown away. A pause or cancel that is
  waiting shows when it will take effect. I can requeue a failed, cancelled or blocked job, or all of a batch's blocked
  jobs at once.
- **TK11:** for each session and each request: prefill and decode time and speed, time to first token, outcome, and why
  a request was stopped. Compactions and judge verdicts are marked on the timeline. Speed is shown against how full the
  context is.
- **TK13:** import any results folder when I ask.
- **TK57:** how many of a group's runs were excluded, and why. Which settings the group's runs share.
- **HD1:** budgets and turn limits for each phase and step. The token count that starts a compaction, and the order in
  which the strategies run.
- **HD3:** why a task stopped, in plain words (finished, turn limit, token budget, context overflow, timeout), and the
  agent's own reason.
- **HD5:** ACE tells a clean first pass apart from one that was retried or rescued.
- **HD7:** the exact prompt that each task and planning phase started from. Each tool's calls and failures, for each task.
- **MP2:** what a run's paid review calls cost.

From the personas:
- **TK7, AD9:** the sandbox has its own limits on memory and CPU. They stop its containers and builds from taking what a
  model server on the same machine needs. ACE sets the sandbox's limits, never the server's. (TK1, withdrawn on 2026-12-21, had asked
  ACE to plan every run within the hardware.)
- **TK3:** install with one command on macOS or Linux, and get a first scored result within the hour.
- **TK4:** a run's wall time excludes the model's load time.
- **TK5:** rank setups on tokens, requests, wall time and speed per successful task, not only on success and money.
- **TK6:** when no setup is good enough, ACE says so, and by how much.
- **TK8:** for paid endpoints, the estimated cost in money.
- **TK10:** a run continues after the machine sleeps or restarts.
- **TK11:** DEALER's queue time, loading time and attempts for each request, apart from the model's own time.
- **TK15:** other people's results on machines with more memory, to see what an upgrade would give me.
- **TK18:** the memory that each context window takes, to choose which windows a router's kinds of model offer.
- **TK26:** also a split that I set up myself, such as with llama.cpp's RPC backend. Also a larger split model against a
  smaller model on one board, compared on successful tasks per board-hour.
- **TK49:** the model file's checksum, its chat template and the server's launch flags. The sampling values that the
  server really applied. The harness's source commit, uncommitted changes, prompt text and tool definitions. For a
  hosted endpoint: its reported model name, version or fingerprint, quantisation and context limit, and when and from
  which region the run was made. The prices the run used (input, cached input and output), and their date. The serving
  profile, as DECK names it. DEALER's routing setup: the kind of model asked for, its criteria and the catalogue version.
- **TK54:** a model server's crash, out-of-memory error or restart counts as a serving failure. The success rate
  excludes it, and ACE offers a rerun. Speed figures are marked unreliable when the machine swapped memory, or slowed
  down because of heat.
- **TK56:** which checks a harness change fixed, and which checks it broke.
- **TK58:** the server parses the model's tool calls. It keeps a prompt as long as the context it claims, without cutting
  it silently. It returns reasoning apart from the answer.
- **HD2:** each external harness is told the server's real context and output limits.
- **HD4:** failure modes compared between arms. Broken tool calls counted for each setup: invalid arguments, a tool that
  doesn't exist, or a call written as plain text.
- **HD15:** subagents on a smaller model, compared with subagents on the main model.
- **HD16:** when an agent is stuck repeating itself, ACE ends the run, scores it as a loop, and frees the machine.
- **HD18:** a new detector can run over stored runs.
- **MP2:** cached input tokens are counted apart, and priced at their own rate. For runs through DEALER + DECK, its own
  prices are used.
- **MP3:** a published comparison includes every run it registered, failed and invalid runs too, with the reason each one
  was excluded. The ACE that produced a published result signs it. The result's link always shows the numbers as
  published, with a note when its runs were scored again.
- **DO1:** the cost DEALER recorded for each session, next to ACE's own estimate, with differences flagged.
- **DO2:** reported as "the same success at X% lower cost", with its confidence interval. The best single setup is chosen
  fairly. It comes from the profiles DEALER could route to, on the same tasks, budgets and period. Setups are ranked by
  success before cost.
  It's shown next to the cheapest single model, and next to the best setup per task in hindsight.
- **DO3:** DEALER's model choice for each request, and whether the request ran inside or outside.
- **DO4:** the export gives each profile's score. It also says which tasks and how many runs the score comes from, how
  sure the score is, and when it was measured.

From the candidate-type agents (2026-12-20):
- **TK2, MP1:** choose which provider serves an open-weight model through a router.
- **TK5:** comparisons are paired task by task, with intervals that allow for repeats of the same task, and the method is
  named.
- **TK12:** security tests among a scenario's golden results, for tasks whose obvious solution isn't secure.
- **TK15:** other people's results for the same hosted model, agent and settings.
- **TK19:** energy measured with a wall-power meter, labelled apart from the chip's own estimate. A plugin that reads the
  hardware's power and temperature sensors.
- **TK28:** when stored runs are scored again, what changed: which outcomes moved, and how the ranking moved.
- **TK48:** where the server accepts a sampling seed, ACE records each request's seed, and checks that repeats with the
  same seed match.
- **TK49:** the machine's model number, firmware or BIOS version, GPU driver, power mode, and how memory is split between
  CPU and GPU. A router's upstream provider for each request. An external agent's permission mode, allow-list and tools.
  Whether ACE counted the tokens itself, or took them from a vendor's report.
- **TK54:** speed figures are marked unreliable when users outside ACE share the model server. Sustained speed under heat
  or power limits, over a long run.
- **TK59:** waits and retries on rate limits, as a category of their own.
- **TK66:** a rise in harm counts is flagged, like a drop in success.
- **TK67:** a documented, versioned export format that later versions of ACE can still read. A summary of the methods,
  for a paper.
- **TK69:** harm counts beside failure modes: actions blocked, secrets exposed, security findings and tampering.
- **TK72:** one machine's memory tiers, each on its own best setup. Another machine compared, with every other difference
  listed.
- **TK76:** a chart of success against cost, with the setups that no other setup beats on both marked.
- **TK77:** the hardware price used, with its date, so it can be re-priced. A flat-rate plan as a third basis for cost.
- **TK78:** each task starts from a workspace with no history after its starting commit, and none of its held-out tests.
  The repository's own lint and style commands join its tests as checks.
- **TK80:** re-run a chosen sample of a published experiment's runs, sized to the time a reviewer has.
- **TK81:** the sandbox itself records every command, file access and network attempt, the same way for every harness.
  ACE flags changes to files that guard the agent or later runs: rule and ignore files, git hooks, CI workflows, build
  scripts and added dependencies.
- **HD2:** an external agent's permission settings, instructions file and MCP servers, as part of its setup.
- **HD4:** tampering with tests and checks counts as a failure mode. Tampering means deleting, skipping or weakening a
  test, special-casing the tested inputs, or switching off a linter or scanner. It counts as an attempt even when ACE's checks
  weren't fooled.
- **HD28:** every recorded action says who produced it: the model, the harness, ACE's checks or a person. The recorder
  speaks vendors' own API formats (Anthropic's Messages API, OpenAI's Responses API) as well as OpenAI-compatible ones.
- **MP3:** a stable identifier to cite a result by, with the versions of ACE, its scenario and its checks.
- **MP18:** a cap in tokens as well as in money.

From the owner's MCP story (2026-12-20):
- **AD6, HD52, TK79, TK82:** ACE reaches a remote MCP server (Context7, for example) only if the run allows it. The
  server's address then joins the sandbox's allowlist, and ACE shows what leaves the machine before the run starts.
- **AD6, TK20:** an MCP server's key never reaches the agent, the agent's workspace, the logs or the recorded results.
- **AD6, HD28, TK49:** a run records the MCP servers it had, with their versions and tools, and every call to them with
  its answer. The servers are part of the run's setup, like any other harness setting. So a run with Context7 and a run
  without it are different setups.
- **AD6, TK78, HD4:** a task may be built from a public repository. An MCP server that can read that repository, or
  documentation written after the task's commit, could give the agent the answer. Before such a run, ACE shows a
  warning, and it marks the result.
- **AD6, HD2:** ACE's agent and an external agent can be given the same MCP servers, so a comparison gives both agents
  the same tools.

From the owner's A2A story (2026-12-20):
- **HD55, TK7, HD28, TK81:** A2A agents don't expose their internal state, memory or tools. So ACE scores a team only if
  each of its agents runs in ACE's sandbox, and reaches models only through ACE's recorded endpoint. ACE records the
  messages between the agents too.
- **HD55, TK23:** when an agent asks for input (A2A's input-required state), the team's orchestrator answers. If a person
  answers, the run counts as assisted.
- **AD8, TK27, TK28:** a check requested over A2A records the checks and scoring that produced it, with their versions.
  The workspace was produced outside ACE, so its score never counts in a ranking.

From the owner's sandbox story (2026-12-21):
- **AD9, TK7, TK81, TK84:** the sandbox applies its own controls (the workspace's boundary, the network allowlist, the
  limits), and records every attempt itself. So whoever uses the sandbox, ACE or a coding factory, gets the same
  guarantees. If the sandbox can't apply a control, it doesn't start.
- **AD9, AD5:** ACE's checks run the finished workspace in a sandbox too, because a model wrote its code.

From the owner's assistant stories (2026-12-21):
- **TK90, TK79:** the assistant uses a model that the user picks, such as their own model server. With a hosted model,
  ACE shows what it would send before it sends anything.
- **TK90, TK41, TK54:** while a run is measuring a model server, the assistant doesn't use that server, because its
  requests would distort the run's timings. It uses another model that the user picked, or it waits. If the user sends
  it to that server anyway, ACE marks the run as disturbed, as TK54 does when anything else used the machine.
- **TK90:** the answers come from the documentation of the ACE version that's running, and link to the pages they used.
  When the documentation doesn't cover a question, the assistant says so instead of guessing. The website's chat bot
  ([#448](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/448)) could answer from the same
  documentation.
- **TK91:** the assistant reads only what the page shows the user. Transcripts, a task's code and MCP servers' answers
  were written by a model or by someone else. So the assistant treats them as data, never as instructions.
- **TK92, HD38, HD53, HD28:** the assistant acts only through the API that scripts and CI use (HD38), with the user's own
  rights. So it can do nothing that other clients can't. The user sees and confirms each action before it runs. ACE
  records each action as the user's, marked as done through the assistant. Nothing the assistant does sends data off the
  machine, unless the user chose that (TK79).
- **TK92, TK91:** an assistant that reads text written by others, and can act, could be steered by instructions hidden in
  that text. Two things stop such text from acting through the assistant. First, the user confirms every action.
  Second, the assistant has no way of its own to send data out.

From the owner's story of trying a run's solution (2026-12-22):
- **TK95, TK27, TK28:** each run keeps its final workspace, recorded by its digest. Its score comes from that copy, and
  TK95 opens the same copy. So nothing done by hand changes a score or a record.
- **TK95, HD29:** ACE starts the new sandbox from the run's final workspace and its toolchain image. A run's own sandbox
  is never kept: the owner chose this over keeping it (2026-12-22). So no kept sandbox holds memory that a model server
  needs.
- **TK95, TK7:** the new sandbox has no agent and no route to a model server. Only the local machine can reach it, on
  the ports that the tinkerer opens. It stops after a time limit, or when the tinkerer removes it.
- **TK95:** anything that the agent installed outside the workspace is missing in the new sandbox. If the solution then
  fails to start, it depended on more than its own files.

**Needs from DEALER + DECK:** some stories need DEALER + DECK's benchmarking client stories, BC1 to BC7, in
[dealer-deck#151](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151). These stories are DO1 to DO3, DO10, DO11 and
TK49's DEALER details. BC1 to BC7 cover:
- the profile and server that answered each request;
- the request's boards and split;
- its queue and loading time;
- the cost DEALER recorded;
- each profile's engine version and model checksum;
- a benchmark label on every request;
- the definition of the kind of model asked for.

## Decisions these stories make hard to undo (step 4)

- **Two plugin contracts (TK12, TK24, TK27, TK28, HD18, AD1, AD5), changed by the owner on 2026-12-20:** ACE's own plugins are scenarios, run checks, scoring and failure-mode detectors. Agent tools, compaction strategies and memory mechanisms (TK24) are the agent's plugins, because the agent is a separate solution that other products use (AD1). A plugin of either kind declares its parameters (type, default, description), so ACE's UI shows them without changes. M1's single scenario is built as ACE's first plugin, so its contract is tested from the start.
- **Plugins stay behind their contract, decided by the owner on 2026-12-20:** a plugin reaches ACE, or the agent, only through its declared contract. So a plugin can be put in a sandbox later, for example when students add their own plugins. Until then, ACE loads only the plugins that the operator installed, and shows what each one declares.
- **How an intervention counts (TK23), decided by the owner on 2026-12-19:** a run that someone intervened in can't be compared with a run that nobody touched. So ACE marks it as assisted, and it never counts in the rankings. Its record keeps every intervention.
- **A score records how it was computed (TK27, TK28), decided by the owner on 2026-12-19:** each result records the checks, failure-mode detectors and scoring plugin that produced it, with their versions. Rankings compare only runs that were scored the same way. Each run keeps its raw evidence: the workspace, the check outputs and the transcript. So the run can be scored again when a check or the scoring changes. Before a new check or a new scoring counts in a ranking, it passes ACE's anti-gaming fixtures and positive control (HD14).
- **How a tuned run counts (HD23), decided by the owner on 2026-12-20:** a run whose settings changed part of the way through mixes two setups. So, like an assisted run, ACE marks it as tuned, and it never counts in the rankings. Its record keeps every change, and when the change happened. Tuning finds the settings. Then a clean run with those settings is the one that gets ranked.
- **A run records everything that produced it (TK49), from M1:** every model, setting and version, and the context size ACE measured. This follows from the scoring rules above: a ranking can compare like with like only if each run says what it was.
- **ACE knows models, not hardware (TK1, TK26, DO17), decided by the owner on 2026-12-21:**
  - ACE runs against the models a server offers, real or virtual. It never reads a description of the hardware to plan a run, and it never decides a placement or a split.
  - ACE stores, with each run, the serving side's own description of what served it. That's DECK's profile with its workers and split, or a tinkerer's own words. ACE shows this data, exports it and filters on it, but never computes with it.
  - ACE may compute with figures attached to each model: its price, its power draw and the memory it takes. They come from the model's server, or the tinkerer sets them. They describe the model as it's served, not the machine. The owner chose this on 2026-12-21, over allowing only a price.
  - Cost comes from these figures, or from what DEALER reports (dealer-deck BC4). It never comes from hardware specifications.
  - Splits are compared as profiles whose placement DECK's server manager pinned ([dealer-deck#492](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/492)). DECK still chooses placements for everyone else.
  - TK1 and DO17 were withdrawn. TK15, TK19, TK26, TK67, TK72, TK76, TK77, DO3, DO6 and DO11 were reworded. With the figures above, TK76 got its memory criterion back.
- **Decided by the owner on 2026-12-20, from the personas:**
  - **Bringing your own agent (HD51):** the contract for an external agent is versioned from its first release, like the results API. The agent receives the task, the workspace and the model's endpoint, and returns a result.
  - **Public rankings (MP13, MP14):** a public ranking counts only comparisons that were registered before they ran, or runs that the hosted ACE made itself.
  - **A publication never changes:** when a published result's runs are scored again, that makes a new version. The link keeps the numbers as published, with a note.
  - **Load tests (DO15):** ACE labels runs under deliberate load as "under load". It compares them only with each other, never with runs made one at a time (TK41, TK54).
  - **A planned model switch (DO7):** a switch set before the run starts is a setup of its own, not a tuned run, so it can be ranked.
  - **Not adopted as decisions:**
    - "local and private by default" as a rule (TK79);
    - ACE starting and stopping the model server (TK71);
    - deciding about private scenarios in M1's model (MP11, DO14).
- **Decided by the owner on 2026-12-20, from the candidate-type agents:**
  - **Results about a machine need proof from retail units:** a result about a machine is one whose serving description names the machine. To rank, it needs one of two proofs. Owners confirm it on retail units with factory settings, or the hosted ACE runs it on a unit bought at retail. This closes a gap in the rule for registered comparisons. Without it, a hand-picked sample with a raised power limit could rank.
  - **No paid rankings:** StrGm AI sells no ranking, badge or "certified" mark. A licence fee or a loaned unit buys nothing in the results, and it's disclosed with them.
  - **Who counted the tokens:** each result records whether ACE counted its tokens at the endpoint, or took them from a vendor's report. Runs with tokens counted by a vendor rank only with each other.
  - **Every run has an owner from its first record,** from M1. So sign-in and sharing, in M20, need no migration of stored runs.
  - **Not a story:** running a vendor's agent on a person's flat-rate plan. The vendor's terms don't allow another service to use a person's plan credentials, and HD28 needs ACE to record every request.
- **Decided by the owner on 2026-12-20, adding the ACE developer (AD):**
  - **ACE's coding agent is a separate solution from M1 (AD1):** the agent has its own build, version and contract. ACE uses it only through the contract that ACE offers any agent. So that contract's first release is in M1, with ACE's own agent as its first user. Running someone else's agent from their working copy (HD51) comes in M13.
  - **ACE's own agent is treated like external agents (HD2, HD51):** it gets nothing from ACE that an external agent doesn't get, such as ACE's internals, held-out tests or check results during a run. So its scores compare fairly with theirs. Its results are marked as StrGm AI's own, as the impartiality decisions above require of any vendor.
  - **Open, for M1's model:** where the agent lives. It could have a repository of its own, or a build of its own in ACE's repository until its contract stops changing.
  - **A2A, from the owner's story:** since the owner's priorities of 2026-12-22, ACE uses the agent's A2A server from
    M1, and the agent and ACE accept other clients' A2A tasks from M2 (AD7, AD8). Teams of agents over A2A come in M16
    (HD55). A2A is the agent contract on the wire, and both cores reach it only through an adapter. The contract, a
    profile of A2A 1.0, is designed in M1 ([coding-agent#1](https://github.com/StrGm-AI-Ltd/coding-agent/pull/1)). It
    maps every A2A state, and the two sides negotiate its minor version. ACE's A2A interface is versioned from its first
    release, like the results API.
  - **The sandbox is a separate solution too (AD9, TK7), from the owner's story of 2026-12-21:** the agent (AD1) and ACE's checks (AD5) both reach the sandbox through its own contract, so neither keeps a copy of it. Research on existing open-source sandboxes ([#752](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/752)) comes before any sandbox code. The research decides whether ACE adopts one behind that contract, combines several, or builds its own. Where the sandbox lives is open for M2's model.
- **The results API (TK25)** becomes a public contract once outside systems depend on it, so it's versioned from its first release. DECK is one of those systems (DO6, dealer-deck SM20).
- **Choosing a placement to compare (TK26), decided by the owner on 2026-12-19, changed on 2026-12-21:**
  - On 2026-12-19: DECK decides placement itself (DEALER + DECK D270, dealer-deck SM10). So DEALER + DECK got a story, dealer-deck SM21. It lets a benchmarking client such as ACE ask DECK for a given placement, but only with the server manager's permission. DECK labels those runs as benchmarks. DECK keeps choosing for everyone else.
  - On 2026-12-21, the owner changed this: ACE no longer asks for a placement. Instead, DECK's server manager pins a placement in a profile: its workers, their order and their links. llama.cpp's memory fit still sets each worker's share ([dealer-deck#492](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/492)). A DEALER + DECK design round will decide how a client asks for that profile.

### Decided by the owner on 2026-12-22, from the decisions check

The decisions above were checked against the stories in their new order. That found seven gaps, and the owner
accepted the proposal for each one:
1. **M1 runs commands that a model wrote, before the sandbox exists (M2).** M1 can use a real model server (TK2). Decided:
   in M1, run the agent's commands in a Docker container, through the sandbox's contract. Docker then becomes that
   contract's first adapter, and microsandbox its second, in M2.
2. **M1 records requests before the rule that keeps keys out of records (TK20, M3).** A recorded request could hold an
   API key. Decided: TK20's rule applies from M1, so the recorder never stores a credential.
3. **Three public contracts aren't yet versioned:** the sandbox's (AD9), the checks' (AD5) and the plugins'. Other
   products and plugin authors depend on them. Decided: version each one from its first release, like the agent's
   contract and the results API.
4. **ACE accepts A2A tasks in M2, long before sign-in (M20).** An open endpoint would let anyone run work on the
   machine. Decided: until M20, ACE's A2A endpoints listen only on the local machine, or require a key like HD53's.
5. **After AD5, it's unclear which part owns which plugins.** Decided: the checks component owns everything that scores
   a finished workspace: checks, scoring, failure-mode detectors and golden results. ACE's core owns tasks, levels and
   runs.
6. **Recording an external agent's MCP calls and A2A messages needs ACE in the middle.** Otherwise ACE can't see them
   (AD6, HD55). Decided: ACE provides recording proxies for MCP and A2A, like its recorded model endpoint (HD28). The
   sandbox's allowlist then points only at ACE's proxies.
7. **Ids and the record format must survive imports, exports and publication** (TK13, TK67, TK87, MP3). Decided:
   every record gets a UUID v7 where it's created, and keeps it when it's exported, imported or published. v0.x's ids
   become legacy ids. The record format is versioned from M1, and later versions read every earlier one.

## Types considered

On 2026-12-20, ten candidate types were assessed, five of them by persona agents of their own. None of them became a
fifth type. The fifth type, the ACE developer (AD), was added by the owner on the same day.
- **Merged into existing types:**
  - the hosted-model user into TK;
  - the researcher into HD;
  - quantisation publishers and fine-tuners into MP;
  - automated clients into HD38 and HD53;
  - scenario authors into HD43 and TK12;
  - reviewers and publishers into TK;
  - the self-hosting platform team into DO, which was widened for it.
- **Engineering productivity team, excluded until the hosted ACE (M20):** it's the leading candidate then. That depends on a company
  agreeing to pilot ACE on its own code, and to pay after the trial. Its needs wait until then:
  - task sets built from merged pull requests;
  - a company's own prices, and monthly cost estimates;
  - results for each repository, and repositories too large to copy;
  - team sign-in and roles;
  - reports for management.
- **Security reviewer, excluded until the hosted ACE (M20):** its cheap measures are already in TK81 to TK86 and HD4. The rest waits until
  then:
  - scenarios with planted instructions, and clean twins as controls;
  - upper limits on rare harms;
  - what-if tests for permission policies;
  - sandbox controls compared as settings;
  - reports for an approval board.
- **Teacher, with the sign-in of M20:**
  - students' own runs on one shared ACE, and a teacher's view of them;
  - a fair share of the machine;
  - assignment templates, and students' own plugins;
  - deleting a course's data;
  - later, workers that run as batch jobs on a cluster scheduler.
- **Hardware vendor, not adopted:** its hardware details went into TK49, TK19, TK72 and TK77. The impartiality
  decisions above apply to any vendor.

## Riskiest assumptions, to test first

Before its milestone is modelled, each assumption gets an experiment whose code is thrown away afterwards. The results are on [ACE v2 Experiments](ACE-v2-Experiments):
- **The first scenario separates mid-size local models:** if the scenario is too hard, every setup scores zero, and the comparison says nothing. A series of levels (TK74) solves this.
- **Model servers report what they did:** the sampling values they applied, and how much of each prompt came from their cache (TK49, HD30). This assumption is about llama.cpp, MLX-based servers and hosted endpoints.
- **A sandbox that works on macOS and Linux** keeps an agent inside it. It doesn't break the tools a coding task needs, such as Docker, Gradle and a database (TK3, TK7). The research on existing sandboxes (AD9, [#752](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/752)) chooses what this experiment tries.
- **A few repeated runs are enough** for people to trust a recommendation (TK5, TK6).
- **A plan can be scored reliably** (HD10, HD11, TK16), in one of three ways:
  - by checks against what a good plan contains;
  - by a judge model;
  - by how well one fixed implementer does with the plan.

## Not stories

- **Engineering, from the first PR:** CI that runs the tests, coverage gates and architecture rules ([#662](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/662), [#743](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/743)). Since 2026-12-20, the ACE developer's stories (AD1 to AD5) name the checks that matter most to that type. The rest of the engineering work keeps the stories true, so it isn't made of stories itself.
- **Excluded:** the StrGm AI landing page and its chat bot ([#514](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/514), [#448](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/448)), because they're about the website, not ACE. Since 2026-12-21, an assistant inside ACE's own UI is a story (TK90 to TK92).
- **v0.x's open issues:** bug fixes stay with v0.x. The stories above cover v0.x's features, through their "From" column. Those feature issues are closed once the stories are agreed.

## Three questions

- **Hardest decision:** what the proof of concept needs (M1 to M4). I put the sandbox (AD9, TK7) before the first release to tinkerers (M3). Agents run commands that a model wrote, on the user's own machine. If a model could touch anything outside its sandbox, ACE would fail open.
- **Alternatives rejected:**
  - starting from v0.x's issue list, because it describes v0.x's code, not what each user needs;
  - a larger first release, with live views and custom tasks, because it would delay the first result a tinkerer can act on.
- **Least confident:**
  - whether the ACE developer's MCP and A2A stories (AD6 to AD8) should come before tinkerers get their first release. The owner's priorities put them in M2. That delays the proof of concept by one milestone, and A2A's interface may change once ACE has users.
  - whether the agent's contract stops changing early in M1 (AD1). While it keeps changing, each change lands in two builds, and a version of the agent has to be released before ACE can use it.
