# Attach Chrome Workflow Playbook

## Purpose

Use the existing logged-in Chrome session as the backend of truth, then operate it safely through OpenClaw browser attach mode.

## Phase 1: Health check

Run in order:
1. browser status
2. browser tabs
3. browser snapshot on one tab

If one succeeds and another fails, switch to serial low-frequency testing instead of parallel retries.

## Phase 2: Tab targeting

For the chosen tab, record:
- targetId
- title
- URL
- whether the page appears logged in
- sensitivity level of the workflow

## Phase 3: Read-first pass

Before any click:
- snapshot the page
- identify stable refs
- identify low-risk controls
- identify dangerous controls

## Phase 4: Low-risk smoke test

Preferred first actions:
- expand/collapse details
- switch a visible section
- click a purely navigational button

Then snapshot again and verify that the state changed exactly as expected.

## Phase 5: Workflow extraction

Once a flow succeeds, capture:
- entry page
- required preconditions
- action sequence
- expected state transitions
- outputs to extract
- confirmation checkpoints

## Phase 6: Reusable packaging

If the flow repeats often, convert it into:
- a browser checklist
- a site-specific skill
- a reusable prompt template
- a guarded automation recipe with explicit approval points
