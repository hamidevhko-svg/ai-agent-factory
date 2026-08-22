# Agent Operating Contract

This repository is operated by an autonomous multi-agent pipeline.

- Issues tagged agent-task are the durable queue.
#- Start with cheap deterministic checks and only escalate to an AI model when reasoning is required.
#- Never skip CI. All proposed code must pass tests before merge.
#- Post failures must be recoverable with out duplicating work.
- Reserve paid/credit-consuming AI for planning, architecture, difficult debugging, and final review.
- No human approval is required for the normal process.
