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
- shadcn/ui for base components (copied into `components/ui/`, so they are our code and can be edited)
- Zod for form validation; React Hook Form for forms
- Auth: the backend sets an httpOnly cookie. The frontend never stores tokens in localStorage or JavaScript-readable cookies.
- This repo never talks to the database. It only calls the backend API.
- Package manager: pnpm only. Never use npm or yarn, and never commit `package-lock.json`. Commit `pnpm-lock.yaml`.

## Folder structure
```
src/
  app/                    routes only (page.tsx, layout.tsx, loading.tsx, error.tsx)
  features/<name>/        one folder per feature, each with: components/, api.ts, schemas.ts, types.ts
  components/ui/          shadcn base components only (Button, Input, Dialog, Select...)
  components/shared/      our own reusable components built from ui/ (FormField, DataTable, ConfirmDialog, PageHeader)
  lib/                    api client, formatting helpers (money, dates), constants
  types/                  shared types
```
Routes in `app/` stay thin: they load data and render feature components.

Component placement:
- A component used by one feature lives in `features/<name>/components/`.
- It moves to `components/shared/` only when two or more features need it.
- One component per file. Form logic (validation, submit handling) goes in its own file or hook next to the form, not inside the visual component.
- Never edit shadcn files in `ui/` for one feature's needs; wrap them in `shared/` or the feature instead.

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
