# JEE Cards — Static Deployment Bundle

A zero-build, static flashcard web application with Firebase Authentication, Cloud Firestore sync, KaTeX math rendering, custom keyboard shortcuts, and JSON deck importing.

## Included Files
- `index.html` — Complete self-contained application (HTML, CSS, Tailwind, KaTeX, and Firebase SDK).
- `format.md` — JSON flashcard schema specification for importing decks.
- `README.md` — Deployment notes.

## Deploy Anywhere (Static Hosting)
Because this app requires zero build steps (`npm` / bundlers not needed), you can deploy the folder directly to:
- **Render (Static Site):** Publish directory `.` (leave Build Command blank).
- **Vercel / Netlify / Cloudflare Pages:** Drag-and-drop this folder or point the output directory to `.`.
- **Firebase Hosting:** Run `firebase deploy --only hosting` with `public` set to `.`.

## Firebase Authorized Domains
After deploying to your live URL (e.g. `https://your-app.onrender.com`), open **Firebase Console → Authentication → Settings → Authorized domains** and add your deployment domain so Firebase Auth allows sign-ins from that URL.
