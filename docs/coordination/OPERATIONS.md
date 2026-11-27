# Agent Coordination Operations

Status: READY FOR CONTROLLED COORDINATION (manual Slack bridge)
Last reviewed: 2026-11-27

## Current verified topology

- Composio has three ACTIVE GitHub connection records: one for `hamidevhko-svg` and two records for the same `ketabforooshhamid-ux` GitHub identity. Do not create another connection merely to represent another agent.
- Composio has one ACTIVE Slack connection, authenticated as the workspace owner in `Liam Psy Network`.
- The Slack workspace currently exposes three non-archived public channels: `#general`, `#random`, and `#agentic-note-for-development-`. Each currently has one member.
- The Slack user inventory contains the workspace owner and Slackbot only. No independent agent users or agent Slack apps are currently visible.
- `ai-agent-factory` currently has no GitHub Actions workflows and no repository webhooks.
- `ai-agency-os` is currently empty.
- The website repository has an active read-only Agent Integrity workflow; it is not a Slack integration.

## Operating architecture

Use the existing Composio GitHub and Slack connections. GitHub remains the durable source of truth for task state, decisions, code, and handoffs. Slack is the low-volume coordination and notification layer.

Until each worker has a real Slack identity or a documented authenticated bridge, do not imply that an agent has independently joined Slack. A central coordinator may publish attributed messages on behalf of agents, clearly labelling the originating role and never impersonating a real user.

## Agent handoff contract

Every task message or GitHub handoff should include:
1. Agent/role and task identifier.
2. Scope and expected deliverable.
3. Current status: CLAIMED, IN_PROGRESS, BLOCKED, REVIEW, or DONE.
4. GitHub issue, branch, commit, PR, or artifact link.
5. Verification performed and remaining risks.
6. Next owner/action.

Before starting work: read the latest GitHub state, inspect the live target when relevant, check recent Slack coordination messages, and avoid overlapping claims.

Completion means: EXECUTE -> VERIFY -> WRITE GITHUB -> HANDOFF. A Slack message alone never marks a task complete.

## Provider and rate-limit guardrails

- Do not assume a global Composio/provider hourly quota or remaining capacity; the connected tools do not currently expose a reliable aggregate hourly meter.
- Slack message sending is documented at approximately 1 request/second. Serialize Slack sends; do not fan out parallel message writes.
- On HTTP 429, stop sending and honor the provider's `Retry-After` value. Do not retry blindly.
- Prefer one concise status update per meaningful state transition. Batch/coalesce routine updates; avoid heartbeat spam and duplicate announcements.
- Read before write. For uncertain write outcomes, inspect the destination before retrying to prevent duplicates.
- Keep tasks resumable when an AI/provider quota is exhausted. Use deterministic checks first and reserve paid model usage for planning, architecture, difficult debugging, and final review.
- If a provider limit is unknown, operate conservatively and report the uncertainty; never invent a quota figure.

## Current readiness boundary

READY:
- Existing GitHub and Slack connections verified active.
- Existing Slack coordination channel available.
- Coordination and handoff rules defined.
- A low-volume central-coordinator announcement path is available.

NOT YET AUTOMATED:
- Independent Slack identities for each agent.
- Automatic GitHub issue/event to Slack routing.
- Slack messages triggering agent execution.
- Global hourly provider quota telemetry.

Do not claim end-to-end multi-agent Slack automation until the missing identities, event receiver/worker, authorization, and rate-limit-aware queue have been implemented and tested.
