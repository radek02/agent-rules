# Personal rules (apply to every project and every surface)

## Code
1. Functions should be at most ~40 lines long.
2. Use pointers / references only when there is a strong reason (mutation, real efficiency gain).
3. Tests should be simple and explicit, even at the cost of redundancy.
4. Prefer readability, except in code explicitly marked as performance-critical.

## Git
- Trunk-based: `main` is the single integration branch; unreleased work gated by config/ENV.
- Short-lived `feat/*`, `fix/*`, `chore/*` branches from `main`, merged via PR.
- Releases are `vX.Y.Z` tags on `main`.

## Precedence
A project's own CLAUDE.md overrides these rules where they conflict.
