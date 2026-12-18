# Street Stoic Studio website: hosting and TikTok setup

Three pages for the TikTok developer app: `index.html` (home), `terms.html`, `privacy.html`, plus `style.css`.
No scripts, no cookies, no tracking.

## 1. Fill in three blanks
Every page has these placeholders. Replace them before hosting (or tell Claude the values to put in):
- `OWNER_NAME`: the name the studio is run under (your name or business name)
- `COUNTRY`: your country
- `CONTACT_EMAIL`: a contact address for the studio (a separate studio address is better than a personal one)

## 2. Host it for free on GitHub Pages
1. Sign in at github.com (create a free account if you have none).
2. New repository, name it `streetstoicstudio`, Public, then "uploading an existing file" and drag in the four files from this `site` folder. Commit.
3. Settings, Pages, Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. After a minute the site is at `https://<your-github-name>.github.io/streetstoicstudio/`
   - Terms: `.../streetstoicstudio/terms.html`
   - Privacy: `.../streetstoicstudio/privacy.html`

(Any other free static host works too, such as Cloudflare Pages or Netlify, as long as you can add a file to it for TikTok's check.)

## 3. TikTok developer app (developers.tiktok.com)
1. Log in with your TikTok account, then Manage apps, Connect an app.
2. Platform: **Desktop**. App name: Street Stoic Studio Command Center. Category: Entertainment or Lifestyle.
3. Website URL, Terms of Service URL, Privacy Policy URL: the three links above.
4. URL verification: TikTok gives you a small signature file. Upload it to the same GitHub repository (top folder), wait a minute, then press Verify in TikTok.
5. Products: add **Login Kit**, **Content Posting API** (turn on Direct Post) and keep the default **Display API** scopes.
   Scopes: `user.info.basic`, `user.info.profile`, `user.info.stats`, `video.list`, `video.upload`, `video.publish`.
6. Login Kit redirect URI (Desktop): `http://127.0.0.1:*/callback/`
7. Start in a **Sandbox** and add your own TikTok account as a target user, so the app can be tested without review.
8. Do not paste the Client key or Client secret into chat. The app will have a field that saves them straight to the macOS Keychain.

## What to expect
- Until TikTok audits the app, direct posts can only be private (your account must be private while posting), and at most 5 accounts may post a day.
- The audit wants a demo video of the posting screen. The app will be built to TikTok's posting rules first, then you record the demo.
- TikTok says audited apps should be "intended for a wide audience". A tool used by one studio may be refused; in that case the app still measures your TikTok and sends drafts you finish in the TikTok app, if TikTok approves the `video.upload` scope.
