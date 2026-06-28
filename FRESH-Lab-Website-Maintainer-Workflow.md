# FRESH Lab Website Maintainer Workflow

This page explains how to maintain the public FRESH Lab website from a
server-hosted VS Code/dev-container workflow.

Public site:

```text
https://ubc-fresh.github.io/fresh-lab-web-site/
```

Source repository:

```text
https://github.com/UBC-FRESH/fresh-lab-web-site
```

Roadmap:

```text
https://github.com/UBC-FRESH/fresh-lab-web-site/blob/main/ROADMAP.md
```

## Operating Model

The FRESH website is not maintained through the UBC WordPress browser editor.
The source of truth is the GitHub repository. UBC CMS may still redirect
`fresh.forestry.ubc.ca` traffic, but it is not the content-authoring system.

Normal workflow:

1. Open the repository from browser-based VS Code on `fresh01` or another
   persistent development server.
2. Reopen the repository in its dev container.
3. Pull the latest `main`.
4. Edit maintained source content, assets, styles, or generator code.
5. Build and preview the static site.
6. Run verification checks.
7. Commit and push to GitHub.
8. Let GitHub Actions publish the site through GitHub Pages.
9. Smoke-check the live site.

## Where Content Lives

Active public site content lives in four maintained JSON files:

```text
content/site.json
content/people.json
content/projects.json
content/publications.json
```

Use `content/site.json` for:

- home-page copy;
- research-focus cards;
- home hero image metadata and alt text;
- Join page copy;
- Contact page copy.

Use `content/people.json` for:

- People index section cards;
- current faculty and research staff;
- graduate students;
- visiting scholars;
- Past FRESHies;
- people page links, emails, bios, and headshot metadata.

Use `content/projects.json` for:

- project index cards;
- project detail pages;
- project people, partners, outputs, links, related projects, and references.

Use `content/publications.json` for:

- curated publications, software, reports, and public research outputs.

Use `content/project-stubs/` for non-rendered drafting notes before a project
record is ready for `content/projects.json`.

The old WordPress-derived material lives in:

```text
content/migration/wordpress-pages.json
```

That file is reference-only. Do not edit it as public website content, and do
not copy material from it into maintained content without current editorial
review.

## Content Editing Patterns

For copy-only changes:

1. Edit the relevant JSON file under `content/`.
2. Keep strings plain and public-facing.
3. Use internal links as root-relative paths such as `/projects/ws3/`.
4. Run the build and tests before committing.

For people updates:

1. Edit `content/people.json`.
2. Keep each `name` unique across all people pages.
3. Put headshot source files under `src/assets/people/originals/`.
4. Add the slug to `PEOPLE_SOURCES` in `scripts/prepare_assets.py`.
5. Run `.venv/bin/python scripts/prepare_assets.py`.
6. Reference the generated `/assets/people/<slug>-360.jpeg` and WebP variant
   from the person record.

For project updates:

1. Draft rough notes in `content/project-stubs/` if needed.
2. Move reviewed public content into `content/projects.json`.
3. Put full references and public download links in `references` when they are
   citation-like outputs.
4. Put non-citation project links in `links`.
5. Use `related_projects` only for real project relationships.

For publication updates:

1. Run harvest scripts only to create ignored review material under `tmp/`.
2. Curate public records manually into `content/publications.json`.
3. Prefer durable DOI, publisher, GitHub, documentation, or archive links.

Generator changes are needed only when the content model or rendered page
structure changes. Most routine site maintenance should be content-only.

## What Not To Edit

Do not edit:

```text
dist/
```

`dist/` is generated output. It is rebuilt by:

```bash
.venv/bin/python scripts/build.py
```

Do not treat any of these as public source content:

- raw WordPress exports in `tmp/`;
- private drafts or reports;
- Basecamp harvest output;
- raw CV extraction output;
- generated `dist/`;
- caches and local virtual environments.

## Dev Container

The repository includes:

```text
.devcontainer/devcontainer.json
```

When the repo is opened in a compatible browser-based VS Code environment, use:

```text
Dev Containers: Reopen in Container
```

The container installs repo development dependencies into `.venv` and forwards
port `8011` for preview.

If working outside the container, create or refresh the local environment:

```bash
python -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -e '.[dev]'
```

## Useful VS Code Tasks

The repository includes VS Code tasks:

- `FRESH: Build Site`
- `FRESH: Run Tests`
- `FRESH: Lint`
- `FRESH: Preview Site`
- `FRESH: Verify All`

Run them from the command palette:

```text
Tasks: Run Task
```

The preview task serves:

```text
http://localhost:8011
```

In browser-based VS Code, use the forwarded-port URL provided by the VS Code
server or dev-container environment.

## Command-Line Workflow

From the repository root:

```bash
.venv/bin/python -m pytest
.venv/bin/python -m ruff check .
.venv/bin/python scripts/build.py
.venv/bin/python scripts/qa_content.py
```

Preview:

```bash
.venv/bin/python -m http.server 8011 --directory dist
```

Smoke-check the published GitHub Pages site:

```bash
.venv/bin/python scripts/check_published_site.py
```

## Publishing

Pushes to `main` trigger GitHub Actions:

- `Test`
- `Publish static site`

The Pages workflow builds the site and publishes the generated `dist/` artifact.
Do not commit `dist/` unless the repository explicitly changes to a no-build
Pages deployment model.

After pushing:

1. Check Actions for the `Test` and `Publish static site` runs.
2. Confirm both runs pass.
3. Open the changed public page.
4. Run `scripts/check_published_site.py` for a broader smoke check when the
   change affects navigation, assets, routes, or deployment behavior.

## Working With An LLM Agent

Before asking an agent to make project-shaping changes, make sure the agent
reads:

```text
AGENTS.md
ROADMAP.md
CHANGE_LOG.md
```

For content edits, ask the agent to:

- update maintained source files under `content/`;
- update image assets through `scripts/prepare_assets.py` when needed;
- avoid generated `dist/`;
- run tests, lint, build, and content QA;
- update `CHANGE_LOG.md` and `ROADMAP.md` when the change affects workflow,
  public content policy, or phase status.

For structural edits, also ask the agent to update tests and issue bodies.

## Safety Rules

- Do not commit credentials, CWL material, browser sessions, application
  passwords, private student records, or unpublished personal information.
- Do not publish private Basecamp material, private reports, raw thesis drafts,
  contracts, proposal budgets, or signatures.
- Do not publish the old WordPress `Internal` page.
- Do not treat WordPress exports as current content without review.
- Keep generated `dist/` output out of Git.
- Prefer small, reviewable commits.
- If in doubt, leave material in ignored `tmp/` and summarize only the
  public-safe facts.

## Recovery And Rollback

If the public site looks wrong:

1. Check the latest GitHub Actions runs in the source repository.
2. Run `.venv/bin/python scripts/check_published_site.py`.
3. Inspect recent commits on `main`.
4. Prefer a small forward fix when the problem is clear.
5. If a revert is needed, use a normal Git revert commit rather than rewriting
   shared history.
6. Push the recovery commit and confirm the Pages workflow succeeds.

GitHub Pages deployment is reproducible from repository source; no manual CMS
page editing should be required for normal recovery.

## Related Repo Docs

- `README.md`: quick command reference.
- `content/README.md`: content source model and edit targets.
- `planning/dev-container-maintainer-workflow.md`: dev-container workflow
  details.
- `planning/github-pages-redirect-runbook.md`: UBC CMS redirect notes.
- `AGENTS.md`: coding-agent working contract.
- `CONTRIBUTING.md`: contributor workflow.
- `ROADMAP.md`: phase/task plan and issue map.
