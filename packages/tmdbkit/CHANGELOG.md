# Changelog


## 0.1.1
<sub>2026-11-30</sub>

- [#2](https://github.com/Saeris/tmdbkit/pull/2)  *(patch)* Thanks [@Saeris](https://github.com/Saeris)! - Internal lint fixes after upgrading to `@saeris/configs` 1.7. No change to behaviour or to the public API.

## 0.1.0
<sub>2026-10-29</sub>

-  *(minor)*
  First release: every read endpoint of TMDB's v3 API (116 operations) as typed functions with exported Valibot schemas, each checked against recorded TMDB responses; a concurrent, rate-limited request layer with retries and AbortSignal cancellation; and an imageUrl helper. Session-scoped endpoints (authentication, account, ratings, list editing) come in a later release.
