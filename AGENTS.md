# AGENTS.md

## Project Overview

`esync` is a one-shot, zero-configuration, single-direction encrypted file-tree transfer for two
machines on the same LAN: the sender runs `esync <path>` and prints a pairing code, the receiver runs
`esync --link <code>`, and the tree is copied once, skipping files that are already identical. It is
written in Go (`module esync`, `go 1.27.1`; only dependency `golang.org/x/text`) and ships as a single
static binary for Linux and macOS (amd64, arm64); CI publishes only `linux/amd64` and `darwin/arm64`
to the rolling `latest` GitHub release. `main.go`/`cli.go` handle flags, mode dispatch and exit codes;
the state machines and supporting packages live under `internal/`.

## Build and Test Commands

```sh
make build                  # static binary at ./bin/esync
make run ARGS="./somedir"   # go run . with arguments
make dist                   # cross-compile linux/darwin amd64+arm64 into ./dist + SHA256SUMS
make test                   # go test -race ./...
make cover-check            # tests + fail under 80% total coverage
make verify                 # pre-commit: tidy-check fmt-check vet lint check-goroutines test
make ci                     # tidy-check fmt-check vet check-goroutines cover-check
```

`.github/workflows/build.yml` only runs `make dist` and publishes the release; it runs no tests or
checks, and every push to `main` publishes. Run `make verify` and `make ci` locally first.

## Code Style Guidelines

Formatter is `gofmt` (`make fmt`); linters are `go vet` and `golangci-lint` with its defaults (no
config file; `make lint` skips it if not installed). Project rules (`doc/ARCHITECTURE.md`):

- **No bare `go` statement** in non-test code: use `obs.Go(ctx, name, fn)`, which contains panics
  (§14.5). `make check-goroutines` is a grep-level check for this.
- **Catalogued errors only:** errors crossing a package boundary carry an `E<NNNN>` code from
  `internal/fault/catalogue.go` (§14.2).
- **stdout is for the pairing code only**; logs, progress and guidance go to stderr (`REQ-CLI-005`).
- **Secrets use redacting types:** `obs.Secret` and `obs.RedactedString` (§15.9).
- **Imports (§17):** only `main` imports `sender` or `receiver`; `plan` does no network I/O or
  filesystem writes.

## Testing Instructions

- **Full suite:** `make test`. The root `e2e_test.go` runs as part of it.
- **Single test:** `go test -race -run '^TestName$' -v ./internal/<pkg>` (use `.` for root tests).
- **Coverage:** `make cover` prints the total; `make cover-html` writes `build/coverage.html`.
- **Fuzzing:** `make fuzz` runs each `FuzzXxx` for `FUZZTIME` (default 30s). For one target:
  `go test -run '^$' -fuzz '^FuzzName$' -fuzztime=30s ./internal/<pkg>`.
- **Output:** results go to the terminal; the coverage profile goes to `build/coverage.out`.
- **Test ids:** comments cite the §19 ids: `G-` golden, `P-` property, `F-` fault injection,
  `Z-` fuzz. Golden vectors are inline in the `_test.go` files.

## Security Considerations

- **Pairing code is a bearer secret** granting read of the source tree: 128-bit, 10-minute window
  (`--pair-timeout`), 5 rejected handshakes (`--max-pair-attempts`). Never log it.
- **State on disk:** no config file and no stored keys. The digest cache
  (`${XDG_CACHE_HOME:-~/.cache}/esync/digests.db`) is on by default (`--no-cache` disables it), and an
  incomplete transfer leaves `.esync/` in the destination for resume. Flags also read `ESYNC_<NAME>`.
- **Auth:** X25519 + HKDF-SHA-256 handshake keyed by the pairing secret, with constant-time
  confirmation; each data channel proves session membership (`internal/crypto/handshake`).
- **Records:** AES-256-CBC, encrypt-then-MAC with HMAC-SHA-256; the MAC and sequence number are
  checked before decryption, and lengths before allocation (`internal/crypto/record`).
- **Receiver paths are untrusted:** use `fsx.ValidatePath` and `fsx.Dest` (`os.Root`, no symlinked
  parents). Escaping symlinks are rejected unless `--allow-unsafe-links`.
- **Sender:** listens on all interfaces unless `--bind` is set; verify file identity on the open fd
  before sending (MFR-0013) and set a deadline on unauthenticated reads (MFR-0012).

<ALWAYS_INCLUDE_SECTION>

# RULES

## 1. Think Before Coding : **Don't assume. Don't hide confusion. Surface tradeoffs.**
Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First **Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes **Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution **Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## Pre-Commit Checklist
- [ ] All MFR rules in `CHANGELOG.md` reviewed (`MFR-NNNN` entries under `Fixed` and `Security`)
- [ ] No code violates an existing MFR
- [ ] New MFR entry created/amended under `Fixed` (or `Security` for a vulnerability) if a bug was fixed
- [ ] `CHANGELOG.md` follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/): notable changes recorded under `[Unreleased]`, grouped as `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`
- [ ] Changelog entries describe notable changes for readers, not session logs or commit dumps; released sections and MFRs are never pruned
- [ ] `make test` passes with `-race`
- [ ] Coverage ≥ 80% on changed packages
</ALWAYS_INCLUDE_SECTION>

## Further Reading

- [ARCHITECTURE.md](doc/ARCHITECTURE.md) — the architecture specification: session lifecycle, wire
  and record formats, security design, concurrency, error catalogue, package layout and verification.
- [INITIAL_REQS.md](doc/INITIAL_REQS.md) — the baselined requirements (`REQ-*`), their verification
  methods and the decision log.
- [SESSION_RESUME_DESIGN.md](doc/SESSION_RESUME_DESIGN.md) — proposed design for resuming after
  control-channel loss; not implemented, awaiting sign-off on decisions D1–D4.
