# Crow

Crow is a web crawler and visual evidence platform for teams that maintain content-heavy websites. It helps reviewers find broken links, see where they appear, and track the fixes.

## How it works

1. Start a scan from a sitemap, an RSS feed, or a list of URLs.
2. Crow checks links and records HTTP outcomes such as 404 (Not Found), 410 (Gone), and 403 (Forbidden). Scan limits can be configured, and adaptive throttling slows requests when needed.
3. Review findings on a visual board. Evidence cards bring together the source page, the affected link, and a screenshot when available. Reviewers can add notes and mark findings as fixed.
4. Export findings to Excel for follow-up. Admin, operator, and viewer roles support team workflows, and the audit log records who made changes and when.

## Architecture

| Layer | Technology | Role |
| --- | --- | --- |
| API | Python, FastAPI | Scan management, reporting, and user workflows |
| Scan workers | Python, aiohttp | Background scan jobs and concurrent HTTP checks |
| Evidence capture | Playwright, Chromium | Browser-based capture and screenshots |
| Data | PostgreSQL, SQLAlchemy | Scan results, review state, users, and audit records |
| Interface | Vanilla JavaScript | Scan controls, findings, and the visual evidence board |

## Author

Developed by Arda Bölükbaşı. This repository is a portfolio overview. Crow's application source is private.
