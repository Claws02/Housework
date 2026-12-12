# Work log: Housework

Newest first. One entry per piece of work, written in the same PR as the work:
what was done, how it was checked, and what's left. Plans live in [`STATUS.md`](STATUS.md).

## 2026-12-12 · Adopt the CLAW repo standard

- **Did:** Added `docs/STATUS.md` (this repo's hand-off), `docs/LOG.md`, the session protocol in `CLAUDE.md` and the `.claude/hooks/docs-check.sh` Stop hook, which stops a session once if it changed files but not these two docs. `NEXT.md` became `docs/STATUS.md` (same list, with the standard header). Created `main` from `claude/apartment-design-simulator-NlciD`; this PR targets it.
- **Verified:** The hook was run against a scratch repo: clean tree passes, a code change without docs is stopped with the message, the second stop is let through, work plus docs passes. Links in moved files were checked with grep.
- **Left:** Default branch switch on GitHub (Caleb). Pages deploy source may need to follow.

## Before this log

Last change: Nov 18, 2026 (business/ kept out of the repo); Nov 9 Dream House lazy river and greenhouse. Earlier history is in git log.
