# File-transfer library: plan

Status: **draft for owner review**, 2026-12-28. No code of this plan exists yet.

The transfer engine of esync becomes a Go library, and the `esync` command uses it. The library gives other programs a call to send or receive a directory, with progress events, cancellation and typed errors. The command keeps its flags, output, exit codes and wire protocol.

This plan was goal 1 of the Krypton plan. Krypton now has its own repository, <https://github.com/thanosa75/krypton>, and does not use esync. The numbers of stories, requirements, gaps and decisions are unchanged.

## 1. Package

`transfer` wraps `internal/sender` and `internal/receiver`. Proposed outline, to be settled during implementation:

```go
func Send(ctx context.Context, opt SendOptions) (Summary, error)       // opt.OnCode receives the pairing code
func Receive(ctx context.Context, code string, opt ReceiveOptions) (Summary, error)
```

## 2. Decisions

| No. | Question | Decision | State |
|---|---|---|---|
| VD-01 | What happens to the transfer engine? | It becomes a library, and the `esync` command uses it | Settled |
| VD-02 | Which licence and module path? | BSD-3-Clause, `github.com/thanosa75/esync` | Licence settled; path is a working default |
| VD-11 | Does `transfer` support Windows? | Not in this work. `DEF-05` stays deferred | Working default |
| VD-12 | Is the handshake of the command upgraded to post-quantum algorithms? | Later, as protocol version 3, because it breaks compatibility. The pairing secret already protects recorded traffic unless the code leaks | Working default |

Accepting this plan changes §17 of [ARCHITECTURE.md](ARCHITECTURE.md): "nothing imports `sender` or `receiver` except `main`" becomes "except `transfer`". The rule that `golang.org/x/text` is the only dependency stays.

## 3. Requirements

Origin: S = stated by the owner, D = derived from a stated requirement, P = proposed.

| No. | Requirement | Origin |
|---|---|---|
| LIB-01 | Another Go program MUST be able to import the packages with `go get`. | S |
| LIB-02 | A library call MUST NOT exit the process, install signal handlers, or write to stdout or stderr. | D |
| LIB-03 | Cancelling the caller's context MUST stop the operation and release its sockets and goroutines. | D |
| LIB-04 | Several operations MUST be able to run in one process without sharing logs, counters or fatal-error handling. | D |
| LIB-05 | Failures MUST be returned as errors that expose the existing `E<NNNN>` code. | D |
| LIB-06 | The CLI MUST use the public `transfer` API and keep its flags, output, exit codes and wire protocol. | S |
| LIB-07 | The library module MUST NOT depend on a user interface toolkit, a database or cgo. | P |
| LIB-08 | Releases MUST carry semantic version tags. The API stays at v0 until a program outside the repository has used it. | P |

## 4. Gaps

GAP-02 is closed, GAP-08 is an accepted limit (VD-11), and the stories in section 5 close the others. File references are those of 2026-12-23. Size: S is small, M is medium.

| No. | Gap | Evidence | Work | Size |
|---|---|---|---|---|
| GAP-01 | The module cannot be fetched by another program, and its packages are not importable. | `module esync` in `go.mod`; all packages are under `internal/` | Rename to `github.com/thanosa75/esync`; add public packages | M |
| GAP-02 | The repository was public without a licence, so others had no clear right to use the library. | No `LICENSE` file at `d7d144c` | Closed: BSD-3-Clause, `LICENSE` added (VD-02) | S |
| GAP-03 | Callers cannot cancel. `Run` builds its context from `context.Background()`. | `sender/run.go:151`, `receiver/run.go:355`, `channel/dial.go:36` | Derive from the caller's context | S |
| GAP-04 | `Run` installs signal handlers and prints directly, including the pairing code. | `sender/run.go:145,154`, `receiver/run.go:410,554`; progress output in `obs/progress.go:39` | Move them to the CLI; return the code through a callback | S |
| GAP-05 | `Run` returns an exit code and a summary; the cause is only logged. | `sender/run.go:31`, `receiver/run.go:350` | Return an error; map it to an exit code in the CLI | S |
| GAP-06 | Fatal-error handling and the root log context are process-wide, and the CLI's handler calls `os.Exit`. | `obs/goroutine.go`, `cli.go:205` | Scope them to one operation | M |
| GAP-07 | CI builds but runs no tests, and every push to `main` replaces the `latest` release. No versions exist. | `.github/workflows/build.yml`; R-01 in the ROI review | Run `make ci` in CI; tag versions | S |
| GAP-08 | `transfer` cannot receive on Windows: `fsx.FreeBytes` is undefined there. | `GOOS=windows go build`: only `internal/receiver` and the root program fail | None in this plan (VD-11) | M |

