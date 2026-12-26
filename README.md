# The Hobby Making

## Put it online (GitHub Pages)
1. On github.com, click **New repository**, name it `hobby-making`, set it to **Public**, and create it.
2. Click **uploading an existing file**, drag in `index.html`, `config.js` and `README.md`, then **Commit changes**.
3. Go to **Settings > Pages**. Under *Branch*, choose `main`, then **Save**.
4. After a few minutes your site is at `https://YOUR-USERNAME.github.io/hobby-making/`.

It works now, but saves only on the device you are using.

## Turn on sync (once, free)
1. Go to console.firebase.google.com and **create a project**. Analytics can be off. Stay on the free Spark plan.
2. In the project, **add a Web app** (the `</>` icon). Copy the `firebaseConfig` values it shows.
3. Open **Authentication > Sign-in method** and enable **Google**.
4. In **Authentication > Settings > Authorized domains**, add `YOUR-USERNAME.github.io`.
5. Open **Firestore Database > Create database** (production mode).
6. In the **Rules** tab, replace everything with this and **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

7. On GitHub, open `config.js`, click the pencil, and replace `null` with your values:

```js
window.FIREBASE_CONFIG = {
  apiKey: "paste",
  authDomain: "paste",
  projectId: "paste",
  appId: "paste"
};
```

8. Commit, wait a few minutes, open your site and press **Sign in to sync** on each device.

These values are safe to be public; the rules above are what keep your data private.

## Good to know
- **Backup:** the Home page has *Download backup* and *Restore backup*.
- **Printing:** open a receipt and press *Print*. Choose "Save as PDF" if you have no printer.
