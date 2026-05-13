# shadow-blaster-privacy

Static site hosting the Shadow Blaster privacy policy + account-deletion page. Required by Google Play for any app that processes user data or subscriptions.

## Pages
- [`index.html`](./index.html) — Privacy Policy (linked from Play Console → App content → Privacy policy)
- [`delete-account.html`](./delete-account.html) — Data deletion request page (linked from Play Console → App content → Data deletion)

## Deploying to GitHub Pages

1. Create a new public GitHub repo (suggested name: `shadow-blaster-privacy`)
2. Copy these files into the repo root
3. Push to `main` branch
4. Repo → Settings → Pages → Source = "Deploy from a branch" → Branch = `main` → folder = `/ (root)` → Save
5. Wait ~30 seconds for first deploy
6. Site is live at `https://<your-github-username>.github.io/shadow-blaster-privacy/`

## URLs to paste into Play Console
| Field | URL |
|---|---|
| Privacy policy | `https://<username>.github.io/shadow-blaster-privacy/` |
| Account/data deletion | `https://<username>.github.io/shadow-blaster-privacy/delete-account.html` |

## When to update
- Whenever the App's data collection changes (new analytics SDK, new third-party processor, etc.) — bump the "Last updated" date inside the HTML
- Whenever your support email or business address changes
