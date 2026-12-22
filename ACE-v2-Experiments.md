# ACE v2 Experiments

> The throwaway experiments for the riskiest assumptions on [ACE v2 User Stories](ACE-v2-User-Stories). Each one runs
> before its milestone is modelled, and its code is thrown away. Started on 2026-12-22.

| Assumption | Needed before | Status |
|---|---|---|
| Model servers report what they did | M1, the walking skeleton (HD28) | Blocked: the owner approved using oMLX while it runs, but its server is off |
| A sandbox on macOS and Linux keeps an agent inside | M2, reusable parts (AD9) | Passed on macOS on 2026-12-22. The Linux half runs before M2 is modelled |
| A few repeated runs are enough for a recommendation | M4, compare and recommend (TK5, TK6) | First evidence from v0.x: probably not. A proper test waits for model server time |
| The first scenario separates mid-size local models | M4 (TK74) | First evidence from v0.x: the harder task scores zero for most models. A proper test waits for model server time |
| A plan can be scored reliably | M9, my own tasks and plugins (HD10, TK16) | Not started. It runs before M9 is modelled |

## A sandbox on macOS and Linux

The research is on [ACE v2 Sandbox Research](ACE-v2-Sandbox-Research). It recommends microsandbox, after a hands-on test
on a Mac and on a Linux machine. The owner approved the Mac test, and moved the Linux half to before M2 is modelled.

**Results on macOS (2026-12-22).** microsandbox 0.8.7 ran on macOS 26.6 on Apple silicon, with 36 GB of memory. It
was installed for the test, then removed with its data.

| Test | Result |
|---|---|
| Start-up time | A warm sandbox started, ran a command and stopped in 0.34 seconds. The first run took 2.9 seconds, with the image download |
| Host files | Not visible. A mounted workspace worked, and a link inside it to the host's home folder led nowhere |
| Network with no policy | Open to the internet, closed to the host and to private networks. So ACE must always pass a policy that denies by default |
| Network allowlist | With deny by default and one allowed host, other hosts and the host's ports were blocked |
| HTTPS to an allowed host | It needs TLS interception, and the guest must trust the sandbox's certificate authority. Without both, HTTPS fails closed |
| Docker and a database inside | Docker started in 2 seconds, and PostgreSQL answered a query 2 seconds later. The host's Docker wasn't reachable |
| Gradle | A Gradle project built and passed its test, with only Maven Central allowed. Java needed the certificate authority imported first |
| Five sandboxes at once | Five sandboxes that each slept 4 seconds finished in 4.6 seconds, using about 820 MB of memory in total |

**What ACE's adapter has to do,** from these results:
- always start a sandbox with a policy that denies by default, and TLS interception on;
- put the sandbox's certificate authority into the toolchain image's trust store, and into Java's;
- record commands and network attempts itself, because microsandbox's logs don't cover them (TK81);
- check that the policy is in place before a task starts, and refuse to start without it (TK84).

**Not tested yet:** Linux, a Gradle build that starts PostgreSQL in Docker in the same sandbox, and long runs.

## Evidence from v0.x's recorded runs

The source is a copy of v0.x's local results database, read on 2026-12-22. It holds 45 runs, and no experiments.

- **Most runs were invalid.** Only 20 of the 45 runs were valid. In most invalid runs, the agent exited with an error
  (return code 2). In 14 runs, no request reached the model. So serving and harness failures were common (TK54, TK68).
- **One setup's score varied a lot.** The setup "Qwen3.8-27B-graft" on the task "L2_one_endpoint" had three valid runs.
  Its weighted scores ranged from 29.6 to 100, with a standard deviation of 35 points.
- **What that means for repeats.** At that spread, telling two setups apart needs many repeats. A gap of 20 points
  needs about 50 repeats of each setup. A gap of 30 points needs about 22. This assumes a two-sided test at 5%, with
  80% power.
- **What that means for the plan.** A few repeats of one task won't support a recommendation. Comparisons should pair
  setups task by task, use many tasks or levels, and score individual checks (TK5, TK62, TK74).
- **The harder task scored zero for most models.** On "L3p_point_in_time", most mid-size models scored zero on the
  functional checks. That supports a ladder of levels (TK74).

These findings are weak: three valid runs are too few to rely on. A proper test runs ten repeats of two setups, on the
first scenario, on the owner's model server.
