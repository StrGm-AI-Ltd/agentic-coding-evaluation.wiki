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
| HD29 | A clean workspace and toolchain image for every run, recorded by its digest: the hash that names its exact content |

**The owner's decisions that shape M1:**
- **Every run has an owner, and records everything that produced it,** from M1.
- **A score records how it was computed,** and each run keeps its raw evidence, so it can be scored again.
- **M1's single scenario is built as ACE's first plugin.**
- **The agent's commands run in a Docker container, through the sandbox's contract.** microsandbox becomes the second
  adapter in M2.
- **The recorder never stores an API key or other credential.**
- **The agent, sandbox, checks and plugin contracts are versioned from their first release.**
- **The checks component owns everything that scores a final workspace.** ACE's core owns tasks, levels and runs.
- **Every record has a UUID v7 that never changes.** The record format is versioned from M1.

## The ubiquitous language

| Term | Meaning |
|---|---|
| Scenario | A plugin that offers coding tasks, such as coding an accounting system. Its author writes each task's statement, starting workspace, checks, check files and golden results. It's a package of files, named by its publisher, versioned, and recorded by its content digest |
| Task | One piece of coding work in a scenario. It has a statement, a starting workspace, a toolchain image and checks, and it names the scoring method that adds them up |
| Starting workspace | The files a task starts from: a repository at a fixed commit |
| Check | A test that decides whether one part of a task succeeded. It's worth a number of points. Its kind says how it decides. Version 1.0 of the checks contract has two kinds. A COMMAND check runs a command in a new sandbox from its image, and passes when the command exits with code 0. A COMPARE check also names its result: files, directories or the whole workspace. A comparison then runs in a second sandbox, with that result and the golden results, and never runs the workspace's code. New kinds come in minor versions, such as a test report (HD25) or a judge model (HD20) |
| Golden result | What a correct solution produces, which a COMPARE check's comparison compares against. Golden results reach only a comparison's sandbox, never a sandbox where the workspace's code runs |
| Check files | The held-out tests: files that a task's checks need and the agent never sees during its run. Only a check that asks for them gets them. They sit read-only beside the workspace while that check runs, so its code can read them but can't change them |
| Checks client | A product that asks the checks component for scores, with a client key of its own, such as ACE's core or a coding factory. It sees only its own scores |
| Ceiling | The operator's limit on what a score may name. It lists the hosts that a check's allowlist (the hosts that its sandbox may reach) may name. It also lists the registries that a check's image may come from. Without a hosts' ceiling, no check reaches any host. Without a registries' ceiling, no check starts |
| Harness | The agent's code around the model: its prompts, tools, loop and compaction |
| Agent | The program that does a task, using a model through a harness. ACE's own agent is a separate solution |
| Agent contract | How ACE gives an agent a task, follows it, steers it and gets its result. It's a profile of A2A 1.0, with the agent as its server. It's versioned, and the two sides negotiate its minor version |
| Status update | One status event of the agent's A2A task: its state, which may stay the same, its time, and the agent's optional message about its progress. ACE records them in the run's record, up to a limit |
| Reported outcome | What the agent says about its task in its result. Version 1.0 has DONE, GAVE_UP and LIMIT_REACHED. ACE records any other outcome as it is, and the run then fails. ACE records it with the agent's summary, and never scores either |
| Model server | A program or a service that serves models through an API, such as llama.cpp, oMLX or a fake server |
| Model | A model as one model server offers it, with its name and context limit |
| Context limit | The largest prompt, in tokens, that a model accepts on its server |
| Setup | A model, a harness and their settings. Two runs with the same setup are repeats |
| Run | One setup working on one task, from the start to the score |
| Owner | The person a run belongs to. Until sign-in arrives (M20), it's the machine's one local user |
| Recorded endpoint | ACE's proxy between the agent and the model server. It records every exchange |
| Exchange | One request to a model and its response, with timings and token counts |
| Turn | One exchange that the agent starts, as ACE counts it at the recorded endpoint, failed requests included. A limit on turns is a limit on exchanges, so it means the same for every agent (HD28). A request for the list of models isn't a turn. After the last turn, the endpoint refuses every request to a model. A refused request reaches no model server, so it's neither an exchange nor a turn |
| Sandbox service | The separate solution that starts sandboxes and runs commands in them (AD9). Its clients reach it only through the sandbox's contract |
| Sandbox client | A product that starts sandboxes with a service key of its own, such as ACE's core or the checks component. It sees only its own sandboxes |
| Sandbox | One isolated place, started from an image with a network allowlist (the hosts that it may reach) and limits. Commands run in it, on its workspace. It knows nothing of runs |
| Task sandbox and agent sandbox | A run's two sandboxes. The agent's commands run in the task sandbox, and the agent itself runs in the agent sandbox. TK95 opens a run's result later in a new sandbox (M7) |
| Toolchain image | The image that a task sandbox starts from, with the tools a task needs. It's recorded by its name and digest |
| Agent image | The image that an agent sandbox starts from, with the agent in it. It's recorded by its name and digest |
| Workspace | The files inside a sandbox that its commands work on. In a task sandbox, they're the task's files |
| Command | One program with its arguments, run in a sandbox without a shell. It has a state, an exit code once it exits, and the end of its output |
| Sandbox key | A key that works in one sandbox only, to run commands and to read and write files. It ends when it's revoked or expires, or when its sandbox stops |
| A2A key | The key that ACE makes for each start of an agent, and passes in the agent's environment. The agent refuses any A2A request without it, except a request for its Agent Card. ACE never records it |
| Endpoint key | The key that a run's agent sends to the recorded endpoint. It works for that run only, and only while the run is RUNNING. The endpoint finds the run by it |
| Final workspace | The workspace that an agent leaves when its work ends, as one archive recorded by the archive's digest. Checks score that archive. In ACE, it's the task sandbox's workspace once the agent's task or its command has ended, and every process in that sandbox has ended. ACE stores the archive, and TK95 opens it. A coding factory sends its own (AD5) |
| Check outcome | One check's verdict in one score, with its points, a failure category and evidence. Its feedback is for the user who started the run, never for the agent |
| Verdict | What one check decided in one score: PASSED or FAILED. NOT_ATTEMPTED when the check couldn't run for a reason outside the final workspace |
| Score | The total of the check outcomes for one final workspace, computed by one scoring method at one version |
| Scoring method | The rules that turn check outcomes into a score. It's a plugin, and it's versioned |
| Run record | Everything that produced a run and its result, in a format that's versioned |

