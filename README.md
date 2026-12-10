# landing-formulavize

The landing page for [formulavize](https://github.com/formulavize/editor-formulavize),
served at **[formulavize.com](https://formulavize.com)**.

A [Nuxt 4](https://nuxt.com) site, prerendered to static files and deployed to
GitHub Pages on every push to `main`. It ships no application code of its own. It is merely the entryway to the app itself living at
[editor.formulavize.com](https://editor.formulavize.com).

Currently, the site is a single prelaunch page: the Formulavize icon baking
behind an oven door, over a link into the editor.

## Development

```sh
pnpm install
pnpm dev           # Nuxt dev server with HMR
pnpm build         # nuxt typecheck, then nuxt build
pnpm generate      # prerender to .output/public without the typecheck
pnpm preview       # serve the built output
pnpm test:lint     # eslint
pnpm test:format   # prettier --check
pnpm format        # prettier --write
```

Requires Node >= 26 and pnpm >= 12.

`pnpm install` runs `nuxt prepare` through its `postinstall` hook, which
generates the `.nuxt/` files that both the typecheck and the lint read. Install
before running either.

## License

[MPL-2.0](LICENSE)

See `AGENTS.md` for the design notes.
