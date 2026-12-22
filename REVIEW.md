# Reviewing Ahmed's Toolkit

What the adversarial review needs beyond `AGENTS.md`. Built on 2026-12-21 from the 14 findings the review posted on
6 pull requests since 2026-10-15, a small sample. Change it when a finding comes back a second time, or when one turns
out to be noise.

## What failure looks like here

- CI proving something the plugin doesn't run. The plugin runs on the Node named by `Nodejs.Version` in
  `com.ahmedavais.toolkit.sdPlugin/manifest.json`. CI's Node, `@types/node` and the `tsconfig.json` base have to match
  it, or a call can pass every check and throw on the key
- Claude Code's access token reaching somewhere new: a log line, an error message, a file, or a host a redirect points
  to. Follow it from the Keychain through `claude-credentials.ts` and `rate-limit-client.ts` to `http-client.ts`. A new
  file that handles it belongs in `.github/risk-paths`
- A sentence in `AGENTS.md` or the pull request body that the repo doesn't hold: a check nothing runs, a reason that
  covers some dependencies but not the one it names, or a second rule for when a change is done

This file steers the review, so a pull request that adds to what it skips, loosens the nit rule or drops an item from
"What failure looks like here" gets a finding for that change, quoting any reason it gives, as a loosened rule in
`AGENTS.md` does.

## Nits

At most one nit per review, and only when there's no finding. Put it in the summary comment, after the verdict, marked
`Nit:`. Never post it inline: that opens a review thread, and an open thread blocks the merge.

## Before posting

- A finding needs a case that fails: an input, a command, a page, a number. "Could be fragile" isn't one
- Read the earlier findings on the pull request. If one is still open and unchanged, count it in the summary instead
  of posting it again
