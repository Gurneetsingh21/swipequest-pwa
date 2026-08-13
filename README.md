# SwipeQuest — Arcade Trivia PWA

SwipeQuest is a fast, mobile-first true-or-false trivia game. Players swipe right for **True** and left for **False**, build streak multipliers, receive arcade sound and haptic feedback, and see accuracy statistics after each ten-card run.

## Assignment requirements covered

- Progressive Web App built with semantic HTML, CSS and vanilla JavaScript
- Web App Manifest (`manifest.json`)
- Offline Service Worker (`sw.js`)
- Maskable 192×192 and 512×512 PNG icons
- Local JSON trivia dataset (`data/deck.json`)
- Local Storage for high score, best streak and sound preference
- Pointer Events for mouse, touch and pen swipe gestures
- Web Vibration API haptic feedback on supported devices
- Web Audio API arcade sound effects
- Responsive layout and keyboard/button alternatives
- `README.md`, `.gitignore`, and `AGENTS.md`
- No backend, API keys, private data or dependencies

## How to play

1. Select **Start Game**.
2. Swipe the card right for **True** or left for **False**.
3. You can also use the on-screen buttons or the left/right keyboard arrow keys.
4. Correct answers earn points. Every three-answer streak increases the multiplier.
5. Review your score, accuracy and streak after ten cards.

## Run locally

Service workers require `localhost` or HTTPS. Do not open `index.html` directly.

1. Open this folder in VS Code.
2. Install **Live Server** by Ritwick Dey.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

## Test the PWA

1. Play one complete round and verify the results.
2. Refresh and verify the high score remains.
3. In Developer Tools, open **Application** and check the manifest and service worker.
4. Switch the browser to **Offline**, refresh, and play again.
5. Test swiping on a touchscreen or by dragging with a mouse.
6. Install the app using the browser install option.

The Vibration API works only on supported mobile devices. Desktop browsers can still use every gameplay feature.

## Deploy using Vercel

1. Create a public GitHub repository and upload all project files.
2. In Vercel, choose **Add New Project** and import the repository.
3. Set the framework preset to **Other** and leave the build command empty.
4. Deploy and test the supplied HTTPS URL.

## Blackboard submission

Submit the public GitHub repository URL and the live Vercel HTTPS URL.
