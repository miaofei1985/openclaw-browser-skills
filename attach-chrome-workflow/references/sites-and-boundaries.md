# Attach Chrome Sites and Boundaries

## Good fits

Good fit sites/workflows:
- documentation pages
- dashboards
- internal tools already logged in
- video pages where the task is read/expand/extract
- search workflows
- debugging workflows using the current Chrome session

## Medium risk

Needs care:
- social platforms
- cloud dashboards
- admin consoles
- email-like UIs
- AI chat tools with persistent data

## High risk

Do not perform without explicit user confirmation:
- posting or sending messages
- account/profile/security changes
- purchases/payments
- deletions
- permission grants that materially expand access
- file uploads/download confirmations with side effects

## Rule of thumb

Attach mode reuses the user's real browser state.
That makes it powerful, but also means mistakes are real mistakes.
So default to read-first, low-risk actions, and require confirmation before anything external, financial, destructive, or identity-affecting.