## 5. Stories

KR-010 to KR-021 are the open issues of the milestone "File-transfer library" on GitHub. A story can start when the stories it depends on are complete.

**Exit check:** Existing tests pass; `main` imports only `transfer` for file copying; an external sample program sends and receives a tree, and cancels cleanly.

### KR-010 Run all checks before a build is published

**As** a maintainer of esync, **I want** `make ci` to run on every pull request and every push to main, **so that** a change that breaks a test is not published.

- Kind: technical
- Systems: Linux CI
- Covers: none. Gaps: GAP-07
- Depends on: none
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a pull request to main, when the workflow in .github/workflows/build.yml runs, then it runs `make ci` (tidy, format, vet, goroutine check, race tests, 80% coverage) on ubuntu-latest and shows the result as a check on the pull request.
2. Given a trial branch with a test that fails on purpose, when its pull request is checked, then the check is red.
3. Given a push to main, when `make ci` or any build fails, then the `latest` release is not replaced and the previous one stays available; it is replaced only after all of them succeed.
4. Given a pull request, when the workflow runs, then it has read-only repository rights; only the publishing job has `contents: write`.
5. Given a successful push to main, when the release is published, then its files are still named esync-linux-amd64, esync-darwin-arm64 and SHA256SUMS, so scripts/install.sh works unchanged.
6. Given the sentence in AGENTS.md that CI runs no tests, when this story is finished, then the sentence is corrected.

**Checked by:** A pull request with a failing test, then without it; a review of the workflow.

**Not included:** Version tags; Mac and Windows runners.

### KR-011 Give the module a path that others can fetch

**As** a developer of another Go program, **I want** the module to be named github.com/thanosa75/esync, **so that** `go get` can find it.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-01. Gaps: GAP-01
- Depends on: KR-010
- Owner action needed: none
- Assumes: the module path of VD-02

**Accepted when**
1. Given the changed repository, when go.mod and all Go files are inspected, then go.mod says `module github.com/thanosa75/esync` (working default VD-02) and no file imports a path that starts with "esync/".
2. Given the change, when `make ci` runs, then it passes and test files differ only in import paths.
3. Given the change, when `make dist` runs, then it builds all four targets and `esync --version` still shows version, commit and date.
4. Given an empty module outside the repository, when `go install github.com/thanosa75/esync@<commit on main>` runs, then it builds a working command.
5. Given a program outside the module that imports github.com/thanosa75/esync/internal/sender, when it is built, then compilation fails.
6. Given README.md, AGENTS.md and doc/ARCHITECTURE.md, when the change is done, then they name the new module path; the go directive stays 1.27.1.

**Checked by:** `make ci`, and the install command after the merge.

**Not included:** Public packages (KR-017); renaming the esync command.

### KR-012 Stop a transfer when the caller cancels

