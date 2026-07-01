# Outdoorsman — Privacy Policy (hosting)

This repo hosts the public **privacy policy** for the Outdoorsman app, required
by the Google Play listing (the app uses approximate location).

`index.html` is a self-contained styled page. `PRIVACY.md` (in the app repo) is
the source text.

## Publish on GitHub Pages

1. Push this folder to a public GitHub repo (e.g. `outdoorsman-privacy`).
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch `main`,
   folder **`/ (root)`** → **Save**.
3. After ~1 minute the policy is live at
   `https://<your-user>.github.io/outdoorsman-privacy/`.
4. Paste that URL into Play Console → **Store listing → Privacy policy** and
   **App content → Data safety**.

To update: edit `index.html` (keep it in sync with the app's `PRIVACY.md`),
commit, and push — Pages redeploys automatically.
