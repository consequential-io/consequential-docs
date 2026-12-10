# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project intent

This repository is the source for **docs.consequential.io**, Consequential's live, public-facing documentation site — not a template. It was originally scaffolded from [EkLine's Starlight docs template](https://github.com/ekline-io/ekline-docs-template-astro) (`ekline-io/ekline-docs-template-astro`), which is still the upstream source for *framework-level* fixes (search behavior, layout, component overrides), but the content itself — ~300 pages across Get Started, Guides, How To's, Academy, Account Management, Integrations, FAQ, Comparisons, and an auto-generated API reference — is Consequential's real product documentation, actively maintained.

Decisions here should optimize for content accuracy and matching the live product, not for staying "template-shaped." Don't add placeholder content, and don't assume an example/generic page is meant to stay generic — if something looks like unfinished template scaffolding, that's more likely leftover content debt (see "Known content caveats" below) than intentional.

Brand theming (`src/styles/global.css` accent/gray tokens: purple `#5636d1` / zinc grays) and the footer credit widget (`src/components/CustomFooter.astro`, EkLine's officially hosted `<ekline-credit>` element) are Consequential-specific customizations layered on top of the template — don't revert these toward the template's generic defaults when syncing upstream fixes.

The project was scaffolded with the official Starlight starter (`npm create astro@latest -- --template starlight`). Astro `^6.2.2`, Starlight `^0.39.2`, Node 22.x verified.

## Authoritative references

**Always consult the Starlight docs before making any change.** This is the rule, not the exception — these docs are the source of truth and override general training knowledge. Any time you're touching config, components, content schema, plugins, theming, routing, i18n, or anything else, fetch the relevant page first and follow the recommended approach there.

- **Starlight docs (start here for every change):** https://starlight.astro.build/
- Astro docs: https://docs.astro.build/en/getting-started/

This applies to bug fixes too: if Starlight has changed how something is configured or named between versions, the docs reflect the current API — your training data may not.

## Working principles

- **Adding a new capability? Look for an existing plugin first.** Before writing any custom integration, component, or remark/rehype plugin, search these two showcases — they are the default answer for "how do I add X to my docs site":
  - **Starlight plugin showcase:** https://starlight.astro.build/resources/plugins/
  - **Astro integrations directory:** https://astro.build/integrations/

  Also check npm and GitHub for community plugins not yet listed in the showcases. Only build custom when nothing suitable exists or existing options have a clear blocker — and document that reason in the PR/commit. This rule applies to every new capability (search, i18n, analytics, OG images, redirects, etc.), not just the ones already wired up.
- **Stay close to Starlight conventions.** Use Starlight's built-in config surface (sidebar config, components override slots, content collections schema) before reaching for Astro-level customization.
- **Verify content claims against the real product before publishing them**, especially anything touching integrations, settings locations, or workflow steps — this repo has a documented history of shipping unverified content (see below). When in doubt, add an explicit `<Aside type="caution">` noting what's unverified rather than publishing a confident-sounding guess.
- **Syncing a fix from the upstream EkLine template?** Diff carefully rather than copying files wholesale — this repo has real, intentional divergences from the template (branding, footer) that a blind overwrite would revert. See the git log around commit `a9d3593` for the process used to sync template fixes safely.

## Known content caveats

A prior content migration pulled in material from a predecessor product's docs and rebranded surface-level references (product names, script hosts, etc.) without verifying the underlying claims against Consequential's actual product. As of this writing, **10 pages still carry an explicit `<Aside type="caution">`** admitting this and asking for verification before being trusted as-is:

- `academy/attribution/attribution-home-page.mdx`, `attribution-models.mdx`, `attribution-window.mdx`, `sales.mdx`
- `account-management/create-admin-user-in-magento.mdx`, `update-the-profile-settings.mdx`
- `integrations-platform-setup/analytics-integrations/connecting-adobe-analytics-with-oauth-server-to-server.mdx`, `how-to-setup-google-analytics-api.mdx`
- `integrations-platform-setup/cdp-integrations/overview-to-integrate-our-system-into-your-site-or-app.mdx`, `validation.mdx`

(Find the current set with `grep -rl "could not be re-verified\|predecessor-product\|Could not verify\|before publishing" src/content/docs/`.) A related, now-resolved instance was the "Pulse SDK" how-to section — it turned out to describe a real product but shipped with the same kind of unverified caution note; it was deleted outright (2026-08-07) rather than published unverified. Treat any page you touch in these directories as unverified until checked against the live app or backend, not as ground truth.

## Changelog (`src/content/docs/changelog.mdx`)

The changelog lists **product** changes customers can see in app.consequential.io, under the
month they reached production. Rules:

- **Source of truth is the prod release, not a merge.** A change counts from the day its
  `promote(prod)` / `pin(prod)` PR merged in `consequential-io/infra` (those PR bodies carry a
  plain-language "what this release is" section). Merged-to-`develop` is not shipped.
- **Customer-facing only.** No infra, CI, pipelines, staff/internal tools, migrations or docs-site
  edits. No tenant or customer names, no internal codenames, no vendor names we white-label.
- **Flag-gated surfaces get a label.** Check `pulse/src/constants/tabs.constants.ts`,
  `feature-flags.constants.ts` and `settings.constants.ts` on pulse `main`. If the surface sits
  behind a PostHog flag, mark the item **Rolling out** (or **Early access** for flags that default
  closed) instead of claiming it's available to everyone.
- **Link the docs page** for a feature when one exists.
- **Write for the customer, in plain friendly language.** Talk to the reader ("you"), say what
  they can now do and why it matters, and open each month with a one-line summary.
- Group each month under **New / Improved / Fixed / Removed**, newest month first.

## Commands

- `npm install` — install dependencies
- `npm run dev` — start the dev server (default http://localhost:4321)
- `npm run build` — production build to `./dist/`
- `npm run preview` — preview the production build locally
- `npm run test` — build, then run the markdown-twin contract tests (`tests/*.test.mjs`)
- `npm run astro -- <cmd>` — run Astro CLI commands (e.g. `astro check` for type/content diagnostics)

## Architecture

Standard Starlight layout:

- `astro.config.mjs` — registers the Starlight integration. Title, sidebar, social links, and all plugin config live here. `site` is already set to `https://docs.consequential.io` (not a placeholder) — sitemap and llms-txt emit absolute URLs from it.
- `src/content.config.ts` — content collection definition. Uses `docsLoader()` + `docsSchema()` from `@astrojs/starlight`. Extend the schema (don't replace it) when adding custom frontmatter fields.
- `src/content/docs/` — Markdown/MDX content; each file becomes a route. Subdirs map to URL segments and are referenced by the sidebar config in `astro.config.mjs`.
- `public/api.yaml` — the real OpenAPI spec for `core`'s API. Lives in `public/` (not `src/`) because Scalar fetches it client-side at `/api.yaml`; `src/config/api-reference.mjs` reads the same file from disk at build time to generate the sidebar.
- `src/config/api-reference.mjs` — declares the API reference (spec path, route slug, layout). The one file to edit if the API reference ever needs to change what it points at.
- `worker/` — the Cloudflare Worker in front of `dist/`. It only handles `/scalar-proxy`, a same-origin proxy that lets the API reference's "Test Request" console reach core (core's CORS allowlist excludes this site); everything else is served as static assets. Allowed upstream hosts are in `worker/config.js`. Test the console locally with `npm run build && npx wrangler dev` — `astro dev`/`preview` have no proxy.
- `src/assets/` — images imported from MDX (processed by Astro's image pipeline).
- `public/` — static assets served as-is at the site root.
- `tests/markdown-twins.test.mjs` — contract tests verifying every real doc page emits a working `<page>.md` route (see `@ekline/starlight-contextual-menu` below) and that OpenAPI's virtual pages correctly don't.
- `src/components/Analytics.astro` — Microsoft Clarity + PostHog, the same projects consequential.io reports to. Rendered from `CustomHead`, so every page gets it; runs only on `docs.consequential.io`, so local builds send nothing. `tests/analytics.test.mjs` fails the build if a page loses it.

Component overrides (Starlight's "Overriding Components" mechanism) go in `src/components/` and are wired through the `components` field of the `starlight()` integration call — don't import Starlight internals directly. Current overrides: `CustomHead`, `CustomHeader`, `CustomHero`, `CustomFooter`, `CustomSearch` (all in `src/components/`). `CustomHead` also renders `StructuredData.astro`: JSON-LD from Starlight route data (Organization + WebSite on the home page, TechArticle + BreadcrumbList elsewhere, and FAQPage built from `## …?` headings on `/faq/` pages, so it only repeats visible questions).

## Installed plugins

- **`@astrojs/sitemap`** — emits `sitemap-index.xml` + `sitemap-0.xml` on build.
- **`starlight-llms-txt`** — emits `/llms.txt`, `/llms-full.txt`, and `/llms-small.txt` on build for AI assistant consumption. Configured in `astro.config.mjs` with Consequential's real product description. Docs: https://github.com/delucis/starlight-llms-txt
- **`@ekline/starlight-contextual-menu`** — adds the "Copy / View / Open in Claude / Open in ChatGPT" dropdown to each page heading, and (via `injectMarkdownRoutes: true`) generates a `.md` route per page.
- **`@scalar/astro`** (+ `@scalar/openapi-parser`, `@scalar/workspace-store`) — renders the interactive `/api/` reference (in-browser "Test Request" console) from `public/api.yaml`. Replaced `starlight-openapi` on 2026-08-20 (see the migration commit) to get the interactive console EkLine's upstream template shipped in EK-2358. `src/lib/openapi-sidebar.mjs` generates the per-operation Starlight sidebar entries and feeds Pagefind search (`src/components/ApiSearchIndex.astro`) from the same spec, so the sidebar, the route, and search can't disagree with each other.

## Deploy

**Merging to `main` deploys.** `.github/workflows/deploy.yml` runs `npm ci` → `npm run test`
(which builds first) → `npx wrangler deploy` directly (PR #39 dropped
`cloudflare/wrangler-action`, whose `npx` bootstrap could not install
non-interactively on the runner; `wrangler` is now a pinned `devDependency`,
so `npm ci` installs the exact version `npx wrangler deploy` runs), publishing
`dist/` to the `consequential-docs` Worker. It needs the `CLOUDFLARE_API_TOKEN`
repo secret; the account ID is in the workflow. PRs run the same build + test
via `ci.yml` without deploying.

This replaced a manual-only flow, so **older notes in this repo and in commit messages saying
"merging does not deploy" are out of date** — that was true until 2026-09-02. The manual path
still works and is the fallback if Actions is down:

```bash
npm run build
CLOUDFLARE_ACCOUNT_ID=705a25199f79333ff0e4db56e2078036 npx wrangler deploy
```

Deploying by hand from a dirty or behind-`main` checkout will publish exactly that state —
prefer letting the workflow do it.

**GitHub access**: as of 2026-11-23 the `hsaxena2` account has maintain access, so branches can be pushed and PRs opened from this machine; merging to `main` still needs an approving review. Earlier notes describing pull-only access and deploying around GitHub are out of date. Prefer a reviewed PR over a manual `wrangler deploy`, and don't assume "committed" means "live" — check both independently.
