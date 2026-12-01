# MGW Strategic Partners website

Static website for MGW Strategic Partners, hosted on GitHub Pages.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `services.html` | Services |
| `approach.html` | Our approach |
| `about.html` | About |
| `contact.html` | Contact |

Shared styles are in `assets/site.css`. Logos, the favicon and the social share image are in `assets/`.

## Publishing (GitHub Pages)

1. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`. Save.
2. **Custom domain**: enter `www.mgwstrategicpartners.com` and save.
3. At the domain's DNS provider, add:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `mgw-strategic-partners.github.io`
4. Once the domain check passes, tick **Enforce HTTPS**.
5. In every page's `<head>`, change the `og:image` and `twitter:image` URLs from `https://mgw-strategic-partners.github.io/mgw-website/` to `https://www.mgwstrategicpartners.com/`, so link previews use the real domain.
6. Add the site to Google Search Console and submit `https://www.mgwstrategicpartners.com/sitemap.xml`.

## Before going live

Replace these placeholders:

- `contact.html`: calendar link, email address, reply time `[2]`, and the form's `action` (for example a Formspree endpoint). Then change the button to `type="submit"`.
- `approach.html`: durations `[X] weeks`, starting price, client revenue range, specialist operators.
- `services.html`: `[specialist sales partner, to confirm]`.

## Brand

| Use | Colour |
|---|---|
| Navy (primary) | `#1E2A3B` |
| Gold (accent) | `#C39A3E` |
| Gold on dark | `#D9B45E` |
| Deep navy (footer) | `#16202E` |
| Mist (alternate sections) | `#F4F5F7` |

Fonts: Source Serif 4 for headings, Inter for body text, both from Google Fonts.
