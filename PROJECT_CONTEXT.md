# Noticeboard Creator — Project context

Initial documentation snapshot: 2026-12-23. Based on main @ `3af69b4e91a8` ([source commit](https://github.com/tonys010968/noticeboard-creator/commit/3af69b4e91a82e086bb29193b1a267e2bd3dc7c2)), existing repository documentation and known project direction. Source presence does not prove live deployment or successful acceptance.

## Purpose

Free Starfall Works browser-only medieval noticeboard designer for tabletop campaigns. Arrange parchment notices on a wooden board and export original scene artwork for virtual tabletops or printing.

## Architecture

Static `index.html`, `app.js` and `paper-textures.js`, local assets and zero-dependency tests. Cloudflare Pages hosts the root from `main` at `noticeboardcreator.starfallworks.com`. MIT license.

## Guiding principles

- Prioritize readable notice typography, evocative medieval materials, predictable layout and export fidelity.
- Process user artwork locally; no account or server-side project storage. JSON preserves editable project settings, not session-only uploaded wood photographs.
- Retain an offline-friendly deterministic parchment/wood fallback and local font fallbacks.
- Do not require a board title; preserve optional feedback and Starfall branding without clutter.

## Authoritative references

- [README.md](README.md)
- [LICENSE](LICENSE)
- [paper-textures.js](paper-textures.js)
- [tests/](tests/)
- [.github/workflows/validate.yml](.github/workflows/validate.yml)

## How to resume work

1. Read this file, [DECISIONS.md](DECISIONS.md), [PROJECT_STATUS.md](PROJECT_STATUS.md) and [ROADMAP.md](ROADMAP.md).
2. Inspect the actual branch, latest commits, relevant source, migrations and tests before making changes. Where historical docs disagree with implementation, record and resolve the difference rather than assuming old notes are current.
3. Work on the appropriate development or feature branch; review, test and obtain release approval before production changes. Never record credentials, private member/user data or secret values in project documentation.
4. Update the decision log when a meaningful choice is approved, status when a milestone or validation changes, roadmap when priorities change and changelog with each substantive release. Use concise language without Oxford commas.

Related: [DECISIONS.md](DECISIONS.md) · [PROJECT_STATUS.md](PROJECT_STATUS.md) · [CHANGELOG.md](CHANGELOG.md) · [ROADMAP.md](ROADMAP.md)
