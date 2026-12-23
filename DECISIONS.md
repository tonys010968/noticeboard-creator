# Noticeboard Creator — Decisions

Initial documentation snapshot: 2026-12-23. Based on main @ `3af69b4e91a8` ([source commit](https://github.com/tonys010968/noticeboard-creator/commit/3af69b4e91a82e086bb29193b1a267e2bd3dc7c2)), existing repository documentation and known project direction. Source presence does not prove live deployment or successful acceptance.

This is a living architectural and product decision log. Entries marked Accepted reflect known project direction or repository evidence; verification notes are not claims of completed deployment. Record future decisions with date, rationale, alternatives, consequences and status. Never silently reverse a decision.

## 01 — Browser-only

**Status:** Accepted

Local editing, auto arrangement/drag, JSON and PNG/JPEG/print exports; no backend.

## 02 — Parchment and wood

**Status:** Accepted

Deterministic layered/weathered rendering and optional photographic wood. Parchment v1.3 has its own pure texture code and regression checks.

## 03 — Typography

**Status:** Accepted

Per-notice lettering options, heading spacing and optional blank title; test readable export.

## 04 — Deployment

**Status:** Accepted

Cloudflare static hosting and independent public feedback link.

## Source and follow-up

- [README.md](README.md)
- [LICENSE](LICENSE)
- [paper-textures.js](paper-textures.js)
- [tests/](tests/)
- [.github/workflows/validate.yml](.github/workflows/validate.yml)

See [PROJECT_STATUS.md](PROJECT_STATUS.md) for verification work and [ROADMAP.md](ROADMAP.md) for proposed next steps.
