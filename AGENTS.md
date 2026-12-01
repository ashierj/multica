# Repository Instructions

Multica is a task management platform where people and agents collaborate on issues.

## Scope and Reading Order

| When working on | Read |
| --- | --- |
| Any change | [Development and Verification](#development-and-verification) and [Change and Delivery Rules](#change-and-delivery-rules) |
| Shared code or package dependencies | [Package boundaries](#sharing-rules-and-package-boundaries) |
| Web or desktop UI | [State Rules](#state-rules) and [Web and Desktop](#web-and-desktop) |
| API or backend | [API Compatibility](#api-compatibility) and [Backend](#backend) |
| Mobile | [Mobile instructions](apps/mobile/AGENTS.md), even when your tool does not load nested instructions |
| Naming, translation, or Chinese UI/docs copy | [Developer conventions](apps/docs/content/docs/developers/conventions.mdx) and [Chinese developer conventions](apps/docs/content/docs/developers/conventions.zh.mdx) |

Keep shared rules here and mobile-specific rules in the mobile guide. `CLAUDE.md` files only import the guides. Update the guide when its workflow or boundary changes. Keep incident timelines, dependency versions, and duplicate rules out of the guides.

## Development and Verification

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup and worktrees. Get current commands and versions from `Makefile`, workspace `package.json` files, and `pnpm-workspace.yaml`.

- Manage the checkout with `make up`, `make status`, and `make down`. `make down` preserves data. `make destroy` removes the environment and its data.
- Worktrees share PostgreSQL and use isolated databases and ports. Use the environment scripts and `.env.worktree`. Do not copy the main checkout's `.env` or manually create a database.
- Regenerate sqlc with `make sqlc` after SQL changes.
- Start with the narrowest useful check and broaden as risk warrants. Report checks run and skipped.

Run these from the repository root.

| Scope | Checks |
| --- | --- |
| Frontend excluding mobile | `pnpm typecheck`, `pnpm lint`, `pnpm test` |
| `.github/` or `scripts/` | `pnpm test:scripts` covers `scripts/**/*.test.mjs`, including CI path selection and gates. For a changed shell script, also run `bash scripts/<name>.test.sh`. |
| Go backend | `make test` |
| End-to-end | `pnpm exec playwright test` |
| Combined web/backend | `make check` |
| Mobile | [Mobile verification](apps/mobile/AGENTS.md#verification) |
| Documentation only | Check links and references, run `git diff --check`, and report that code tests were skipped. |

## Change and Delivery Rules

- Keep changes scoped and reuse existing patterns. Before adding complexity for a speculative race or security edge case, explain the concrete failure mode, likelihood, and complexity cost and get the user's buy-in.
- Add internal compatibility shims, dual writes, fallback paths, or legacy adapters only when requested. Preserve [API response compatibility](#api-compatibility).
- Express behavior through names, types, and tests. Use English comments for non-obvious rationale or constraints. Remove superseded plans and incident narratives and preserve tool directives and mixed-version contracts.
- Use atomic conventional commits and the [PR template](.github/PULL_REQUEST_TEMPLATE.md). Follow the [pull request requirements](CONTRIBUTING.md#pull-request-requirements), including screenshots or a recording for UI or interaction changes. See [Public Repository Writing](#public-repository-writing) before publishing.
- Follow the [release guide](.github/RELEASING.md) for releases. Default to a patch bump unless specified otherwise.

### Product Documentation and Routes

- For changes to user-visible behavior, settings, defaults, shortcuts, or entry points, search `apps/docs/content/docs` for the feature name and terms for its old behavior. Fix inaccurate pages and their locale siblings in the same PR. If the docs only lack the new behavior, the PR can link a docs follow-up issue.
- For default-off features in `server/internal/featureflags/keys.go`, leave them out of the docs site and root `README*.md` and explain the omission in the PR. Permanently enabled compatibility flags are exempt. Document the feature across locales in the PR that enables it by default or removes the flag for general availability.
- Document every new built-in runtime prefix (`MULTICA_<PREFIX>_PATH` and `MULTICA_<PREFIX>_ENDPOINT`) or `MULTICA_<PREFIX>_ARGS` variable in all `apps/docs/content/docs/environment-variables*.mdx`. `apps/docs/lib/env-var-coverage.test.ts` enforces coverage and lists intentional exemptions.
- New global pre-workspace routes use one word or `/{noun}/{verb}`. For reserved slug changes, edit `server/internal/handler/reserved_slugs.json`, run `pnpm generate:reserved-slugs`, and commit `packages/core/paths/reserved-slugs.ts`.

## Sharing Rules and Package Boundaries

| Location | Responsibility and constraints |
| --- | --- |
| `server/` | Go backend using Chi, sqlc, and WebSocket. |
| `packages/core/` | Headless logic, API client, Query hooks, and shared Zustand stores. Its [lint config](packages/core/eslint.config.mjs) bans UI libraries, `react-dom`, `next/*`, `process.env`, and direct Web Storage outside tests. Client persistence uses `StorageAdapter`. Web Storage exceptions are the default adapter (`platform/storage.ts`) and tab-scoped `sessionStorage` for exception dedupe (`analytics/exception-dedupe.ts`) and theme safe mode (`appearance/safe-mode.ts`). Cookies are for values read by the server or Next.js proxy. |
| `packages/ui/` | UI primitives and shared styles. No business logic or `@multica/core` imports. |
| `packages/views/` | Shared web/desktop pages and business components. Use `NavigationAdapter`, `useNavigation()`, and `<AppLink>` for navigation. No `next/*`, `react-router-dom`, or store definitions. The [lint config](packages/views/eslint.config.mjs) enforces the store rule outside tests. |
| `apps/web/` | Next.js routes/layouts and web-only UI. Framework APIs stay here. Web navigation adapters live in `apps/web/platform/`. |
| `apps/desktop/` | Electron and desktop-only UI/state. Navigation uses `apps/desktop/src/renderer/src/platform/`. |
| `apps/mobile/` | Independent Expo/React Native client. Owns UI, state, hooks, providers, i18n, build, and release. Shares core types, pure utilities, and platform-independent schemas. Import shared runtime values through the pure module's subpath. Lint rejects barrels that also export hooks or stores. |
| `apps/docs/` | Fumadocs documentation site. |

- `views` depends on `core` and `ui`. Keep `core` and `ui` independent. Consuming apps compile the shared packages' raw TypeScript.
- Put web/desktop shared logic in the appropriate shared package. Keep framework and Electron APIs in the app layer and inject platform UI via props or slots. Wire shared features into web routes and the desktop router or overlay. Reuse guards and providers such as `DashboardGuard` in `packages/views/layout/`.
- Declare directly imported external dependencies in each workspace. Use `catalog:` when a dependency is declared by two or more workspaces or already in the `pnpm-workspace.yaml` catalog. [CI checks the catalog](scripts/check-dependency-catalog.mjs) and allowlists known drift. Mobile is exempt and pins Expo/React Native-aligned versions in its own manifest.
- Keep this table and all locale versions of `apps/docs/content/docs/developers/conventions*.mdx` in sync when package boundaries change.

## State Rules

- TanStack Query owns API data. Zustand owns client state such as filters, drafts, modals, and tab layout. Persist only durable preferences, drafts, and layout. Platform stores live in their respective apps.
- Desktop tabs in one window share Zustand stores and mount one at a time. Web tabs each have their own stores. Keep navigation context (source list, selection, highlight) per destination so opening a tab preserves the source tab's state.
- On web and desktop, routes own workspace identity. Platform mirrors serve request headers, storage namespaces, and reconnects. Use React Context for platform plumbing.
- Only auth/workspace stores may call `api.*` directly. Use queries and mutations elsewhere. Include `wsId` in workspace-scoped query keys and keep account-level keys account-scoped. Hooks that need workspace context accept `wsId` unless guaranteed to run under its provider.
- Return stable references from Zustand selectors. Use shallow comparison for allocated objects and arrays.
- Patch or invalidate Query caches on WebSocket events. Client-owned pointers may be cleared by one responder, with a guard for events initiated by this client.
- Optimistically patch fields only when the result is predictable, failure is rare, rollback is trivial, and the caller stays on the current screen. Snapshot before patching, roll back on failure, and invalidate uncertain projections on settle.
- Await the server before navigation or cleanup in create, delete, leave, and confirmation flows. Delete entities only after server confirmation. Exceptions are [workspace leave](#desktop-rules) and [mobile inbox mark-read](apps/mobile/AGENTS.md#data-layer). Show pending state and allow retries for message sends.
- If a mutation caller may unmount before settlement, attach toasts and follow-up work to the request promise (`mutateAsync().then(onSuccess, onError)`) or to the `useMutation` options. React Query skips per-call `mutate` callbacks after unmount. Test with the real mutation hook and a mocked API, unmounting the caller before settlement. See `packages/views/inbox/components/use-inbox-snooze.test.tsx` and `packages/views/issues/actions/__tests__/issue-inbox-actions.test.tsx`.

## Web and Desktop

### Desktop Rules

- Use workspace session routes as tab destinations. Put pre-workspace one-shot flows in `WindowOverlay` (`apps/desktop/src/renderer/src/stores/window-overlay-store.ts`). Drop obsolete tab groups to heal stale workspace tabs.
- Workspace route layouts call `setCurrentWorkspace(slug, uuid)` from `@multica/core/platform` and clear it with `setCurrentWorkspace(null, null)` when leaving workspace context. Cross-workspace navigation uses `switchWorkspace(slug, targetPath)` on the adapter.
- Workspace leave currently clears and navigates before the response to avoid the `member:removed` race. Keep this exception in `packages/views/settings/components/workspace-tab.tsx` and follow the normal state rules for new flows.
- Outside the dashboard shell, full-window views mount `<DragStrip />` from `@multica/views/platform` as the first flex child. Interactive controls in the top 48px use `WebkitAppRegion: "no-drag"`.

### Web/Desktop UI Rules

- Read the [Button](packages/ui/docs/button.md) and [Dialog](packages/ui/docs/dialog.md) guides when using those components.
- Before building or reviewing layout-changing interactions, read the [motion guide](packages/ui/docs/motion.md) for tokens, reduced motion, shared primitives, and when to animate. Attach a GIF and the frame-sampling results from `scripts/motion/capture.mjs` to the PR.
- Prefer existing shadcn/Base UI primitives. Add components with `pnpm ui:add <component>`. For `pnpm ui:add @reui/<name>`, decline overwrite prompts and keep `REUI_LICENSE_KEY` in the environment. Adapt vendored primitives into `packages/ui/components/ui/` and compositions into `packages/views/`.
- Use `@multica/ui/icons`, including in `ui:add` output. Draw missing icons using the [icon skill](.agents/skills/multica-icons/SKILL.md). Do not substitute inline SVGs or emojis. Proportional-width optical keycap glyphs belong only in `KBD_GLYPHS` in `packages/ui/components/ui/kbd.tsx` for `<Kbd>`.
- Use the semantic tokens in `packages/ui/styles/` and the role-named typography scale (`--text-*`) from `packages/ui/styles/tokens.css`. Preserve selection on hover and handle overflow, long text, and scrolling. Avoid unnecessary local state and dividers.
- Build issue links with `paths.issueDetail` and the identifier-based `IssueRouteRef` from `issueRouteRef(issue)`. For a UUID, use `useIssueRouteRef` or `cachedIssueRouteRef` in event handlers. UUID URLs remount the issue page on web when rewritten.

## UI Copy

- Omit descriptions by default. Add one for a non-obvious choice, constraint, consequence, or next step. The title, labels, values, statuses, and actions already provide their own context.
- Before adding or reviewing copy, follow “UI descriptions” in the [developer conventions](apps/docs/content/docs/developers/conventions.mdx) and review all supported translations, including mobile's independent copy.

## API Compatibility

Installed desktop clients may talk to newer backends. Keep responses compatible at the API boundary.

- Parse UI-consumed JSON with a Zod schema and `parseWithFallback`. Web/desktop use `packages/core/api/schema.ts` and mobile uses its own request helpers.
- Default optional fields and handle unknown server enums. Prefer explicit boolean checks and use other available contract signals for critical affordances.
- Update the schema and malformed-response tests when changing or adding an endpoint.

## Backend

### Database and Migration Rules

- Validate relationships and clean up dependents in application code. Use a transaction for atomic operations. No foreign keys or cascading deletes or updates.
- Every migration-created index, including on a new table, uses `CREATE [UNIQUE] INDEX CONCURRENTLY`. Put each concurrent build in its own single-statement migration. The runner executes it outside an explicit transaction.
- Register every concurrent index build in `server/cmd/migrate/main.go` to drop interrupted INVALID builds before retry. Map the version to the index name in `concurrentIndexCleanups` for up migrations and `concurrentDownIndexCleanups` for down migrations.
- Before pushing a migration, rebase onto the latest `origin/main`, take the highest migration prefix plus one, and run `go test ./cmd/migrate ./internal/migrations` from `server/`.
- Right before merging a migration PR, run `git fetch origin main` and `node scripts/check-migration-numbers.mjs --head <PR head>`. Main can take the same number even when the PR's previous CI passed. Renumber before merging if the command or the “Migration numbers vs latest main” status fails.
- Skipped conditional migrations are still recorded in `schema_migrations`. Later DDL on conditional objects must be idempotent (`IF EXISTS` / `IF NOT EXISTS`). Document recovery when a missing object would break runtime behavior.

### Row Lock Order

- Task enqueue takes the `agent` row first. Within the writing statement, `lock_task_owner_rows` then takes `FOR KEY SHARE` on the workspace, issue, and runtime rows. Keep this order for new enqueue paths.
- Paths locking `agent_runtime` before `agent` must allow that key share lock. To exclude runtime updates or deletes, use `FOR NO KEY UPDATE` (`LockAgentRuntimeForClaimDelivery`, `LockAgentRuntimeForAccessChange`). Reserve `FOR UPDATE` (`LockAgentRuntime`) for runtime delete and teardown, which must block new references.
- Test a new reverse-order path with a forced interleaving like `server/internal/handler/chat_send_claim_deadlock_test.go`.
- Runtime delete and teardown (including GC) take `LockAgentRuntime` before `ListUserAgentsByRuntimeForUpdate`. This existing reverse order can deadlock with an enqueue during deletion of that runtime.

### Backend UUID Rules

| Source in `server/internal/handler/` | Handling |
| --- | --- |
| UUID-or-human-readable resource parameter | Resolve with a loader such as `loadIssueForUser`, `loadSkillForUser`, `loadAgentForUser`, or `requireDaemonRuntimeAccess`. Write with the resolved `entity.ID`. |
| UUID-only request input | Call `parseUUIDOrBadRequest(w, s, fieldName)` and return when `ok=false`. |
| Trusted sqlc or test-fixture round trip | Use `parseUUID(s)`, which panics on invalid input. |

Outside handlers, use `util.ParseUUID(s)` and check the error. Filter workspace-scoped queries by `workspace_id`, gate access by membership, and select the workspace with `X-Workspace-ID`. Interpret `assignee_id` together with `assignee_type`.

## Testing

- Keep tests beside the implementation. Core tests shared logic, views tests shared components, apps test platform wiring, `e2e/` tests end-to-end flows, and `server/` owns Go tests. Give each behavior one canonical layer. Helper tests cover parsing and state matrices. Component tests cover wiring, accessibility, happy paths, and named regressions. Prefer a failing regression test before fixing behavior.
- Use `// @vitest-environment node` on DOM-free `.test.ts` files unless it would switch the code under test to SSR. Load `@multica/vitest-setup/web-storage` in every workspace with jsdom suites instead of adding package-local storage shims.
- When tests read files outside their package and its workspace dependencies, declare them as `$TURBO_ROOT$/...` inputs under `tasks.test.inputs` in the package's `turbo.json` and in its CI path group in `.github/ci-paths.json`. [The cache-input check](scripts/check-test-cache-inputs.mjs) enforces both.
- In views tests, mock stores with their Zustand callable shape and `getState`. Mock API calls at `@multica/core/api`. Do not mock `next/*` or `react-router-dom` in views tests. E2E setup and teardown use `TestApiClient`.
- Use DB fixtures from `server/internal/testutil` (`dbfx.Issue`, `dbfx.Task`, `dbfx.Insert`) and `testutil.Call(h, req).Want(status).JSON(&out)`. Keep product assertions and case diagnostics in the test.
- Go packages test in parallel against one database. When sweeps, outbox scans, or GC read across workspaces, assert on the state of fixture rows by ID. Shared totals and result lengths can change concurrently.
- CI configuration tests cover invariants a gate cannot observe (such as no `continue-on-error` in gated jobs) or derived behavior such as path selection and gate mapping. Avoid snapshots of step text, names, or matrices.
- Default tests use intentionally missing paths or test-created executables for agent CLIs. Add new default commands to `scripts/agent-cli-command-names.txt`.
- Real-agent smoke tests require explicit authorization. Gate them on `agentintegration` and check `MULTICA_RUN_REAL_AGENT_SMOKE=1` before executable lookup or account access. Run only the specific test: `(cd server && MULTICA_RUN_REAL_AGENT_SMOKE=1 go test -tags=agentintegration ./pkg/agent -run '<test-name>' -count=1 -v)`.

## Public Repository Writing

PRs, commits, code comments, tests and fixtures, docs, screenshots, and GitHub issue and PR comments are public. History on `main` is permanent.

- Describe verifiable code, behavior, and the published product. Keep internal context in the tracking issue and refer to it only by its key (`MUL-xxx`).
- Leave out unpublished business details, production data, private repository internals beyond the consumed interface, internal hosts and local paths, and the identities of internal requesters or approvers.
- Describe fixes by the corrected behavior. Keep exploit details and production scope or exposure timelines private. Report an exploitable vulnerability whose fix is undeployed through [SECURITY.md](SECURITY.md).
- Squash merges use the PR title and description as the commit message. Put credited `Co-authored-by:` trailers at the end of the description.
- Reread the PR title, description, and commit messages against these rules before publishing or editing.
