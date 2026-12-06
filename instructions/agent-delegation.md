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

## Model Routing

Choose a faster/lower-cost model for straightforward work;
reserve stronger reasoning for ambiguity, difficult analysis,
or high-impact decisions, always within the Parent's limits.

Subagents must never exceed the Parent's model capability
or reasoning effort. Select a lower-tier model only when its
capability is reliably established; otherwise inherit the
Parent's exact model and reasoning effort.

Explicitly pass `model` and `reasoning_effort` when supported.
Use only available models. If overrides are unavailable,
report the limitation rather than assuming they were applied.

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
