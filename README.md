# agent-regression-gate

**A regression test that was never seen failing proves nothing.** `agent-regression-gate` is a planned Python tool that turns a real AI-agent failure into a test, proves the test catches that failure, and then blocks changes that bring it back.

> **Status: planning.** There is no tool to install yet. The design and build order are in [PLAN.md](PLAN.md).

## How it will work

1. **Capture** a failed agent run as a case, with its tool responses recorded and secrets removed.
2. **Prove** the case: it must fail on the version that had the bug and pass on the fixed one. Otherwise it is not accepted.
3. **Gate** each prompt or model change. The agent runs several times, and the answer is `pass`, `block` or `inconclusive`. Too few runs is never reported as a pass.

## Related tools

[replayd](https://pypi.org/project/replayd/) replays failed runs, and [ciagent](https://pypi.org/project/ciagent/) reports which verdicts flip between runs. The part this project adds is step 2 and the honest `inconclusive`. [PLAN.md](PLAN.md#2-what-already-exists) has the comparison.

## Contributing

Read [AGENTS.md](AGENTS.md) (rules for people and coding agents) and [docs/slop-prevention.md](docs/slop-prevention.md). MIT licensed.
