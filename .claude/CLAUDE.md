# Tiltstar public pages

This repo is public and `main` is the live site. Never write private details, account ids or plans here.

## Work log rule: never skip it (owner's rule for every project, 27 Dec 2026)
This project is worked on from several devices and sessions. The work log is `.claude/WORKLOG.md`.
1. **Before any work:** get the newest version first (`git pull` on `main`), then read `.claude/WORKLOG.md` and this file, and continue from where the last session stopped. If this copy has changes that were never pushed, do not throw them away: log them and push them, or ask the owner.
2. **After every change, at once:** write it in `.claude/WORKLOG.md` (newest entry on top): date and time, what was done, what is still open, the next step. This also counts for work outside the code (stores, consoles, hosting, settings).
3. **When you push, the log goes in the same push.** If work stops half way, log where it stopped and push that too.
4. Only one work log: never start a second one. No passwords or keys in it.
A push that changes only notes gets `[skip ci]` in its commit message.
