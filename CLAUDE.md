# harisaran.dev

Personal landing page for Harisaran Vasu. Hand-written static HTML, no build step,
no framework, no package.json. Two pages: `index.html` and `privacy.html`.

The folder is `~/Projects/personal-site`, but the remote is **`2mcontra/portfolio`**
(the repo kept its old name after the Next.js site it used to hold was replaced).

## The design system is a skill

`~/.claude/skills/contra-design/` holds this page's design system in
reusable form — tokens, components, dashboard patterns and the font
embedding script — so other sites, panels and tools match it. Invoke it
with `/contra-design` or just ask for something "in my style".

**This page is the source of truth.** If the skill and `index.html`
disagree, fix the skill.

## Non-negotiables

These came from the owner directly. Do not trade them away for convenience.

1. **Zero network requests at runtime.** Measured: 0 sub-resources. Fonts are embedded
   in the CSS as base64 woff2 — never reintroduce Google Fonts, a CDN, an analytics
   snippet, or any external asset. Each page is self-contained, and that is the point.
2. **Nothing that reads as loading.** No scroll-reveal fades, no skeletons, no spinners,
   no `opacity: 0` waiting for an observer. The whole page is painted on the first frame.
3. **The language switch is instant.** It rewrites text already in the page: ~0.6ms of
   DOM work, painted on the next frame. It must never fetch anything.
4. **No photos until the owner supplies one.** There is a commented-out photo slot in the
   hero of `index.html` with instructions. Leave it commented until asked.
5. **Never invent biographical facts.** Age, school, graduation year, what runs on the
   server, project history — if it was not stated, it does not go on the page.

## Design

Direction came from spragadheeshraj.com: black canvas, high-contrast serif italic display,
monospace labels, hairline rules instead of boxes. Restrained, not flashy.

Layout concept: one left-aligned editorial column, each section introduced by a mono label
sitting in the left margin (`.sec-grid` = label column + content), hairlines dividing
instead of cards. Deliberately single-theme dark — `color-scheme: dark`, every colour set
explicitly, no light-mode variant.

Tokens live at the top of the `<style>` block in each page:

| Token | Value | Role |
|---|---|---|
| `--ink` | `#0b0a09` | warm black canvas |
| `--ink-2` | `#121110` | raised surface |
| `--bone` | `#f2f0eb` | primary text |
| `--bone-dim` | `#b6b2aa` | secondary text |
| `--muted` | `#8a867f` | labels, captions |
| `--line` / `--line-strong` | `rgba(242,240,235,.13)` / `.28` | hairlines |
| `--ember` | `#d8a657` | the single accent — links, hover, focus. Use sparingly |
| `--up` | `#8fbf6f` | semantic only: a service is running |

Type: **Instrument Serif** (display, often italic), **Instrument Sans** (body, one variable
file covering 400–600), **IBM Plex Mono** (labels, data, buttons — uppercase, `.16em`
letter-spacing). All three are SIL OFL, latin subset only, which covers French accents.

### Accessibility floors, already met — keep them

- Every text colour clears 4.5:1 on the canvas (dimmest label `--muted` is 5.46:1)
- Smallest type is 11px; nothing below that
- Interactive targets are at least 44px tall
- `:focus-visible` draws a visible ember outline
- `prefers-reduced-motion` kills animation, including the services marquee

## The bilingual layer

English lives in the HTML and is the source of truth. French lives in a `FR` dictionary
in the page script, keyed by `data-i18n` attributes. On switch, the script caches each
element's original `innerHTML` in a `Map`, then swaps; switching back restores from cache.
Values may contain markup (`<em>`, `<b>`, links), so the swap uses `innerHTML`, not
`textContent`.

- The choice persists in `localStorage` under **`lang`**, shared by both pages
- First visit auto-detects: a browser set to French opens in French
- `document.documentElement.lang` is updated too
- **Every string you add needs both languages**, including anything built in JS

## index.html

Sections: hero, spec row (age / school / field / based), about, selected work, the rack,
off the clock, trivia, elsewhere, footer.

- **The rack** is an infinite CSS marquee of self-hosted services, built from a `services`
  array in the script and duplicated for the loop (the second copy is `aria-hidden`).
  It must **keep scrolling under the cursor** — the owner asked for the hover-pause to go,
  so do not reintroduce `animation-play-state: paused`. The list is real, as of
  2026-12-15: what runs on `contras-server` (a Dell OptiPlex 3050, Ubuntu Server, Docker,
  reached over Tailscale). Keep names and the one-word categories in step with the
  server, and every category needs a `KINDS_FR` entry.
- **Trivia** is a button cycling 60 true internet facts per language. A shuffled bag
  empties before refilling, so nothing repeats in a round. The fact index is preserved
  across a language switch — Fait 48 is Fact 48, translated. Both arrays must stay the
  same length and in the same order; a guard falls back to the shorter one.
- **Selected work** currently holds three empty numbered slots. A commented card template
  sits above them.

## privacy.html

Written for Google verification. Describes what the site actually does: `lang` in
localStorage, no cookies, no analytics, no third-party assets, GitHub Pages' own request
logs, Cloudflare seeing DNS queries only, GDPR (owner is in France).

**If analytics, AdSense, a form or embedded content is ever added, this page becomes false
and must be rewritten first.** Its claim of "no third party" is load-bearing.

## Still placeholder

- Three empty project slots
- `resume.pdf` does not exist; both Résumé buttons 404 until it is added
- The hero photo slot

## Deployment

GitHub Pages serves `main` from the repository root. Push and it deploys; a build takes
about 30 seconds.

- `CNAME` holds `harisaran.dev`; `.nojekyll` stops Jekyll touching hand-written HTML
- Live at https://harisaran.dev with Enforce HTTPS on, so http 301s to https and www
  301s to the apex
- Certificate is Let's Encrypt, requested and renewed by GitHub

### DNS, at Cloudflare

Four A records and four AAAA at the apex pointing to GitHub Pages, plus `www` as a CNAME
to `2mcontra.github.io`. **All must stay DNS-only (grey cloud.)** Proxying them breaks the
HTTP-01 challenge and GitHub cannot renew the certificate. If the orange cloud is ever
turned on, SSL/TLS mode must be Full (strict) or the site redirect-loops.

If a certificate ever refuses to issue while DNS is demonstrably correct, the fix is to
remove the custom domain and re-add it (`PUT /repos/{owner}/{repo}/pages` with
`cname: null`, then again with the name) — that requeues verification. It took about 40
seconds when the first attempt sat stuck for 11 minutes.

### Pushing

There are no SSH keys on this machine. Push over HTTPS with the `gh` token, without
persisting it:

```sh
git -c credential.helper='!f() { echo username=x-access-token; echo "password=$(gh auth token)"; }; f' push origin main
```

Commit identity for this repo: `HARISARAN404 <113167317+HARISARAN404@users.noreply.github.com>`.

## History

The repo held a Next.js portfolio with Docker and a Cloudflare Tunnel setup until this
static page replaced it. That history is intact — `git show 1794469` has the deploy config,
and `public/logos/` there holds EPITA and hitech logos if they are ever wanted again.
