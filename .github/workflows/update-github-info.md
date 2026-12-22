---
name: update-github-info
description: Update the GitHub Info page with useful recent GitHub Blog and Changelog updates.
intent: Keep Mona's GitHub Info page practically useful and grounded in recent official GitHub updates.
on:
  schedule: daily
  workflow_dispatch: {}
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model: claude-haiku-5.5
model-routing: false
tools:
  edit: true
  web-fetch: {}
network:
  allowed:
    - github
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    reviewers:
      - mona
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use
the web-fetch tool to retrieve `https://github.blog/latest/`,
`https://github.blog/changelog/`, and
`https://awesome-copilot.github.com/workflows/`.

Review the newest items across these sources and select only updates that are
directly useful to developers learning GitHub and fit the page's existing
themes. Verify each fact against its source, keep summaries short and
practical, and include a direct source link and identify whether it came from
the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows. Make a
focused update to `site/content/github-info.md`; do not change any other file.

Use the edit tool only for the page update. After making a useful change, open
one pull request for Mona to review using the configured
`create-pull-request` safe output; Mona (`mona`) is configured as the reviewer.
Do not just describe the proposed change. Never write directly to the default
branch or use another write mechanism. If either source cannot be fetched or
the available evidence is insufficient, make no speculative changes and
report the task incomplete. If there is no useful new information or the page
already covers it, call `noop` with a brief reason.