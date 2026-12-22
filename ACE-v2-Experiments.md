# ACE v2 Experiments

> The throwaway experiments for the riskiest assumptions on [ACE v2 User Stories](ACE-v2-User-Stories). Each one runs
> before its milestone is modelled, and its code is thrown away. Started on 2026-12-22.

| Assumption | Needed before | Status |
|---|---|---|
| Model servers report what they did | M1, the walking skeleton (HD28) | Waiting: it needs the owner's word to use the production model server |
| A sandbox on macOS and Linux keeps an agent inside | M2, reusable parts (AD9) | The research is done. The hands-on test waits for the owner's approval |
| A few repeated runs are enough for a recommendation | M4, compare and recommend (TK5, TK6) | First evidence from v0.x: probably not. A proper test waits for model server time |
| The first scenario separates mid-size local models | M4 (TK74) | First evidence from v0.x: the harder task scores zero for most models. A proper test waits for model server time |
| A plan can be scored reliably | M9, my own tasks and plugins (HD10, TK16) | Not started. It runs before M9 is modelled |

## A sandbox on macOS and Linux

The research is on [ACE v2 Sandbox Research](ACE-v2-Sandbox-Research). It recommends microsandbox, after a hands-on test
on a Mac and on a Linux machine. The test needs two approvals: installing microsandbox on the owner's Mac, and the
choice of a Linux machine with KVM.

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
