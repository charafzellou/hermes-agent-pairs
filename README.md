# hermes-agent-pairs

An implementation plan for a [Hermes Agent](https://github.com/NousResearch/hermes-agent)
plugin, `model-pairs`, that would pair each main LLM model with a subagent model
used by `delegate_task`.

## Status

Plan only. There is no plugin code in this repository and nothing to install or
run. The repository holds [`PLAN.md`](PLAN.md), this README and the licence. The
code blocks inside the plan have not been run.

## What the plan describes

The planned plugin registers a delegation backend named `pairs`. It records which
main model each session is using and sends subagents to the model paired with it.
The plan's example pairs are Claude Opus with Claude Haiku, and GLM-5.4 with
GLM-5.3-Flash.

| Planned command | Purpose |
|---|---|
| `/pair-<name>` | Switch the main model, and so the subagent model, for one session |
| `/pairs` | Show the pairs and which one applies |
| `hermes pairs show`, `check`, `install` | Inspect and set up the configuration |
| `hermes pairs default <name>` | Choose the pair new sessions start on |

The plan was written on 2026-12-15 against Hermes Agent v1.0.4 on Windows, so its
paths assume a Windows install and its assumptions about Hermes internals
need checking against current versions. It is written in phases with tests first,
followed by live verification and rollback steps.

## Licence

GNU AGPL v3.0. See [`LICENSE`](LICENSE).
