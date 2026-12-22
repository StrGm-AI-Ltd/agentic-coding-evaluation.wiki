# ACE v2 Sandbox Research

> Research for AD9, the sandbox as a separate solution, and for the riskiest assumption "A sandbox that works on macOS
> and Linux" ([#752](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation/issues/752)). Read on 2026-12-22. Each
> fact comes from the project's own pages. "Not stated" means those pages don't say.

## Summary

- **Recommendation:** adopt microsandbox behind ACE's own sandbox contract. Do this only after a throwaway experiment
  confirms it on macOS and on Linux. Keep Docker as a second adapter, for machines where microsandbox can't run.
- **Why microsandbox:** it's the only candidate that meets the main criteria together. It runs on macOS with Apple
  silicon and on Linux, and gives each sandbox its own micro virtual machine. It has a network allowlist, CPU and
  memory limits, and Docker inside a sandbox. Its licence is Apache-2.0, with SDKs in several languages.
- **What no candidate does:** none records every command, file access and network attempt (TK81). None promises to
  refuse to start when a control can't be applied (TK84). ACE's adapter has to add both.
- **The risks:** microsandbox calls itself beta, and a small team maintains it. Some of its facts below come from a
  summary of its page, not its exact words. The experiment has to confirm them.

## The criteria, from #752

1. It runs on the tinkerer's own machine, on macOS with Apple silicon and on Linux, with no GPU needed.
2. Nothing outside the task's workspace is reachable: the host's files, other runs' workspaces and credentials.
3. The network is closed by default, with an allowlist for each run.
4. It refuses to start when a control can't be applied.
5. It records every command, file access and network attempt.
6. Docker, Gradle and a database still work inside it.
7. It limits CPU, memory, disk and time.
8. Each task gets a fresh workspace that starts and ends quickly, with several running at once.
9. A contract that isn't tied to ACE drives it.
10. It can later run on a self-hosting team's cluster.
11. Its licence lets StrGm AI ship it with ACE, and it's actively maintained.

## The candidates

| Candidate | Platforms | Isolation | Network allowlist | Docker inside | Licence | Verdict |
|---|---|---|---|---|---|---|
| microsandbox | macOS (Apple silicon), Linux (KVM), Windows | A micro virtual machine for each sandbox | Allowed hosts and ports | Yes, with a guide | Apache-2.0 | Recommended. It calls itself beta |
| E2B, self-hosted | Linux with KVM. On a Mac, only inside a Linux virtual machine, on M3 or newer | A Firecracker micro virtual machine | Domain allow and deny lists | Not stated | Apache-2.0 | Second choice, for Linux servers. It sends a daily usage report unless that's turned off |
| sandbox-runtime | macOS (Seatbelt), Linux (bubblewrap), Windows (alpha) | Confinement by the operating system | Closed by default, with a domain allowlist | Only in a weaker mode | Apache-2.0 | Fails the Docker criterion. It calls itself a beta research preview |
| Docker | Linux. On a Mac, inside a virtual machine | Containers | Not built in | Only through the host's daemon, or privileged mode | Not stated on the page read | The fallback adapter. ACE v0.x uses it today |
| Apple container | macOS 26 on Apple silicon only | A lightweight virtual machine for each container | Not stated | Not stated | Apache-2.0 | macOS only |
| libkrun | Linux (KVM), macOS (Apple silicon), Windows (in development) | A library for micro virtual machines | Through a proxy, with no allowlist built in | Not stated | Apache-2.0 | The engine under microsandbox, too low-level to use alone |
| gVisor | Linux | A kernel in user space | None, or an external proxy | Not stated, though a tutorial exists | Apache-2.0 | A way to harden the Docker adapter on Linux |
| Firecracker | Linux with KVM | Micro virtual machines | Through its API, with no allowlist built in | Not stated | Apache-2.0 | Linux only. E2B is built on it |
| Kata Containers | Linux | A virtual machine for each pod | Not stated | Not stated | Apache-2.0 | For a cluster, later |
| Podman | Linux. On a Mac, inside a virtual machine | Containers | Not stated | Only in privileged mode | Apache-2.0 | Similar to Docker |
| bubblewrap | Linux | Namespaces and seccomp | Closed by default, with no allowlist | Not stated | LGPL-2.1 | Linux only |
| nsjail | Linux | Namespaces, cgroups and seccomp | By port | Not stated | Apache-2.0 | Linux only |
| Landlock | Linux 5.13 or newer | A kernel security module | By port | Not stated | Part of the kernel | Linux only |
| Docker Sandboxes | Not stated in detail | Micro virtual machines | Closed by default, with rules | Yes | Not stated | Excluded: its pages don't say it's open source. It's a useful design to learn from |
| SWE-ReX | Docker, or cloud services | Not stated | Not stated | Not stated | MIT | Not a sandbox by itself |
| OpenHands sandbox | Docker | Containers | Not stated | Not stated | MIT | Part of OpenHands, not a separate solution |
| Daytona | Not stated | Not stated | Not stated | Not stated | Not verified | Excluded: archived, because development moved to a private codebase in June 2026 |
| container-use | macOS, other platforms | Containers | Not stated | Not stated | Apache-2.0 | Excluded: archived on 2026-12-17 |

