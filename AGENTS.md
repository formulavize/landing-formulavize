# AGENTS.md

Design notes for `@formulavize/landing-formulavize`. Read this before changing
how the site is themed, built or deployed — it is a static GitHub Pages site on
a custom domain, and several things about it only break in CI or in production.

## Project overview

This repo is the landing page at [formulavize.com](https://formulavize.com),
and nothing else. It does not import the compiler frontend, the renderer
contract or any renderer; it has no `@formulavize/*` dependency at all. The
editor is a separate deployment at `editor.formulavize.com`, which this site
links to.

Its current content is a prelaunch page — `PrelaunchPage.vue`, the oven and its
caption. Treat that as the present state, not the eventual design.

## Setup

Node >= 26, pnpm >= 12.

```sh
pnpm install
```

**This repo does not need `--ignore-workspace`**, unlike `editor-formulavize`
and `cli-formulavize`. Where the sibling repos are checked out side by side
under a local development overlay, this one is absent from that outer
workspace's `packages:` list, so pnpm stops at this repo's own
`pnpm-workspace.yaml` and honours the `allowBuilds: esbuild` there. A
plain `pnpm install --frozen-lockfile` from inside the repo is clean and writes
this repo's lockfile, which is exactly what CI runs. Do not copy the editor's
or the CLI's documented install recipe here.

`pnpm install` runs `nuxt prepare` through `postinstall`, which generates
`.nuxt/`. Everything else depends on that having happened: `tsconfig.json` is
nothing but references to `.nuxt/tsconfig.*.json`, and `eslint.config.mjs`
extends the `@nuxt/eslint`-generated `.nuxt/eslint.config.mjs` — which is what
teaches ESLint about Nuxt's auto-imports, so `useColorMode` and `<Icon>` are not
reported as undefined. Linting or type-checking before an install fails on the
missing files, not on the code.

## Build and test commands

```sh
pnpm dev           # nuxt dev
pnpm build         # nuxt typecheck && nuxt build
pnpm generate      # nuxt generate (prerender, no typecheck)
pnpm preview       # nuxt preview
pnpm test:lint     # eslint .
pnpm test:format   # prettier . --check
pnpm format        # prettier . --write
```

There is no test suite: the site has no logic to test, and the checks that
matter are the typecheck inside `pnpm build` plus lint and format. Add vitest
only alongside something worth testing.

## Dependency rules

**`typescript` must stay `^6`.** `pnpm add -D typescript` resolves v7, which
`typescript-eslint` 8.x rejects (it declares `>=4.8.4 <6.1.0`), leaving ESLint
running against an unmet peer. v7 installs and lints without visibly failing, so
nothing catches this but noticing the peer warning. v6 also matches every
sibling repo.

Keep the dependency list close to what it is. A landing page that starts pulling
in the editor's stack stops being cheap to deploy and starts needing the
editor's release order.

## Architecture

```
app/
  app.vue                      # root; the global palette and base styles
  components/
    SiteHeader.vue             # brand, theme toggle, GitHub link
    PrelaunchPage.vue          # the oven plus its caption and CTA
    OvenGraphic.vue            # the oven, drawn entirely in CSS
public/
  CNAME                        # the custom domain, copied into every deploy
  formulavize_logo.svg         # the logo, and the page's favicon
  favicon.ico                  # fallback for browsers that refuse an SVG icon
  robots.txt
nuxt.config.ts
```

Nuxt's auto-imports are on: components under `app/components/` are used without
an import, and composables like `useColorMode` need none either. There are no
`pages/`, because there is one screen — adding a second one means adding
`app/pages/` and a `<NuxtPage />`, which also changes what the prerender emits.

`app.vue` owns the palette. Every themed value is a custom property declared
there, and components reference them (`var(--text-muted)`) rather than naming
colors. The one deliberate exception is the oven, below.

### Theming

`@nuxtjs/color-mode` is configured with `dataValue: "theme"`, so the resolved
theme lands on `<html data-theme="…">` and the CSS keys off that attribute. The
module's blocking script sets it before first paint, so there is no flash of the
wrong theme.

Two things follow from wanting the page to be correct before — and without —
hydration, and both are easy to "simplify" into a bug:

- **Each token is declared three times**: the light defaults on `:root`, then a
  `prefers-color-scheme: dark` block guarded by `:root:not([data-theme="light"])`,
  then `:root[data-theme="dark"]`. The media query covers a visitor who has
  never touched the toggle, and the no-JS case where `data-theme` is never set;
  the attribute covers a visitor who has picked. Dropping the media query makes
  a dark-OS visitor land on a light page; dropping the `:not()` guard makes an
  explicit light choice lose to the OS.
- **The header's toggle renders both a moon and a sun** and lets CSS pick
  between them, rather than branching in the template. A `v-if` on
  `colorMode.value` would be wrong in the prerendered HTML and correct only
  after hydration, so the icon would visibly flip.

`persistOnLoad` is off, so nothing is written to storage until a visitor
actually picks. Someone who never touches the toggle keeps following their OS
preference instead of being pinned to whatever it was on their first visit.

### The oven

`OvenGraphic.vue` is CSS, not an image: a body, a control panel with three
dials, and a door whose glass holds the logo over a pulsing radial glow, with a
flat sheen painted last so everything else reads as behind the pane.

Its one trick is the unit. The oven sets
`font-size: calc(var(--oven-width) / 100)`, which makes `1em` one percent of its
own width, and **every measurement inside is written in `em`**. Percentage
padding resolves against the page instead, so `em` is the only unit here that
scales with the box it is drawn in. Introducing a `px` or `%` measurement inside
the oven breaks it at one size out of every three.

Two other choices to leave alone:

- The width is `clamp(208px, 20vw, 320px)` — a floor that keeps the dials and
  glass legible on a phone, and a ceiling that keeps the oven an object rather
  than a billboard.
- The oven carries its own three tones (`--oven-body`, `--oven-trim`,
  `--oven-cavity`) rather than drawing on the page palette, and they are the
  same in both themes. It is a flat object sitting on the page, each tone reads
  against either background, and a hole is a hole either way.

The handle is a child of the door rather than a sibling above it: as a sibling,
the oven body showed through the gap and the bar read as floating on the shell.
The logo's `translateY(-1em)` is the asset's doing — its art runs from 5.9% to
99.1% of the viewBox, so a box-centred mark reads low and its drip tip lands on
the glass edge.

The glow honours `prefers-reduced-motion` by holding a steady opacity instead of
pulsing.

### Icons

`@nuxt/icon` runs in `mode: "svg"`, so a mark is inlined as `<svg>` and inherits
`currentColor`; the CSS-mask default could not take the header's hover color.
The `lucide` and `simple-icons` collections are installed as devDependencies and
named in `serverBundle`, so rendering never makes an Iconify API call. **Using
an icon from a collection that is not installed and listed there** renders in
dev, via the API, and then fails in the static build.

## Deployment

`.github/workflows/deploy.yml` builds on every push to `main` and on
`workflow_dispatch` (so a deploy can be re-run without an empty commit, e.g.
after changing the custom domain in the repository's Pages settings), then
publishes `.output/public` to GitHub Pages.

The site is static, and `nitro.preset: "github-pages"` is what makes that work:

- It prerenders to `.output/public`.
- It writes `.nojekyll`, **without which Pages' Jekyll pass drops the whole
  `_nuxt/` asset directory** for its leading underscore — the page loads and is
  entirely unstyled and dead.
- `public/CNAME` is copied there too, so the custom domain survives each deploy.
  Deleting it points the site back at `*.github.io`.

**No `app.baseURL` is set, and none should be.** The site is served from the
root of a custom domain, so the default `/` is right. A repository-subpath
deploy would need one, but that is not this deployment.

The `pages` concurrency group has `cancel-in-progress: false`: a half-applied
deploy would leave the site serving a mix of two builds.

`build.yml` and `lint.yml` run the same install plus `pnpm build`, and
`pnpm test:lint` and `pnpm test:format`, on pushes and PRs to `main`. Their
action versions match the sibling repos'; bump them together.

## Commit guidelines

Conventional commits, as in the sibling repos, though nothing in this repo
enforces them — there is no commitlint or husky here, and no release-please,
because the package is not published. The version in `package.json` is
inert; the deployed site is whatever `main` holds.
