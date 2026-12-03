# MEGOSHOWDJ Technical Notes
## megoshow-feed (inspected 2026-12-03, commit acd2e0f)
- `posts.json`: the feed's post list.
- `workflow.n8n.json`: n8n schedule (every 6h) → generate a sample-member post → commit to GitHub (needs a PAT with contents:write in n8n).
- The site reads `posts.json`. A live fetch from the raw GitHub URL requires the repo to be public.
## Open question
Where the site source (`feed.js`, pages, hosting) lives. Candidates to check with the owner: `chrome-cove-production`, `astro-blog-starter-template`.
