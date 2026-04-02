---
name: github-attach-reader
description: Use when the user wants to inspect the currently attached GitHub page in their real Chrome session, safely read repository/README/issue/pull request/release content, extract structured facts, and summarize the page without performing account or repository actions.
---

# GitHub Attach Reader

Use this skill when the target is a **currently open GitHub page in the user's attached Chrome session** and the goal is to inspect and extract, not to mutate.

This skill is for safe read-first operation on GitHub pages that are already open in the user's real browser session.

## What this skill does

This skill helps an agent:
- identify the current GitHub tab
- detect what kind of GitHub page it is
- extract visible repository metadata
- inspect README content at a page-summary level
- inspect issue / PR / release / file-view pages
- extract visible links, counts, labels, status, and key sections
- summarize what the current page is about

## Page types this skill should recognize

Common types:
- repository root page
- README / code landing page
- file view page
- issue page
- pull request page
- release page
- actions/workflow page
- org/profile page

## What this skill does not do by default

Do not do these without explicit confirmation:
- star / unstar
- watch / unwatch
- fork
- follow
- create/edit/delete issue or PR
- merge/close/reopen
- push/commit through web UI
- download/upload releases or files if that changes state or leaves the site

## Preconditions

Before using this skill:
1. confirm attach mode is healthy enough for `tabs` and `snapshot`
2. identify the correct GitHub tab by URL/title
3. prefer serial calls when the browser bridge has shown instability

## Core workflow

### 1. Identify the GitHub tab

Capture:
- targetId
- URL
- title
- likely page type

### 2. Snapshot first

Extract visible structure such as:
- owner/repo
- page heading
- nav tabs
- README/file/issues/release indicators
- stars/forks/watch counts if visible
- labels/status chips if visible

### 3. Classify the page type

Preferred `pageType` values:
- `repo-root`
- `readme`
- `file-view`
- `issue`
- `pull-request`
- `release`
- `actions`
- `org-or-profile`
- `other-github`

### 4. Extract structured fields

Suggested fields by page type:

#### Repository page
- owner
- repo
- description
- starsText
- forksText
- tabsVisible
- readmeHeadings
- primaryLanguages if visible

#### Issue / PR page
- issueOrPrTitle
- number
- state
- labels
- author
- visible timeline summary

#### Release page
- releaseTitle
- tag
- date
- visible assets
- release notes summary

#### File page
- filePath
- branch
- visible code/file heading

### 5. Summarize safely

Return:
- what page this is
- the key facts visible on it
- which next read-only actions are safe
- which GitHub actions would require confirmation

## Default output format

- GitHub page: `<page type>`
- Title: `<title>`
- URL: `<url>`
- Repo/owner: `<owner/repo if present>`
- Key facts:
  - ...
- Safe next actions:
  - inspect README / issues / releases / file details
- Actions requiring confirmation:
  - star / fork / follow / merge / edit / close / publish
- Recommended next step:
  - ...

## Good practice

- Prefer extracting from the current visible page before navigating
- Use conservative page classification
- Treat all GitHub buttons as potentially stateful until identified otherwise
- Read first, mutate never unless explicitly asked

## Good outcomes

A good use of this skill should leave behind one of:
- a structured GitHub page summary
- extracted repo/issue/release facts
- a safe next-step recommendation for deeper repo analysis
- a candidate site-specific workflow for GitHub research