**As** a developer who calls the transfer engine, **I want** `Run` to stop when the context that I give it is cancelled, **so that** I can end a transfer without ending the program.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-03. Gaps: GAP-03
- Depends on: KR-010
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a context from the caller, when `sender.Run` or `receiver.Run` works or connects, then every internal context derives from it and not from context.Background() (internal/sender/run.go:151, internal/receiver/run.go:355, internal/channel/dial.go:36).
2. Given a sender that waits for a receiver, when the caller cancels, then `Run` returns within 1 second and its port can be opened again.
3. Given a transfer that is connecting, hashing or copying a 64 MiB file, when the caller cancels one side, then `Run` on that side returns within 6 seconds (the 5-second worker limit of the receiver plus 1).
4. Given a cancelled `Run`, when 1 second has passed after its return, then the number of goroutines and open sockets is back to the value before the call.
5. Given a copy that was cancelled, when the destination is inspected and a second run follows, then no unfinished file appears under its final name, the .esync journal is kept, and the second run completes the tree with identical content.
6. Given a context that is already cancelled, when `Run` is called, then it opens no socket and creates no file.
7. Given the esync command, when a signal arrives, then it still ends with exit code 5, as the existing tests show.

**Checked by:** Automated tests with the race detector that cancel in each step of a transfer.

**Not included:** Moving the signal handlers (KR-015).

### KR-013 Give each operation its own log and counters

**As** a developer who runs several transfers in one process, **I want** logs, counters and progress to belong to one operation, **so that** operations do not mix and nothing is written to the terminal.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-02, LIB-04. Gaps: GAP-06
- Depends on: KR-010
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a caller that creates an operation context (the `obs.Ctx` that `Run` takes), when it chooses a log target, then the logs go there, and without a target nothing is written to stdout or stderr; `obs.Init` behaves as before for the command.
2. Given two operations that run at the same time with different targets, when both end, then each target holds only its own session identifier and each counter equals the bytes of its own transfer.
3. Given a progress function from the caller, when a transfer runs, then progress reaches that function; only the command uses the renderer that writes to os.Stderr.
4. Given a test that changes the keepalive times or the rejoin schedule (internal/channel/channel.go:41-44, internal/receiver/run.go:249) for one operation, when two operations run, then the other one keeps the normal values.
5. Given a log target that returns errors, when a transfer runs, then the transfer is not stopped or delayed and the lost records are counted.
6. Given the esync command, when it runs, then log lines, progress lines and summary are unchanged and the existing obs tests pass.

**Checked by:** Automated tests with two parallel operations under the race detector.

**Not included:** Panics and fatal errors (KR-014).

### KR-014 Return a panic as the error of its own operation

**As** a developer who calls the transfer engine, **I want** a fault in a background goroutine to end only the operation that it belongs to, **so that** one defect does not end my program or go unnoticed.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-02, LIB-04, LIB-05. Gaps: GAP-06
- Depends on: KR-013
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a test hook that makes a goroutine of the sender or receiver panic, when `Run` is executing, then it ends with an error of code E9001 and exit code 2; today the panic is dropped when no handler is set (internal/obs/goroutine.go:48 and 57-80).
2. Given a second operation in the same process, when the first one panics, then the second completes with a correct tree.
3. Given the changed `obs` package, when it is inspected and a panic occurs, then the process-wide OnFatal handler and `pkgRoot` variable are gone, and the written event history holds only records of the failed operation.
4. Given a panic, when 6 seconds have passed, then the sockets and goroutines of that operation are released.
5. Given a goroutine that returns a Fatal-class error, when the operation handles it, then it ends the operation in the same way as a panic.
6. Given the esync command, when such a fault occurs, then it still prints the E9001 line and the event history and exits with code 2.
7. Given the changed code, when `make check-goroutines` runs, then it passes, because goroutines start only through `obs.Go`.

**Checked by:** Automated tests that inject a panic into the sender and into the receiver.

**Not included:** New error codes.

### KR-015 Move signals, printing and exit into the command

