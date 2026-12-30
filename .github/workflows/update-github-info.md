---
name: update-github-info
description: Propose practical updates to the GitHub Info site from GitHub Blog and Awesome Copilot workflow sources.
intent: Keep the GitHub Info site accurate and useful for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model: gpt-5.4
network:
  allowed: [defaults, copilot, github.blog, github.com, awesome-copilot.github.com]
tools:
  bash: [cat]
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    reviewers: [mona]
    draft: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`.
Web-fetch https://github.blog/latest/, https://github.blog/changelog/, and
https://awesome-copilot.github.com/workflows/.

Find recent, verified information that is useful to developers and fits Mona's
editorial angle. Keep summaries short and practical, avoid duplicating existing
content, and cite the source URL for every addition. Do not invent details or
update the site based on unverified claims.

Edit only `site/content/github-info.md`. If you find material, verified updates,
make the smallest useful changes and use the configured `create-pull-request`
safe output to open one reviewable PR for Mona. Do not write directly to the
default branch or claim the PR's changes are live.

If neither source has a useful new update, make no changes and call `noop` with
a brief reason. If either source cannot be fetched or the available evidence is
insufficient to verify an update, do not edit or open a PR; report the
incomplete task.
