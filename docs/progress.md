# Progress: chore/upgrade-tooling

Goal: bring this template repo's tooling (deps, CI, Wayfinder, zod, docs) up to date. Work is done item by item; each item is one commit.

## Checklist

- [x] 0. Cherry-pick PR #191 commits (CORS fix + laravel/boost) - done at branch creation (see log)
- [x] 1. Dependencies: npm + composer latest within current majors, remove unused deps
- [x] 2. Repo hygiene: ignore junk files, remove dependabot-auto-merge workflow, Codecov
- [ ] 3. Replace Ziggy `route()` with Laravel Wayfinder
- [ ] 4. Client-side form validation with zod
- [ ] 5. CI: php-lint / php-test split, pinned actions + actions.lock, coverage PR comment, Playwright without apt
- [ ] 6. Docs: README / AGENTS.md / CLAUDE.md
- [ ] 7. Final checks, PR to main, CI green

## Deferred majors
- vitest 5 / @vitest/* 5, TypeScript 7, @storybook/* 11, eslint-storybook 11, msw 3, msw-storybook-addon 3, eslint-plugin-tailwindcss 4, slick-carousel 2
- phpunit 11+, guzzle 8, zircote/swagger-php 7, laravel-lang/lang 20, phpcs 4, phpcs-variable-analysis 3
- docker image majors (mysql / php) untouched
- Removed unused: react-slick, slick-carousel, @types/react-slick, Carousel component (only used by its own story), @chromatic-com/storybook, addon-links, addon-onboarding

## Local environment notes
- Docker unavailable: using local PHP 8.5 + sqlite.
- `rtk` hook rewrites `npm run lint` output oddly (lints vendor); use `npx eslint ./resources/js` or `rtk proxy`.
- PHPStan crashes at the default 128M memory limit locally: use `--memory-limit=1G`.
- `composer audit` reports laravel/mcp advisory (transitive via laravel/boost dev dep); no fix available at time of writing.
- ESLint reports warnings only (new @eslint-react rules), no errors.

## How to resume

1. `git switch chore/upgrade-tooling && git pull`
2. Read the log below, take the first unchecked item.
3. Work in `src/`. Checks: `vendor/bin/phpstan analyze --no-progress`, `composer phpcs .`, `vendor/bin/phpunit`, `npm run lint`, `npm run type-check`, `npm run build`, `npm run test-storybook`.
4. After each item: commit (conventional message), tick it here, add a log line, `git push`.
5. Never tag, merge, force-push or commit `.env`.

## Log

- 2026-12-11: branch created from origin/main; cherry-picked PR #191 commits (fdb8d69 CORS, 980abb1 laravel/boost).
- 2026-12-11: item 1 done: npm/composer deps updated within current majors, unused deps removed.
- 2026-12-11: item 2 done: junk files were already untracked on main; extended .gitignore (coverage, storybook-static, vitest reports). dependabot-auto-merge.yml already removed on main. Codecov removal is done in item 5.