## microsandbox against the criteria

| Criterion | What its pages say |
|---|---|
| 1. macOS and Linux, no GPU | Met: "macOS: Apple Silicon", "Linux: KVM enabled" |
| 2. Nothing outside the workspace | Likely met by the virtual machine boundary. The experiment has to check the shared folders |
| 3. Closed network with an allowlist | Met with settings. The network is open by default, so ACE must pass a policy that denies by default. HTTPS to an allowed host needs TLS interception |
| 4. Refuses to start without its controls | Not stated. ACE's adapter has to check the controls before it starts a task |
| 5. Records every attempt | Not stated. ACE's adapter has to record commands and network attempts |
| 6. Docker, Gradle and a database inside | Met on macOS in the experiment: Docker with PostgreSQL, and a Gradle build with only Maven Central allowed |
| 7. Limits | CPU and memory are set in its examples. Disk and time limits are not stated |
| 8. Fresh and quick | "Average boot times under 100 milliseconds", measured on an M1 machine |
| 9. A contract not tied to ACE | A CLI, an MCP server, and SDKs for TypeScript, Python, Rust, Go and Ruby. No Java SDK, so ACE calls the CLI or a small service |
| 10. A cluster later | Not stated |
| 11. Licence and maintenance | Apache-2.0, about 9,500 stars. It calls itself beta |

## The throwaway experiment

The macOS half passed on 2026-12-22. Its results are on [ACE v2 Experiments](ACE-v2-Experiments).


It tests the riskiest assumption: a sandbox on macOS and Linux keeps an agent inside it. It must do so without breaking
the tools a coding task needs. The code is thrown away afterwards.

1. Install microsandbox on a Mac with Apple silicon, and on a Linux machine with KVM.
2. In a sandbox, build and test a small Gradle project that starts a PostgreSQL database in Docker.
3. Try to escape: read a file outside the workspace, reach a host that isn't on the allowlist, and reach the host's
   Docker.
4. Measure the time to start a sandbox, and the cost of running five at once.
5. Record what ACE's adapter would have to add for criteria 4 and 5.

It passes if every step works on both machines and every escape fails. If microsandbox fails, the experiment tries
E2B on Linux, and Docker with gVisor.

## Sources

- microsandbox: https://github.com/microsandbox/microsandbox
- E2B: https://github.com/e2b-dev/E2B, and its self-hosted runtime: https://github.com/e2b-dev/runtime
- sandbox-runtime: https://github.com/anthropic-experimental/sandbox-runtime
- Docker rootless mode: https://docs.docker.com/engine/security/rootless/, and Docker Sandboxes: https://docs.docker.com/ai/sandboxes/
- Apple container: https://github.com/apple/container
- libkrun: https://github.com/containers/libkrun
- gVisor: https://gvisor.dev/docs/
- Firecracker: https://github.com/firecracker-microvm/firecracker
- Kata Containers: https://github.com/kata-containers/kata-containers
- Podman: https://docs.podman.io/en/latest/
- bubblewrap: https://github.com/containers/bubblewrap
- nsjail: https://github.com/google/nsjail
- Landlock: https://docs.kernel.org/userspace-api/landlock.html
- SWE-ReX: https://github.com/SWE-agent/SWE-ReX
- OpenHands: https://docs.openhands.dev/usage/runtimes/overview
- Daytona: https://github.com/daytonaio/daytona
- container-use: https://github.com/dagger/container-use
