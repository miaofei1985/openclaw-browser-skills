---
name: attach-chrome-workflow
description: Use when the user wants to operate the currently open logged-in Chrome session through OpenClaw browser attach mode, especially for reading the current page, extracting structured information, doing low-risk UI actions, or turning a repeatable browser workflow into a reusable operator pattern.
---

# Attach Chrome Workflow

Use this skill when the real task is not “open a fresh browser”, but **attach to the user's already running Chrome session** and operate it carefully.

This skill is for:
- reading the current tab
- listing tabs in the existing browser session
- extracting visible structured information from a page
- doing low-risk UI actions such as expand, open details, switch tabs, click navigation controls, fill non-sensitive search fields
- validating whether a browser workflow can later be packaged as a reusable skill

This skill is **not** for silently performing sensitive account actions.

## When to use

Use this skill when the user says things like:
- attach current Chrome
- use my logged-in browser
- don't open a new browser
- test Chrome DevTools MCP attach mode
- turn this browser workflow into a reusable skill
- operate the current page / current tab

## Preconditions

Before relying on this skill, confirm the attach path is actually healthy.

Minimum healthy signals:
- browser status shows `running: true`
- transport indicates Chrome attach mode (for example `chrome-mcp` / existing-session)
- at least one of `tabs`, `snapshot`, or a low-risk `act` call succeeds

If browser calls time out repeatedly, do not keep retrying in a loop. Diagnose gateway/browser bridge health first.

## Core workflow

### 1. Confirm attach health

Start with small, serial checks:
1. `browser status`
2. `browser tabs`
3. `browser snapshot` on a chosen tab

Prefer serial verification over parallel calls when the browser bridge has been unstable.

### 2. Identify the active target

Find:
- target tab id
- page title
- URL
- whether the page is already logged in
- whether the workflow is read-only, low-risk write, or sensitive action

### 3. Snapshot before acting

Always capture the current page structure before clicking.
Use the snapshot refs from that same tab for follow-up actions.

### 4. Keep actions low-risk by default

Safe default actions:
- expand collapsed content
- open a details section
- switch a visible tab/panel
- click a non-destructive navigation element
- fill a search box
- copy or summarize visible info

Be careful with:
- submit buttons
- publish/post/send buttons
- checkout/order actions
- account/security settings
- delete/remove/close actions
- anything that spends money or sends messages externally

### 5. Re-snapshot after every meaningful action

After each click/type that changes the page, capture a new snapshot and verify the new state before continuing.

### 6. Convert repeatable flows into reusable patterns

If a browser workflow repeats, extract:
- preconditions
- target page(s)
- sequence of page states
- safe actions
- risky checkpoints needing confirmation
- expected outputs

## Safety model

### Safe without extra confirmation
- read current page content
- list tabs
- inspect DOM structure
- expand a description
- open a non-destructive panel
- type into a search field without submitting if low-risk

### Ask before doing
- logging in with credentials not already autofilled
- clicking publish/post/send/share/follow/buy/delete
- changing account settings
- uploading files
- starting downloads or installs from websites
- any irreversible or external action

### Stop and explain if needed
Stop if:
- browser tool becomes unstable or starts timing out repeatedly
- the page asks for confirmation of remote control / security approval
- the next action would create external side effects without explicit permission

## Recommended output format

When reporting results, summarize:
- whether attach is healthy
- which tab was used
- what page was detected
- what action was attempted
- whether the page state changed as expected
- what reusable workflow pattern was learned

## Good practice

- Prefer one tab at a time
- Prefer one action at a time
- Prefer page refs from the latest snapshot
- Prefer low-risk smoke tests before real workflows
- Prefer extracting a reusable workflow only after one successful manual run-through

## What to leave behind

A good use of this skill should usually leave one of:
- a validated attach-mode workflow
- a reusable browser interaction checklist
- a new skill idea for a specific logged-in site
- a documented safe automation boundary for that site
