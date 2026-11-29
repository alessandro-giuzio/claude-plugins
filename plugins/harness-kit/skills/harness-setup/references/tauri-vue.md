# Tauri 2 + Vue 3 templates (pnpm monorepo)

Starting points for a desktop/mobile app built with Tauri 2 and Vue 3, usually inside a pnpm workspace with shared packages and sometimes an API service. Adjust every path, package name and command to what the repo really has.

## Detection

A part is a Tauri app when either is true:

- it has `src-tauri/tauri.conf.json`
- its `package.json` lists `@tauri-apps/cli` (dependencies or devDependencies)

Its Vue front-end is covered by this reference too; don't list it again as an "Other" part. Shared packages (`packages/*`) and services (`services/*`) without a reference stay "Other" parts: use only the scripts their `package.json` defines.

## What to read

- `pnpm-workspace.yaml`: the workspace globs, and `allowBuilds` (pnpm 11)
- The root `package.json`: the `packageManager` pin, and root scripts
- Each part's `package.json`: its `name` (used in `--filter`) and which of `typecheck`, `test`, `build` it defines
- In each Tauri part: `src-tauri/tauri.conf.json` (`identifier`, `macOSPrivateApi`), `src-tauri/Cargo.toml`, `src-tauri/capabilities/`, and `src-tauri/gen/apple/project.yml` if an iOS project was generated (XcodeGen)
- Tailwind v4 tokens: the CSS file holding `@theme`, often in a shared UI package

## CLAUDE.md

```markdown
# CLAUDE.md

## Stack
pnpm <version> monorepo: Tauri 2 + Vue 3 (<script setup lang="ts">) + Tailwind v4<, + <API stack> deployed on <host>>

## Parts
- apps/<app>: Tauri 2 app (Vue front-end in src/, Rust shell in src-tauri/<, iOS project in src-tauri/gen/apple>)
- packages/<name>: <shared types | Vue components and Tailwind @theme tokens | tsconfig>
- services/<name>: <API stack>, <deployed by …>

## Where things live
- Design tokens: <path to the CSS with @theme>
- Tauri config and permissions: apps/<app>/src-tauri/tauri.conf.json, apps/<app>/src-tauri/capabilities/
- Deeper docs: docs/ (open only what the task needs)

## Hard rules

### apps/<app> (Tauri)
- The app identifier (<bundle id>) never changes after the first install.
- Keep macOSPrivateApi off in tauri.conf.json, so the Mac App Store stays possible.
- Add Tauri capabilities in src-tauri/capabilities/ one at a time, only what a feature needs.
- Leave src-tauri/gen/ alone unless the task is native. Extra Xcode targets go in gen/apple/project.yml, then run `xcodegen generate`.
- Before re-running `tauri ios init`, save the hand-added targets and DEVELOPMENT_TEAM from project.yml and restore them afterwards.
- New CSS respects safe areas (env(safe-area-inset-*)) and dark mode.
- Swift or Kotlin only for what a webview can't do (for example widgets).

### All packages
- Vue components use <script setup lang="ts">.
- Tailwind v4 is CSS-first: tokens live in @theme. Do not create tailwind.config.js.
- Never read or edit .env files.
- Never push or deploy without asking.

## How to work
- At session start, read STATE.md if it exists.
- Before coding, restate the task: goal, constraints, done when.
- Done means ./check.sh prints GATE: PASS. Paste the output.
- Same error twice: stop and write what you tried to STATE.md.
```

Notes:
- Drop the iOS rules (gen/, project.yml, `tauri ios init`) when there is no `src-tauri/gen/apple`. Add the Android equivalent only if `src-tauri/gen/android` exists.
- Read the real identifier from `tauri.conf.json` and write it in the first rule.
- If `macOSPrivateApi` is already on, don't write the rule; report it instead, since it blocks the Mac App Store.
- A service deployed on push (Coolify): say so under its part, for example "A push to main deploys services/<name>."

