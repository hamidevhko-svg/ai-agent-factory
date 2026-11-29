# Daily Content Intelligence

A shared intake lane for daily content ideas delivered by email and routed to the content agents.

## Source
- Expected sender: `syawshmhr@gmail.com`
- Reader: connected Gmail account through Composio
- Expected delivery: daily at 06:00 (sender's timezone must be confirmed)
- Current status: sender search returned no matching messages in either connected Gmail inbox on 2026-11-29. Do not fabricate ideas or mark an empty inbox as a successful intake.

## Daily handoff
1. Search Gmail for messages from the exact sender; prefer the newest message not previously processed.
2. Fetch the complete message body and any relevant attachments.
3. Normalize every idea to `idea.schema.json`.
4. Deduplicate by `source_message_id` and normalized title. Preserve the original email text and source link/metadata where available.
5. Create one durable GitHub Issue per daily batch using the `agent-task` label and the `content-idea` label. If labels are unavailable, report that prerequisite rather than silently creating an un-routable task.
6. Assign each idea to the best-fit content agent using `agent-brief.md`.
7. Agents must add their output, status, and evidence to the issue. Do not publish or send content externally without a separate explicit approval.

## Required issue payload
Include: email date, sender, subject, source message ID, original idea, normalized angle, target audience, suggested format, hook, key points, CTA, risks/fact-check needs, recommended agent, and acceptance criteria.

## Reliability
- Process each source message once; use the Gmail message ID as the idempotency key.
- If no matching email exists, create no content tasks and report `NO_SOURCE_EMAIL`.
- If an email is malformed or an attachment cannot be read, preserve it as a blocked intake item and explain the missing data.
- Keep the pipeline resumable. Never duplicate tasks after retries.
- Keep routine parsing deterministic and cheap; escalate only genuinely ambiguous editorial decisions.

## Scheduling boundary
This repository module defines the contract and agent handoff. A scheduled runner still needs an authorized runtime capable of reading Gmail through Composio and creating GitHub issues. A GitHub Actions cron alone cannot inherit this ChatGPT Composio connection. Do not store OAuth tokens or Composio secrets in the repository.