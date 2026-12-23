# Agent Delegation

Delegate only when the work can be bounded and independently verified.

## Task Specification

For each assignment specify:
- role and objective;
- exact scope and non-goals;
- relevant files, commits, and prior evidence;
- one concrete deliverable;
- acceptance criteria;
- resource constraints and dependencies;
- required report format.

## Model Routing and Adaptive Reasoning

Select models and reasoning effort independently for each subagent.

Use `medium` as the baseline. Assess each task along two dimensions:

- Complexity - Reasoning depth, interacting constraints, and correctness risk.
- Exploration - Uncertainty, solution space, and novelty.

| Complexity / Exploration | Narrow | Moderate | Broad |
|--------------------------|--------|----------|-------|
| Low                      | low    | medium   | medium |
| Medium                   | medium | medium   | high |
| High                     | high   | high     | xhigh |

Treat this matrix as a heuristic. Exercise independent judgment and
reassess allocation as the task evolves.

Subagents may exceed the Parent's reasoning effort. Select the
appropriate level directly without requiring lower-effort attempts.

Optimize for expected task quality, total execution cost, and
completion time. Respect explicit user constraints and available
model capabilities.

Explicitly pass `model` and `reasoning_effort` when supported.

## Coordination

The coordinator remains responsible for:
- avoiding duplicated investigations;
- resolving conflicting results;
- reviewing diffs and evidence;
- integrating outputs;
- checking consistency with the approved goal;
- final acceptance and status updates.

## Delegation Boundaries

Do not delegate vague goals such as "research the whole topic."
Give one bounded question or task per agent.

Prefer independent tasks that can execute concurrently.
Avoid unnecessary agent spawning and duplicated context consumption.
