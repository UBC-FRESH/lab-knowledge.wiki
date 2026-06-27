# FRESH Lab Website Maintainer Workflow

This page explains how to maintain the public FRESH Lab website from a
server-hosted development environment.

Public site:

```text
https://ubc-fresh.github.io/fresh-lab-web-site/
```

Source repository:

```text
https://github.com/UBC-FRESH/fresh-lab-web-site
```

## Operating Model

The FRESH website is no longer maintained through the UBC WordPress browser
editor. The source of truth is the GitHub repository.

Normal workflow:

1. Open the repository from a browser-based VS Code session on `fresh01` or
   another persistent development server.
2. Reopen the repository in its dev container.
3. Edit source content or site code.
4. Build and preview the static site.
5. Commit and push to GitHub.
6. Let GitHub Actions publish the site through GitHub Pages.

UBC CMS may still be used for redirects from `fresh.forestry.ubc.ca`, but it is
not the content-authoring system.

## Where Content Lives

Active public site content lives in:

```text
content/site.json
```

Edit this file for:

- home page copy;
- research focus labels;
- people pages and roster entries;
- current projects;
- publications;
- Join page text;
- Contact page text.

The old WordPress-derived material lives in:

```text
content/migration/wordpress-pages.json
```

That file is reference-only. Do not edit it as public website content.

## What Not To Edit

Do not edit:

```text
dist/
```

`dist/` is generated output. It is rebuilt by:

```bash
python scripts/build.py
```

## Dev Container

The repository includes:

```text
.devcontainer/devcontainer.json
```

When the repo is opened in a compatible browser-based VS Code environment, use
the command:

```text
Dev Containers: Reopen in Container
```

The container installs the site development dependencies and forwards port
`8011` for preview.

## Useful VS Code Tasks

The repository includes VS Code tasks:

- `FRESH: Build Site`
- `FRESH: Run Tests`
- `FRESH: Lint`
- `FRESH: Preview Site`
- `FRESH: Verify All`

Run them from the VS Code command palette:

```text
Tasks: Run Task
```

## Command-Line Workflow

From the repository root:

```bash
python -m ruff check .
python -m pytest
python scripts/build.py
```

Preview:

```bash
python -m http.server 8011 --directory dist
```

In browser-based VS Code, open the forwarded port URL for port `8011`.

## Publishing

Pushes to `main` trigger GitHub Actions:

- `Test`
- `Publish static site`

After publishing, verify:

```bash
python scripts/check_published_site.py
```

## Working With An LLM Agent

Before asking an agent to make project-shaping changes, make sure the agent
reads:

```text
AGENTS.md
ROADMAP.md
CHANGE_LOG.md
```

For content edits, ask the agent to update `content/site.json`, run checks, and
summarize the exact public pages affected.

For structural edits, ask the agent to update tests, roadmap entries, planning
notes, and the changelog in the same change set.

## Safety Rules

- Do not commit credentials, CWL material, browser sessions, application
  passwords, private student records, or unpublished personal information.
- Do not publish the old WordPress `Internal` page.
- Do not treat WordPress exports as current content without review.
- Keep generated `dist/` output out of Git.
- Prefer small, reviewable commits.

## Recovery

If the public site looks wrong:

1. Check the latest GitHub Actions runs in the source repository.
2. Run `python scripts/check_published_site.py`.
3. Inspect the latest commits on `main`.
4. Revert or fix the source commit, then push again.

GitHub Pages deployment is reproducible from repository source; no manual CMS
page editing should be required for normal recovery.
