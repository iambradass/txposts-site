# TX Posts website (txposts.com): read this before changing anything

Instructions for AI coding assistants (ChatGPT/Codex, Claude, Cursor, Copilot, etc.) and the people using them.

## How the site works

- Plain static HTML. No framework, no build step, no npm. Each page is one self-contained `.html` file with its own inline CSS and JavaScript.
- Hosting is Hostinger, auto-deployed from this GitHub repo. **Anything pushed to `main` goes live on txposts.com shortly after.** There is no staging site.
- DNS is managed elsewhere. Nothing in this repo controls DNS.
- **This repository is public.** Never commit passwords, API keys, tokens, customer names, phone numbers, or order data.

## Page map

| URL | File |
|---|---|
| `/` | `index.html` |
| `/services` | `services/index.html` |
| `/pricing` | `pricing/index.html` |
| `/order` | `order/index.html` (the order form; see below) |
| `/faq` | `faq/index.html` |
| `/privacy-policy` | `privacy-policy/index.html` |
| `/terms-and-conditions` | `terms-and-conditions/index.html` |
| `/watch-party-rsvp` | `watch-party-rsvp.html` |
| `/watch-party-checkin` | `watch-party-checkin.html` |
| (not found) | `404.html` |

Images and the logo live in `assets/`.

## Do not break these: they carry real orders and leads

1. **The order form (`order/index.html`).** When a customer submits, the page's JavaScript POSTs the order as JSON to two places:
   - `GHL_WEBHOOK_URL`: GoHighLevel. This creates the customer's contact and opportunity and starts the text messages. If this breaks, orders stop arriving.
   - `BACKUP_LOG_URL`: an independent backup log (n8n) that keeps a copy of every order and retries GoHighLevel if it failed.

   Rules: do not change either URL, do not remove either call, and do not rename or remove fields in the submitted payload (GoHighLevel maps those field names). Changing the look, text, and layout of the form is fine. Changing *what it sends* must be coordinated with whoever manages the TX Posts GoHighLevel account first.

   After any edit to `order/index.html`, open `/order` in a browser, open the developer console, and confirm there are no JavaScript errors. A JS error on this page means lost orders. Do not submit test orders on the live site without telling the GoHighLevel admin: a test creates a real contact in GoHighLevel and may send texts to the phone number entered.

2. **Watch party pages** (`watch-party-rsvp.html`, `watch-party-checkin.html`) POST to n8n webhooks. Same rule: keep the URLs and field names.

3. **`.htaccess`** controls clean URLs (`/order`, not `/order.html` or `/order/`), HTTPS, and www-to-apex redirects. A typo here can take the whole site down with a 500 error. If you edit it, push and then immediately load several pages to confirm the site still works. Link to pages as `/order`, `/pricing`, etc., never with `.html` or a trailing slash.

4. **Verification files: do not delete or rename.** `googleede4a56dd6ae74eb.html` (Google Search Console) and `622d32b5d49485ab9458c62d19ed07e6.txt` (IndexNow key).

## SEO conventions

- Every page has `<link rel="canonical" href="https://txposts.com/<page>">` and a unique `<title>` and meta description.
- Every public page is listed in `sitemap.xml`. When you add a page: create `newpage/index.html`, give it a canonical tag, add it to `sitemap.xml`, and link to it from the navigation/footer. When you change a page, update its `<lastmod>` date in `sitemap.xml`.

## Working safely

- Make small changes, one topic per commit, with a clear commit message. Small commits are easy to undo.
- Preview locally before pushing: run `python3 -m http.server 8000` in this folder and open `http://localhost:8000/`. (Locally, open folders with a trailing slash, e.g. `/order/`; the clean-URL rules only work on the real server.)
- Check every change at phone width as well as desktop. Most customers are on phones.
- Compress images before adding them (WebP, ideally under 300 KB).
- To undo a bad change: `git revert <commit>` and push. The site returns to the previous version.
- Never force-push, rewrite history, or delete the `main` branch. The git history is the site's undo button.
- `README.md`, `AGENTS.md`, and `CLAUDE.md` are notes for developers; `.htaccess` blocks them from being served on the website.
