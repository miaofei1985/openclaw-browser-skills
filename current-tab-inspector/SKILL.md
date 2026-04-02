---
name: current-tab-inspector
description: Use when the user wants a quick, safe inspection of the currently attached Chrome tab: identify the page, extract visible structure and key facts, classify risk level, and propose the next safe browser actions before deeper automation.
---

# Current Tab Inspector

Use this skill when the task is to understand **the current attached Chrome tab** before doing anything deeper.

This skill is designed for read-first browser operation in an already running logged-in Chrome session.

## What this skill does

This skill helps an agent:
- detect the current page and tab identity
- extract visible key facts from the current tab
- classify the workflow as read-only / low-risk / sensitive
- identify likely safe next actions
- identify risky controls that should not be clicked without confirmation
- summarize the page into a reusable operator snapshot

## Best use cases

Use when the user says things like:
- inspect the current tab
- tell me what page this is
- what can you safely do on this page
- summarize the current page first
- identify the next browser actions
- before automating, inspect the current site

## Preconditions

Before using this skill, verify attach health with small browser checks.
At minimum, one of these should succeed:
- browser tabs
- browser snapshot
- a low-risk read action

If the browser bridge is flaky, do not spam retries. Use serial checks.

## Core workflow

### 1. Identify the tab

Capture:
- targetId
- URL
- title
- likely site/app type

If multiple tabs exist, prefer the active or user-named target.

### 2. Snapshot the current page

Take a page snapshot and extract:
- visible page title/headings
- primary controls
- key data blocks
- whether the page appears logged in
- whether the page includes forms, composer boxes, purchase flows, admin settings, delete controls, or share/publish actions

### 3. Classify the page

Classify into one of:
- `read-only`
- `low-risk interactive`
- `sensitive interactive`
- `high-risk external-action`

Use conservative judgment.

### 4. Produce a structured inspection

Preferred output fields:
- pageType
- siteName
- title
- url
- loggedInLikely
- keyFacts
- visibleActions
- safeActions
- riskyActions
- recommendedNextStep

### 5. Recommend the next safe move

Good next steps include:
- expand details
- switch to a visible info tab
- open a non-destructive panel
- extract links / metadata / timestamps
- inspect comments / logs / status blocks

Do not recommend posting, purchasing, deleting, following, sharing, or changing settings unless the user clearly asks.

## Default output format

Return a concise operator snapshot:

- Current tab: `<title>`
- Site/app: `<detected site>`
- URL: `<url>`
- Risk level: `<classification>`
- Key facts:
  - ...
- Safe next actions:
  - ...
- Actions requiring confirmation:
  - ...
- Recommended next step:
  - ...

## Safety rules

### Safe by default
- read page content
- inspect structure
- classify controls
- expand non-destructive details
- summarize visible metadata

### Needs confirmation
- submit/post/send/share/follow
- login/account/security changes
- uploads/download-confirm actions
- purchases/payments
- deletions/destructive actions
- anything with irreversible external effects

## Good outcomes

A good use of this skill should leave behind one of:
- a reliable snapshot of the current page
- a safe-action shortlist for the page
- a clearer boundary between read-safe and confirmation-required actions
- a reusable site-specific workflow candidate