**As** a developer who calls the transfer engine, **I want** `Run` to leave signals, stdout, stderr and process exit alone, **so that** a program with its own window or service can use it.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-02. Gaps: GAP-04
- Depends on: KR-012, KR-013
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given the non-test files outside the main package, when `make ci` runs, then it fails if one calls signal.Notify or os.Exit or writes to os.Stdout or os.Stderr; the only exceptions are the logger and the progress renderer that the command sets up.
2. Given a caller with a callback for the pairing code, when the sender starts, then the code reaches the callback once, after the port is open and before `Run` waits for a receiver.
3. Given a transfer that can be resumed, when `Run` returns, then the resume command is part of the summary and the esync command prints it.
4. Given the esync sender command, when it shows the pairing code, then stdout holds only the code and a newline, and the guidance on stderr is byte for byte as before, apart from the code.
5. Given a running command, when a first SIGINT or SIGTERM arrives, then it ends with a kept journal, a summary and exit code 5; a second signal, or the end of the grace time, forces exit code 5 (cli.go:242).
6. Given a caller without a callback for the code, when it starts the sender, then it gets a usage error and no port is opened.

**Checked by:** Automated tests of the engine with stdout and stderr captured; the existing tests of the command.

**Not included:** The public API.

### KR-016 Return the cause of a failure as an error

**As** a developer who calls the transfer engine, **I want** `Run` to return an error that carries its E code, **so that** my program can react to the cause without reading logs.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-05. Gaps: GAP-05
- Depends on: KR-015, KR-014
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given the changed packages, when the sender or receiver `Run` returns, then it returns (Summary, error), and only the esync command calculates the exit code.
2. Given a wrong pairing code, a pairing timeout or a full destination, when `Run` fails, then the error has the code of the existing catalogue (for a timeout: E2006).
3. Given a cancelled or expired context, when `Run` returns, then errors.Is(err, context.Canceled) or errors.Is(err, context.DeadlineExceeded) is true.
4. Given a run that ends with failed or rejected files, when it returns, then the summary holds their counts and the error can be told apart from a fatal one.
5. Given a run without failures, when it returns, then the error is nil.
6. Given each cause listed for exit codes 0 to 5 in doc/ARCHITECTURE.md, section 14.6, when a table test runs, then the exit code is the same as before the change and both sides log the same cause as before.

**Checked by:** An automated table test of cause, error code and exit code.

**Not included:** New error codes; changed messages.

### KR-017 Offer send and receive as a public package

**As** a developer of another Go program, **I want** a public package `transfer` with `Send` and `Receive`, **so that** my program can copy a directory securely.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-01, LIB-02, LIB-03, LIB-04, LIB-05. Gaps: GAP-01
- Depends on: KR-011, KR-016
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a tree with files, folders, symlinks and an empty file, when it is copied with `transfer.Send(ctx, options)` and `transfer.Receive(ctx, code, options)`, then contents, modes and times are the same as after a copy of that tree with the esync command.
2. Given the options of the package, when they are compared with the flags of the command, then every setting is offered with the same default, and the pairing code and progress arrive through functions that the caller gives.
3. Given the public API, when it is inspected, then no type of an internal package appears in it, and a public function returns the E code of an error.
4. Given two sends and two receives at once in one process, also with a shared digest cache (stored file checksums), when all end, then all four results are correct and each has its own progress, counters and logs.
5. Given several operations in one process, when the caller cancels one, then only that one ends and the others complete.
6. Given invalid options (missing path, unreadable pairing code, value out of range), when a function is called, then it returns an error with the existing code before any connection or file is opened.
7. Given the package, when `go doc` reads it, then each exported name has a documentation comment and one runnable example is present.

**Checked by:** Automated tests with the race detector; a review of the `go doc` output.

**Not included:** Windows support (working default VD-11); any new transfer feature.

### KR-018 Run the esync command on the public package

**As** a user of the esync command, **I want** the command to use the public package and to behave as before, **so that** the library and the command change together and my daily use does not change.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-06. Gaps: none
- Depends on: KR-017
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given the main package, when `make ci` runs, then it fails if the package imports internal/sender or internal/receiver; copying goes through `transfer`.
2. Given the binary of the last `latest` release, when the new sender copies a tree to it as receiver, and the reverse, then both copies are correct and the protocol version is unchanged.
3. Given the new command, when its flags, defaults, ESYNC_ environment variables and help text are compared with those before the change, then they are identical.
4. Given the existing tests in cli_test.go and e2e_test.go, when they run, then they pass without changed expectations.
5. Given a wrong code, a pairing timeout, a usage error or an interrupt, when the command ends, then the exit code is 4, 4, 3 or 5 respectively.
6. Given doc/ARCHITECTURE.md, section 17, and AGENTS.md, when the change is done, then both say that nothing imports the sender or receiver packages except `transfer`.