## The parts, and who owns what

| Part | Owns | Refers to |
|---|---|---|
| ACE's core | Runs, setups, model servers and their models, scenarios as installed, run records, each run's stored final workspace, and a copy of each ended score | Sandboxes, scores and the agent's A2A task, by id |
| The agent | Its own loop, tools and plugins (TK24, later), and its A2A tasks, with their status messages and artifacts | The run, by an id it's given; it never reads ACE's data |
| The sandbox service | Sandboxes, with their workspaces, read-only files, network policies, limits, commands and sandbox keys, and the client that started each one | Images, by name and digest. It knows nothing of runs, tasks or agents |
| The checks component | Scores, with their check outcomes, and scoring methods | What it scores, by the client's correlation id (ACE's run id). The final workspace, the check files and the golden results, by digest. Each check's sandbox, by id, until it's removed |
| The recorded endpoint | Exchanges, as it records them for a run | The run and the model server, by id |

**Rules for every part:**
- A part refers to another part's entity by its id only. The one exception is ACE's copy of an ended score, which can't
  go stale, because an ended score never changes. There are no shared tables between parts.
- **Who owns a task's checks** (the owner, 2026-12-26): the scenario's author writes a task's checks and golden results,
  in the scenario plugin. ACE's core passes them with each score's request. The checks component runs them, and keeps
  them for that score.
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
| setup | Setup: the model, the harness and the harness's settings. The model is a ModelRef: the model server's id, the model's name, and the context limit that the agent is given. The harness is the agent image, below. Its settings are the limits on turns and time that the agent is given |
| toolchain image | ImageReference: the image's name pinned by its digest, such as `ghcr.io/strgm-ai/jdk21@sha256:…` |
| agent image | ImageReference, the same way. It's the setup's harness, so two runs with different agent images are never repeats |
| task sandbox | SandboxId: the sandbox where the agent's commands run |
| agent sandbox | SandboxId: the sandbox where the agent itself runs |
| sandbox settings | For each of its two sandboxes, the network policy and limits that the sandbox service applied, copied from its answer. The service keeps a removed sandbox's record only for a while |
| final workspace | WorkspaceDigest: the SHA-256 digest of the archive that ACE stores, written `sha256:` and 64 hex digits. Over HTTP it travels as RFC 9530's Repr-Digest. It's the run's raw evidence: checks score that archive, and TK95 opens it |
| record format version | A positive integer, set when the run is created |
| state | RunState, below |
| failure | FailureReason, set only when the state is FAILED |
| failure detail | A text for people that says what went wrong, such as "the agent wasn't ready within 60 seconds". Set only when the state is FAILED. It never holds a key |
| reported outcome | ReportedOutcome: up to 64 capital letters, digits and underscores, as the agent sent it. Set only when the agent's task ended with a result |
| summary | The agent's own words about what it did, at most 20,000 characters. Set only with a reported outcome |
| contract version | The agent contract's version that ACE and the agent agreed on, such as 1.0. Set once ACE has read the agent's card |
| agent's task | The A2A message's id, stored before ACE sends the task, and the A2A task's id, from the stream's first event. ACE finds the task again with them, after a lost stream |
| stream record | Whether ACE cut the agent's stream at 1 MiB, and kept only the changes of state after that. Also whether a gap after a lost stream stayed unfilled |
| other artifacts | The agent's artifacts other than its result, within the stream's 1 MiB. Version 1.0 doesn't read them |
| created, started and ended | Instants, in UTC |
| wall time | A duration, from started to ended |
| scores | Copies of the run's scores, taken from the checks component once each has ended. An ended score never changes, so a copy can't go stale |

