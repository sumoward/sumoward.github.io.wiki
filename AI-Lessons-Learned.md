# AI & Agent Lessons Learned (sumoward.github.io)

This page records what we learned about working with AI and autonomous coding agents while building and maintaining **sumoward.github.io** (`sumoward/sumoward.github.io`).

## How AI & Agents Interacted with a Static Portfolio Site

- **Zero-build HTML/CSS/JS makes agent edits fast and verifiable:** With no bundler or framework upgrade churn (`index.html`, `styles.css`, `app.js`, `.nojekyll`), agents can update project cards, filters, and links cleanly and verify rendering immediately in any browser.
- **Data-driven project arrays prevent copy-paste drift:** Defining projects in structured JS data (`app.js`) rather than duplicating card markup in HTML ensures every project consistently renders its repository, wiki, and AI Lessons Learned links.
- **Portfolio drift happens silently across multi-repo sprints:** As new Omarchy plugins and language repos shipped, the website and profile README fell behind — highlighting the value of periodic cross-repo audits.

## Verification Boundaries

- **Static checks vs. live visual review:** Script checks can verify every repo and wiki URL returns HTTP 200 and no JS syntax errors exist, while typography, responsive card alignment, and contrast still benefit from a quick browser preview.

## Practical Takeaways

- **Treat the portfolio as an index over structured metadata:** Adding a repo's wiki and `AI-Lessons-Learned` link should be a single field in one data object.
- **Audit links across profile README, website, and wikis together:** Keep social links, featured repos, and wiki URLs consistent across all public entry points.
- **Keep GitHub Pages zero-build when possible:** Plain static assets stay deployable and editable years later with zero dependency rot.