**Checked by:** Automated tests, including a test between versions against a stored binary of the previous build.

**Not included:** New flags; a post-quantum handshake for the command (VD-12).

### KR-019 Keep heavy dependencies out of the library

**As** a developer of another Go program, **I want** a check of what the library module depends on, **so that** the library does not bring a window toolkit, a database or a C compiler into my build.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-07. Gaps: none
- Depends on: KR-017
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given the root module, when `make ci` runs, then it fails if the package list contains Wails or a database driver, or if a direct dependency other than golang.org/x/text exists.
2. Given the root module, when `make ci` runs, then it builds ./... with CGO_ENABLED=0 (without a C compiler) for linux and darwin, each on amd64 and arm64.
3. Given a branch that imports modernc.org/sqlite in the root module, when the check runs, then it fails with a message that names the package.
4. Given a branch that adds a file with `import "C"`, when the check runs, then it fails.
5. Given doc/ARCHITECTURE.md, section 17, when the change is done, then it states the rule and its reason.

**Checked by:** The check itself, tried with the two failing branches.

**Not included:** Rules for other modules.

### KR-020 Send, receive and cancel from a separate program

**As** a developer of another Go program, **I want** a small sample program outside the module that uses `transfer`, **so that** I can see that the package works for an outside user and copy from the sample.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-01, LIB-03. Gaps: GAP-01
- Depends on: KR-017
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given examples/transfer with its own go.mod, when CI runs, then it builds and runs the sample against the current checkout, and the sample imports no package of this project except github.com/thanosa75/esync/transfer.
2. Given one sample process that sends and one that receives a tree of 100 files and one 64 MiB file, when the copy ends, then the SHA-256 of every file matches.
3. Given a copy that is cancelled after at least 1 MiB, when both processes end, then they end within 60 seconds with an error, the cancelling one within 6 seconds, and the sample reports no socket or goroutine left.
4. Given that cancelled copy, when the sample runs again, then the tree is completed.
5. Given a wrong code, when the receiver runs, then it gets an error whose E code the sample prints, and the library does not exit the process.
6. Given a run of the sample, when its output is inspected, then the sample writes to stdout and the library adds nothing to stdout or stderr.

**Checked by:** A CI job that runs the sample as two processes.

**Not included:** A graphical sample.

### KR-021 Publish numbered versions

**As** a developer of another Go program, **I want** numbered versions such as v0.1.0, **so that** I can depend on a fixed state of the library.

- Kind: technical
- Systems: Linux CI
- Covers: LIB-01, LIB-08. Gaps: GAP-07
- Depends on: KR-018, KR-020, KR-019
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a pushed tag vX.Y.Z, when the workflow runs, then it runs `make ci` and publishes a release with the two binaries and SHA256SUMS, and `esync --version` of those binaries shows the tag.
2. Given a tagged commit for which `make ci` fails, when the workflow runs, then no release is created.
3. Given a tag that is not a valid semantic version, or is v1 or higher, when it is pushed, then the workflow refuses it with a message (LIB-08: versions stay v0 until a program outside the repository has used the API).
4. Given the first published tag, when `go get github.com/thanosa75/esync@v0.1.0` runs in an empty module, then it works and the sample of KR-020 builds against it without a `replace` line.
5. Given an existing release or tag, when the workflow runs, then it does not overwrite it.
6. Given the rolling `latest` release, when versions are published, then `latest` and scripts/install.sh keep working.
7. Given README.md and CHANGELOG.md, when a version is published, then README.md states the steps to publish and the rule for changes in v0, and CHANGELOG.md has a section for the version.

**Checked by:** A trial tag such as v0.1.0-rc.1, then the sample built with the published version.

**Not included:** Code signing.
