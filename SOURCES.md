# Sources & Verification Log

All information in `README.md` and `README_CONTENT.md` was extracted from verified public sources and confirmed user input. External visual services were tested before inclusion.

---

## 1. Portfolio Sources

| Source | Purpose | Status |
| :--- | :--- | :--- |
| `https://palani-portfolio.vercel.app/` | Primary portfolio SPA (`#hero`, `#about`, `#experience`, `#skills`, `#projects`, `#resume`, `#contact`) | Verified (HTTP 200) |
| `https://palani-portfolio.vercel.app/resume/resume.pdf?v=2026-11` | Resume PDF link check | SPA 404 fallback (not linked in README) |

---

## 2. GitHub Profile & Repository Sources

| Source | Purpose | Status |
| :--- | :--- | :--- |
| `https://github.com/coeuspalani` | GitHub profile overview & pinned repositories | Verified (HTTP 200) |
| `https://github.com/coeuspalani?tab=repositories` | Public repository catalog (14 repos) | Verified (HTTP 200) |
| `https://github.com/coeuspalani/OpsMemory` | OpsMemory architecture, stack & README details | Verified (HTTP 200) |
| `https://github.com/coeuspalani/dts` | Dare to Solve architecture, API routes & stack | Verified (HTTP 200) |
| `https://github.com/coeuspalani/retre` | Retre ML sharing platform architecture & README | Verified (HTTP 200) |
| `https://github.com/coeuspalani/Credit-Risk-Prediction` | Stacked ensemble ML/DL details & GitHub About | Verified (HTTP 200) |
| `https://github.com/coeuspalani/Site24x7` | Flask XML-to-OpenAPI YAML & sample JSON utility | Verified (HTTP 200) |
| `https://github.com/coeuspalani/PreOrderNasta` | Campus canteen pre-ordering system docs & guides | Verified (HTTP 200) |

---

## 3. Social & Contact Links

| Platform | URL | Status |
| :--- | :--- | :--- |
| Portfolio | `https://palani-portfolio.vercel.app/` | Verified & user-confirmed active |
| GitHub | `https://github.com/coeuspalani` | Verified (HTTP 200) |
| LinkedIn | `https://linkedin.com/in/coeuspalani` | Extracted from portfolio |
| Email | `mailto:palani232006@gmail.com` | Extracted from portfolio |

---

## 4. External Dynamic SVG & Badge Services

### Included Services (Tested & Verified HTTP 200)

| Service | Usage | Status |
| :--- | :--- | :--- |
| `https://readme-typing-svg.demolab.com/` | Animated typing role tagline | HTTP 200 — Valid SVG |
| `https://komarev.com/ghpvc/?username=coeuspalani` | Profile views counter badge | HTTP 200 — Valid SVG |
| `https://img.shields.io/` | Dark-mode social, contact & technology badges | Reliable static/badge CDN |
| `https://skillicons.dev/icons` | Categorized technology icon rows | HTTP 200 — Valid SVG |
| `https://streak-stats.demolab.com/` | GitHub contribution streak card | HTTP 200 — Valid SVG |
| `https://github-profile-summary-cards.vercel.app/` | `stats`, `repos-per-language`, `most-commit-language` cards | HTTP 200 — Valid SVGs (no private email leaked) |
| `https://github-readme-activity-graph.vercel.app/` | 30-day contribution area chart | HTTP 200 — Valid SVG |
| `https://capsule-render.vercel.app/` | Animated gradient wave footer | HTTP 200 — Valid SVG |

### Excluded Services (Failed / Privacy Check)

| Service | Reason Excluded |
| :--- | :--- |
| `https://github-readme-stats.vercel.app/api` | Returned HTTP `503` (`DEPLOYMENT_PAUSED` by owner) |
| `https://github-readme-stats.vercel.app/api/top-langs/` | Returned HTTP `503` (`DEPLOYMENT_PAUSED` by owner) |
| `https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=coeuspalani` | Rendered university email (`127003179@sastra.ac.in`) not explicitly approved for public display |

---

## 5. Custom Local SVG Assets

- `hero-banner.svg` — Custom animated dark-dashboard hero banner matching `palani-portfolio.vercel.app`
- `divider.svg` — Custom animated cyan-to-magenta gradient section divider
