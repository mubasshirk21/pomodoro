# Pomodoro app setup (about 25 minutes, once)

You'll need a Google account (for Firebase) and a GitHub account (free, for hosting).

## 1. Save your history from the Claude version
Open the Claude version → Settings → "Move to the standalone app" → **Copy my data**.
Paste it into a note or an email to yourself for now.

## 2. Create the Firebase project (sync)
1. Go to https://console.firebase.google.com → **Create a project**. Any name, e.g. `pomodoro`. Turn Google Analytics off.
2. Left menu → **Build → Authentication → Get started**.
   - Sign-in method → enable **Google** (pick your email as support email) → Save.
   - Optional: also enable **Email/Password**.
3. Left menu → **Build → Firestore Database → Create database**.
   - Pick a location near you (e.g. `nam5` for the US). Start in **production mode**.
   - Open the **Rules** tab, replace everything with the contents of `firestore.rules`, click **Publish**.
4. Gear icon → **Project settings** → "Your apps" → click the **</>** (Web) icon.
   - Nickname `pomodoro`, leave Firebase Hosting unticked → **Register app**.
   - You'll see `const firebaseConfig = { apiKey: ..., authDomain: ..., ... }`. Keep this page open.

## 3. Put it on GitHub Pages (hosting)
1. Go to https://github.com/new → repository name `pomodoro` → **Public** → **Create repository**.
2. Click **uploading an existing file** → drag in every file from this folder → **Commit changes**.
3. Click `config.js` → pencil icon (Edit) → replace each `PASTE_...` value with the matching value from step 2.4 → **Commit changes**.
4. Repository **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → **Save**.
5. After 1–2 minutes your app is at `https://YOUR-GITHUB-NAME.github.io/pomodoro/`.

## 4. Allow your web address to sign in
Firebase console → **Authentication → Settings → Authorized domains → Add domain** → `YOUR-GITHUB-NAME.github.io`.

## 5. Install it
- **Android:** open the address in Chrome → ⋮ menu → **Install app** (or **Add to Home screen**).
- **Laptop (Chrome or Edge):** open the address → click the install icon at the right end of the address bar.

## 6. Sign in and bring your history over
In the app: **Settings → Sync → Sign in with Google**. Then **Settings → Your data → Import** → paste what you copied in step 1 → **Import**.
Sign in with the same account on your other device and it syncs.

## Updating later
When you upload new files to GitHub, also open `sw.js` and bump `VERSION` (e.g. `pomo-v2`), so installed copies pick up the change. Closing and reopening the app twice loads the new version.

## Notes
- The values in `config.js` are not secret. Your data is protected by the Firestore rules: only you can read or write it.
- Firebase's free plan is far more than one person needs.
- Turn on Settings → "Notify me when a round ends" to get a notification when the app is in the background (works best on the laptop; on the phone keep the screen on).
