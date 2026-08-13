# AI Development Instructions and Prompt Record

## Project context

This app was created through AI-driven development for the WDDM 133 Progressive Web App final project.

## Configuration

- Role: Front-end and PWA development assistant
- Stack: Semantic HTML, standard CSS, vanilla JavaScript and JSON
- Scope: Focused swipe-based arcade trivia without a backend or framework
- Storage: Local Storage for records and preferences
- Input: Pointer Events, buttons and keyboard controls
- Device features: Web Vibration API and Web Audio API
- PWA: Manifest, service worker, offline app shell and maskable PNG icons
- Security: No API keys, private data or environment variables

## Prompts used

### Prompt 1 — Concept

> Build a swipe-based arcade trivia and flashcard battle PWA. Cards show true-or-false statements. Users swipe right for True and left for False.

### Prompt 2 — Native-style interaction

> Use Pointer Events so touch, pen and mouse dragging work. Add Web Vibration API haptic clicks on supported mobile devices, short generated arcade sounds, animated card exits and streak feedback.

### Prompt 3 — Gameplay

> Load trivia from a local deck.json file. Create ten-card randomized rounds, correct-answer scoring, streak multipliers, post-game accuracy statistics, and Local Storage high-score and streak records.

### Prompt 4 — Accessibility

> Provide visible True and False buttons plus left and right keyboard arrow controls so the game does not depend only on swipe gestures.

### Prompt 5 — PWA files

> Add a valid manifest.json, offline service worker, relative asset paths, maskable 192x192 and 512x512 PNG icons, README.md, .gitignore and AGENTS.md.

### Prompt 6 — Verification

> Validate JavaScript and JSON syntax, icon dimensions, service worker cache paths, required assignment files, local data loading and offline readiness.

## Final checklist

Run through localhost or HTTPS, complete a round, refresh to verify saved records, check the manifest and service worker, reload offline, install the app, push to public GitHub and deploy over HTTPS.
