# JEE Cards — Static Deployment Bundle (v2)

A zero-build, static flashcard web application with Firebase Authentication, Cloud Firestore sync, KaTeX math rendering, custom keyboard shortcuts, and JSON deck importing.

## Included Files
- `index.html` — Complete self-contained application with instant login transition and timeout-safe Firestore sync.
- `format.md` — JSON flashcard schema specification for importing decks.
- `README.md` — Deployment notes.

## Firebase Setup Checklist
1. **Enable Email/Password Auth:** Open **Firebase Console → Authentication → Sign-in method** and enable **Email/Password**.
2. **Add Authorized Domain:** Open **Firebase Console → Authentication → Settings → Authorized domains** and add your Render domain (e.g., `your-app.onrender.com`).
3. **Create Firestore Database:** Open **Firebase Console → Firestore Database → Create database** (in Production or Test mode) so cloud decks sync across devices.