**Its lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PREPARING: start
    PREPARING --> RUNNING: sandboxes ready, agent's A2A task started
    RUNNING --> SCORING: agent's task ended with a result
    SCORING --> SCORED: score computed
    PREPARING --> FAILED
    RUNNING --> FAILED
    SCORING --> FAILED
    SCORED --> [*]
    FAILED --> [*]
```

**Starting and ending the agent:** ACE starts the agent's A2A server as a command in the agent sandbox, with `A2A_URL`
and an A2A key. Then it sends the agent the task over A2A. The agent has finished when its A2A task ends with a result:
COMPLETED with DONE, or REJECTED with GAVE_UP or LIMIT_REACHED. Any other end fails the run:

- the task ends COMPLETED without a result, or with a result whose outcome isn't DONE;
- the task ends REJECTED with a result whose outcome isn't GAVE_UP or LIMIT_REACHED;
- the task ends FAILED, CANCELED, or REJECTED with no result;
- the agent answers with only a message, and no task;
- the task enters an interrupted state, where it waits for input;
- the task reaches a state that version 1.0 doesn't allow, or one that ACE doesn't know;
- after a lost stream, the agent doesn't know the task;
- the agent's command ends by itself.

When ACE cancels the agent's task, it revokes the agent's sandbox key and endpoint key. After that, the agent can't
change the workspace or call the model. Once the agent's task or its command has ended, ACE revokes both keys, if it
hasn't yet. Then it stops both sandboxes, which ends every process in them. It takes the final workspace from the
stopped sandbox, stores the archive and records its digest. It removes both sandboxes by the time the run ends.

**FailureReason** is one of SANDBOX_FAILURE, SERVING_FAILURE, AGENT_FAILURE, SCORING_FAILURE, TIME_LIMIT and
ACE_FAILURE. ACE_FAILURE means that ACE itself failed. For example, ACE stopped renewing a sandbox's lease, so the
sandbox stopped with LEASE_EXPIRED. Or ACE restarted during the run, in M1. A run stopped by a serving failure or by
ACE's own failure doesn't count in the success rate (TK54, later). A run whose sandbox ends FAILED fails with
SANDBOX_FAILURE. A run whose sandbox reaches its own time limit fails with TIME_LIMIT. When the memory limit kills one
of the agent's commands, the agent deals with it, and the run doesn't fail because of it.

ACE takes a run's cause from its own evidence, never from the agent's message, and whatever the agent's end. So a run
fails with one of these causes when ACE saw it, even when the agent's task ended with a result:

- SERVING_FAILURE, when the recorded endpoint saw the model server crash, run out of memory or restart (TK54). An
  exchange that ended with an error isn't enough on its own;
- SANDBOX_FAILURE, when a sandbox ended FAILED, or the agent's command was LOST. One exception: the agent's sandbox
  failed with IMAGE_LABELS_TOO_LARGE. Then the agent image's author is at fault, so the run fails with AGENT_FAILURE;
- ACE_FAILURE, when a sandbox stopped because its lease lapsed, or ACE restarted during the run;
- TIME_LIMIT, when a sandbox or the agent's command reached its time limit, or when the agent overran its own and ACE
  cancelled it.

Otherwise, a run fails with AGENT_FAILURE when its agent fails as above, or fails to start. It fails to start when its
image's start command isn't valid, or it isn't ready within 60 seconds. It also fails to start when:

- its card fails ACE's checks;
- it accepts a request without its A2A key;
- it shares no minor version with ACE;
- it refuses the task as invalid.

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

### Status update (part of a run)

| Attribute | Type and bounds |
|---|---|
| run | RunId |
| sequence | A positive integer, in the order that the agent sent them |
| state | The A2A task's state, as sent |
| sent | An instant, from the agent's status |
| message | At most 4,000 characters of text, with every key removed. It's never read as Markdown or HTML |
| filled in | Whether ACE read it later from the task's history, after a lost stream |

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
| resolved image digest | The digest of the image that ran on the machine's platform, once the image is pulled |
| network policy | Closed by default, with an allowlist of hosts and ports. An agent sandbox allows only the recorded endpoint and the sandbox's own API. A task sandbox allows only the hosts that its task lists, such as a package repository |
| limits | CPU, memory, disk, time and processes, each with a default from the service's configuration |
| inbound port | One port inside the sandbox that only the host machine reaches, or none. An agent sandbox's A2A server listens on it, and TK95 uses it in M7 |
| image labels | The labels of the image at its digest, once it's pulled (the sandbox API 1.1.0). ACE reads the agent's start command there. The service knows nothing of what they mean. At most 256 labels; a name holds at most 256 characters, a value at most 65,536, and all labels at most 1 MiB. An image over a limit makes the sandbox FAILED, with IMAGE_LABELS_TOO_LARGE |
| read-only files | The digest of one archive at `/read-only`, outside the workspace (the sandbox API 1.2.0). The client asks for them when it starts the sandbox, and places them once, before any command. No process in the sandbox, root included, can change, add, remove or rename anything there. Code can still read them, and code in the same command can skip them or set its own exit code. The checks component puts a task's check files there |
| state | SandboxState, below |
| stop reason | SandboxStopReason: CLIENT, TIME_LIMIT or LEASE_EXPIRED, set only when STOPPED |
| failure reason | SandboxFailureReason: IMAGE_UNAVAILABLE, IMAGE_LABELS_TOO_LARGE, START_FAILED, CONTROL_LOST or UNEXPECTED_EXIT, set only when FAILED |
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
- A sandbox doesn't run its image's entry point (the program that an image starts by default), so no
  command's end ends it.
- The memory and disk limits act on commands, not on the sandbox.
- A sandbox that loses a control, such as its network's proxy, stops at once. The network closes rather than opens.

### Command (owned by the sandbox service)

| Attribute | Type and bounds |
|---|---|
| id | CommandId, a UUID v7 |
| sandbox | SandboxId |
| argv | The program and its arguments. No shell runs them, unless the program is a shell |
| environment | Variables added for this command only, such as the agent's port, address and key. The service never shows their values |
| time limit | How long the command may run, at most its sandbox's remaining time. Then the service ends it with TIME_LIMIT. The default is 600 seconds |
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
| client | The checks client that asked for it |
| correlation id | The client's own id for what it scores. ACE's core sets it to the run's id. Several scores may share one |
| state | ScoreState: PENDING, RUNNING, COMPUTED, FAILED or CANCELED |
| checks | The checks as the client gave them: each one's id, name, description, kind, points, time limit, image and command. A COMPARE check adds its result's paths and its comparison's image and command. An image is an ImageReference: its name pinned by its digest. Each check also says what it verifies, gives its author's message for a failure, and has a disclosure: FULL or SUMMARY, with SUMMARY the default. Each says whether it needs the check files, and may name its sandbox's limits. Each has its own allowlist: the hosts that its sandbox may reach, empty by default, within the ceiling. The checks component checks the allowlist and the image against the ceiling again each time that it starts the check's sandbox |
| final workspace | The final workspace's digest and its declared size |
| check files | The check files' digest and declared size. Empty when the task has none |
| golden results | The golden results' digest and declared size. Empty when the task has none |
| scoring method | The plugin's name, version and content digest, pinned when the score is created |
| API version | The minor version of the checks API that created the score. A request that names an older minor version gets SCORE_NEEDS_NEWER_VERSION, never a score with parts left out |
| archives due | When a PENDING score's declared archives must have arrived: the configured time, 10 minutes by default, from the score's creation. It survives a restart, since the score holds its reserved bytes until then |
| awaiting archives | The declared archives that haven't arrived. A FAILED score keeps the list that it failed with |
| check outcomes | For each check: its id, its verdict and its points. The verdict is PASSED, FAILED or NOT_ATTEMPTED. Points got is a number, beside the points possible. Each outcome also records its sandbox's applied limits, its image's resolved digest and its evidence. The applied limits and the resolved digest are absent when no sandbox started |
| all checks attempted | Whether every check was attempted. Set once it's COMPUTED |
| total | A percentage, from 0 to 100. Set once it's COMPUTED |
| failure reason | Why it FAILED: INPUTS_NOT_RECEIVED, ARCHIVE_REFUSED, NO_CAPACITY or INTERNAL_ERROR. Set only when it FAILED |
| created and ended | Instants, in UTC |

A check outcome's evidence is how its command ended, when it started and ended, and its exit code when it EXITED. It
also holds the end of its standard output and of its standard error, at most 64 KiB each once written as JSON. For
each stream, it records the total bytes and whether the stream was cut. A command that ended with TIME_LIMIT or MEMORY_LIMIT makes the check
FAILED. The evidence is absent when the check wasn't attempted, or when its command couldn't start.

A NOT_ATTEMPTED outcome gives its reason: SANDBOX_FAILURE, IMAGE_UNAVAILABLE, NO_CAPACITY, CHECK_NOT_RUNNABLE or
CANCELED. Such a check counts 0 of its points.
- CHECK_NOT_RUNNABLE: the check can't run as written on this machine. Its program isn't in its image, or the ceiling no
  longer allows its image or a host of its allowlist. A program whose path starts with `/workspace/` is the final
  workspace's fault, so that check FAILED instead.
- SANDBOX_FAILURE: the sandbox service couldn't run the check, or lost its sandbox. A 503 with RUNTIME_UNAVAILABLE, or
  no answer at all, ends here too, after the configured wait. NO_CAPACITY is only for a shortage of sandboxes.
- After any reason but CANCELED, the score is still COMPUTED, with `all checks attempted` false. CANCELED comes only
  when the score is canceled, and that score ends CANCELED, without a total.

Each archive's digest (the hash that names its exact content) comes with its declared size. When a score is created,
the checks component first refuses a
size that no wait can make fit, with ARCHIVE_TOO_LARGE. That's an archive over the upload's limit, or archives over the
client's whole byte quota or over the store's size. Then it reserves the bytes from its client's quota and from its
store. If it can't do that now, it refuses the score at once, with QUOTA_EXCEEDED or STORE_FULL. An upload longer or
shorter than its declared size gets DIGEST_MISMATCH. The bytes are freed when the score's archives are deleted. At
startup, the checks component deletes the archives of every ended score that still has them.

A failed check's outcome also gives its failure category. Either its command failed, it ran out of time or memory, or
its result differed from the golden one. It carries the author's message for a failure. For a SUMMARY check, the
evidence is absent: the checks component neither returns nor keeps it. A FULL check's evidence may hold anything that
its sandbox holds, check files included, so its author chooses FULL with that in mind. A check that asks for the check
files can't be FULL, because a test runner prints each failed test's name and expected values. So the user who started the run learns what
failed and how, without the held-out tests' names or values. That user then adjusts the next run's parameters.

```mermaid
stateDiagram-v2
    [*] --> PENDING: client asks for a score
    PENDING --> RUNNING: its declared archives have arrived, and it has room
    RUNNING --> COMPUTED: every check has an outcome
    PENDING --> FAILED: an archive missing by its deadline, or refused, or no room in time
    RUNNING --> FAILED
    PENDING --> CANCELED: client cancels, or the client is removed
    RUNNING --> CANCELED: client cancels, or the client is removed
    COMPUTED --> [*]
    FAILED --> [*]
    CANCELED --> [*]
