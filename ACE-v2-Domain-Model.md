# ACE v2 Domain Model

> **Status: M1's design document, reviewed by the owner on 2026-12-22.** It models M1, the walking skeleton, in detail,
> and sketches M2. It comes from the stories and decisions on [ACE v2 User Stories](ACE-v2-User-Stories), not from
> v0.x's code. The API, the tables and the code follow from it.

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
| Agent contract | How ACE gives an agent a task, follows it, steers it and gets its result: A2A, with the agent as its server. It's versioned |
| Model server | A program or a service that serves models through an API, such as llama.cpp, oMLX or a fake server |
| Model | A model as one model server offers it, with its name and context limit |
| Context limit | The largest prompt, in tokens, that a model accepts on its server |
| Setup | A model, a harness and their settings. Two runs with the same setup are repeats |
| Run | One setup working on one task, from the start to the score |
| Owner | The person a run belongs to. Until sign-in arrives (M20), it's the machine's one local user |
| Recorded endpoint | ACE's proxy between the agent and the model server. It records every exchange |
| Exchange | One request to a model and its response, with timings and token counts |
| Sandbox service | The separate solution that starts sandboxes and runs commands in them (AD9). Its clients reach it only through the sandbox's contract |
| Sandbox client | A product that starts sandboxes with a service key of its own, such as ACE's core or the checks component. It sees only its own sandboxes |
| Sandbox | One isolated place, started from an image with a network allowlist and limits. Commands run in it, on its workspace. It knows nothing of runs |
| Task sandbox and agent sandbox | A run's two sandboxes. The agent's commands run in the task sandbox, and the agent itself runs in the agent sandbox. TK95 opens a run's result later in a new sandbox (M7) |
| Toolchain image | The image that a task sandbox starts from, with the tools a task needs. It's recorded by its name and digest |
| Agent image | The image that an agent sandbox starts from, with the agent in it. It's recorded by its name and digest |
| Workspace | The files inside a sandbox that its commands work on. In a task sandbox, they're the task's files |
| Command | One program with its arguments, run in a sandbox without a shell. It has a state, an exit code once it exits, and the end of its output |
| Sandbox key | A key that works in one sandbox only, to run commands and to read and write files. It ends when it's revoked or expires, or when its sandbox stops |
| Final workspace | The task sandbox's workspace once the agent has finished and every process in that sandbox has ended. ACE stores it as an archive, recorded by the archive's digest. Checks score that archive, and TK95 opens it |
| Check outcome | One check's result for one run: passed, failed or not attempted, with its points and evidence |
| Score | The total of a run's check outcomes, computed by one scoring method at one version |
| Scoring method | The rules that turn check outcomes into a score. It's a plugin, and it's versioned |
| Run record | Everything that produced a run and its result, in a format that's versioned |

## The parts, and who owns what

| Part | Owns | Refers to |
|---|---|---|
| ACE's core | Runs, setups, model servers and their models, scenarios as installed, run records, and each run's stored final workspace | Sandboxes and scores, by id |
| The agent | Its own loop, tools and plugins (TK24, later) | The run, by an id it's given; it never reads ACE's data |
| The sandbox service | Sandboxes, with their workspaces, network policies, limits, commands and sandbox keys, and the client that started each one | Images, by name and digest. It knows nothing of runs, tasks or agents |
| The checks component | Check outcomes, scores and scoring methods | The run, by id, and its final workspace, by digest |
| The recorded endpoint | Exchanges, as it records them for a run | The run and the model server, by id |

**Rules for every part:**
- A part refers to another part's entity by its id only. There are no shared tables between parts.
- The recorded endpoint is part of ACE. The agent runs in a sandbox of its own, which reaches only the recorded endpoint
  and the sandbox's own API. So every exchange passes through the recorded endpoint, whoever wrote the agent.
- The agent gets nothing from ACE that an external agent wouldn't get: no held-out checks, and no results during a run.

## The entities

### Run (the aggregate root of a run)

