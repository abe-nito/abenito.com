# abenito.com

Personal site for Abe Nito, product designer at Microsoft (Vancouver). Hosted on GitHub Pages from this repo (main branch, root), with the domain at GoDaddy. DNS is already set up, so don't change it.

## Files
- `index.html`: the home page, plain HTML/CSS. No frameworks or build step.
- `portfolio.html`: the portfolio, behind a simple client-side password (SHA-256 hash in the page; not real security, so nothing confidential goes in it). Asks for the password on every visit with the same popup as the home page (also used by the Portfolio nav link on About; no full-page gate). The popup on other pages passes a one-time sessionStorage "portfolio-pass" so it does not ask twice). Same styles as the home page. Five case-study rows (image left, text right): number, role label (+ optional "Design system" tag), title, description with blue highlights, Azure logo. Intro line: "Full case studies shared on request — hello@abenito.com". Images live in `images/` (webp collages with neutral shadows).
- `about.html`: About page (bio) with a circle-cropped black-and-white portrait (`abe-portrait.png`, transparent PNG, from the clean photo-strip scan; bump `?v=` when replacing it) above the heading. Same styles and analytics as the home page; "Abe Nito" at top links home.
- `resume.pdf`: linked from the page. File names are case-sensitive, so keep it exactly `resume.pdf`.
- `CNAME`: contains `abenito.com`. Never delete or edit it.

## Current design
- A "work in progress" home page. The headline animates between "Hello" and "Kamusta" (it respects reduced motion).
- Copy: "I'm Abe Nito / — product designer at Microsoft" (line break before the dash, no period)
- Links, in this order: About (about.html), Portfolio ("View" opens a password popup; correct password goes to portfolio.html; popup has a "No password? Email hello@abenito.com for access" mailto link), Resume (resume.pdf, opens in a new tab), LinkedIn (linkedin.com/in/abenito, opens in a new tab), Email (hello@abenito.com).
- Style: Helvetica ("Helvetica Neue", Helvetica, Arial), a soft light grey background (#F4F4F2), dark text (#14211D), thin lines between links, and a black circle SVG favicon. Portfolio highlight blue #0B5CAD.
- Inner pages (About, Portfolio) have a top nav: "Abe Nito" (home) on the left; About, Portfolio, Resume, then Email / LinkedIn / Instagram (instagram.com/abenito_) icons and the theme toggle on the right. Current page is underlined. The home page has no nav, just the theme toggle.
- Dark mode on every page: follows the device setting, with a moon/sun toggle top-right (saved in localStorage "theme"). Dark colors: bg #171817, text #EDEDEB, muted #A1A8A5, highlight #7FB0EE. Colors are CSS variables under `[data-theme="dark"]`.

## Analytics
- Google Analytics 4, Measurement ID `G-T7JPN658FL`, on both pages (gtag snippet at the top of `<head>`). Keep it on any new page.
- A small bottom-left notice ("OK" / "Opt out") stores the choice in localStorage and updates consent mode. Ads storage is always denied.
- Custom events: `portfolio_open`, `portfolio_unlocked`, `portfolio_wrong_password`, `resume_click`, `email_click`, `linkedin_click`, `request_access`, `about_click`, `theme_toggle`, `instagram_click`. Use `track('name')` for new ones.

## How to work
- Change only what Abe asks. Don't redesign or switch fonts unless asked.
- Show Abe a preview first and only commit/push after Abe says "deploy". Then tell Abe it'll be live on abenito.com in a minute or two.
- Everything here is public. Flag phone numbers or internal Microsoft figures before publishing.
- Keep replies short and casual.
