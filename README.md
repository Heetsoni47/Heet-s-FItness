# Heet's RecompAI

Adaptive fitness, football and eggetarian nutrition coach. It's a Progressive Web App you add to your iPhone Home Screen.

## 1. Put it on GitHub (about 5 minutes, no coding)

1. Go to **github.com**, sign in, then tap **+ → New repository**.
2. Name it `recompai`, set it to **Public**, and tap **Create repository**.
3. Tap **"uploading an existing file"**. Drag in **everything inside this folder**: `index.html`, `app.js`, `app.css`, `sw.js`, `manifest.json`, `README.md` and the `icons` folder. Then tap **Commit changes**.
   - `index.html` must be at the top level of the repo, not inside another folder.
4. Go to **Settings → Pages**. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, and tap **Save**.
5. Wait 1–2 minutes. Your app is live at `https://YOUR-USERNAME.github.io/recompai/`

## 2. Add it to your iPhone Home Screen

1. Open that link in **Safari** (it has to be Safari).
2. Tap **Share** (the square with an arrow), then **Add to Home Screen**, then **Add**.
3. Open RecompAI from your Home Screen. It runs full-screen and works offline.

## 3. Turn on the free AI

1. Go to https://aistudio.google.com/apikey, sign in with Google, and tap **Create API key**.
2. In the app, go to **Home → settings icon (top right) → Free AI — Google Gemini**, paste the key, and tap **Save**.

The key is stored only on your phone and is sent only to Google.

## 3b. Backup AI (if Gemini says "limit reached")
In **Settings → Free AI** you can also paste a free **Groq** key (console.groq.com/keys) or **OpenRouter** key (openrouter.ai/settings/keys). If one service fails, the app switches to the next automatically.

## 4. Optional: cloud backup with Firebase

Without Firebase, all your data is saved on your phone. To back it up as well:

1. Go to https://console.firebase.google.com, tap **Add project**, and stay on the free Spark plan.
2. **Build → Authentication → Get started → Email/Password → Enable**.
3. **Build → Firestore Database → Create database** (production mode), then go to **Rules** and paste this:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{db}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```
4. **Project settings → Your apps → Web (</>)**. Register the app and copy the `firebaseConfig` object.
5. In the app's Settings, paste it under **Cloud Backup**, then **Create account**.

Progress photos never leave the phone.

## Updating the app later
Upload the new files over the old ones on GitHub. The app picks up the update the next time it opens (close it and reopen it if needed).

## Safety
This app is built for a growing 15-year-old. Calories never go below 2,400 kcal, there are no supplements, no max-effort tests, and no table exercises. If anything causes pain or dizziness, stop and tell a parent, coach or doctor.
