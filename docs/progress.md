# Progress: chore/upgrade-tooling

Goal: bring this template repo's tooling (deps, CI, Wayfinder, zod, docs) up to date. Work is done item by item; each item is one commit.

## Checklist

- [ ] 0. Cherry-pick PR #191 commits (CORS fix + laravel/boost) - done at branch creation (see log)
- [ ] 1. Dependencies: npm + composer latest within current majors, remove unused deps
- [ ] 2. Repo hygiene: ignore junk files, remove dependabot-auto-merge workflow, Codecov
- [ ] 3. Replace Ziggy `route()` with Laravel Wayfinder
- [ ] 4. Client-side form validation with zod
- [ ] 5. CI: php-lint / php-test split, pinned actions + actions.lock, coverage PR comment, Playwright without apt
- [ ] 6. Docs: README / AGENTS.md / CLAUDE.md
- [ ] 7. Final checks, PR to main, CI green

## Deferred majors
(filled in during item 1)

## Local environment notes
(filled in as found)

## How to resume

1. `git switch chore/upgrade-tooling && git pull`
2. Read the log below, take the first unchecked item.
3. Work in `src/`. Checks: `vendor/bin/phpstan analyze --no-progress`, `composer phpcs .`, `vendor/bin/phpunit`, `npm run lint`, `npm run type-check`, `npm run build`, `npm run test-storybook`.
4. After each item: commit (conventional message), tick it here, add a log line, `git push`.
5. Never tag, merge, force-push or commit `.env`.

## Log

- 2026-12-11: branch created from origin/main; cherry-picked PR #191 commits (fdb8d69 CORS, 980abb1 laravel/boost).
