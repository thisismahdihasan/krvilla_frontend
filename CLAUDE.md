# KR Villa Frontend — Coding Rules

This file holds only the rules we follow while writing code.
What we are building, the pages and the phases live in `plan.md`. Read it before starting any task.

## Working agreement
- Do not change code or files unless the owner (Mahdi) asks for it.
- Everything in this repo is written in English: code, file names, comments, commit messages, docs.
- The whole website UI is in English too (buttons, labels, dropdowns, messages). Users may type names and notes in Bangla or English.
- The owner must be able to read and understand every file later. If a piece of code is hard to follow, rewrite it simpler.
- `plan.md` exists in both repos (`krvilla_backend` and `krvilla_frontend`) and must stay identical. Whenever the plan changes, update `plan.md` in both repos in the same piece of work, and tell the owner that both were updated.

## Stack
- Next.js (App Router) + React + TypeScript (strict mode)
- Tailwind CSS for styling
- Zod for form validation; React Hook Form for forms
- Auth: the backend sets an httpOnly cookie. The frontend never stores tokens in localStorage or JavaScript-readable cookies.
- This repo never talks to the database. It only calls the backend API.

## Folder structure
```
src/
  app/                    routes only (page.tsx, layout.tsx, loading.tsx, error.tsx)
  features/<name>/        one folder per feature, each with: components/, api.ts, schemas.ts, types.ts
  components/ui/          small shared building blocks (Button, Input, Select, Modal)
  lib/                    api client, formatting helpers (money, dates), constants
  types/                  shared types
```
Routes in `app/` stay thin: they load data and render feature components.

## Code rules
- **Server Components by default.** Fetch data on the server. Add `"use client"` only for things that need clicks, typing or browser state.
- **Do not use `useEffect` unless there is no other way.** Do not fetch data in `useEffect`. Do not use it to copy props into state or to react to state changes. If you think you need it, say why in a comment first.
- No memory leaks: every timer, listener or subscription is cleaned up.
- No `any`. Type everything. API response types live in the feature's `types.ts`.
- Small components that do one thing. If a file passes ~150 lines, split it.
- No spaghetti: no deep nesting, no prop drilling beyond two levels (use composition instead).
- No dead code, no commented-out code, no unused packages.
- Forms validate on the client with Zod for quick feedback. The backend validates again, and its answer is the final one.
- Money is shown from integer taka with one formatting helper. Never format money inline.
- Every list has a loading state, an empty state and an error state.
- Buttons and inputs have visible labels and keyboard focus. The site must work on a phone.

## Checks
- Before saying a task is done: type-check passes, lint passes, and the changed page was opened once in the browser.
- Test the layout on a phone-sized screen too.
