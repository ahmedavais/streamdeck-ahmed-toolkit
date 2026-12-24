# Ahmed's Toolkit

A Stream Deck plugin for macOS whose keys show live Claude Code status: usage, the active turn and MCP servers.
`README.md` explains each action, the Claude Code hooks it needs and how it works; read it before changing behavior.

## Checks

- CI (`.github/workflows/ci.yml`) runs on every pull request and push to main, on macOS: `npx tsc --noEmit`,
  `npm run lint`, `npm test`, `npm run build` and `npx streamdeck validate com.ahmedavais.toolkit.sdPlugin`. Run them
  before calling any change done.
- Lint: ESLint with type-aware TypeScript rules (`eslint.config.js`). Lint only, no formatter. The structural limits
  come from [karkhana](https://github.com/ahmedavais/karkhana)'s `karkhana/eslint-limits`: more than 3 parameters,
  complexity over 10 and nesting deeper than 4 are errors, a function over 30 lines is a warning. `package-lock.json`
  pins the karkhana commit; the weekly lock file refresh (below) or `npm install --save-dev github:ahmedavais/karkhana`
  takes a newer one, while `npm update karkhana` leaves it. node:test's `test` and `describe` may float; `require-await`
  is off because `async` without `await` is deliberate here: it keeps an async interface, and a stand-in that throws
  must reject the way the real call does.
- Duplication: the `duplication` job in `.github/workflows/ci.yml`, shared from
  [karkhana](https://github.com/ahmedavais/karkhana), fails when a change adds code duplicated elsewhere in the repo,
  tests included. `.jscpd.json` skips `package-lock.json`.
- Dependency updates: `renovate.json` follows the shared Renovate policy in
  [karkhana](https://github.com/ahmedavais/karkhana). Patch and minor updates arrive as one pull request on Mondays and
  merge themselves once every check passes and no review finding is open. The lock file refresh merges itself the same
  way (karkhana#55): npm holds its registry packages to the 14 days, while the karkhana pin, a git dependency, moves to
  karkhana's main the same day. After a direct security fix Renovate retries a refresh without `--before`, so the
  `fresh-release-guard` job fails a refresh that newly locks a release younger than 14 days, unless a range in the
  project's manifests or a package the refresh left as it was starts at it. Any major arrives the same day and stays
  open, assigned to Ahmed. When CI fails on any Renovate pull request, the `failed-update-alarm` job in
  `.github/workflows/ci.yml` assigns it to Ahmed; its `needs` lists every other pull request job, so add a new job there
  too. The `downgrade-guard` job fails a Renovate pull request that lowers a direct dependency's locked version. Once a
  day, `.github/workflows/watch-stalled-updates.yml`, shared from karkhana, assigns Ahmed any Renovate pull request
  still open and unassigned three days after it opened, with a comment naming the checks holding it. The adversarial
  review skips a Renovate pull request only when it changes nothing but dependency manifests and lock files.
  `renovate.json` holds TypeScript below 6.1, the newest typescript-eslint supports; lift the cap once typescript-eslint
  supports TypeScript 7. It also holds CI's Node and `@types/node` at 24, the Node the plugin runs on (`Nodejs.Version`
  in the manifest), like the `tsconfig.json` base; move all four together.
- Adversarial review: `.github/workflows/adversarial-review.yml` has Claude Code review every pull request with the
  shared workflow and brief from [karkhana](https://github.com/ahmedavais/karkhana). It comments, and an open finding
  blocks the merge. The reviewer takes this repo's checks and conventions from this file, so keep them current here.
  `REVIEW.md` tells the review what failure looks like here and how many nits to post; update it when a finding comes
  back a second time.
- Review by risk: the `risk-tier` job in `.github/workflows/ci.yml` labels each pull request `risk: low`, `medium` or
  `high` from its changed files, with this project's own high-risk paths in `.github/risk-paths`; high gets an Opus
  review and a security pass. `.github/workflows/body-check.yml` fails a pull request whose body lacks Testing, Risk
  and How to revert sections. The ruleset requires the body check and every review thread resolved, so a finding
  blocks the merge until it is fixed or resolved with a reason. All shared from
  [karkhana](https://github.com/ahmedavais/karkhana)
- When the review runs: on a pull request that isn't a draft, when it opens or becomes ready for review, and when the
  `review-requested` label is added. Renovate's pull requests are also reviewed on every push and when reopened, because
  they merge themselves; don't add the label there, since it cancels the push's review and the cancelled run blocks the
  merge. On any other pull request a later push isn't reviewed: after pushing more than a trivial fix, or any change to
  a high-risk path (see Review by risk), remove the label if it's there and add it again, and wait for that review
  before merging. Never merge one until a whole review job has finished and passed. Green checks don't show that: a
  commit pushed during a review, or after a failed one, shows the review as skipped. A running review covers only the
  commit it started on, so the rule above still decides whether to ask again. After a failed one, always ask again.
- Habit Hooks: `.habit-hooks/config.toml` opts this repo into Ahmed's global Claude Code Stop hook. When Claude stops,
  it checks what the branch changed for structural smells and hands Claude a coaching guide for each. The limits come
  from `eslint.config.js`; knip, configured in `knip.json` with the three Claude Code hooks as entry points beside
  `src/plugin.ts`, finds unused exports and dependencies. It needs `npm ci`, since knip and ts-morph are dev
  dependencies. Main was clean when it was adopted (2026-12-08). The config routes karkhana's two test-file length
  rules: a long `test` gets the usual oversized-function guide, and a long `describe` gets karkhana's module guide
  through the symlink in `.habit-hooks/generic/guides/`
- Fast checks: `npm run check:fast` runs the type check, ESLint and the unit tests in seconds. Ahmed's global Claude
  Code Stop hook runs it when Claude stops on a branch that differs from main, and blocks the stop once with the failing
  output. It is the quick check while working; the CI checks above stay the ones to run before calling a change done

## Conventions

- Code that talks to the outside world (HTTP, Keychain, timers, commands, the Stream Deck logger) sits behind
  wrappers in `src/infrastructure/` with `create()` and `createNull()`. Tests are sociable and state-based, with no
  mocking libraries, and never touch the network, Keychain or real timers.
- Each action extends `PollingKeyAction`; logic lives in modules under `src/claude/`, with a `*.test.ts` next to
  each, and `src/claude/actions/` only wires it to keys.
- The hooks in `hooks/claude/` run inside every Claude Code session on this machine. A hook writes only its own
  session's file, replacing it in one rename, so concurrent sessions can't overwrite each other.
- The plugin reads undocumented Claude Code files, headers and command output. A format it doesn't recognize shows
  as "?" or grey on the key, never as a crash.
- No comments in code. Names and small functions carry the meaning.
- `playground/` is for throwaway exploration and stays out of git.
