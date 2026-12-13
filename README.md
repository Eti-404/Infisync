# Infisync Global

Website updates, Elementor templates, project notes, and current site status for [infisyncglobal.com](https://infisyncglobal.com).

## Basic info

- **Live site:** https://infisyncglobal.com
- **Platform:** WordPress with Elementor, GTranslate, LiteSpeed Cache, and Wordfence Security

## Live status right now

The live site is currently returning an **HTTP 500 Internal Server Error** across `/`, `/wp-json/`, and `/robots.txt`. WordPress outputs its critical error page on signed-in requests as well, meaning a PHP fatal error is occurring during WordPress startup. See `docs/incident-500-critical-error.md` for recovery steps.

## What's in this repo

- `docs/phase-1-hero-speed-cleanup.md` through `docs/phase-5-education-talent-pathways.md` - Elementor, GTranslate, blog, and layout updates
- `docs/post-phase5-hardening-and-media.md` - later UI refinements, Wordfence setup, visa section centering, and hero video optimization
- `docs/incident-500-critical-error.md` - notes on the current HTTP 500 critical error
- `templates/` - exported Elementor JSON layouts (`16137` destinations, `11150` Education & Talent Pathways) and centered visa guide HTML
- `assets/favicon-infisync-global.png` - site favicon
- `ANALYSIS.md` and `STATUS.md` - full recap and current live status
