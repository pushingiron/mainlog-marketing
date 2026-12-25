# Aircraft Logs Marketing Site

Marketing website for [Aircraft-Logs.com](https://aircraft-logs.com) — AI-powered aircraft maintenance tracking.

## Pages

- **index.html** — Landing page (hero, features, AI spotlight, pricing, FAQ)
- **pricing.html** — Detailed pricing with FAQ
- **about.html** — Jim's story and company values
- **blog.html** — Blog index; posts are in `blog/`
- **contact.html** — Contact form and info
- **404.html** — Shown by GitHub Pages for any missing URL. Forwards old app URLs (e.g. `/faa_ads/611`, from when the app ran on this domain) to `app.aircraft-logs.com`
- **llms.txt** — Plain-text product summary for AI assistants
- **sitemap.xml** — Every page with its `lastmod` date. Add new pages here and update `lastmod` when a page changes
- **`<key>.txt` + `.github/workflows/indexnow.yml`** — IndexNow: after each push to `main`, changed pages are sent to Bing and other IndexNow search engines. The key file must stay at the site root

Feature claims, prices and limits must match the app and its user manual (`MainLog/doc/user-manual`).

## Hosting

This site is designed for **GitHub Pages** (free hosting):

### Quick Setup

1. Create a new GitHub repo (e.g., `aircraft-logs-site`)
2. Push these files to the `main` branch
3. Go to **Settings → Pages**
4. Set source to "Deploy from a branch" → `main` → `/ (root)`
5. Your site will be live at `https://yourusername.github.io/aircraft-logs-site/`

### Custom Domain

To use `aircraft-logs.com` or `www.aircraft-logs.com`:

1. In GitHub Pages settings, enter your custom domain
2. Add DNS records at your registrar:
   - **A records** pointing to GitHub's IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
   - **CNAME** for `www` pointing to `yourusername.github.io`
3. Check "Enforce HTTPS"

### Recommended Domain Setup

- `aircraft-logs.com` → GitHub Pages (this marketing site)
- `app.aircraft-logs.com` → Digital Ocean/Hatchbox (Rails app)

## Contact Form

The contact page uses [Formspree](https://formspree.io) for form handling:

1. Sign up at formspree.io (free tier: 50 submissions/month)
2. Create a new form
3. Replace `YOUR_FORM_ID` in `contact.html` with your form ID

## Customization

### Screenshots
Replace the placeholder divs in `index.html` with actual app screenshots:
```html
<img src="images/dashboard-screenshot.png" alt="Aircraft Logs Dashboard" class="hero-screenshot">
```

### Photo
Replace the placeholder in `about.html` with a real photo of Jim/the airplane.

### Blog Posts
When ready to write real posts, create individual HTML files (e.g., `blog/understanding-ads.html`). For a proper blog with markdown support, consider migrating to Hugo later.

### Colors
All colors are CSS custom properties in `styles.css` under `:root`. The palette:
- Navy (#0B1D33) — Trust, professionalism
- Amber (#D4883A) — Action, warmth
- Cream (#F6F2EC) — Background warmth
- Sky (#89B0D3) — Aviation feel

### Fonts
- **Instrument Serif** — Headlines (elegant, readable)
- **DM Sans** — Body text (clean, modern)

Both loaded from Google Fonts.
