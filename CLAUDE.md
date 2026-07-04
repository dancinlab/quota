# quota

Claude Code multi-account **session vault + login-OTP fetcher** — a single compiled-hexa CLI
that (1) fetches the newest Claude login code for a roster account from the Postmark Inbound
Messages API, and (2) saves/switches per-account `~/.claude/.credentials.json` sessions so you
can hop accounts when one hits its quota. Credentials come from the `secret` CLI only — never
in argv, logs, or process memory.

> 📍 SSOT pointers (this file = entry point + work rules only):
> · **structure/design → [ARCHITECTURE.json](ARCHITECTURE.json)** — the module/flow tree is the single SSOT
> · history → [CHANGELOG.md](CHANGELOG.md) (append · top entry = release notes)
> · user guide → [README.md](README.md) (install + usage)

## Project
hexa is a COMPILED language (`hexa run` = compile-then-exec, `hexa build` = AOT native binary).
`quota` has no native HTTP/JSON lib, so all I/O is done by shelling out via `exec("…").trim()` +
the `json_parse` builtin — the ecosystem-standard pattern. Distributed via `hx install quota`
(clone + shim `cli/quota.hexa`) and as per-target native binaries attached to GitHub releases.

## Tree
```
quota/
├─ cli/quota.hexa   — the whole CLI (entry · dispatch + code/inbox/list + session vault)
├─ tests/smoke.hexa — self-contained smoke (version/help/unknown · no secret/network)
├─ hexa.toml        — package manifest (hx install target · [package].entry = cli/quota.hexa)
└─ .github/         — CI (parse + smoke) · release (hx-install smoke → GitHub Release + binaries)
```

## Roster & secrets (data, not code)
- Postmark server token: `secret get postmark.dancinlab_server_token` (curl `-K`, never in argv).
- Account roster: derived from `secret` keys named `claude<n>.email` (n = 1..N). No account
  literals in code — change the roster by changing the secret store.
- OTP sender domain (`anthropic.com`) is a SOFT preference, not a hard filter: each account has a
  dedicated mailbox, so any 6–8 digit code addressed to it is treated as its login code.

## Work rules (this repo)
- do: any CLI change (new/renamed verb·flag·default) → update `cli/quota.hexa` help + `README.md`
  usage + `CHANGELOG.md` + `ARCHITECTURE.json` in lockstep (`help-lockstep` · `cycle-docs-pr`).
- do: verify locally before pushing — `hexa parse cli/quota.hexa` + `hexa run tests/smoke.hexa`
  (exit 0). Heavy `hexa build` (native) is guard-blocked on the dev mac (freeze-defense) → let CI
  runners build the release binaries.
- do: bump `hexa.toml` version + tag `vX.Y.Z` on verified main for a release (`release-tag-ci`);
  the release workflow gates the GitHub Release on a fresh `hx install` smoke (ubuntu + macos).
- dont: put any credential value in code/argv/logs (`git-safety`) · hardcode account emails
  (roster is secret-store data) · claim hexa is "interpreted" (it is compiled).

## Gotchas
- Entry MUST be `fn main()` with NO args param — `fn main(args)` is stale and won't compile on
  the current toolchain; get argv via the `args()` builtin, then slice past the `.hexa` path.
- int→string is `str(x)` (not `.to_str()`); JSON via `json_parse()` + `j["key"]` +
  `map_contains_key`; there is no `+=` — reassign explicitly (`x = x + 1`).
- `quota` collides with the system `/usr/bin/quota` (disk quota). `hx install` shims to
  `~/.hx/bin`, which must precede `/usr/bin` on PATH for ours to win.
