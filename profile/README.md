# SineTrace

SineTrace is an open-source initiative for engineers who evaluate the AI systems they build.

The aim is to make engineering decisions easier to check. A reproducible example can show whether a fix worked, where a workflow broke or why a test gave a misleading result.

## Agent Harness Smoke

[Agent Harness Smoke](https://github.com/sinetrace/agent-harness-smoke) studies how coding agents use tools to inspect, edit and verify a repository when the requested change is already clear.

**Two runs passed. What did the agent fix?** In one OpenCode run, the agent corrected a faulty check it had written for itself. In the other, it fixed a bug in the implementation. The [side-by-side analysis](https://github.com/sinetrace/agent-harness-smoke/blob/master/research/scenario-1/FINDINGS.md#within-cell-observations) links to both traces so you can check the interpretation.

[Explore the results](https://github.com/sinetrace/agent-harness-smoke/blob/master/RESULTS.md) · [Evaluate your own harness](https://github.com/sinetrace/agent-harness-smoke/blob/master/docs/reproducibility/adding_harnesses.md)

## Get involved

- [Compare two execution traces](https://github.com/sinetrace/agent-harness-smoke/blob/master/docs/contributing/first-observation.md) in your browser. No setup or inference credits are needed.
- [Browse open issues](https://github.com/sinetrace/agent-harness-smoke/issues) and read the [contribution guide](https://github.com/sinetrace/agent-harness-smoke/blob/master/CONTRIBUTING.md).
- [Propose a task](https://github.com/sinetrace/agent-harness-smoke/blob/master/docs/evaluation/task_design.md#propose-a-task) by explaining what an agent should do, what could go wrong and how someone could verify the outcome.
