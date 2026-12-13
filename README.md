# Infisync Global

Elementor updates, phase docs, and current site status for [infisyncglobal.com](https://infisyncglobal.com).

## Live status right now

The live site is currently down with an **HTTP 500 Internal Server Error** across `/`, `/wp-json/`, `/wp-login.php`, and `/robots.txt`. WordPress is returning its critical error screen on authenticated checks too, so a PHP fatal error is firing during bootstrap. See `docs/incident-500-critical-error.md` for recovery steps via the host error logs.

## Branch history

Work from the previous 5 correction phases is kept on the feature branches and documented in `docs/`:
- `feature/hero-speed-cleanup` (`docs/phase-1-hero-speed-cleanup.md`)
- `feature/destinations-flags` (`docs/phase-2-destinations-flags.md`)
- `feature/testimonials-contact-cleanup` (`docs/phase-3-testimonials-contact-cleanup.md`)
- `feature/gtranslate-blogs` (`docs/phase-4-gtranslate-blogs.md`)
- `feature/education-talent-pathways` (`docs/phase-5-education-talent-pathways.md`)
