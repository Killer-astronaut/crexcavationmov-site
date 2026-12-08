# crexcavationmov.com

Website for **C&R Excavation LLC** (Huntington, WV). Plain HTML, no build step.
Hosted free on **GitHub Pages** from this repo, the same way getlokei.com is.

## Making an edit
1. Open the file in any editor (most text is in `index.html`).
2. Preview it: double-click `index.html` to open it in your browser.
3. Publish:
   ```bash
   git add -A
   git commit -m "Describe the change"
   git push
   ```
   GitHub rebuilds the site in about a minute. Refresh crexcavationmov.com to see it.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole home page: header, services, team, quote form, footer |
| `privacy.html` | Privacy policy (`/privacy`) |
| `quote.html` | Forwards old `/quote?service=…` links to the form with that service picked |
| `logo-badge.png`, `hero-excavator.jpg`, `excavator-card.jpg` | Images |
| `share-image.jpg` | The picture shown when someone texts or posts the link |
| `sitemap.xml`, `robots.txt` | For Google. Submit the sitemap in Google Search Console |
| `CNAME` | Tells GitHub Pages the custom domain. **Don't delete it** |
| `_redirects` | Netlify-only old-page redirects. GitHub ignores it; kept in case the site moves |

## Common edits (all in `index.html`)
- **Phone numbers:** search for `tel:+1` and the number text; each number appears in the header, hero, team section, contact list and footer.
- **Quote form:** `FORM_ENDPOINT` near the bottom (Formspree). Change who gets the emails in Formspree, not in the code. `ALERT_EMAILS` is only the backup "Email my request" button.
- **Service-size choices on the form:** the `SIZES` list near the bottom.
- **Christmas theme (frost, snow, lights on the slogan):** on while `<body class="holiday">`. To turn it off after the holidays, change that line to `<body>` and push. Everything for it sits between the `HOLIDAY THEME` comments.
- **Winter tree removal card:** the `<div class="services-extra">` block right under the services (the small Tree Removal card). Delete that block in spring. Its tree is green with twinkling ornaments while the Christmas theme is on, and plain yellow without it.
- **Job photos:** add the image file, then swap it into a service card (see `.svc-photo` on the Excavation card).

## Domain and email (Turbify)
- Domain `crexcavationmov.com` is managed at **Turbify** (Domain Control Panel → DNS).
- Website records: `A @` → GitHub Pages `185.199.108.153` (Turbify allows only one `@` A record) and `CNAME www` → `killer-astronaut.github.io`.
- **Never change the MX records or the `mail` CNAME.** They run C&R's Turbify Business Email.
- Quote requests go to C&R's **Formspree** form "Website quote requests" (`https://formspree.io/f/xgayedyr`, account c.r.excavation11@gmail.com). Recipients are set in Formspree; every request is also saved there under Submissions.
- Business Email (Turbify Email Control Panel): 1 mailbox, `info@crexcavationmov.com` (display name "C and R Excavation LLC"; Turbify doesn't allow "&"). Planned aliases into the same inbox: `carl@`, `rex@`, `codi@`. Webmail: https://mail.turbify.com/login
