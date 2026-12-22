# ACE v2 Experiments

> The throwaway experiments for the riskiest assumptions on [ACE v2 User Stories](ACE-v2-User-Stories). Each one runs
> before its milestone is modelled, and its code is thrown away. Started on 2026-12-22.

| Assumption | Needed before | Status |
|---|---|---|
| Model servers report what they did | M1, the walking skeleton (HD28) | Partly, on oMLX on 2026-12-22. It reports tokens, timings and its cache. It doesn't report sampling values, and one endpoint's cache figures are wrong |
| Docker can limit a sandbox's disk | M1, the walking skeleton (the sandbox's Docker adapter) | Not started. The sandbox API requires a disk limit, and the review of agent-sandbox#1 found no proof that Docker applies one on macOS. Without it, the adapter refuses every sandbox |
| A sandbox on macOS and Linux keeps an agent inside | M2, reusable parts (AD9) | Passed on macOS on 2026-12-22. The Linux half runs before M2 is modelled |
| A few repeated runs are enough for a recommendation | M4, compare and recommend (TK5, TK6) | First evidence from v0.x: probably not. A proper test waits for model server time |
| The first scenario separates mid-size local models | M4 (TK74) | First evidence from v0.x: the harder task scores zero for most models. A proper test waits for model server time |
| A plan can be scored reliably | M9, my own tasks and plugins (HD10, TK16) | Not started. It runs before M9 is modelled |

## Model servers report what they did

The assumption: a model server reports the sampling values it applied, and how much of each prompt came from its cache
(TK49, HD30). On 2026-12-22, the test sent a few small requests to oMLX on the owner's Mac. It used two models:
Qwen3.5-9B, on oMLX's engine for vision models, and Qwen3.5-27B, on its batched engine. Each response was compared with
oMLX's own log.

**Results on oMLX:**

| What was checked | Result |
|---|---|
| Tokens | Every response reported its prompt and completion tokens |
| Timings | The OpenAI-style endpoint reported the time to the first token, the prefill time, the generation time and the total. The Anthropic-style endpoint reported no timings |
| Model load | The first request after a load reported the load time on its own: 17.5 seconds for the 27B model. The other timings leave it out |
| Cache, on the OpenAI-style endpoint | Correct. When the log showed 1,637 tokens reused, the response reported 1,637 cached tokens. The prefill took 0.4 seconds instead of 18.6 |
| Cache, on the Anthropic-style endpoint | Wrong. The log showed 1,637 tokens reused three times, and each response reported 0 |
| Cache reuse | The 27B model reused the cache on the next identical request. The 9B model reused it only after a pause of a few seconds. The cause isn't known |
| Sampling values | Never reported. oMLX has defaults of its own, such as a temperature of 1.0, and some models have their own settings. A response doesn't say which values applied |
| Context limits | The model list gives each model's limit, and each matched oMLX's settings for that model. A prompt of 70,212 tokens was accepted by a model listed at 262,144 tokens. oMLX's global setting of 65,536 tokens didn't refuse it |
| Response timing | For that long prompt, oMLX sent the response's headers after 2.4 seconds, and its body after 251 seconds. A 20-second read timeout never fired |
| Streaming | The first chunk is a keep-alive chunk, with "keepalive" as its model name and no text |
| Too little memory | oMLX refused to load the 27B model with HTTP 507 and a clear message. Its memory guard could free only 14.7 GB of the 14.9 GB needed |

**What ACE's model server adapters and recorded endpoint have to do,** from these results:
- record the sampling values that ACE sent as requested values, never as applied ones (TK49);
- know, for each kind of server, which reported figures they can trust. On oMLX, cache figures come only from the
  OpenAI-style endpoint (AD4, HD30);
- compare each reported cache figure with the prefill time, because a fast prefill with 0 cached tokens shows a wrong
  figure;
- keep a model's load time apart from the exchange's timings, so a load doesn't count as slow serving;
- time an exchange until its body ends, not until its headers arrive;
- give each exchange an overall time limit, because a read timeout can't catch a stalled oMLX;
- skip keep-alive chunks in a stream;
- treat HTTP 507 as a serving failure, not an agent failure (TK54).

**llama.cpp, from its documentation only.** Its server adds a `timings` object to each response. In it, `cache_n`
counts the prompt tokens reused from the cache, and `prompt_n` the prompt tokens processed. It returns its own extra
fields only in a debugging field, `__verbose`. Whether those fields include the sampling values isn't checked. The
sources are llama.cpp's server README and `tools/server/server-task.cpp`.

**Not tested yet:** llama.cpp itself, hosted endpoints, tool calls, several requests at once, and models that predict
several tokens at a time.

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
