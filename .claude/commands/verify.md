---
description: Run every check this repo has (format check, lint, typecheck, build) and report the result
allowed-tools: Bash(npm ci), Bash(npm run format:check), Bash(npm run lint), Bash(npm run typecheck), Bash(npm run build)
---

Run these in order, the same four CI runs, and report each as passed or failed with the
failing output:

1. `npm run format:check`
2. `npm run lint`
3. `npm run typecheck`
4. `npm run build` — must list every route as static (`○`) or SSG (`●`) and write `out/`.

If `node_modules` is missing, run `npm ci` first. Do not fix anything unless asked: this
command only reports.
