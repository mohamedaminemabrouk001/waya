# NHAREK MABROUK: put it online and install it on any phone

Everything here is free. Total time: about 20 minutes.

What is in this folder

| File | Role |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest`, `sw.js` | Make it installable and usable offline |
| `firebase-config.js` | Where you paste your Firebase settings (step 2) |
| `firestore.rules` | The privacy rules you publish in Firebase (step 2) |

Without Firebase the app already works: your data stays on the phone. Firebase adds real accounts (email and password, password reset) and syncing between devices.

## Step 1. Put the app online with GitHub Pages

1. Create a free account on github.com.
2. Click **New repository**, name it `nharek-mabrouk`, keep it **Public**, create it.
3. Click **uploading an existing file**, drag in **all the files and the `icons` folder** from this folder, then **Commit changes**.
4. Go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
5. After a minute the page shows your link: `https://YOUR-USERNAME.github.io/nharek-mabrouk/`. Open it. This is the link you give to anyone.

## Step 2. Turn on accounts with Firebase (free Spark plan)

1. Go to console.firebase.google.com and sign in with a Google account. Click **Create a project**. Turn Google Analytics off. Create.
2. **Build > Authentication > Get started**. Under Sign-in method, enable **Email/Password** (only the first switch). Save.
3. **Build > Firestore Database > Create database**. Choose a location near your users (for Tunisia, `eur3` or `europe-west`). Start in **production mode**.
4. In Firestore, open the **Rules** tab. Replace everything with the content of `firestore.rules` from this folder, then **Publish**. This is what keeps each person's data private.
5. Back on the project home page, click the **web icon `</>`** to add a web app. Give it any name and do not tick Hosting. Firebase shows a `firebaseConfig` block.
6. Open `firebase-config.js` in this folder and copy the values over the `PASTE_...` placeholders (apiKey, authDomain, projectId, appId, and the others if shown).
7. **Authentication > Settings > Authorized domains > Add domain**: add `YOUR-USERNAME.github.io`. Without this, sign-in is refused.
8. Upload the edited `firebase-config.js` to your GitHub repository (open the file there, pencil icon, paste, commit).

The Firebase keys are not secret. The rules in step 4 are what protect the data, so do not skip them.

## Step 3. Install on a phone

- **Android (Chrome):** open your link, then Settings in the app shows **Install the app**, or use the browser menu **Install app**.
- **iPhone or iPad (Safari only):** open your link, tap the **Share** button, then **Add to Home Screen**.

The app then opens full screen with its own icon and works offline. Changes made offline are saved on the phone and sync the next time the person signs in online.

## Updating the app later

Upload the new `index.html` to GitHub, and also change `VERSION = 'nm-v1'` to `'nm-v2'` (then `nm-v3`, and so on) in `sw.js`. Phones then pick up the update the next time they open the app.

## Good to know

- **Notifications:** a web app cannot send reliable reminders while it is closed. The reminders appear inside the app, and **Settings > Reminders > Add daily reminders to my calendar** downloads a calendar file that gives real phone alerts.
- **AI suggestions:** this version uses built-in ideas and messages. Real AI (the free Gemini API) needs a small server to hide your key, which can be added next.
- **Play Store / App Store:** not needed. If you ever want a store listing, this same app can be wrapped with Capacitor (Google Play costs $25 once, Apple $99 a year and needs a Mac).
- **Deleting data:** in Settings, **Delete account** removes a person's cloud data and their login.
- **Cost:** the Firebase free plan is plenty for friends and a small audience. If you ever go past it, you can watch usage in the Firebase console.
