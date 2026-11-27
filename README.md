# VITASON Sync starter

## 1. Firebase setup
1. Visit https://console.firebase.google.com/ and create a project.
2. Add a Web App to the project and copy its Firebase config.
3. Replace the values in `firebase-config.js`.
4. In Firebase Console: Authentication > Sign-in method > enable Email/Password.
5. Authentication > Settings: optionally configure authorized domains once deployed.

## 2. Preview
Open `index.html` through a web server for module imports to work; the preview button is available when Firebase is not configured. Avoid treating demo readings as real health measurements.

## 3. Publish free with Firebase Hosting
1. Install Node.js from https://nodejs.org/
2. In a terminal, install Firebase CLI: `npm install -g firebase-tools`
3. In this project folder run: `firebase login`
4. Run: `firebase init hosting` (select your project, public directory `.`, configure as single-page app `No`, do not overwrite index.html)
5. Deploy: `firebase deploy --only hosting`
6. Firebase will provide a public URL to share. The Firebase project owner controls access and account settings.

## Demo features
- Email/password authentication once Firebase config is set.
- Simulated resting/running HR and SpO2, stress estimate, sleep, posture alert history, and Wave modes.
- Audio file selectors play files locally in your browser; files are not uploaded or shared with other users.

The 4 hours asleep / 5 hours in bed values are intentionally consistent (10 minutes REM included in the total).