| Attribute | Type and bounds |
|---|---|
| id | RunId, a UUID v7 |
| owner | OwnerId, a UUID v7 |
| task | TaskRef: the scenario plugin's name, version and content digest, and the task's id |
| setup | Setup: a ModelRef, a HarnessConfig and its settings |
| toolchain image | ImageReference: the image's name pinned by its digest, such as `ghcr.io/strgm-ai/jdk21@sha256:…` |
| agent image | ImageReference, the same way |
| task sandbox | SandboxId: the sandbox where the agent's commands run |
| agent sandbox | SandboxId: the sandbox where the agent itself runs |
| sandbox settings | For each of its two sandboxes, the network policy and limits that the sandbox service applied, copied from its answer. The service keeps a removed sandbox's record only for a while |
| final workspace | WorkspaceDigest: the SHA-256 digest of the archive that ACE stores, written `sha256:` and 64 hex digits. Over HTTP it travels as RFC 9530's Repr-Digest. It's the run's raw evidence: checks score that archive, and TK95 opens it |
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
    PREPARING --> RUNNING: sandboxes ready, agent's A2A task started
    RUNNING --> SCORING: agent finished
    SCORING --> SCORED: score computed
    PREPARING --> FAILED
    RUNNING --> FAILED
    SCORING --> FAILED
    SCORED --> [*]
    FAILED --> [*]
```

**Starting and ending the agent:** ACE starts the agent's A2A server as a command in the agent sandbox, then sends
it the task over A2A. The agent has finished when its A2A task reaches a final state, or when its command ends. ACE
then revokes the agent's sandbox key, and stops the task sandbox, which ends every process
in it. It takes the final workspace from the stopped sandbox, stores the archive and records its digest. It removes both
sandboxes by the time the run ends.

**FailureReason** is one of SANDBOX_FAILURE, SERVING_FAILURE, AGENT_FAILURE, SCORING_FAILURE and TIME_LIMIT. A run
stopped by a serving failure doesn't count in the success rate (TK54, later). A run whose sandbox ends FAILED fails with
SANDBOX_FAILURE. A run whose sandbox reaches its own time limit fails with TIME_LIMIT. When the memory limit kills one of
the agent's commands, the agent deals with it, and the run doesn't fail because of it.

### Exchange (part of a run, recorded by the recorded endpoint)

| Attribute | Type and bounds |
|---|---|
| id | ExchangeId, a UUID v7 |
| run | RunId |
| sequence | A positive integer. It goes up by one in each run |
| request and response | The bodies as sent and received, with every credential removed |
| timings | Time to the first token, and total time, in milliseconds |
| tokens | Prompt, completion and cached tokens, each zero or more. Cached is empty when the server doesn't say, or when its adapter knows that the server's figure is wrong |
| counted by | Who counted the tokens: ACE at the endpoint, or the server's own report |
| requested sampling values | The values that ACE sent. Servers apply defaults of their own, and most don't say which values applied ([ACE v2 Experiments](ACE-v2-Experiments)) |
| model load | The time that the server spent loading the model, when it says. It's kept apart from the timings |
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

### Sandbox (owned by the sandbox service)

| Attribute | Type and bounds |
|---|---|
| id | SandboxId, a UUID v7 |
| client | The sandbox client that started it. Only that client sees it |
| image | ImageReference: the image's name pinned by its digest |
| network policy | Closed by default, with an allowlist of hosts and ports. An agent sandbox allows only the recorded endpoint and the sandbox's own API. A task sandbox allows only the hosts that its task lists, such as a package repository |
| limits | CPU, memory, disk, time and processes, each with a default from the service's configuration |
| inbound port | One port inside the sandbox that only the host machine reaches, or none. An agent sandbox's A2A server listens on it, and TK95 uses it in M7 |
| state | SandboxState, below |
| stop reason | SandboxStopReason: CLIENT, TIME_LIMIT or LEASE_EXPIRED, set only when STOPPED |
| failure reason | SandboxFailureReason: IMAGE_UNAVAILABLE, START_FAILED, CONTROL_LOST or UNEXPECTED_EXIT, set only when FAILED |
| alive until | An instant. The client renews it while it needs the sandbox, and the service stops a sandbox whose lease has lapsed |
| created, ready, ended and removed | Instants, in UTC |

**Its lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> STARTING
    STARTING --> READY: can run commands
    STARTING --> FAILED: couldn't start
    STARTING --> STOPPED: stopped
    READY --> STOPPED: stopped, time limit or lease lapsed
    READY --> FAILED: a control was lost, or it ended for another reason
    STOPPED --> [*]
    FAILED --> [*]
```

