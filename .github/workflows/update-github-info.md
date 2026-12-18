---
name: update-github-info
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    labels:
      - documentation
      - github
      - automation
---

# Update GitHub Information

Keep `site/content/github-info.md` accurate and useful for Mona's website.

## Task

1. Read `notes/mona-notes.md` and follow Mona's editorial requirements.
2. Use web-fetch to read `https://github.blog/latest/`.
3. Use web-fetch to read `https://github.blog/changelog/`.
4. Use web-fetch to read `https://awesome-copilot.github.com/workflows/`.
5. Review the current `site/content/github-info.md` and update it with short, practical GitHub information based on the fetched sources.
6. Mention the source for every update taken from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows page.
7. Preserve the existing document structure when it remains useful, and avoid unrelated rewrites.
8. Use the `create-pull-request` safe output to open a pull request for Mona to review. Do not edit the main branch directly.

The pull request title and summary should explain what changed and which official sources were used. Do not merge the pull request or make changes outside `site/content/github-info.md` unless necessary for the requested update.
