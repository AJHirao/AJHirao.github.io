# Notes on Modern AI Agents

A short set of study notes on how current AI agent systems are put together.

## The restaurant analogy

An AI agent setup can be understood as a restaurant kitchen.

| Component | In the kitchen |
|---|---|
| Tools | The equipment: knife, oven, scales |
| Skills | The recipes: how to use what is already there |
| Sub agents | Station chefs, each handling one part of the dish |
| Memory | The book of regulars, so the second visit is better than the first |
| APIs | Ordering from suppliers, each with its own procedure |
| MCP servers | A standard loading dock, so every supplier delivers the same way |
| Hooks | Standing rules that fire automatically whenever their trigger occurs |

## The agent loop

Unlike a workflow that follows a fixed route, an agent corrects its own course. The ReAct loop repeats four steps.

1. **Thought.** Reason about the goal and decide what to do next.
2. **Action.** Call a tool.
3. **Observation.** Take in the result, including errors.
4. **Repeat.** Judge whether the problem is solved, and return to step 1 if not.

## Choosing a model

Cost, accuracy and latency cannot be maximised at the same time. The largest models are usually the slowest and most expensive, so selection means picking an acceptable point on that trade off, and the use case decides where it sits.

Public benchmarks measure general capability on public tasks. What matters is performance on your own data, so the evaluation that counts is a curated internal test set, run several times because output is stochastic.

---

Study notes. No affiliation stated.
