# AGENTS.md — RepKit Web (repkit.app)

**Canonical repo instructions for Claude Code, Antigravity, and Codex.** Claude Code loads this via `@AGENTS.md` in `CLAUDE.md`.

**Project:** Next.js 15+ (App Router), TypeScript, Tailwind CSS, React Server Components, deployed on Vercel. Serves the multi-language marketing site and the `/ai` OpenAI API proxy.

## Workflow (MANDATORY)

- **Session start:** Run `/validate` to sync worktrees, GitHub issues, and board state.
- **Slash commands only:** Use `/issue start <N>`, `/issue push`, `/issue merge`, `/issue abandon <N>`, `/issue list`, and `/validate` (never manual `git worktree add`, `gh issue create`, `gh project item-add`, or `/ticket`).
- **One worktree per issue:** `~/code/repkit-app/worktrees/issue-<N>`. Never mix multiple issues in one worktree.
- **PR review comments (CodeRabbit):** Reply to **each individual comment** in its thread and resolve every thread; never collapse multiple findings into one summary comment.

## Code Quality & Conventions

- **Guides:** Check `.claude/guides/readme.md` (`architecture.md`, `react_patterns.md`) before adding pages, routes, components, hooks, or tests.
- **Exports & types:** Named exports only (no default exports); explicit TypeScript prop types; never `any` (use `unknown` or strict types).
- **Components & styling:** Keep Server/Client component boundaries explicit (`'use client'` only when needed); wrap client components in error boundaries; Tailwind CSS only (no inline styles).
- **Logging:** Structured logging only — no `console.log()`.
- **Naming:** Files `kebab-case` (`user-profile.tsx`), components & types `PascalCase`, hooks `camelCase` with `use` prefix, utils `camelCase`.
- **Testing targets:** 80% coverage for utils, 70% for components.

## i18n Requirements (MANDATORY for user-facing features)

- **Target locales:** `en-US`, `pt-BR`, `es-MX`, `ar-AE`, `ja-JP` with locale route prefixes (`/en/`, `/pt-br/`, `/es-mx/`, `/ar/`, `/ja/`).
- Use `next-intl` for all user-facing strings (no hardcoded strings), CSS logical properties for Arabic RTL (`ar-AE`), and `Intl` APIs for numbers/dates.
- Before merging user-facing changes, verify all 5 locales, RTL layout (`ar-AE`), and complete translation files.

## Sentry Privacy Scrubbing

Before modifying Sentry configs (`instrumentation-client.ts`, `sentry.server.config.ts`, `sentry.edge.config.ts`), read [`sentry-CLAUDE.md`](./sentry-CLAUDE.md). All three runtimes must scrub auth headers (`x-device-token`, `x-request-signature`, `x-request-timestamp`, `authorization`, `cookie`), server secrets (`OPENAI_API_KEY`, `HMAC_SECRET`, `LOG_HASH_KEY`, `UPSTASH_REDIS_REST_TOKEN`, `SENTRY_AUTH_TOKEN`), and client `email`.

## Verification Commands

```bash
npm run build
npm test
npm run lint
npm run type-check
```