## check.sh

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"
pnpm -r typecheck
pnpm --filter <api package> test
pnpm --filter <api package> build
pnpm --filter <app package> build
if command -v cargo >/dev/null 2>&1; then
  (cd apps/<app>/src-tauri && cargo check --quiet)
else
  echo "skip: cargo not found, Rust check not run"
fi
echo "GATE: PASS"
```

Notes:
- Run checks from the root with pnpm filters, not one subshell per part. Use the package `name` from each `package.json`.
- Add a line only for a script the package defines. `pnpm -r typecheck` runs in every package that has a `typecheck` script; if none does, leave it out and report it.
- `pnpm --filter <app> build` is the web build (Vite). Never put `tauri build`, `tauri ios build` or `tauri android build` in the gate: they are slow, need signing and can open Xcode.
- Keep the cargo guard exactly as shown: a machine without Rust prints the skip line and still passes. The first `cargo check` compiles every dependency and can take minutes; say so in the report.
- One `cargo check` block per Tauri part.

## .claude/settings.json

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(./check.sh)",
      "Bash(pnpm install)",
      "Bash(pnpm -r typecheck)",
      "Bash(pnpm typecheck)",
      "Bash(pnpm test)",
      "Bash(pnpm --filter * typecheck)",
      "Bash(pnpm --filter * test)",
      "Bash(pnpm --filter * build)",
      "Bash(cargo check *)",
      "Bash(git commit *)"
    ],
    "ask": [
      "Bash(git push *)",
      "Bash(pnpm tauri ios init*)",
      "Bash(pnpm --filter * tauri ios init*)",
      "Bash(pnpm tauri android init*)",
      "Bash(pnpm --filter * tauri android init*)",
      "Bash(xcrun devicectl *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Edit(./.env)",
      "Edit(./.env.*)",
      "Bash(git push --force *)",
      "Bash(git push -f *)"
    ]
  }
}
```

Notes:
- Keep in `allow` only the forms the gate uses, plus `./check.sh`, `pnpm install` and `git commit`.
- `tauri ios init` and `tauri android init` regenerate `gen/` and can wipe hand-added targets: they always ask. Keep `xcrun devicectl` (installs on a real device) only when there is an iOS project.
- Docker present (a `Dockerfile` or a compose file): add `"Bash(docker compose down *)"` to `ask`, and `"Bash(docker volume rm *)"`, `"Bash(docker system prune *)"` to `deny`.
- Deploy rules per host: the table in `references/astro.md`. Coolify deploys on push, so `git push` asking covers it; say in `CLAUDE.md` which push deploys what.
- Offer, don't write: the report can offer an `extraKnownMarketplaces` and `enabledPlugins` block so collaborators get the same plugins. Add it only after a yes, and never in a client's repo without the user saying so.

## .gitignore

Every repo of this kind should ignore:

```
node_modules/
.env
.env.*
!.env.example
src-tauri/target/
```

- `src-tauri/target/` may already be ignored by `src-tauri/.gitignore` (`/target/`); that counts.
- Never propose ignoring `src-tauri/gen/apple`: `project.yml` in it is edited by hand.

## Report checks

Add a line to the report for each of these:

- **cargo**: whether `cargo` is installed here. If not, the Rust check is skipped by the guard; give the install hint (rustup) and say the gate still passes.
- **pnpm build scripts**: pnpm 11 treats ignored build scripts as an error. If a dependency needs its build script (for example `esbuild`) and `pnpm-workspace.yaml` has no matching `allowBuilds` entry, report the line to add: `allowBuilds: { esbuild: true }`. Don't edit the file.
- **Stray .pnp.cjs**: check each parent directory of the repo root up to the home folder for a `.pnp.cjs` (`test -f`). One there (an old Yarn Plug'n'Play manifest) breaks esbuild bundling with "Yarn Plug'n'Play manifest forbids importing…". Report the path and suggest the user moves it; never open or delete it.
- **macOSPrivateApi**: report if it is on.
- **iOS project**: whether `src-tauri/gen/apple/project.yml` exists, and whether it has targets beyond the generated app (hand-added, to protect from `tauri ios init`).