- Stopping ends every process in the sandbox and revokes its keys. Its workspace stays readable until the client removes
  the sandbox.
- Removing deletes the workspace, and changes neither the state nor its reason.
- A sandbox doesn't run its image's entry point, so no command's end ends it.
- The memory and disk limits act on commands, not on the sandbox.
- A sandbox that loses a control, such as its network's proxy, stops at once. The network closes rather than opens.

### Command (owned by the sandbox service)

| Attribute | Type and bounds |
|---|---|
| id | CommandId, a UUID v7 |
| sandbox | SandboxId |
| argv | The program and its arguments. No shell runs them, unless the program is a shell |
| state | CommandState: RUNNING, then one of EXITED, TIME_LIMIT, MEMORY_LIMIT, KILLED, SANDBOX_STOPPED or LOST |
| exit code | Set only when EXITED |
| output | The last 1 MiB of each output stream, and whether it was cut |

A command is a resource, because a build can run for minutes. A request held open until it ends breaks at any timeout
between the client and the service. A command whose program or working directory doesn't exist is refused before it starts. LOST
means that the service lost sight of the command and can't find its end.

### Sandbox key (owned by the sandbox service)

| Attribute | Type and bounds |
|---|---|
| id | SandboxKeyId, a UUID v7 |
| sandbox | SandboxId |
| expires | An instant no later than the sandbox's time limit, or none |

A sandbox key runs, reads and stops commands, and reads and writes files, in its own sandbox only. It ends when it's
revoked, when it expires, or when its sandbox stops. The service keeps only a hash of its secret, and shows the secret
once.

### Score and check outcome (owned by the checks component)

| Attribute | Type and bounds |
|---|---|
| id | ScoreId, a UUID v7 |
| run | RunId |
| scoring method | The plugin's name, version and content digest |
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
    Run "1" ..> "0..1" Sandbox : task sandbox, by id
    Run "1" ..> "0..1" Sandbox : agent sandbox, by id
    Sandbox "1" *-- "0..*" Command
    Sandbox "1" *-- "0..*" SandboxKey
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
   - A run's task, setup, images, sandbox settings and record format never change once they're recorded. Its final
     workspace never changes once it's recorded.
   - Its task sandbox and agent sandbox serve this run only. ACE removes both by the time the run ends, after storing
     the final workspace.
   - Its state moves only along the lifecycle above.
   - Exchanges are added only while it's RUNNING, in sequence order, and never changed.
   - A SCORED run has at least one score.
2. **A model server, with its models.** A model's context limit is the latest one found, with when it was found.
3. **A score, with its check outcomes.** It never changes once it's computed.
4. **A sandbox, with its commands and keys.** Its image, network policy and limits never change after it's created.
   It never runs with fewer controls than requested: the service refuses to start it instead (TK84), and stops it if a
   control is lost. A sandbox key works only in its own sandbox. A command never changes once it has ended.

## The contracts, version 1

| Contract | Between | In | Out |
|---|---|---|---|
| Agent contract | ACE and any agent, over A2A | An A2A task. It holds the task's statement, the task sandbox's id with a sandbox key for it, the recorded endpoint's address, and limits on turns and time. Later, ACE's answers and messages to the agent (TK23, M5) | The task's status as it changes, then a final state with the agent's summary: DONE, GAVE_UP, LIMIT_REACHED or ERROR |
| Sandbox contract | The sandbox service and its clients, such as ACE's core and the checks component. The agent uses a sandbox key | An image pinned by its digest, a network policy, limits, and the workspace as one archive | A sandbox id. Then commands with their state, output and exit code, and files read and written. At the end, the stopped sandbox's workspace as one archive, with its digest |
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
- **AD7 and AD8:** the agent's A2A server, which ACE already uses from M1, publishes an Agent Card, so a coding
  factory can use it too. The checks accept A2A tasks. Until sign-in (M20), these endpoints listen only on the local
  machine, or require a key.

