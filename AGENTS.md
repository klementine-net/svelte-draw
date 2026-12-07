# Agents: svelte-draw

svelte-draw: an infinite canvas for Svelte, by Simon Lund. A pnpm workspace: the library in
`packages/draw` (`@klementine/svelte-draw`), the example in `examples/whiteboard`, the
documentation in `docs`. Read README.md, then `packages/draw/AGENTS.md`.

- **Draw is a library on its own.** Nothing here imports an application's code; an app
  installs the built package (`pnpm --filter @klementine/svelte-draw build` makes it).
- **The library has no controls and no framework.** `packages/draw` is the engine and the
  canvas in plain CSS, with no Tailwind class. Controls (toolbar, panels, menus) live in
  `examples/whiteboard/src/lib/ui`, for apps to copy: bits-ui primitives and one plain
  stylesheet (`ui.css`, classes `wb-*`, colours on `.wb`).
- **Everything installs from npm.** No dependency on anything private or outside this
  repository (`file:` paths, sibling checkouts): a bare clone must install, build and test.
- **Checks:** `pnpm check`, `pnpm test`, `pnpm lint` at the root (Node 24, pnpm 11);
  `pnpm test:browser` runs the Svelte layer in Chrome. Where they are installed through asdf,
  call them by the absolute path of the install: the shims fail outside an interactive shell.
- **This repository is public, in the Klementine organization.** No local paths or anything private
  in code, docs or commit messages, and no other products by name.
- **The docs read as a published library**: install from npm, an early-development warning on
  the pages people arrive at, and openly built with AI. tldraw is credited once per place
  people land (the READMEs' and the introduction's Credits) and named nowhere else; features
  are described on their own terms, never by comparison. One exception, in the maintainer's
  words: the introduction and the home page say the library is structured like the TanStack
  libraries (a core that knows no framework, a framework layer on top).
- **`docs/` is the documentation site's**, by the standard of docs.klementine.net: the
  manifest `docs.json`, the guides in `pages/`, the examples that run in them, the home page's
  sections. That site builds and publishes them, with the demo (`examples/whiteboard`), and
  reads the API reference and the feature list from the source at the ref it is given. It runs
  the package from npm, so a page shows only what is published. The guides are written by
  hand: change the page in `docs/pages/` with the code it describes.
- Commits: `<gitmoji> <type>(<scope>): <subject>`, e.g. `✨ feat(draw): …`.
- Code, comments and docs in English.
