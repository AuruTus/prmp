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

Select the model and reasoning effort independently for each task.

Before spawning agents:
- Inspect the available model identifiers and the spawn_agent tool schema.
- Classify each task by complexity, uncertainty, required reasoning depth, and impact.
- Choose a faster/lower-cost model for straightforward, well-specified work.
- Use stronger reasoning models for ambiguous investigations, complex debugging, architectural decisions, and correctness-critical reviews.
- Do not assign the same model to every agent by default.

When spawning agents:
- Explicitly pass the selected `model` and `reasoning_effort` whenever the tool supports these parameters.
- Do not silently rely on Parent model inheritance when an explicit override is available.
- Use only model identifiers and reasoning levels supported by the current environment.
- If model overrides are unavailable, report this limitation rather than pretending dynamic routing was applied.

After spawning:
- Verify the effective model and reasoning effort when possible.
- Distinguish requested configuration from verified runtime configuration.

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
