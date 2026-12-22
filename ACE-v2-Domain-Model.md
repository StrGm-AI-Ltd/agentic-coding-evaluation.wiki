# ACE v2 Domain Model

> **Status: a draft for the owner's review, written on 2026-12-22.** It models M1, the walking skeleton, in detail, and
> sketches M2. It comes from the stories and decisions on [ACE v2 User Stories](ACE-v2-User-Stories), not from v0.x's
> code. Once the owner has reviewed it, this page becomes the design document, and the API, the tables and the code
> follow from it.

## What M1 must cover

**M1's outcome:** ACE runs one coding task from start to score, on the developer's machine and in CI, against a fake or
a real model server. It isn't released to users yet: it proves the architecture.

| Story | What the model needs for it |
|---|---|
| AD1 | The agent as a separate solution, reached only through the agent contract |
| AD2 | A fake model server that replays recorded exchanges, and a start with one command |
| AD3 | An acceptance test for every story, run in CI |
| AD4 | A model server port, with adapters for each kind of server |
| AD10 | Documentation built into ACE |
| TK2 | A model server that ACE connects to, and the models and context limits it finds there |
| TK4 | A run of one task with one setup, and its score: each check, the tokens and the wall time |
| TK40 | A setup made from a task and a model only, with defaults for everything else |
| HD28 | A recorded endpoint, which records every exchange between the agent and the model |
| HD29 | A clean workspace and toolchain image for every run, recorded by its digest |

**The owner's decisions that shape M1:**
- **Every run has an owner, and records everything that produced it,** from M1.
- **A score records how it was computed,** and each run keeps its raw evidence, so it can be scored again.
- **M1's single scenario is built as ACE's first plugin.**
- **The agent's commands run in a Docker container, through the sandbox's contract.** microsandbox becomes the second
  adapter in M2.
- **The recorder never stores an API key or other credential.**
- **The agent, sandbox, checks and plugin contracts are versioned from their first release.**
- **The checks component owns everything that scores a finished workspace.** ACE's core owns tasks, levels and runs.
- **Every record has a UUID v7 that never changes.** The record format is versioned from M1.

## The ubiquitous language

| Term | Meaning |
|---|---|
| Scenario | A plugin that offers coding tasks, with their starting workspace and golden results, such as coding an accounting system |
| Task | One piece of coding work in a scenario, with a statement, a starting workspace and checks |
| Starting workspace | The files a task starts from: a repository at a fixed commit |
| Check | A test that decides whether one part of a task succeeded. It's worth a number of points |
| Golden result | What a correct solution produces, which checks compare against |
| Harness | The agent's code around the model: its prompts, tools, loop and compaction |
| Agent | The program that does a task, using a model through a harness. ACE's own agent is a separate solution |
| Agent contract | How ACE gives an agent a task and gets its result. It's versioned |
| Model server | A program or a service that serves models through an API, such as llama.cpp, oMLX or a fake server |
| Model | A model as one model server offers it, with its name and context limit |
| Context limit | The largest prompt, in tokens, that a model accepts on its server |
| Setup | A model, a harness and their settings. Two runs with the same setup are repeats |
| Run | One setup working on one task, from the start to the score |
| Owner | The person a run belongs to. Until sign-in arrives (M20), it's the machine's one local user |
| Recorded endpoint | ACE's proxy between the agent and the model server. It records every exchange |
| Exchange | One request to a model and its response, with timings and token counts |
| Sandbox | The isolated place where an agent's commands run. It's reached through the sandbox's contract |
| Sandbox session | One sandbox, started for one run and removed after it |
| Toolchain image | The image a sandbox starts from, with the tools a task needs. It's recorded by its digest |
| Workspace | The task's files inside a sandbox, where the agent works |
| Check outcome | One check's result for one run: passed, failed or not attempted, with its points and evidence |
| Score | The total of a run's check outcomes, computed by one scoring method at one version |
| Scoring method | The rules that turn check outcomes into a score. It's a plugin, and it's versioned |
| Run record | Everything that produced a run and its result, in a format that's versioned |

## The parts, and who owns what

| Part | Owns | Refers to |
|---|---|---|
| ACE's core | Runs, setups, model servers and their models, scenarios as installed, run records | Sandbox sessions and scores, by id |
| The agent | Its own loop, tools and plugins (TK24, later) | The run, by an id it's given; it never reads ACE's data |
| The sandbox | Sandbox sessions, their workspaces, network policies and limits | The toolchain image, by digest |
| The checks component | Check outcomes, scores and scoring methods | The run and its workspace, by id |
| The recorded endpoint | Exchanges, as it records them for a run | The run and the model server, by id |

**Rules for every part:**
- A part refers to another part's entity by its id only. There are no shared tables between parts.
- The recorded endpoint is part of ACE. The sandbox's network policy lets the agent reach only that endpoint.
- The agent gets nothing from ACE that an external agent wouldn't get: no held-out checks, and no results during a run.

## The entities

### Run (the aggregate root of a run)

| Attribute | Type and bounds |
|---|---|
| id | RunId, a UUID v7 |
| owner | OwnerId, a UUID v7 |
| task | TaskRef: the scenario's id and version, and the task's id |
| setup | Setup: a ModelRef, a HarnessConfig and its settings |
| toolchain image | ImageDigest, such as `sha256:…` |
| record format version | A positive integer, set when the run is created |
| state | RunState, below |
| failure | FailureReason, set only when the state is FAILED |
| created, started and ended | Instants, in UTC |
| wall time | A duration, from started to ended |

**Its lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PREPARING: start
    PREPARING --> RUNNING: sandbox ready, agent started
    RUNNING --> SCORING: agent finished
    SCORING --> SCORED: score computed
    PREPARING --> FAILED
    RUNNING --> FAILED
    SCORING --> FAILED
    SCORED --> [*]
    FAILED --> [*]