```

A score has room when its client runs fewer scores than the configured number for a client. When the operator removes
a client, that client's unfinished scores end CANCELED at the next start, and the reason's text says so. Its ended
scores are deleted then, so a later client of the same name can't read them. A score canceled while PENDING has no
outcomes.

A score never changes once it has ended. Scoring a run again makes a new score, and the run keeps its raw evidence for
that. The checks component deletes a score's archives when the score ends, and keeps only their digests and
declared sizes. It keeps the
score itself for a stated retention, for the work in progress. ACE's run copies its score once the score has ended, so
the run's record keeps it for good. The copy can't go stale, because an ended score never changes. Each check runs in a
new sandbox, from the final workspace, so one check's code can't change what the next check sees.

### How they relate

```mermaid
classDiagram
    Run "1" --> "1" Setup
    Run "1" --> "1" TaskRef
    Run "1" *-- "0..*" Exchange
    Run "1" *-- "0..*" StatusUpdate
    Run "1" ..> "0..1" Sandbox : task sandbox, by id
    Run "1" ..> "0..1" Sandbox : agent sandbox, by id
    Sandbox "1" *-- "0..*" Command
    Sandbox "1" *-- "0..*" SandboxKey
    Run "1" ..> "0..*" Score : by id
    Setup "1" --> "1" ModelRef
    Setup "1" --> "1" ImageReference : harness, the agent image
    ModelRef "1" ..> "1" ModelServer : by id
    ModelServer "1" *-- "0..*" Model
    Score "1" *-- "0..*" CheckOutcome
    TaskRef "1" ..> "1" Task : scenario plugin
