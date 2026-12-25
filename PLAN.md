# Plan: agent-regression-gate

Written 2026-12-25. Status: nothing built. A changed decision updates this file in the same PR.

## 1. Goal

When an AI agent fails in a way that matters, make sure a later prompt or model change cannot bring that failure back unnoticed.

Users: developers with a tool-calling agent and a test suite in CI.

**Success:** on a demo agent with planted bugs, a planted bug that returns in at least 10% of runs is blocked at least 95% of the time, and harmless changes are rarely blocked. Both rates are published, with the run counts behind them.

## 2. What already exists

The field is crowded.

| Tool | Covers | Leaves open |
|---|---|---|
| [replayd](https://pypi.org/project/replayd/) | Saves failed runs and replays them after a change | Shows a saved test failing then passing in its examples; we found nothing that requires it |
| [ciagent](https://pypi.org/project/ciagent/) | Repeats a suite, shows which verdicts flip, audits AI judges | We found no accept-or-reject step for a new case |
| [EvalView](https://pypi.org/project/evalview/0.5.0/) | Compares runs with a saved baseline, blocks in CI | Not checked in detail |

Nothing here was run, and only the start of the replayd and ciagent pages was read. M0 runs the first two on the demo agent. **If either already does both parts below, stop and contribute there instead.**

The two parts that justify a new tool:

1. **Red before green.** A case is accepted only after its verdict was `block` on the bad version and `pass` on the good one, under the same rules and run counts as the gate.
2. **Three answers.** `inconclusive` is a real result, with the number of runs that would settle it.

## 3. How it works

**Case file** (one JSON file per failure, reviewed like code): the input, the recorded tool responses, the checks, the bad and good version ids, and the proof result.

**Checks, all decided by code:** a tool was or was not called; its arguments match; calls happened in order; the output matches a pattern or JSON schema; the number of calls stayed under a limit. No AI judge in the first release.

**Recorded tools:** the agent gets saved responses, so nothing real happens during a test. A call with no saved response makes the run `invalid`. It never counts as a pass.

**Verdicts.** Each case is one of two kinds:

| Kind | Meaning | Rule |
|---|---|---|
| `never` | Must not happen even once, such as a refund without approval | One failing run blocks. Pass needs enough clean runs to rule out the case's tolerated failure rate (default 10%, so 29 runs); fewer is inconclusive |
| `rate` | Must succeed at least a stated share of the time | Pass if the 95% one-sided lower bound on the success rate reaches the target; block if the upper bound is below it; otherwise inconclusive |

Runs needed when every run passes, from the exact binomial bound:

| Target success rate | 80% | 90% | 95% | 99% |
|---|---|---|---|---|
| Runs | 14 | 29 | 59 | 299 |

A passing `never` case also prints what its run count cannot rule out: 29 clean runs still allow a true failure rate of just under 10%.

**The run count is fixed before the first run.** Adding runs until the answer looks good breaks the 95% claim. After `inconclusive`, the user may run one fresh, larger batch. It is judged alone, not added to the first, and the report says it was a second try.

**Exit codes:** pass 0, block 1, inconclusive or invalid 2. CI treats 2 as a failure unless the user opts out.

## 4. Design

| Decision | Choice | Why |
|---|---|---|
| Language | Python 3.12+, uv, strict types | Most agent code and its test tools are Python |
| Agent interface | A command that reads JSON on stdin and writes a JSON trace on stdout | Works with any framework or language |
| Shape | `capture`, `prove`, `gate` commands; pure `checks` and `stats` modules | Verdict logic is tested without a model |
| Our own tests | A fake agent with a fixed random seed and a known failure rate | Free, repeatable, and the right answer is known |

## 5. Milestones

One checkbox is one PR of at most 400 changed lines. A deep clean follows every third merged PR.

**M0: setup**
- [ ] Scaffold: uv, pytest, ruff, mypy. `uv run poe verify` runs types, lint, tests, `vulture` and `jscpd`, with every M0 rule listed in `docs/slop-prevention.md` turned on; mutmut runs by hand; `check.yml` installs uv and Node. Done when CI fails on a planted unused function and on a planted duplicate.
- [ ] Fake support agent with three planted bugs: refund without approval, wrong order id, endless tool loop.
- [ ] Run replayd and ciagent on it. Record the result in section 2 and decide whether to continue.

**M1: cases**
- [ ] Trace and case formats, with a version field and clear errors.
- [ ] Checks: tool called, arguments, order, output, call limit.
- [ ] `capture`, with secret removal tested on planted fake keys.
- [ ] Recorded tool responses, including the `invalid` result.

**M2: verdicts**
- [ ] `stats`: exact bounds, tested against published values.
- [ ] `prove`: red on the bad version, green on the good one.
- [ ] `gate`: repeated runs, three verdicts, a hard limit on runs and spending.

**M3: CI**
- [ ] pytest plugin and a GitHub Actions example, with a readable summary.

**M4: measure**
- [ ] On the fake agent: bring back each bug at failure rates of 100%, 50% and 10%, and add harmless changes (reworded output, an extra allowed call). Repeat each many times and publish the share blocked, passed and inconclusive.
- [ ] With a real model: 20 harmless prompt edits and the three bugs. Costs money, so the owner approves the budget first.
- [ ] Release v0.1.0 with both results in the README.

## 6. Risks

| Risk | Response |
|---|---|
| Crowded field | Narrow scope, and a stop decision in M0 |
| Repeated runs cost money | Fake agent by default; hard spending limit; the run count is shown before starting |
| Traces hold personal data or keys | Removed at capture; the user reviews the case file before committing it |
| Recorded responses go stale when a tool changes | Unknown calls are `invalid`, and the case names the tool to record again |

## 7. Not planned

AI judges, a hosted dashboard, production monitoring, prompt optimization.