```

**FailureReason** is one of SANDBOX_FAILURE, SERVING_FAILURE, AGENT_FAILURE, SCORING_FAILURE and TIME_LIMIT. A run
stopped by a serving failure doesn't count in the success rate (TK54, later).

### Exchange (part of a run, recorded by the recorded endpoint)

| Attribute | Type and bounds |
|---|---|
| id | ExchangeId, a UUID v7 |
| run | RunId |
| sequence | A positive integer. It goes up by one in each run |
| request and response | The bodies as sent and received, with every credential removed |
| timings | Time to the first token, and total time, in milliseconds |
| tokens | Prompt, completion and cached tokens, each zero or more. Cached is empty when the server doesn't say |
| counted by | Who counted the tokens: ACE at the endpoint, or the server's own report |
| outcome | ExchangeOutcome: OK, ERROR or TIMEOUT |

### Model server and model

| Attribute | Type and bounds |
|---|---|
| id | ModelServerId, a UUID v7 |
| name | A name for people, unique on the machine. It can change |
| address | A URI |
| kind | ModelServerKind: OPENAI_COMPATIBLE or FAKE, with more as adapters arrive (AD4) |
| credential | A reference to a secret kept outside ACE's records, or none |
| models | Each model's name as the server offers it, its context limit, and when ACE found it |

A model server isn't stored with a status. Whether it's reachable is worked out when it's needed (TK2).

### Sandbox session (owned by the sandbox)

| Attribute | Type and bounds |
|---|---|
| id | SandboxSessionId, a UUID v7 |
| image | ImageDigest |
| network policy | Deny by default. In M1, only the recorded endpoint is allowed |
| limits | CPU, memory and time, each with a default |
| state | SandboxState: STARTING, READY, STOPPED or FAILED |

### Score and check outcome (owned by the checks component)

| Attribute | Type and bounds |
|---|---|
| id | ScoreId, a UUID v7 |
| run | RunId |
| scoring method | The plugin's id and version |
| check outcomes | For each check: its id, PASSED, FAILED or NOT_ATTEMPTED, points got and points possible, and its evidence |
| total | A percentage, from 0 to 100 |
| computed | An instant, in UTC |

A score never changes. Scoring a run again makes a new score, and the run keeps its raw evidence for that.

### How they relate

```mermaid
classDiagram
    Run "1" --> "1" Setup
    Run "1" --> "1" TaskRef
    Run "1" *-- "0..*" Exchange
    Run "1" ..> "0..1" SandboxSession : by id
    Run "1" ..> "0..*" Score : by id
    Setup "1" --> "1" ModelRef
    Setup "1" --> "1" HarnessConfig
    ModelRef "1" ..> "1" ModelServer : by id
    ModelServer "1" *-- "0..*" Model
    Score "1" *-- "1..*" CheckOutcome
    TaskRef "1" ..> "1" Task : scenario plugin
```

## The aggregates and their invariants

1. **A run, with its exchanges.**
   - A run's task, setup, image and record format never change after it's created.
   - Its state moves only along the lifecycle above.
   - Exchanges are added only while it's RUNNING, in sequence order, and never changed.
   - A SCORED run has at least one score.
2. **A model server, with its models.** A model's context limit is the latest one found, with when it was found.
3. **A score, with its check outcomes.** It never changes once it's computed.
4. **A sandbox session.** It's used by one run only, and removed when the run ends.

## The contracts, version 1

| Contract | Between | In | Out |
|---|---|---|---|
| Agent contract | ACE and any agent | The task's statement, the workspace in a sandbox session, the recorded endpoint's address, and limits on turns and time | DONE, GAVE_UP, LIMIT_REACHED or ERROR, and a summary |
| Sandbox contract | ACE, the agent and the sandbox | An image, a network policy, limits, and the workspace's files | A session id. Then commands with their output and exit code, and files read and written |
| Checks contract | ACE and the checks component | A finished workspace and the task's checks | A score with its check outcomes |
| Model server port | ACE's core and its adapters | A request to a model, and a request for the list of models | The response, and the models with their context limits |

The model server port is inside ACE, so it isn't versioned like the other three.

## Acceptance tests (AD3)

Each M1 story gets a Cucumber feature, written in these terms, and run in CI against the fake model server (AD2). For
example, for TK4:

```gherkin
Feature: TK4 Run a coding task and get a scored result
  Scenario: A run of the first scenario's task is scored
    Given a model server that replays the recorded exchanges of a correct solution
    When I start a run of the first task with that server's model
    Then the run ends SCORED
    And its score lists each check's outcome
    And the run record shows its tokens and wall time
```

## M2, sketched

M2 makes the agent, the sandbox and the checks reusable on their own.
- **AD9:** microsandbox becomes the sandbox contract's second adapter. It always denies by default, intercepts TLS,
  and puts its certificate authority in the image's trust stores.
- **AD5:** the checks component runs on its own, and scores a finished workspace through the checks contract.
- **AD6:** the agent takes tools from MCP servers through configuration. ACE records the calls through a recording MCP proxy.
- **AD7 and AD8:** the agent and the checks accept A2A tasks. Until sign-in (M20), their endpoints listen only on the
  local machine, or require a key.

## Questions for the review

1. **Where do the agent and the sandbox live?** In repositories of their own, or as modules of ACE's repository until
   their contracts settle?
2. **How are plugins identified?** By a name and a version, like a library, or by a UUID with a name beside it?
3. **Which database does M1 use?** PostgreSQL fits the code conventions and the later hosted ACE. SQLite is simpler to
   install on a tinkerer's machine.
4. **Which language is the agent written in?** Java keeps one stack. Another language may suit coding factories
   better.
