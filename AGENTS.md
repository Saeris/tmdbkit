# Working agreements

- If a request can be read more than one way, say which reading you took. Ask first when the wrong one would be hard to undo.
- Keep a change to what the task needs, in the style of the code around it. Report unrelated problems instead of fixing them, so the diff stays easy to review.
- When two patterns in the code conflict, follow the newer or better-tested one and say which you left behind, because a blend gives the next reader a third pattern.
- Write tests that fail when the behavior they protect breaks, and let the test name say why that behavior matters.
- Fix lint warnings as well as errors before a change merges. `warn` only means the rule shouldn't interrupt work in progress.
- Write prose in Markdown, code comments, commits and PR descriptions as one soft-wrapped line per paragraph, because hard-wrapped text reflows badly and makes noisy diffs.
- When you report back, say what you skipped, what failed and what you didn't verify. A silent gap costs more to find later.

# Releases

Releases are managed by Bumpy, so every PR needs a bump file: `yarn bumpy add --packages "@saeris/tmdbkit:minor" --message "…" --name "my-change"`, or `--empty` when nothing ships. Update it as the PR grows, because its text becomes the changelog. `.bumpy/README.md` has the details.

# Project: tmdbkit

A type-safe TMDB v3 client (`packages/tmdbkit`, published as `@saeris/tmdbkit`). Its first consumer is mediameta (`../mediameta`).

- **Plan, decisions and status: `docs/plan.md`.** Read it before non-trivial work; update its _Status_ in the same commit as the work.
- **Reference implementation: `../discordkit`** (`packages/core/src/requests/`, `packages/client/src/`, `packages/test-utils/`). New code follows its patterns unless `docs/plan.md` records a deliberate difference. `../valimock` is the reference for packaging, README and release setup.
- **TMDB facts come from TMDB, not memory.** Field names: `docs/openapi/tmdb-api-v3.json`. Nullability: recorded responses in `fixtures/`. Limits/auth: developer.themoviedb.org, linked with a `verified YYYY-MM-DD` date. If you can't verify something, say so in the JSDoc.
- Never commit API tokens. `TMDB_API_TOKEN` lives in a git-ignored `.env`.
- **Never mock `fetch`.** Network responses in tests come from Mock Service Worker (`msw`, `setupServer`): handlers record the `request` they receive so specs can assert what was sent. With fake timers, fake only `setTimeout`/`clearTimeout`/`Date` so msw keeps running.
- **One mocked route per spec file.** msw serves the most recently registered handler, and every `describe` registers its handlers when the file is collected; two `describe`s mocking the same route silently share the later one.

## Commits

Conventional Commit subject, `type(scope): plain-language outcome` (scopes: `session`, `request`, `movie`, `tv`, `search`, … or `repo`/`docs`), with a soft-wrapped prose body that explains what changed and why, plus an "Also:" list for secondary changes (see `../markdown` and `../syrp-genie` history). End the body with:

```
Verified: <commands that ran and their result>
Next: <what's left open, if anything>
```

# Toolchain

Yarn 4 workspaces + Vite+ (`vp`). Run `vp check` (format, lint, type-check) and `vp test` before committing. Docs: `node_modules/vite-plus/docs` or https://viteplus.dev/guide/. Wallaby, when running, gives the same results faster (see mediameta's `AGENTS.md` for the workflow).
