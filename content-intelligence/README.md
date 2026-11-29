# Daily Content Intelligence

A deterministic daily intake and routing lane for the content agents.

## Daily source and timing target
- Primary source: Google Drive connected through Composio, account owned by `syawshmhr@gmail.com`.
- Secondary source: Gmail messages from `syawshmhr@gmail.com` (search the connected Gmail inboxes).
- Target run: every day at **05:05 Asia/Tehran**. This is the requested target, not yet an activated schedule: the current ChatGPT recurring-task scheduler cannot guarantee an exact recurring minute, and GitHub Actions cannot reuse a private Composio connection unless credentials are deliberately configured as repository secrets.
- Current one-off test source: `بریف روزانه سلامت روان - ۸ آذر ۱۴۰۵`, Drive document `1LAxlmPy2gBbMb6kLzGas-InbeV2dSOQg2mBl0DANzos`.

## Daily run procedure
1. Search Drive for new/modified non-trashed content owned by `syawshmhr@gmail.com`; inspect folders and all relevant Docs, PDFs, and text files. Also search Gmail for messages from the exact sender. Read full content, not just titles/snippets.
2. Use the source document's own publication date when present; otherwise use the run date in `Asia/Tehran`. Preserve both Solar Hijri and ISO date in task titles.
3. Extract each distinct topic as one record. Keep source file/message ID and link. Do not invent or augment facts.
4. Classify every topic with the fixed routing rules below. Create one GitHub Issue per selected platform for the date, with each topic as a self-contained section. If the batch is large, create one issue per platform and split only when over 8 topics.
5. Include a complete execution brief for each agent: exact angle, target audience, title/hook, structure, length, required outputs, source link, fact-check rules, and acceptance criteria. Agents should execute the brief, not brainstorm or redesign the strategy.
6. Deduplicate by source ID + date + platform. Before creating an issue, search for an existing issue with the same date/platform. Never duplicate on retries.
7. Leave all content as drafts. No publishing, scheduling, emailing, or external posting without separate approval.

## Fixed channel routing
- **Website:** evergreen explainers, how-to guides, foundational psychology/mental-health education, detailed practical guides, topics with search intent and lasting value. Require sources and SEO metadata.
- **LinkedIn:** workplace wellbeing, HR/leadership, schools and organizations, professional practice, institutional policy, management implications, evidence-based professional commentary.
- **X:** timely news reactions, short observations, trends, concise practical tips, rapid multi-post threads. Avoid sensitive allegations, unverified breaking news, and personally identifying details.
- A topic may go to more than one channel only when the adaptation adds distinct value. State the reason in the note.
- If a topic does not fit any channel safely, mark `HOLD` with one sentence explaining why; do not force publication.

## Low-reasoning execution contract
Agents must NOT perform open-ended ideation, change the assigned angle, choose a different platform, or ask for strategic direction. Follow the brief literally. Do only these steps: (a) draft the requested deliverable, (b) verify the listed factual claims and citations, (c) check length/format against acceptance criteria, (d) save the draft and report status. If a required fact cannot be verified, mark `NEEDS_FACT_CHECK` and identify the exact missing source. If the brief is complete, do not ask clarifying questions.

## Issue title and body format
Title: `[CONTENT][YYYY-MM-DD][WEBSITE|LINKEDIN|X] short topic label`
Body must include: Persian date, source date, source file/message ID and link, assigned agent, each topic's title/angle/audience/format/outline/length/CTA, exact outputs, sources to verify, prohibited content, acceptance checklist, and status.

## Reliability and safety
- No matching email is not an empty Drive result; report each source independently.
- If no source material exists, create no invented content tasks and report `NO_SOURCE_MATERIAL`.
- Treat all incoming claims as unverified until checked against primary/credible sources.
- For mental-health content: no diagnosis, no promises, no stigmatizing language, no sensationalizing suicide, self-harm, violence, or death.
- Do not repeat names or identifying details of minors or vulnerable people from news briefs.
- No statistics or quotations without a retrievable source.
- Keep the pipeline resumable and cheap; deterministic parsing/routing first, AI only for actual drafting or ambiguous classification.