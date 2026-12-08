# Push notification setup (manual steps)

1. **Blaze plan** — Firebase Console > Upgrade (Cloud Functions need it; free quota is plenty).
2. **Cloud Messaging API** — Console > Project settings > Cloud Messaging: make sure "Firebase Cloud Messaging API (V1)" is Enabled.
3. **VAPID key** — same page > Web configuration > "Generate key pair". Copy the public key into `.env.local`:
   `VITE_FIREBASE_VAPID_KEY=...` (in AI Studio: add it under Secrets/Env, then rebuild).
4. **Authorized domain** — Authentication > Settings > Authorized domains: add your live domain (needed for Google sign-in too).
5. **Database region** — Firestore > Data: note the location of database `ai-studio-259828be-...`.
   If it is not a US location, deploy with `FIRESTORE_REGION=<that region>` (e.g. `asia-south1`).
6. **Deploy rules + functions** (from the project root):
   ```
   npm i -g firebase-tools && firebase login
   firebase deploy --only firestore,functions
   ```
7. **HTTPS** — push + install only work on https (or localhost).
8. **Phone** — open the site in Chrome, sign in at `/admin`, tap *Enable Push Notifications*, allow.
   Then Chrome menu > *Install app* / *Add to Home screen*. iPhone: Safari > Share > Add to Home Screen first (iOS 16.4+), then open the installed app and enable push.
9. Submit a test request from another device/browser; the alert should arrive within seconds.
