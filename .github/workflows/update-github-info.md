---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule: daily
permissions:
  contents: read
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    base-branch: main
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
network:
  allowed:
    - github.blog
---

# Update Mona's GitHub Info Website

Read `notes/mona-notes.md` before making changes.

Fetch and review these sources:
- https://github.blog/latest/
- https://github.blog/changelog/

Use those sources, along with Mona's notes, to update `site/content/github-info.md` with short, practical guidance for developers. Keep the writing concise and include source context whenever a change comes from the GitHub Blog or GitHub Changelog.

If the sources do not justify a content change, call `noop` with a brief reason and stop.

When updates are needed, use the `edit` tool to modify `site/content/github-info.md`. Do not write directly to `main`; rely on the configured `create-pull-request` safe output so Mona can review the result in a draft pull request.