```

## The aggregates and their invariants

1. **A run, with its exchanges and its agent's status updates.**
   - A run's task, setup, images, sandbox settings, record format and contract version never change once they're
     recorded. Its final
     workspace never changes once it's recorded.
   - Its task sandbox and agent sandbox serve this run only. ACE removes both by the time the run ends, after storing
     the final workspace.
   - Its state moves only along the lifecycle above.
   - Exchanges are added only while it's RUNNING, in sequence order, and never changed.
   - Status updates are added only while it's RUNNING, in the order that the agent sent them, and never changed. Past
     1 MiB of the agent's stream, only the changes of state are added.
   - The agent's time limit starts when ACE sends the task. That limit, plus 60 seconds, ends no later than the agent's
     command's time limit and both sandboxes' time limits. The agent's sandbox key expires then too. Those other clocks
     start earlier, so ACE sets each limit from that moment, not as a plain duration. So an agent that reaches its
     limit can still report LIMIT_REACHED, and ACE can still cancel it.
   - A SCORED run has at least one score.
2. **A model server, with its models.** A model's context limit is the latest one found, with when it was found.
3. **A score, with its check outcomes.** Its state moves only along its lifecycle. A PENDING score has no outcomes,
   and neither has a score canceled while PENDING. A check's outcome never changes once it's recorded, even across a
   restart of the checks component. Its archives' declared bytes stay reserved until it ends. It never changes once it
   has ended.
4. **A sandbox, with its commands and keys.** Its image, network policy and limits never change after it's created.
   Its read-only files never change once they're placed.
   It never runs with fewer controls than requested: the service refuses to start it instead (TK84), and stops it if a
   control is lost. A sandbox key works only in its own sandbox. A command never changes once it has ended.
5. **A checks client's reservations.** A client's unfinished scores never exceed its configured number. Their
   declared bytes never exceed its configured bytes. The declared bytes of all unfinished scores never exceed the
   store's configured size. So the checks component refuses to start when the clients' byte quotas add up past it.
   A score's creation checks and reserves in one step, so two scores created at the same moment can't both take the
   last bytes.

## The contracts, version 1

| Contract | Between | In | Out |
|---|---|---|---|
| Agent contract | ACE and any agent, over A2A ([coding-agent#1](https://github.com/StrGm-AI-Ltd/coding-agent/pull/1)) | A message that starts an A2A task. Its data part holds a correlation id, which is ACE's run id, and the task's statement. It names the task sandbox by the sandbox API's address, the sandbox's id and a sandbox key for it. It names the model by the recorded endpoint's address, the model's name, its context limit and an endpoint key. It ends with the limits on turns and time. Later, ACE's answers and messages to the agent (TK23, M5), in a minor version | The task's status as it changes, then one of A2A's final states. COMPLETED holds a result with the reported outcome DONE and the agent's summary. REJECTED holds a result with GAVE_UP or LIMIT_REACHED, or only a message when the agent refused the task. FAILED holds a message. CANCELED follows ACE's cancel |
| Sandbox contract | The sandbox service and its clients, such as ACE's core and the checks component. The agent uses a sandbox key | An image pinned by its digest, a network policy, limits, the workspace as one archive, and read-only files as another | A sandbox id. Then commands with their state, output and exit code, and files read and written. At the end, the stopped sandbox's workspace as one archive, with its digest |
| Checks contract | A checks client, such as ACE's core, and the checks component | A correlation id, the task's checks and a scoring method. Each check has its disclosure and its own allowlist. Up to three archives come too: the final workspace, and the check files and golden results when the task has them. Each archive comes with its digest and declared size | A score that a client waits on, then each check's outcome and the total |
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
- **AD5:** the checks component runs on its own, and scores a final workspace through the checks contract.
- **AD6:** the agent takes tools from MCP servers through configuration. ACE records the calls through a recording MCP proxy.
  A run's MCP servers are a harness setting. So ACE gives them to the agent in the task, in a minor version of the
  agent contract.
- **AD7 and AD8:** the agent's A2A server, which ACE already uses from M1, publishes an Agent Card, so a coding
  factory can use it too. The checks accept A2A tasks. Until sign-in (M20), these endpoints listen only on the local
  machine, and require a key.

## Changed by the scenario plugin's contract plan (2026-12-26)

The owner approved PR 5a's plan on 2026-12-26:
[comment 8080736097](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/753#issuecomment-8080736097).
- **A scenario plugin is a package of files, with no code.** Its author writes each task's statement, starting
  workspace, toolchain image, checks, check files, golden results and scoring method.
- **Each task names its scoring method,** so every run of a task is scored the same way.
- **Who owns a task's checks:** the scenario's author writes them, ACE's core passes them with each score's request,
  and the checks component runs them and keeps them for that score.

## Changed by the review of the first fix PR for the scores (2026-12-26)

The owner answered four choices from the review of code-checks#6 on 2026-12-26:
[comment 8083757941](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/753#issuecomment-8083757941).
- **A check that asks for the check files can't be FULL.**
- **ARCHIVE_TOO_LARGE** answers a declared size that no wait can make fit. QUOTA_EXCEEDED and STORE_FULL mean no room
  now.
- **The reservation holds.** The store has a configured size, and a score's creation checks and reserves in one step.
  Bytes are freed when a score's archives are deleted, and a PENDING score's deadline survives a restart.
- **A new aggregate: a checks client's reservations,** whose rules span all of a client's unfinished scores.

## Changed by the second review of the checks API's scores (2026-12-26)

The owner approved the second fix plan for PR 3b on 2026-12-26:
[comment 8074756187](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/753#issuecomment-8074756187).
- **Each check has its own allowlist,** empty by default, within the operator's ceiling. It's checked against the
  ceiling again each time that the check's sandbox starts. The score has no allowlist of its own.
- **Each archive comes with its declared size,** and the score reserves those bytes from its creation until it ends.
- **A new NOT_ATTEMPTED reason, CHECK_NOT_RUNNABLE,** for a check that can't run as written on this machine.
- **A removed client's scores end CANCELED,** and its ended scores are deleted at the next start.
- **A check gets the check files only if it asks.** A verdict and a ceiling are now terms of their own.

## Changed by the review of the checks API's scores (2026-12-25)

The owner approved the fix plan for PR 3b on 2026-12-25:
[comment 8053527031](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/753#issuecomment-8053527031).
- **ACE's run copies its score once the score has ended.** The checks component keeps scores only for the work in
  progress, and deletes their archives when they end.
- **A refused archive fails its score at once,** with ARCHIVE_REFUSED. A score needs room before it runs, and a check
  that waits too long for a sandbox is NOT_ATTEMPTED with NO_CAPACITY.
- **A score records the API version that created it,** its archives' deadline, and each check's applied limits.
- **New names:** final workspace, verdict, all checks attempted, and a command's state, start and end in place of its
  duration.

## Changed by the feedback for the user (2026-12-25)

The owner approved the amendment to PR 3c on 2026-12-25:
[comment 8051257042](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/753#issuecomment-8051257042).
- **A score's feedback is for the user who started the run,** who adjusts the next run's parameters. It's never for
  the agent.
- **A check says what it verifies,** and gives its author's message for a failure.
- **Each check has a disclosure,** FULL or SUMMARY. SUMMARY is the default, and withholds the evidence.
- **A failed check's outcome gives its failure category.**

## Changed by the review of the checks API's frame (2026-12-25)

The owner approved the fix plan on 2026-12-25:
[comment 8044131762](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/753#issuecomment-8044131762).
The review had found that the agent's code would run beside the check files. The owner chose to harden version 1.0:
- **"Final workspace" covers a coding factory's workspace too.** "Finished workspace" goes.
- **A check has a kind:** COMMAND, or COMPARE, whose comparison runs in a second sandbox.
- **A check's image is an image reference,** its name pinned by its digest.
- **A checks client holds a client key.**
- **Check files are the held-out tests,** read-only beside the workspace. Golden results reach only a comparison.
- **The checks' A2A endpoints, in M2,** listen on the local machine and require a key.

## Changed by the checks API's plan (2026-12-24)

The owner approved PR 3's plan on 2026-12-24. Its six model changes follow. The plan:
[comment 8031373743](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/753#issuecomment-8031373743).
- **The score has a lifecycle:** PENDING, RUNNING, then COMPUTED, FAILED or CANCELED. It never changes once it has
  ended.
- **A correlation id replaces the run.** A coding factory has no ACE run (AD5), so the client names what it scores.
- **The score keeps what produced it:** its client, the checks as given, both archives' digests and the allowlist.
- **Two new terms:** check files, and checks client.
- **A check, in version 1.0,** is a command in a new sandbox from its image. The owner chose a new sandbox per check.
- **A check outcome's evidence** is the exit code, the duration and both outputs' ends. NOT_ATTEMPTED has a reason.

## Changed by the agent contract's review (2026-12-23)

The review of the agent contract, version 1.0.0 ([coding-agent#1](https://github.com/StrGm-AI-Ltd/coding-agent/pull/1)),
changed the model. The owner approved its fix plan
([#753](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/753#issuecomment-7976365815)). The changes:

- **An error is no longer an outcome.** A task that went wrong ends FAILED. Only DONE ends COMPLETED, because A2A
  defines COMPLETED as success. GAVE_UP and LIMIT_REACHED end REJECTED with the result, and such a run is still scored.
- **Only a task that ends with a result leads to scoring.** Every other end fails the run, with a cause from ACE's own
  evidence.
- **The task names more:** the run, by a correlation id; the sandbox API's address; and the model's name, context limit
  and endpoint key.
- **New terms:** turn, status update, reported outcome, A2A key and endpoint key.
- **The run records more:** its status updates, the reported outcome, the summary, the failure detail and the
  contract's version. Its setup is defined in M1's terms.
- **A command has an environment and a time limit,** and the agent's time limit ends at least 60 seconds before the
  others.
- **A sandbox reports its image's labels,** from the sandbox API 1.1.0
  ([agent-sandbox#3](https://github.com/StrGm-AI-Ltd/agent-sandbox/pull/3)).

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
