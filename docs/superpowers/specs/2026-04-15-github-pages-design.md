---
title: GitHub Pages Site for rhdp-rca-plugin
date: 2026-04-15
status: approved
---

# GitHub Pages Site — rhdp-rca-plugin

## Goal

Satisfy the `rhpds/rhdp-skills-marketplace` PR #19 requirement: every plugin must have a published GitHub Pages site before landing in `main`. The site will be published at `https://redhat-et.github.io/rhdp-rca-plugin` and that URL shared in the PR review thread.

## Approach

Mirror the marketplace's `docs/`-based Jekyll structure exactly. GitHub Actions builds Jekyll from `./docs` and deploys to Pages. The Red Hat design system CSS and sidebar layout are reused verbatim; only content (plugin name, skill list, navigation) is adapted.

## Files to Create

### `.github/workflows/pages.yml`

Same workflow as the marketplace: checkout → configure-pages → jekyll-build-pages (source: `./docs`) → upload artifact → deploy. No changes needed beyond copying.

### `docs/_config.yml`

```yaml
title: RHDP RCA Plugin
description: Claude Code plugin for AI-assisted root-cause analysis of infrastructure failures
version: 1.0.0
markdown: kramdown

author:
  name: Red Hat ACE Team
  email: ace-octo-dist@redhat.com

repository: redhat-et/rhdp-rca-plugin
github:
  repository_url: https://github.com/redhat-et/rhdp-rca-plugin

plugins:
  - jekyll-seo-tag

include:
  - README.md
  - CONTRIBUTING.md
```

### `docs/index.md`

Homepage using `layout: home`. Sections:
- Hero: plugin name, version badge, one-line description, "Browse Skills" + "Quick Install" CTA buttons
- Skills grid: 4 cards (root-cause-analysis, logs-fetcher, context-fetcher, feedback-capture)
- Quick Install section: Claude Code install command
- Architecture: ASCII diagram from README

### `docs/_layouts/home.html` and `docs/_layouts/default.html`

Copied from marketplace, with these adaptations:
- Sidebar title: "RHDP RCA Plugin" / "AIOps Skills"
- Sidebar nav sections: Getting Started, Skills (4 skills), Reference (Contributing, Agent Skills Spec)
- GitHub link points to `redhat-et/rhdp-rca-plugin`
- Version token reads `site.version`

### `docs/_includes/head-custom.html`

Identical to marketplace (loads `custom.css`).

### `docs/assets/css/home.css`

Copied verbatim from marketplace. Red Hat design system — no plugin-specific changes needed.

### `docs/assets/css/custom.css`

Empty stub (matches marketplace pattern).

### `docs/assets/js/search.js`

Copied verbatim from marketplace.

### `docs/skills/root-cause-analysis.md`, `logs-fetcher.md`, `context-fetcher.md`, `feedback-capture.md`

Each uses `layout: default`. Content drawn from the existing README skill descriptions and SKILL.md files. Structure per page:
- Reference badge + one-line description
- When to use / trigger phrases
- Workflow steps
- Configuration / environment variables
- Example invocation

## File to Modify

### `rhdp-skills-marketplace/.claude-plugin/marketplace.json`

Update `homepage` for `aiops-skill` entry:
```
"homepage": "https://redhat-et.github.io/rhdp-rca-plugin"
```

## Files Left Untouched

- `docs/images/` — existing images (rhlogo.png, plugin_installation.png)
- `docs/CONTRIBUTING.md` — linked from skill pages
- `docs/agent_skills_spec.md` — linked from sidebar Reference section

## Post-merge Manual Steps

Admin action required on `redhat-et/rhdp-rca-plugin` (reviewer `prakhar1985` has access):

1. **Settings → Pages**
2. Source: **GitHub Actions** (not branch — the workflow handles deployment)
3. Site publishes at `https://redhat-et.github.io/rhdp-rca-plugin`

## Out of Scope

- Custom domain
- MLflow tracing documentation page
- Workshop pages
- `docs/setup/` sub-pages (single install command is sufficient)
