# Zdemyslice Darts Open

- `index.html` – admin interface with Firebase email/password authentication.
- `live.html` – public, read-only LIVE scoreboard.
- `firebase-config.js` – Firebase web config and administrator UID.
- `database.rules.json` – Realtime Database security rules template.

## Firebase setup (required)
1. Create a project at https://console.firebase.google.com/ and add a Web App.
2. Copy the Web App config into `firebase-config.js`, including the exact Realtime Database URL.
3. Enable Authentication → Sign-in method → Email/Password.
4. Create the administrator under Authentication → Users and copy the user's UID.
5. Put that UID into `window.FIREBASE_ADMIN_UID` in `firebase-config.js`.
6. Create Realtime Database. In its Rules tab, paste `database.rules.json` and replace `PASTE_ADMIN_UID_HERE` with the same UID. Publish the rules.
7. Upload all files to the repository root on `main`; keep GitHub Pages set to `main` / `/(root)`.

Admin: `https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/`
Public live link: `https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/live.html`

The database is publicly readable so visitors can view live data. Only the exact configured admin UID can write. Never share the admin password.
