# Mandatory Addendum: Manual X Drafts and Verified Internal Article Links

This addendum is part of the content-intelligence execution contract and applies to every daily run.

## 1. X is a GitHub-only draft workflow
- Whenever source material supports a safe and useful X adaptation, create a separate GitHub Issue in `hamidevhko-svg/ai-agent-factory`.
- Issue title: `[CONTENT][YYYY-MM-DD][X] short topic label`.
- Store the full Persian post or thread in the Issue body, with sources, fact-check status, and an execution brief.
- The user publishes X content manually. Never connect to X for publishing, never post, and never schedule posts.
- Keep each post within the current X character limit and state whether the article link is included in the count.

## 2. Mandatory related article link from the user's own website
- Use only the exact public website URL explicitly confirmed by the user as their own site. Do not assume `hamidhmk.ir` or any other domain based on prior assistant suggestions.
- For every Website, LinkedIn, and X draft, find an existing article on the confirmed website that covers the same subject or a clearly relevant subtopic.
- Search the site's sitemap and article index; open the candidate page and verify that it exists, its title, its actual content relevance, and its canonical URL.
- Do not invent, infer, or guess URLs. Do not use the homepage as a substitute for an article.
- Include the link directly beneath/at the end of every draft:
  - Website: add a natural contextual internal link inside the article body and include the exact title/URL in the issue metadata.
  - LinkedIn: add a separate final line: `مطالعه بیشتر در سایت: [عنوان مقاله](URL)`.
  - X: add the link beneath the post/thread in a separate line; reserve character space for it.
- In each Issue, record: related article title, canonical URL, and one-sentence reason for relevance.
- If the user's website URL has not been confirmed, write `SITE_URL_NOT_CONFIRMED`; do not crawl a guessed domain and do not add any URL.
- If the confirmed site has no suitable article, write `RELATED_ARTICLE_NOT_FOUND`, suggest the exact article that should be created, and do not fabricate a link. Keep the draft ready for human review if the rest of the information is sufficient.

## 3. Deduplication and safety
- Deduplicate using source ID + source date + platform. Search open and closed issues before creating a new one.
- No unsupported statistics, quotes, news, diagnoses, or claims.
- Do not expose identifying details of minors or vulnerable people.
- Leave every deliverable as a draft for human review. No external publishing.
