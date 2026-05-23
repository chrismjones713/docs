# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this is

A documentation site built on [Mintlify](https://mintlify.com). It is based on
the Mintlify Starter Kit. Content is authored as MDX files; site structure and
theming are configured in `docs.json`. There is no application code, build
pipeline, or test suite — this is a content repository.

> See also `AGENTS.md` for the same project at a glance, and `CONTRIBUTING.md`
> for the human contribution workflow. Keep all three consistent when you change
> conventions.

## Repository layout

```
docs.json              Site config: navigation, theme, colors, navbar, footer
index.mdx              Home page
quickstart.mdx         Getting-started guide
development.mdx        How to preview docs locally
essentials/           Core authoring guides (markdown, code, images, components,
                      navigation, settings, reusable-snippets)
agent-ready/          Making docs work for AI agents (prompt, visibility, contextual)
ai-tools/             Per-tool setup guides (claude-code, cursor, windsurf)
api-reference/        API docs
  introduction.mdx      Overview
  openapi.json          OpenAPI spec (source for endpoint pages)
  endpoint/             One MDX page per endpoint (get, create, delete, webhook)
snippets/             Reusable MDX fragments imported into other pages
images/, logo/        Media assets
favicon.svg           Site favicon
.mintignore           Files/dirs Mintlify excludes from the build
```

## Page conventions

- Every content page is an `.mdx` file with YAML frontmatter. Typical fields:
  - `title` — page title (required)
  - `description` — shown in metadata and search
  - `icon` — optional Font Awesome icon name
- API endpoint pages use an `openapi` frontmatter field instead of body
  content, e.g. `openapi: 'GET /plants'`. Mintlify renders the page from
  `api-reference/openapi.json`. To add an endpoint: add it to the spec, create
  an MDX stub with the `openapi` field, then register it in `docs.json`.
- Pages render Mintlify components (`<Card>`, `<Columns>`, `<Steps>`, `<Note>`,
  `<Info>`, `<Accordion>`, `<Frame>`, etc.). See `essentials/components.mdx`.
- Reusable content lives in `snippets/` and is imported into pages. Follow DRY —
  if the same content appears in multiple places, make it a snippet.

## Navigation — important

Adding a page file does **not** make it appear on the site. Pages must be
registered in `docs.json` under `navigation.tabs[].groups[].pages`. Reference
pages by path **without** the `.mdx` extension (e.g. `essentials/settings`).
When you add, rename, move, or delete a page, update `docs.json` in the same
change.

## Writing style

(From `AGENTS.md` / `CONTRIBUTING.md` — follow these.)

- Use active voice and second person ("you"), not "the user".
- Keep sentences concise — one idea per sentence.
- Use sentence case for headings.
- Bold for UI elements: Click **Settings**.
- Code formatting for file names, commands, paths, and code references.
- Lead with the goal; include concrete examples.
- Use consistent terminology — don't alternate between synonyms.

## Local development

Requires Node.js 19+. The Mintlify CLI (`mint`) is the only tool.

```bash
npm i -g mint        # install the CLI
mint dev             # preview at http://localhost:3000
mint dev --port 3333 # custom port
mint broken-links    # validate internal links
mint update          # update the CLI if preview drifts from production
```

Run these from the repo root (where `docs.json` lives). Before finishing a
content change, run `mint broken-links` if links were touched.

## Deployment

Deployment is handled by the Mintlify GitHub app. Merging to the default branch
deploys to production automatically. There is no manual build step in this repo.

## Working guidelines for AI assistants

- This repo is content-only. Don't introduce build tooling, package.json, tests,
  or app code unless explicitly asked.
- When editing a page, preserve its existing frontmatter and component usage.
- Keep `docs.json` and the actual files in sync (paths, ordering, groups).
- Don't edit `api-reference/endpoint/*.mdx` bodies to add prose — those pages
  are driven by `openapi.json`. Change the spec instead.
- `README.md`, `LICENSE`, `CONTRIBUTING.md`, and dotfiles like `.git`/`.github`
  are excluded from the built site (see `.mintignore`); edit them as repo files,
  not as docs pages.
