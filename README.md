# Korean–Norwegian Vocabulary Quiz

A lightweight, offline-first PWA for practicing Korean ↔ Norwegian vocabulary. It's a personal side project — built to help me and my partner quiz each other on vocabulary (hence the in-app title, "찬슬이와 Aslak의 재미있는 Vocabulary Quiz" 😄). No backend: words and quiz history are stored entirely in the browser via IndexedDB.

## Tech Stack

- React + TypeScript
- Vite
- Dexie.js (IndexedDB wrapper)
- Web App Manifest + Service Worker (PWA)
- Mobile-first UI
- Deployable as a static site (e.g. Vercel)

## Getting Started

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
```

Output is written to `dist/`. Since this is a plain static Vite app with no server-side code, it deploys as-is to any static host (Vercel, Netlify, GitHub Pages, etc.).

## Features

- Multiple-choice quiz in both directions: Korean word → Norwegian answer, and Norwegian word → Korean answer
- 10 questions per round, answer choices shuffled, no repeated questions within a round
- Score tracking
- Users can add their own custom words
- A separate free-text quiz mode for custom words (type the answer instead of choosing it)
- Wrong answers stay hidden until the user reveals them, then the user manually advances
- Results screen with options to retry or return home
- Default word set seeded on first run so the app is usable immediately
- Duplicate-word protection in IndexedDB
- Installable PWA with offline fallback and app icon

## Architecture

The UI never talks to the database directly — it always goes through a service layer:

```text
React UI
  ↓
Service
  ↓
Repository
  ↓
IndexedDB (Dexie)
```

This separation is intentional: if the app ever grows beyond local-only storage, the plan is to swap the Dexie-backed repository implementation for one that calls a REST API (e.g. Spring Boot + MariaDB), without touching the UI or service layers. Relevant files are marked with `TODO: future backend integration` comments.

Words are tagged by `source` to distinguish where they came from:

- `default` — words shipped with the app
- `custom` — words a user added themselves

The standard multiple-choice quiz only draws from `default` words; the custom quiz mode only draws from `custom` words.

## Project Structure

```text
src
├─ assets
├─ components
├─ data
├─ db
├─ hooks
├─ pages
├─ pwa
├─ repositories
├─ services
├─ types
└─ utils
```

## Data Model

### Word

| Field | Description |
| --- | --- |
| `id` | Primary key |
| `korean` | Korean word |
| `norwegian` | Norwegian word |
| `category` | Word category |
| `level` | Difficulty (`easy` \| `medium` \| `hard`) |
| `source` | `default` \| `custom` |
| `createdAt` / `updatedAt` | Timestamps |

### QuizHistory

| Field | Description |
| --- | --- |
| `id` | Primary key |
| `score` | Score for the round |
| `language` | Quiz direction (`korean` \| `norwegian`) |
| `playedAt` | Timestamp |

### WrongAnswer

| Field | Description |
| --- | --- |
| `id` | Primary key |
| `wordId` | Reference to the missed word |
| `createdAt` | Timestamp |

## PWA Icon

The source icon lives at `public/icons/app-icon.svg` — a simple white background with a blue speech bubble combining the Korean consonant `ㅎ` and the Norwegian letter `Å`, designed to stay legible at small app-icon sizes.
