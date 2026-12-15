# EduVault

A mobile-first campus study and document sharing web app connected to **Firebase Realtime Database** (`eduvault-db09e`), with offline phone caching via `localStorage`.

## Setup for Real Google Login & Developer-Only Access

1. **Add your Web API Key**: In **Firebase Console > Project Settings > Your apps (`</>`)**, copy `apiKey` and `appId` into `FIREBASE_AUTH_CONFIG` inside `index.html`.
2. **Authorize your GitHub Pages domain**: In **Firebase Console > Authentication > Settings > Authorized domains**, add `yourusername.github.io` so Google Sign-In works on phones.
3. **Set Developer Emails**: Add your developer email(s) to `DEVELOPER_EMAILS` in `index.html`. Regular students will only see **Vault**, **Submit**, and **My Phone** (the Developer tab stays hidden unless signed in with a developer email or triggered via 5 taps on the EduVault logo + passcode).

## License

MIT
