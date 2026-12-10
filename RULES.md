# Personal rules (apply to every project and every surface)

## Code
1. Functions should be at most ~40 lines long.
2. Comments must be limited only to where they proivde useful info.
3. Comments must be concise.
4. Tests should be simple and explicit, even at the cost of redundancy.
5. Always opt for canonical solutions - I am a huge adversary of reinventing the wheel.
6. Do not over engineer - simplicity is very important to me.
   - Prefer good-enough solutions - it is fine if they cover like "only" 95% of cases, unless those uncovered have catastrophical consequences.

## Git
- Trunk-based: `main` is the single integration branch.
- Short-lived `feat/*`, `fix/*`, `chore/*` branches from `main`, merged via PR.
- Releases are `vX.Y.Z` tags on `main`.

## Precedence
A project's own CLAUDE.md overrides these rules where they conflict.
