# Host this site on GitHub Pages (free, about 5 minutes)

Upload everything in this folder **except this HOW-TO-HOST.md**: `index.html`, `privacy-policy.html`, `terms-of-service.html`, `style.css`, `icon.png`, `share.jpg`, the `shots` folder (5 images) and `.nojekyll`.

1. Sign in at https://github.com as **Karan381**.
2. Top-right **+** → **New repository**
   - Repository name: **`swarm-hive`** (use exactly this so the links in the game match)
   - Visibility: **Public** (Pages is free only for public repos)
   - Click **Create repository**
3. On the new repo page click **uploading an existing file**, then drag in the files above, **including the `shots` folder**, and click **Commit changes**.
   - `.nojekyll` is hidden in Windows Explorer. It's optional, so it's fine to skip it.
4. Repo **Settings** → **Pages** (left menu)
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**
5. Wait 1–2 minutes and refresh. GitHub shows: *Your site is live at*
   `https://karan381.github.io/swarm-hive/`

Your links:

| What | URL | Where it goes |
|---|---|---|
| Privacy policy | `https://karan381.github.io/swarm-hive/privacy-policy` | Play Console → App content → Privacy policy, **and** Store listing |
| Terms of service | `https://karan381.github.io/swarm-hive/terms-of-service` | already linked inside the game |
| Website | `https://karan381.github.io/swarm-hive/` | Store settings → Website |

Open the privacy link on your phone to check it works **before** pasting it into Play Console.

## Important
- The game's **Settings → Privacy Policy / Terms** buttons open these exact URLs. So the repo **must** be named `swarm-hive` under the account Karan381. If you use a different name or account, tell me and I'll rebuild the AAB with the new links.
- The "Get it on Google Play" button on the home page works only after the game is published.
- If you change anything in the game's data use (for example, adding analytics, login or a server), the policy must be updated too.
- For `app-ads.txt` (needed for real AdMob earnings), see the last section of `store-listing/APP-CONTENT-FORMS.md`.
