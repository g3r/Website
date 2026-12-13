# GitHub Pages Website Template for Google API Branding

A clean, dependency-free static website template designed for **GitHub Pages** that includes everything required by the **Google Cloud Console → Google Auth Platform → Branding** (OAuth consent screen) registration and verification process:

- **Application Home Page** (`index.html`) — publicly accessible landing page with clear app description, data-usage summary, and visible links to the Privacy Policy and Terms of Service.
- **Application Privacy Policy** (`privacy.html`) — includes Google API Services User Data Policy & Limited Use disclosure, scope descriptions, data retention, and revocation/deletion instructions.
- **Application Terms of Service** (`terms.html`) — covers acceptable use, OAuth authorization, termination, disclaimers, and governing law.
- **Zero-JS Static Rendering** — all content and links are pure static HTML/CSS so Google's automated verification crawlers can read every page without JavaScript execution issues.

---

## Files Included

| File | Purpose |
| --- | --- |
| `index.html` | Application Home Page |
| `privacy.html` | Application Privacy Policy |
| `terms.html` | Application Terms of Service |
| `styles.css` | Responsive light/dark stylesheet |
| `assets/logo.svg` | Placeholder vector icon (favicon & header logo) |
| `.nojekyll` | Disables Jekyll processing on GitHub Pages |

---

## 1. Customize Placeholders

Search and replace the bracketed placeholders across `index.html`, `privacy.html`, and `terms.html`:

| Placeholder | What to Replace It With |
| --- | --- |
| `[App Name]` | Exact App Name configured in Google Cloud Branding |
| `[Short Tagline]` | Brief tagline for the `<title>` |
| `[Developer or Company Name]` | Your legal name, GitHub handle, or company name |
| `[support@example.com]` | Support/privacy contact email (must be monitored) |
| `[github-username]` / `[repo-name]` | Your GitHub username and repository name |
| `[Month Day, Year]` | Effective and last-updated dates |
| `[Your State/Country]` | Jurisdiction for Governing Law in `terms.html` |
| `[https://your-app-launch-url.example.com]` | URL to launch your app (or remove the button if not a web app) |

> **Important:** Make sure the **Google API Data (Scopes Requested)** section in `privacy.html` accurately matches the OAuth scopes you request in Google Cloud Console, and that your **Data Storage** description reflects your actual implementation.

> **App Logo Note:** Google's Branding page requires uploading a square **PNG or JPG** logo (`120×120 px` or larger, max 1 MB). `assets/logo.svg` is used for the website header/favicon—export a `120×120 px` PNG version when uploading to Google Cloud Console.

---

## 2. Host on GitHub Pages

1. Push this repository to GitHub (make sure the repository is **Public** if using the free GitHub plan so Google's crawlers can access the site).
2. In your GitHub repository, go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Your site will be published at:
   - `https://<github-username>.github.io/<repo-name>/` (project site), or
   - `https://<github-username>.github.io/` (if the repo is named `<github-username>.github.io`), or
   - `https://<your-custom-domain>/` (if you configure a custom domain / `CNAME` file).

---

## 3. Verify Domain Ownership in Google Search Console

Google requires your OAuth homepage domain to be verified in **Google Search Console** under the same Google account (or an authorized user) managing your Google Cloud project:

- **Option A — GitHub Pages URL (`username.github.io`):**
  1. Open [Google Search Console](https://search.google.com/search-console) and add a **URL prefix** property (for example, `https://<github-username>.github.io/<repo-name>/` or `https://<github-username>.github.io/`).
  2. Choose the **HTML tag** verification method, copy the `<meta name="google-site-verification" ... />` tag, and uncomment/paste it into `<head>` in `index.html`.
  3. Commit and push, wait for GitHub Pages to redeploy, and click **Verify** in Search Console.
  *(Note: Some Google OAuth verification reviews require verifying a custom domain you fully control rather than a shared `github.io` suffix—if your project requires sensitive/restricted scope verification, a custom domain pointed to GitHub Pages via DNS + `CNAME` is strongly recommended.)*
- **Option B — Custom Domain (Recommended for Production Verification):**
  1. Point your custom domain to GitHub Pages and verify the root domain in Google Search Console via a DNS `TXT` record.

---

## 4. Fill Out Google API Branding Page

In **Google Cloud Console → Google Auth Platform → Branding** (or **APIs & Services → OAuth consent screen**):

| Google Branding Field | Value to Enter |
| --- | --- |
| **App name** | Same `[App Name]` shown on `index.html` |
| **User support email** | Your developer support email |
| **App logo** | Upload a `120×120 px` (or larger) PNG/JPG logo |
| **Application home page** | `https://<github-username>.github.io/<repo-name>/` |
| **Application privacy policy link** | `https://<github-username>.github.io/<repo-name>/privacy.html` |
| **Application terms of service link** | `https://<github-username>.github.io/<repo-name>/terms.html` |
| **Authorized domains** | `<github-username>.github.io` (or your custom domain, without `https://`) |
| **Developer contact information** | Your developer contact email |

### Pre-Submission Checklist
- [ ] Homepage (`index.html`) loads publicly with HTTP 200 (no login wall).
- [ ] Homepage visibly links to `privacy.html` and `terms.html`.
- [ ] App name on the homepage matches the App Name in Google Cloud Branding.
- [ ] Privacy Policy URL in Google Cloud Branding matches the live `privacy.html` URL.
- [ ] Privacy Policy accurately lists requested Google OAuth scopes and includes the Limited Use disclosure.