## Changed by the owner's question on the agent contract (2026-12-22)

With a task file in and a result file out, ACE couldn't send the agent a message mid-run (TK23). It also couldn't
know the agent's state, or let the agent ask a question. So the owner chose A2A as the agent contract, in place of the process contract
([#753](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/753#issuecomment-7970327079)). The agent runs
an A2A server in its sandbox, which only the host machine reaches. ACE still measures everything at the recorded
endpoint and the task sandbox, never from the agent's own reports. M1 builds the start, the result and cancel.

## Changed by the sandbox API's review (2026-12-22)

The review panel of [agent-sandbox#1](https://github.com/StrGm-AI-Ltd/agent-sandbox/pull/1) found concepts that the
contract needed and the model lacked. The owner accepted every change:
- a sandbox, not a sandbox session, because other products use sandboxes and have no runs;
- commands and sandbox keys as entities of the sandbox service;
- each sandbox records the client that started it, and a client sees only its own;
- stopping comes before removing, so the final workspace is taken from a sandbox where nothing runs;
- the memory and disk limits act on commands, and a lease ends a sandbox whose client has gone;
- the agent image, and the sandbox settings copied into the run's record.

## Decided in the review (2026-12-22)

The owner answered the draft's four questions, and then two more: where the agent runs, and where the checks live.

| Question | The owner's answer | What follows from it |
|---|---|---|
| Where do the agent and the sandbox live? | In repositories of their own | The build enforces the boundary, because the agent can't reach ACE's code. A contract change then needs a release in two repositories. So each repository publishes its contract as a versioned artifact, and both sides run contract tests |
| How are plugins identified? | By a name and a version | Plugins are published artifacts, like libraries and images, not ACE's records. So they don't get a UUID v7. A plugin's name never changes once published. It starts with its publisher, such as `strgm-ai/accounting`, so two publishers can't use the same name |
| Which database does M1 use? | PostgreSQL | It fits the code conventions and the hosted ACE (M20). The cost falls on tinkerers, who must run a database. So the first release to tinkerers (M3) starts PostgreSQL with ACE in one command (AD2). Tests use Testcontainers |
| Which language is the agent written in? | Java | ACE has one stack, under one set of code conventions. M2 needs MCP and A2A, and both have official Java SDKs: MCP's under MIT, A2A's under Apache-2.0. The agent contract stays free of any language, so harness developers can bring agents written in any language |
| Where does the agent run? (question 5) | In a sandbox of its own | So ACE records every exchange, whoever wrote the agent (HD28). The agent's sandbox starts from the agent's own image, never the task's toolchain image, so the agent's Java never mixes with the task's tools. Each run then has two sandboxes. The macOS test measured about 160 MB for each idle sandbox, before the agent's Java virtual machine |
| Does the checks component get its own repository too? (question 6) | Yes, from M1 | The checks component owns scoring from M1, so it moves out of ACE's repository only once. M1 then has four repositories: ACE, the agent, the sandbox and the checks. Each publishes its contract as a versioned artifact |

**The repositories,** created on 2026-12-22 from StrGm AI's project template, under the Prosperity Public License 3.0.0:
[coding-agent](https://github.com/StrGm-AI-Ltd/coding-agent), [agent-sandbox](https://github.com/StrGm-AI-Ltd/agent-sandbox) and [code-checks](https://github.com/StrGm-AI-Ltd/code-checks).

**Decided by the owner on 2026-12-22, with the plugin answer:** a run record also keeps a digest of each plugin's content, as it does for
the toolchain image (HD29). A publisher can release the same version again with other content, and the digest shows
that.

**Decided by the owner on 2026-12-22, with the answer on where the agent runs:** the agent reaches the sandbox's API with a key that works
only for its own run's task sandbox. With it, the agent runs commands and reads and writes files there. It can't start a
sandbox, stop one or change a network policy. Without that limit, an agent could use the API to loosen its own sandbox.
