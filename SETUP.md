# Anpett Business Center — going live

You've got 5 files: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`. Keep them together in one folder. Two things to do: connect a free database, then put the folder on the web.

## Part 1 — Create your database (Firebase, free)

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Add project**, give it a name (e.g. "counter-cellar"), and finish the setup wizard (you can turn off Google Analytics, you don't need it).
3. In the left sidebar, click **Build → Firestore Database**, then **Create database**. Choose a location close to you, and start in **test mode** (you can lock it down later — see the note at the bottom).
4. Click the gear icon next to **Project Overview** → **Project settings**. Scroll to **Your apps**, click the **</>** (web) icon, give the app a nickname, and register it. You don't need Firebase Hosting at this step.
5. Firebase will show you a `firebaseConfig` object with values like `apiKey`, `authDomain`, `projectId`, etc. Copy those.
6. Open `index.html` in any text editor, find the block near the top of the `<script>` section that says `FIREBASE SETUP`, and paste your real values in place of the `PASTE_YOUR_...` placeholders.

## Part 2 — Put it on the web (GitHub Pages, free)

1. Go to https://github.com and create a free account if you don't have one.
2. Click **New repository**. Name it anything (e.g. `counter-cellar`), keep it **Public**, and create it.
3. Click **Add file → Upload files**, drag in all 5 files from your folder, and commit them.
4. Go to the repo's **Settings → Pages**. Under "Branch," choose `main` and `/ (root)`, then save.
5. GitHub will give you a URL after a minute or two, like `https://yourname.github.io/counter-cellar/`. That's your live app.

## Using it on phones and computers

- **Computer:** just open the URL in any browser.
- **Phone (Android/Chrome):** open the URL, tap the menu (⋮), tap **Add to Home screen** or **Install app**.
- **Phone (iPhone/Safari):** open the URL, tap the Share icon, tap **Add to Home Screen**.

Everyone who opens that link — on any device — sees and edits the same live data, because it's all reading from the same Firestore database, not from a single phone or browser.

## About security

Firestore's "test mode" (step 3 above) allows anyone with the URL to read and write the data, with no login required — fine for a quiet start, but it expires after 30 days and, more importantly, means anyone who finds the link can see and change everything, including the back-office PIN in the raw data. The app's PIN screen only hides the UI, not the underlying data.

Two ways to tighten this later, whenever you're ready — happy to help with either:
- **Simple:** Firestore security rules that require a shared secret key before allowing writes.
- **Proper:** Firebase Authentication so each staff member logs in with their own account, and rules that check who's asking.

Neither is needed to get started — just something to revisit before this holds numbers you really care about.
