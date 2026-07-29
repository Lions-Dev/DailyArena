# AGENTS.md

## Expo version pinning (read first)

- This project is on **Expo SDK 57** (React Native 0.86, React 19.2, TypeScript 6, Reanimated 4.5 + worklets 0.10). API names, config keys, and `app.json` schema have all shifted from older guides. Before writing any code, read the versioned docs at https://docs.expo.dev/versions/v57.0.0/ — do not rely on memory or older tutorials.
- `app.json` enables `experiments.typedRoutes` and `experiments.reactCompiler`. Treat both as load-bearing; do not flip them off.
- `expo-image`, `expo-symbols`, `expo-glass-effect`, and `@expo/ui` are already installed. New Expo-first packages should be added with `npx expo install` (not plain `npm install`) so versions stay pinned to SDK 57.

## Project layout

- Entry: `expo-router/entry` (declared in `package.json` `main`). Root layout is `src/app/_layout.tsx`.
- **Routes only** live in `src/app/` (file-based routing). `index.tsx` and `explore.tsx` are the two tabs.
- Everything else goes under `src/components/`, `src/hooks/`, `src/constants/`. Put new app code in `src/`; do not create a top-level `app/` or `components/` directory.
- `assets/images/` is referenced via the `@/assets/*` alias. iOS app icon is `assets/expo.icon` (not `images/icon.png`); Android uses the adaptive icon set in `assets/images/`.
- `scripts/reset-project.js` is a one-shot, interactive **destructive** script (`npm run reset-project` moves `src/` and `scripts/` to `example/` or deletes them). Do not run it casually; confirm with the user first.

## Path aliases (use these, not relative paths)

Defined in `tsconfig.json`:
- `@/*` -> `src/*`
- `@/assets/*` -> `assets/*`

`require('@/assets/...')` and `import from '@/components/...'` are the expected style throughout the existing code.

## Platform-specific code

- The repo uses the React Native platform-suffix convention (`*.web.tsx`) — examples already in tree: `src/components/app-tabs.web.tsx`, `src/components/animated-icon.web.tsx`, `src/hooks/use-color-scheme.web.ts`. New platform variants should follow the same pattern, not `Platform.OS` branches inside one file.
- Native tabs come from `expo-router/unstable-native-tabs` (the API is marked unstable; expect churn). Web tabs come from `expo-router/ui`. The two implementations are intentionally separate.
- Web styling uses `src/global.css` plus per-component `*.module.css` (e.g. `src/components/animated-icon.module.css`) — keep CSS Modules for web-only styling.

## Reanimated 4 + worklets

- `Animated.View` callbacks that touch React state must use the worklet form:
  ```ts
  entering={kf.withCallback((finished) => {
    'worklet';
    if (finished) scheduleOnRN(setVisible, false);
  })}
  ```
  `scheduleOnRN` is the v4 replacement for `runOnJS` — do not reintroduce `runOnJS`.
- New Reanimated APIs use `react-native-worklets`; do not pull in `react-native-reanimated`'s old worklet helpers.

## Commands

- Dev: `npm start` (alias of `npx expo start`). Platform shortcuts: `npm run android`, `npm run ios`, `npm run web`.
- Lint: `npm run lint` runs `expo lint`. There is **no `npm test` and no CI workflow** (no `.github/`) — do not assume either exists.
- There is no `typecheck` script; TypeScript is only exercised transitively via `expo lint` and the bundler. If a strict type check is needed, run `npx tsc --noEmit` directly.
- `npm run reset-project` — see warning above.

## Auto-generated / do-not-edit

- `.expo/` (dev server state, `devices.json`, logs) and `expo-env.d.ts` are generated and gitignored. Never hand-edit `expo-env.d.ts`; if types feel stale, restart `expo start`.

## OpenSpec workflow (spec-driven changes)

- This repo follows the OpenSpec spec-driven change process. Specs live in `openspec/specs/`; in-flight changes in `openspec/changes/` (archive in `openspec/changes/archive/`).
- OpenSpec operations are exposed as OpenCode commands: `opsx-propose`, `opsx-explore`, `opsx-apply`, `opsx-archive`, `opsx-sync`, `opsx-update` (see `.opencode/commands/` and the `openspec-*` skills in `.opencode/skills/`). For non-trivial work, start with `/opsx-explore` or `/opsx-propose` instead of editing code directly.
- `openspec/config.yaml` has a `context:` block intentionally left blank — fill it in there (not in this file) when establishing project-wide conventions for AI-generated artifacts.

## Skills (`.agents/skills/`)

- Project-specific skills live in `.agents/skills/`. Load one with the `skill` tool when a task matches its description (don't pre-load speculatively).
- Frequently relevant for this repo:
  - `frontend-design` — for any new UI work or visual reshapes.
  - `expo-dev-client`, `expo-tailwind-setup` — Expo-specific tooling.
  - `vercel-react-best-practices` — React/Next.js performance work (if/when added).
  - `supabase-postgres-best-practices` — Postgres schema/query work.
  - `find-skills`, `skill-creator` — meta: discover or author skills.
  - `agent-browser` — for browser automation, dogfooding, or QA against a web build.
- OpenSpec workflow skills are under `.opencode/skills/openspec-*` and are invoked via the `opsx-*` commands, not the generic `skill` tool.
- Don't add new skills under `.agents/skills/` without a clear need; check `find-skills` first to see if an existing one already covers the case.

## context7 MCP (library docs)

- The `context7` MCP server fetches current, versioned documentation for any library/framework/SDK/CLI/service. Use it whenever the task depends on a specific tool's API, config, or migration path — even for well-known ones (React, Next.js, Expo, Prisma, Tailwind, etc.). Training data may be stale.
- Workflow:
  1. `resolve-library-id` with the library name + what you need (skip if the user gave a `/org/project[/version]` ID).
  2. Pick the best match by name fit, reputation, snippet count, and benchmark score.
  3. `query-docs` with that ID, scoped to **one concept per call** — combined queries dilute results. Make multiple calls when the question spans distinct topics.
- Don't use it for refactoring, writing from-scratch scripts, business-logic debugging, code review, or general CS concepts — those don't need docs lookup.
